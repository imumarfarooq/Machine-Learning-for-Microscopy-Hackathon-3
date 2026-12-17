# HZO Position 2 marker refinement

The full-field boundary pilot assigned one catchment basin to each retained
regional minimum. The new pilot checks whether smoothing, minimum depth
and Euclidean marker spacing can reduce fragmentation on the same field.
Z Height, Aux4 and Aux5 are processed independently.

The nominal legacy settings reproduce the archived unspaced masks.
The experimental combination fixes Gaussian sigma at 1.5 pixels, h-minima
depth at 0.20 of the normalized gradient and minimum representative
spacing at 6 pixels. Whole selected marker components are preserved.
The one-factor comparisons and local sensitivity settings are documented
in the output manifest. The test parameters were not selected to match
control counts.

A separate refinement tests disjoint pairs of neighboring regions. It
requires at least three four-neighbor contacts and a mean gradient
strictly below 0.25 across those contacts. The checked threshold accepted
zero pairs. All nominal labels, neighboring-pair scores and uncertainty
flags are available for inspection.

| Channel | Legacy full-field regions | Refined marker regions | Adaptive control regions |
| --- | ---: | ---: | ---: |
| Z Height | 901 | 459 | 125 |
| Aux4 | 2,113 | 658 | 144 |
| Aux5 | 2,242 | 658 | 240 |

These are candidate image regions. Coincident counts, full coverage and
agreement over nearby parameter settings provide diagnostics of the
algorithm. Physical interpretation needs a registered independent
reference and calibration.

## Reproduce the pilot

Run from the project directory using the project Python environment.
Replace the four input directories with the existing HZO Position 2 runs.
The output directory must be new.

```bash
python -m src.segmentation.marker_pilot --legacy-pilot results/hzo_position2_boundary_pilot --z-height-results results/hzo_position2_z_height --aux4-results results/hzo_position2_aux4 --aux5-results results/hzo_position2_aux5 --output-dir results/hzo_position2_marker_refinement
```

`marker_refinement.py` implements spacing and weak-boundary checks.
`marker_pilot.py` manages provenance, evaluation and plots. The manifest
records input and control checksums. The program writes marker positions,
parameter effects, interior area distributions, contour agreement and
relative examples. The bit flags identify partial contour votes, small
nominal areas, removed merge boundaries and degenerate partitions.
The retained map stores zero at every flagged pixel. Original partitions
and the flags remain available separately.

The Windows artifacts are in the local workspace at
`outputs/hzo_position2_marker_refinement/`. The nine-field extension
remains pending pilot review and approval.
