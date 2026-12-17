# Troubleshooting

This page walks through common issues by symptom. Replace placeholders like `<ingest-host>`, `<haos-lan-ip>`, `<token>`, and `<region-id>` with your own values — never paste real tokens or location data into issues or forum posts.

---

## First checks

1. **Add-on log:** open **Settings -> Apps (Add-ons) -> Whereabouts -> Log**. Look for `Whereabouts starting (db=... ui=8099 ingest=8125)`, Valhalla startup messages, or errors mentioning MQTT/HA/events.
2. **Ingest health:** from a machine on your network:

   ```sh
   curl -fsS http://<haos-lan-ip>:8125/health
   # {"status":"ok"}
   ```

3. **UI loads via sidebar:** open **Whereabouts** from the Home Assistant sidebar. If the panel is missing, check the add-on is started and **Show in sidebar** is enabled on the add-on page.
4. **Add-on version:** confirm the installed version (current release is `2.0.7`) and update if older.

---

## Installation and startup

| Symptom | Likely cause | Fix |
|---|---|---|
| Add-on store doesn't show Whereabouts | Repository not added or store not reloaded | **Settings -> Apps (Add-ons) -> Add-on Store -> ⋮ -> Repositories** and add `https://github.com/MS2620/whereabouts`; reload the store. |
| Install fails pulling image | Temporary network/GHCR issue or unsupported architecture | Confirm host is `amd64` or `aarch64`; retry; check DNS/internet from Home Assistant. Images are pre-built at `ghcr.io/ms2620/whereabouts-{arch}`. |
| Add-on starts then stops | Port conflict on `8125` or corrupted data file | Check the log; ensure no other add-on uses host port `8125/tcp`; try restarting. |
| Build from local `local_apps` fails | Copied `node_modules`, `dist`, `__pycache__`, or `.db` files | Copy only `addons/whereabouts/` excluding those paths; let Supervisor build locally. |
| Logs warn `SUPERVISOR_TOKEN is not set` | Running outside Supervisor (e.g. local dev) | Expected locally; inside the add-on the Supervisor injects it. If it happens on HAOS, reinstall/restart the add-on. |
| Valhalla never becomes ready | No tiles installed (`no_tiles`), invalid/corrupt tile archive, or too little RAM | Use **Maps & Routing** to download a region or choose GPS only/Remote. Large custom tars should not be built on an 8 GB host. Confirm `valhalla_tiles.tar` is complete (not truncated Samba copy). |

---

## Phone ingestion: no positions appearing

| Symptom | Likely cause | Fix |
|---|---|---|
| Ingest returns `401` (OwnTracks on Android: `HTTP code 401` under **☰ → Status**) | Token missing, mistyped, or rotated | Overland: the token is the **Access Token**. OwnTracks: it is the **Password**, and the username must not be empty. Other loggers: the header is exactly `Authorization: Bearer <token>`. If the token is lost, use **Manage devices → Replace token**. |
| OwnTracks on Android always gets `401` | Whereabouts older than 2.0.7 can't read its sign-in | Update Whereabouts to 2.0.7 or newer. |
| Ingest returns `400 invalid JSON body` | Proxy/logger sent empty or non-JSON body | Test with a minimal payload via curl; check logger content type. |
| `curl` to `:8125/health` times out from LAN | Wrong IP, firewall, or add-on not started | Verify `<haos-lan-ip>` from Home Assistant **Settings -> System -> Network**; check router/client isolation. |
| Phone on 4G/5G gets a timeout | No tunnel configured, or DNS not set up | Set up a tunnel as in [Pairing-Phones](Pairing-Phones), Step 4; check the cloudflared log and DNS. |
| Tunnel answers `502`, or the cloudflared log says `no such host` | The tunnel uses the wrong address for the add-on. Earlier versions of these pages said `local-whereabouts`, which only exists for a local install. | Use `http://3047fb19-whereabouts:8125`, or the **Hostname** shown on the add-on's info page. `http://<haos-lan-ip>:8125` works too. |
| Phone only reports when the app is open | Permission missing, or the phone puts the app to sleep | iPhone: grant **Always Allow**, **Precise Location**, and **Background App Refresh**. Android: allow location **all the time**, and exclude OwnTracks from battery optimization in Android's settings (**☰ → Status** shows whether it is). |
| Overland keeps resending same batch | Response lost or body rewritten by a proxy | Ensure tunnel passes the response through unchanged (must include `"result":"ok"`). |
| OwnTracks gets `200`, but no position appears | Wrong endpoint, or encrypted messages | Use `/ingest/owntracks` in HTTP mode. If the add-on log says that OwnTracks encrypts its messages, clear the encryption key in the app. Places saved in OwnTracks are ignored on purpose. |
| Points stored but rejected | Accuracy >50 m, teleport, future timestamp, or duplicate | Check logger settings; wait for better fixes. Rejected points are stored with `is_valid = 0`, visible in logs/metrics. |
| `stored: 0` on every request | Duplicate timestamps or logger sending stale queue | Check phone clock/time zone; rotate/restart logger queue. |
| Test payload at `0,0` doesn't appear | Placeholder coordinates at null island may be teleport-filtered | Use a realistic synthetic coordinate near your map; use a test device. |

**Check the request shape:**

```sh
curl -sS -X POST http://<haos-lan-ip>:8125/ingest/overland \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"type":"FeatureCollection","features":[{"type":"Feature","geometry":{"type":"Point","coordinates":[0.0,0.0]},"properties":{"timestamp":"2026-01-01T12:00:00Z","horizontal_accuracy":10}}]}'
```

Expected: `{"result":"ok","stored":1,"valid":1,"rejected":0,"trips_started":0,"trips_finished":0}`.

---

## Device management

| Symptom | Meaning | What to do |
|---|---|---|
| Creating device returns `409` | Duplicate device name | Choose a different name or manage the existing device. |
| Removing device returns `409` | Device already has recorded data | History is preserved by design. Use **Replace token** to revoke it instead. |
| Removing device returns `404` | Device already removed | Refresh the UI. |
| Lost token | Token only shown once | **Manage devices → Replace token**; update the logger with the new token. |
| Deleted/renamed device expectations | Rename isn't a documented device action; changing name changes slug/entity IDs | Create a new device and rotate/retire the old one. |

---

## Maps and routing

| Symptom | Likely cause | Fix |
|---|---|---|
| Map is blank/grey | Online tiles blocked from browser or offline mode with no map installed | Switch **Maps & Routing → Map display** to **Online** to test; or download the offline map for your region. |
| Offline map shows wrong/old region | Region selected differs from installed archive | Open **Maps & Routing**, tap the region name, download the desired one, or restart. |
| No road names / speed limits in UI | No Valhalla tiles (`no_tiles`), routing set to GPS only, or remote not configured | Download a region for **Local**, configure **Remote**, or accept raw GPS. Check **Maps & Routing** status/advanced details. |
| Trips show status `unmatched` | GPS-only mode was active or no matcher available | Switch to Local/Remote with tiles and use **Re-match Trip** on the trip. |
| Trips show status `match_failed` | Matcher error (bad tiles, remote timeout, invalid key) | Check add-on log and remote server; fix config; use **Re-match Trip**. |
| Region not in hosted catalog; "Request cloud build" slow/fails | Region build takes 5–15 min, or rate-limited | Wait/poll; retry later. Check `worker_url` is set. A `429` means rate-limited. You can also use Online maps + Remote Valhalla in the meantime. |
| Cloud build button disabled / no requests sent | `worker_url` cleared | Restore default `worker_url` or leave unset to use default relay. |
| Download fails/checksum mismatch | Interrupted download or stale catalog | Retry; check free disk space; ensure enough room in `/data/maps/`. |
| Large region won't download (>2 GB) | GitHub Release split chunks or custom storage | Let the downloader fetch all `.partNN` chunks; watch logs for retries. |
| Custom `valhalla_tiles.tar` ignored | Wrong path/name or too small (<1 MiB) | Place at `/data/maps/valhalla_tiles.tar` or set `tiles_tar`; verify file isn't truncated; restart add-on. |
| Remote Valhalla auth fails | Wrong key mode | Try `query_api_key`, `bearer`, or `x_api_key` to match your server's expected header/query param. |
| Remote quota drain | Live remote matching enabled | Disable live remote matching; keep default trip-end-only matching. |

---

## Trips not starting or ending

| Symptom | Explanation | Adjustment |
|---|---|---|
| Short trips missing | Movement didn't exceed ~80 m and >2 m/s, or stayed below dwell threshold | Expected filter; longer movement starts a trip. |
| Few or no drives from an Android phone | OwnTracks is in **Significant Changes** mode, which reports a new position only after about 500 m; or Whereabouts is older than 2.0.7 | Choose **Move** with the monitoring button on OwnTracks' map, and update Whereabouts. |
| Walks from an Android phone missing; bike rides shown as drives | OwnTracks on Android doesn't report whether you are walking, cycling, or driving | Not possible with this app today. |
| Trip takes long to finish after parking | Default dwell outside a zone is 180 s (inside zone 90 s) | Lower `trip_dwell_seconds` / `zone_dwell_seconds` in **Settings**, within 60–600 / 30–300 s. |
| Trip never ends | Phone keeps sending slow fixes >50 m/2 m/s or still moving; or logger still reporting movement | Check logger behavior; trips with no fix for 6 hours are closed on startup recovery. |
| Trip starts late | Start is backdated up to 60 s to parked anchors only | Small delay is normal; check intervals in logger. |
| Trip appears not matched after restart | Finalising trips are requeued on startup automatically | Wait a moment and refresh; if still failed use **Re-match Trip**. |
| Speed/braking events missing | Thresholds too strict or speed limits unavailable | Tune thresholds in **Settings**; ensure Local/Remote matching with speed limits. |

---

## Home Assistant integration

### MQTT entities missing

1. Confirm an MQTT broker is configured in Home Assistant (e.g. **Mosquitto broker** add-on) and the MQTT integration is loaded.
2. Restart the Whereabouts add-on after installing/configuring MQTT so it can discover broker settings via the Supervisor.
3. Ensure the device has reported at least once (entities are published on live updates and trip finalisation).
4. Search entities for `whereabouts` under **Settings -> Devices & services -> Entities**.
5. If you customized Discovery prefix in HA, set `WHEREABOUTS_MQTT_DISCOVERY_PREFIX` or align the prefix (default `homeassistant`).
6. Check add-on logs for `MQTT publish ... failed` warnings; verify broker credentials/service availability.

### Events not firing in automations

1. Use **Developer Tools → Events → Listen to events** and subscribe to `whereabouts_trip_ended`, `whereabouts_trip_started`, `whereabouts_place_entered`, or `whereabouts_place_exited`.
2. Check add-on logs for `HA event ... not delivered` or `rejected` messages. If `SUPERVISOR_TOKEN is not set`, events are skipped.
3. For place events, ensure the device actually entered/exited a synced `zone.*` area (check zone lat/lon/radius in HA).
4. Verify your automation trigger includes `platform: event` and the exact `event_type` (no `roadtrack_*` names left over from 1.x).
5. Ensure `event_data` filters match exactly (e.g. `device: "Alex's iPhone"` — exact spelling/punctuation).

### Zones/places not appearing or stale

- Zones sync at startup and every 5 minutes; wait/restart the add-on.
- Zones need valid `latitude` and `longitude` attributes; zones with invalid coordinates are skipped.
- HA outages keep the last known places by design.

### Sensor values look wrong

- `sensor.whereabouts_<slug>_last_trip` is in **miles** by design; use attributes `road_distance_miles` / `road_distance_m` or a template to convert.
- `device_tracker` shows `not_home` while driving a vehicle; it switches to zone/place once parked (or immediately for pedestrian mode).
- `sensor.whereabouts_<slug>_current_road` shows the place name when parked, road name while moving, `unknown` otherwise.
- Entity IDs are derived from the device name slug (e.g. `Alex's iPhone` → `whereabouts_alex_s_iphone`). Renaming isn't supported in place; create a new device if you need different IDs.

---

## UI issues

| Symptom | Fix |
|---|---|
| UI loads but live data doesn't update | UI falls back to polling `api/live` every 15 s if WebSocket fails; check proxy/Ingress. Refresh the sidebar panel. |
| Blank/looping panel after HA update | Clear browser cache for Home Assistant, reload; ensure add-on is running. |
| WebSocket disconnects | Expected during add-on restarts; UI reconnects with backoff. Check add-on log for crashes. |
| Map tiles request errors | Try Online vs Offline mode; check browser console/ad-blockers blocking tile hosts in online mode. |
| iOS "Add to Home Screen" UI install issue | The frontend emits `manifest.webmanifest` and a network-only service worker; use the Home Assistant iOS app's sidebar panel or open in Safari. |
| "Re-match Trip" seems slow | Re-matching runs synchronously in the request and can take several seconds; wait for it. |

---

## Privacy/data questions during troubleshooting

- Do not post `/data/whereabouts.db`, `/data/whereabouts_settings.json`, screenshots with real locations, or add-on logs containing device names/tokens publicly.
- When asking for help, include: add-on version (e.g. `2.0.7`), host architecture (`amd64`/`aarch64`), map/routing mode, logger app, and a **redacted** log excerpt using placeholders like `<ingest-host>` and `<token>`.

---

## Resetting or starting fresh

If you need a clean slate:

1. Take a Home Assistant backup if you want a fallback.
2. Stop the add-on.
3. Remove or rename the add-on data (database + settings) — note this erases devices, tokens, trips, and places. Downloaded maps may need to be re-downloaded.
4. Start the add-on and re-pair phones with new tokens.

Still stuck? Open an issue on [GitHub](https://github.com/MS2620/whereabouts/issues) with redacted details.
