# Whereabouts Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/MS2620/whereabouts/main/whereabouts.svg" alt="Whereabouts" width="376">
</p>

**Whereabouts — a self-hosted, privacy-first Life360 alternative for Home Assistant.**  
Your family map, your journey history, your server.

[![Add Whereabouts to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMS2620%2Fwhereabouts)

<p align="center">
  <img src="https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/promo.webp" alt="Whereabouts demo: a live family map, arrival home, and a trip summary" width="900">
</p>

Whereabouts turns GPS updates from your household's phones (**Overland** on iPhone, **OwnTracks** on iPhone or Android) into a live family map, road-snapped journey history, and driving analytics inside Home Assistant — with location history stored in a local SQLite database on your own server.

> **Current add-on version:** `2.0.7` · **Pre-built images:** `amd64` and `aarch64` (no compilation on your host) · **License:** MIT

---

## Quick links

| I want to… | Start here |
|---|---|
| Install Whereabouts on Home Assistant | [Installation](Installation) |
| Set up phones and remote ingestion | [Pairing-Phones](Pairing-Phones) |
| Choose online/offline maps and road matching | [Maps-and-Routing](Maps-and-Routing) |
| Create automations with MQTT entities and HA events | [Home-Assistant-Integration](Home-Assistant-Integration) |
| Understand what stays local and how to secure it | [Privacy-and-Security](Privacy-and-Security) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Read common questions | [FAQ](FAQ) |
| Build, test, or contribute | [Development](Development) |
| Move from RoadTrack 1.x | [Upgrading-from-RoadTrack](Upgrading-from-RoadTrack) |

**Repository:** [github.com/MS2620/whereabouts](https://github.com/MS2620/whereabouts)  
**One-click add repository:** [Add Whereabouts to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FMS2620%2Fwhereabouts)

---

## What Whereabouts does

- **Live Family Map & Named Places** — real-time positions, live vehicle/foot trails, battery and charging state, current street name, live speed, posted speed limit, and dwell time at Home Assistant Zones such as `Home`, `Office`, or `Gym`.
- **Automatic Travel Mode Detection** — distinguishes **Driving**, **Cycling**, and **Walking** from speed and phone motion activity, and hides road speed-limit badges while walking or cycling.
- **Road-Snapped Trip History & Driving Analytics** — completed trips are matched against real roads with built-in Valhalla to compute road distance, moving vs. stopped time, a road-by-road mileage breakdown, a *Speed vs. Posted Limit* chart, and configurable speeding, harsh-braking, and rapid-acceleration events.
- **Online or Offline Maps** — start immediately with worldwide online vector maps (OpenFreeMap, or your own MapLibre style URL), or download offline regional **PMTiles** archives from a 191-region catalog directly inside the add-on.
- **Flexible Routing Modes** — **Local** (built-in Valhalla in the add-on container), **Remote** (bring your own Valhalla URL/API key, defaulting to trip-end matching only), or **GPS Only** (record trips without any routing engine and re-match later).
- **Home Assistant Native** — syncs `zone.*` states, publishes MQTT Discovery entities (`device_tracker` plus road/trip sensors), and fires `whereabouts_*` events for automations.
- **Privacy-First & Local by Default** — raw fixes, trips, road segments, events, and places live in `/data/whereabouts.db`; remote Valhalla only receives trip geometry when you explicitly choose it; no accounts, no subscription, no telemetry.

---

## Screenshots

| Live Map (Dark) | Live Map (Light) |
|---|---|
| ![Live Map Dark](https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/live-map-dark.png) | ![Live Map Light](https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/live-map-light.png) |

| Trip Inspector | Maps & Routing |
|---|---|
| ![Trip Inspector](https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/trip-inspector.png) | ![Maps and Routing](https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/maps-routing.png) |

<p align="center">
  <img src="https://raw.githubusercontent.com/MS2620/whereabouts/main/screenshots/mobile-view.png" alt="Whereabouts mobile layout showing the live map and bottom people sheet" width="360">
</p>

*(Screenshots use synthetic demo routes and aliased people — no real locations.)*

---

## At a glance

| Item | Detail |
|---|---|
| Platform | Home Assistant add-on (HAOS / Supervised) |
| Architectures | `amd64`, `aarch64` |
| UI access | Home Assistant sidebar via Ingress (internal port `8099`, protected by HA auth/MFA) |
| Phone ingestion | Published port `8125/tcp` — `POST /ingest/overland`, `POST /ingest/owntracks`, `GET /health` |
| Local data | `/data/whereabouts.db`, `/data/whereabouts_settings.json` (mode `0600`), `/data/maps/` (excluded from HA backups) |
| Optional cloud region builds | Send only the region ID to the relay Worker; no GPS data |
| License | MIT |

Ready? Head to [Installation](Installation).
