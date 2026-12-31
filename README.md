# SuperPocket to HDMI PCB

An independent hardware project exploring HDMI video output and stereo audio capture for the Evercade Super Pocket.

## Status

**Prototype / engineering review. Not validated or production-ready.**

The project design work includes a Super Pocket interposer PCB, a proposed Olimex-derived HDMI daughterboard, a PCM1808 analogue-to-I²S audio capture arrangement, and mechanical/electrical review material. No assembled hardware has demonstrated the proposed integrated HDMI audio path.

**Repository publication is currently at the documentation/provenance stage.** The complete KiCad source archive has not yet been added to this repository. Do not mistake this initial repository commit for a complete source release.

## Olimex attribution

The proposed HDMI daughterboard is an independent modification based on **Olimex Ltd. MIPI-HDMI Rev.B**.

- Upstream: https://github.com/OLIMEX/MIPI-HDMI
- Source revision recorded in the supplied project: `cb1ceb0e5e27e2891e31b2f6afd2a93225a65a84`
- Original attribution: © 2025 Olimex Ltd.
- Upstream hardware licence: CERN-OHL-S-2.0.
- Upstream documentation licence: CC BY-SA 4.0.

All Olimex silkscreen credits must remain. This project is not affiliated with, sponsored by, or endorsed by Olimex. The original notice is preserved in the project archive at `HDMI_RX_Experiment/Licences/Olimex_ORIGINAL_README.md`.

The modification adds a five-pad J8 interface and associated wiring for proposed I²S audio input. The audio modification is untested on physical hardware; see the design archive README for its detailed pin map and limitations.

## Licensing and provenance

Different files have different origins and must not be treated as if one blanket licence applies to the entire repository.

- Olimex-derived hardware and its modifications are identified as CERN-OHL-S-2.0 in the upstream project.
- Olimex documentation is identified as CC BY-SA 4.0.
- Adapted KiCad library material retains its applicable KiCad library licence and exception.
- The licence for original SuperPocket interposer material has **not yet been declared**. It is intentionally not relicensed by these repository notices. The author should decide and record its licence before third-party redistribution.

See [NOTICE.md](NOTICE.md) and [CHANGES.md](CHANGES.md). Full licence texts and the complete corresponding editable source still need to be included in a complete source release.

## Current connector review note

The supplied 0.15 archive documents J1 as Würth 687120149022. The intended physical connector was subsequently identified as **Hirose FH12-20S-0.5SH(55)**. Therefore, the 0.15 J1 footprint must not be treated as the final Hirose footprint or used for manufacture without replacement and checking against the exact part drawing. Keep 0.15 intact as a historical revision; record any corrected footprint as a separate revision.

J2 is documented in 0.15 as JUSHUO AFA07-S15FCC-00. Confirm the exact part and land pattern against the connector drawing before manufacture.

## Before manufacture

1. Decide and document the licence for original interposer material.
2. Preserve Olimex notices and publish complete corresponding source for the derivative.
3. Verify J1 against Hirose FH12-20S-0.5SH(55), and J2 against the exact connector in hand.
4. Verify LT8912B I²S configuration and HDMI audio packet behaviour.
5. Check the 1.8 V rail budget, power sequencing, signal levels and high-speed routing.
6. Run fresh KiCad ERC/DRC and review manufacturing outputs.
7. Build and test a physical prototype for HDMI video and stereo audio.
8. Generate PCBWay manufacturing files only from an approved, tagged revision.
