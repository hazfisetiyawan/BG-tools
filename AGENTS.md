# AGENTS.md

## Cursor Cloud specific instructions

BGO Toolkit is a single, static, client-only web app — plain `index.html`, `app.js`,
and `style.css` with no build step, no `package.json`, no backend, and no external
services. All state is persisted in the browser's `localStorage` (key `bgo_toolkit_v1`).

### Running the app (development)

There are no dependencies to install. Serve the repo root as static files and open it
in a browser:

```bash
python3 -m http.server 8080   # then open http://localhost:8080/index.html
```

Node 22 is also available (`npx --yes serve -l 8080`) if you prefer. Opening
`index.html` directly via `file://` mostly works but a static HTTP server is the
standard dev workflow.

### Lint / test / build

- No linter, no automated test suite, and no build system are configured in this repo.
- "Testing" is manual: open the app in a browser and exercise the three views
  (Dashboard, Notepad Aplikasi BG, Kalkulator Provisi).

### Notes / gotchas

- App data lives entirely in `localStorage`; to reset to a clean state, clear the
  `bgo_toolkit_v1` key (or use the browser's clear-site-data). Reloading preserves data.
- Business rules for provision calculation are documented in `RULES.md`; product
  context is in `CONTEXT.md` and `PRD.md`.
- `PRD.md` documents some features (Export PNG, JSON backup/import) that are not yet
  implemented in `app.js`/`index.html`.
