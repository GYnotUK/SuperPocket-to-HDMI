# Change log and provenance

## Initial repository publication — 2026-12-31

- Recorded the project purpose and prototype-only status.
- Recorded the Olimex MIPI-HDMI Rev.B source repository and pinned source revision stated in the supplied 0.15 design pack.
- Documented the distinction between Olimex-derived hardware, KiCad library material and original SuperPocket interposer material.
- Flagged the J1 connector discrepancy: the supplied 0.15 archive documents a Würth 687120149022 footprint, while the intended physical connector is Hirose FH12-20S-0.5SH(55).

## Technical status

The proposed audio-enabled HDMI daughterboard is not validated on physical hardware. LT8912B pin multiplexing/configuration, HDMI audio packet behaviour, signal integrity, 1.8 V rail loading, power sequencing and audible output remain to be verified.

The 0.15 archive is retained as a historical design snapshot. Later connector corrections should be committed as a distinct revision with their own review record.

## Publication discipline

For each later change, record the date, source revision, files changed, reason, KiCad version, ERC/DRC results and whether the change has been physically tested.
