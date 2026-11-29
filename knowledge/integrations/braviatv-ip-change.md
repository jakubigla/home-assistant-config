---
summary: braviatv shows TV off silently after an IP change; no reconfigure, re-add keeps entity_ids.
before_action:
  - About to move a Sony Bravia TV to another VLAN, switch port or wifi→wired
  - About to change the host of a braviatv config entry
  - About to clean up not_loaded braviatv / androidtv_remote / dlna_dmr entries
on_symptom:
  - "media_player.living_room_tv_sony_bravia stuck off while the cast entity shows playing"
  - "Handler BraviaTVConfigFlow doesn't support step reconfigure"
  - "TV LEDs don't follow the TV"
  - "TV LEDs come on up to 2 min after the TV"
---

# braviatv: TV IP change breaks it silently

- **A changed TV IP = `media_player.*` stuck `off`, entry still `loaded`, zero log errors.**
  Cast entity keeps working (mDNS), so the house looks fine. (77A80L went wifi→wired on IoT
  2026-11-22; TV-state automations dead for 6 days.) Check entry host vs UniFi client IP:
  `jq '.data.entries[]|select(.domain=="braviatv")|.data.host'
  /config/.storage/core.config_entries`.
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
  discoveries — leave them.** Deleting them brings the discovery prompts back. Exception: the
  77A80L's androidtv_remote is now a real entry (`media_player.living_room_tv_android`); a user
  flow (`host` → PIN shown on the TV) replaces the ignored one in place.
- **Wired = braviatv polls every 120 s while the TV is off** (upstream #167364: 120 s when it
  answers `standby`, 10 s when on or unreachable). On wifi the TV dropped off the network when off,
  so the 10 s poll applied and LEDs felt instant; wired it answers `standby` → up to 2 min lag.
  Fixed by push from Android TV Remote → `living_room_tv_power_on_refresh` (~1.5 s TV → LEDs).
- **Don't test TV automations by reloading the braviatv entry.** The entity goes
  `off → unavailable → on`; `unavailable` isn't in the Living Room TV automation's `from:` lists,
  so nothing fires and it looks broken. Test with a real TV off → on.
