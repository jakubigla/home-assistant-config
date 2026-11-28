---
summary: braviatv silently shows TV off after its IP changes — no reconfigure; delete + re-add (PSK)
  keeps entity_ids.
before_action:
  - About to move a Sony Bravia TV to another VLAN, switch port or wifi→wired
  - About to change the host of a braviatv config entry
  - About to clean up not_loaded braviatv / androidtv_remote / dlna_dmr entries
on_symptom:
  - "media_player.living_room_tv_sony_bravia stuck off while the cast entity shows playing"
  - "Handler BraviaTVConfigFlow doesn't support step reconfigure"
  - "TV LEDs don't follow the TV"
---

# braviatv: TV IP change breaks it silently

- **A changed TV IP = `media_player.*` stuck `off`, entry still `loaded`, zero log errors.**
  Cast entity keeps working (mDNS), so the house looks fine. (77A80L went wifi→wired on IoT
  2026-11-22; TV-state automations dead for 6 days.) Check entry host vs UniFi client IP:
  `jq '.data.entries[]|select(.domain=="braviatv")|.data.host' /config/.storage/core.config_entries`.
- **It never self-heals and has no reconfigure step** (flow API → HTTP 400 "doesn't support step
  reconfigure"). Reauth reuses the stored host. SSDP host-update matches UDN unique_ids only; user
  entries are keyed by CID, so discovery never updates them (and SSDP doesn't cross VLANs anyway).
- **Give the TV a reservation on the network its port actually lands on** before touching HA — a
  reservation on another network is ignored (see tuya-local-sprinkler-zombie).
- **PSK entry (`use_psk: true`) → delete + re-add via flow API, no restart, no TV interaction:**
  `DELETE /api/config/config_entries/entry/<id>`, then `POST .../flow {"handler":"braviatv"}` →
  `{"host":…}` → `{"use_psk":true,"use_ssl":false}` → `{"pin":<stored .data.pin>}`. entity_ids come
  back unchanged — entity registry `deleted_entities` is keyed by (domain, platform, unique_id=CID).
- **PIN entry (`client_id`/`nickname`) → `ha core stop`, edit `.data.host` in
  `core.config_entries` (back up first), `ha core start`.** Pairing is tied to client_id, not IP.
  The alternative is re-pairing, which needs someone reading the PIN off the screen.
- **Re-adding fires TV automations immediately** if the TV is on (Living Room TV automation
  switched on `switch.living_room_tv_leds_power`). Restart while TV turns off = no `tv_off`
  trigger → LED power stays on; turn it off by hand.
- **`not_loaded` braviatv / androidtv_remote / dlna_dmr entries with `source: ignore` are dismissed
  discoveries — leave them.** Deleting them brings the discovery prompts back.
