# Pulse Desk

A small **config-driven framework** for an analyst's actual weekly bottleneck: pull data from the **APIs** the tools an analyst uses every day expose — product analytics, payments, engineering, marketing — reconcile them against each other, and produce a written **weekly brief** — findings backed by evidence, not a KPI wall. Every source is an API adapter: endpoint, auth, pagination, rate-limit handling, and incremental sync declared per adapter (YAML), not hardcoded — so the same engine could serve a support team pulling a ticketing API and a staffing tool's API just as well as the growth scenario built here.

Architecture-only for now — see [ARCHITECTURE.md](ARCHITECTURE.md). Not a runnable app until the core engine and adapter code exist.

## Four API adapters, one scenario, fully worked

Ships with **four reference adapters** — `product_analytics` (Amplitude/Mixpanel/GA4-style), `payments` (Stripe/PSP-style), `engineering` (GitHub/Jira-style), `marketing` (Google Ads/Meta Ads-style) — wired into **one** concrete, end-to-end scenario, `scenarios/growth_weekly_brief/`: a growth team's week, reconciled across all four, boiled down to a real weekly brief. A generic framework with no working example isn't a portfolio piece; four disconnected adapter demos with no shared story isn't either. This repo tries to be neither: the adapters generalize, the demo is one coherent, real scenario.

**Demoed without live credentials.** Every adapter talks to a small `Transport` interface, not directly to `requests`. The default — and, in this repo, the *only* — transport is a `FixtureTransport` that replays recorded, realistic API responses (an Amplitude-style event export, a Stripe-style charge list, a GitHub-style PR search, a Google Ads-style report) from a small fixture map keyed by request signature. The exact same adapter code — pagination loop, rate-limit backoff, incremental cursor advance — runs whether it's talking to fixtures or, in principle, a live endpoint; nothing in this repo ever constructs the real-HTTP transport or reads a real credential. No OAuth flow, no API keys, no network calls, ever.

## The deliverable: a weekly brief

![Example weekly brief (reference scenario: growth weekly brief): headline, three findings with confidence levels, an unresolved data gap, and next checks](docs/brief-example.svg)

Every week: the scenario's four APIs get pulled, reconciled against each other (does the product's own payment count match what the payments API says actually settled? does spend-driven signup volume match product-recorded activation?), and boiled down to one short brief — headline, 2–4 findings with evidence and a confidence level, what's still unresolved, and what to check next. This markdown file is the thing you'd actually hand to Product, Growth, and Eng. The Streamlit board and the Telegram `/brief` command both render it; neither replaces it.

## The framework underneath

The brief above isn't hand-written per scenario — it's the output of three declarative pieces a team configures, interpreted by a small, shared Python core:

| Piece | What a team declares | What's generic |
|-------|------------------------|-----------------|
| **API source adapter** | endpoint, auth type, pagination strategy, rate-limit/backoff, incremental sync (since/until or cursor watermark), response-shape → column mapping | one pagination/backoff engine that drives any adapter's page loop, and one `normalize()` that renames/casts/dedupes/rejects for any source |
| **Reconciliation check** | which two sources/metrics to compare, at what grain, what threshold counts as `watch`/`investigate` — or which source to check for coverage/pagination completeness | one check runner that compiles either check type into a small DuckDB query |
| **Finding template** | a condition over that week's metrics, a claim sentence, which evidence to attach, a next-check | one evaluator that matches conditions and fills in the sentence — no LLM |

Adding a source is one YAML config (adapter, endpoint, auth, pagination) plus, only if the API is a genuinely new shape, a small adapter client module — not implementing an interface or registering a plugin. See [ARCHITECTURE.md §5](ARCHITECTURE.md#5-the-generic-framework) for the actual config shapes, §5.1a for the transport/fixture pattern, and §5.5 for what a different team would do to plug in.

## Appendix: where the numbers come from

![Four evidence panels (reference scenario): product analytics funnel, payments reconciliation, engineering delivery flow, and marketing spend vs signups, feeding the weekly brief](docs/glance.svg)

Activation rate, the payments settlement delta, PR cycle time, spend-to-signup ratio — these are **evidence cited by findings** in the reference scenario, computed once and reused. They are not the front door. The board's default view is the brief; these panels live one tab over, as backup for anyone who wants to check a claim. A different scenario would show its own metrics here — the board reads whichever scenario it's pointed at, it doesn't hardcode one.

### Appendix mock UI (desk + Telegram render the brief)

| Pipeline | Desk (evidence tab) | Telegram (`/brief`) |
|----------|----------------------|----------------------|
| ![synth → SQL → desk + Telegram](docs/pulse-desk-flow.png) | ![KPI + funnel mock](docs/pulse-desk-board.png) | ![Telegram + delivery tab](docs/pulse-desk-digest.png) |

These three mocks predate the brief-first, API-adapter design and still show KPI cards as if they were the hero — treat them as illustrative UI texture only, not the current information hierarchy. The brief (above) is the hero; these are appendix surfaces.

## Why this, not just another dashboard repo

Most "analytics portfolio" projects are one dashboard over one dataset — or, at best, one bespoke pipeline over one export. This one is built so the *method* — pull from an arbitrary tool's API, handle its pagination and rate limits and incremental sync once, work out what to reconcile it against, decide when a gap is worth writing down — is the thing on display, with four real API adapters and one real scenario (not toy stubs) proving the method actually produces a defensible weekly brief. That's a closer match to what a senior analyst or a PhD-trained researcher is actually good at: generalizing a procedure from one case so it holds for the next tool, not just running the numbers once — and it's a stronger, more broadly relatable signal than a single hand-rolled file-based pipeline, because pulling data from real analytics/product/eng/marketing APIs is what most analyst tooling work actually is.
