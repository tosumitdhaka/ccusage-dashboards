# ccusage-dashboards

[![npm version](https://img.shields.io/npm/v/ccusage-dashboards.svg)](https://www.npmjs.com/package/ccusage-dashboards)
[![license](https://img.shields.io/github/license/tosumitdhaka/ccusage-dashboards.svg)](LICENSE)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D20-brightgreen.svg)](package.json)

Which model used the most tokens this week? Compare token counts, cache activity and estimated API costs across Claude Code, Codex, Antigravity and other coding agents in one local dashboard.

This independent app reads the JSON reports that the official [ccusage CLI](https://github.com/ccusage/ccusage) builds from local usage history. Only sources detected on your machine appear. Cost estimates are **not** your subscription bill, remaining quota or reset time.

**Status:** Development is paused. [v0.3.0](https://github.com/tosumitdhaka/ccusage-dashboards/releases/tag/dashboard-v0.3.0) is published on [npm](https://www.npmjs.com/package/ccusage-dashboards).

![Dashboard overview with synthetic usage data](screenshots/review-2026-10-12/dashboard-overview.jpg)

## Quick start

With Node.js 20+ and npm, run these commands in a new, empty directory:

```sh
npm install --no-save ccusage-dashboards@0.3.0
node ./node_modules/ccusage-dashboards/bin/ccusage-dashboards.mjs --version
node ./node_modules/ccusage-dashboards/bin/ccusage-dashboards.mjs
```

The version check should print `0.3.0`. Open [the dashboard](http://127.0.0.1:4177) and compare **Providers** and **Models**. If there's no recent activity, try **All Time**. Press `Ctrl+C` in the terminal to stop the server.

- **Why launch with Node?** On macOS or Linux, an npm launcher that uses a symlink may exit without starting the server ([#16](https://github.com/tosumitdhaka/ccusage-dashboards/issues/16)). The commands above call the installed file directly.
- **Port in use?** Add `--port 4178` to the last command, then open the address printed in the terminal.
- **Prefer offline pricing?** Before starting the server, set `CCUSAGE_OFFLINE=1` as described below. Installation still requires access to the npm packages.

## Privacy and accuracy

The server listens on `127.0.0.1`. The dashboard keeps usage reports and session details on your machine. It saves observed usage snapshots in `~/.ccusage-dashboard/history/snapshots.json` and layout preferences in your browser.

By default, `ccusage` may refresh public pricing catalogs from LiteLLM and models.dev. To disable those requests, set the following in the same terminal before launching:

```sh
# macOS or Linux
export CCUSAGE_OFFLINE=1
```

```powershell
# Windows PowerShell
$env:CCUSAGE_OFFLINE = "1"
```

Models without a known price remain unpriced. Hourly charts reflect changes between observed snapshots, not a reconstruction of activity before the dashboard ran. In v0.3.0, relative date ranges can include an extra day near the cutoff ([#14](https://github.com/tosumitdhaka/ccusage-dashboards/issues/14)).

## Explore your usage

- Compare input, output, cache reads and cache writes. Inspect a session to see its token count and estimated cost.
- Switch between daily, weekly, monthly and observed hourly trends. Build up to four custom charts grouped by provider, model or total.
- Move, resize or hide panels. Export and import layout settings without exporting your usage logs.

See [dashboard customization](docs/CUSTOMIZATION.md) and [migration and troubleshooting](docs/MIGRATION.md). To use a separate native `ccusage` executable, set `CCUSAGE_BIN` to its full path.

## Run from source

```sh
git clone https://github.com/tosumitdhaka/ccusage-dashboards.git
cd ccusage-dashboards
npm ci
npm start
```

The dashboard ships compiled JavaScript and has one direct runtime dependency, `ccusage`. The [adapter](src/node/ccusage-adapter.mts) requests daily, weekly, monthly and session reports grouped by agent. Edit the TypeScript in `src/client/` and `src/node/`, then run:

```sh
npm run check     # Type-check, build and validate JavaScript syntax
npm test          # Run unit and integration tests
npm run packcheck # Inspect the npm package contents without publishing
```

[TypeScript guide](docs/TYPESCRIPT.md) · [Publishing checklist](docs/PUBLISHING.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)
