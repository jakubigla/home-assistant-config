# Kitchen

> Presence-based LED lighting with a cooking mode override and wall-tablet screen control.

**Package:** `kitchen` | **Path:** `packages/areas/ground-floor/kitchen/`
**Floor:** Ground floor (Parter) | **Area:** 13.35 m²

## How It Works

### Lighting and Presence

Automation manages the kitchen LED strip (`light.kitchen_led`) and the island light. When presence is detected and the room is dark, the LED turns on automatically. Once presence clears, the automation waits until the kitchen zone has read clear for 30 seconds before switching it off -- giving you time to walk back in without a flicker. On Home Assistant restart or automation reload, the automation re-evaluates the current state so lights stay consistent.

The island light (`light.kitchen_island`) works the same way from its own zone, `binary_sensor.kitchen_island_presence`. The glass case and main lights are left to manual control.

<!-- svg:keep -->
<img src="docs/presence-lighting.svg" alt="Animated floor plan: someone entering the galley kitchen (presence sensor or wall tablet) while the room is dark switches on the under-cabinet LED strip, which switches off 30 seconds after both sensors read clear">
<!-- /svg:keep -->

### Cooking Mode

`input_boolean.cooking_mode` acts as a keep-alive for the kitchen LED. While cooking mode is on, the normal presence-off logic still runs, but cooking mode gives you a second safety net: when you finally toggle cooking mode off, a dedicated automation checks whether the kitchen is still vacant. If it is, the LED turns off after a short 3-second grace period. If someone has wandered back in, the LED stays on and normal presence logic takes over.

<!-- svg:keep -->
<img src="docs/cooking-mode.svg" alt="Animated floor plan: the cooking-mode flag holds the under-cabinet LED on even after presence drops; when cooking mode is switched off and the kitchen is vacant, the LED turns off after a 3-second delay">
<!-- /svg:keep -->

### Darkness Detection

`binary_sensor.kitchen_is_dark` decides whether the kitchen is dark enough to need lights. It uses three tiers of logic:

- If `binary_sensor.outdoor_is_dark` is on, the kitchen is unconditionally dark -- no lux check needed.
- Otherwise it reads `sensor.kitchen_fp2_light_level` (the kitchen FP2) and applies hysteresis: the sensor flips to dark at 40 lux, but won't flip back to bright until illuminance rises above 50 lux. This 10-lux dead band prevents rapid toggling around the threshold.
- A 5-second delay-on and 30-second delay-off add additional damping against transient changes (e.g., car headlights, clouds).

### Dashboard Screen

A wall-mounted tablet in the kitchen has its screen managed by `switch.kitchen_dashboard_screen`. The screen wakes when `binary_sensor.kitchen_presence` turns on and sleeps as soon as it clears. Nothing happens while the tablet is offline.

## Gotchas

- **Cooking mode does not block the presence-off automation.** If you leave the kitchen while cooking mode is on, the LED will still turn off after 30 seconds of vacancy. Cooking mode only adds a *second* turn-off path when the toggle is flipped off. It is not a manual override that keeps lights on indefinitely.
- **LED strip and island are automated.** `light.kitchen_led` follows `kitchen_presence` (30s off); `light.kitchen_island` follows `kitchen_island_presence` (30s off). `light.kitchen_main` and `light.kitchen_glass_case` are manual and will not auto-off.
- **A missing lux sensor means "dark".** If `sensor.kitchen_fp2_light_level` is renamed or removed, the template reads 0 lux and the lights come on all day. Update `kitchen_is_dark` when the FP2 is swapped.
- **The screen follows the kitchen zone only.** If `binary_sensor.kitchen_presence` stays on (e.g., someone else is cooking), the tablet screen won't sleep even after you walk away from it.
- **Party mode pauses this room's automation.** While `input_boolean.party_mode` is on (misc package), presence no longer drives the LED strip or the tablet screen -- the LED is switched on once at party start and the screen stays awake showing the read-only clock view. Both resume on the next presence edge after party mode ends (auto-off 06:00).

## Cleaning mode

While `input_boolean.cleaning_mode` is on (misc package, phone Home toggle, auto-off 20:00) these automations are paused, so nothing switches by itself while the cleaners are in: *Cooking mode on*; *Kitchen presence*. Lights stay as the cleaners leave them; normal behaviour resumes on the next trigger after the mode ends.

## Entities

**Lights:** `light.kitchen` (group) -- `light.kitchen_led`, `light.kitchen_glass_case`, `light.kitchen_main`, `light.kitchen_island`
**Sensors:** `binary_sensor.kitchen_is_dark`
**State:** `input_boolean.cooking_mode`

## Dependencies

- `sensor.kitchen_fp2_light_level` -- kitchen FP2 illuminance (darkness template)
- `binary_sensor.outdoor_is_dark` -- outdoor darkness state (darkness template)
- `binary_sensor.kitchen_presence` -- kitchen presence sensor (lighting and dashboard automations)
- `binary_sensor.kitchen_island_presence` -- island zone (island light automation)
- `switch.kitchen_dashboard_screen` -- tablet screen power switch
- `input_boolean.party_mode` -- house-wide party flag (misc package); when on, presence lighting and dashboard-screen automations are skipped

## File Index

| File | Purpose |
|------|---------|
| `config.yaml` | Package root -- wires up templates, automations, lights, and defines `input_boolean.cooking_mode` |
| `automations/kitchen_presence.yaml` | Turns LED on/off based on presence and darkness |
| `automations/kitchen_cooking_mode_timeout.yaml` | Turns LED off when cooking mode is disabled and kitchen is vacant |
| `automations/kitchen_dashboard_screen.yaml` | Wakes/sleeps the wall tablet screen based on kitchen presence |
| `automations/kitchen_island_presence.yaml` | Turns the island light on/off based on the island zone and darkness |
| `lights/group.yaml` | Groups all four kitchen lights under `light.kitchen` |
| `templates/binary_sensors/kitchen_is_dark.yaml` | Hysteresis-based darkness sensor using kitchen FP2 illuminance |
