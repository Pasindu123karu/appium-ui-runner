---
name: appium-ui-runner
description: Add the browser-based UI test runner to an existing Appium+WebdriverIO project. Creates scripts/ui-server.js, scripts/ui.html, scripts/open-report.js, updates package.json scripts, and enforces TC_MODULE_NNN naming in spec files.
version: 4.0.0
---

# Appium UI Runner Setup

> Full file templates are in `references/ui-server.md` and `references/ui-html.md`.

---

## Step 1 — Discover the project

Before writing any files:

1. Read `package.json` — check if `ui:web` already exists (skip writing if so, unless user explicitly re-runs).
2. Glob `test/e2e/**/*.e2e.js` — collect all existing spec files.
3. Derive the suite name for each: strip path and `.e2e.js`, title-case or uppercase short names.
   - `login.e2e.js` → `Login`
   - `cwo.e2e.js` → `CWO`
   - `ppm.e2e.js` → `PPM`
   - `dashboard.e2e.js` → `Dashboard`
   - `my-module.e2e.js` → `MyModule`

---

## Step 2 — Write the runner scripts

Create these three files:

| File | Source |
|------|--------|
| `scripts/ui-server.js` | Template in `references/ui-server.md` → `### ui-server.js` |
| `scripts/ui.html` | Template in `references/ui-html.md` → `### ui.html` |
| `scripts/open-report.js` | Inline template below |

### Populating SPEC_FILES in ui-server.js

In the template, replace the `SPEC_FILES` placeholder block with one entry per discovered spec file:

```js
const SPEC_FILES = {
    Login: 'test/e2e/login.e2e.js',
    CWO:   'test/e2e/cwo.e2e.js',
    // ... one line per spec file found in Step 1
};
```

Keep the key short and readable — this is what appears as the suite label in the browser UI.

### scripts/open-report.js (write verbatim)

```js
'use strict';
const path = require('path');
const { existsSync } = require('fs');
const { execSync } = require('child_process');

const file = path.resolve(__dirname, '../reports/html-reports/report.html');

if (!existsSync(file)) {
    console.error('\n  No report found. Run tests first:\n  npm test\n');
    process.exit(1);
}

console.log(`\n  Opening: ${file}\n`);
execSync(`start "" "${file}"`, { shell: true });
```

---

## Step 3 — Update package.json

Merge these entries into the existing `scripts` object. Never remove or overwrite existing scripts.

```json
"ui:web":          "node scripts/ui-server.js",
"report:html":     "node scripts/open-report.js",
"allure-generate": "npx allure generate --clean --output reports/allure-report reports/allure-results",
"allure-open":     "npx allure open reports/allure-report",
"allure":          "npm run allure-generate && npm run allure-open"
```

The `allure-generate` script is required by the server's `/api/report` endpoint (called by the View Report button).

Read `package.json`, add the keys, write it back. Preserve formatting and all existing content.

---

## Step 4 — Audit and fix spec files

Read each spec file found in Step 1. Apply the two rules below. Only edit lines that violate the rules — do not reformat or refactor surrounding code.

### Rule 1 — describe() names

The **outer** `describe` is the suite title (e.g. `describe('CWO E2E Tests', ...)`). Keep it as-is.

**Inner** `describe` blocks must have short, meaningful section names that reflect what the group tests:

| Good | Bad |
|------|-----|
| `'Navigation'` | `'test group 1'` |
| `'Create'` | `'TC_CWO'` |
| `'Validation'` | `'suite'` |
| `'Filter & List'` | `''` (empty) |

If an inner describe name is already clear and meaningful, leave it unchanged.

### Rule 2 — it() titles must follow TC_MODULE_NNN format

Every `it()` title MUST match this pattern exactly:

```
TC_<MODULE>_<NNN>: <human readable description>
```

- `TC_` — literal prefix
- `<MODULE>` — uppercase module abbreviation matching the spec file (LOGIN, CWO, PPM, etc.)
- `_<NNN>` — zero-padded 3-digit number, sequential within the file starting at 001
- `: ` — colon then space
- description — sentence case, describes what the test verifies

**Examples:**
```js
it('TC_LOGIN_001: Valid credentials navigate to the dashboard', async () => {
it('TC_CWO_007: Create a new CWO and verify CWO number and NEW status in header', async () => {
it('TC_PPM_003: PPM list items are visible after filter is applied', async () => {
```

**What to fix:**
- `it('should navigate to login')` → `it('TC_LOGIN_001: Navigate to the login page')`
- `it('TC_LOGIN_1: ...')` → `it('TC_LOGIN_001: ...')` (pad to 3 digits)
- `it('login test')` → `it('TC_LOGIN_001: ...')`

**Do NOT renumber** existing valid TC IDs unless there are true duplicates. Only assign new numbers to `it()` blocks that have no TC ID at all.

---

## Step 5 — Print next steps

After all files are written and package.json is updated:

```
UI runner added successfully.

Start the runner:
  npm run ui:web          → opens http://localhost:3939

Controls:
  Run All             — runs every suite (it.skip tests are also executed)
  Suite play button   — runs one spec file (it.skip tests are also executed)
  Describe play btn   — runs that describe group
  Test play button    — runs that single TC
  View Report button  — generates Allure report and opens it in a new tab
  Clear Results       — wipes reports/allure-results/ and reports/allure-report/ before a fresh run

To add a new spec file later:
  → Add one line to SPEC_FILES in scripts/ui-server.js
  → Restart npm run ui:web  (no other changes needed)
```

---

## Key rules

- Never touch `scripts/run.js` — the CLI runner is a separate script.
- `ui-server.js` uses `parseSpecFile()` to discover tests at startup. The `SPEC_FILES` map is the only thing that needs updating when new spec files are added.
- TC IDs (`TC_MODULE_NNN`) are required for pass/fail icon tracking in the browser UI. Tests without the prefix won't show status indicators.
- Always write `ui.html` verbatim from the template — never hand-write it or partially generate it.
- `ui-server.js` spawns wdio directly via `node wdio.js` (no shell) so special characters in TC IDs work correctly on Windows.
- When running a suite or Run All, `it.skip` tests are automatically un-skipped via a temp wrapper spec (`.wdio_ui_tmp.js`) so they appear in Allure as executed. The temp file is cleaned up automatically after each run.
- When running a single TC or a describe group, a temp wrapper selects only the target tests — the suite `before`/`after` hooks still run.
- The SSE stream reconnects automatically (up to 6 attempts with backoff) if the browser tab is refreshed mid-run. A 20-second heartbeat keeps the connection alive during long Appium sessions.
- Output is RAF-buffered and trimmed at ~400 KB to prevent memory issues on long runs.
- **Device panel**: the sidebar shows ADB-connected devices. The first device is auto-selected. Tests run against all checked devices sequentially, passing `DEVICE_NAME` and `PLATFORM_VERSION` env vars to wdio for each.
- **View Report button**: calls `POST /api/report` → runs `npm run allure-generate` → serves the static report at `/report/`. Disabled while tests are running. Shows a spinner while generating.
- **Clear Results button**: calls `POST /api/clean-results` → runs `npm run clean-allure` to wipe `reports/allure-results/`. Returns HTTP 409 if a run is in progress. Disabled while tests are running. Shows a spinner while clearing.
- **Results tab**: automatically switches to Results when a run finishes. Tests blocked by a `before all` hook failure are correctly shown as failed (not silently dropped) — they are marked fail in `testStatus` and added to `runResults` when the run exits non-zero.
