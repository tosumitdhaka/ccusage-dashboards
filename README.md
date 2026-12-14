<div align="center">

# ccusage-dashboards

**Local-first coding-agent token, cache, and cost dashboards powered by the official ccusage CLI.**

[![npm version](https://img.shields.io/npm/v/ccusage-dashboards?style=flat&color=E8792A)](https://www.npmjs.com/package/ccusage-dashboards)
[![Node.js 20+](https://img.shields.io/badge/Node.js-20%2B-2563EB?style=flat)](package.json)
[![CI](https://img.shields.io/github/actions/workflow/status/tosumitdhaka/ccusage-dashboards/ci.yml?branch=main&style=flat&label=CI)](https://github.com/tosumitdhaka/ccusage-dashboards/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/tosumitdhaka/ccusage-dashboards?style=flat&color=16A34A)](LICENSE)

[![npm monthly downloads](https://img.shields.io/npm/dm/ccusage-dashboards?style=flat&color=0EA5E9)](https://www.npmjs.com/package/ccusage-dashboards)
[![GitHub Stars](https://img.shields.io/github/stars/tosumitdhaka/ccusage-dashboards?style=flat&logo=github&color=F59E0B)](https://github.com/tosumitdhaka/ccusage-dashboards/stargazers)

**7 built-in widgets + 4 custom charts** · **206 KiB zero-bundler runtime** · **114/114 tests passing** · **100% local `127.0.0.1`**

[Features](#features) · [Widgets](#widgets-and-panels) · [Architecture](#architecture) · [Quick Start](#quick-start) · [Benchmarks](#performance-and-footprint) · [Privacy](#privacy-and-accuracy)

<sub>Part of the <a href="https://www.trishul-dev.com">Trishul Ecosystem</a> · Package: <a href="https://www.npmjs.com/package/ccusage-dashboards">npm</a> · Changelog: <a href="CHANGELOG.md">v0.3.0</a></sub>

</div>

Compare **Claude Code**, **Codex**, **Antigravity**, and other coding agents in one customizable local web dashboard. This independent app reads the stable JSON reports emitted by the official [ccusage CLI](https://github.com/ccusage/ccusage) — no fork workflow, no cloud telemetry, and no bundler or frontend framework overhead. Only sources detected on your machine appear; cost estimates are **API-equivalent estimates**, not subscription bills or remaining quotas.

![Dashboard overview with synthetic usage data](screenshots/review-2026-10-12/dashboard-overview.jpg)

## Features

| Capability | Highlights (v0.3.0) |
|---|---|
| **12-Column Collision Grid** | Snap-aligned 12-column layout with 8px gutters, 1:1 RAF-coalesced header drag-and-drop with drop ghost preview, automated collision reflow, transactional editing, and keyboard reorder (`⌃` / `⌄`). |
| **8-Edge & Corner Resizing** | Grab any border edge or corner to resize with a live floating outline and atomic commit on `pointerup` — moves never trigger full-dashboard SVG re-renders. |
| **Unified Customization & Custom Charts** | Sticky header with global period selector (Today, Last 7 Days default, 14d, 30d, 90d, All Time), per-widget granularity (`Daily`, `Weekly`, `Monthly`, `Hourly`), live widget toggle chips, layout lock/unlock, validated JSON export/import (≤ 16 KiB, excludes usage logs), and up to **4 sandboxed custom charts**. |
| **WCAG 2.1 AA & Mobile Drawer** | High-contrast palette (> 6.7:1), `:focus-visible` rings, semantic landmarks, native dialog light-dismiss (`Escape` / backdrop), touch-enabled floating HTML chart tooltips, and a slide-out mobile navigation drawer (≤ 740px). |
| **Zero-Bundler TypeScript Core** | Authored in strict TypeScript (`src/client/`, `src/node/`), compiled to standard ESM JavaScript (206.1 KiB total runtime) with **1 direct production dependency** (`ccusage`), page visibility-aware polling (`document.hidden`), and safe iterative reductions that avoid V8 call-stack limits on large histories. |

<table>
  <tr>
    <td><img src="screenshots/review-2026-10-12/dashboard-customization.jpg" alt="Workspace customization dialog" /></td>
    <td><img src="screenshots/review-2026-10-12/model-visualization-editor.jpg" alt="Model visualization editor" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Workspace layout customization modal (synthetic data)</sub></td>
    <td align="center"><sub>Per-widget visualization &amp; dimension editor (synthetic data)</sub></td>
  </tr>
</table>

## Widgets and Panels

The dashboard registers **7 built-in widgets** plus up to **4 user-defined custom charts** (`line` or ranked `bars` grouped by `total`, `provider`, or `model`):

| Panel ID | Title | Visual | Supported Controls |
|---|---|---|---|
| `kpis` | **Usage summary** | Stat cards | `provider`, `model`, `period` |
| `trend` | **Usage over time** | SVG line chart + floating tooltip | `provider`, `model`, `period`, `metric`, `breakdown` (`Daily`/`Weekly`/`Monthly`/`Hourly`) |
| `providers` | **Provider distribution** | Ranked horizontal bars | `provider`, `period`, `metric` |
| `models` | **Model distribution** | Ranked bar list | `provider`, `model`, `period`, `metric` |
| `cache` | **Cache and input** | Adaptive 1/2/4-col cards | `provider`, `model`, `period` |
| `sessions` | **Session explorer** | Ranked bars + breakdown table | `provider`, `model`, `metric` |
| `guidance` | **Data notes** | Pricing & methodology notes | Automatic unpriced-model & accuracy notices |
| `custom-1..4` | **Custom Graph Builder** | Line or ranked bars (up to 4) | `period`, `metric` (tokens/cache/cost), `breakdown` (total/provider/model) |

See [docs/CUSTOMIZATION.md](docs/CUSTOMIZATION.md) for the full panel schema and JSON import/export format.

## Architecture

```mermaid
flowchart LR
    LOGS["Local Agent History<br/>Claude Code · Codex · Antigravity"] --> CLI["Official ccusage CLI<br/>daily --sections ... --by-agent -j"]
    CLI --> ADAPTER["Node Adapter<br/>ccusage-adapter.mjs"]
    ADAPTER --> SERVER["Loopback HTTP Server<br/>127.0.0.1:4177 · Host & CSP Guards"]
    SERVER <--> SNAP["Local Hourly Snapshots<br/>~/.ccusage-dashboard/history/snapshots.json"]
    SERVER -->|"/api/usage · /api/hourly"| NORM["Client Normalize & Analytics<br/>normalize.mjs · analytics.mjs"]
    NORM --> GRID["12-Col Collision Grid & SVG Charts<br/>7 Built-in + 4 Custom Panels"]
    GRID <--> STORE["Browser localStorage<br/>Layout & JSON Export/Import (<= 16 KiB)"]
```

## Quick Start

Requires **Node.js 20+** and npm.

### Option 1: Direct Node Launch (Recommended — Works Around npm Symlink Issue)

On macOS or Linux, an npm bin symlink launcher can exit without starting the server ([#16](https://github.com/tosumitdhaka/ccusage-dashboards/issues/16)). Run the installed entrypoint directly in an empty directory:

```sh
npm install --no-save ccusage-dashboards@0.3.0
node ./node_modules/ccusage-dashboards/bin/ccusage-dashboards.mjs --version
node ./node_modules/ccusage-dashboards/bin/ccusage-dashboards.mjs
```

Open **`http://127.0.0.1:4177`** and compare **Providers** and **Models** (if there is no activity in the last 7 days, switch the period selector to **All Time**). Press `Ctrl+C` to stop.

### Option 2: `npx` / `bunx` or Global CLI

```sh
npx --yes ccusage-dashboards@0.3.0
# or with Bun (still requires Node.js 20+ for the CLI shebang):
bunx ccusage-dashboards@0.3.0
# custom port:
node ./node_modules/ccusage-dashboards/bin/ccusage-dashboards.mjs --port 4178
```

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `4177` | Local HTTP port (`--port` CLI flag overrides `PORT`). |
| `CCUSAGE_OFFLINE` | unset | Set to `1` to disable public pricing catalog fetches from LiteLLM / models.dev. |
| `CCUSAGE_BIN` | bundled `ccusage` | Full path to a custom native `ccusage` executable. |

## Performance and Footprint

Verified measurements on **`v0.3.0`** (current `main` / `docs/landing-page-refresh`):

| Metric | Measured Result (v0.3.0) | Scope / Workload |
| --- | ---: | --- |
| **Compiled Runtime Footprint** | **206.1 KiB** | 15.1 KiB Node ESM (4 files) + 191.0 KiB browser UI (9 static files, zero bundler) |
| **Direct Runtime Dependencies** | **1** | `ccusage` only (`package.json`) |
| **Automated Test Suite** | **114 / 114 passed** | Native `node:test` unit, HTTP, layout, schema, and snapshot tests (0 failures) |
| **Report Normalization (`buildView`)** | **4.20 ms** | 1,095 daily rows (365d × 3 providers) + 2,000 sessions |
| **Custom Chart Aggregation (`buildChart`)** | **11.72 ms** | 1,095 daily rows (4 models/row) |
| **12-Column Collision Solver (`relocateGridWidget`)** | **29.3 µs** | 11 active panels (7 built-in + 4 custom) |

<sub>Timings are medians across 25 runs (<code>buildView</code>), 50 runs (<code>buildChart</code>), and 500 runs (<code>relocateGridWidget</code>).</sub>

*Methodology: Measured directly on the compiled ESM runtime (`public/normalize.mjs`, `public/analytics.mjs`, `public/dashboard-layout.mjs`) in Linux 6.12 on Intel Xeon 6985P-C using Node.js with deterministic synthetic multi-provider usage payloads.*

## Privacy and Accuracy

- **Loopback-only binding**: The server listens strictly on `127.0.0.1`, validates incoming `Host` headers, and enforces a strict Content Security Policy (CSP).
- **Local storage only**: Observed hourly snapshots are stored in `~/.ccusage-dashboard/history/snapshots.json`; layout preferences live in browser `localStorage` and never include usage logs or secrets.
- **Offline pricing mode**: By default, `ccusage` may refresh public pricing catalogs from LiteLLM and models.dev. Set `export CCUSAGE_OFFLINE=1` (macOS/Linux) or `$env:CCUSAGE_OFFLINE = "1"` (Windows PowerShell) before starting to disable external catalog requests.
- **Honest cost & range caveats**: Unpriced models remain visibly unpriced; hourly charts reflect deltas between observed snapshots rather than historical reconstruction; in `v0.3.0`, relative date ranges can include an extra day near the cutoff ([#14](https://github.com/tosumitdhaka/ccusage-dashboards/issues/14)).

## Development & Documentation

```sh
git clone https://github.com/tosumitdhaka/ccusage-dashboards.git
cd ccusage-dashboards
npm ci
npm run check     # Type-check TypeScript, build ESM, validate JS syntax
npm test          # Run 114 native Node unit & integration tests
npm run packcheck # Verify publishable npm archive manifest
npm start         # Launch local server on http://127.0.0.1:4177
```

| Document | Contents |
|---|---|
| [Customization Guide](docs/CUSTOMIZATION.md) | Widget registry, 12-column grid, custom charts, JSON import/export schema |
| [TypeScript Architecture](docs/TYPESCRIPT.md) | `src/client/` and `src/node/` build pipeline and zero-bundler ESM artifacts |
| [Migration & Troubleshooting](docs/MIGRATION.md) | Upgrading from earlier forks, `CCUSAGE_BIN`, offline mode, common issues |
| [Publishing Checklist](docs/PUBLISHING.md) | Reproducible npm tarball verification and release workflow |
| [Changelog](CHANGELOG.md) | Full release history |

## Commercial Support & Consulting

Need custom developer-analytics dashboards, TypeScript/Node observability tooling, or telemetry integrations? Fixed-scope engineering sprints and 48-hour fixes: **[trishul-dev.com/hire](https://www.trishul-dev.com/hire)** or **[sumit.dhaka@trishul-dev.com](mailto:sumit.dhaka@trishul-dev.com)**.

<div align="center">

**Made with 🔱 by [Sumit Dhaka](https://github.com/tosumitdhaka) · [Trishul Ecosystem](https://www.trishul-dev.com)**

[![GitHub](https://img.shields.io/badge/GitHub-tosumitdhaka-181717?style=flat&logo=github)](https://github.com/tosumitdhaka)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/sumit-dhaka-a5a796b3/)

*If this dashboard helps track your coding-agent usage, please consider [starring the repository](https://github.com/tosumitdhaka/ccusage-dashboards).*

</div>
