# Development & Contributing

Contributions are welcome! Whereabouts is a single Home Assistant add-on with a FastAPI/Python backend and a zero-framework TypeScript + MapLibre GL frontend, plus region tooling and a Cloudflare Worker.

- **Repository:** [github.com/MS2620/whereabouts](https://github.com/MS2620/whereabouts)
- **License:** MIT

---

## Repository layout

| Path | Purpose |
|---|---|
| `repository.yaml` | Home Assistant add-on repository descriptor (`Whereabouts`). |
| `addons/whereabouts/` | Unified Home Assistant add-on: `config.yaml`, `build.yaml`, `Dockerfile`, `run.sh`, Python backend, TypeScript frontend, tests. |
| `addons/whereabouts/backend/` | FastAPI dual-listener backend (`ui_api.py` on `8099`, `ingest_api.py` on `8125`), SQLAlchemy/Alembic SQLite store, trip state machine, Valhalla client & subprocess manager, map manager, HA/MQTT integration. |
| `addons/whereabouts/frontend/` | TypeScript + MapLibre GL + `pmtiles` SPA built with Vite (`base: "./"` for Ingress). |
| `cloud/worker/` | Cloudflare Worker region catalog & rate-limited dispatch relay (`src/index.js`, `wrangler.toml`, `src/allowed_regions.json`). |
| `.github/workflows/build-addon.yml` | Runs tests/checks on push/PR and builds multi-arch GHCR images (`amd64`, `aarch64`) on `v*` tags or `workflow_dispatch`. |
| `.github/workflows/build-region.yml` | Builds regional Valhalla archives from Geofabrik PBFs and merges `regions.json` into the `catalog` GitHub Release. |
| `tools/` | Catalog sync (`sync_allowed_regions.py`), CI region publisher (`ci/build_and_publish_region.py`), PowerShell/WSL manual tile tooling, smoke/validation scripts. |
| `screenshots/` | Showcase PNGs, the 30-second `promo.webp` demo, and logo assets. |
| `addons/valhalla_gb/` | Retired 1.x companion add-on, no longer offered in the store (`DOCS.md` retained for deprecation notices only). |

### Add-on backend files

| File | Role |
|---|---|
| `main.py` | Two uvicorn listeners + finalisation worker, signal handling, startup sequence (Valhalla → zone sync → trip recovery → serve). |
| `config.py` | `/data/options.json` parsing, env overrides, range clamping, legacy `roadtrack.db` detection. |
| `models.py`, `db.py`, `migrations/` | SQLAlchemy models, async SQLite engine with WAL pragmas, Alembic migrations (`0001_initial`). |
| `security.py` | 256-bit token generation (`token_urlsafe(32)`), SHA-256 hashing, constant-time compare, reading the token from a Bearer or Basic header. |
| `parsers.py` | Overland GeoJSON / OwnTracks JSON normalization. |
| `prefilter.py` | Accuracy gate, teleport guard, future-timestamp guard, parked starburst suppression. |
| `state_machine.py` | `PARKED` / `MOVING` / `DWELL_PENDING` / `FINALISING` transitions, travel mode handling. |
| `travel_mode.py` | Per-fix travel mode inference (`auto` / `bicycle` / `pedestrian`). |
| `pipeline.py` | Ingest → persist → transitions → live matching → place events → HA events. |
| `worker.py` | Trip finalisation queue (trim, full match, counters, trip-ended event). |
| `recovery.py` | Startup recovery: requeue finalising trips, close stale active trips. |
| `store.py` | Queries and serialisers (token hashes never leave the DB layer). |
| `runtime.py` | Shared engine/sessions, WebSocket fan-out, zone sync (5-minute interval), matching defaults, effective mode resolution. |
| `matching.py` | `live_match()` / `match_trip()` against Valhalla; API key modes and redaction. |
| `valhalla_manager.py` | Built-in Valhalla config generation, process lifecycle, health check/watchdog. |
| `map_manager.py` | Region installation (hosted/cloud build/local), PMTiles extraction, manual uploads, cloud build consent. |
| `ha.py` | `fetch_zones()` / `publish_device()` / `fire_event()` (Core API + Supervisor-discovered MQTT). |
| `integration.py` | Lazy adapters swappable via `WHEREABOUTS_*_MODULE` for tests. |
| `ingest_api.py` | Port `8125`: `POST /ingest/overland`, `POST /ingest/owntracks`, `GET /health`. |
| `ui_api.py` | Port `8099`: Ingress guard, live/ws/trips/devices/maps APIs, PMTiles range serving, static UI. |
| `provision.py` | Optional local CLI (`python -m backend.provision <name>`) to create a device from the add-on log — not for live HAOS use (logs a token). |
| `regions_catalog.py` + `data/geofabrik_regions.json` | 191-region catalog loader. |

---

## Backend contracts (important when changing code)

- Timestamps are **UTC Unix seconds (ints)**, IDs are ints, JSON columns are decoded before serialization.
- `backend.matching` (called via `backend.integration.MatchingClient`):
  - `live_match(points, options) -> dict` with `last_snapped_lat/lon`, `last_bearing`, `last_road_name`, `speed_limit_mph`, `trail` (`[[lon, lat], ...]`).
  - `match_trip(points, options) -> {"trip", "edges", "events", "points"}`; `points` preserves input order and adds `speed_limit_mph` stored on raw points for the speed-vs-limit chart.
  - Errors raise; the worker marks a trip `match_failed`, releases the device to `PARKED`, and the UI's **Re-match** retries.
- `backend.ha` (through `HaClient`): `fetch_zones()` returns `None` when HA is unreachable (an outage must never delete stored places), `[]` when HA answered with no zones. `publish_device()` and `fire_event()` are best-effort and never break ingestion.
- Ingestion response of `/ingest/overland`: `{result: "ok", stored, valid, rejected, trips_started, trips_finished}`. Overland never deletes a batch without that `"ok"`. Never add `set`, `geocode`, or `error` keys.
- Ingestion response of `/ingest/owntracks`: `[]`, the list of messages OwnTracks expects. Anything but a 2xx blocks the phone's queue, so messages of no use here are accepted too.
- `tests/test_matching_contract.py` drives the real matcher through its `http_transport` option (no Valhalla needed); `tests/test_matching_valhalla.py` replays captured 3.9.3 responses.

---

## Running locally for development

### 1. Backend (Python 3.12+)

```sh
cd addons/whereabouts
python -m pip install -r requirements.txt
python -m pip install pytest pytest-asyncio pyyaml
```

Run the backend directly on your workstation without Home Assistant Supervisor or local Valhalla:

```sh
export WHEREABOUTS_DATA_DIR=/tmp/whereabouts-dev
export WHEREABOUTS_DB=/tmp/whereabouts-dev/whereabouts.db
export WHEREABOUTS_ENFORCE_INGRESS_GUARD=0
export WHEREABOUTS_DISABLE_VALHALLA_PROC=1
export WHEREABOUTS_STATIC_DIR="$(pwd)/frontend/dist"
# Optional deterministic fakes instead of live HA / Valhalla:
export WHEREABOUTS_MATCHING_MODULE=tests.fakes.fakematching
export WHEREABOUTS_HA_MODULE=tests.fakes.fakeha

python -m backend.main
```

On Windows PowerShell:

```powershell
$env:WHEREABOUTS_DATA_DIR = "C:\Temp\whereabouts-dev"
$env:WHEREABOUTS_DB = "C:\Temp\whereabouts-dev\whereabouts.db"
$env:WHEREABOUTS_ENFORCE_INGRESS_GUARD = "0"
$env:WHEREABOUTS_DISABLE_VALHALLA_PROC = "1"
$env:WHEREABOUTS_STATIC_DIR = "$PWD\frontend\dist"
python -m backend.main
```

Build the UI first (`cd frontend && npm ci && npm run build`) so `WHEREABOUTS_STATIC_DIR` has an `index.html`; otherwise `GET /` returns a JSON notice instead of the app.

### 2. Frontend (Node 22+)

```sh
cd addons/whereabouts/frontend
npm ci
npm run build        # tsc --noEmit && vite build -> frontend/dist/
npm run dev          # Vite dev server convenience (does not proxy backend API)
```

`vite.config.ts` sets `base: "./"`, so built assets use relative URLs and work under any Home Assistant Ingress subpath. The build also emits a network-only `sw.js` and `manifest.webmanifest`.

---

## Environment overrides

All optional; defaults match HA:

| Variable | Default | Purpose |
|---|---|---|
| `WHEREABOUTS_DATA_DIR` | `/data` | Data root |
| `WHEREABOUTS_DB` | `$DATA/whereabouts.db` | Database path |
| `WHEREABOUTS_OPTIONS` | `/data/options.json` if present | Options file |
| `WHEREABOUTS_STATIC_DIR` | `<add-on>/static` (`/app/static` in the image) | Built UI |
| `WHEREABOUTS_PMTILES_PATH` / `WHEREABOUTS_VALHALLA_URL` / `WHEREABOUTS_UNITS` | as `config.yaml` | Per-option env overrides |
| `WHEREABOUTS_VALHALLA_MODE` / `WHEREABOUTS_MAP_MODE` / `WHEREABOUTS_TILES_TAR` / `WHEREABOUTS_CATALOG_URL` / `WHEREABOUTS_WORKER_URL` | as options | Additional option overrides |
| `WHEREABOUTS_UI_PORT` / `WHEREABOUTS_INGEST_PORT` / `WHEREABOUTS_HOST` | `8099` / `8125` / `0.0.0.0` | Listener binding |
| `WHEREABOUTS_INGRESS_TRUSTED_IPS` / `WHEREABOUTS_ENFORCE_INGRESS_GUARD` | see Ingress guard | UI source allow-list |
| `WHEREABOUTS_MATCHING_MODULE` / `WHEREABOUTS_HA_MODULE` | `backend.matching` / `backend.ha` | Swap adapters (tests use `tests.fakes.*`) |
| `WHEREABOUTS_HA_URL` / `WHEREABOUTS_SUPERVISOR_URL` | `http://supervisor/core` | Core API proxy / Supervisor root |
| `WHEREABOUTS_MQTT_DISCOVERY_PREFIX` | `homeassistant` | MQTT Discovery prefix |

`SUPERVISOR_TOKEN` (injected by Supervisor) enables zone sync, events, and MQTT; without it those calls are skipped and everything else works.

---

## Tests and verification suite

Run these locally before opening a pull request (matching `.github/workflows/build-addon.yml`):

```sh
# 1. Full backend test suite (no network or HA needed)
cd addons/whereabouts
python -m pytest

# 2. Optional end-to-end smoke scripts (bind ports 18099/18125 and 19699/19725)
python -m tests.smoke_dual_listener
python -m tests.smoke_real_matcher

# 3. Frontend type-check & bundle
cd frontend && npm ci && npm run build && cd ../..

# 4. Catalog sync, syntax & Phase 0 checks (from repo root)
python tools/sync_allowed_regions.py --check
node --check cloud/worker/src/index.js
python -m py_compile tools/ci/build_and_publish_region.py
python -I tools/validate_phase0.py
```

The smoke scripts boot real uvicorn sockets on fixed loopback ports and print a JSON summary; uvicorn may print cancellation tracebacks during teardown that can be ignored.

### Local Docker build

```sh
cd addons/whereabouts
docker build -t whereabouts:local .
```

The Dockerfile uses `node:22-slim` to build the frontend, then installs runtime deps and the backend on `ghcr.io/valhalla/valhalla-scripted:3.9.3` (pinned via `build.yaml`). It also downloads and verifies `go-pmtiles` `1.31.2` binaries per architecture.

---

## HTTP surface summary

### UI listener (`8099`, behind Ingress)

The listener answers only requests whose **TCP peer** is Home Assistant Ingress (`172.30.32.2`) or loopback. `8099` is not a published host port; `X-Forwarded-For` is not trusted (`proxy_headers=False`). `X-Ingress-Path` is stripped for HTTP and WebSocket upgrades.

| Method | Path | Notes |
|---|---|---|
| GET | `api/live` | `{devices:[safe device + speed_limit_mph + trail], places, units}` |
| WS | `ws` | Full snapshot on connect and every change |
| GET | `api/trips?device_id=&date=YYYY-MM-DD` | UK local date (`Europe/London`, DST-aware); no date = latest 200 per device |
| GET | `api/trips/{id}` | `{trip, edges, events, points}`; falls back to raw cleaned path when no matched polyline stored |
| POST | `api/trips/{id}/rematch` | Re-runs matching in the request (can take seconds); returns refreshed detail |
| POST | `api/devices` | `{name}` → `{id, token}`; token shown once; `409` on duplicate name |
| POST | `api/devices/{id}/rotate-token` | `{id, token}`; old token stops immediately; history kept; `404` if gone |
| DELETE | `api/devices/{id}` | `204`; removes a never-used device and its token; `409` if data exists; `404` if already gone |
| GET | `gb.pmtiles` | Static archive with HTTP Range (`206`/`416`); `404` when not installed |

Additional UI map/settings endpoints exist for live map/routing configuration, region install/extract jobs, cloud build status, and uploads; the frontend calls them via relative URLs.

### Ingestion listener (`8125`, published)

`POST /ingest/overland`, `POST /ingest/owntracks` (per-device token as `Authorization: Bearer` or as the password of HTTP Basic, constant-time compare against stored hashes), `GET /health`. No UI or read endpoints exist here, and no ingest routes exist on `8099`.

---

## Region catalog and Worker changes

- The 191 supported extracts live in `addons/whereabouts/backend/data/geofabrik_regions.json` (loaded by `backend/regions_catalog.py`).
- After editing that file, regenerate the Worker allow-list:

  ```sh
  python tools/sync_allowed_regions.py
  ```

  CI runs `python tools/sync_allowed_regions.py --check` and fails if they drift.

### Worker overview (`cloud/worker/`)

The Worker is a public, rate-limited relay for the "build me a region" flow:

1. `GET /catalog` serves the merged region catalog (60 s cache).
2. `POST /request` with `{"region_id": "europe/portugal"}` returns `200 ready`, `202 building` (deduplicated), `202 queued` (after dispatch, with ETA), or `429` if rate-limited.
3. `GET /status/<region-id>` returns `ready` / `building` / `queued` / `not_built`.
4. `GET /` or `GET /health` is a liveness probe.

The Worker holds no user data. `GITHUB_TOKEN` is a Worker secret (`wrangler secret put GITHUB_TOKEN`), never in `wrangler.toml`. Vars configured in `wrangler.toml`: `GITHUB_REPO`, `CATALOG_URL`, `MAX_GLOBAL_PER_HOUR`, `MAX_IP_PER_HOUR`. Deploy with `wrangler deploy` from `cloud/worker/`. Optional `RATE_LIMIT_KV` gives exact counters; without it Cache API counters are per-colo. See `cloud/worker/README.md` for full deployment, seeding (`gh workflow run build-region.yml -f seed_popular=true`), and optional R2/B2 >2 GB storage details.

---

## Publishing pre-built GHCR images

1. Bump `version` in `addons/whereabouts/config.yaml` (and the Dockerfile `io.hass.version` label / `run.sh` if applicable) and push to `main`.
2. Push a matching Git tag (e.g. `git tag v2.0.7 && git push --tags`) or manually trigger **Actions → Build add-on**.
3. The `publish-addon` job builds `linux/amd64` and `linux/arm64` images and pushes `ghcr.io/<owner>/whereabouts-amd64:<version>` + `ghcr.io/<owner>/whereabouts-aarch64:<version>` (plus `:latest`).
4. For first-time setup on a fork, make both packages **Public** under **GitHub Packages** so Home Assistant installs can pull without authentication.

---

## Manual tile tooling (`tools/`)

`tools/README.md` documents asset-builder scripts (Windows + Docker Desktop/WSL2) for building custom Great Britain Valhalla archives (`build_gb_tiles.ps1`), extracting `gb.pmtiles` (`extract_gb_pmtiles.ps1`), container smoke tests (`test_container.ps1`), and Valhalla latency/response validation (`smoke_test_valhalla.*`, `validate_phase0.py`). Notes:

- These tools run on a **builder PC** with 16 GB+ RAM and ~40 GB free disk, not on an 8 GB HAOS host.
- Builds pin `ghcr.io/valhalla/valhalla-scripted:3.9.3` and `go-pmtiles` `1.31.2`.
- Outputs are copied to `/share/valhalla/valhalla_tiles.tar` and `/share/whereabouts/gb.pmtiles` (legacy/manual paths read by Whereabouts), or uploaded via **Maps & Routing → Advanced settings**.
- `sync_allowed_regions.py` syncs the region list to the Worker; `ci/build_and_publish_region.py` is the CI publisher used by `build-region.yml`.

---

## Pull request checklist

- [ ] Backend tests pass (`python -m pytest` inside `addons/whereabouts`).
- [ ] Frontend builds cleanly with zero TypeScript errors (`npm run build`).
- [ ] If `geofabrik_regions.json` changed, `python tools/sync_allowed_regions.py --check` passes.
- [ ] Relative asset/fetch URLs in `frontend/` work unchanged under a Home Assistant Ingress subpath (no leading `/` API calls).
- [ ] No real locations, hostnames, bearer tokens, API keys, logs, or `.db` files in commits or screenshots.
- [ ] Update docs (`README.md` / wiki pages) when user-facing behavior or configuration changes.

---

## Related pages

- [Installation](Installation) — add-on install and options.
- [Maps-and-Routing](Maps-and-Routing) — user-facing map/routing behavior.
- [Privacy-and-Security](Privacy-and-Security) — security model and ingress guard.
