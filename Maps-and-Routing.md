# Maps and Routing

Whereabouts separates **what the map looks like** (visual basemap) from **how trips are matched to roads** (routing/map-matching engine). Both are configured live from the **Maps & Routing** panel (globe icon) inside the Whereabouts UI — no add-on restart required.

<p align="center">
  <img src="https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/maps-routing.png" alt="Maps & Routing panel showing online/offline map choices and local road matching" width="900">
</p>

---

## 1. Map display

| Mode | What it uses | When to choose it |
|---|---|---|
| **Online** | Worldwide vector tiles from **OpenFreeMap**, loaded directly by your browser. You can also configure a custom MapLibre style JSON URL under **Advanced settings**. | Instant worldwide coverage with zero downloads or storage. |
| **Offline** | A downloaded regional **PMTiles** archive stored locally on the add-on and served by it with HTTP Range requests. | Fully local map rendering with street detail for one region, with no third-party tile requests. |

- Under **Map display**, choose **Online** or **Offline**. For offline maps, tap the region name to change the installed region.
- When downloading road data for a region, you can also opt in to downloading the matching offline map archive in the same job.
- **Auto** behavior (`map_mode: auto`): use offline mode if a local PMTiles archive is installed; otherwise use online mode.
- Offline map files live in `/data/maps/` and are excluded from Home Assistant add-on backups.

### Map rendering privacy

The bundled frontend is fully self-contained: all assets, the MapLibre worker, styles, and icons are local, with no CDN fonts, sprite sheets, or analytics. In **Offline** mode, map tiles come only from the add-on. In **Online** mode, map tiles/styles are fetched directly from OpenFreeMap or your custom style URL by the browser.

---

## 2. Road matching (Valhalla)

| Mode | Behavior | Data leaving your server |
|---|---|---|
| **Local** (recommended) | Runs built-in Valhalla inside the Whereabouts container at `127.0.0.1:8002` whenever tile data is installed. Gives road names, road distance, speed limits, and speed-vs-limit charts. | None. |
| **Remote** (bring your own) | Uses an external Valhalla URL and optional API key. Defaults to **trip-end matching only** (~1–2 requests per trip instead of continuous tracking) to save API quota. Live remote snapping is a separate opt-in. | Trip geometry when a trip ends; live positions only if you explicitly enable live remote matching. |
| **GPS only** (`off`) | Records clean GPS trips without any Valhalla engine or tile storage. Trips are stored as `unmatched`. You can still view raw routes and run **Re-match Trip** later. | None. |

- Under **Road matching**, choose **Local**, **Remote**, or **GPS only**.
- Remote matching sends trip locations to your chosen server when each trip ends. Sending live positions is optional and off by default.
- API key transmission can be configured as a query parameter (`query_api_key`, default), `Authorization: Bearer` (`bearer`), or `X-API-Key` (`x_api_key`), depending on what your remote server expects.

### Built-in Valhalla lifecycle

- On startup, Whereabouts looks for a valid `valhalla_tiles.tar` (in `/data/maps/`, the custom `tiles_tar` option, or legacy `/share/valhalla/valhalla_tiles.tar`).
- When tiles exist, it generates `/data/valhalla.json` and launches `valhalla_service` internally on `127.0.0.1:8002` with a health check and exponential-backoff watchdog.
- With no tiles installed, the add-on still boots cleanly in a `no_tiles` state so the UI and GPS ingestion work; road names/speed limits are simply unavailable until you install a region or switch to Remote/GPS only.
- Built-in Valhalla uses `server_threads` (1–4, default 2) worker threads and a shared memory tile cache of `max_cache_size_mb` (256–2048 MB, default 512).
- Never build large Valhalla extracts on an 8 GB HAOS host. Use pre-built hosted/cloud-built regions or build on a desktop via the CI tools (see [Development](Development)).

---

## 3. Downloading regions (191-region catalog)

Whereabouts ships with a built-in catalog of **191 regions** (countries, US states, Canadian provinces, UK regions) derived from Geofabrik extracts.

1. Open **Maps & Routing**.
2. Choose **Offline** (for the visual map) or **Local** (for road matching).
3. Search the region catalog for your country/state/province.
4. Review what will be replaced before starting the download.
5. If you are downloading road data, you may also opt in to downloading the offline PMTiles map for that region in the same job.
6. Start the download. One map job runs at a time; progress and errors are shown in the panel.

### What happens during a region install

| Source | Behavior |
|---|---|
| **Hosted** (already in the catalog) | Pre-built `<region>.tar.zst` archive is downloaded from GitHub Releases (or optional object storage), SHA-256 verified, decompressed, and installed atomically into `/data/maps/`. Archives larger than GitHub's limit are split into verified `.partNN` chunks and reassembled. |
| **Cloud build** (not yet hosted) | Click **Request cloud build**. Whereabouts sends **only the region ID** to the Cloudflare relay Worker, which deduplicates requests, rate-limits per IP/global hourly bucket, and dispatches a GitHub Actions workflow to build the region from the Geofabrik PBF. Once ready (usually **5–15 minutes**), the download starts automatically. The UI polls while you wait; you can close the panel and trips keep recording. |
| **Local build** | Advanced/internal path where the host downloads the Geofabrik PBF and runs Valhalla tile building locally. Not recommended on small HAOS hosts. |

- The Worker holds no user data; the requester's IP is hashed in memory with an hourly salt purely for rate limiting, and only a hash prefix is logged.
- Cloud build requests are opt-in and can be disabled by clearing `worker_url` in the add-on configuration.
- If the Worker responds `429` (rate limit), wait and retry later; building a region is optional because Online maps and GPS-only/remote matching still work.

### Storage and large regions

- Downloaded map data in `/data/maps/` can be several gigabytes per region; plan free space on your Home Assistant data disk.
- GitHub Releases reject assets above 2 GiB, so the build pipeline splits large archives into `partNN` release chunks (verified against the catalog's size and SHA-256).
- Operators hosting their own catalog can optionally serve >2 GB regions as a single `.tar.zst` from Cloudflare R2 or Backblaze B2; that is a server/build-side concern and changes only the URLs in `regions.json`.

---

## 4. Advanced settings and manual assets

Open **Advanced settings** in **Maps & Routing** for:

- **Custom MapLibre style URL** — for online mode, point the map at your own style JSON instead of OpenFreeMap.
- **Manual Valhalla archive uploads** — upload a `valhalla_tiles.tar` or `valhalla_tiles.tar.zst` built elsewhere (for example with the tools in [Development](Development)).
- **Storage and service details** — see current map files, installed region, and service status.

### Supported file locations

| Data | Location (in priority order) |
|---|---|
| Offline map (PMTiles) | `/data/maps/region.pmtiles` → `pmtiles_path` (default `/share/whereabouts/gb.pmtiles`) → legacy `/share/roadtrack/gb.pmtiles` |
| Valhalla tiles archive | `/data/maps/valhalla_tiles.tar` → explicit `tiles_tar` option → legacy `/share/valhalla/valhalla_tiles.tar` |

`/share` is mounted **read-only** into the add-on. Files there are only read; downloads and extractions always go to `/data/maps/`.

---

## 5. Trip matching and analytics

After a trip finishes, the finalisation worker:

1. Trims the parked tail of the trip.
2. Sends the trace to the configured matcher (local Valhalla, remote Valhalla, or skip in GPS-only mode).
3. Stores the matched polyline, road segments, per-point speed limits, and events (speeding, harsh braking, rapid acceleration).
4. Updates the trip status: `completed`, `unmatched` (no engine/GPS-only), or `match_failed` (engine error).
5. Publishes MQTT state and fires `whereabouts_trip_ended`.

<p align="center">
  <img src="https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/trip-inspector.png" alt="Trip Inspector showing matched route, speed vs posted limit chart, road breakdown, and events" width="900">
</p>

- If matching fails or no engine was available, open the trip in the UI and use **Re-match Trip**. Re-matching runs in the request and can take a few seconds.
- The **Trip Inspector** shows the matched route with dashed driveway connectors, `Solid` vs `Speed vs limit` colouring (green/amber/red), clickable event markers, a speed-over-time chart with the posted limit as a dashed reference line, plus a table view for accessibility.
- **Automatic travel mode** distinguishes Driving, Cycling, and Walking using speed and phone motion activity. Walking/cycling trips can be matched as pedestrian/bicycle paths, and road speed-limit badges are hidden when not driving.
- **Trip history dates** use the UK local calendar date (`Europe/London`, DST-aware) in the trips API/date picker.

### Tuning matching thresholds (UI Settings)

| Setting | Default | Range | Effect |
|---|---|---|---|
| `speed_tolerance_pct` | `10` | `0–25` | Percentage allowance above the posted limit before a speeding event is logged. |
| `speed_tolerance_mph` | `2` | `0–10` | Flat mph buffer added on top of the percentage allowance. |
| `trip_dwell_seconds` | `180` | `60–600` | Stationary seconds outside a zone before finalising a trip. |
| `zone_dwell_seconds` | `90` | `30–300` | Stationary seconds inside a Home Assistant zone before finalising a trip. |
| `harsh_brake_mps2` | `-3.5` | `-8.0 to -1.5` | Deceleration threshold for harsh-braking events. |
| `rapid_accel_mps2` | `3.0` | `1.5–8.0` | Acceleration threshold for rapid-acceleration events. |

Speeding is evaluated as: `observed > limit × (1 + pct/100) + flat_mph_buffer`. Speed limits support exact km/h limits and worldwide 5 mph increments.

---

## Quick decision guide

| Situation | Map display | Road matching |
|---|---|---|
| Just installed, want it working immediately anywhere | Online | GPS only if no region installed yet; otherwise Local after downloading your region |
| Mostly local driving in one region, maximum privacy | Offline (download region) | Local (download region) |
| Travel across many countries / limited HA storage | Online | Remote (trip-end matching only) |
| Very small HAOS host with no space for tiles | Online | Remote or GPS only |
| Offline map but road names/speed limits not needed | Offline | GPS only |

---

## Related pages

- [Troubleshooting](Troubleshooting) — blank maps, missing road names, failed downloads.
- [Privacy and Security](Privacy-and-Security) — what online tiles, cloud builds, and remote Valhalla send off-device.
- [Development](Development) — tools for building custom Valhalla archives and the Cloudflare Worker.
