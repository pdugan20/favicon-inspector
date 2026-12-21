# favicon-inspector

[![CI](https://github.com/pdugan20/favicon-inspector/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/pdugan20/favicon-inspector/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/pdugan20/favicon-inspector)](LICENSE)

Inspect what Google's favicon services serve and cache for a set of domains, and flag the icons that come back wrong.

## Quick start

Requires the Node.js version in `.nvmrc` or newer.

```bash
git clone https://github.com/pdugan20/favicon-inspector.git
cd favicon-inspector
npm install
npm start
```

Each run writes timestamped HTML and JSON reports to `reports/`, updates `latest.html` and `latest.json`, and grades every icon `OK`, `WARN`, or `ALERT`.

## Common commands

```bash
npm start                            # capture a snapshot
npm start -- --compare latest        # capture, then diff against the previous run
npm start -- --domains a.com,b.com   # override the configured domains
npm start -- --fail-on alert         # exit 2 if any icon alerts (for CI/cron)
npm start -- --help                  # show all options and exit codes
```

## Configuration

Domains come from [`favicon-inspector.config.json`](favicon-inspector.config.json). Set `expected` to `opaque` when a domain legitimately uses a solid tile; this suppresses black-background alerts. Sizes, endpoints, and fetch limits live in [`src/config.ts`](src/config.ts).

## Development

The synthetic TLS regression fixtures require `openssl` on PATH; they generate temporary test-only keys and remove them after the tests.

```bash
npm test                # run the test suite
npm run lint            # run ESLint
npm run type-check      # type-check without emitting
npm run build           # compile the CLI to dist/
```

The manual [favicon monitor workflow](.github/workflows/favicon-monitor.yml) captures a snapshot with `--fail-on alert` and retains its reports as workflow artifacts for 30 days.
