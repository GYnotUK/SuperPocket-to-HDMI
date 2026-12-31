# SuperPocket to HDMI PCB

An independent hardware project exploring HDMI video output and stereo audio capture for the Evercade Super Pocket.

## Status

**Prototype / engineering review. Not validated or production-ready.**

The current design work includes:
- A Super Pocket interposer PCB (KiCad project).
- A proposed HDMI daughterboard derived from the Olimex MIPI-HDMI Rev.B design.
- A PCM1808 analogue-to-I²S audio capture arrangement.
- Mechanical, electrical and connector review material.

No assembled hardware has demonstrated the proposed integrated HDMI audio path. CAD, 3D models and design-rule reports are not proof of working HDMI video or audio.

## Olimex attribution

The HDMI daughterboard is an independent modification based on **Olimex Ltd. MIPI-HDMI Rev.B**.

- Upstream: https://github.com/OLIMEX/MIPI-HDMI
- Source revision recorded in the supplied project: `cb1ceb0e5e27e2891e31b2f6afd2a93225a65a84`
- Original attribution: © 2025 Olimex Ltd.
- Upstream hardware licence: CERN-OHL-S-2.0.
- Upstream documentation licence: CC BY-SA 4.0.

All Olimex silkscreen credits must remain. This project is not affiliated with, sponsored by, or endorsed by Olimex. See `HDMI_RX_Experiment/Licences/Olimex_ORIGINAL_README.md` in the design pack for the original notice.

The modification adds a five-pad J8 interface and associated wiring for proposed I²S audio input. Refer to the daughterboard README for its exact pin map and limitations.

## Licensing and provenance

Different files have different origins and must not be treated as if one blanket licence applies to the entire repository.

- Olimex-derived hardware and its modifications are identified as CERN-OHL-S-2.0 in the upstream project.
- Olimex documentation is identified as CC BY-SA 4.0.
- Adapted KiCad library material retains its applicable KiCad library licence and exception.
- The licence for original SuperPocket interposer material has **not yet been declared**. It is intentionally not relicensed by this repository's notices. The author should decide and record its licence before third-party redistribution.

The provenance summary is in [NOTICE.md](NOTICE.md). This repository does not claim that the project is production-ready or that the proposed audio modification works.

## Current connector review note

The supplied 0.15 archive documents J1 as Würth 687120149022. The intended physical connector was subsequently identified as **Hirose FH12-20S-0.5SH(55)**. Therefore, the 0.15 J1 footprint must not be treated as the final Hirose footprint or used for manufacture without the footprint being replaced and checked against the exact part drawing. Keep the 0.15 archive intact as a historical revision; record any corrected footprint as a separate revision.

J2 is documented in 0.15 as JUSHUO AFA07-S15FCC-00. Confirm the exact part and land pattern against the connector drawing before manufacture.

## Before manufacture

1. Decide and document the licence for original interposer material.
2. Preserve the Olimex source notices and complete corresponding source.
3. Verify J1 against Hirose FH12-20S-0.5SH(55), and J2 against the exact connector in hand.
4. Verify LT8912B I²S configuration and audio packet behaviour.
5. Check the 1.8 V rail budget, power sequencing, signal levels and high-speed routing.
6. Run fresh KiCad ERC/DRC and review manufacturing outputs.
7. Build and test a physical prototype for HDMI video and stereo audio.
8. Generate PCBWay manufacturing files only from an approved, tagged revision.
