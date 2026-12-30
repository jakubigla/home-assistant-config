# Boiler Room

> Door + motion lighting and gas leak alerting for the ground-floor boiler room.

**Package:** `boiler_room` | **Path:** `packages/areas/ground-floor/boiler-room/`
**Floor:** Ground floor (Parter) | **Area:** 3.33 m²

## How It Works

### Lighting

The light follows two sensors: the house-side door contact (`binary_sensor.boiler_room_door`) and the P1 motion sensor (`binary_sensor.boiler_room_occupancy`). Either one opening or tripping turns the light on instantly -- the door usually beats the PIR, so there is no wait on entry.

While the house door is open, the light stays on regardless of motion. Closing the door starts the exit path: the automation waits for motion to clear (the P1 is usually still on from the movement at the door), gives a 10-second grace, then switches off. If motion re-trips during that window -- someone closed the door from inside -- the run restarts and the light stays on.

The room has a second door to the garage with no contact sensor, so a closed house door does not mean the room is empty. With the house door closed, motion alone decides: the light goes off after 30 seconds of no motion. If the light was switched on by hand (wall switch or app, not the automation), both the no-motion off and the door-close grace stretch to 2 minutes. A 15-minute no-motion safety turns it off even if the house door is left open.

<!-- svg:keep -->
<img src="docs/presence.svg" alt="Animated floor plan: stepping into the boiler room trips the occupancy sensor and the light comes on; the light switches off 10 seconds after the room goes vacant">
<!-- /svg:keep -->

### Gas leak alert

Gas detection sends an iOS critical alert to both phones (bypasses silent mode and Focus). Detector tamper or the detector going offline sends a regular push -- a dead detector is a silent failure of the only gas protection.

### Heating

- **Floor (hc2)** follows `sensor.floor_heating_target`; HA owns the schedule.
- **Wall heaters (hc1)** are trimmed from the bedroom reading. No upward step while `binary_sensor.bedroom_airing` is on (window open or room recovering). Setback from 21:30 once the office is empty; after that only a 10-min stay before 22:30 lifts it.
- **Away** (`binary_sensor.heating_away`): floor 19, hc1 levels 21/18. When the ground floor cools under 21.5 °C on a long absence, hc1 is parked in manual at 17 °C (`input_boolean.wall_heaters_parked`) and returns to auto when away ends or the bedroom drops under 17 °C.

## Gotchas

- **P1 detection interval stays at 2 s.** A fast sensor is what lets the door-close path tell "walked out" from "shut myself in". The no-motion delay (30 s, 2 min when switched on by hand — not a longer P1 interval) covers standing still.
- **Manual vs automatic is read from the light's context.** No `parent_id` = switched on by hand; switch_as_x copies the wall relay's context onto `light.boiler_room`.
- **Old 10 s off was too short.** Visits are longer than the original "p95 < 10 s" estimate; standing still at the boiler for ~14 s used to drop the light mid-visit.
- **Garage-side entry is motion-only.** Coming in through the garage door has the normal PIR latency -- only the house door is sensored.
- No darkness check -- the room has no windows.

## Cleaning mode

While `input_boolean.cleaning_mode` is on (misc package, phone Home toggle, auto-off 20:00) these automations are paused, so nothing switches by itself while the cleaners are in: *boiler_room_lights_on_when_occupied*. Lights stay as the cleaners leave them; normal behaviour resumes on the next trigger after the mode ends.

## Entities

## Dependencies

- `binary_sensor.boiler_room_door` -- house-side door contact (Aqara P2, Matter)
- `binary_sensor.boiler_room_occupancy` -- Aqara P1 motion sensor (Zigbee2MQTT)
- `light.boiler_room` -- ceiling light
- `binary_sensor.boiler_room_gas_detector_gas`, `binary_sensor.boiler_room_gas_detector_tamper` -- gas detector

## File Index

| File | Purpose |
|------|---------|
| `config.yaml` | Package entry point; includes the automations directory |
| `automations/boiler_room_lights_on_when_occupied.yaml` | Door + motion light: instant on, door-close exit, 30 s no-motion off (2 min if switched on by hand), 15 min safety |
| `automations/boiler_room_gas_leak_alert.yaml` | Critical push on gas, warning on tamper / detector offline |
| `automations/boiler_room_floor_heating_schedule.yaml` | Keeps hc2 at the HA floor target |
| `automations/boiler_room_wall_heaters_follow_bedroom.yaml` | Trims hc1 from the bedroom; away and evening setback |
| `automations/boiler_room_wall_heaters_park_when_away.yaml` | hc1 in manual at 17 °C on a long absence |
| `templates/` | Heating targets, away, bedroom demand and airing flags |
