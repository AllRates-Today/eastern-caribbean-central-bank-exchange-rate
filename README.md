# Eastern Caribbean Central Bank Exchange Rates API — eastern-caribbean-central-bank-exchange-rate

[![npm version](https://img.shields.io/npm/v/eastern-caribbean-central-bank-exchange-rate.svg)](https://www.npmjs.com/package/eastern-caribbean-central-bank-exchange-rate)
[![license](https://img.shields.io/npm/l/eastern-caribbean-central-bank-exchange-rate.svg)](https://github.com/AllRates-Today/eastern-caribbean-central-bank-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/eastern-caribbean-central-bank-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/XCD today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Feccb%3Fsource%3DUSD%26target%3DXCD&query=%24.rate&label=USD%2FXCD%20official%2C%20Eastern%20Caribbean%20Central%20Bank&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/eccb/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Feccb%3Fsource%3DUSD%26target%3DXCD&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/eccb/)

**Official Eastern Caribbean Central Bank (the Eastern Caribbean Currency Union) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Eastern Caribbean Central Bank itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Eastern Caribbean Central Bank's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2023** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Eastern Caribbean Central Bank itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Eastern Caribbean Central Bank table](https://allratestoday.com/api/open/central-bank/eccb/table.svg)](https://allratestoday.com/central-bank-rates-api/eccb/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-11-27 by Eastern Caribbean Central Bank — 20 rates. Updated 2026-11-29.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AED | XCD | reference | 0.73508 |
| AUD | XCD | reference | 1.80306 |
| BBD | XCD | reference | 1.35 |
| BZD | XCD | reference | 1.35 |
| CAD | XCD | reference | 1.89587 |
| CHF | XCD | reference | 3.22793 |
| CNY | XCD | reference | 0.40569 |
| DKK | XCD | reference | 0.39598 |
| EUR | XCD | reference | 2.95961 |
| GBP | XCD | reference | 3.54375 |
| GYD | XCD | reference | 0.01293 |
| JMD | XCD | reference | 0.01707 |
| JPY | XCD | reference | 0.01693 |
| KRW | XCD | reference | 0.00203 |
| KWD | XCD | reference | 8.62551 |
| NOK | XCD | reference | 0.27792 |
| NZD | XCD | reference | 1.48082 |
| SEK | XCD | reference | 0.26446 |
| TTD | XCD | reference | 0.40229 |
| USD | XCD | reference | 2.7 |

</details>

Source: [Official rates published by ECCB, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/eccb/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install eastern-caribbean-central-bank-exchange-rate
```

```bash
yarn add eastern-caribbean-central-bank-exchange-rate
```

```bash
pnpm add eastern-caribbean-central-bank-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/eastern-caribbean-central-bank-exchange-rate`](https://www.npmjs.com/package/@allratestoday/eastern-caribbean-central-bank-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'eastern-caribbean-central-bank-exchange-rate';

const pair = await getRate('USD', 'XCD', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Eastern Caribbean Central Bank rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'XCD', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'eccb',
  name: 'Eastern Caribbean Central Bank',
  rate_date: '2026-11-27',   // Eastern Caribbean Central Bank's own publication date
  source: 'USD',
  target: 'XCD',
  rate: 2.7,
  rate_type: 'reference',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'eastern-caribbean-central-bank-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'eccb',
  name: 'Eastern Caribbean Central Bank',
  rate_date: '2026-11-27',
  rates: [
    { "base": "USD", "quote": "XCD", "type": "reference", "value": 2.7 },
    // … the rest of the official table (20 currencies vs XCD)
  ],
  disclaimer: '…'
}
```

### Table for a date

Paid plans. The official table for any date since 2023 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'eastern-caribbean-central-bank-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'XCD' });
```

**Response:**

```javascript
{
  bank: 'eccb',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Paid plans. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'eastern-caribbean-central-bank-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'XCD', from: '2026-01-01', to: '2026-11-27' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'eccb',
  source: 'USD',
  target: 'XCD',
  from: '2026-01-01',
  to: '2026-11-27',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-27', rate: 2.7, rate_type: 'reference', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Eastern Caribbean Central Bank currently publishes rates covering **20 currencies** against the XCD (as of the latest table):

🇦🇪 `AED` · 🇦🇺 `AUD` · 🇧🇧 `BBD` · 🇧🇿 `BZD` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇩🇰 `DKK` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇬🇾 `GYD` · 🇯🇲 `JMD` · 🇯🇵 `JPY` · 🇰🇷 `KRW` · 🇰🇼 `KWD` · 🇳🇴 `NOK` · 🇳🇿 `NZD` · 🇸🇪 `SEK` · 🇹🇹 `TTD` · 🇺🇸 `USD`

## 🏛️ Source

The Eastern Caribbean Central Bank is the monetary authority for the eight members of the Eastern Caribbean Currency Union: Anguilla, Antigua and Barbuda, Dominica, Grenada, Montserrat, Saint Kitts and Nevis, Saint Lucia, and Saint Vincent and the Grenadines. It issues the Eastern Caribbean dollar (XCD), pegged at EC$2.70 per US dollar since 1976, and each business day publishes exchange rates for about 20 currencies as EC dollars per unit of foreign currency. Our history starts in June 2023, from the bank's online archive.

- Publisher's own page: [Exchange rates](https://www.eccb-centralbank.org/exchange-rates) · [www.eccb-centralbank.org](https://www.eccb-centralbank.org)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [Eastern Caribbean Central Bank rates page](https://allratestoday.com/central-bank-rates-api/eccb/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Eastern Caribbean Central Bank quotes **XCD per 1 unit of foreign currency** (e.g. `base: "USD", quote: "XCD"` means XCD per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the central bank's series a row belongs to (`reference` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Eastern Caribbean Central Bank rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/eccb/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('eccb')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate eccb ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need a [paid plan](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Eastern Caribbean Central Bank does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via XCD from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs a [paid plan](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Eastern Caribbean Central Bank |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'eastern-caribbean-central-bank-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('eastern-caribbean-central-bank-exchange-rate');

getRate('USD', 'XCD', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Paid | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Paid | Daily series since 2023 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/eccb.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/eccb/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Eastern Caribbean Central Bank rates page](https://allratestoday.com/central-bank-rates-api/eccb/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 138 central banks and 66 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/eastern-caribbean-central-bank-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/eastern-caribbean-central-bank-exchange-rate)

## 📜 License

MIT
