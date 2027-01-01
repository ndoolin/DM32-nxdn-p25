# Upstream integration, 2026-12-31 (draft)

Base: verified Build 17, ndoolin integration/original-20261225 at
a4fc1044a1501cd43e4bd216271eb7b4584014fa.
Jeffgus research/network-link at 914875b9c78da7e4ef1143b33cde6107a28144ca:
integrate the complete YSF radio-ID patch, including the per-radio flash ID,
Yaesu-compatible ALL-call framing, About entry and tests. This does not replace
the existing WIRES-X engine.

Original donttellmeimcute main reviewed through
93957f4304907ab563a559fa14857a4d30c526c2 (previous cutoff 7b872bb).
The compatible, refitted standard DM32 overlay includes:
- Level-1 FM squelch hysteresis and delayed FM station detection (e2bf355, 469c710).
- APRS heard shortcut (469c710), appending its key ID after the existing Link
  and timeslot IDs; APRS beacon formats (d4fd083).
- Confirmed channel deletion, removal from zones and priority, preserving Link
  unbinding and existing saved-channel references (d4fd083).
- Four large Bubble menu cards with compact font (inspired by d75e29d);
  preserve the existing full-font, body, search, status, frequency-entry and
  TX-denied renderers rather than replacing the fork's UI wholesale.

The known P25/NXDN caller first-row patch (bc5849c) was excluded after detecting
a P25 caller name regression. DTMF PCM/DCS and split tone tiles (8e74e53,
f4002bb, f619bd7) overlap the existing UI and TX audio path; defer until refitted
and separately tested. CPS lockout/clock changes, APRS auto-tune, LoRa, new
Phase II and TETRA changes and upstream flasher/language deployment changes
are not included. Existing Phase 1 talkgroup hold, WIRES-X and Link remain.
Specialized Phase 2/TETRA/extended RF profiles keep their prior optional
overlay paths; only the common YSF change reaches them.

Native tests cover YSF engine, radio core, FM listen bands, radio features,
APRS, key assignment, codeplug edit, Link configuration, Bubble/Classic
UI, themes, frequency entry, TX denial and UI flows. The actual C-SKY image
requires GitHub CI, including flash/RAM validation; no physical radio has
been tested. Keep the PR draft and do not merge or publish an unverified build.

## Build 18 follow-up

The firmware compiled, but the TLE client host test assumed January 1 of the
current year was stale. On January 1 UTC, the generated epoch was fresh.
The calendar test overlay uses an explicit UTC reference with 1-, 30- and
31-day-old epochs, a leap-day case and future-epoch boundary cases.
All 58 TLE checks pass on January 1 UTC. Production TLE validation and radio
firmware behavior are unchanged. Re-run the full CI before packaging.
