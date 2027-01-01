# Garden

> Automated irrigation for 2 lawn zones (equal duration), a daily rain-skipping vertical-garden drip line (zone 3), and sensor-driven flowerbed drip with a weekly guarantee floor — driven by mode profiles with heat-aware Smart scheduling. Terrace doors and terrace presence drive the garden lights after dark.

**Package:** `garden` | **Path:** `packages/areas/outdoor/garden/`

## How It Works

### Lighting

Five relay-driven light circuits (Supla cloud, 3× ZAMEL ROW-02 — integration configured in the
`misc` package) live in the garden area: side lights, left reflectors (hedge), grill, corner,
and back (far end). All are exposed to HomeKit.

Opening either terrace door **or** terrace presence (`binary_sensor.terrace_presence`) after
dark (`binary_sensor.outdoor_is_dark`) turns on the **garden lights group**
(`light.garden_lights` — side + corner + back; grill and left reflectors stay manual). Lights
turn off — **every light in the garden area**, dark or not — once the presence sensor has been
clear for **3 minutes**.

Fallback for a door opened without anyone ever tripping the sensor (presence on→off would
never fire): closing the last door with no presence recorded for 3+ min also turns everything
off. If presence cleared less than 3 min before the door closed, the fallback stands down and
the pending presence timer owns the off.

### Scheduled Irrigation

<!-- svg:keep -->
<img src="docs/irrigation.svg" alt="Animated site plan: at 04:00 the lawn sprinkler zones spray (each head's circle scaled to its real throw radius), then the drip bed soaks, then the valves auto-close">
<!-- /svg:keep -->

Single daily trigger:

- **04:00** — picks lawn+drip (full), lawn-only, or drip-only based on profile + per-type skip sensors. Drip runs once per day on the same days as lawn.

A **one-off run** can be armed from the dashboard (pick type + datetime, tap Schedule). It fires once at the chosen time, independent of the recurring schedule and ignoring rain skip. It aborts if any valve is already open or any irrigation script is running, and disarms itself at fire time.

Per-type skip:

- **Lawn skip** — out of lawn season (May–Sep), raining now, or **accumulated rain ≥ 3 mm** (Open-Meteo, last 24h + next 12h, via `sensor.garden_rain_accumulation`). Soil moisture is deliberately NOT a veto — the probes proved unreliable. The mm rule is **fail-open**: if Open-Meteo is unreachable the sensor reads `unavailable` and `float(0)` keeps it from forcing a skip (raining-now still guards active rain). If Open-Meteo answers without hourly data, the last total is held for up to 3 h, then reads 0. A few drops (< 3 mm) won't skip.
- **Drip skip** — identical to lawn skip: out of season (May–Sep), raining now, or accumulated rain ≥ 3 mm.

### Modes

`input_select.garden_irrigation_mode` controls everything. The mode persists across HA restarts. Named modes ignore the calendar month — they run as configured. Only Smart and Seasonal inspect the month.

**One source of truth.** Every mode's schedule (days, AM/PM times, per-zone durations, cycles, drip) is defined ONCE in a `resolve_day` macro inside `sensor.garden_schedule_brain` (in `garden_irrigation_profile.yaml`). The brain exposes `today` (current day's resolved dict) and `schedule_7day` (next 7 days). `sensor.garden_irrigation_profile` is a thin set of cross-sensor readers of `today` (keeps its old attribute names for back-compat). `garden_next_run` and the dashboard 7-day table render `schedule_7day` — none of them re-derive the schedule, so they can't drift. To change/add a mode, edit the `tbl` dict (or the Seasonal/Smart resolver) in the brain — one place.

| Mode | Per-zone lawn (×2 zones, equal) | Lawn total | Lawn freq | Drip dur | Drip freq |
|------|------|------|------|------|------|
| **Manual** | — | — | — | — | — |
| **Eco** | 30m | 1h00 | Tue + Sat (2×/wk) | 45m ×1/day | Tue + Sat |
| **Standard** | 30m | 1h00 | Mon + Wed + Fri (3×/wk) | 45m ×1/day | Mon + Wed + Fri |
| **Intensive** | 20m | 40m | **daily** (04:00) | 45m ×1/day | Mon + Tue + Thu + Fri |
| **Testing** | 30s | 60s | daily | 30s ×1/day | daily |
| **Smart** | per heat tier (see below) | — | per heat tier | per month | per month |
| **Seasonal** | from helpers (see below) | — | per month, **twice daily** | 45m ×1/day | **Mon + Thu (2×/wk)** |

Eco and Standard share durations — they differ only in frequency (deep + infrequent vs steady summer). Intensive trades depth for frequency: shorter daily runs for peak summer. **Both lawn zones water for the same minutes in every mode** (the old z2 = z3 = `round(z1 × 0.6)` weighting died with the 2026-07 lawn resize — the lawn is now two equal zones, and the old zone 3 feeds the vertical garden).

**Seasonal mode** — a twice-daily May–Sep schedule, single pass (no cycle & soak), durations from the `input_number` helpers `garden_lawn_minutes_standard` (15m) and `garden_lawn_minutes_july` (18m). The helper value is the per-zone minutes — both zones run it. `cycle_count` is forced to **1** for Seasonal (durations are single-pass totals).

| Month | Days | AM | PM | Per zone (×2) |
|-------|------|----|----|---------------|
| May | Mon / Thu | 05:00 | — | 15m |
| Jun | Mon / Wed / Fri | 05:00 | 17:00 | 15m |
| Jul | Mon / Wed / Fri | 05:00 | 17:00 | 18m |
| Aug | Mon / Wed / Fri | 05:00 | 17:00 | 15m |
| Sep | Mon / Thu | 06:00 | — | 15m |

Drip runs **Mon + Thu only** (2×/week, decoupled from lawn frequency), 45m, on the AM session. PM sessions are lawn-only. Handled by `automation.garden_seasonal_irrigation` (separate from the 04:00 `garden_scheduled_irrigation`, which excludes Seasonal so they never double-fire).

### Smart Mode with Heat Tiers

**Smart mode** routes irrigation dynamically based on the month and today's forecast heat. `sensor.garden_forecast_today` (state = forecast high °C; attributes: `uv`, `condition`) feeds a `heat_tier` classification:

| Tier | Condition | AM depth (`am_ratio`) | Morning z1 |
|------|-----------|-----------------------|------------|
| **Mild** | < 26°C | 1.0 (base) | base |
| **Hot** | 26–30°C | 1.4 if sunny (UV ≥ 6 + partly cloudy/sunny), else 1.0 | base |
| **Scorcher** | ≥ 31°C | 1.4 (always) | base + 5 min (cap 35m) |

**Intensive exception** — since it already waters daily, Intensive gets a gentler heat overlay: boost ratio **1.2** (not 1.4) and **no** +5 min Scorcher bump (20m base → 24m on boost days).

The Smart base schedule follows the calendar month (Standard for May–Jun, Intensive for Jul–Aug, Eco for Sep, off Oct–Apr). **Heat changes DEPTH, never frequency or timing.** Smart always runs ONE morning session on the fixed tier day-set (e.g. Standard Tue/Thu/Sat); on hot days the extra water folds into a deeper 04:00 run (`am_ratio` 1.4 — both zones 30→42m; Scorcher also +5 min) rather than a 17:00 top-up, avoiding evening leaf-wetness. There is **no evening session and no min-gap guard** in Smart — the schedule days are the spacing.

The current `heat_tier` is surfaced on the Outdoor dashboard as a thermometer chip (green Mild / orange Hot / red Scorcher) in the "At a Glance" row. The chip is only populated when mode is Smart; otherwise it shows `—`.

Smart has no evening automation (`garden_smart_evening` was removed). Only **Seasonal** mode still runs a 17:00 PM session via `script.garden_lawn_irrigation_pm`.

**Smart mode by month (base, before heat overlay):**

| Month | Inherits | Lawn freq | Drip freq |
|-------|----------|-----------|-----------|
| May–Jun | Standard | Mon + Wed + Fri | Mon + Wed + Fri |
| Jul–Aug | Intensive | **daily** | Mon + Tue + Thu + Fri |
| Sep | Eco | Tue + Sat | Tue + Sat |
| Oct–Apr | OFF | — | — |

### Drip (fixed-day)

Drip irrigation is **schedule-driven in every mode**, including Smart. The days and durations come from the schedule brain's `resolve_day` macro — read them off `sensor.garden_schedule_brain`'s `schedule_7day` attribute, which the tablet's 7-Day Schedule table renders directly.

The soil-driven Smart drip engine (`garden_drip_soil_run` / `garden_drip_soil_arm`, `sensor.garden_drip_soil_status`, and the `garden_drip_soil_start`/`_stop`/`_sat` thresholds) has been **removed** — the probes read stuck-wet and dropped off Zigbee silently, which left the line unwatered. Probes are now **observational only**: they feed the dry/waterlogged alerts and the tablet's Soil Moisture section, but never gate a run.

Go/no-go for a scheduled drip day comes from `binary_sensor.garden_drip_should_skip`: skip when out of season (May–Sep only), raining now, or rain accumulation ≥ 3 mm. **Rain is the sole wet-veto — soil moisture is not consulted.** Lawn uses identical logic via `binary_sensor.garden_lawn_should_skip`. The `reason` attribute names the cause: `out_of_season`, `raining_now`, `rain_accumulation_3mm`, or `none`.

### Drip Weekly Guarantee

A floor under the skip gating: **if the flowerbed drip hasn't run for ~7 days, it runs anyway** — soil moisture and rain state are both bypassed. This covers stuck-wet probe readings and a week of rain-skips. Checked daily at **06:30** (after the 04:00/05:00 sessions and the 06:15 vertical check, so a normal morning run stamps `sensor.garden_drip_last_run` first and the guarantee stays a no-op). Kept gates: Manual mode off, in season (May–Sep), controller idle (waits up to 90 min for running irrigation to finish). Threshold is 6.95 days, not 7.0 — the stamp lands minutes after 06:30, so an exact 7.0 would defer every cycle by a day. Notifies (persistent + mobile) when it fires.

### Vertical Garden (zone 3)

The old lawn zone 3 output now feeds the **vertical garden drip line**. It is decoupled from the mode profiles: an automation checks daily at **06:15** and runs `script.garden_vertical_irrigation` **every day** for `sensor.garden_vertical_planned_minutes` — base `garden_vertical_minutes` (default 90, dashboard slider), switching to `garden_vertical_minutes_hot` (default 120, dashboard slider) when today's forecast high is **≥ 31 °C** (the same Scorcher threshold the Smart heat tiers use; floored at the base, so a hot day never waters less than a normal one) — the pockets dry out much faster than lawn or flowerbeds. The only weather gate is rain: raining now (`binary_sensor.raining`) or accumulated rain ≥ 3 mm skips the day (same signals the lawn/drip skip sensors use; no soil gate — no probes in the pockets). The rain skip has a **guarantee floor**: when the last run is at least `garden_vertical_days_between` days old (default 2, dashboard slider), the run fires even in rain — the pockets get little rain even in wet spells, so a rain streak can't leave them dry. Skipped days log to the logbook with the rain amount; guarantee runs are tagged in the start message. Remaining gates: Manual mode, season (May–Oct), and controller-idle (waits up to 90 min). 06:15, not 06:00, so Seasonal's September 06:00 AM session starts first and gets waited out instead of aborted. The run itself opens the valve via the same spurious-close guard as the lawn zones; auto-off closes it after the planned minutes.

**October is a lighter autumn cadence** (low evaporation, cool pockets — the lawn and flowerbed drip are off by then): the 06:15 check only runs when the last run is at least `garden_vertical_autumn_days_between` days old (default 3), for `garden_vertical_minutes_autumn` (default 60, no heat boost), with the rain guarantee stretched to `garden_vertical_autumn_guarantee_days` (default 6). It also **skips on frost risk** — next-24h forecast low ≤ 2 °C (`sensor.garden_forecast_today` `low_24h`), since water left in the line/valve can freeze; the rain guarantee does not override frost. Nothing runs from November.

### How Valves Are Controlled

The **auto-off automation** is the single source of truth for durations. Any valve that opens — schedule, script, or HomeKit — gets automatically closed after the profile-driven duration. Scripts open valves and wait for them to close.

The **lawn irrigation script** runs zones 1→2 sequentially. The **full irrigation script** chains lawn → drip (the vertical garden is deliberately not part of Full — it has its own cadence).

### Cleanup Safety

The cleanup automation closes the ending script's **own** valves when an irrigation script ends — lawn end closes zones 1+2, drip end closes the drip valve, vertical end closes zone 3 — so one run ending never kills another mid-water. To avoid killing the parent during chained runs, it skips when `script.garden_full_irrigation` is still running.

### On-Demand Control

All 4 valves and the sequence scripts are exposed to **HomeKit** (zone 3 appears as "Vertical Garden"):

- Open any individual valve — auto-off handles the duration
- Close any valve — stops immediately
- Trigger `script.garden_lawn_irrigation` — runs both lawn zones sequentially
- Trigger `script.garden_full_irrigation` — lawn zones then drip

### Run Lawn Now (on-demand, slider duration)

The dashboards (tablet Outdoor + phone Garden room) carry a **Run Lawn Now** block: one Minutes-per-zone slider (`input_number.garden_ondemand_minutes`, 1–25 min) and a single **Run Lawn** button. Tap it → the whole lawn runs zones 1→2 sequentially (one pass, no soak), each zone for the slider's minutes, regardless of the profile durations.

`script.garden_ondemand_lawn` (`mode: single`) owns the timing: it sets `input_boolean.garden_ondemand_active`, then for each zone opens the valve, waits the slider duration, closes it (5s gap between zones), and clears the flag at the end. While that flag is on, **auto-off skips lawn valves** (the gate at the top of `garden_valve_auto_off`) so the slider duration wins instead of the profile duration. Drip, profile-driven lawn runs, and HomeKit-manual opens are unaffected. The button shows which zone is currently watering while it runs.

- One at a time — `mode: single`, so a second tap mid-run is ignored.
- Always runs — no rain skip; you decide based on weather.
- Aborts + notifies if any lawn zone valve is `unavailable`.
- Each single valve open is the slider duration (≤25 min, well under the per-valve max-open watchdog caps), so a healthy run never trips it; a crash mid-run is still backstopped by the watchdog, and `garden_valve_startup_close` clears the flag on every boot.

## Gotchas

- **Valves can't run simultaneously** — the Tuya controller doesn't support it. The 06:15 vertical check and 06:30 drip guarantee both wait (up to 90 min) for valves closed + scripts idle before opening anything.
- **Auto-off reads duration at valve-open time** — changing mode mid-run won't affect an already-running valve.
- **Zones 5-8 on the Tuya controller are unused** — hardware supports 4 zones.
- **The controller self-heals when it wedges** — the offline watchdog first reloads the tuya_local entry (HA-side wedge), then cuts controller power for 10s via `switch.sprinkler_relay` (Zigbee plug on the controller's feed — true device zombie) and reloads again. A phone alert now means both already failed and someone must look at the hardware. The relay must stay ON in normal operation; the watchdog never exits with it off. See knowledge **tuya-local-sprinkler-zombie**.
- **Max-open watchdog caps are per-valve** (lawn 55 min, vertical 155 min, drip 60 min) — sized above each valve's longest legitimate open (vertical slider max 150 min). A single shared 30-min cap used to force-close every 45-min drip run and hot-day deep lawn run mid-water. The spurious-close guard's hold timeout (160 min) must also sit above the longest run — it safety-closes on timeout.
- **The `docs/irrigation.svg` animation still shows the 3-zone lawn layout** — regenerate via `/ha-automation-animations` when the new site plan is drawn.
- **`schedule_7day` sizes each day's heat off ITS OWN forecast** — the dashboard table reads `sensor.garden_forecast_today`'s per-day `forecast_7day`. It re-evaluates at fire time (04:00), so a cool-down tonight changes tomorrow's real run; days past the ~6-day forecast horizon fall back to Mild.
- **No min-gap guard, no deferral trap** — Smart no longer gates on hours-since-last-run. A `min_gap_hours` floor on a fixed-day 04:00 scheduler is a deferral trap: it can only skip a slot, never retry when the gap clears, so an off-schedule manual run could push the next run to the following schedule day (~90h). The schedule days ARE the spacing. See knowledge **irrigation-run-cadence-gates**.
- **Soil probes are observational, not control inputs** — they read stuck-wet and drop off Zigbee silently, which is exactly why the soil-driven Smart drip engine was removed. They feed the dry/waterlogged alerts, the silent-probe watchdog, and the tablet's Soil Moisture section only. Never re-wire a valve decision onto a single probe without a staleness guard.
- **Party mode pauses door/presence lighting.** While `input_boolean.party_mode` is on (misc package), the garden-lights automation is skipped -- no on/off flicker as guests go in and out and no 3-minute off when the terrace sensor loses them. The misc party automation turns `light.garden_lights` on at party start (if dark) and off when party mode ends (auto-off 06:00). Irrigation is not affected.

## Cleaning mode

While `input_boolean.cleaning_mode` is on (misc package, phone Home toggle, auto-off 20:00) these automations are paused, so nothing switches by itself while the cleaners are in: *Garden evening lights toggle*; *Garden lights from terrace doors and presence*. Lights stay as the cleaners leave them; normal behaviour resumes on the next trigger after the mode ends.

## Entities

**Lights:** `light.garden_side_lights`, `light.garden_left_reflectors`, `light.garden_grill_lights`, `light.garden_corner_lights`, `light.garden_back_lights` — switch_as_x wrappers over hidden Supla relay switches (registry-side, not YAML). Relay 299/1 has no load — disabled as "Garden Unused Relay 299-1". `light.garden_lights` — YAML group (side + corner + back), the automation's turn-on target.

**Valves:** `valve.lawn_sprinkler_zone_1`, `valve.lawn_sprinkler_zone_2` (lawn), `valve.vertical_garden` (**vertical garden** — the old lawn zone 3 controller output, renamed), `valve.drip_irrigation` (flowerbed drip)

**Mode:** `input_select.garden_irrigation_mode` — Manual / Eco / Standard / Intensive / Testing / Smart / Seasonal

**One-off run:**
- `input_select.garden_oneoff_type` — Lawn / Drip / Vertical / Full
- `input_datetime.garden_oneoff_at` — when the one-off fires
- `input_boolean.garden_oneoff_armed` — on = armed; auto-clears at fire time

**Vertical garden:**
- `input_number.garden_vertical_minutes` — minutes per run (default 90)
- `input_number.garden_vertical_minutes_hot` — minutes per run on a Scorcher-forecast day, high ≥ 31 °C (default 120)
- `input_number.garden_vertical_minutes_autumn` — October minutes per run (default 60)
- `input_number.garden_vertical_autumn_days_between` — October: run every N days (default 3)
- `input_number.garden_vertical_autumn_guarantee_days` — October: run even in rain after N days (default 6)
- `input_number.garden_vertical_days_between` — rain-guarantee ceiling: a last run this many days old fires even in rain (default 2)
- `sensor.garden_vertical_planned_minutes` — today's effective duration (hot vs base pick); attributes `heat_boost`, `forecast_high`. Auto-off and the dashboards read this, not the helpers.

**On-demand lawn run:**
- `input_number.garden_ondemand_minutes` — per-zone run duration, 1–25 min
- `input_boolean.garden_ondemand_active` — on while an on-demand run owns the lawn valves; gates auto-off off for lawn valves

**Seasonal mode:**
- `input_number.garden_lawn_minutes_standard` — per-zone base minutes for Seasonal (default 15); both lawn zones run the same duration
- `input_number.garden_lawn_minutes_july` — zone-1 base minutes in July (default 18)

**Sensors:**
- `sensor.garden_forecast_today` — today's forecast high °C; attributes: `uv` index, `condition` string, `low_24h` (coldest hourly temp next 24h — October vertical frost skip). Feeds Smart heat tier. Fail-safe: defaults to 0/0/unknown → Mild tier.
- `binary_sensor.garden_lawn_should_skip` — on = skip lawn (season / raining / rain ≥3mm); `reason` attribute names the cause
- `binary_sensor.garden_drip_should_skip` — on = skip drip
- `binary_sensor.garden_should_skip_irrigation` — legacy alias of lawn skip
- `sensor.garden_rain_accumulation` — Open-Meteo summed precipitation (mm) over last 24h + next 12h; drives the lawn ≥3mm skip; fail-open if the API is down. URL from `!secret garden_rain_url`
- `sensor.garden_lawn_next_run` / `sensor.garden_drip_next_run` — next scheduled run (Seasonal-aware: AM/PM slots, Mon/Thu drip)
- `sensor.garden_vertical_next_run` — next vertical-garden slot (always the next 06:15 — daily cadence, rain skip not predictable ahead; Vertical one-off takes priority)
- `sensor.garden_schedule_brain` — the single source of truth (the `resolve_day` macro). Attributes: `today` (current day's full resolved dict), `schedule_7day` (list of next-7-days `{date, dow, lawn_am_min, lawn_pm_min, drip_min, sessions}`)
- `sensor.garden_irrigation_profile` — thin cross-sensor reader of the brain's `today`. Attributes: `effective_mode`, `heat_tier` (Mild/Hot/Scorcher or 'n/a' when not Smart), `am_ratio` (1.0 base, 1.4 on a hot Smart day — deepens the AM run), `lawn_durations` (per-zone seconds), `lawn_durations_pm` (Smart always 0 — no PM session; ≈60% for Seasonal), `cycle_count` (1 — single-pass, no cycle-and-soak), `soak_minutes` (0), `drip_duration`, `drip_runs_per_day`, `lawn_today`, `drip_today`, `am_time`, `pm_time`. (`min_gap_hours` is still computed but no longer read by any automation — dead.)

**Scripts:**
- `script.garden_lawn_irrigation` — zones 1→2 sequential; no mode gate (schedulers gate before calling), so Run Now / one-off / HomeKit always water — off-profile (Manual, Smart Oct–Apr) each zone runs `garden_ondemand_minutes`
- `script.garden_drip_irrigation` — drip only
- `script.garden_vertical_irrigation` — vertical garden (zone 3), single pass at `garden_vertical_planned_minutes`
- `script.garden_full_irrigation` — lawn then drip (no vertical)
- `script.garden_ondemand_lawn` — whole lawn (zones 1→2) for the slider duration; manual path with night-guard + already-open + offline checks (no weather/soil skip — manual overrides those)
- `script.garden_lawn_irrigation_pm` — PM top-up — zones 1→2 single pass at `lawn_durations_pm` (≈40% of AM for Smart, ≈60% for Seasonal)

## Dependencies

- `binary_sensor.terrace_left_door`, `binary_sensor.terrace_main_door` — Satel door zones; drive the garden lights
- `binary_sensor.terrace_presence` — terrace occupancy sensor; turns garden lights on, sole off rule (clear 3 min)
- `binary_sensor.outdoor_is_dark` — sun-elevation darkness gate (from `bootstrap/`)
- `binary_sensor.raining` — current rain state
- `weather.forecast_home` — Met.no, hourly forecast fetch (drip skip + legacy)
- `sensor.garden_forecast_today` — today's forecast high + UV + condition; drives Smart heat tiers (from `bootstrap/` or a dedicated template)
- Open-Meteo free API (no key) — via `!secret garden_rain_url`, powers `sensor.garden_rain_accumulation`
- `sensor.pergola_left_flowerbed_soil_moisture`, `sensor.pergola_right_flowerbed_soil_moisture`, `sensor.sona_flowerbed_soil_moisture`, `sensor.vertical_garden_soil_moisture` — capacitive soil probes. **Observational only** — they feed the dry/waterlogged alerts, the silent-probe watchdog, and the tablet's Soil Moisture section; they do not gate any run. **Disabled since 2026-11-29:** all 4 probe devices are disabled in the HA device registry, the four `garden_soil_*` automations carry `initial_state: false`, and the Soil Moisture cards are gone from the tablet Outdoor and phone Garden views. To bring them back: re-enable the devices, drop `initial_state: false`, and restore the cards from git history.
- `notify.mobile_app_iglofon` — skip/abort notifications from the Seasonal automation + manual run
- `input_boolean.party_mode` -- house-wide party flag (misc package); when on, the door/presence lighting automation is skipped

## File Index

| File | Purpose |
|------|---------|
| `config.yaml` | Package entry; helpers (input_select/number/datetime/boolean) + the `rest:` Open-Meteo rain sensor |
| `automations/garden_lights_terrace_doors.yaml` | Door open or presence + dark → garden lights group on; presence clear 3 min (or doors closed with no presence recorded) → all garden lights off |
| `lights/garden_lights.yaml` | `light.garden_lights` group — side + corner + back |
| `automations/garden_valve_auto_off.yaml` | Auto-closes valves after profile duration; skips lawn valves while an on-demand run is active |
| `automations/garden_scheduled_irrigation.yaml` | 04:00 trigger with per-type skip gating (excludes Manual + Seasonal) |
| `automations/garden_seasonal_irrigation.yaml` | Seasonal mode twice-daily (05:00/06:00/17:00) sessions; night guard, already-open abort, skip-only notify |
| `automations/garden_oneoff_run.yaml` | Fires a single armed run (Lawn/Drip/Vertical/Full) at the chosen datetime, then disarms. Aborts if already irrigating. Ignores rain skip. |
| `automations/garden_vertical_scheduled.yaml` | Daily 06:15 vertical run — skips when raining unless the `days_between` rain guarantee is due |
| `automations/garden_drip_weekly_guarantee.yaml` | Daily 06:30 check — forces a drip run if none happened for ~7 days, bypassing soil/rain gates |
| `automations/garden_irrigation_cleanup.yaml` | Closes the ending script's own valves on script end (skips when parent full irrigation running) |
| `automations/garden_valve_startup_close.yaml` | Force-closes all valves + clears the on-demand flag on HA boot |
| `automations/garden_valve_max_open_watchdog.yaml` | Every 5 min, force-closes any valve open longer than its per-valve cap (lawn 55m / vertical 155m / drip 60m) |
| `automations/garden_valve_offline_watchdog.yaml` | Valves offline >10 min: reloads tuya_local entry, then power-cycles the controller via `switch.sprinkler_relay`, notifies only if both fail |
| `automations/garden_valve_offline_alert_reset.yaml` | Clears the offline-alerted latch at 08:00 or on valve recovery |
| `scripts/garden_lawn_irrigation.yaml` | Sequential zones 1→2 |
| `scripts/garden_drip_irrigation.yaml` | Drip valve with wait-for-close |
| `scripts/garden_vertical_irrigation.yaml` | Vertical garden (zone 3) via the spurious-close guard; auto-off owns the duration |
| `scripts/garden_full_irrigation.yaml` | Chains lawn + drip |
| `scripts/garden_ondemand_lawn.yaml` | Whole lawn (zones 1→2) for the slider duration; manual path with night-guard + already-open + skip checks |
| `scripts/garden_lawn_irrigation_pm.yaml` | PM top-up — zones 1→2 single pass at `lawn_durations_pm` |
| `templates/garden_should_skip_irrigation.yaml` | Lawn + drip skip sensors (season / raining / rain ≥3mm — no soil) |
| `templates/garden_irrigation_profile.yaml` | **Both** sensors: `garden_schedule_brain` (the `resolve_day` macro = single source) + `garden_irrigation_profile` (thin readers); includes Smart heat tier logic |
| `templates/garden_next_run.yaml` | Next lawn/drip run — scans the brain's `schedule_7day` (no per-mode maps) — plus the daily-06:15 vertical next-run |
| `templates/garden_vertical_planned.yaml` | `sensor.garden_vertical_planned_minutes` — today's vertical duration (base vs hot-day pick off the forecast high) |
| `templates/garden_last_run.yaml` | `sensor.garden_lawn_last_run` (stamps on a zone CLOSE only if it was open ≥120s — excludes short tests/phantoms) + `sensor.garden_drip_last_run` / `sensor.garden_vertical_last_run` (stamp on open) |
