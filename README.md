# Chrome DevTools MCP for PELDRUN

A PELDRUN extension that wraps the official
[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
server, built by the Chrome team at Google. It connects your PELDRUN agent
to a live Google Chrome browser so it can inspect pages, automate
interactions, and run performance and debugging workflows through Chrome
DevTools.

> Upstream project: `chrome-devtools-mcp` by Google LLC, licensed Apache-2.0.
> This repository is a thin PELDRUN packaging wrapper (a config-only
> manifest); it does not modify the upstream server.

## Requirements

- Node.js `^20.19.0 || ^22.12.0 || >=23`
- Google Chrome (current stable) or Chrome for Testing
- npm

The server is launched with `npx -y chrome-devtools-mcp@1.15.0`; the npm
package is downloaded on first run. Chrome starts automatically the first
time a tool needs a browser.

## Installation

**From the PELDRUN Store (recommended):** once this entry is imported into
the [extensions catalog](https://github.com/peldrunai/peldrun-extensions-catalog),
open Store → Extensions → Catalog → Chrome DevTools → Install, then activate.

**Manual:** download the release ZIP and use
Store → Extensions → Upload MCP (.zip).

No API key or credentials are required.

## What your agent can do

| Category | Examples |
|---|---|
| Input automation | `click`, `fill`, `fill_form`, `hover`, `press_key`, `type_text`, `upload_file`, `drag` |
| Navigation | `navigate_page`, `new_page`, `list_pages`, `select_page`, `close_page`, `wait_for` |
| Debugging | `take_snapshot`, `take_screenshot`, `evaluate_script`, `list_console_messages`, `get_css_styles`, `lighthouse_audit`, `set_logpoints`, `screencast_start` |
| Network | `list_network_requests`, `get_network_request` |
| Performance | `performance_start_trace`, `performance_stop_trace`, `performance_analyze_insight` |
| Emulation | `emulate` (CPU/network/viewport/geolocation), `resize_page` |
| Memory | `take_heapsnapshot` (+ analysis tools with `--memoryDebugging`) |

Optional categories (off by default, enable via flags): network mocks,
extensions, third-party tools, WebMCP, PWA, WebAuthn. See the upstream
[tool reference](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md).

## Configuration

The default command is `npx -y chrome-devtools-mcp@1.15.0`. To customize
behavior, edit `command` in `extension/manifest.json` and re-release, e.g.:

- `--headless` — run Chrome without a visible window.
- `--isolated` — use a temporary user-data directory (clean profile per run).
- `--slim` — expose a reduced tool set for basic browser tasks.
- `--channel=canary|beta|dev|stable` — choose the Chrome channel.
- `--browserUrl=<url>` — connect to a running Chrome instance instead of launching one.
- `--executablePath=<path>` — use a custom Chrome binary.
- `--no-performance-crux` — disable Google CrUX field-data lookups.
- `--no-usage-statistics` — opt out of usage statistics.

Two privacy toggles are also exposed as optional environment variables in
the extension settings: `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS` and
`CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS` (set to `1` to enable the opt-out).

### Privacy note

Upstream collects usage statistics **by default** and performance tools may
send trace URLs to the Google CrUX API. Opt out with the flags/env vars above
if you prefer. Avoid signing into sensitive accounts in the automated
browser: its content is exposed to the MCP client.

## Version policy

This wrapper tracks the upstream version. To update:

1. Bump `command` to the new pinned version (e.g. `chrome-devtools-mcp@1.16.0`).
2. `python scripts/update_version.py 1.16.0`
3. Update `CHANGELOG.md`, commit, tag `v1.16.0`, push.

The release workflow rebuilds the ZIP, recomputes its SHA-256, regenerates
the catalog entry, and publishes both as release assets.

## Release & catalog publishing

```bash
python scripts/validate_manifest.py
python scripts/build_package.py --verify
git tag v1.15.0 && git push --follow-tags

The Release Extension workflow attaches the ZIP and
chrome_devtools-catalog-entry.json to the GitHub Release. Import it into
the catalog by running the catalog's "Import Extension to Catalog" workflow
with the entry URL — or set the CATALOG_IMPORT_TOKEN secret to dispatch the
import automatically.

Security
The catalog entry carries the SHA-256 of the exact published ZIP. PELDRUN
verifies it at install time and aborts on mismatch (supply-chain integrity).
