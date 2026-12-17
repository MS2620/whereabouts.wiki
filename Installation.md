# Installation

Whereabouts 2.0.7 ships as a **single Home Assistant add-on** with pre-built multi-architecture images (`amd64` and `aarch64`) published to GitHub Container Registry (`ghcr.io/ms2620/whereabouts-{arch}`). Installation does not compile anything on your Home Assistant host and does **not** require a separate Valhalla add-on — Valhalla is bundled inside the Whereabouts container.

---

## Requirements

- A Home Assistant OS or Supervised installation with the Add-on Store (formerly "Supervisor").
- A host architecture of **`amd64`** (most PCs/NUCs/VMs) or **`aarch64`** (64-bit ARM, e.g. Raspberry Pi 4/5 with a 64-bit OS). Other architectures are not listed in the add-on manifest.
- Port **`8125/tcp`** reachable by your phones (LAN directly, or through a tunnel for remote/4G/5G ingestion — see [Pairing-Phones](Pairing-Phones)).
- Home Assistant's ingress panel (the sidebar entry) opens on internal port **`8099`**. That port is never published to the host and is protected by Home Assistant authentication/MFA.

> **Tip:** You don't need a separate Valhalla add-on: Whereabouts 2.0 includes it. The old `valhalla_gb` add-on for RoadTrack 1.x is no longer offered in the store.

---

## Option A — One-click add repository (recommended)

Click the button below to add the Whereabouts repository to your Home Assistant instance:

[![Add Whereabouts to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMS2620%2Fwhereabouts)

Or open directly:

```text
https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMS2620%2Fwhereabouts
```

The link opens your Home Assistant instance and asks you to add the repository `https://github.com/MS2620/whereabouts`.

---

## Option B — Add the repository manually

1. In Home Assistant, go to **Settings -> Apps (Add-ons) -> Add-on Store**.
2. Open the **⋮** (top-right) menu and choose **Repositories**.
3. Paste the repository URL:

   ```text
   https://github.com/MS2620/whereabouts
   ```

4. Click **Add**, then close the dialog.
5. Reload the store if needed, find **Whereabouts** in the list, and click **Install**.
6. When installation finishes, click **Start**.
7. Open **Whereabouts** from the sidebar, or click **Open Web UI** on the add-on page.

The first start runs database migrations and starts both the Ingress UI listener (`8099`) and the ingestion listener (`8125`). Downloaded maps are stored under `/data/maps/`.

> **Tip:** On slower internet connections, pulling the pre-built image can take a few minutes. Watch the add-on log; a successful start logs the database path and the UI/ingest ports.

---

## First run

1. **Open the Web UI** from the Home Assistant sidebar. The UI is served through Ingress and uses your Home Assistant authentication.
2. **Complete or dismiss the first-run setup** in **Maps & Routing** (globe icon). By default the map uses online tiles and road matching follows your configured mode — see [Maps-and-Routing](Maps-and-Routing).
3. **Add your first phone** by clicking **Add another phone** or **Manage devices**. Copy the one-time token immediately, then set up Overland (iPhone) or OwnTracks (iPhone or Android) — see [Pairing-Phones](Pairing-Phones).
4. **Optional:** Open **Settings** (gear icon) to set display units (`imperial` or `metric`), dwell delays, and speeding/braking/acceleration thresholds without restarting the add-on.

---

## Add-on configuration

Home Assistant's add-on **Configuration** tab shows three core defaults by default (`units`, `server_threads`, `max_cache_size_mb`). Every schema field is optional; advanced options appear under **Show unused optional configuration options**. Day-to-day preferences and map downloads are managed live inside the Web UI (no restart needed), and UI choices override these defaults.

| Option | Default | Allowed | Effect |
|---|---|---|---|
| `units` | `imperial` | `imperial`, `metric` | Default display units (`mph`/`mi` vs `km/h`/`km`). Overridable live in UI **Settings**. Speed limits support exact km/h limits and worldwide 5 mph increments. |
| `server_threads` | `2` | `1–4` | Built-in Valhalla worker threads (host-level). |
| `max_cache_size_mb` | `512` | `256–2048` | Shared Valhalla memory tile-cache budget in MB (host-level). |
| `valhalla_mode` | `auto` *(optional)* | `auto`, `local`, `remote`, `off` | Routing/matching engine override. Leave unset (`auto`) to let UI **Maps & Routing** choices and local tiles decide. |
| `map_mode` | `auto` *(optional)* | `auto`, `online`, `offline` | Visual basemap mode override; normally managed live in **Maps & Routing**. |
| `valhalla_url` | *(unset)* | string | Optional external Valhalla endpoint override. Leave unset to use built-in Valhalla or the URL configured in **Maps & Routing**. |
| `pmtiles_path` | `/share/whereabouts/gb.pmtiles` *(optional)* | string | Fallback/legacy offline PMTiles path. The legacy path `/share/roadtrack/gb.pmtiles` is also checked. UI-downloaded regions in `/data/maps/` take priority. |
| `tiles_tar` | *(unset)* | string | Optional explicit Valhalla tile archive path. Leave unset to auto-detect `/data/maps/valhalla_tiles.tar`, then legacy `/share/valhalla/valhalla_tiles.tar`. |
| `catalog_url` | Pre-built `regions.json` in the `catalog` GitHub Release | string | Merged region catalog JSON URL for hosted community region builds. |
| `worker_url` | Public Whereabouts relay Worker URL | string | Cloudflare Worker relay URL for requesting cloud builds of regions not yet in the catalog. Clear it to disable cloud build requests. |
| `speed_tolerance_pct` | `10` *(optional)* | `0–25` | Default speeding percentage buffer: `observed > limit × (1 + pct/100) + mph buffer`. Overridable live in **Settings**. |
| `speed_tolerance_mph` | `2` *(optional)* | `0–10` | Default flat mph buffer added on top of the percentage tolerance. Overridable live in **Settings**. |
| `trip_dwell_seconds` | `180` *(optional)* | `60–600` | Stationary seconds before finalising a trip **outside** a Home Assistant Zone. Overridable live in **Settings**. |
| `zone_dwell_seconds` | `90` *(optional)* | `30–300` | Stationary seconds inside a known Home Assistant Zone before finalising a trip. Overridable live in **Settings**. |
| `harsh_brake_mps2` | `-3.5` *(optional)* | `-8.0 to -1.5` | Default longitudinal deceleration threshold for harsh-braking events (~0.36 g). Overridable live in **Settings**. |
| `rapid_accel_mps2` | `3.0` *(optional)* | `1.5–8.0` | Default longitudinal acceleration threshold for rapid-acceleration events (~0.31 g). Overridable live in **Settings**. |

> **Note:** Out-of-range or invalid values are clamped/ignored safely at startup, so a hand-edited options file cannot crash the add-on.

---

## Local add-on (for development / testing uncommitted changes)

If you want to test local modifications on HAOS instead of pulling the pre-built image:

1. Copy only the `addons/whereabouts/` directory into the Supervisor's local apps directory (`local_apps/whereabouts/`, or `apps/local/whereabouts/` on newer Samba shares).
2. Exclude `frontend/node_modules`, `frontend/dist`, `__pycache__`, `.pytest_cache`, and any `.db` files.
3. The Supervisor builds `addons/whereabouts/Dockerfile` locally on the host (Node 22 builds the frontend, then the Python backend runs on the `valhalla-scripted:3.9.3` base).

For workstation development outside Home Assistant, see [Development](Development).

---

## Data, storage and backups

| Path | Contents | In HA backups? |
|---|---|---|
| `/data/whereabouts.db` | SQLite (WAL) database: devices, token hashes, raw fixes, trips, matched roads, events, places | Yes |
| `/data/whereabouts_settings.json` | UI settings and remote Valhalla credentials (mode `0600`; API key never returned to the frontend) | Yes |
| `/data/options.json` | Supervisor-managed add-on options | Yes |
| `/data/maps/` | Downloaded regional Valhalla archives and PMTiles maps | **No** — excluded via `backup_exclude: ["maps/*"]` |
| `/share/whereabouts/`, `/share/roadtrack/`, `/share/valhalla/` | Optional legacy/manual assets mounted read-only | Managed outside the add-on (share) |

- Backups stay small because downloaded map files in `/data/maps/` are excluded automatically; re-download regions after restoring a backup if needed.
- The add-on mounts `/share` read-only. It only reads legacy/manual assets from it and never writes there.

---

## Ports and network exposure

| Port | Listener | Published? | Purpose |
|---|---|---|---|
| `8099` | UI listener | No (Ingress only) | Serves the Web UI, WebSocket live updates, trip/device APIs, and PMTiles with HTTP Range. Accepts requests only from Home Assistant Ingress (`172.30.32.2`) or loopback. |
| `8125/tcp` | Ingestion listener | Yes | Token-authenticated phone telemetry: `POST /ingest/overland`, `POST /ingest/owntracks`, `GET /health`. No UI or read endpoints exist here. |

**Never** expose port `8099` through a tunnel or router port-forward. For remote/4G/5G ingestion, expose only port `8125` (or tunnel only `/ingest/` paths to it) — see [Pairing-Phones](Pairing-Phones) and [Privacy-and-Security](Privacy-and-Security).

---

## Updating and uninstalling

- **Update:** update the add-on from the Add-on Store when a new version is published. Your database and settings in `/data` are preserved across updates.
- **Restart:** restart the add-on from its page after changing Supervisor configuration options that affect Valhalla workers or cache size.
- **Uninstall:** removing the add-on removes the container; the `/data` folder is managed by Home Assistant and may be removed with the add-on data. Export a Home Assistant backup first if you want to keep your history.
- **Coming from RoadTrack 1.x:** see [Upgrading-from-RoadTrack](Upgrading-from-RoadTrack).

---

## Next steps

1. [Pair your phones](Pairing-Phones)
2. [Configure maps and routing](Maps-and-Routing)
3. [Set up Home Assistant automations](Home-Assistant-Integration)
