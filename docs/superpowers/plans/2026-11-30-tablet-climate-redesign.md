# Tablet Climate Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rebuild `/wall-tablet/climate` into a "house now" strip, comfort-coloured room cards, three mini-graph-card story graphs and one grouped control area.

**Architecture:** One YAML view file (`dashboards/tablet/climate.yaml`) with one full-width section of horizontal-stacks, split by `binary_sensor.cooling_season` visibility as today. One new HACS frontend dependency (mini-graph-card) registered as a lovelace resource in `configuration.yaml`.

**Tech Stack:** HA Lovelace YAML mode, Mushroom, card-mod, built-in cards, `custom:mini-graph-card` (kalkih).

**Spec:** `docs/superpowers/specs/2026-11-30-tablet-climate-redesign-design.md`

## Global Constraints

- Display only: no automations, template sensors or helpers change.
- `max_columns: 3`, one `column_span: 3` section, horizontal-stacks for bands (dashboard-section-bands).
- 24 h graphs: `points_per_hour` ≤ 4.
- Never show `climate.office_heater` / `climate.gym_heater` `current_temperature` as the room temperature: target and `hvac_action` only.
- Room comfort band (no target): < 19 blue, 19–20.5 light-blue, 20.5–23.5 green, 23.5–25 orange, > 25 red. Bedroom: colour by `sensor.bedroom_temperature` − `sensor.bedroom_heat_target` (≤ −1 blue, −1…−0.3 light-blue, ±0.3 green, +0.3…+1 orange, > +1 red).
- Humidity amber below 35 %.
- No visibility pairs on mushroom-template-cards (mushroom-visibility-gotcha).
- HA restart only with the user's go-ahead.

## Review Focus

1. A sensor reading `unknown`/`unavailable` (Sonia's office after a rename, HRV `unknown`, Bosch brine sensors) must show `–`, not `0.0°C`, in every template card. Pinned in Task 2's check.
2. Summer (`cooling_season` on): the AC dials are still the hero, the heat-pump graph is hidden, and no card in the winter-only stacks leaks through. Pinned in Task 3's check.
3. Until the restart loads mini-graph-card, each graph shows an error card. That must not take down the rest of the section. Pinned in Task 1's check.
4. Tablet viewport (1280×800): the room row (4 cards) and the strip must not truncate names to unreadable. Pinned in Task 3's Playwright check.
5. Heat-pump graph mixing °C and % must put % on the secondary axis with its own labels, not squash the temperatures. Pinned in Task 2's check.

---

### Task 1: Install mini-graph-card

**Files:**
- Modify: `configuration.yaml` (`lovelace.resources`)

- [ ] **Step 1:** Install `kalkih/mini-graph-card` through HACS on the box (WS `hacs/repositories/list` → id → `hacs/repository/download`).
- [ ] **Step 2:** Verify: `ssh root@homeassistant.local 'ls /config/www/community/mini-graph-card/'` lists `mini-graph-card-bundle.js`.
- [ ] **Step 3:** Add resource `/local/community/mini-graph-card/mini-graph-card-bundle.js` (type `module`) after the Mushroom entry.
- [ ] **Step 4:** `uv run yamllint configuration.yaml` passes; `just check` (HA config check) passes.
- [ ] **Step 5:** Commit `feat(frontend): add mini-graph-card resource`.

### Task 2: Rebuild the shared rows (strip, rooms, graphs)

**Files:**
- Modify: `dashboards/tablet/climate.yaml` (rows 3–4 replaced; new strip at the top)

**Interfaces:**
- Consumes: Task 1's `custom:mini-graph-card`.
- Produces: the strip, room row and graphs that Task 3 places around the seasonal stacks.

- [ ] **Step 1: House-now strip** (always visible): `mushroom-chips-card` template chips: weather icon + `sensor.bosh_junkers_outdoor_temp_sensor`; compressor `sensor.boiler_room_bosh_junkers_compressor_modulation` %; `supply → return` (`…_supply_temperature`, `…_return_temperature`); floor `…_hc2_supply_temperature`; hot water `sensor.bosh_junkers_dhw1_sensor`. Each chip `tap_action: more-info` on its entity.
- [ ] **Step 2: Room row**: four `mushroom-template-card`s (Living Room, Office, Bedroom, Sonia's office) on `sensor.<room>_hygro_temperature`/`_humidity`, with `icon_color` from the comfort-band rule (bedroom: the target-delta rule), and secondary text `→ target` for the bedroom. `–` for non-numeric states.
- [ ] **Step 3: Graphs**: three `custom:mini-graph-card`s, `hours_to_show: 24`, `points_per_hour: 2`, `line_width: 2`, `hour24: true`:
  1. "Rooms vs outdoor": the four room temperatures + outdoor (`y_axis: secondary`, dashed-looking grey colour); `show: {labels: true, labels_secondary: true, fill: false}`.
  2. "Heat pump" (winter only, `visibility` cooling_season off): supply, return, floor supply (°C, primary) + compressor modulation (`y_axis: secondary`, `show_line: false`, `show_fill: true`); `lower_bound_secondary: 0`, `upper_bound_secondary: 100`.
  3. "Humidity": the four rooms; `lower_bound: ~15`, `upper_bound: ~65` so the 40–60 band reads off the labels. (Builder call: mini-graph-card has no shaded band; adding constant-value sensors would break the display-only rule.)
- [ ] **Step 4: Check**: `uv run yamllint dashboards/tablet/climate.yaml`; render every template from this task via `/api/template` with one entity forced unknown (substitute `sensor.does_not_exist`) and confirm `–`.
- [ ] **Step 5:** Commit `feat(climate): house-now strip, comfort room cards, story graphs`.

### Task 3: Seasonal hero + grouped controls, deploy, verify

**Files:**
- Modify: `dashboards/tablet/climate.yaml` (winter/summer stacks, controls)

- [ ] **Step 1: Order**: strip → seasonal hero (unchanged dials) → rooms → graphs → controls.
- [ ] **Step 2: Controls (winter)**: Smart Heating + floor slot card (existing), bedroom day/night number cards (existing), office and gym heater template cards (`target` + `hvac_action`, tap more-info), ventilation chip (`sensor.hrv_ventilation_gear`, `binary_sensor.hrv_humidity_boost`, tap `climate.hrv`), bedroom humidifier (state + water level `sensor.humidifier_water_level`).
- [ ] **Step 3: Summer**: the existing AC hero and heating chips stay as they are; only their position changes.
- [ ] **Step 4: Deploy**: push, point the box at the branch (verify SHA), `reload_core_config`, check `ha core logs`.
- [ ] **Step 5: Ask the user for the restart window**; restart; check logs; confirm `/local/community/mini-graph-card/…` is in `lovelace/resources`.
- [ ] **Step 6: Playwright** at 1280×800 after a `force:true` re-fetch: full-page screenshot in `.playwright-mcp/`; graphs render (no error cards), the strip and four room cards are readable. Summer: inspect the force-fetched view config and confirm every winter-only stack has `cooling_season: off` and the AC stack `on`.
- [ ] **Step 7:** Commit any fixes; push; report.
