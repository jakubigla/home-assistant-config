---
summary: Relay-fed Zigbee bulbs stay Z2M-offline after power returns; HA skips their commands. Per-device availability off.
before_action:
  - About to put Zigbee bulbs behind a power relay or smart plug
  - About to enable or tune Zigbee2MQTT availability
on_symptom:
  - "Zigbee bulbs unavailable in HA although their relay is on"
  - "TV LEDs don't turn on when the TV turns on"
  - "Failed to ping (attempt 1/1) ... genBasic.read zclVersion timed out"
---

# Z2M availability vs bulbs behind a power relay

- **Z2M availability (on, in `/config/zigbee2mqtt/configuration.yaml`) marks a relay-fed
  bulb offline ~10 min after the relay cuts power — it may never come back by itself.** Tuya
  TS0505B strips (`living_room_tv_up` / `_down`) rejoin silently on power-up: no device announce.
  Z2M's retry ping backs off to hours (22:24, 22:56, 23:57, 01:58, 06:05, 14:12), so they stay
  offline long after the relay is on.
- **HA skips service calls to `unavailable` entities — `light.turn_on` is a silent no-op.** No log
  error, trace step looks fine; the automation's retry-if-off branch doesn't help either.
  (2026-11-29: TV LEDs dark although TV automation + relay worked; see missing-entity-silent-noop.)
- **Diagnose with a read, not a toggle:** `mqtt.publish` topic `zigbee2mqtt/<name>/get`, payload
  `{"state":""}`. A powered bulb answers within a second and flips online — proves it was reachable.
- **Fix: per-device `availability: false`** under the device's `friendly_name` in the Z2M config,
  then restart the Z2M add-on (~30 s Zigbee gap). Discovery then uses only `zigbee2mqtt/bridge/state`
  for that device, so HA always sends commands. The Z2M config is **not in this repo** — edit on the
  box over SSH, back it up first (`configuration.yaml.bak-<date>`).
- **Only for bulbs whose power is cut on purpose.** A device whose `lastSeen` in
  `/config/zigbee2mqtt/database.db` is weeks old is gone from the mesh (2026-11-29: `bedroom_leds`
  last seen 2026-10-26, `attic_snapback_leds` 2026-08-18) — disabling availability just hides it.
  Re-pair instead.
- Related: relay-feeds-zigbee-bulbs (why not to cut such relays to switch lights off).
