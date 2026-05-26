# 🚀 Appium UI Runner

> A **Claude Code skill** that scaffolds a full browser-based test runner UI into any **Appium 2 + WebdriverIO 9** Android project — in one command.

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet?logo=anthropic)](https://claude.ai/code)
[![Appium](https://img.shields.io/badge/Appium-2.x-purple)](https://appium.io)
[![WebdriverIO](https://img.shields.io/badge/WebdriverIO-9.x-orange)](https://webdriver.io)
[![Node.js](https://img.shields.io/badge/Node.js-16%2B-green)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📖 What Is This?

**Appium UI Runner** is a [Claude Code](https://claude.ai/code) skill. Instead of writing boilerplate server code by hand, you type one slash command in Claude Code and the entire runner is generated and wired into your project automatically.

Type `/appium-ui-runner` inside your project → Claude scaffolds everything → run `npm run ui:web` → open **http://localhost:3939** and control your entire Appium test suite from a beautiful browser UI.

No build tools. No framework dependencies. Just Node.js.

---

## ✨ Features at a Glance

| Category | What you get |
|---|---|
| **Test Tree** | Auto-parsed suite → describe → test hierarchy from your spec files |
| **Run granularity** | Run All / single suite / single describe block / single test |
| **`it.skip` override** | Skipped tests are un-skipped automatically for suite/Run All runs |
| **Device panel** | ADB device discovery, multi-device checkbox, sequential execution |
| **Live output** | Server-Sent Events stream with ANSI color rendering |
| **Step tracking** | Real-time WebdriverIO command steps with pass/fail icons |
| **Results tab** | Filterable pass/fail/skip summary; auto-switches when run completes |
| **Allure reports** | One-click generate + serve Allure HTML report inside the runner |
| **Dark / Light theme** | Toggle with a button; preference saved to `localStorage` |
| **Stop button** | Kills the WebdriverIO process immediately (Windows + Unix) |
| **TC naming** | Enforces `TC_MODULE_NNN` format on all `it()` titles |

---

## 🖥️ UI Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  Appium Test Runner    [Idle]   [Clear Results]   [View Report]   [theme]   │
├───────────────────┬──────────────────┬──────────────────────────────────────┤
│  DEVICES          │  STEPS           │  Output  |  Results                  │
│  -------------    │  ------------    │                                      │
│  [x] Pixel 7 Pro  │  TC_CWO_003      │  $ npx wdio run wdio.conf.js         │
│  [ ] Samsung S23  │  -------------   │  v  TC_CWO_001 (2.1s)                │
│                   │  v openApp       │  v  TC_CWO_002 (1.8s)                │
│  SUITES    > ALL  │  v click         │  ~  TC_CWO_003 running...            │
│  -------------    │  ~ waitForEl...  │                                      │
│  > Login     [8]  │                  │                                      │
│  v CWO      [12]  │                  │                                      │
│    - Create   [4] │                  │                                      │
│      TC_CWO_001 v │                  │                                      │
│      TC_CWO_002 v │                  │                                      │
│      TC_CWO_003 ~ │                  │                                      │
│    - Filter   [3] │                  │                                      │
│  > PPM       [9]  │                  │                                      │
└───────────────────┴──────────────────┴──────────────────────────────────────┘
```

---

## 📋 Requirements

| Requirement | Version |
|---|---|
| [Claude Code](https://claude.ai/code) | Latest |
| Node.js | 16+ |
| Appium | 2.x |
| WebdriverIO | 9.x |
| ADB | Any (on `PATH`) |
| Allure CLI *(for reports)* | `npm install -g allure-commandline` |

> **Note:** This skill adds the UI runner to an **existing** Appium + WebdriverIO project. If you need to scaffold the entire project from scratch, use the [`mobile-automation`](https://github.com) skill first.

---

## 📦 Installation

### Option A — Global (available in all your projects)

```bash
# 1. Clone this repo
git clone https://github.com/Pasindu123karu/appium-ui-runner.git

# 2. Copy into Claude Code's global skills folder

# Windows
xcopy /E /I appium-ui-runner "%USERPROFILE%\.claude\skills\appium-ui-runner"

# macOS / Linux
cp -r appium-ui-runner ~/.claude/skills/appium-ui-runner
```

### Option B — Project-local (shared with your whole team via git)

```bash
cd your-appium-project

# Clone directly into the project's .claude/skills folder
git clone https://github.com/Pasindu123karu/appium-ui-runner.git .claude/skills/appium-ui-runner
```

Everyone who clones your project gets the skill automatically — no extra setup needed.

### Verify installation

Open Claude Code in your project and type `/` — **`appium-ui-runner`** should appear in the autocomplete list.

---

## 🚀 How to Use This in Your Project

### Step 1 — Install the skill

Follow the [Installation](#-installation) steps above (Option A or B).

### Step 2 — Open your project in Claude Code

```bash
cd your-appium-project
claude .
```

### Step 3 — Run the skill

Type the following slash command in the Claude Code prompt:

```
/appium-ui-runner
```

Claude will automatically:

1. 🔍 **Discover** all `test/e2e/**/*.e2e.js` spec files in your project
2. 📝 **Create** `scripts/ui-server.js` — lightweight HTTP + SSE server
3. 🌐 **Create** `scripts/ui.html` — the full browser UI (no build step, no extra deps)
4. 📄 **Create** `scripts/open-report.js` — opens the Allure HTML report
5. 📦 **Update** `package.json` with all required npm scripts
6. ✅ **Audit** every spec file and fix `it()` titles to follow `TC_MODULE_NNN` naming

### Step 4 — Start the runner

```bash
npm run ui:web
```

A browser tab opens at **http://localhost:3939** automatically.

### Step 5 — Run your tests

| Action | How |
|---|---|
| Run everything | Click **Run All** in the toolbar |
| Run one suite | Click the ▶ play button next to a suite name |
| Run one describe group | Click the ▶ play button next to a describe block |
| Run a single test | Hover a test row → click the ▶ button that appears |
| Stop a run | Click the **Stop** button (kills the process immediately) |
| Generate Allure report | Click **View Report** → report opens in a new tab |
| Clear old results | Click **🗑 Clear Results** before a fresh run |

---

## ⚙️ Optional Configuration

### Change the port

The server runs on port `3939` by default. To change it, edit `scripts/ui-server.js`:

```js
const PORT = 4000; // ← change to any free port
```

Then restart `npm run ui:web` and open `http://localhost:4000`.

---

### Add a new spec file

Edit one line in `scripts/ui-server.js`:

```js
const SPEC_FILES = {
    Login:        'test/e2e/login.e2e.js',
    CWO:          'test/e2e/cwo.e2e.js',
    'CWO Filter': 'test/e2e/cwo-filter.e2e.js',  // ← add here
};
```

Restart `npm run ui:web`. No other changes needed.

---

### Multi-device testing

Connect multiple Android devices via ADB. The **Devices** panel in the sidebar lists all connected devices automatically. Check multiple devices → the same test run executes sequentially on each one.

Your `wdio.conf.js` can read the device passed by the runner:

```js
// wdio.conf.js
capabilities: [{
    'appium:deviceName':        process.env.DEVICE_NAME      || 'your-default-device',
    'appium:platformVersion':   process.env.PLATFORM_VERSION || '13',
}]
```

---

### Allure reporting *(optional)*

Install Allure CLI once:

```bash
npm install -g allure-commandline
```

Then use the buttons built into the runner:

| Button | What it does |
|---|---|
| **View Report** | Runs `allure generate` and opens the report in a new tab |
| **🗑 Clear Results** | Wipes `reports/allure-results/` for a clean slate |

Or use the npm scripts directly:

```bash
npm run allure-generate   # generate report from results
npm run allure-open       # open the generated report
npm run allure            # generate + open in one step
npm run report:html       # open the last generated HTML report
```

---

### Step tracking integration *(optional)*

To see real-time WebdriverIO command steps in the **Steps panel**, post step events from your `wdio.conf.js` hooks:

```js
// wdio.conf.js
afterCommand(commandName, args, result, error) {
    const payload = {
        type: 'cmdEnd',
        id:     commandName + Date.now(),
        passed: !error,
        error:  error ? error.message : null,
    };
    require('http')
        .request({ method: 'POST', hostname: 'localhost', port: 3939, path: '/api/step' }, () => {})
        .end(JSON.stringify(payload));
}
```

Without this, the runner still works fully — you just won't see the per-command step panel.

---

### Dark / Light theme *(optional)*

Click the ☀️/🌙 button in the top-right toolbar to toggle between dark and light mode. The preference is saved to `localStorage` and restored on next open.

---

## 🏷️ TC Naming Convention

The skill enforces this format on every `it()` title:

```
TC_<MODULE>_<NNN>: <human readable description>
```

| Part | Rule |
|---|---|
| `TC_` | Literal prefix — always required |
| `<MODULE>` | Uppercase abbreviation matching the spec (LOGIN, CWO, PPM…) |
| `_<NNN>` | Zero-padded 3-digit number, sequential within the file from `001` |
| `: ` | Colon + space separator |
| description | Sentence case, describes what the test verifies |

**Examples:**

```js
it('TC_LOGIN_001: Valid credentials navigate to the dashboard', async () => { ... });
it('TC_CWO_007: Create a new CWO and verify CWO number and NEW status in header', async () => { ... });
it('TC_PPM_003: PPM list items are visible after filter is applied', async () => { ... });
```

> Tests without this format won't show ✓/✗ status icons in the browser UI.

---

## 📁 Repository Structure

```
appium-ui-runner/
├── SKILL.md                  ← Claude Code skill instructions (read by Claude)
├── README.md                 ← This file
└── references/
    ├── ui-server.md          ← ui-server.js template (verbatim)
    └── ui-html.md            ← ui.html template (verbatim)
```

**What gets generated in your project:**

```
your-project/
├── scripts/
│   ├── ui-server.js          ← HTTP + SSE server (Node.js, no deps)
│   ├── ui.html               ← Browser UI (single file, no build)
│   └── open-report.js        ← Opens the Allure HTML report
└── package.json              ← Updated with ui:web, allure scripts
```

---

## ⚙️ Generated npm Scripts

| Script | What it does |
|---|---|
| `npm run ui:web` | Start the runner at http://localhost:3939 |
| `npm run report:html` | Open the last-generated Allure HTML report |
| `npm run allure-generate` | Generate Allure report from results |
| `npm run allure-open` | Open the Allure report in a browser |
| `npm run allure` | Generate + open in one step |

---

## 🛠️ How It Works

### Server (`ui-server.js`)

A plain Node.js `http.createServer` — zero npm dependencies, zero build step.

| Endpoint | Purpose |
|---|---|
| `GET /` | Serves `ui.html` |
| `GET /api/suites` | Returns the parsed test tree (suite → describe → tests) |
| `GET /api/devices` | Runs `adb devices` and returns connected device info |
| `GET /api/stream` | SSE stream — sends live `stdout`/`stderr` from WebdriverIO |
| `POST /api/run` | Spawns `node wdio.js run wdio.conf.js --spec <tmp>` |
| `POST /api/stop` | Kills the WebdriverIO process (`taskkill /F /T` on Windows) |
| `POST /api/step` | Receives real-time step events from the wdio reporter |
| `POST /api/report` | Runs `npm run allure-generate` and serves the output |
| `POST /api/clean-results` | Wipes `reports/allure-results/` |
| `GET /report/*` | Serves the static Allure report inline |

### Temp spec wrapper

When you click **Run Suite** or **Run All**, the server writes a temporary file (`.wdio_ui_tmp.js`) that patches `global.it` and `global.it.skip` so that skipped tests run as normal tests and appear in Allure. For a single-test or describe-group run, the wrapper selects only the target tests while still running `before`/`after` hooks. The temp file is cleaned up automatically after each run.

### Multi-device execution

If you select multiple devices in the sidebar, the server queues them and calls `spawnForDevice()` sequentially, passing `DEVICE_NAME` and `PLATFORM_VERSION` as environment variables to each wdio run.

### SSE resilience

The browser reconnects to `/api/stream` automatically (up to 6 retries with exponential back-off) if the tab is refreshed mid-run. A 20-second heartbeat keeps the connection alive during long Appium sessions.

---

## 🧪 Supported Project Layout

```
your-project/
├── package.json
├── wdio.conf.js
├── wdio.js
└── test/
    └── e2e/
        ├── login.e2e.js
        ├── cwo.e2e.js
        └── ppm.e2e.js
```

If your layout differs, update the `SPEC_FILES` map in `scripts/ui-server.js` to point at the correct paths.

---

## ❓ FAQ

**Q: Does this work on macOS / Linux?**
Yes. The server uses `process.platform` to select the correct kill command and browser-open command.

**Q: Can I add it to a project that already has custom scripts in `package.json`?**
Yes. The skill merges only the new keys — it never removes or overwrites existing scripts.

**Q: What if my spec files don't follow the `TC_MODULE_NNN` format?**
The skill audits and fixes them automatically. Existing valid TC IDs are never renumbered.

**Q: Do I need Allure installed?**
Only for the **View Report** and **allure** scripts. The runner itself (launching tests, live output, step tracking, results tab) works without Allure.

**Q: Can I run it without Claude Code after setup?**
Yes. Once the files are generated, the runner is just `npm run ui:web` — no Claude dependency at runtime.

---

## 🤝 Contributing

Pull requests are welcome! To contribute:

1. Fork this repo
2. Make your changes to `SKILL.md`, `references/ui-server.md`, or `references/ui-html.md`
3. Test by running `/appium-ui-runner` in a real Appium + WebdriverIO project
4. Open a PR describing what you changed and why

---

## 📄 License

MIT — see [LICENSE](LICENSE) for details.

---

<div align="center">

Built with ❤️ for mobile QA engineers who deserve a better test runner.

**Created by [Pasindu Karunarathne](https://github.com/Pasindu123karu)**

**[Appium](https://appium.io)** · **[WebdriverIO](https://webdriver.io)** · **[Claude Code](https://claude.ai/code)**

</div>
