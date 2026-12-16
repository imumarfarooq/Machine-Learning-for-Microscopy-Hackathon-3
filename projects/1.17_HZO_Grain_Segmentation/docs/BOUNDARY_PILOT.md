# HZO Position 2 full-field boundary pilot

The pilot compares two boundary-driven watershed partitions against the
archived Otsu, adaptive threshold and marker-controlled watershed on the
same field. It runs Z Height, Aux4 and Aux5 independently. The stored SDM
codes have unconfirmed calibration, phase convention and correspondence.
The experimental field is the observed pixel grid. The material extent,
valid background and crystallographic grain boundaries require an
independent reference.

## Architecture

```text
Original TIFF and selected control maps
                 |
         per-channel normalization
                 |
       Gaussian/Sobel at sigma and 2*sigma
                 |
        fine relief -> shared h-minima markers
                 |
       +---------+----------+
       |                    |
  fine-relief watershed    two-scale watershed
       |                    |
       +---------+----------+
                 |
       full partitions and boundary masks
       comparisons against three controls
       contour vote frequency and abstention flags
```

`src/segmentation/boundary_core.py` implements the shared seeds and two
reliefs. `src/segmentation/boundary_pilot.py` handles I/O, comparison and
diagnostic maps. The five settings comprise the nominal run and one-at-a-time
changes in smoothing and seed depth. No model is fit. Both methods assign a
label to the whole frame. Full-frame coverage follows from the construction.

Run from the project directory with the project environment. Replace the
three example paths with the existing HZO Position 2 runs and choose a new
output directory.

```bash
python -m src.segmentation.boundary_pilot --z-height-results results/hzo_position2_z_height --aux4-results results/hzo_position2_aux4 --aux5-results results/hzo_position2_aux5 --output-dir results/hzo_position2_boundary_pilot
```

Previous runs must contain `manifests/input_provenance.json` and the selected
three TIFF label maps for the corresponding channel. The pilot refuses to
reuse an existing output directory and records SHA-256 checksums for the
current input TIFFs, selected comparison masks and baseline configuration.
The previous brightness-based methods are preserved as controls.

## Outputs and interpretation

- `maps/*_partition.tiff` and `*_boundaries.tiff` hold nominal labels and
  their internal boundaries. `*_retained.tiff` uses zero for abstention.
  Abstention may cut an original label into disconnected pieces.
- `maps/*_boundary_frequency.tiff` records the fraction of ten settings
  with a contour within one pixel. `*_uncertainty_flags.tiff` marks
  partial agreement, labels under 16 px² and degenerate marker evidence.
  The fraction measures sensitivity to a small, correlated set of
  perturbations. Dense contours can give high votes over broad areas.
- `tables/summary.csv` and `region_sizes.csv` give candidate counts and
  dimensions in pixels or pixels², with frame-touching regions identified.
  `against_controls.csv`, `sensitivity.csv` and `relative_examples.csv`
  document differences from the controls and nominal maps. Examples show
  algorithm-relative splits, linked regions, unmatched control contours
  and unstable zones.

The nominal counts were 901 for Z Height, 2,113 for Aux4 and 2,242 for Aux5,
compared with 125, 144 and 240 in the adaptive control. Counts within each
pair match by design because markers are shared. The output shows strong
fragmentation on this one field. An independent reference and verified
correspondence are required before physical interpretation or a channel
ranking. Expansion to the nine fields is pending approval after the pilot.

For a short presentation, show the adaptive control beside the full-field
partition and one zoomed example. Use the higher candidate density to explain
why full coverage requires boundary and marker validation. Use authorized
figures only and keep the original submission workflow available.
