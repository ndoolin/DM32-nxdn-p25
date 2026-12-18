# WaveX UI integration into DM32-nxdn-p25

## Goal and source revisions

- **Radio functionality:** preserve the protocol, RF, codeplug, and network behavior of `ndoolin/DM32-nxdn-p25`, branch `research/network-link`, reviewed at commit `c72dc43d43fb28abeb1f96ab5a108b598e0cd81d`.
- **Visual/interface reference:** `uv32-wavex/wavex-dm32`, `main`, commit `c1cf91dd88b48c8ec5a58010d44416325139e10e`.
- **Hardware:** DM32UV / CK803S / 240×320 display.
- **Delivery:** a regular DM32 firmware update image, validated by the same packaging checks as the current RadioFoundry-based release and accepted by the JeffGus web flasher.

## Investigation and constraints

WaveX is an integrated operating system, not a drop-in theme. Its `src/ui.c` uses `src/ui.h`'s `radio_view_t`, key events, the `src/gfx.h` RGB565 direct-to-panel API, and headers from its own radio stack. RadioFoundry uses different `core/ui` state and rendering APIs and a different implementation of the protocol engine. Copying `src/ui.c` into RadioFoundry will not build, and transplanting its hardware/codec stack would violate the requirement to preserve the existing firmware behavior.

The destination's build uses a **pinned RadioFoundry checkout plus ordered `integration/current` patch series** (see `tools/build_current.py`), with `apply_branch_series()`, UI asset packing, and display-settings persistence patches. Do not edit generated `build/current/` as a permanent source of truth. Keep the new frontend as a separately selectable visual style on the existing UI renderer. Current Bubble, Classic and other styles must continue to function.

Both projects contain GPL-3.0 code. Preserve copyright/license notices and attribution for any adapted WaveX UI assets or code.

## Implementation contract

1. Extract *presentation only*: palette definitions, rounded tiles, status bar, app layout, typography and navigation interaction patterns. Do **not** import WaveX's transmit/receive, codec, calibration, flash, or protocol logic.
2. Implement a `WaveX` visual style in RadioFoundry's `core/ui` using its existing screen draw API and `radio_view_t`, and add an enum/menu selection, with a distinct stable settings value. Reuse the destination's existing screens for anything not yet ported rather than silently dropping functionality.
3. Bind home and app tile entries to **existing** destination actions and screens. The WaveX app list is not a declaration that every WaveX app is supported in this firmware; show only implemented destination features.
4. Preserve all existing DMR, FM, P25, NXDN, YSF, M17, D-STAR, network Link/Parrot, scan, and codeplug behavior. Ensure RX/TX, denied TX, call, scan, network Link, settings and error states remain legible.
5. Use the **existing** destination codeplug key `CODEPLUG_KEY_VISUAL_STYLE`, update its accepted upper bound, and test power-cycle persistence. Do not change an existing enum's meaning without a migration.
6. Add host/simulator UI tests for selectable theme, key navigation, display overflow/clipping, settings persistence, screen fallback and visual regression. Run normal protocol tests as a nonregression gate.
7. Check RAM/ROM limits and stack depth for the full image (UI asset size must not force removal of a radio mode without agreement). The destination's existing packaging produces its flasher-compatible `rfoundry_dm32.bin` and release JSON; do not reuse WaveX's standalone `BFUV32-V2` container without proving compatibility with this flasher.
8. Validate produced firmware image, device ID, image length, checksums and manifest against the web flasher before distributing. Do not label a prototype safe-to-flash until the toolchain build, automated tests, and hardware smoke tests pass.

## Milestones

| Milestone | Deliverable | Exit gate |
|---|---|---|
| A | UI API/adaptor and architectural mapping | Each required screen maps to an existing RadioFoundry action |
| B | Home, status, app grid and visual theme | Simulator screenshot review, keyboard/navigation tests |
| C | Settings, TX/RX, call, scan, Link and fallback styling | Regression tests on all supported radio modes |
| D | Persistence, memory/stack fit, image build | Firmware CI green, verified image and release manifest |
| E | Controlled on-device testing | Backups, startup, radio RF receive/transmit, recoverable flashing |

### Known non-equivalence

WaveX v1.6's phone-style app grid, many app screens and its menu hierarchy are **not** the same as this firmware's current Bubble UI. WaveX `src/ui.c` also depends on WaveX-only state/services. This effort is therefore an interface *port*, not a file replacement or binary merge.

### Current status

The first presentation implementation is in `integration/current/wavex-ui.patch`. It appends WaveX to the existing visual style enum (no preceding ID changes), uses the WaveX-inspired dark/light palette and adds a 3-column Hub app launcher with original compact icons. Digits, Up/Down, OK and Back retain their existing Hub behavior, including 0 Easy, 8 Scan and 9 VFO. Contacts, messages, recent calls, zones, channels, tools and settings are the actual destination screens, not placeholders. The existing Bubble rendering code supplies Home, dual watch, Quick, denied TX, lists and call rendering; special night/high-contrast themes keep their existing fallback. No RF, codec, VFO, network or calibration services are replaced.

This is a first functional checkpoint, **not a complete screen-for-screen WaveX port**. WaveX-only apps, full app hierarchy, exact home layout and dedicated screen designs are not yet ported. The theme selection and all saved visual styles are covered by host tests; a dedicated radioCoreTestVisualStyle build exercises real codeplug setting read/write and reload for every enum value. The launcher test verifies menu selection, reboot, focus, digit shortcuts and both 240x320 geometries with full and compact Bubble font configurations. Existing Bubble scenarios now also exercise WaveX. The feature-branch push triggers the full Firmware CI and keeps its resulting image as an Actions artifact; it does not publish a release or modify research/network-link.

Reference: WaveX GPL-3.0-or-later project, revision listed above. The palette and app layout are adapted conceptually; no WaveX radio code or external bitmaps have been imported. Firmware build, flash/stack fit, package checks and hardware validation must be verified separately before use.
