# Publication status — 31 December 2026

This repository contains the project overview, attribution/provenance notices, change log, publication status and a J1 Hirose candidate folder. The complete editable KiCad source archive is not yet published here.

## Latest working files inspected

- Main CAD snapshot: `SuperPocket_AV_0_15.zip`.
- Latest working archive supplied: `SuperPocket_AV_0_15_J6_3D_orientation_review_R2.zip`.
- Separate J1 candidate: `J1_Hirose_Footprint_Candidate_R2.zip`.
- J1 1:1 review: `J1_Hirose_FH12_1to1_alignment_check_R2.pdf`.
- J2 1:1 review: `J2_AFA07_S15FCC_1to1_alignment_check_R5.pdf`.

The J6 orientation review R2 archive contains 136 files, the same file set as the 0.15 archive. A byte comparison found one changed file only: `Interposer/SuperPocket_AV_0_15.kicad_pcb` (the board file changed by six bytes). This is a narrow 3D-orientation review update, not a new fully validated board revision. The working archive should be preserved intact.

## J1 Hirose candidate R2 — not released for manufacture

The separate R2 candidate targets Hirose FH12-20S-0.5SH(55), part code CL0586-0524-9-55, using the manufacturer's recommended mounting pattern.

The repository now contains:
- `candidates/J1_Hirose/Hirose_FH12-20S-0.5SH_55_SP_R2.kicad_mod`
- `candidates/J1_Hirose/README.md`

The candidate geometry notes record:
- 20 contacts at 0.50 mm pitch and 0.30 mm contact-pad width;
- contact-pad row centred at Y=-2.25 mm relative to mounting lands at Y=0, giving a stated 0.50 mm edge-to-edge gap;
- mounting lands 1.80 × 2.20 mm at ±6.65 mm centres;
- project pin numbering retained as 20 at top and 1 at bottom at the existing -90° PCB rotation.

**Repository-copy qualification:** the uploaded KiCad footprint was transferred as reformatted text. Its pad geometry, numbering, UUIDs and footprint properties were retained, but the file is not byte-for-byte identical to the archive member. The original R2 archive remains the source of record. The internal KiCad footprint name retains the R1 suffix.

**Limitations explicitly recorded by the candidate:** its F.Fab body outline is inherited from the previous Würth-derived footprint and has not been rebuilt from the Hirose body outline. No placement, clearance, routing, 3D fit or DRC validation has been performed on a PCB copy. The candidate must not be used for manufacture.

## J2 review

The latest supplied 1:1 J2 review is R5 for JUSHUO AFA07-S15FCC-00. It is a paper/alignment review artifact, not evidence of physical fit or electrical validation. Keep earlier R1–R4 outputs as history if they are useful; do not represent R5 as manufacturer approval.

## Publication and engineering gates

1. Preserve the 0.15 and J6-orientation R2 archives as immutable working snapshots.
2. Integrate J1 candidate R2 into a separate PCB copy only after checking its pad geometry and orientation against the official Hirose drawing.
3. Rebuild the J1 F.Fab outline from the Hirose drawing; inspect the 3D body separately.
4. Check placement, edge clearance, routing and connector access on the PCB copy, then run fresh KiCad ERC/DRC.
5. Decide and document the licence for original interposer material.
6. Publish complete editable source, all required third-party notices and complete applicable licence texts.
7. Keep the proposed LT8912B audio route clearly labelled untested until physical HDMI video/audio operation is demonstrated.

No PCBWay manufacturing files should be generated from the current candidate without those checks.