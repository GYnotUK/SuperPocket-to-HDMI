# HDMI receiver artwork and marking review

**Reviewed:** 31 December 2026  
**Board source inspected:** `SuperPocket_AV_0_15/HDMI_RX_Experiment/HDMI_RX_Experiment.kicad_pcb` from the supplied `SuperPocket_AV_0_15_J6_3D_orientation_review_R2.zip`.

## Current design identification

The KiCad title block already identifies the board as:

- Title: `MIPI-HDMI - EXPERIMENTAL I2S MODIFICATION`
- Revision: `B + unofficial A1`
- Company: `Based on OLIMEX LTD. Rev B, independently modified`
- Comment: `https://www.olimex.com/`

The back silkscreen includes the Olimex logo, `www.olimex.com`, `(C) 2025`, `Open hardware`, `MIPI-HDMI`, `Rev.B`, `I2S A1 MOD`, and inherited compliance/environmental symbols. The front silkscreen also includes `www.olimex.com` and inherited MIPI-HDMI identification.

This confirms the CAD metadata already distinguishes the modified board from the upstream Rev.B design. The visible `I2S A1 MOD` marking is present, but a more explicit prototype marking could improve clarity.

## Artwork disposition

| Marking | Review disposition |
|---|---|
| Olimex name, logo and website | Retain as source attribution, subject to the upstream licence and trademark rules. Do not imply Olimex approval or manufacture of this modified board. |
| `(C) 2025` | Preserve as inherited attribution; do not present it as the modification author's copyright claim. |
| `Open hardware` | Retain with the required licence/source publication obligations. |
| `MIPI-HDMI Rev.B` | Retain as upstream design identification; keep the independent modification/revision clearly stated. |
| `I2S A1 MOD` | Retain. Consider adding a clearly readable `EXPERIMENTAL PROTOTYPE` marking in a future modified revision. |
| CE | Do not treat the inherited symbol as evidence that the modified board or finished equipment has been assessed. Review applicability and supporting conformity evidence before any supply or product claim. |
| RoHS Compliant | Do not treat the inherited legend as evidence for the modified board. Obtain material/component and technical documentation before making a RoHS claim. |
| Pb-free symbol | Do not treat the inherited symbol as proof of the assembly's material status. Verify the relevant material evidence. |
| Crossed-out wheeled-bin symbol | Review separately against the applicable WEEE/UK producer and product-marking obligations; do not remove or retain solely by assumption. |
| Antistatic handling symbol | May remain as a handling instruction if appropriate. |

## Important scope note

This is an artwork/provenance review, not a legal conformity assessment. Whether a particular marking is required, permitted or appropriate depends on the finished product, intended market, supply arrangement and applicable legislation. A private engineering prototype, a supplied kit and a commercially marketed finished product can have different obligations.

Do not automatically delete inherited compliance symbols from the CAD solely because the board is modified. Equally, do not use those symbols as a claim that the modified board or complete SuperPocket HDMI system is compliant. Resolve the marking decision before producing or supplying boards.

## Proposed future silkscreen wording

If space permits, add a clear modification identifier such as:

`SUPERPOCKET HDMI`  
`I2S MOD A1 — EXPERIMENTAL PROTOTYPE`

Keep this distinct from the inherited Olimex attribution. Do not change the upstream artwork in the original source snapshot; make any approved edits only in a separately versioned modified-board copy.

## Current status

No PCB artwork has been changed as part of this review. The original CAD snapshot remains untouched. No CE, RoHS or WEEE compliance conclusion has been made, and the audio modification remains an unvalidated prototype design.
