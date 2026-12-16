# Phase 2 channel correspondence and complementarity analysis

## Methods

For each of nine material-position groups, all six channel pairs were measured
(54 comparisons total). The analysis checks equal image shapes and reports raw
Pearson and Spearman correlation, Sobel-edge correlation, SSIM after independent
min-max scaling, and phase-correlation shift estimates. No image was registered
or transformed from these results.

## Direct numerical observations

- All four channels retain the common 256×256 shape in every group.
- Across the nine groups, Aux4–Aux5 has the highest mean raw Pearson correlation
  (0.243) and edge correlation (0.195). All other mean raw pairwise correlations
  are near zero or modest: Z Height–Aux4 is -0.207, Z Height–Aux5 is 0.064,
  Z Height–KPFM is 0.031, Aux4–KPFM is 0.005, and Aux5–KPFM is 0.000.
- These values show that channels are not trivially identical in their encoded
  pixel patterns. They do **not** establish physical complementarity, grain
  contrast, or an expected benefit to a future segmentation model.
- Phase-correlation errors are 1.0 for these comparisons. In this cross-modal
  setting, the associated shift estimates are not a reliable registration
  decision criterion; they are retained only as a documented diagnostic.

## HZO Position 1 KPFM

HZO Position 1 KPFM is present at the same 256×256 dimensions but has sequence
suffix `044`, while Z Height, Aux4, and Aux5 have `043`, and it has a later TIFF
timestamp. Its comparisons with Z Height, Aux4, and Aux5 have Pearson values
0.0065, -0.0089, and -0.0063, respectively; phase-correlation errors are 1.0.
These metrics cannot distinguish acquisition mismatch from normal cross-modality
contrast differences. The file has not been registered, excluded, or altered.
Confirm scan pairing and acquisition timing with the data provider before a
registration experiment.

## Recommended next phase

Obtain scan-size/units/orientation metadata and a justified reference channel
before testing registration. Obtain grain annotations or another independent
reference before testing whether individual or multimodal preprocessing improves
grain-boundary identification. This Phase 2 work performs no segmentation,
grain quantification, deep learning, or accuracy claim.

## Literature integration

Valency MCP was unavailable in this environment, so no Valency search or
publication record was claimed. Use the updated literature template to record
verified future queries and citations.
