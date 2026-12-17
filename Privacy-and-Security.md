# Privacy and Security

Whereabouts is built local-first: your family's location history stays on your Home Assistant server unless you explicitly opt into a feature that sends data elsewhere. This page explains where data lives, what security controls exist, and what leaves your network in each mode.

---

## Consent and household policy

- Obtain **explicit consent** from every tracked household member before pairing phones.
- Agree in advance on how tracking can be paused (e.g. disabling the logger app or rotating the device token), who can access Home Assistant, and how history is removed.
- Location data is sensitive. Treat Home Assistant accounts, backups, and device tokens as secrets.

---

## Where data is stored

| Data | Location | Notes |
|---|---|---|
| Devices, token hashes, raw fixes, trips, matched roads, events, places | `/data/whereabouts.db` (SQLite in WAL mode) | Local to the add-on. Included in Home Assistant add-on backups. |
| UI settings, selected region, remote Valhalla URL/API key | `/data/whereabouts_settings.json` | File mode `0600`. Remote API key is redacted in every API response; only a `has_remote_api_key` boolean is exposed to the frontend. |
| Downloaded maps and Valhalla tiles | `/data/maps/` | Excluded from Home Assistant backups (`backup_exclude: ["maps/*"]`). |
| Raw bearer tokens | **Never stored** | Only a SHA-256 hash is stored. The plaintext token is shown once at device creation/rotation. |

> **Backup caution:** Home Assistant backups include `/data/whereabouts.db` and `/data/whereabouts_settings.json`. Store backups securely — they contain location history and (if configured) your remote Valhalla API key. If you share logs or backups for debugging, redact both files.

---

## Token and authentication model

### Phone ingestion tokens

- Each device gets a fresh **256-bit URL-safe bearer token** via `secrets.token_urlsafe(32)`.
- Tokens are shown **once** in the UI and never stored client-side.
- The server stores only the **SHA-256 hash**, and compares presented tokens in **constant time** against every stored hash. There is no plaintext token table to leak.
- Rotating a token (**Manage devices → Replace token**) invalidates the old token immediately while preserving trip history.
- Devices that have never recorded data can be removed; devices with history return `409` so evidence/history is preserved, and their token can still be rotated.
- Ingestion requests without a valid token get `401`. The token is sent as `Authorization: Bearer <token>`, or as the password of HTTP Basic authentication (OwnTracks).

### UI access

- The Web UI is served through Home Assistant **Ingress** on internal port `8099`, protected by your Home Assistant authentication (including MFA if enabled).
- Port `8099` is **not published** as a host port.
- The backend enforces an **Ingress source allow-list**: only the Home Assistant Supervisor's fixed internal address (`172.30.32.2`) and loopback (`127.0.0.1` / `::1`) may connect to the UI listener. This prevents another container on the Supervisor Docker network from bypassing Home Assistant auth. `X-Forwarded-For` is not trusted.
- A source rejection returns HTTP `403` (or WebSocket close code `1008`).
- Never expose port `8099` through a router port-forward, reverse proxy, or tunnel.

---

## Network exposure and tunnels

| Listener | Port | Reachable from | Routes |
|---|---|---|---|
| UI | `8099` | HA Ingress + loopback only (internal) | UI, WebSocket, trip/device APIs, PMTiles |
| Ingestion | `8125/tcp` (published) | Host network / LAN / optional tunnel | `POST /ingest/overland`, `POST /ingest/owntracks`, `GET /health` only |

The ingestion listener has **no UI or read/query endpoints**. A person who reaches `/health` learns only that the service is running; they cannot read location data. A person who reaches `/ingest/overland` or `/ingest/owntracks` without a valid per-device token gets `401`.

### If you use a tunnel for remote ingestion

- Tunnel **only** to port `8125`, never `8099`.
- Recommended Cloudflare WAF rule on the tunnel hostname: allow only `POST` requests to paths under `/ingest/` (optionally `GET /health`); block everything else.
- Use HTTPS (tunnels terminate TLS for you) so bearer tokens are never sent in cleartext over the internet.
- Rotate tokens if a phone is lost, a token was posted in a screenshot/log, or you suspect exposure.

> **LAN-only use:** If phones only upload while on home Wi-Fi or over a VPN, don't open a tunnel at all; point loggers at `http://<haos-lan-ip>:8125`.

---

## What leaves your server (and when)

| Feature | Default | What is sent | Where it goes |
|---|---|---|---|
| Core tracking, trips, zones, MQTT, HA events | Always local | Nothing off-host | Stays within your Home Assistant host/broker. |
| Online map display | Used when no offline map is installed (auto) | Standard browser tile/style requests revealing viewed map area | OpenFreeMap (or your custom MapLibre style URL) directly from the browser. |
| Offline map display + Local Valhalla | Opt-in download | Nothing after download | All map tiles and road matching served locally from `/data/maps/`. |
| Cloud region build request | Opt-in button in UI | **Only the region ID** (e.g. `europe/portugal`) | Cloudflare relay Worker → GitHub Actions. No GPS, device names, or account data. |
| Remote Valhalla (trip-end matching) | Opt-in (when you select Remote) | Trip geometry sent when each trip ends; ~1–2 requests per trip | Your configured Valhalla server. |
| Remote Valhalla live matching | **Off by default** | Live position fixes during trips | Same remote server, only if you explicitly enable live remote matching. |
| Frontend assets | Bundled locally | No CDN fonts, sprites, tiles, or analytics | — |

### Cloud region build relay details

The Worker (`cloud/worker/`) is a public, rate-limited front door for missing regions:

- Holds **no user data**.
- Rate-limits per IP and globally per hour.
- Hashes the connecting IP in memory with an hourly bucket salt purely for rate limiting; only a hash prefix is ever logged.
- Deduplicates in-flight requests and dispatches a GitHub Actions build workflow.
- Can be disabled entirely by clearing `worker_url` in the add-on configuration. Hosted regions still download from the catalog; cloud builds are skipped.

### Remote Valhalla credential handling

- Remote API keys are stored in `/data/whereabouts_settings.json` mode `0600`.
- The key is never returned to the frontend; the UI receives `has_remote_api_key: true/false`.
- API keys are never logged; error redaction strips `api_key` query values and auth headers.
- Supported key transports: query parameter `api_key` (default), `Authorization: Bearer`, or `X-API-Key`.

---

## Built-in defenses against bad telemetry

Because ingest endpoints are reachable by design, the backend validates and filters incoming points:

- Strict JSON parsing; malformed bodies return `400`.
- Bearer tokens compared in constant time against hashes; unknown/missing tokens return `401`.
- Coordinates must be valid latitude/longitude; timestamps must be sane; non-finite numbers are discarded.
- Accuracy gate: fixes worse than 50 m are rejected.
- Teleport guard: implied speed above 61 m/s is rejected (requires two agreeing fixes to accept).
- Future timestamps more than 15 minutes ahead are rejected.
- Duplicate timestamps are dropped per batch and against the database.
- Rejected points are stored with `is_valid = 0` and a reason but never drive live state or trips.
- Only one trip finalisation worker and serialized ingestion lock prevent race conditions.
- Supervisor token and MQTT broker credentials are never logged or published in payloads.

---

## Recommended hardening checklist

- [ ] Enable MFA on Home Assistant accounts that can access the Whereabouts panel.
- [ ] Never expose port `8099` to the internet or other untrusted networks.
- [ ] If tunneling ingestion, restrict the tunnel/WAF to `POST /ingest/*` and `GET /health`.
- [ ] Use HTTPS for any remote logger endpoint.
- [ ] Keep phone OS and logger apps updated.
- [ ] Rotate a device token immediately if lost or leaked; remove loggers from retired phones.
- [ ] Keep Home Assistant and the add-on updated (images are pulled from GHCR; update via the Add-on Store).
- [ ] Store Home Assistant backups encrypted/securely; remember they contain the SQLite location database.
- [ ] Set a strong, unique password/API access on a remote Valhalla server if you use one.
- [ ] On shared systems, avoid running `python -m backend.provision <name>` on a live HAOS instance (it logs a live bearer token to the add-on log).
- [ ] Uninstall the legacy `valhalla_gb` add-on after upgrading (not needed in 2.0).

---

## Data retention and removal

- All trip history lives locally in `/data/whereabouts.db`. There is no built-in automatic expiry documented; to erase history, remove the add-on data or restore from a clean backup (back up first if you want to keep anything).
- Remove a device via **Manage devices** only if it has never recorded data; otherwise rotate its token so it can no longer ingest, and delete its history by removing/resetting the add-on data.
- Removing the add-on data also removes downloaded maps in `/data/maps/`; redownload regions after reinstalling if needed.

---

## Reporting security issues

If you believe you have found a security vulnerability in Whereabouts, avoid posting tokens, hostnames, or real location data in a public issue. Contact the repository maintainer privately via GitHub (or open a minimal issue asking for a private channel) and include reproduction steps with redacted placeholders such as `<ingest-host>` and `<token>`.
