<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Selective upstream integration

Base: build #9, `f6b8258659b7462c71433bd1fb621ba83cca1030`.
Original upstream: donttellmeimcute/DM32-nxdn-p25 main,
`06a701c11f300efd5cdb9fe87b53331ec153027f`.

The original upstream ancestry is retained, but at the owner's request the
new WIRES-X room/directory/status/diagnostic overlays, matching CPS room CSV,
language builder changes associated with those labels, and experimental
Phase 2 data-reception changes are excluded from the integration tree and
build driver. Existing multi-mode Link, saved Link targets and the existing
Phase 2 patch series remain intact. Phase 1 trunk receive hold is enabled
only for the standard P25 Phase 1 build, not the Phase 2 profile. Hold 9
releases a held group or pins an eligible received group; otherwise it falls
through to the original Link/speed-dial behavior.

The standard image integrates the NXDN/dPMR receive filter, NXDN scrambler
refresh and matching CPS controls, contact renaming, and Phase 1 P25T receive
talkgroup hold. Bubble and Classic UI patches and display settings persistence
remain in place. Experimental TX profiles are opt-in only and are not part of
the standard release.

## Validation

Standard source preparation, build-driver unit tests, Classic/Bubble host UI,
radio core (including NXDN scrambler and P25T), NXDN engine, settings, graphics,
P25 trunk and soft modem tests passed on the staged standard image. The
subsequent exclusion removes only inactive overlays and Phase 2-specific
changes from that standard image. CPS overlay tests passed; full packaging
requires a matching firmware binary. The C-SKY toolchain and physical radio
were not available locally. Optional Phase 2 source preparation previously
failed in the fork's p25-position patch; no Phase 2 build is scheduled.
