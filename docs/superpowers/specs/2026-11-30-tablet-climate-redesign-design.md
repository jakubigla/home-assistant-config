# Tablet Climate view — redesign ("more interesting")

Date: 2026-11-30 · View: `dashboards/tablet/climate.yaml` (`/wall-tablet/climate`)
Predecessor: `2026-04-18-tablet-climate-redesign-design.md`

## Intent

The view is all controls and flat numbers: two dials, a few control rows, a
room strip and eight identical sparklines. The user wants it better on all
three counts: nicer to look at, more informative (how is the house doing right
now, is the heat pump working hard, is any room off target), and quicker to
act on. It's for whoever walks up to the wall tablet (Jakub, Sonia, a guest).

## Goals

- A **"house now" strip** at the top: outdoor temperature and weather, heat
  pump compressor %, supply → return, floor-circuit supply and hot water.
  Each value opens its entity on tap.
- **Room cards** for the four hygrometer rooms (Living Room, Office, Bedroom,
  Sonia's office) whose colour reflects comfort. The bedroom compares to
  `sensor.bedroom_heat_target`. The other rooms have no target, so they use
  a fixed comfort band (< 19 blue, 19–20.5 light blue, 20.5–23.5 green,
  23.5–25 orange, > 25 red). Humidity gets an amber colour below 35 % (every
  room currently reads 21–25 %, which is worth surfacing).
- **Graphs that tell a story** (mini-graph-card), replacing the eight flat
  sparklines:
  1. Rooms vs outdoor, 24 h: four room temperatures plus outdoor on a
     secondary axis.
  2. Heat pump, 24 h (winter only): supply, return and floor supply, with
     compressor modulation % as bars on a secondary axis.
  3. Humidity, 24 h: the four rooms, with a 40–60 % comfort band.
- **Controls grouped together**: Smart Heating, bedroom day/night targets,
  office and gym wall heaters (target and heating/idle), ventilation gear and
  humidity boost, bedroom humidifier.
- Summer: the AC dials stay the hero, as today. The heat-pump graph hides;
  the rooms-vs-outdoor and humidity graphs stay.

## Non-goals

- No automation, template-sensor or helper changes. Display only.
- No phone dashboard changes.
- No floor-plan heatmap (that's approach 3, rejected).

## Anti-goals

- The tablet becoming slow or janky: keep graph point density modest
  (`points_per_hour` ≤ 4 on 24 h graphs).
- Information overload: one strip, one room row, three graphs, one control
  area. Nothing else.
- Breaking the summer layout, or a crashing card taking out the whole
  section (mushroom-visibility-gotcha).
- Showing misleading numbers: the office heater's own `current_temperature`
  (25.5 °C at the heater versus 22.8 °C in the room) must NOT be shown as the
  room temperature. Show its target and action only.

## Constraints

- Lovelace is in YAML mode. Adding a resource in `configuration.yaml` needs an
  **HA restart**, which must be confirmed with the user and timed around them
  (CLAUDE.md: non-invasive testing).
- mini-graph-card installs via HACS on the box (`/config/www/community/`),
  the same way Mushroom is installed.
- Keep the single full-width section with horizontal-stacks
  (dashboard-section-bands) and `max_columns: 3`.
- Validate with Playwright, screenshots in `.playwright-mcp/`, after a
  `force:true` lovelace re-fetch (the parsed config is cached).

## Approaches

1. **Only what's installed** (Mushroom + built-in tile/heading/history cards).
   No dependency, but the graphs stay plain.
2. **Option 1 plus mini-graph-card** ← chosen by the user. One small, widely
   used dependency buys colour-graded lines, overlays and secondary axes,
   which is where most of the "interesting" comes from.
3. **Custom page (Svelte), floor-plan heatmap.** The most striking, but
   several times the work and a new thing to maintain for one view. Rejected.

## Left to the builder

Exact card types per tile (Mushroom template vs chips vs built-in tile), the
colour hex values and the icon picks, as long as they match the rest of the
tablet dashboard.
