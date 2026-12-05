---
summary: AirPlay from Default-LAN Mac to IoT-VLAN Bravia goes black; TVs need a UDP allow back to Default.
before_action:
  - About to move a TV or AirPlay receiver onto the IoT VLAN
  - About to add or reorder a UniFi zone firewall policy
  - About to tighten IoT → Default firewall rules
on_symptom:
  - "AirPlay switches the TV to the AirPlay input but the screen stays black"
  - "screen mirroring connects but no picture on the Bravia"
  - "new UniFi firewall policy has no effect / never hits"
---

# AirPlay to IoT-VLAN TV: black screen

- **TVs on IoT (192.168.107.x) must be allowed to open NEW UDP flows to Default, or AirPlay
  mirroring shows a black screen.** Mac → TV control works (Default → IoT allowed), so the TV
  switches input. The TV's timing/PTP flows back to the Mac are new, not established, so
  `Block IoT to Default (fw)` drops them. Fix live: zone policy
  `Allow TVs to Default UDP (AirPlay)`: src IPs `192.168.107.83` (living) + `.121` (bedroom),
  dst Default network, udp, any port, placed just before the block (confirmed 2026-12-02).
  All ports because the sender's timing port is dynamic.
- **DRM video (Netflix, Apple TV+ in a browser) mirrors black even when the network is fine.**
  Test with a plain desktop first.
- **A POSTed zone policy lands at the END of its zone pair, after any BLOCK, so it never
  matches.** Reorder: `PUT /proxy/network/v2/api/site/default/firewall-policies/batch-reorder`
  with `{source_zone_id, destination_zone_id, after_predefined_ids: [],
  before_predefined_ids: [<all custom ids in order>]}`. Send every custom id of that zone pair,
  then re-GET and check the indexes.
- **batch-reorder returned 403 on a reused session; a fresh `/api/auth/login` fixed it.**
- **Zone policies DO match on source IPs.** Legacy LAN_IN rules never did, so stop
  routing around that limit with whole-network sources.
- Same root cause as MA casting to IoT TVs (see ma-cast-blocked-by-iot-vlan): the receiver
  opens its own connection back to Default.
