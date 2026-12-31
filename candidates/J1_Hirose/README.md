# J1 Hirose footprint candidate — R2

**Status: candidate only; not released for manufacture.**

Target connector: Hirose FH12-20S-0.5SH(55), CL0586-0524-9-55.  
Source drawing: Hirose EDC3-150229-11, recommended PCB mounting pattern, sheet 2/10.  
Official product page: https://www.hirose.com/en/product/p/CL0586-0524-9-55

## R2 changes from R1

- Corrected contact-row Y position relative to the mounting lands. The manufacturer pattern shows a 0.50 mm edge-to-edge gap between the 1.30 mm contact lands and 2.20 mm mounting lands. With contact lands centred at Y=-2.25 mm and mounting lands centred at Y=0, this gives (1.30/2)+(0.50)+(2.20/2)=2.25 mm centre spacing.
- Preserved 20 contacts at 0.50 mm pitch, 0.30 mm contact-pad width, and 9.50 mm contact-row span.
- Preserved mounting lands 1.80 x 2.20 mm at +/-6.65 mm centres. These follow F=11.5 mm and G=15.1 mm: land width=(G-F)/2=1.8 mm; centre spacing=(G+F)/2=13.3 mm.
- Preserved project pin numbering (20 top, 1 bottom when placed at the existing -90 degree PCB rotation).

R1 is retained in the supplied candidate archive for comparison only.

## Limitations

- This is a candidate footprint, not released for manufacture.
- The F.Fab body outline is inherited from the previous Würth-derived footprint and has **not** been rebuilt from the Hirose connector outline. Do not use that outline or any 3D body as a fit guarantee.
- No placement, clearance, routing, 3D fit, or DRC validation has been performed on a PCB copy.
- Confirm the exact pad-row datum and orientation against the official drawing before production.

The original candidate file's internal KiCad footprint name still contains the R1 suffix; that naming inconsistency is preserved rather than silently modifying the source candidate.