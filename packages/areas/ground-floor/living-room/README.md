# Living Room

> TV-driven mood lighting with cube-selected scenes, automated curtains, humidity control and an
> AC that switches itself off when the room empties.

**Package:** `living_room` | **Path:** `packages/areas/ground-floor/living-room/`
**Floor:** Ground floor (Parter) | **Area:** 38.76 m²

## How It Works

### TV & Media

The TV is one universal media player, `media_player.living_room_tv`, wrapping the Sony Bravia,
Chromecast and Apple TV. Apple TV becomes the active child when the Bravia's source is
"Living Room Ap" and the Apple TV isn't off; otherwise the Bravia is in charge. All power and
transport commands go through the Bravia.

**Power-on is detected by push, not polling.** braviatv checks the TV only every 120 s while it
answers `standby` (the norm since it went wired), which made the lights lag up to two minutes.
Android TV Remote (`media_player.living_room_tv_android`) reports power-on within a second, and
`living_room_tv_power_on_refresh` then forces an immediate Bravia refresh. TV-on → LEDs on takes
about 1.5 s.

### Scenes

`input_select.living_room_scene` is a **mode flag**, not a light controller: the Aqara Cube sets it
and the TV automation reads it to decide how lights react to the TV. Nothing applies a scene
directly.

| Cube | Scene | Meaning |
|------|-------|---------|
| Side 1 | `none` | Opt out — the TV never drives lights (only TV-off still switches the TV LEDs off) |
| Side 2 | `cinema` | Immersive: darkens the rest of the ground floor while playing |
| Side 3 | `dining` | Default: TV LEDs follow the TV, but nothing else gets turned off |
| Shake | — | Re-evaluate the current scene against the TV's state (ignored in `none`) |

Cinema lasts one viewing session: 10 s after the TV turns off, the scene falls back to `dining`.
Flipping the cube while the TV is off does nothing until the TV comes on.

### TV Lighting

The two strips behind the TV (`light.living_room_tv_up` / `_down`) sit behind a power relay
(`light.living_room_tv_leds_power`). The automation powers the relay and sets the strips in one go
through `light.living_room_tv_leds_with_power`, in warm orange (RGB 255, 193, 132). Mood lighting
only happens when `binary_sensor.living_room_is_dark` is on:

| TV state | TV LEDs | Corner lamp | Standing lamp |
|----------|---------|-------------|---------------|
| Playing | 20% | 1% | off (cinema), untouched (dining) |
| Paused | 100% | 30% | **on**, immediately |
| Idle / on | 50% | 30% | off (cinema), untouched (dining) |
| Off | off | on, as a fallback | untouched |

While playing in **cinema** with the common area empty, the rest of the ground floor's lights
switch off, plus the toilet if nobody's in it. Playing in daylight switches the TV LEDs off in
cinema and on in dining. If dusk falls mid-show, the current TV state is re-applied so mood
lighting arrives without a pause. The TV-off corner-lamp fallback needs all three: dark, someone
on the ground floor, and no powerful lights already on.

### Covers

Both curtains (`cover.living_room_main`, `cover.living_room_left`) close when
`binary_sensor.dark_for_curtains` turns on. They open when it turns off or at 07:00, whichever
comes first, and only send a command if a cover isn't already where it should be.

<!-- svg:keep -->
<img src="docs/curtains.svg" alt="Animated floor plan: when it gets dark both living-room covers (main and left, side by side on the glazed terrace wall) slide down and close; at daylight or 07:00 they slide back up and open">
<!-- /svg:keep -->

### Climate

**Humidifier.** It stays physically on; only `input_boolean.living_room_humidification_active`
flips. That flag is set from the standalone `sensor.living_room_hygro_humidity` (more accurate than
the built-in sensor, and available while the humidifier is off), with hysteresis:

| Period | Activate below | Deactivate at |
|--------|----------------|---------------|
| Evening prep (17:00 → bedtime) | 40% | 45% |
| Otherwise | 38% | 40% |

Fan speed scales with the gap to target: 20% under 3 points, then 40 / 60 / 80%. It is capped at
40% while anyone is on the ground floor, and idles at 20% when the flag is off.
`sensor.living_room_humidifier_target_speed` exposes humidity, gap, mode and cap as attributes.
After the humidifier has been unavailable for 24 h (unplugged for the season), the active flag is
cleared.

<!-- svg:keep -->
<img src="docs/humidifier.svg" alt="Animated floor plan: when living-room humidity drops below the on-target the fan ramps to its proportional speed and mist rises from the humidifier beside the console, then as humidity climbs back to the off-target the unit drops to idle">
<!-- /svg:keep -->

**AC.** `climate.living_room` turns off 5 min after `binary_sensor.living_room_presence` goes
empty. There's no override flag: to pre-cool for guests, disable the automation for the evening.

### Painting Bulb Feed

`switch.ground_floor_painting_walls` (a gang on the dining-room module, registered in the Kitchen
area) is the mains feed of the Tapo painting bulb, so it must stay on. If it's cut by a button
press, it goes straight back on and the bulb is returned to the state it had before. After a power
cut it's re-sent ON 2 min after Zigbee2MQTT comes back online.

### Darkness

`binary_sensor.living_room_is_dark` is on whenever `binary_sensor.outdoor_is_dark` is. Otherwise it
uses `sensor.living_room_illuminance` with hysteresis: on below 7 lux, off above 10, with a 5 s
on-delay and a 30 s off-delay.

## Gotchas

- **Restarts and reloads never turn lights on.** The TV automation re-evaluates on start and
  reload, but every light-ON branch is blocked for that trigger, so only stale states get cleared.
- **The TV strips have Zigbee2MQTT availability turned off** (per device, in the Z2M config on the
  box, not in this repo). Otherwise they stay "unavailable" after their relay powers them back up,
  and HA silently skips every turn-on. See the `z2m-relay-fed-bulbs-stay-offline` knowledge leaf.
- **Don't test the TV lights by reloading the braviatv entry.** The entity goes
  `off → unavailable → on`, `unavailable` isn't a valid "from" state, and nothing fires. Use a real
  TV off → on.
- `buffering` counts as a "from" state, so a streaming app's idle → buffering → playing fires the
  playing branch on the very first play.
- The scene `input_select` has no `initial:`, so it survives restarts on purpose.
- The cover group is called `cover.ground_floor`, but it only holds these two curtains.
- `binary_sensor.living_room_tv_is_playing` is broken (it compares illuminance with "playing") and
  unused.
- The TV automation's description still mentions the kitchen LEDs being blocked during cinema.
  Nothing in the kitchen package checks the scene any more.
- **Party mode** (`input_boolean.party_mode`) freezes the curtains and the cube.
  **Cleaning mode** (`input_boolean.cleaning_mode`) pauses the curtains, the humidity control and
  the AC-off-when-vacant automation.

## Entities

**Media:** `media_player.living_room_tv` (universal), `media_player.living_room_tv_android`
(power-on push signal)
**Lights:** `light.living_room_tv_leds` (strips up + down), `light.living_room_tv_leds_with_power`
(strips + relay)
**Sensors:** `binary_sensor.living_room_is_dark`, `sensor.living_room_humidifier_target_speed`,
`binary_sensor.living_room_tv_is_playing` (unused)
**State:** `input_select.living_room_scene` (none / cinema / dining),
`input_button.living_room_scene_reapply`, `input_boolean.living_room_humidification_active`
**Covers:** `cover.ground_floor` (main + left)

## Dependencies

- `sensor.jakubs_cube_side`, plus the cube's shake action — Aqara Cube (throw is handled in
  `misc_cube_control`)
- `binary_sensor.dark_for_curtains`, `binary_sensor.outdoor_is_dark` — bootstrap darkness
- `binary_sensor.ground_floor_presence`, `binary_sensor.common_area_presence`,
  `binary_sensor.toilet_presence`, `binary_sensor.living_room_presence` — presence package
- `light.ground_floor_powerful`, `light.ground_floor_non_living_room`, `light.toilet` — floor and
  neighbouring light groups
- `binary_sensor.evening_prep`, `binary_sensor.office_hours` — time-of-day periods
- `input_boolean.party_mode`, `input_boolean.cleaning_mode` — misc package flags
- `light.living_room_painting_bulb` (tplink), `switch.ground_floor_painting_walls` (Zigbee module)

## File Index

| File | Purpose |
|------|---------|
| `config.yaml` | Package entry; cover group, scene select, reapply button, humidification flag |
| `automations/living_room_tv_playback.yaml` | TV state × scene × darkness → TV LEDs, corner and standing lamps |
| `automations/living_room_tv_power_on_refresh.yaml` | Android TV Remote power-on → immediate Bravia refresh |
| `automations/living_room_scene_cube.yaml` | Cube sides → scene flag, shake → reapply button |
| `automations/living_room_scene_reset_tv_off.yaml` | Cinema → dining 10 s after TV off |
| `automations/living_room_curtains.yaml` | Close at dark, open at light or 07:00 |
| `automations/living_room_humidifier_on_off.yaml` | Humidification flag from hygro humidity, with hysteresis |
| `automations/living_room_humidifier_fan_speed.yaml` | Apply the computed fan speed |
| `automations/living_room_humidifier_flag_reset_offline.yaml` | Clear the flag after 24 h offline |
| `automations/living_room_ac_off_when_vacant.yaml` | AC off 5 min after the room empties |
| `automations/living_room_painting_feed_always_on.yaml` | Keep the painting bulb's mains feed on |
| `lights/group_tv_leds.yaml` | TV strips group |
| `lights/group_tv_leds_with_power.yaml` | TV strips + power relay group |
| `media_players/tv.yaml` | Universal TV player (Bravia, Cast, Apple TV) |
| `templates/binary_sensors/living_room_is_dark.yaml` | Darkness with hysteresis and outdoor override |
| `templates/binary_sensors/living_room_tv_is_playing.yaml` | Broken, unused |
| `templates/sensors/living_room_humidifier_target_speed.yaml` | Proportional fan speed with presence cap |
| `docs/` | Curtain and humidifier animations plus shared `layout.yaml` |
