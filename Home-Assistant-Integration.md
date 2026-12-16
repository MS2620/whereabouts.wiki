# Home Assistant Integration

Whereabouts integrates with Home Assistant in three ways:

1. **HA Zones** — places are synced from Home Assistant `zone.*` states.
2. **MQTT Discovery** — publishes a `device_tracker` and two sensors per registered device when an MQTT broker is available.
3. **Event Bus** — fires `whereabouts_*` events for use in automations and notifications.

All Home Assistant calls are best-effort: if Home Assistant, the Supervisor, or the MQTT broker is unavailable, ingestion and trip processing keep running and recover automatically. `SUPERVISOR_TOKEN` (injected by the Supervisor into the add-on) enables zone sync, events, and MQTT; without it those calls are skipped and everything else still works.

---

## Home Assistant Zones → Places

- Whereabouts reads all `zone.*` states through the Supervisor Core API at **startup** and **every 5 minutes** (`ZONE_SYNC_INTERVAL_S = 300`).
- Each zone becomes a place with its friendly name, latitude/longitude, radius (defaults to 100 m if missing/invalid), and icon. Zones without valid coordinates are ignored.
- If Home Assistant is unreachable, the existing stored places are kept — an outage never deletes your places. Only when HA answers with an empty zone list are zones removed.
- A device's current place is used for dwell timing (`zone_dwell_seconds` instead of `trip_dwell_seconds`), the `place` attribute and MQTT state, trip `start_place`/`end_place`, and `whereabouts_place_*` events.

> **Tip:** Create or edit zones in Home Assistant (e.g. `Home`, `Office`, `Gym`) and wait up to 5 minutes (or restart the add-on) for Whereabouts to pick up changes.

---

## MQTT Discovery entities

When an MQTT broker is configured in Home Assistant (for example the Mosquitto add-on), Whereabouts discovers broker credentials via the Supervisor (`GET /services/mqtt`) and publishes MQTT Discovery configs under the default prefix `homeassistant`.

- Discovery configs are published on first publish and refreshed at most every 10 minutes per topic.
- State updates are published on every position change while parked, at the live-match rate while driving, and after trip finalisation.
- Device name slugification: lowercase, accents stripped, runs of non-alphanumeric characters become `_`. For example, a device named `Alex's iPhone` becomes `whereabouts_alex_s_iphone`.

### Entities per device

| Entity ID | Friendly name | State | Key attributes |
|---|---|---|---|
| `device_tracker.whereabouts_<slug>` | Whereabouts `<name>` | `home`, `not_home`, or the zone's friendly name (e.g. `Office`) | `latitude`, `longitude`, `battery_level`, `is_charging`, `speed_mph`, `bearing`, `speed_limit_mph`, `road`, `place`, `entity_picture`, `motion_state`, `travel_mode`, `last_seen`, `place_entered_at`, `active_trip_id` |
| `sensor.whereabouts_<slug>_current_road` | Whereabouts `<name>` current road | Current road name while moving; the last place name when parked; `unknown` otherwise | — |
| `sensor.whereabouts_<slug>_last_trip` | Whereabouts `<name>` last trip | Road distance of the last completed trip in **miles** (device class `distance`, unit `mi`, 2 decimals) | `trip_id`, `status`, `travel_mode`, `start_place`, `end_place`, `started_at`, `ended_at`, `total_duration_s`, `moving_duration_s`, `stopped_duration_s`, `avg_moving_mph`, `max_speed_mph`, `match_confidence`, `speeding_event_count`, `harsh_brake_count`, `rapid_accel_count`, `road_distance_m`, `road_distance_miles`, `route_summary` |

### MQTT topics

State topics are rooted at `whereabouts/<slug>/` (independent of the discovery prefix, which defaults to `homeassistant` and can be changed with `WHEREABOUTS_MQTT_DISCOVERY_PREFIX`):

| Topic | Payload |
|---|---|
| `whereabouts/<slug>/state` | Device tracker state string |
| `whereabouts/<slug>/attributes` | JSON object of tracker attributes |
| `whereabouts/<slug>/current_road` | Road or place name (or `unknown`) |
| `whereabouts/<slug>/last_trip` | Last trip road distance in miles (e.g. `5.34`) |
| `whereabouts/<slug>/last_trip_attributes` | JSON object of last-trip attributes |

Discovery config topics follow the standard format:

```text
homeassistant/device_tracker/whereabouts_<slug>/config
homeassistant/sensor/whereabouts_<slug>_current_road/config
homeassistant/sensor/whereabouts_<slug>_last_trip/config
```

> **Note:** `device_tracker` state behavior: while a device is moving in a vehicle it reports `not_home`; once it is parked — or immediately when the travel mode is `pedestrian` — it reports the place name (`home`, or a zone friendly name). The `last_trip` sensor state is always in miles, regardless of the UI display units setting; use `road_distance_miles`/`road_distance_m` attributes or a template if you want other units.

### Viewing entities in Home Assistant

After a device has reported at least once (and MQTT is configured):

1. Go to **Settings -> Devices & services -> Entities** and search for `whereabouts`.
2. Or go to **Settings -> Devices & services -> MQTT** to see the discovered device (`Whereabouts GPS` model, manufacturer `Whereabouts`).
3. Add the `device_tracker` or sensors to a Lovelace card, e.g.:

```yaml
type: entities
title: Family
entities:
  - entity: device_tracker.whereabouts_alex_s_iphone
  - entity: sensor.whereabouts_alex_s_iphone_current_road
  - entity: sensor.whereabouts_alex_s_iphone_last_trip
```

You can also use a Map card with the device tracker entities:

```yaml
type: map
entities:
  - device_tracker.whereabouts_alex_s_iphone
  - device_tracker.whereabouts_sam_s_iphone
```

---

## Home Assistant events

Whereabouts fires four events on the Home Assistant event bus through the Core API. Timestamps are UTC Unix seconds (integers). The `device` field is the device name as entered in Whereabouts.

### `whereabouts_trip_started`

| Field | Type | Description |
|---|---|---|
| `device` | string | Device name |
| `trip_id` | int | Trip ID |
| `travel_mode` | string | e.g. `auto`, `bicycle`, `pedestrian` |
| `started_at` | int | Trip start (UTC Unix seconds; backdated up to 60 s to parked anchors) |
| `start_place` | string \| null | Starting HA Zone name, if any |

### `whereabouts_trip_ended`

| Field | Type | Description |
|---|---|---|
| `device` | string | Device name |
| `trip_id` | int | Trip ID |
| `travel_mode` | string | e.g. `auto`, `bicycle`, `pedestrian` |
| `start_place` | string \| null | Starting HA Zone name, if any |
| `end_place` | string \| null | Ending HA Zone name, if any |
| `road_distance_m` | number \| null | Road distance in meters |
| `total_duration_s` | int \| null | Total trip duration in seconds |
| `max_speed_mph` | number \| null | Maximum speed in mph |
| `speeding_event_count` | int \| null | Number of speeding events |
| `harsh_brake_count` | int \| null | Number of harsh-braking events |

*(The trip-ended event does not include `rapid_accel_count`, `avg_moving_mph`, so retrieve those from the `sensor.whereabouts_<slug>_last_trip` attributes or the UI if needed.)*

### `whereabouts_place_entered`

| Field | Type | Description |
|---|---|---|
| `device` | string | Device name |
| `place` | string | Zone friendly name |
| `ts_utc` | int | Fix timestamp (UTC Unix seconds) |

### `whereabouts_place_exited`

| Field | Type | Description |
|---|---|---|
| `device` | string | Device name |
| `place` | string | Zone friendly name of the place being left |
| `ts_utc` | int | Fix timestamp (UTC Unix seconds) |

- Place events fire when a valid fix moves a device into or out of a known HA Zone (including transitions directly from one zone to another: the old zone exit fires before the new zone enter).
- Events are triggered from ingest processing after the database commit and are never allowed to block or break ingestion; delivery failures are logged and skipped.

---

## Automation examples

### Notify when someone arrives home

```yaml
alias: "Whereabouts: arrival notification"
trigger:
  - platform: event
    event_type: whereabouts_place_entered
    event_data:
      place: Home
action:
  - service: notify.mobile_app_<phone>
    data:
      title: "{{ trigger.event.data.device }} is home"
      message: "Arrived at {{ trigger.event.data.place }}"
mode: single
```

### Notify when a trip ends (with distance and duration)

```yaml
alias: "Whereabouts: trip summary"
trigger:
  - platform: event
    event_type: whereabouts_trip_ended
action:
  - service: notify.mobile_app_<phone>
    data:
      title: "{{ trigger.event.data.device }} arrived"
      message: >-
        Trip finished{% if trigger.event.data.end_place %} at {{ trigger.event.data.end_place }}{% endif %}:
        {{ (trigger.event.data.road_distance_m / 1000) | round(1) }} km,
        {{ (trigger.event.data.total_duration_s / 60) | round(0) }} min,
        max {{ trigger.event.data.max_speed_mph | round(0) }} mph.
        Speeding: {{ trigger.event.data.speeding_event_count }},
        harsh brakes: {{ trigger.event.data.harsh_brake_count }}.
mode: queued
```

### Alert on harsh braking or speeding during a trip

```yaml
alias: "Whereabouts: driving events"
trigger:
  - platform: event
    event_type: whereabouts_trip_ended
condition:
  - condition: template
    value_template: >-
      {{ (trigger.event.data.harsh_brake_count or 0) > 0
         or (trigger.event.data.speeding_event_count or 0) > 0 }}
action:
  - service: notify.mobile_app_<phone>
    data:
      title: "Driving report for {{ trigger.event.data.device }}"
      message: >-
        Harsh brakes: {{ trigger.event.data.harsh_brake_count or 0 }},
        speeding events: {{ trigger.event.data.speeding_event_count or 0 }}.
mode: single
```

### Turn on lights / open garage when a specific person enters a zone

```yaml
alias: "Whereabouts: welcome home"
trigger:
  - platform: event
    event_type: whereabouts_place_entered
    event_data:
      device: "Alex's iPhone"
      place: Home
action:
  - service: light.turn_on
    target:
      entity_id: light.hallway
mode: single
```

### Notify when someone leaves a zone

```yaml
alias: "Whereabouts: left work"
trigger:
  - platform: event
    event_type: whereabouts_place_exited
    event_data:
      place: Office
action:
  - service: notify.mobile_app_<phone>
    data:
      title: "{{ trigger.event.data.device }} left {{ trigger.event.data.place }}"
      message: "Left at {{ trigger.event.data.ts_utc | timestamp_custom('%H:%M') }}"
mode: single
```

> **Tip:** The `device` value in event data must exactly match the name shown in Whereabouts (including case and punctuation). Use **Developer Tools → Events → Listen to events** in Home Assistant with `whereabouts_trip_ended` (or another event name) to inspect real payloads while testing.

### Using the MQTT sensors in templates

```yaml
# Example: last trip distance in kilometers from the sensor state (miles)
{{ (states('sensor.whereabouts_alex_s_iphone_last_trip') | float(0) * 1.609344) | round(2) }} km
```

```yaml
# Example: current road or last place
{{ state_attr('device_tracker.whereabouts_alex_s_iphone', 'road')
   or state_attr('device_tracker.whereabouts_alex_s_iphone', 'place')
   or 'unknown' }}
```

---

## Zones, places, and MQTT behavior details

- `device_tracker` coordinates prefer the road-snapped position when available, otherwise fall back to the raw fix.
- `battery_level` is rounded to an integer for 0–100 values; `entity_picture` is populated only for relative avatar URLs (e.g. Home Assistant `/api/...` paths).
- `current_road` reports the place name while `PARKED`, the current road while moving, and `unknown` if neither is known.
- `last_trip` is updated after trip finalisation and carries the full trip attribute set including `route_summary` (a decoded list of `{ road_name, length_m, percentage }`).

---

## Requirements and troubleshooting quick checks

| Requirement | How to verify |
|---|---|
| MQTT broker installed and configured in HA | **Settings -> Devices & services -> MQTT** shows a broker; or add-on **Mosquitto broker** is running (Whereabouts declares `mqtt:want`). |
| Discovery enabled on the broker integration | HA MQTT integration normally discovers entities under the `homeassistant` prefix automatically. |
| Add-on restarted after installing MQTT | Restart Whereabouts so broker discovery succeeds. |
| Events delivered | Check the add-on log for `HA event ... not delivered` warnings; confirm `homeassistant_api: true` is part of the add-on manifest (it is by default). |
| Zones synced | Check `zone.*` entities exist with latitude/longitude attributes; wait up to 5 minutes or restart the add-on. |

More help: [Troubleshooting](Troubleshooting).
