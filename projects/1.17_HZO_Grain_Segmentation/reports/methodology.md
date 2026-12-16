# Phase 1 methodology: dataset exploration

Raw TIFF files are discovered recursively from the automatically located dataset
directory and are never modified. `src.data_loader` extracts metadata and raw
numerical statistics with `tifffile` and NumPy. It records unreadable files,
channel duplicates, missing expected channels, sequence-label inconsistencies,
and image-shape differences.

Figures are display-only: their percentile clipping affects rendering and does
not alter stored arrays or reported raw statistics. This phase does not perform
registration, segmentation, calibration inference, or validation against a
ground-truth mask.
