# Pairing Phones

Whereabouts receives positions from phones over HTTP, protected by a **per-device 256-bit token**. Each phone gets its own device entry and token. Tokens are shown **once** at creation; the server stores only a SHA-256 hash.

Supported logger formats:

- **Overland** (iPhone) — posts GeoJSON batches to `POST /ingest/overland`.
- **OwnTracks** (iPhone and Android) — posts OwnTracks location JSON to `POST /ingest/owntracks`.

Both endpoints live on the dedicated ingestion listener at port **`8125/tcp`**. The UI listener on port `8099` has no ingest routes and must never be exposed publicly.

> **Consent first:** Obtain explicit consent from every tracked household member and agree on how tracking can be paused or history removed before pairing phones. See [Privacy-and-Security](Privacy-and-Security).

---

## Step 1 — Create a device and copy its token

1. Open **Whereabouts** from the Home Assistant sidebar (Ingress UI).
2. Click **Add another phone** in the top bar, or open **Manage devices**.
3. Enter a device/person name, e.g. `Alex's iPhone`. This name determines the MQTT entity IDs and the `device` field in Home Assistant events.
4. Create the device and **copy the token immediately** — it is displayed only once. Only its SHA-256 hash is stored on the server.
5. Give the phone one device entry. Multiple phones for one person should be separate devices (e.g. `Alex - iPhone`, `Alex - iPad`) unless you intend one device per phone.

### Device management

| Action | Where | Behavior |
|---|---|---|
| Create device | **Add another phone** / **Manage devices** | Returns the one-time token. Creating a duplicate name returns HTTP `409`. |
| Rotate / replace token | **Manage devices → Replace token** | Issues a new token immediately; the old token stops working at once. Trip history is kept. |
| Remove device | **Manage devices → Remove unused device** | Only allowed if the device has never recorded data (returns `409` if any data exists). |

> **Token safety:** Store the token in your password manager or directly in the logger app. Never paste it into screenshots, issues, forum posts, or wiki pages. If a token leaks, use **Replace token** right away.

---

## Step 2 — Set up the app on the phone

In the tables below, `<token>` is the device token from Step 1 and `<ingest-host>` is your HTTPS tunnel hostname from Step 4. If the phone only needs to report from your home network, use `http://<haos-lan-ip>:8125` instead of `https://<ingest-host>`.

### iPhone: Overland or OwnTracks

Grant the app:

- **Always Allow** location access
- **Precise Location**
- **Background App Refresh**

Without these, iOS suspends or coarsens location updates when the screen is locked.

Recommended settings:

| Setting | Overland | OwnTracks + CarPlay / Driving Shortcut |
|---|---|---|
| Logging mode | Continuous (`Automotive`) | Significant while parked; Move Mode while driving |
| Distance filter | 10–15 m (5 m in towns) | `locatorDisplacement`: 20–25 m |
| Time interval | 3–5 s while moving | `locatorInterval`: 10–15 s |
| Upload interval | 15 s batch while driving | Immediate HTTP POST |
| Endpoint | `https://<ingest-host>/ingest/overland` | Mode `HTTP`, URL `https://<ingest-host>/ingest/owntracks` |
| Sign-in | `<token>` as the Access Token | **Authentication** and **Password** switched on: any UserID, `<token>` as the password |

If you set up OwnTracks earlier with the HTTP header `Authorization: Bearer <token>`, it keeps working.

> **Tip:** Overland only deletes a batch from the phone after the response contains `"result": "ok"`. Whereabouts always includes that key on `/ingest/overland` responses, including for batches with no usable points, so the phone queue does not get stuck. Do not proxy or rewrite the response body.

### Android: OwnTracks

Needs Whereabouts 2.0.7 or newer. Tested with OwnTracks 2.6.0 in an Android 14 emulator; if something doesn't work on your phone, please [open an issue](https://github.com/MS2620/whereabouts/issues).

1. Install [OwnTracks](https://play.google.com/store/apps/details?id=org.owntracks.android) and open it. When it asks, allow location **all the time**, and allow notifications.
2. Open **☰ → Preferences → Connection** and fill in:

   | Field | Value |
   |---|---|
   | Mode | `HTTP` |
   | URL | `https://<ingest-host>/ingest/owntracks` |
   | Username | anything, for example `phone`, but not empty |
   | Password | `<token>` |

3. Go back to the map and tap the monitoring button in the bar at the top. Choose the mode:

   | Mode | What you get |
   |---|---|
   | **Move** | Drives recorded in detail, with live speed. GPS stays on, so it uses more battery. |
   | **Significant Changes** (default) | Saves battery. A new position only after about 500 m, and every 15 minutes or so while the phone stays put. Good for places, but it can miss trips. |

4. Open **☰ → Status**. `Response 200, (0 msgs received)` means it works. `HTTP code 401` means the token is wrong.

If positions stop while the phone is locked, exclude OwnTracks from battery optimization in Android's settings.

> **Good to know:** OwnTracks on Android doesn't report whether you are walking, cycling, or driving. Walks are therefore not recorded as trips, and bike rides count as drives.

### Overland payload shape

Overland sends a GeoJSON `FeatureCollection` (a single `Feature`, a list, or `{ "locations": [...] }` are also accepted). Useful properties Whereabouts reads:

| Property | Notes |
|---|---|
| `geometry.coordinates` | `[lon, lat]` |
| `properties.timestamp` (or `ts`/`time`) | ISO 8601 or epoch seconds |
| `properties.speed` | m/s; Overland's `-1` ("unknown") is treated as unknown, not stopped |
| `properties.horizontal_accuracy` (or `accuracy`) | meters; fixes worse than 50 m are stored but rejected |
| `properties.course` (or `bearing`) | degrees |
| `properties.altitude` | meters |
| `properties.motion` (or `activity`) | used for travel mode detection (`automotive`, `walking`, `cycling`, etc.) |
| `properties.battery_level` (or `battery`) | percent (0–1 or 0–100) |
| `properties.battery_state` (or `charging`) | `charging`/`full`/`plugged` or boolean |

### OwnTracks payload shape

OwnTracks sends one location object per request (a list or `{ "locations": [...] }` is accepted too). Whereabouts uses messages whose `_type` is `location` or missing, and reads:

| Property | Notes |
|---|---|
| `lat`, `lon` | decimal degrees |
| `tst` (or `timestamp` / `created_at`) | Unix seconds or ISO timestamp |
| `acc` | accuracy in meters |
| `vel` | km/h; negative values become unknown speed. Android leaves out a zero, which counts as standing still in Move mode |
| `cog` (or `bear`) | course/bearing degrees |
| `alt` | altitude meters |
| `motion` (or `activity`) | used for travel mode detection |
| `batt` | battery percent |
| `bs` (or `batt_charging`) | charging state |
| `t`, `created_at` | a ping (`"t": "p"`) sent 5 minutes or more after its position means that the phone is still there |

Other messages, such as saved places and transitions, are accepted and ignored. Encrypted messages can't be read: leave the encryption key in the app empty.

---

## Step 3 — Test the connection

From a machine that can reach the ingestion listener:

```sh
curl -fsS http://<haos-lan-ip>:8125/health
# {"status":"ok"}
```

Send a synthetic point with a placeholder token (never use a real token in shared logs):

```sh
curl -fsS -X POST http://<haos-lan-ip>:8125/ingest/overland \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "FeatureCollection",
    "features": [{
      "type": "Feature",
      "geometry": {"type": "Point", "coordinates": [0.0, 0.0]},
      "properties": {
        "timestamp": "2026-01-01T12:00:00Z",
        "horizontal_accuracy": 10,
        "battery_level": 0.8
      }
    }]
  }'
```

A successful overland response looks like:

```json
{"result":"ok","stored":1,"valid":1,"rejected":0,"trips_started":0,"trips_finished":0}
```

`/ingest/owntracks` always answers with an empty list, because OwnTracks expects a list of messages:

```json
[]
```

Error responses:

| Status | Meaning |
|---|---|
| `401` | Token missing or wrong |
| `400` | Body is not valid JSON, or empty (Overland only) |

A point with `0,0` coordinates is a placeholder; it may be dropped by the teleport guard or appear briefly. Use a test device if you don't want synthetic data in history, then rotate/remove as needed.

> **Note:** Successful ingest returns counts only. The ingest listener has no read/query routes; check live positions in the Whereabouts UI.

---

## Step 4 — Remote 4G/5G ingestion with Cloudflare Tunnel

Phones on cellular data need a reachable HTTPS endpoint. Port `8125/tcp` is the dedicated token-authenticated ingestion listener (`POST /ingest/overland`, `POST /ingest/owntracks`, `GET /health`). **Never expose the Ingress UI port `8099` through a tunnel.**

With the Home Assistant `cloudflared` add-on, add a hostname mapping such as:

```yaml
additional_hosts:
  - hostname: track-ingest.example.com
    service: http://3047fb19-whereabouts:8125
```

`3047fb19-whereabouts` is the add-on's hostname when it was installed from the repository; a local install (README Option B) is `local-whereabouts`. If yours differs, use the **Hostname** shown on the add-on's info page. Use `http://<haos-lan-ip>:8125` if `cloudflared` runs with `host_network` or on another machine.

Then set your logger endpoint to:

```text
https://track-ingest.example.com/ingest/overland
```

or

```text
https://track-ingest.example.com/ingest/owntracks
```

### Recommended Cloudflare hardening

As a Web Application Firewall (WAF) rule on the tunnel hostname:

- Allow only `POST` requests (optionally `GET /health` for monitoring).
- Allow only paths under `/ingest/` (i.e. `/ingest/overland` and `/ingest/owntracks`).
- Block everything else, especially `/`, `api/*`, and `ws`.

Even if someone discovers the tunnel hostname, they cannot reach the UI or read location data; all ingest requests still require a valid per-device token, compared in constant time against stored hashes.

> **Alternative:** If your phones are always on home Wi-Fi or you use a VPN back home, skip the tunnel and point loggers at `http://<haos-lan-ip>:8125`.

---

## How ingestion behaves (what to expect)

| Stage | Behavior |
|---|---|
| Parsing | Overland GeoJSON and OwnTracks JSON are normalized to a common point shape (timestamp, lat/lon, accuracy, speed, bearing, altitude, activity, battery, charging). |
| Duplicate timestamps | Dropped per batch and against the database, so logger retries are harmless. |
| Quality filters | Fixes with accuracy worse than 50 m, implied speed above 61 m/s (teleport guard, needs two agreeing fixes), timestamps more than 15 minutes in the future, and slow parked wandering under 30 m are stored as rejected (`is_valid = 0`) with a reject reason. |
| Trip detection | A device becomes **MOVING** above ~80 m displacement and >2 m/s (or with an automotive activity label). For a phone that reports every few seconds, 80 m within a minute at >4.5 m/s is enough. It enters **DWELL_PENDING** after >45 s below 0.8 m/s, then finalises after `trip_dwell_seconds` outside a zone or `zone_dwell_seconds` inside a Home Assistant zone. |
| Delayed batches | Offline/delayed batches are archived and replayed in order, but never rewind the live position, place, battery, or dwell anchor. |
| Crash/restart recovery | On startup, trips in `finalising` are requeued, and active trips with no fix for 6 hours are closed. |

See [Troubleshooting](Troubleshooting) if points are not appearing or trips are not finalising.

---

## Battery and data usage tips

- **Overland:** 10–15 m distance filter with 3–5 s intervals while moving and 15 s batches is a good balance between route detail and battery. Use a larger distance filter if you only need place-level tracking.
- **OwnTracks on iPhone:** Significant-change mode while parked plus a Move Mode / CarPlay / Driving shortcut avoids continuous GPS while stationary.
- **OwnTracks on Android:** **Move** keeps GPS on. If that uses too much battery, raise **Preferences → Advanced → Location interval (Move mode)**, or use **Significant Changes** and accept that trips can be missing.
- **Cycling and walking (iPhone):** activity labels from the phone's motion coprocessor (e.g. `walking`, `cycling`, `automotive`) improve travel-mode detection and hide car speed-limit alerts when on foot or on a bike.
- **Battery level:** Both loggers report battery percentage and charging state, shown live on the map and in MQTT attributes.

---

## Managing lost or leaked tokens

- **Lost phone / leaked token:** **Manage devices → Replace token**. The old token is rejected immediately and trip history stays intact. Update the logger with the new token.
- **Retired phone with no data ever recorded:** **Manage devices → Remove unused device**.
- **Retired phone with history:** removal is blocked (`409`) so trip history is preserved. Rotate its token so it can no longer post, and remove the logger app from the phone.

---

## Next steps

- [Maps and Routing](Maps-and-Routing) — choose online/offline maps and road matching.
- [Home Assistant Integration](Home-Assistant-Integration) — MQTT entities, automations, and events.
- [Privacy and Security](Privacy-and-Security) — tokens, tunnels, and data handling.
