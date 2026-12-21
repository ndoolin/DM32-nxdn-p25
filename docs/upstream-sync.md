<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Upstream integration candidate

Base: build #9, `f6b8258659b7462c71433bd1fb621ba83cca1030`.
Original upstream: donttellmeimcute/DM32-nxdn-p25 main,
`06a701c11f300efd5cdb9fe87b53331ec153027f`.

This is a staged integration, not a complete feature port. The original history
and patch sources are retained. The standard image integrates the NXDN/dPMR
receive filter, NXDN scrambler refresh and matching CPS controls, contact
renaming, and P25T receive talkgroup hold. The P25T hold key is routed before
the generic Link shortcut; it applies only to trunked P25 reception.
The existing Bubble and Classic UI patches and display-settings persistence
remain in the build pipeline. Optional experimental profiles are not part of
the standard release. The original experimental ACARS/VDL2/POCSAG additions
conflict with the Link Tools menu in the Phase 2 image. Their patches are
retained but not applied, preserving the existing Phase 2 feature set.

## Deferred overlays

The fork's multi-mode Link stack already supersedes the original WIRES-X UI.
Applying these overlays directly causes conflicts or risks changing saved Link
targets and confirmation handling:

- `ysf-room-memory.patch`
- `wiresx-status-confirmation.patch`
- `ysf-wiresx-directory.patch`
- `ysf-wiresx-reply-diagnostics.patch`
- `dm32-ysf-budget.patch`
- `integration/cps/ysf-room-csv.patch`

Keep the current Link binding and CPS format until these can be refitted and
tested together. Do not interpret the retained original patch sources as
enabled functionality.

## Validation

Standard source preparation, build-driver unit tests, Classic/Bubble host UI
suite, radio core (including NXDN scrambler and P25T), NXDN engine, settings,
graphics, P25 trunk and soft modem tests passed locally. CPS overlay tests
passed; full packaging needs a matching firmware binary. The C-SKY toolchain
and physical radio were not available for local validation. A cross-compiled
firmware build and hardware checks remain necessary.
