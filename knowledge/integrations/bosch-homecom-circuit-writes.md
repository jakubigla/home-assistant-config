---
summary: "Bosch K40: hc2 writes 404 in auto (use manual); away preset 404s; hc1 via comfort/eco numbers (eco < comfort)."
before_action:
  - About to change the floor-heating (hc2) setpoint from an automation, script or dashboard card
  - About to change the wall-heater (hc1) setpoint or schedule from Home Assistant
  - About to use climate.main_heating or climate.floor_heating current_temperature as a room reading
  - About to change select.boiler_room_bosh_junkers_hc1_control_type or another hc1 tune entity
  - About to use the Bosch away preset (climate.set_preset_mode away) for an empty house
on_symptom:
  - "Write to https://pointt-api.bosch-thermotechnology.com/.../heatingCircuits/hc2/manualRoomSetpoint was refused: 404"
  - "floor heating setpoint changed from HA reverts at 06:09 / 08:09 / 23:09"
  - "set the hc1 comfort setpoint but climate.main_heating still shows the old value"
  - "Referenced entities select.boiler_room_bosh_junkers_hc1_control_type are missing or not currently available"
  - "bedroom cold, supply temperature low although the wall heaters are set above the bedroom target"
  - "bedroom too hot at night although the hc1 eco setpoint is low; supply flat ~48 °C"
  - "resource/system/awayMode/enabled was refused: 404"
  - "Endpoint /resource/system/awayMode/enabled returned 500"
  - "number.set_value hc1 comfort/eco rejected: value out of range (min/max)"
---

Bosch/Junkers gas boiler (CW400 controller; "compressor"/"brine" entity names are misleading),
custom `bosch_homecom` (K40 gateway, cloud-polled). Two
circuits: hc1 = wall heaters upstairs (`climate.main_heating`), hc2 = floor heating, whole ground
floor + first-floor bathroom (`climate.floor_heating`).

- **hc2 setpoint writes need `select.bosh_junkers_hc2` = `manual`.** On a K40,
  `climate.set_temperature` writes `manualRoomSetpoint`, which the cloud refuses with 404 while the
  circuit is in `auto`; with `manual` it is accepted (verified 2026-11-19). The integration exposes
  no hc2 comfort/eco numbers. Manual means no Bosch program: whoever writes must own the full
  schedule, night setback included (`boiler_room_floor_heating_schedule` does this while
  `input_boolean.heating_auto_control` is on, and puts hc2 back to `auto` when it is off).
- **Setpoint overrides made in the Bosch app (hc2 in auto) are temporary.** The program resets them
  at its switch points (~06:09 workdays, ~08:09 weekends, ~23:09).
- **Set hc1 with `number.boiler_room_bosh_junkers_hc1_comfort_setpoint` / `_eco_setpoint`.**
  These are the stored program levels (comfort 19.5–30, eco 5–25.5, step 0.5) and work in `auto`.
  `climate.main_heating` shows the new value about 60 s later, after the next poll.
- **Keep hc1 on `roomflowtemp`, with comfort 25–30 (23 at ≥ 3 °C outside, since 2026-12-17) and
  eco 18–20.5 (since 2026-12-03).** hc1
  regulates against the Bosch room sensor on the ground floor (22.5–24.6 °C). A setpoint below that
  reading gives 27–39 °C supply (no upstairs heat); above it, 44–49 °C. Keeping comfort above the
  sensor stops the floor heating starving hc1 by day (the heating engineer's advice). Eco below
  the sensor lets the bedroom cool at night (it has no TRV and shares hc1 with the office): supply
  went from 46 to 42.6 °C within 8 min of the switch. Both climates report that one sensor as
  `current_temperature`, so it is never an upstairs or bedroom reading.
  `boiler_room_wall_heaters_follow_bedroom` trims hc1 from `sensor.bedroom_temperature`.
- **Don't use `wdcoptimized` for hc1: there the setpoint does not move the supply.** From
  2026-11-22 to 2026-12-03 supply stayed at about 48 °C day and night, eco 18 included, with the
  compressor at its 10% minimum, and the bedroom overheated at night.
  `number.boiler_room_bosh_junkers_hc1_max_flow_temperature` (normally 75) is no lever either: a
  cap of 42 moved supply only from 46.3 to 46.0 °C in 6 min.
- **hc1 tune entities (control type, max flow, ...) are built only if the device reported them
  writeable at integration setup.** A leftover state can linger while the entity is not live:
  `select_option` returns 200, logs `Referenced entities ... are missing or not currently
  available` and writes nothing (`last_updated` days old is the tell). Reload the `bosch_homecom`
  config entry, then write; the select re-reads after a write, so its new state is the proof.
- **A number write shows up in state only after the next poll (~60 s).** A second automation run
  right after `number.set_value` still sees the old value: compare against the intended target,
  not "did it change".
- **The away preset does not work on this K40 — don't use it.** `climate.set_preset_mode: away` →
  `async_put_away_mode` → PUT `/system/awayMode/enabled` is refused with 404 (reads of it 500 now
  and then); the automation errors and both circuits keep their schedule (2026-12-11: house empty
  13:50→03:27, hc1 stayed at 28). Away is HA-side: `binary_sensor.heating_away` lowers
  `floor_heating_target` and the wall-heater loop's hc1 levels.
- **hc1 comfort/eco number min/max are frozen when `bosch_homecom` loads.** The Bosch keeps eco <
  comfort, so at that moment comfort min = eco + 0.5 and eco max = comfort − 0.5; later polls update
  the value, not the range (`BoschComK40HcTuneNumber`). A write outside it is rejected by HA. Only a
  config-entry reload refreshes it.
- **To stop hc1 for days use manual mode + a low setpoint, not a low comfort level.** Comfort 21 is
  "no heat" only while the ground-floor sensor is above 21 (2026-12-22: under it after 42 h away,
  394 kWh in an empty house). `select.bosh_junkers_hc1` = `manual`, wait for the poll, then
  `climate.set_temperature`; `auto` restores the program (both writes accepted 2026-12-30).
