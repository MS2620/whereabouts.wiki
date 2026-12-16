# Upgrading from RoadTrack 1.x

Whereabouts 2.x is the successor to **RoadTrack 1.x**. On the same `/data` and `/share` mounts, Whereabouts 2.0 is backwards-compatible with RoadTrack 1.0.5 data files: your devices, token hashes, trips, and places are preserved and the database schema is upgraded automatically at startup.

> **Back up first:** Before upgrading, create a Home Assistant add-on backup (or copy `/data/roadtrack.db`, `/data/roadtrack_settings.json`, and any `/share` assets) so you can roll back if needed.

---

## What happens automatically

### 1. Database detection

At startup, if `/data/whereabouts.db` does **not** exist yet, Whereabouts checks for a legacy database:

- `/data/whereabouts.db` exists → use it.
- Otherwise `/data/roadtrack.db` exists → Whereabouts uses that legacy database file directly and runs its migrations against it.
- Otherwise → a fresh `/data/whereabouts.db` is created.

Your existing devices (and their token hashes, so already-paired phones keep working without reconfiguration), trips, raw points, and places are preserved.

> **Do not delete `/data/roadtrack.db`** before the first successful Whereabouts start. If it is used as the active database, it remains the live database file; removing it would lose your history.

### 2. Settings detection

If `/data/whereabouts_settings.json` does not exist yet but `/data/roadtrack_settings.json` does, Whereabouts loads the legacy settings (map mode, selected region, routing mode, remote Valhalla URL/key, units, thresholds). New changes are saved to `/data/whereabouts_settings.json`.

### 3. Legacy map asset detection

Existing manual assets are found automatically without moving files:

| Asset | Legacy location | Priority in Whereabouts 2.0 |
|---|---|---|
| Offline PMTiles map | `/share/roadtrack/gb.pmtiles` | Checked after `/data/maps/region.pmtiles` and `pmtiles_path` (default `/share/whereabouts/gb.pmtiles`) |
| Valhalla tiles archive | `/share/valhalla/valhalla_tiles.tar` | Checked after `/data/maps/valhalla_tiles.tar` and explicit `tiles_tar` |

`/share` remains mounted read-only; Whereabouts never writes there. New region downloads go to `/data/maps/`.

---

## Step-by-step upgrade

1. **Back up** your Home Assistant instance and/or the RoadTrack data files listed above.
2. **Install Whereabouts** by adding the repository `https://github.com/MS2620/whereabouts` (one-click: [Add Whereabouts to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMS2620%2Fwhereabouts)) and installing the add-on — see [Installation](Installation).
3. **Stop/remove the old RoadTrack add-on** only after confirming the new Whereabouts add-on starts cleanly with your data. Do not uninstall or purge shared `/data` until verified.
4. **Start Whereabouts** and check the add-on log and Web UI:
   - Devices and their historical trips should appear.
   - Live positions resume as paired phones upload using their existing tokens.
   - Existing places/zones appear; HA zones sync at startup and every 5 minutes.
5. **Review Maps & Routing:** confirm your map display (online/offline) and road matching mode (local/remote/off). If you previously set `valhalla_url: http://local-valhalla-gb:8002` in the add-on configuration, **clear it (leave blank)** — Whereabouts now runs Valhalla in its own container when tiles are installed. You can also pick the region or reinstall/manage maps in **Maps & Routing** (downloads now live in `/data/maps/`).
6. **Update Home Assistant automations, dashboards, and templates** from RoadTrack names to Whereabouts names (see below).
7. **Uninstall the legacy `valhalla_gb` add-on** once Whereabouts road matching works with built-in Valhalla. Its `DOCS.md` remains in the repo only for 1.x deprecation notices.

---

## Renamed entities, events, and services

RoadTrack 1.x used `roadtrack_*` prefixes; 2.0 uses `whereabouts_*`. Update every automation, script, Lovelace card, and template that references them.

### MQTT entities

| RoadTrack 1.x (old) | Whereabouts 2.0 (new) |
|---|---|
| `device_tracker.roadtrack_<slug>` | `device_tracker.whereabouts_<slug>` |
| `sensor.roadtrack_<slug>_current_road` | `sensor.whereabouts_<slug>_current_road` |
| `sensor.roadtrack_<slug>_last_trip` | `sensor.whereabouts_<slug>_last_trip` |

Entity IDs are generated from the device name slug (e.g. `Alex's iPhone` → `whereabouts_alex_s_iphone`). Old retained MQTT discovery configs may leave unavailable `roadtrack_*` entities in Home Assistant; remove stale entities/devices under **Settings -> Devices & services -> MQTT** if they persist.

### Home Assistant events

| RoadTrack 1.x (old) | Whereabouts 2.0 (new) |
|---|---|
| `roadtrack_trip_started` | `whereabouts_trip_started` |
| `roadtrack_trip_ended` | `whereabouts_trip_ended` |
| `roadtrack_place_entered` | `whereabouts_place_entered` |
| `roadtrack_place_exited` | `whereabouts_place_exited` |

Update both `event_type:` in triggers and any templates referencing `trigger.event.data` fields. Current payloads are documented in [Home-Assistant-Integration](Home-Assistant-Integration):

- `whereabouts_trip_started`: `device`, `trip_id`, `travel_mode`, `started_at`, `start_place`
- `whereabouts_trip_ended`: `device`, `trip_id`, `travel_mode`, `start_place`, `end_place`, `road_distance_m`, `total_duration_s`, `max_speed_mph`, `speeding_event_count`, `harsh_brake_count`
- `whereabouts_place_entered` / `whereabouts_place_exited`: `device`, `place`, `ts_utc`

### MQTT state topics

State topics moved from the old prefix to `whereabouts/<slug>/...`:

```text
whereabouts/<slug>/state
whereabouts/<slug>/attributes
whereabouts/<slug>/current_road
whereabouts/<slug>/last_trip
whereabouts/<slug>/last_trip_attributes
```

Discovery topics use the `homeassistant` prefix by default:

```text
homeassistant/device_tracker/whereabouts_<slug>/config
homeassistant/sensor/whereabouts_<slug>_current_road/config
homeassistant/sensor/whereabouts_<slug>_last_trip/config
```

---

## Files and add-on configuration changes

| Item | RoadTrack 1.x | Whereabouts 2.0.6 |
|---|---|---|
| Add-on | `roadtrack` + optional `valhalla_gb` | Single `whereabouts` add-on (Valhalla bundled) |
| Database | `/data/roadtrack.db` | `/data/whereabouts.db` (or legacy file reused on first upgrade) |
| Settings | `/data/roadtrack_settings.json` | `/data/whereabouts_settings.json` (legacy file read if new one missing) |
| Downloaded maps | `/share/...` manual assets | `/data/maps/` (excluded from backups as `maps/*`) |
| Legacy PMTiles fallback | `/share/roadtrack/gb.pmtiles` | Still detected automatically |
| Legacy Valhalla tar | `/share/valhalla/valhalla_tiles.tar` | Still detected automatically |
| Valhalla endpoint | Separate `valhalla_gb` add-on (`http://local-valhalla-gb:8002`) | Built-in on `127.0.0.1:8002`; clear any old `valhalla_url` override |
| MQTT discovery | `mqtt:want` | `mqtt:want` (same, new topics/entity IDs) |
| HA events | `roadtrack_*` | `whereabouts_*` |

New options available in 2.0 include `valhalla_mode`, `map_mode`, `valhalla_url`, `pmtiles_path`, `tiles_tar`, `catalog_url`, `worker_url`, and live UI settings for speed/dwell thresholds. See [Installation](Installation) for the full table.

---

## Post-upgrade checklist

- [ ] Whereabouts add-on starts without errors and shows your devices/trips in the Web UI.
- [ ] Paired phones upload successfully with their existing tokens (test with `GET /health` and a log check if unsure).
- [ ] `zone.*` places appear in Whereabouts; wait up to 5 minutes if needed.
- [ ] **Maps & Routing** shows the intended map display and road matching modes; clear old `http://local-valhalla-gb:8002` override if present.
- [ ] Old `roadtrack_*` entities removed/disabled; new `whereabouts_*` MQTT entities discovered.
- [ ] Automations trigger on `whereabouts_*` events with updated payload fields.
- [ ] Legacy `valhalla_gb` add-on uninstalled after verification.
- [ ] New backup taken with the Whereabouts add-on installed.

---

## Rolling back

If you need to return to RoadTrack 1.x:

1. Stop Whereabouts.
2. Restore the backup of `/data/roadtrack.db`, `/data/roadtrack_settings.json`, and the old RoadTrack add-on (plus `valhalla_gb` if you used it).
3. Note: if Whereabouts ran migrations directly on the legacy `roadtrack.db`, restoring the pre-upgrade backup is the safest rollback path. Always keep the pre-upgrade backup until you are satisfied.

---

## Related pages

- [Installation](Installation)
- [Pairing-Phones](Pairing-Phones)
- [Maps-and-Routing](Maps-and-Routing)
- [Home-Assistant-Integration](Home-Assistant-Integration)
- [Troubleshooting](Troubleshooting)
