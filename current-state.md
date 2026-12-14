# Current State: ha-birddog-ndi

## Project Status
- **Organization**: MTCD (`MTCD-Carrollton`)
- **GitHub Repository**: `MTCD-Carrollton/ha-birddog-ndi`
- **Domain**: `birddog_ndi`
- **Active Version**: `v1.3.10`
- **Live Hardware Fleet**:
  - `Foyer NDI` (`192.168.5.61`, BirdDog PLAY `1.0.32`)
  - `Ndi-Fellhall` (`192.168.5.62`, BirdDog PLAY `1.0.32`)
  - `Ndi-Nursery` (`192.168.5.63`, BirdDog PLAY `1.0.34`)
  - `NDI-FellHall-Cam` (`192.168.5.83`, BirdDog MINI)

## Current Architecture & Working Capabilities
1. **NDI Source Discovery & Refresh (`v1.3.8`–`v1.3.10`)**:
   - Routine 15s polling queries `GET /list` without triggering disruptive `/refresh` scans, mapping `{streamName: "IP:PORT"}` entries for cross-VLAN `/connectTo` routing (e.g., `192.168.5.x` AV VLAN decoders discovering `MTCD-SERVER (MTCD Announcements)` on `192.168.1.41:5961`).
   - `Refresh NDI Sources` button triggers `POST /refresh` (with `GET /refresh` fallback) and waits 3 seconds for the BirdDog unit's background mDNS scan to populate `/list` before refreshing Home Assistant's `select.<name>_video_source` options.
2. **Real-Time WebSocket Telemetry & Source Switching (`v1.3.9`)**:
   - Queries `ws://<host>:6790` for live `src_stat`, `vid_str_name`, `vid_res`, `vid_fr`, and bandwidth telemetry.
   - `binary_sensor.<name>_decoding_active` evaluates `src_stat` and `vid_res` so `Initializing` (`0x0`) reports `off` rather than falsely reporting `Running`.
   - `set_source()` dispatches concurrently to `/connectTo` (with `connectToIp` + `port`) and `/videoset`, with optimistic state update and a 2-second settling delay.
3. **Adaptive Authentication & Bidirectional Port Handling (`v1.3.4`–`v1.3.8`)**:
   - Dedicated `aiohttp.ClientSession` with `CookieJar(unsafe=True)` for numerical IP session cookies and dual `Set-Cookie` handling (`allow_redirects=False`).
   - Automatic port 80 <-> 8080 probing and config entry migration.
4. **Zeroconf Discovery & Deduplication (`v1.3.1`–`v1.3.3`)**:
   - Targets `_http._tcp.local.` (`birddog*`) and `_birddog._tcp.local.` with multi-vector deduplication and startup ghost-flow dismissal.

## Known Minor Opportunities
- BirdDog PLAY `1.0.32`/`1.0.34` `/about` uses `FirmwareVersion`, `HardwareVersion`, `NetworkMask`, and `SerialNumber` (MAC) keys, and `/operationmode` returns `%!s(<nil>)`; parsing those keys in a separate small pass would populate Firmware, Model, Netmask, and MAC on PLAY units.
