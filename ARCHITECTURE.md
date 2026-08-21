# Pulse Desk — architecture

Analyst workbook: pull this week's data from the **APIs** the tools an analyst actually uses expose — product analytics, payments, engineering, marketing — reconcile them against each other, and produce a written **weekly brief** — findings backed by evidence, not a KPI wall. A Streamlit board and a Telegram post exist too, but they render the brief and its evidence; they are not the product.

The core (extract → normalize → reconcile → mart → brief) is a small **config-driven framework**, and extraction is modeled the way real analytics tooling actually pulls data: an API client per source, with endpoint/auth, pagination, rate-limit/backoff handling, and incremental sync declared in YAML — not a script that reads whatever CSV landed in a folder. Four reference adapters — **product analytics** (Amplitude/Mixpanel/GA4-style), **payments** (Stripe/PSP-style), **engineering** (GitHub/Jira-style), **marketing** (Google Ads/Meta Ads-style) — are wired into **one** integrated reference scenario, `scenarios/growth_weekly_brief/`, and demoed against recorded fixture responses so the whole thing runs with zero live credentials and zero network calls. A different team plugs in by writing new adapter configs (and, if their API is a genuinely new shape, one new adapter), not by rewriting the engine.

This document is the v1 contract. Implementation comes later.

Inspired by (demand signal, not code):

| Analog | Take |
|--------|------|
| [Singer taps](https://github.com/singer-io/getting-started) | the original "small, standard extraction contract per API" idea — no reconciliation or reporting layer, which is the actual gap this repo fills |
| [Airbyte](https://github.com/airbytehq/airbyte) (~18k★) | pluggable API connectors — pagination, incremental sync, auth per source — the shape this repo's adapters borrow, at 4 connectors instead of 400 and with no platform around them |
| [retentioneering-tools](https://github.com/retentioneering/retentioneering-tools) (~900★) | event log → funnel / journey metrics |
| [dora-team/fourkeys](https://github.com/dora-team/fourkeys) (~2.2k★) | delivery as measurable flow |
| [middlewarehq/middleware](https://github.com/middlewarehq/middleware) (~1.6k★) | team-level DORA-ish views |
| [Great Expectations](https://github.com/great-expectations/great_expectations) (~10k★) | declarative checks over data, not ad hoc asserts — same instinct behind §5.2, kept far smaller |

None of these ship the actual bottleneck of the job: **reconciling numbers that come from different tools' APIs and don't agree** — for whatever set of tools a given team actually pulls from. Connector frameworks (Airbyte, Singer) solve "get the data out" and stop there; BI tools pick up after someone has already done the reconciling by hand. The step in between — normalized data from N APIs, checked against each other, written up as findings — made reusable instead of hand-rolled per team, is what this repo is about.

Non-analogs to copy: full Mixpanel/PostHog (~30k★ platforms) that host the analytics themselves rather than reconciling across tools a team already pays for; Telegram standup/task bots (~0–10★); generic BI semantic layers (dbt Metrics, Cube) that model metrics but don't touch cross-source reconciliation or brief generation; connector-marketplace platforms (Airbyte/Fivetran at hundreds-of-connectors scale, with an orchestration UI and a maintainer team) — this repo is four adapters proving a pattern, not a connector business.

---

## 1. Job to be done

Not "check a dashboard." **Produce this week's brief** for whichever team owns the sources:

> Pull this week's data from tools that don't share a database — via each tool's API, handling pagination and rate limits like a real integration would. Make sure the numbers agree where they should. Write down what actually happened, what's still unclear, and what to check next.

Concretely, three questions a brief must answer, regardless of which team's tools feed it:

1. **What changed** — did the team's core metric move, and where?
2. **Does it check out** — does one tool's count of an event match what an independent tool's API says happened? If not, is that a tracking gap or a real problem?
3. **Is a plausible driver visible** — did anything in an adjacent process (delivery, spend) plausibly explain the change, or is that a dead end this week?

The **reference scenario** answers these for a growth team pulling from four tools' APIs: product analytics (activation), payments (settlement), engineering (PR delivery), marketing (spend and attributed signups). A support team would ask the same three questions of a ticketing API vs a staffing tool's API; an infra team of a deploy API vs an incident-management API. Same shape, different APIs — that's the point of building this as a framework instead of a script.

KPIs (activation rate, PR cycle time, settlement delta, spend-to-signup ratio — or whatever a given scenario's metrics are) are **evidence** cited by findings. They are not the homepage.

Persona: an analyst sitting between several tools' APIs that don't talk to each other, who has to pull from each one, reconcile them, and say something with confidence — matches the Senior PA / PhD profile (build the integration once, reuse the method), not a "Telegram productivity bot."

### Why a brief, not a dashboard

A dashboard answers "what is the number." It doesn't answer "what should we do," and it doesn't force you to notice when two tools disagree. The brief is the artifact an analyst actually hands to a stakeholder; the dashboard is where you go to double-check a claim in it. Building the dashboard first is the easy, less useful version of this project — so it's built last, as a viewer over data the brief already trusted.

```mermaid
flowchart TD
  s1["Product analytics API"]
  s2["Payments API"]
  s3["Engineering API (GitHub/Jira)"]
  s4["Marketing API (Ads)"]
  cfg["Per-source YAML: endpoint, auth, pagination, incremental, schema"]
  raw["Staging: raw + typed (generic, config-driven)"]
  recon["Reconciliation checks (YAML config) -> qa_* tables"]
  mart["Mart: scenario's own metric SQL"]
  brief["Weekly brief: md + json (finding templates, YAML config)"]
  app["Appendix: board + Telegram"]
  s1 --> raw
  s2 --> raw
  s3 --> raw
  s4 --> raw
  cfg -.-> raw
  raw --> recon
  raw --> mart
  recon --> brief
  mart --> brief
  brief --> app
```

---

## 2. Why a framework, not a one-off pipeline — and why APIs, not file drops

A framework that only ever parses a CSV someone already exported by hand skips the part of the job that's actually hard and actually transferable: talking to a tool's API directly. Pagination, auth, rate limits, incremental sync — that's what real analytics tooling looks like at any company where nobody hand-exports a file for you every week. Demonstrating the method on file parsing alone would prove "I can read a spreadsheet," not "I can build the integration an analyst's whole week depends on."

The actual reusable skill an analyst builds over a career isn't "I know these four tools' schemas" — it's **the method**: point the same client machinery at a new API, work out its grain and its pagination/auth shape, decide what it should be checked against, and decide when a discrepancy is worth writing down. That method generalizes across APIs the way it never did across ad-hoc CSV formats. So extraction here is modeled as an API client (§5.1) against a pluggable transport (§5.1a), and four categories of real analyst-facing APIs — product analytics, payments, engineering, marketing — are built out as reference adapters, kept as the one fully-worked proof that the method produces something real, not just an abstract framework with no data behind it.

Concretely, this buys three things over a one-off, hardcoded integration, without becoming an "enterprise framework":

- **No plugin registry, no dependency injection.** Adding a source is one YAML config (adapter, endpoint, auth, pagination, incremental, response shape) plus, only if the API is a genuinely new *shape*, one small adapter client module — not implementing an interface or registering a class somewhere.
- **The reference scenario still does real analytical work.** Generalizing the extraction layer doesn't water down the growth-team metrics — activation definition, payments reconciliation, and PR flow honesty labels (§6–7) are exactly as specific as before, now sourced from four APIs instead of three files.
- **A fifth adapter, or a second scenario reusing the same four, is a config-writing exercise, not a rewrite.** Nothing in `pulse_desk/core/` needs to change to add one — that's the actual test of whether the generalization was real.

---

## 3. Scope v1

**In**

- A small config-driven core (`pulse_desk/core/`): a transport interface, generic pagination/backoff helpers, source specs, reconciliation checks, and brief-finding templates — declared in YAML, interpreted by a handful of generic Python modules, not hardcoded per source
- **Four reference API adapters** (`pulse_desk/adapters/`): `product_analytics` (Amplitude/Mixpanel/GA4-style events API), `payments` (Stripe/PSP-style charges API), `engineering` (GitHub/Jira-style API), `marketing` (Google Ads/Meta Ads-style reporting API) — each with its own config schema (endpoint, auth, pagination, incremental, response-shape mapping) and full fixture-transport support
- One **fully-realized reference scenario**, `scenarios/growth_weekly_brief/`: all four adapters wired end to end into one growth team's weekly brief — see §6
- Extract → normalize → reconcile → mart pipeline, each stage a real inspectable table (DuckDB)
- Config-driven **reconciliation checks** (metric-vs-metric deltas, coverage/completeness) that a real analyst would actually check before trusting a number pulled from an API — same mechanics as a file-based version, now over API-sourced tables
- A **weekly brief generator** driven by a config of finding templates: markdown + JSON, with headline / findings / evidence / unresolved / next checks
- Realistic fixture payloads per adapter, shaped like real API responses (Amplitude-style event export, Stripe-style charge list, GitHub-style PR search, Google Ads-style report), including the kind of messiness real APIs actually have: pagination edge cases, rate-limit 429/403 + retry, partial/incomplete backfill windows, field renames across API versions, timezone inconsistencies
- A small Streamlit appendix: renders the brief, then the mart tables/charts as backing evidence
- Optional Telegram `/brief`: posts the rendered markdown brief (not a KPI one-liner)

**Out**

- **Live HTTP calls or real credentials, anywhere, ever.** `HttpTransport` is described in §5.1a for interface honesty — the same adapter code could point at a real endpoint if someone wired real credentials — but nothing in this repo constructs one. Every scenario, test, and CI run uses `FixtureTransport` only. No `requests` call ever leaves the process.
- A live OAuth2 authorization-code flow. Auth config models the *shape* of api-key / bearer / oauth2 client-credentials auth (env var names, never secrets) for realism; there is no token exchange, no browser redirect, no live token anywhere.
- A second scenario reusing the same four adapters differently (e.g. a support team's `scenarios/support_weekly_brief/` pulling Zendesk + PagerDuty-style APIs) — the repo layout obviously supports it; building it is future work, not needed to prove the point
- A fifth adapter category, or a connector marketplace/registry (Airbyte/Fivetran-scale) — four adapters is a proof of the pattern, not a product
- A generic expression DSL, query builder, or plugin registry for the core — conditions in finding templates are short, restricted Python expressions over a named-fact dict (§5.4), not a bespoke language
- LLM-written briefs in v1 — findings come from explicit rules/thresholds so the logic is auditable and testable. (An optional "LLM polish" pass over already-chosen findings is a plausible v2, not v1.)
- Tracking SDK / production ingestion
- Per-person scoring or leaderboards presented as "performance"
- Full DORA (needs deploys + incidents; the engineering adapter models GitHub-style PR flow, explicitly labelled as PR cycle time, not deployment lead time — a Jira-style issue-search variant of the same adapter is described in §6.3 as an alternate `style`, not built as a second data path in v1)
- FX conversion (settlement amounts stay in one toy currency)
- Multi-tenant SaaS, auth, or a config UI — configs are YAML files edited by hand, same audience as the SQL

---

## 4. System view

```text
scenarios/growth_weekly_brief/seed.yaml        (fixture window: which weeks/response sets get replayed)
    │
    ├─ pulse_desk/adapters/product_analytics/client.py  ──► events export API   (cursor pages, since/until)
    ├─ pulse_desk/adapters/payments/client.py            ──► charges API        (cursor pages, created[gte/lte])
    ├─ pulse_desk/adapters/engineering/client.py          ──► pulls+reviews API  (page pagination, updated-since)
    └─ pulse_desk/adapters/marketing/client.py             ──► ad report API     (page_token pagination, date range)
                 │        every client talks to a Transport — FixtureTransport (default, replays
                 │        recorded JSON keyed by a request signature) or HttpTransport (real HTTP;
                 │        never constructed anywhere in this repo — see §5.1a)
                 ▼
   pulse_desk/core/pagination.py + ratelimit.py   (generic: drive any adapter's page loop, retry
                 │                                  429/403/503 with backoff, stop at the incremental watermark)
                 ▼
   scenarios/growth_weekly_brief/config/sources/<adapter>.yaml   (endpoint, auth, pagination, incremental,
                 │                                                 response_shape JSON-path map, columns)
                 ▼
   pulse_desk/core/sources.py :: normalize()   ──► stg_<source>   (rename via response_shape incl.
                 │                                  field_aliases, coerce, value-normalize, dedupe on
                 │                                  natural_key, reject unknowns to stg_<source>_rejects)
                 ▼
   pulse_desk/core/reconcile.py :: run_checks()   ──► qa_<check_id>   (coverage + cross-source deltas)
                 │                                   config: scenarios/growth_weekly_brief/config/reconciliation/*.yaml
                 ▼
   scenarios/growth_weekly_brief/sql/mart/*.sql   ──► mart_product_week, mart_payments_week,
                 │                                     mart_engineering_week, mart_marketing_week
                 │                                     (scenario-owned metric math — see §5.3, §7.4)
                 ▼
   scenarios/growth_weekly_brief/facts.py   (mart + qa tables ──► one flat dict of named scalars, per week)
                 │
                 ▼
   pulse_desk/core/brief.py :: evaluate()   ──► findings
                 │                                   config: scenarios/growth_weekly_brief/config/findings/*.yaml
                 ▼
   pulse_desk/render.py   ──► output/week_YYYY-MM-DD.md  +  .json
                 │
        ┌────────┴────────┐
        ▼                 ▼
   board/app.py      bot/telegram.py   (optional; token out of git)
   (renders brief,   (/brief posts the
    mart = appendix)  rendered markdown)
```

Nothing downstream of `output/week_*.md` computes a metric. The board and the bot are viewers. Everything above the mart step except the mart SQL itself is generic engine code driven by the YAML files next to it — swapping the scenario means swapping the YAML and the mart SQL, not the modules in `pulse_desk/core/`.

---

## 5. The generic framework

Moving pieces in `pulse_desk/core/`, each a small Python module plus a YAML shape it reads. None of them know about product events, charges, PRs, or ad campaigns — that knowledge lives in `pulse_desk/adapters/*/client.py` (how to *call* an API) and `scenarios/growth_weekly_brief/` (what the numbers *mean*).

### 5.1 Source adapters (`pulse_desk/adapters/*` + `config/sources/*.yaml`)

Every source, in any scenario, is an instance of one of the adapter categories, configured entirely in YAML instead of hand-written per-source extraction code:

```yaml
# scenarios/growth_weekly_brief/config/sources/payments.yaml
adapter: payments                 # pulse_desk/adapters/payments/ -- Stripe/PSP-style charges API
transport: fixture                 # fixture (default, this repo) | http (never used anywhere in this repo)
fixture_dir: scenarios/growth_weekly_brief/fixtures/payments/

base:
  endpoint: "https://api.psp.example.com/v1/charges"
  auth:
    type: bearer                   # api_key | bearer | oauth2_client_credentials
    token_env: PSP_API_TOKEN       # the *name* of an env var -- never a literal secret, never read in fixture mode

pagination:
  strategy: cursor                 # cursor | offset | page_token
  cursor_param: starting_after
  cursor_from: "$.data[-1].id"
  page_size: 100

rate_limit:
  retry_on_status: [429, 503]
  backoff: {strategy: exponential, base_seconds: 1, max_attempts: 5, respect_retry_after_header: true}

incremental:
  strategy: since_until             # since_until | cursor_watermark
  since_param: "created[gte]"
  until_param: "created[lte]"
  watermark_column: created_at

response_shape:
  root_path: "$.data[*]"
  fields:
    charge_id:   "$.id"
    created_at:  "$.created"
    country:     "$.billing_details.address.country"
    status:      "$.status"
    amount:      ["$.amount_captured", "$.amount"]   # API renamed this field mid-window -- try in order (§9)

grain: charge
dimension_keys: [date, country]
natural_key:     [charge_id]
recency_column:  created_at
columns:
  charge_id:   {type: string,    required: true}
  created_at:  {type: timestamp, required: true}
  country:     {type: string,    required: true, normalize: upper}
  status:      {type: string,    required: true}
  amount:      {type: float,     required: true}
```

`pulse_desk/core/sources.py :: normalize()` does the same generic work as before for *any* source: resolve each canonical column from the raw record via `response_shape.fields` (a JSON path, or a list of paths tried in order — the generic mechanism for a field that got renamed across API versions, §9), coerce types, apply declared value normalizations (`upper`, `trim`, a lookup table), dedupe on `natural_key` keeping the max `recency_column`, and route anything that fails a required-column or unknown-value check to `stg_<source>_rejects` instead of dropping it silently. That part hasn't changed in spirit from a file-based version — only its input (already-fetched API pages, not a parsed CSV) and its rename step (JSON path map, not a header map).

What's new is *getting to* that input: each adapter's `client.py` builds a request from `base`, drives the page loop per `pagination.strategy`, retries on the configured `rate_limit.retry_on_status` with the configured backoff, and stops once `incremental` says the window is covered. That loop logic is genuinely adapter-specific (a Stripe-style cursor differs from a GitHub Link-header page number differs from a Google-style `page_token`), but it's built on the *same* two generic helpers — `core/pagination.py` and `core/ratelimit.py` — parameterized entirely by the YAML above, not four bespoke retry loops.

`dimension_keys` is deliberately not hardcoded to `[week_start, country]`. A source can declare `[week_start]` (engineering — no country axis, a modelling decision worth stating explicitly, not hiding), `[date, country]` (payments, PSP settlement rolled up to week later), or for a different team, `[week_start, channel]`. The only universal piece every scenario gets for free is the calendar (`core/calendar.py`: `dim_week`, daily-to-weekly rollup); any other dimension (country, channel, campaign) is just a column a scenario's sources happen to share, normalized the same declarative way.

### 5.1a Transport & fixtures — running the same code path without live credentials

Every adapter client depends only on a small `Transport` interface, never on a concrete HTTP library:

```python
class Transport(Protocol):
    def get(self, url: str, params: dict, headers: dict) -> Response: ...

class FixtureTransport:
    """Default transport, and the only one this repo ever constructs.
    Serves a recorded JSON response keyed by a request signature
    (method + path + sorted query params, or an explicit ordered
    sequence for scripted rate-limit/retry scenarios)."""

class HttpTransport:
    """Real requests.Session wrapper. Described here for interface
    completeness -- the adapter code would run unchanged against it --
    but nothing in scenarios/, tests/, or CI ever constructs one."""
```

This is deliberately *not* a full VCR-cassette framework — no automatic record mode, no cassette diffing. It's a lightweight fixture map per adapter:

```text
scenarios/growth_weekly_brief/fixtures/payments/
    manifest.yaml               # ordered list: {match: {params...}, response: {status, body_file}}
    page_1.json                  # Stripe-shaped charge list, "has_more": true
    page_2_ratelimited.json       # a 429 body + Retry-After header, served once before...
    page_2.json                    # ...the real second cursor page succeeds on retry
    page_3_de_partial.json          # DE country rows short by 2 days -- the "settlement backfill incomplete" case
```

`FixtureTransport` matches each outgoing request to the next `manifest.yaml` entry and returns its recorded status/body. The adapter's pagination loop, its backoff-on-429 branch, its incremental cursor advance — all of it runs exactly as it would against the real API, because the adapter code never knows which transport it's holding. That's the whole point of the abstraction: the same `client.py` is the thing that would work against a live endpoint, demonstrated safely against fixtures instead.

Fixtures are written to look like real, plausible payloads for each tool (an Amplitude-style event export, a Stripe-style charge list, a GitHub-style PR search response, a Google Ads-style report), and deliberately encode the messiness real APIs actually have — see §9 for the full list per adapter. That messiness, not "messy CSVs," is now the source of realism in this repo.

### 5.2 Reconciliation checks (`core/reconcile.py` + `config/reconciliation/*.yaml`)

Unchanged in mechanics from a file-based version: reconciliation is a list of small declarative checks, each compiled into a short, inspectable DuckDB query and materialized as `qa_<check_id>`. Two check types cover what real reconciliation work actually is:

```yaml
# scenarios/growth_weekly_brief/config/reconciliation/payments_coverage.yaml
id: payments_coverage
type: coverage                 # "did we pull every row this window is supposed to have?"
source: payments
against_grid: [date, country]  # full expected cartesian grid vs what the API actually returned
```

```yaml
# scenarios/growth_weekly_brief/config/reconciliation/product_vs_payments.yaml
id: product_payment_ok_vs_payments_api
type: metric_diff              # "do two tools agree on the same fact?"
grain: [week_start, country]
left:  {source: product_analytics, metric: payment_ok_count}
right: {source: payments,          metric: settled_charge_count}
compare: pct_delta
thresholds: {watch: 2.0, investigate: 5.0}   # percent
requires_coverage: payments_coverage         # a delta on an incomplete pull is a coverage problem, not a real gap
```

A `coverage` check always produces `rows_in`, `rows_after_dedupe`, `pct_duplicate`, and `coverage_pct` for one source — for an API source this now also captures pagination/incremental completeness (did the client retrieve every page before its incremental watermark, or did a rate-limit exhaustion or a provider-side attribution lag leave the window partial). A `metric_diff` check always produces `left_value`, `right_value`, `delta_abs`, `delta_pct`, and a `flag` (`ok` / `watch` / `investigate`) for a pair of sources at a shared grain — and reads the coverage check it points to before trusting the flag. A marketing-vs-product check follows the exact same `metric_diff` shape (§6.4); nothing in `core/reconcile.py` changes per adapter.

### 5.3 Mart — deliberately *not* generic

The actual metric math (activation rate, funnel step conversion, PR cycle time, spend-to-signup ratio — whatever a team's real numbers are) stays as hand-written SQL per scenario, in `scenarios/<name>/sql/mart/*.sql`. This is a deliberate boundary, not a gap: a growth team's "activation" and a support team's "backlog age" have nothing in common mathematically, so pretending to generalize that math would mean either a metrics DSL nobody wants to read, or a lowest-common-denominator `SUM`/`COUNT` toy that can't express either team's real definition. What's generic is everything *around* the math — pulling sources into a comparable shape (§5.1) and comparing them (§5.2) — not the math itself. See §7.4 for exactly what stays hand-written and why.

### 5.4 Finding templates (`core/brief.py` + `config/findings/*.yaml`)

Each scenario exposes a small `facts.py` that flattens its mart + qa tables, for one week, into a plain dict of named scalars (`{"activation_rate": 0.124, "activation_wow_pp": -2.1, "top_drop_step": "choose_pay_method", "payments_delta_pct": 1.8, "payments_coverage_pct": 71.0, "marketing_signups_delta_pct": 4.2, "pr_shipped_count": 18, ...}`). Finding templates are declarative rules evaluated against that dict — a short boolean expression, not a bespoke condition language:

```yaml
# scenarios/growth_weekly_brief/config/findings/engineering_not_the_driver.yaml
id: engineering_not_the_driver
condition: "abs(activation_wow_pp) >= 1.0 and pr_cycle_time_wow_h_abs <= 6"
claim: "{pr_shipped_count} PRs shipped this week (cycle time p50 {pr_cycle_time_p50_h:.0f}h, +/-flat WoW) - engineering activity does not plausibly explain the {activation_wow_pp:+.1f}pp activation move"
evidence: {table: mart_engineering_week, columns: [pr_shipped_count, cycle_time_p50_h]}
confidence: {from_check: engineering_coverage}
next_check: "If a driver is needed, check the marketing and payments findings first; engineering is ruled out this week."
```

`core/brief.py` does the same thing for every template in every scenario: `eval()` the `condition` against the facts dict in a restricted namespace (no builtins, no imports — a typo'd fact name fails loudly, it can't reach the filesystem or network), and if it's true, render `claim` / `next_check` as `str.format(**facts)` and attach the declared `evidence` and `confidence`. This is the whole engine — no rule-priority system, no template inheritance. Order of templates in the scenario's config *is* the order findings are considered, capped at the brief's usual 2–4.

### 5.5 What a new team actually does to plug in

No change to `pulse_desk/core/`. A support team reconciling a ticketing API against a staffing tool's API would:

1. Check `pulse_desk/adapters/` for a category that already fits their API's *shape* (cursor pagination + bearer auth + JSON list response looks the same whether it's Stripe or Zendesk) and reuse it with new config, or — only if the shape is genuinely new — write one new `pulse_desk/adapters/<category>/client.py` (pagination loop + response-shape mapping, using `core/pagination.py`/`core/ratelimit.py`, same as the four reference adapters).
2. Write one `config/sources/<source>.yaml` per source (endpoint, auth, pagination, incremental, response_shape, columns, grain, dedupe key).
3. Record a small fixture set for each source (`fixtures/<source>/manifest.yaml` + response JSON) so the scenario runs without their real credentials.
4. Write `sql/mart/*.sql` with their own metric definitions (ticket backlog age, staffing coverage, whatever they actually track).
5. Write `facts.py` mapping their mart tables to named scalars.
6. Write `config/reconciliation/*.yaml` for whichever pairs of sources they want cross-checked.
7. Write `config/findings/*.yaml` for the claims they want auto-generated.

That's the whole integration surface. It's also the honest measure of whether the generalization holds: if step 7 required editing `core/brief.py`, the framework claim would be false advertising.

---

## 6. Reference scenario: growth weekly brief (four adapters, one story)

`scenarios/growth_weekly_brief/` is not four disconnected demos — it's one growth team's week, told through four tools' APIs, so the framework above is demonstrated with actual data and actual findings, not just described. Four sources, deliberately on **different grains and different API shapes**, so pulling and joining them is a real analytical decision, not a free `JOIN` on a shared foreign key.

### 6.1 Product analytics — Amplitude/Mixpanel/GA4-style events export API — grain: one row per user action

| column | type | notes |
|--------|------|--------|
| `event_id` | text | |
| `ts` | timestamp | |
| `user_id` | text | anonymous synthetic |
| `session_id` | text | |
| `event` | text | see taxonomy |
| `surface` | text | `ios` / `web` / `wallet` |
| `country` | text | toy ISO2 |
| `segment` | text | `vip` / `mass` |

**Taxonomy (locked for v1)**

```text
view_home
start_onboarding
choose_pay_method
submit_payment
payment_ok
payment_fail
return_d1
```

Activation definition (one sentence, one place in SQL):

> user is activated iff they emit `payment_ok` within 24h of their first `start_onboarding`.

`start_onboarding` also doubles as this scenario's "signup" event — the thing marketing's attributed-signup count should roughly track (§6.4). That mapping is a modelling decision stated explicitly here, not hidden in SQL.

**API messiness to bake into fixtures:** the export API's response nests `country` under `user_properties.country` for the first few fixture weeks, then flattens it to a top-level `country` field from one week onward — a real API-version bump, handled by `response_shape.fields.country` declaring both paths in order (§9), not by crashing; `event_time` arrives as UTC epoch millis for most weeks but as a bare local-time ISO string (no offset) for one fixture week — a known export-API quirk — surfaced by normalization, not silently trusted.

### 6.2 Payments — Stripe/PSP-style charges API — grain: one row per charge

| column | type | notes |
|--------|------|--------|
| `charge_id` | text | |
| `created_at` | timestamp | |
| `country` | text | toy ISO2, from billing address |
| `status` | text | `succeeded` / `failed` / ... |
| `amount` | numeric | single toy currency, no FX |

**Reconciliation question this exists to answer:** does the product's own `payment_ok` count match what the payments API says actually settled? This is the same question the file-based version asked of a PSP settlement export; the difference is the API returns individual charges, not a pre-aggregated daily file, so the mart's rollup to `date x country` is real aggregation work, not a passthrough.

**API messiness to bake into fixtures:**
- one week's cursor pagination is cut short by a **rate-limit exhaustion** (429, retried per `rate_limit.backoff`, but the retry budget still runs out for the DE page) — surfaces as `payments_coverage.coverage_pct` < 100% for DE that week, never silently read as zero
- the `amount` field is renamed from `$.amount` to `$.amount_captured` partway through the fixture window — handled by the `field_aliases`-style ordered path list in `response_shape.fields` (§9), the generic mechanism for exactly this
- `country` casing inconsistent (`US`, `us`, `Us`) across a couple of fixture weeks — normalized by the source config's `normalize: upper`, same mechanism every source uses

### 6.3 Engineering — GitHub-style pulls API (Jira-style issue search as an alternate `style`) — grain: one row per PR, plus optional reviews

`pull_requests`

| column | type | notes |
|--------|------|--------|
| `pr_id` | text | |
| `repo` | text | demo repo name |
| `author` | text | **hashed / fictional** in public samples |
| `opened_at` | timestamp | |
| `first_review_at` | timestamp nullable | |
| `merged_at` | timestamp nullable | |
| `closed_at` | timestamp nullable | |
| `additions` | int | size proxy only |
| `review_count` | int | |
| `merged_without_review` | bool | |

`reviews`: `pr_id`, `reviewer`, `submitted_at`, `state`.

`dimension_keys: [week_start]` — no `country` axis; engineering joins to the brief by week only, never forced onto the country grid, same explicit modelling decision as the file-based version.

The adapter's `style: github_pulls` uses page-number pagination (`page`/`per_page`) and an `updated_since` incremental param; a `style: jira_issue_search` variant (offset pagination via `startAt`/`maxResults`, incremental via a JQL `updated >=` clause) is described as an alternate config for the same `pulse_desk/adapters/engineering/` module — same client shape, different `style` block — but only the GitHub-style path is wired into the reference scenario in v1.

**API messiness to bake into fixtures:**
- GitHub's secondary rate limit returns **403**, not 429, with its own `Retry-After` header — the adapter's `rate_limit.retry_on_status: [403, 429]` handles both with the one generic backoff helper, a real example of a config expressive enough for an API's own inconsistency
- incremental sync filters on `updated_at`, not `merged_at` — a PR merged mid-week that's never touched again is still caught as long as the merge happened inside the window, but it's the kind of incremental-sync subtlety worth documenting explicitly rather than assuming "since" means "created since"
- one fixture week injects a stale-PR burst with roughly flat merge throughput, so "engineering doesn't explain it" (§8) is the honest answer some weeks, not a coincidence

**Public demo data** must not use real coworker identities. If a real GitHub export is used later, hash logins and keep the raw dump gitignored.

### 6.4 Marketing — Google Ads/Meta Ads-style reporting API — grain: one row per (date, campaign, country)

| column | type | notes |
|--------|------|--------|
| `date` | date | |
| `campaign_id` | text | parsed from a `customers/123/campaigns/456`-style resource name |
| `country` | text | toy ISO2 |
| `spend` | numeric | converted from `cost_micros` (÷ 1,000,000) — a real Google Ads API quirk |
| `attributed_signups` | int | the platform's own attributed-conversion count |

**Reconciliation question this exists to answer:** does spend-driven signup volume the ad platform claims (`attributed_signups`) match activation-funnel entry volume product analytics actually recorded (`start_onboarding` count, §6.1)? A gap here is either an attribution-tracking problem or genuinely low-quality traffic — exactly the kind of thing this repo exists to surface instead of silently trusting whichever number is louder.

**API messiness to bake into fixtures:**
- `cost_micros` → `spend` requires the ÷1,000,000 conversion in `response_shape` (or immediately after, before normalization's type coercion) — a small but very real "the API's units aren't the metric's units" gotcha
- `page_token` pagination with a quota error (`RESOURCE_EXHAUSTED`, mapped by config to the same retry-on-status/backoff path as a 429)
- **attribution lag**: the most recent 1–2 days of any given pull are provisional — the ad platform is still attributing conversions — so `marketing_coverage.coverage_pct` for the tail of the window is honestly < 100%, and the brief's "Unresolved / data" section names it plainly rather than treating the freshest days as final

A later fifth adapter (e.g. a CRM-style API for confirmed deals) would be a new `config/sources/*.yaml` plus a new `metric_diff` check — following the exact pattern above, not built in v1.

---

## 7. Extract → normalize → reconcile → mart, for the reference scenario

This is the actual point of the repo, end to end for one real scenario. Each stage is a real, inspectable table — not a notebook cell that disappears.

### 7.1 Extract (`pulse_desk/adapters/*/client.py`, driven by `config/sources/*.yaml`)

One client per adapter category. Builds a request from `base`, drives the page loop per `pagination`, retries per `rate_limit`, and stops once `incremental` says the window is covered — against whichever `Transport` the config points at (§5.1a; always `FixtureTransport` in this repo). Does **no metric computation**, only:

- fetches raw JSON pages, tags every row with `source` and `loaded_at`
- passes through quirks (renamed fields, inconsistent nesting, timezone format changes) untouched — cleaning happens in normalization, not here, so "what did the API actually return" stays auditable

### 7.2 Normalize (`pulse_desk/core/sources.py`, driven by `config/sources/*.yaml`)

- Produces `stg_product_analytics`, `stg_payments`, `stg_engineering`, `stg_marketing` — canonical column names and types, generically, from each source's `response_shape` + `columns` (§5.1)
- `country` upper-cased per the `normalize: upper` declared on that column, same code path for every source that has a `country` column
- Deduped by each source's declared `natural_key`, keeping max `recency_column`
- Unmapped/unknown values (bad country code, unseen event name, a field whose every declared path resolved to null) go to `stg_<source>_rejects` — never silently dropped

### 7.3 Reconciliation (`pulse_desk/core/reconcile.py`, driven by `config/reconciliation/*.yaml`)

Per the checks declared for this scenario (§5.2):

| check | type | output |
|-------|------|--------|
| `product_analytics_coverage`, `payments_coverage`, `engineering_coverage`, `marketing_coverage` | `coverage` | `rows_in`, `rows_after_dedupe`, `pct_duplicate`, `coverage_pct` per source per week |
| `product_payment_ok_vs_payments_api` | `metric_diff` | `product_payment_ok`, `payments_settled_count`, `delta_abs`, `delta_pct`, `flag` per `week_start × country` |
| `marketing_signups_vs_product_activation` | `metric_diff` | `marketing_attributed_signups`, `product_start_onboarding_count`, `delta_abs`, `delta_pct`, `flag` per `week_start × country` |

A finding that cites `payments_settled_count` without checking `payments_coverage` first is exactly the mistake this layer exists to prevent — and the brief generator is required to read the coverage check before setting confidence (§8).

### 7.4 Mart (`scenarios/growth_weekly_brief/sql/mart/*.sql`)

Week-grain, one wide-ish table per domain, all keyed on `week_start` (+ `country` where it exists) — this is the scenario's own metric math, hand-written on purpose (§5.3):

| table | grain | key metrics |
|-------|-------|--------------|
| `mart_product_week` | week × country × segment | `activation_rate`, `funnel_step_cvr`, `time_to_activate_p50_h`, `pay_fail_rate`, `start_onboarding_count` |
| `mart_payments_week` | week × country | `settled_charge_count`, `gross_amount` |
| `mart_engineering_week` | week (global, no country) | `pr_throughput`, `cycle_time_p50_h`, `time_to_first_review_p50_h`, `stale_pr_count`, `unreviewed_merge_rate` |
| `mart_marketing_week` | week × country × campaign | `spend`, `attributed_signups`, `spend_per_signup` |

**Honesty labels carried into every viewer:** `cycle_time_p50_h` is **PR cycle time**, not DORA lead time to production. No per-author ranking in any default view.

### 7.5 Facts and findings (`scenarios/growth_weekly_brief/facts.py` + `config/findings/*.yaml`)

`facts.py` flattens `mart_product_week`, `mart_payments_week`, `mart_engineering_week`, `mart_marketing_week`, and the `qa_*` tables for the current week into one dict; `core/brief.py` evaluates every template in `config/findings/` against it (§5.4). See §8 for the resulting brief contract.

---

## 8. The weekly brief (main artifact)

Output: `output/week_YYYY-MM-DD.md` (human-facing) and the same content as `.json` (machine-facing, what the board/bot read — the board never re-derives prose from mart tables itself). The contract below is the same for every scenario; only the finding templates that fill it in change.

### Contract

- **Headline** — 1–2 sentences, the thing a stakeholder needs even if they read nothing else. E.g.: *"Activation up 1.4pp behind a spend-driven signup bump; payments API settlement confirms the revenue is real. Shipped PRs this week don't explain the move."*
- **Findings** (2–4) — each one is a `{claim, metric + WoW delta, source(s) used, confidence}` tuple, one per matched finding template (§5.4). `confidence` is not a vibe — it's derived from the coverage check the template's `confidence.from_check` points to (full coverage → `high`, partial → `medium`, stated explicitly either way).
- **Evidence** — the small tables/numbers behind each finding, pulled straight from the `evidence.table` / `evidence.columns` the template declared. This is the appendix content, attached to the claim that needs it instead of floating on a dashboard hoping to be relevant.
- **Unresolved / data** — coverage gaps and unmatched keys from the `qa_*` coverage checks, named plainly (e.g. *"Marketing API attribution still finalizing for the last 2 days — this week's spend-to-signup ratio is directional only"*).
- **Next checks** — each matched finding template's `next_check`, rendered with that week's facts — concrete follow-up queries, not vague advice.

### Generation

Deterministic, config-driven (`config/findings/*.yaml` interpreted by `pulse_desk/core/brief.py`), not an LLM call, in v1. For the reference scenario, the conditions read, in effect:

```text
if activation_wow_pp <= -2.0:
    finding: "activation drop concentrated at {top_drop_step}"
if abs(payments_delta_pct) <= 2%:
    finding: "product vs payments API settlement reconcile within tolerance"
elif abs(payments_delta_pct) > threshold and payments_coverage_pct is full:
    finding: "unexplained gap between recorded payments and payments API settlement"
if abs(marketing_signups_delta_pct) > threshold and marketing_coverage_pct is full:
    finding: "spend-attributed signups and product-recorded onboarding starts don't reconcile"
if pr_cycle_time_wow_h stays within noise band while activation_rate moved:
    finding: "engineering activity does not plausibly explain the product change"
```

Fixture in, same brief out, every time — a template + a facts fixture is a pure-function test case (§12). An optional "LLM polish" pass (rewrite the prose, never invent a finding or a number) is a reasonable v2 extension for any scenario, explicitly out of scope for v1 so the artifact stays auditable end to end.

---

## 9. Fixtures (recorded API responses)

Scenario-owned (`scenarios/growth_weekly_brief/fixtures/` + a small generator script), since realistic API messiness is domain- and provider-specific by nature. Fixtures are procedurally generated to *look like* real API payloads for each provider style, then hand-curated to inject the specific quirks called out in §6:

- `numpy.Generator(PCG64(seed))`, same pattern as `fraud-ops-board`, used to generate plausible underlying events/charges/PRs/campaigns before shaping them into each API's actual response envelope (paging metadata, nested field names, timestamp formats)
- Product analytics generator injects a story: a real drop-off week on `choose_pay_method`, plus the `user_properties.country` → `country` field-location change and the one week of bare local-time timestamps (§6.1)
- Payments generator injects: a rate-limited page cut short for one country (§6.2), a mid-window field rename (`amount` → `amount_captured`)
- Engineering generator injects: a stale-PR burst in one week, roughly flat throughput (so "engineering doesn't explain it" is the honest answer, not a coincidence), and a 403 rate-limit response for one page
- Marketing generator injects: `cost_micros` values, a `RESOURCE_EXHAUSTED` quota error on one page, and the trailing 1–2 provisional days every pull (§6.4)
- Every adapter's fixture set is a `manifest.yaml` (ordered request/response pairs, §5.1a) plus the response JSON files it references — small enough to commit to git as-is, unlike the old raw-CSV approach which regenerated large files at run time
- Seeds in `scenarios/growth_weekly_brief/seed.yaml`, one scenario-week per range
- `rng-diagnostics` is **not** a dataset factory here either; it stays an optional CI check on the underlying uniform stream, unrelated to the domain data

---

## 10. Appendix interfaces

These render the brief. They do not compute it. They take a scenario path as a parameter (default `scenarios/growth_weekly_brief`) rather than importing that scenario by name — the one thing that keeps them honestly "just viewers."

### Streamlit (`board/`)

1. **Brief** (top, default view): the current week's rendered markdown, as-is
2. **Evidence** (below, collapsed by default): mart tables/charts the findings cited — funnel bars, payments reconciliation delta by country, marketing spend-vs-signups, PR cycle time trend
3. **Coverage**: the `qa_*` coverage checks shown plainly (including which sources hit rate limits or partial-backfill windows that week), so "can I trust this week" is answerable in one glance
4. Filters (week range, country) apply to the evidence section only — the brief itself is a fixed artifact per week, not something you filter into a different conclusion

Calm ops style, same palette family as the fraud board. No KPI-card wall as the landing view.

### Telegram (`bot/`)

- `/brief` — posts the current week's rendered markdown brief (chunked if over Telegram's message length limit)
- `/brief YYYY-MM-DD` — a specific week
- Token in env, long-poll, no webhook complexity in v1
- The bot **does not** collect tasks from chat, run a standup, or compute anything — it reads `output/week_*.md` and posts it. (Chat-native task bots sit at ~0–10★ on GitHub for a reason: without an analytical backbone, they're a notification, not an insight.)

---

## 11. Repo layout (when implementing)

```text
ARCHITECTURE.md
README.md
pulse_desk/
    core/
        config.py            load + light-validate adapter/source/check/template config from YAML
        transport.py           Transport protocol, FixtureTransport (default); HttpTransport (never constructed)
        pagination.py           generic page-loop helpers: cursor / offset / page_token strategies
        ratelimit.py             generic retry/backoff on configured status codes, Retry-After aware
        sources.py               normalize(): response_shape rename (incl. multi-path field aliases),
                                  coerce, value-normalize, dedupe, reject unknowns
        calendar.py               dim_week + daily-to-weekly rollup — the one dimension every scenario gets for free
        reconcile.py               run_checks(): "coverage" and "metric_diff" check types -> qa_<check_id> tables
        brief.py                   FindingTemplate evaluation: condition -> claim / evidence / confidence / next_check
        pipeline.py                 orchestrates one scenario: extract -> normalize -> mart -> reconcile -> facts -> brief
    render.py                       brief dict -> output/week_*.md + .json (shared contract, §8)
    adapters/
        product_analytics/
            client.py                 Amplitude/Mixpanel/GA4-style events export client
        payments/
            client.py                  Stripe/PSP-style charges-list client
        engineering/
            client.py                   GitHub-style pulls client (Jira-style issue-search config variant, §6.3)
        marketing/
            client.py                    Google Ads/Meta Ads-style report client
scenarios/
    growth_weekly_brief/            the one fully-realized reference scenario (§6-7)
        seed.yaml
        DATA.md                      taxonomy + generator/API-messiness rules, scenario-specific
        config/
            sources/{product_analytics,payments,engineering,marketing}.yaml
            reconciliation/*.yaml
            findings/*.yaml
        fixtures/
            product_analytics/manifest.yaml + *.json
            payments/manifest.yaml + *.json
            engineering/manifest.yaml + *.json
            marketing/manifest.yaml + *.json
        generate_fixtures.py          builds the recorded-looking API responses above (§9)
        sql/mart/*.sql
        facts.py
    <other_team>/                    not built — same shape as above, on purpose (§5.5)
scripts/run_pipeline.py             pulse_desk.core.pipeline.run("scenarios/growth_weekly_brief"), one command
board/
    app.py
bot/
    telegram.py                     optional
tests/
    core/                            engine tests: fixture configs + fixture transport, no scenario needed
    scenarios/growth_weekly_brief/   scenario tests: activation SQL, funnel monotonicity, fixture reproducibility
data/                                raw/ + staging/ + mart/ (DuckDB), per scenario, gitignored — what a pipeline
                                     run produces by replaying fixtures/, not the fixtures themselves
output/                              week_*.md + .json, per scenario, at least one committed example
```

`fixtures/` (small, checked into git) is the demo's recorded input. `data/` (gitignored beyond a tiny example) is what running the pipeline against those fixtures produces. Python 3.10+, pandas, duckdb, PyYAML, streamlit — deliberately no pydantic/DI framework/plugin registry; configs are small enough for dataclasses + a couple of `assert`s. Telegram extra (`python-telegram-bot` or aiogram) stays an optional install. No `requests`/`httpx` dependency is exercised by anything in `tests/` or `scenarios/` — `HttpTransport`, if it's ever written, would be the only module that imports one.

---

## 12. Tests that matter

**Core engine** (`tests/core/`, scenario-agnostic — fixture configs + a fixture transport only):

- `FixtureTransport` serves a scripted 429-then-success sequence; the adapter's pagination loop retries per `rate_limit.backoff` and completes with the full page set
- The pagination loop stops exactly at the configured `incremental` watermark, for each of `cursor` / `offset` / `page_token` strategies
- A `response_shape.fields` entry with two paths resolves the first non-null one (the field-rename-across-versions case, §9)
- A source with a missing required column is rejected with a clear error, not a silent `NaN`
- `normalize()` dedupes on a fixture's `natural_key`, keeps the row with max `recency_column`
- A `coverage` check flags a fixture grid with missing cells (including a simulated partial-pagination pull), never silently reads them as zero
- A `metric_diff` check on a fixture with a known delta produces the expected `delta_pct` and `flag`, and respects `requires_coverage`
- A `FindingTemplate` whose `condition` matches a fixture facts-dict produces the expected claim/evidence/confidence; one that doesn't match produces nothing
- The `eval()` sandbox cannot reach builtins, imports, or attribute access from a condition string (adversarial fixture)
- No test anywhere constructs `HttpTransport` or imports a real HTTP client — asserted, not just assumed

**Reference scenario** (`tests/scenarios/growth_weekly_brief/`):

- Fixture reproducibility: two runs against the same `manifest.yaml` → same row counts
- Activation SQL matches the written definition on a 10-row fixture
- Funnel never shows a downstream count exceeding its upstream step
- Cycle time is null when a PR isn't merged
- Given a fixture `mart_*` + `qa_*` set, the scenario's `config/findings/*.yaml` produce the expected findings and confidence levels end to end
- No per-author ranking, no LLM call, and no network call anywhere in the default pipeline

---

## 13. Phased build (later; not this commit)

| Phase | Outcome |
|-------|---------|
| 0 | this architecture |
| 1 | `pulse_desk/core/` (config loading, `transport.FixtureTransport`, `pagination`/`ratelimit` helpers, `sources.normalize`, `reconcile.run_checks`) against one tiny fixture adapter used only by tests |
| 2 | the four adapters' `client.py` + config schemas + one fixture set each, independently pullable through core into `stg_*` tables |
| 3 | `scenarios/growth_weekly_brief/`: wire all four adapters + mart SQL + reconciliation configs |
| 4 | `core/brief.py` + the reference scenario's `facts.py` + finding templates + tests — brief renders to md/json from fixtures |
| 5 | Streamlit appendix (brief → evidence → coverage), scenario passed as a parameter |
| 6 | Telegram `/brief` wrapper |
| 7 | optional, not planned: a fifth adapter category, or a second scenario (e.g. `scenarios/support_weekly_brief/`) purely to prove §5.5 in earnest. A real `HttpTransport` wired to live credentials is explicitly, permanently out of scope for this repo — not deferred, just never the point |

---

## 14. Positioning on GitHub

One-liner:

> A small, honest framework for the actual bottleneck of an analyst's week: pull data from the APIs real analytics/product/eng/marketing tools expose — pagination, auth, rate limits, and incremental sync handled once, generically — reconcile it across tools, and write a **brief** — findings + evidence + confidence — instead of another dashboard. Ships with four reference API adapters (product analytics, payments, engineering, marketing) wired into one real growth-team scenario, demoed against recorded fixtures so it runs with zero credentials and zero network calls; a different team plugs in with a new adapter config, not a rewrite.

Sits next to [fraud-ops-board](https://github.com/rblazhko/fraud-ops-board): that one is a risk/ML scoring queue; this one is **how a PA turns four tools' APIs into one trustworthy weekly answer** — built so the integration pattern, not just one dataset, is the thing on display.
