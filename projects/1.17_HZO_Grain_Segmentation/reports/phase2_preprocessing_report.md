# Phase 2 preprocessing and quality assessment

## Scope and reproducibility

All 36 raw TIFF images were read without modification. Raw summary statistics
and descriptive quality indicators are in `results/quality_assessment/`.
Preprocessing experiments used HZO Position 2, one image from each channel;
their float32 outputs and parameter manifest are in
`results/processed_images/preprocessing_examples/`. The experiment is not a
decision to apply one method uniformly across channels.

| Method | Parameters | Purpose | Important limitation |
| --- | --- | --- | --- |
| Min-max | image minimum/maximum | Common [0, 1] range | Sensitive to endpoints |
| Percentile | p1–p99, clipping | Robust visual contrast | Discards/clips extreme values |
| Z-score | image mean/std | Centered standardized values | Removes original intensity scale |
| Gaussian | sigma 1.0 px | Suppress fine high-frequency variation | Can blur narrow structures |
| Median | 3×3 | Suppress isolated outliers | Can alter small features/edges |
| Non-local means | patch 5, distance 6, h=0.8×residual MAD | Exploratory texture-aware smoothing | May remove or create apparent continuity |

NLM's noise scale is a Gaussian-residual median-absolute-deviation estimate;
this avoids an optional wavelet dependency and is recorded in the source code.
All derived arrays are TIFF float32 files separate from the original uint8 data.

## Direct numerical observations

- The channel-wise mean stored intensity is approximately 127 for all channels.
  This common encoded range is not physical calibration.
- Z Height has substantially larger mean standard deviation (67.07) and mean
  p99−p1 contrast (255.00) than Aux4 (32.51, 152.85), Aux5 (32.48, 154.11),
  and KPFM Potential (32.52, 151.33).
- Mean endpoint fractions are largest for Z Height (4.22% at the lower and
  4.45% at the upper uint8 endpoint). The largest single-image fractions remain
  8.20% and 8.42%, respectively. This is a clipping/saturation screening result,
  not evidence about detector behavior.
- Residual MAD and row/column summaries vary by channel. The raw Z Height views
  show visible horizontal variation in some images, so they merit acquisition-
  metadata review as a possible scan-line/flattening effect. It is not labelled
  an artifact here because real sample structure can also contribute.

## Scientific limitations and next step

Neither endpoint prevalence, residual variation, nor a smoother-looking output
identifies scientifically meaningful noise. Preserve the raw TIFFs and select
any modality-specific preprocessing only against an annotated or otherwise
defensible downstream validation target. No physical units, pixel size, grain
size, or grain-boundary conclusion is inferred.

## Literature integration

Valency MCP was unavailable in this environment. No queries or citations were
invented. The literature template records this state and provides fields for
future verified retrievals.
