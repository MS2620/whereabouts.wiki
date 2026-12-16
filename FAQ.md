# Frequently Asked Questions (FAQ)

### What is Whereabouts?

Whereabouts is a self-hosted, privacy-first family location and journey tracking add-on for Home Assistant — a local-first alternative to services like Life360. It turns GPS updates from household phones into a live family map, road-snapped trip history, and driving analytics, with all location history stored on your own server.

### Is it free? What license is it under?

Yes. Whereabouts is released under the **MIT License**. There is no account, subscription, or paid tier.

### What version is current, and which architectures are supported?

The current add-on version is **2.0.6**. Pre-built multi-architecture images (`amd64` and `aarch64`) are published to GitHub Container Registry, so installation does not compile anything on your Home Assistant host.

### Does my location data leave my server?

No, not by default. Raw fixes, trips, matched road segments, driving events, and places are stored in `/data/whereabouts.db` on your Home Assistant host. See [Privacy-and-Security](Privacy-and-Security) for the complete list of optional network calls:

- Online maps load tiles/styles from OpenFreeMap (or your custom style URL) directly in your browser.
- Cloud region build requests send only the region ID to the relay Worker.
- Remote Valhalla sends trip geometry when you choose Remote matching (trip-end only by default; live remote matching is an explicit opt-in).
- Offline maps + Local Valhalla send no location data off-device.

### How do I install it?

Use the one-click add-repository link:

```text
https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMS2620%2Fwhereabouts
```

or add `https://github.com/MS2620/whereabouts` under **Settings -> Apps (Add-ons) -> Add-on Store → ⋮ → Repositories**. Full steps are in [Installation](Installation).

### Which phones and logger apps are supported?

Phone pairing is documented for **Overland** and **OwnTracks** on iOS, using the token-authenticated ingestion endpoints `POST /ingest/overland` and `POST /ingest/owntracks` on port `8125`. The backend parses Overland GeoJSON and OwnTracks JSON location messages, so other loggers that emit those formats may work, but the documented and tested setup is Overland or OwnTracks on iOS. See [Pairing-Phones](Pairing-Phones).

### Can I use Whereabouts on Android?

The phone setup instructions in this project target Overland and OwnTracks on iOS. Whereabouts' server only cares about the HTTP payload format, so an Android logger that can POST Overland-style GeoJSON or OwnTracks location JSON with a bearer token to `/ingest/overland` or `/ingest/owntracks` is technically compatible, but it is not part of the documented setup and should be treated as unsupported/experimental.

### Do I need a separate Valhalla add-on?

No. Whereabouts 2.0 embeds Valhalla inside the same container (`127.0.0.1:8002`). The old `valhalla_gb` companion add-on was for RoadTrack 1.x; uninstall it after upgrading if you used it.

### Do I need to download maps or Valhalla tiles?

No. You can start immediately with **Online** maps (worldwide OpenFreeMap coverage) and either **GPS only** routing or a **Remote** Valhalla server. Downloading a region enables **Offline** maps and **Local** road matching (road names, speed limits, speed-vs-limit charts). See [Maps-and-Routing](Maps-and-Routing).

### Does it work outside Great Britain?

Yes. Online maps cover the world. The built-in region catalog has **191 regions** (countries, US states, Canadian provinces, UK regions) for hosted or cloud-built Valhalla/PMTiles downloads, and Remote Valhalla can point at any external Valhalla instance. The legacy manual-asset examples in the repo use Great Britain, but the app itself is not limited to GB.

### What happens if a region isn't available for download?

Use **Request cloud build** in **Maps & Routing**. Whereabouts sends only the region ID to the relay Worker, which triggers a GitHub Actions build (usually 5–15 minutes). The download starts automatically once ready. If the Worker is rate-limited (`429`) or disabled (`worker_url` cleared), wait and retry or use Online maps / Remote Valhalla in the meantime.

### Why does my trip show as "unmatched" or "match_failed"?

- `unmatched`: no routing engine was used (GPS-only mode) or no tiles were available; raw GPS route is kept. Switch to Local/Remote and click **Re-match Trip**.
- `match_failed`: the matcher returned an error (e.g. bad tiles, remote key/timeout). Check logs, fix the engine config, and click **Re-match Trip**.

### Why does the `last_trip` sensor show miles even though I use metric?

The MQTT Discovery sensor is defined with unit `mi` and state = road distance in miles. This is fixed in the current MQTT payload regardless of the UI display units setting. Use the `road_distance_miles` or `road_distance_m` attributes, or a Home Assistant template to convert for display. The UI itself respects your `imperial`/`metric` setting.

### How many phones can I track?

There is no documented device-count limit; each phone gets its own device entry and per-device bearer token. Each device shows on the live map, participates in zones/trips, and publishes its own MQTT entities and events.

### Can I pause tracking for a phone?

You can stop or pause the logger app on the phone (or disable its background location permission). At the server level, you can also **Replace token** to revoke the old token immediately, and update the phone when you want it to resume. There is no documented built-in "pause tracking" toggle in the UI.

### How do I remove a device or a phone I no longer use?

- Device that has never recorded data: **Manage devices → Remove unused device**.
- Device with history: removal is blocked (`409`) to preserve trip history; use **Replace token** so the phone can no longer upload, and remove the logger from the phone. To erase all history, refer to [Privacy-and-Security](Privacy-and-Security).

### I lost my token. Can I see it again?

No. Tokens are shown once; the server stores only a SHA-256 hash. Use **Manage devices → Replace token** to get a new token and update the logger. History is preserved.

### Does it use a lot of phone battery?

It can be tuned. Overland's recommended continuous mode with 10–15 m distance filter and 3–5 s moving interval is a balance between detail and battery. OwnTracks with significant-change mode while parked plus Move Mode/CarPlay/Driving shortcut avoids continuous GPS when stationary. Larger distance filters and longer intervals reduce battery use at the cost of route detail.

### Will it drain my Home Assistant host's RAM/CPU?

Valhalla runs only when local tiles are installed and routing is Local. You can cap workers (`server_threads`, 1–4, default 2) and shared tile cache (`max_cache_size_mb`, 256–2048, default 512). On 8 GB HAOS hosts, prefer pre-built region downloads and avoid building large extracts locally. Built-in Valhalla has a health check/watchdog and boots cleanly in a `no_tiles` state.

### Why do I see `not_home` in the device tracker while the person is driving?

The `device_tracker` reports a zone/place only once a vehicle has stopped there (or immediately for pedestrian travel mode); while moving it reports `not_home`. The live map still shows the position, road, speed, and trail. This avoids flapping through zones while passing by.

### Do downloaded maps count against my Home Assistant backups?

No. `backup_exclude: ["maps/*"]` excludes downloaded maps in `/data/maps/` from Home Assistant add-on backups, keeping backups small. Your SQLite database `/data/whereabouts.db` and `/data/whereabouts_settings.json` are included, so devices, tokens (hashed), trips, places, and settings are preserved. Re-download regions after restoring if you need them.

### Do I need a cloud account or tunnel?

No account is required. A tunnel (such as Cloudflare Tunnel via the `cloudflared` add-on) is only needed if phones should upload while away from home. Tunnel **only** port `8125` (preferably only `/ingest/*` paths and `GET /health`), never the UI port `8099`. LAN-only or VPN setups work without any tunnel.

### Can I change the map to my own style or use my own Valhalla server?

Yes. Under **Maps & Routing → Advanced settings** you can set a custom MapLibre style JSON URL for online maps and configure a remote Valhalla URL + API key (query parameter, Bearer, or `X-API-Key`). See [Maps-and-Routing](Maps-and-Routing).

### Does Whereabouts work without Home Assistant?

The add-on requires Home Assistant (Supervisor) for installation, Ingress authentication, zones, and optional MQTT/events. The backend can be run locally for development outside Home Assistant with environment overrides (see [Development](Development)), but that is intended for development/testing, not production use.

### How do I automate notifications?

Use the `whereabouts_trip_started`, `whereabouts_trip_ended`, `whereabouts_place_entered`, and `whereabouts_place_exited` events, or the MQTT entities (`device_tracker.whereabouts_<slug>`, `sensor.whereabouts_<slug>_current_road`, `sensor.whereabouts_<slug>_last_trip`). Copy-paste automation examples are in [Home-Assistant-Integration](Home-Assistant-Integration).

### Why do my zones take a while to appear or update?

Whereabouts syncs `zone.*` states at startup and every 5 minutes. Existing places are kept during Home Assistant outages. Restart the add-on or wait up to 5 minutes after editing zones.

### What happens to trips if the add-on restarts?

On startup, trips in `finalising` are requeued and processed, and active trips with no fix for 6 hours are closed. Stored trips, devices, and places are not lost.

### I found a bug or want to contribute. Where do I start?

See [Development](Development) for repository layout, local backend/frontend setup, test commands, region catalog/Worker details, and the PR checklist. Report issues at [github.com/MS2620/whereabouts/issues](https://github.com/MS2620/whereabouts/issues) and redact tokens, hostnames, and real locations.

### I'm upgrading from RoadTrack 1.x. What do I need to do?

Whereabouts 2.0 detects legacy RoadTrack data and assets automatically. You mainly need to update automations from `roadtrack_*` entities/events to `whereabouts_*`, clear any `valhalla_url` pointing at the old `local-valhalla-gb:8002` add-on, and uninstall `valhalla_gb` once verified. Full steps: [Upgrading-from-RoadTrack](Upgrading-from-RoadTrack).
