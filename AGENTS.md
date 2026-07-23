# AGENTS.md

## Cursor Cloud specific instructions

BGO Toolkit is a single-page, **client-only** web app (vanilla HTML/CSS/JS). There is no
backend, database, build step, package manager, or lockfile. Everything runs in the browser
and data is persisted to `localStorage` under the key `bgo_toolkit_v1`. Source files:
`index.html`, `style.css`, `app.js` (all logic lives in `app.js`).

### Running the app (dev)

Serve the repo root over HTTP and open it in a browser. `python3` and `node` are both
available in this environment.

```bash
python3 -m http.server 8080
# then open http://localhost:8080/index.html
```

Prefer serving over HTTP rather than opening via `file://` for consistent browser behavior.

### Lint / test / build

There is no lint config, test suite, or build tooling in this repo. "Build" is a no-op —
the static files are the deliverable. Validate changes by loading the app and exercising the
three views: Dashboard, Notepad Aplikasi BG, and Kalkulator Provisi.

### Gotchas

- App state lives entirely in `localStorage`. To test from a clean slate, clear site data /
  the `bgo_toolkit_v1` key in the browser.
- The app and its docs (`PRD.md`, `CONTEXT.md`, `RULES.md`) are in Indonesian; `RULES.md` is
  the source of truth for the provision calculator math.
- Export PNG and JSON backup are described in `PRD.md` but are **not implemented** yet.
