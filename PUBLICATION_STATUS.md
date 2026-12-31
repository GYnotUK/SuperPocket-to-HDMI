# Publication status — 31 December 2026

This repository has been initialized with project overview, attribution, provenance and change-history documentation.

## What is published here now

- `README.md` — project overview, limitations and connector warning.
- `NOTICE.md` — Olimex and KiCad provenance notes.
- `CHANGES.md` — initial change/provenance record.

## What is not published yet

The complete KiCad 0.15 design archive and associated source files are **not yet present**. This is a deliberate distinction: the repository is not yet a complete corresponding-source release.

## Known engineering item

The 0.15 archive's J1 footprint is for Würth 687120149022. The intended connector is Hirose FH12-20S-0.5SH(55). A separate Hirose footprint candidate and 1:1 review material exist in the project working files, but the candidate must be checked and incorporated into a new clearly identified CAD revision before manufacture. Do not silently overwrite the historical 0.15 files.

J2 alignment review has also progressed beyond the original 0.15 printout. The current R5 review output should be treated as a review artifact, not proof of a physically verified connector fit.

## Next publication steps

1. Review the latest J1 Hirose footprint candidate and J1/J2 1:1 review outputs.
2. Make a new CAD revision containing the approved connector footprint(s).
3. Decide the licence for original interposer material.
4. Include the applicable complete licence texts and retain all third-party notices.
5. Add the complete editable KiCad source and supporting documents.
6. Record fresh ERC/DRC results and clearly separate untested audio claims from verified facts.
