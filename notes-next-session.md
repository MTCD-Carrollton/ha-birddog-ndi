# Notes for Next Session: ha-birddog-ndi

## Immediate Next Steps
1. **Update to `v1.3.11` in HACS (`ha.mtcd.org`)**:
   - Update **BirdDog NDI** to `v1.3.11` via HACS and restart Home Assistant.
   - Verify `NDI-Decoder` (`192.168.5.101`) transitions to `unavailable` while off the network instead of reporting `Online`.
   - Verify `NDI-Foyer`, `NDI-FellHall`, and `NDI-Nursery` show model `PLAY`, their firmware version (`1.0.32` / `1.0.34`), MAC, netmask, and `Decode` operation mode.
   - Test `Audio Mute` switch on `NDI-Nursery` and `NDI-Foyer`.
