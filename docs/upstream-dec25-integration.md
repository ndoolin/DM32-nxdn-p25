# Original upstream integration, 2026-12-25 (draft)

Base: ndoolin research/network-link at 212008bab9d6238fa44bdcbc9189f742e4f825cd.
Original upstream: donttellmeimcute main at 7b872bbf57ae1758d4d7428fba32ac4bd0856bc3.
Jeffgus is already incorporated through 462aba5df5a24a03f5bd6b8701177593e8ae0492.

The original upstream overlays conflict with the fork's independent Link/network,
Wires-X, D-STAR and UI series when applied in upstream order. The standard
DM32 build instead enables the following overlays after the fork's series,
without replacing its Bubble theme, frequency-entry or TX-denied fixes:

- FM/YSF zone saving, Capacity Plus registration
- Dual meter/FM AFC, NXDN voice LED, Home RX talk indication
- Automatic receive jobs, satellite dual-watch warning, DTMF rollover
- Caller/startup, bulk zone editing and translations

The existing specialized TETRA, Phase 2 and extended RF build paths do not
enable these overlays pending refitting. Original AIS/RDS, APRS identity stack,
DMR log, Signal Tools, Phase 2/TETRA updates and the late frequency-copy/RTC/
D-STAR/Wires-X fixes are **not enabled**. Their upstream history and new source
files are available for further review; the conflicting TETRA patch and
Signal Tools workflow are not activated. The upstream CPS privacy-session patch also conflicts with the fork editor and is
not applied (including its label overrides). The startup tone CPS round-trip
test passed; full editor packaging still needs firmware manifests.
The current fork's P25 Phase 1 TG
hold and Wires-X engine remain in place.

The draft PR uses a full-image CI run on research/network-link, without release
publication. Check flash/RAM and all native regressions before approving any
experimental release. No hardware validation has been performed.
