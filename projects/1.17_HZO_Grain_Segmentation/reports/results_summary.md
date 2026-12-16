# Dataset exploration findings

## Observed properties

- 36 readable TIFF files were discovered in the supplied raw dataset.
- The directory hierarchy contains HZO, HfO2, and ZrO2, each with Positions 1–3.
- Each position has one file recognised as Z Height, Aux4, Aux5, and KPFM Potential.
- Every readable image is a single-page 256 × 256, 8-bit unsigned integer TIFF.
- TIFF tags identify `Park Systems SmartScan` as the software. No resolution
  unit or physical pixel calibration tag was found, so no physical pixel size is
  inferred.

## Data-quality observations

- No unreadable TIFF, dimension mismatch, missing expected channel, or duplicate
  channel was found in this delivery.
- HZO Position 1 KPFM has sequence suffix `044`, whereas its Z Height, Aux4, and
  Aux5 files use `043`; its TIFF timestamp is also later. The channel is present,
  but correspondence should be confirmed with the data provider before treating
  that group as a same-acquisition four-channel set.
- Endpoint values occur in some 8-bit files (the largest observed low/high
  endpoint fractions are 8.20% and 8.42%). This is recorded by the automated
  quality report; endpoint occurrence alone is not proof of detector saturation.

## Unresolved scientific questions

- What are the scan size, pixel calibration, units, and orientation convention?
- Does the HZO Position 1 KPFM `044` file intentionally correspond to the `043`
  scan, and were channels acquired sequentially?
- Are registered/ground-truth grain annotations available for validation?
