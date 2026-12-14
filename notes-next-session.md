# Notes for Next Session: ha-birddog-ndi

## Immediate Next Steps
1. **Verify `v1.3.10` Update in HACS**:
   - In Home Assistant (`ha.mtcd.org`), update **BirdDog NDI** to `v1.3.10` via HACS and restart Home Assistant.
   - Confirm that pressing `Refresh NDI Sources` on any BirdDog device updates `select.<name>_video_source` within ~3 seconds on the first press.
   - Select `MTCD-SERVER (MTCD Announcements)` on the desired decoder (`Foyer NDI`, `Ndi-Fellhall`, or `Ndi-Nursery`) and verify `Source Status` transitions to `Connected` / `1920x1080` across VLANs (`192.168.5.x` -> `192.168.1.41:5961`).
2. **Optional Follow-Up — BirdDog PLAY `1.0.32`/`1.0.34` `/about` Key Mapping**:
   - Map `FirmwareVersion`, `HardwareVersion`, `NetworkMask`, and `SerialNumber` from PLAY `/about` JSON and sanitize `%!s(<nil>)` from `/operationmode` so PLAY sensors display exact firmware, model (`PLAY`), netmask, MAC, and `Decode` operation mode.
