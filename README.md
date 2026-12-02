# OpsPulse — Service Operations Dashboard

## Business problem

An operations lead has 30 days of usage data for eight services and about ten minutes each morning. OpsPulse answers one question first: **which services need attention today, and why?** It then backs that up with headline KPIs, trends, a per-service breakdown and an honest account of the data's quality.

## Technology stack

| Layer | Choice |
|---|---|
| Backend | Node 20+ · TypeScript · built-in `node:http` (no framework) · `tsx` for dev |
| Frontend | React 19 · TypeScript · Vite · Tailwind CSS v4 · Recharts · Lucide React |
| Testing | Vitest (+ Testing Library / jsdom on the frontend) |
| Quality | ESLint (typescript-eslint, react-hooks) · `tsc` strict mode |

No database, auth, Docker or external APIs. The dataset is read from `backend/data/service-usage.json`, kept exactly as downloaded.

shadcn/ui was not used: the few primitives needed (select, buttons, badges, cards) are small Tailwind components, and the setup cost didn't pay for itself in a 60-minute build.

```
backend/          API + pure data logic
  data/           original dataset (unmodified)
  src/clean.ts    cleaning & validation        (pure)
  src/analytics.ts KPIs, trends, detection     (pure)
  src/api.ts      query validation + response  (pure)
  src/server.ts   HTTP wiring only
ops-dashboard/    React dashboard (types imported from backend/src/api.ts)
```

## Installation and startup

Requires Node.js 20+.

```bash
npm run setup   # installs root, backend and frontend dependencies
npm run dev     # starts API on :3001 and dashboard on :5173
```

Open http://localhost:5173. Vite proxies `/api` to the backend, so no CORS setup is needed. The API port can be changed with `API_PORT` (default 3001); if you change it, update the proxy target in `ops-dashboard/vite.config.ts` too.

Other root scripts: `npm test`, `npm run lint`, `npm run build`.

## API

### `GET /api/usage`

| Param | Required | Format | Default |
|---|---|---|---|
| `service` | no | a service name, or `all` | all services |
| `start` | no | `YYYY-MM-DD` (inclusive) | first date in dataset |
| `end` | no | `YYYY-MM-DD` (inclusive) | last date in dataset |

```bash
curl "http://localhost:3001/api/usage?service=search&start=2026-10-17&end=2026-10-30"
```

**400** if a parameter is unknown or repeated, the service doesn't exist in the cleaned data, a date is malformed or impossible (e.g. `2026-02-30`), or `start > end`:

```json
{ "error": "Invalid query parameters", "details": ["\"start\" must not be after \"end\""] }
```

**200** response sections:

| Field | Contents |
|---|---|
| `meta` | dataset range, applied reporting period, selected service, service list |
| `kpis` | totals for the filtered records (see formulas) |
| `services` | the same totals per service, plus worst daily P95 |
| `trend` | per-day requests, errors, error rate, avg daily P95 |
| `insights` | `asOf` date, the thresholds used, per-service status and reasons |
| `dataQuality` | raw/valid counts, duplicates, quarantined rows with reasons, missing latency, negative costs, coverage gaps |
| `records` | the cleaned, filtered, chronologically sorted rows |

## KPI formulas

| KPI | Formula |
|---|---|
| Total requests | Σ `requests` |
| Overall error rate | Σ `errors` ÷ Σ `requests`, **weighted by traffic**, not a mean of daily rates. `null` when Σ requests = 0. |
| Recorded valid cost | Σ `cost_usd` over records with `cost_usd ≥ 0`. Excluded records are counted and shown. |
| Avg daily P95 | Mean of the daily `p95_ms` values that are present. This is **not** an overall P95: true percentiles can't be recombined from daily percentiles without raw latencies, so the UI always labels it "avg daily P95". |

For the full dataset these come to 44,229,319 requests, 0.38% error rate and $16,713.25 recorded valid cost.

## Data quality findings and handling

The raw file has 241 rows covering 2026-10-01 to 2026-10-30. After cleaning, 239 are used.

| Finding | Handling |
|---|---|
| 1 exact duplicate (`payments-api`, 2026-10-12) | Removed. Only rows identical in every field count as duplicates. |
| 2 rows with `p95_ms: null` (`media-resize` 10-05, `auth-api` 10-15) | **Kept.** They count for requests, errors and cost, and are skipped only for latency averages. Marked with `*` in the table. |
| 1 negative cost (`search` 10-09, −$130.28) | **Kept and flagged** (`costValid: false`). The value is not altered or made positive; it is left out of the cost total. |
| `Payments-API` on 2026-10-19 | **Quarantined, not merged.** It case-folds to `payments-api`, but a correct `payments-api` row already exists that day. Its profile (~588k requests, 46 ms P95) looks like `web-gateway`, which is missing that day. Merging it either way would be a guess. |
| `web-gateway` missing on 2026-10-19 | Reported as a coverage gap for whichever period and service is selected. |
| One row out of date order | All output is sorted by date, then service. |

General rules in `clean.ts` that this dataset doesn't trigger: invalid dates, negative or non-integer counts, `errors > requests` and non-canonical service names are quarantined with a reason. If two rows share a service and date but differ in values, both are quarantined. Rows with zero requests are kept, and their error rate is `null`, never `NaN`. An empty dataset returns empty, well-formed results.

## Insights and detection logic

For each service, the **latest 7 days** (ending at the last date of the reporting period, never the system clock) are compared with the **previous 7 days**. Only records inside the selected period are used, so insights respond to the filters like everything else.

| Rule | Threshold | Why |
|---|---|---|
| Error-rate regression | latest weighted rate ≥ **1.5×** previous **and** ≥ **+0.1 pp** | The ratio catches relative jumps; the absolute floor stops 0.02% → 0.05% from paging anyone. |
| Latency regression | latest avg daily P95 ≥ **1.25×** previous **and** ≥ **+50 ms** | Same idea for latency. |
| Status | both rules → **critical**; one rule → **degrading**; neither → **stable** | |
| Insufficient data | either window has fewer than **5** reporting days | Better to say "can't tell" than to compare partial weeks. |

No service names are hardcoded; the thresholds live in `DETECTION` in `backend/src/analytics.ts` and are returned in the response.

**Result on this dataset:** only `search` is flagged, as **critical**. Its error rate rose from 0.84% to 2.70% and its avg daily P95 from 331 ms to 1,059 ms (Oct 24–30 vs Oct 17–23). Every other service is stable.

## Testing

```bash
npm test          # backend + frontend
npm run lint      # ESLint + tsc --noEmit
npm run build     # production builds
```

- **Backend (29 tests):** duplicate removal, missing-latency retention, negative cost flagging, ambiguous and invalid records, conflicting rows, sorting, empty dataset, weighted error rate vs mean-of-rates, zero requests, service and inclusive date filtering, degradation detection (critical / stable / insufficient data / tiny absolute change), coverage gaps, query validation, and an end-to-end check on the real dataset.
- **Frontend (5 tests):** formatting and UTC date maths, plus App rendering for loading → data (reporting period and flagged service), error with retry, and an empty dataset. The App tests serve the **real backend logic** through a mocked `fetch` instead of hand-written fixtures.

## Known limitations

- The dataset is loaded once at startup; changing the file needs a restart.
- "Avg daily P95" is a proxy. Real overall percentiles need raw latency samples or histograms.
- Data-quality counts (duplicates, quarantined, missing latency, negative cost) describe the whole dataset; only coverage gaps follow the filters.
- The table's search box narrows only the table; it doesn't change KPIs or charts, which follow the service dropdown.
- Detection compares fixed calendar weeks with fixed thresholds. It ignores weekly seasonality and doesn't account for traffic volume in the significance of a change.
- The frontend's main bundle is ~670 kB (~197 kB gzip), mostly Recharts; it is not code-split.
- The frontend imports the API **type** from `backend/src/api.ts`, so the two folders must sit next to each other to type-check.

## With more time

I'd make detection volume-aware. A significance test on error counts (e.g. a two-proportion z-test) would replace the fixed ratio. That would cut false alarms on low-traffic services such as `reports` and catch real regressions on high-traffic ones sooner.
