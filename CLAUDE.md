# CLAUDE.md

Guidance for AI coding assistants working in this repo.

## What this is

Unwatched plans driving routes that avoid license plate reader (ALPR) cameras. There is no backend: an offline Python pipeline builds a routing graph per city, and the React app runs A* in a Web Worker in the browser. Each city's data is served as static JSON from `web/public/data/`.

## Layout

- `scripts/` — Python data pipeline (Overture roads, DeFlock/OSM cameras, graph build, city index). `cities.py` is the city registry.
- `web/` — Vite + React + TypeScript + MapLibre front end.
- `tests/` — pytest for the pipeline and the data contract across all cities.
- `docs/ROADMAP.md` — planned work.

## Commands

```bash
# Python pipeline
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pytest                                   # pipeline + data contract tests
./scripts/run_all.sh [city-slug ...]     # rebuild data

# Web
cd web
npm install
npm test                                 # vitest
npm run build                            # tsc + vite build (must pass before commit)
node ../scripts/verify_routing.mjs       # least-watched route really avoids cameras
```

## Rules

1. **Write the failing test first.** For any bug fix or feature, add or update a test that fails, then write the code that makes it pass. Do not change a test just to make it pass.
2. **Use npm, never pnpm or yarn.** The repo and the Render deploy are standardized on npm and `package-lock.json`. Do not create or commit `pnpm-lock.yaml` or `yarn.lock`.
3. **Keep test mocks in sync with the real API.** When you change a request (for example, adding a filter to the Photon geocoder call), update the mocks and fixtures in the same change, or the tests will pass against a shape the app no longer sends.
4. **Check mobile layouts.** Bottom bars, dialogs, and map attribution overlap easily on small screens. Check any UI change at phone width before calling it done.
5. **No backend.** Do not add a server, database, or cloud storage. Data ships as static JSON under `web/public/data/` and routing stays in the browser.
6. **Be honest about the camera data.** The camera layer is crowdsourced and incomplete. UI text says "known cameras" and never implies full coverage.
7. **Do not hand-edit generated data.** Files under `web/public/data/` come from the pipeline. Change the scripts and regenerate instead.
8. **Run `npm run build` and the tests before every commit.**