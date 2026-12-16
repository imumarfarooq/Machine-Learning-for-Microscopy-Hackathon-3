# Phase 3B.1 Checkpoint 3: one-image validation

## Scope and stop point

This is a one-image implementation validation only. It does not process the
remaining eight Z Height images, rank methods as physically correct, or make a
claim about true grains, domain boundaries, interphase boundaries, or
segmentation accuracy. All counts, lengths, and areas below are candidate-region
diagnostics in pixels only.

## Selected input and provenance

**Selected image:** HZO, Position 2, `260821_Z Height_Backward_037_flat_+1nm.tiff`.

- Source: `2026_SKKU_Hackathon/Hackathon/HZO/Position 2/SDM/260821_Z Height_Backward_037_flat_+1nm.tiff`
- Input classification: `original_flattened_source_tiff`
- Shape/dtype/range: 256 x 256, `uint8`, 0--255
- Phase 3B preprocessing before the candidate methods: none. The source filename
  identifies flattened topography, but this is not described as a Phase 2
  derived image.
- Full machine-readable provenance and configuration:
  `results/phase3b_baselines/manifests/input_provenance.json`

HZO Position 2 was selected as planned: it has a verified original flattened Z
Height TIFF and none of the unresolved HZO Position 1 KPFM pairing issue is
relevant because this validation uses Z Height only.

## Implemented methods

1. Global Otsu thresholding, optional opening/closing, optional hole filling,
   and minimum candidate-component area filtering.
2. Adaptive Gaussian local thresholding with configurable odd block size and
   offset, followed by the same minimal cleanup options.
3. Gaussian-smoothed, gradient-driven marker-controlled watershed. Its explicit
   anti-oversegmentation controls are foreground thresholding, marker minimum
   separation, and minimum candidate-region area removal. Watershed labels are
   preserved as a partition for statistics; adjacent labels are not collapsed
   into one foreground component.
4. A lightweight raw-topography robustness audit: upper-excursion component and
   local-maximum sensitivity summaries. This is explicitly not persistent
   homology; `gudhi` and `ripser` were unavailable in the existing environment.

## Parameter configurations tested

The reproducible grid is in
`configs/phase3b_baseline_config.yaml` and is also embedded in the provenance
manifest.

| Family | Configuration | Main settings | Candidate regions | Boundary pixels |
| --- | --- | --- | ---: | ---: |
| Otsu | `otsu_open0_close1_min16` | close 1, min area 16 | 30 | 6,148 |
| Otsu | `otsu_open1_close1_min16` | open 1, close 1, min area 16 | 51 | 5,771 |
| Adaptive | `adaptive_b31_o0_open1_close1_min16` | block 31, offset 0, open/close 1, min area 16 | 125 | 8,581 |
| Adaptive | `adaptive_b51_o0_open1_close1_min16` | block 51, offset 0, open/close 1, min area 16 | 97 | 7,390 |
| Watershed | `watershed_s1_d5_min16` | sigma 1, marker distance 5, min area 16 | 144 | 8,144 |
| Watershed | `watershed_s1_d9_min16` | sigma 1, marker distance 9, min area 16 | 99 | 7,112 |
| Watershed | `watershed_s2_d5_min16` | sigma 2, marker distance 5, min area 16 | 117 | 7,363 |
| Watershed | `watershed_s2_d9_min16` | sigma 2, marker distance 9, min area 16 | 82 | 6,350 |

The comparison figure uses the predeclared representatives `otsu_open1_close1_min16`, `adaptive_b31_o0_open1_close1_min16`, and `watershed_s1_d9_min16`; this is a display convention, not a preferred-method selection.

## Generated visualizations and result files

- Combined input, label-map, overlays, and boundary-comparison panel:
  `results/phase3b_baselines/figures/comparison_HZO_Position_2.png`
- Individual candidate-boundary overlays:
  `results/phase3b_baselines/overlays/overlay_HZO_Position_2_otsu.png`,
  `results/phase3b_baselines/overlays/overlay_HZO_Position_2_adaptive.png`,
  `results/phase3b_baselines/overlays/overlay_HZO_Position_2_watershed.png`
- Eight candidate label TIFFs, one per configuration:
  `results/phase3b_baselines/masks/HZO_Position_2_*.tiff`
- Diagnostic table: `results/phase3b_baselines/tables/segmentation_diagnostics.csv`
- Region areas in pixels: `results/phase3b_baselines/tables/region_areas_pixels.csv`
- Configuration sensitivity summary:
  `results/phase3b_baselines/tables/parameter_sensitivity_summary.csv`
- Candidate-method agreement (not accuracy):
  `results/phase3b_baselines/tables/selected_method_agreement.csv`
- Raw-topography robustness audit:
  `results/phase3b_baselines/tables/topography_robustness_audit.csv`
- Summary figures: `results/phase3b_baselines/figures/region_count_comparison.png`,
  `region_area_distributions.png`, and `parameter_sensitivity.png`.

## Quantitative diagnostics and initial sensitivity

The selected Otsu candidate mask covers 0.469 of pixels, has 51 candidate
components, a median candidate area of 134 pixels, no retained components
touching the border, and no components below the configured 16-pixel threshold.
The selected adaptive mask has nearly the same coverage (0.470), but 125
components and 8,581 boundary pixels; its median candidate area is 156 pixels.
The selected watershed has 103 initial markers and 99 retained watershed labels,
0.491 foreground coverage, 7,112 boundary pixels, median region area 241
pixels, and 31 border-touching labels (31.3% of its labels). No retained label
is below 16 pixels because the grid filters them.

Changing Otsu from no opening to a radius-1 opening changes the count from 30
to 51 and foreground fraction from 0.520 to 0.469. Changing adaptive blocks
from 31 to 51 reduces the count from 125 to 97. Watershed count varies from 82
to 144 over the small predeclared sigma/distance grid. These are material
parameter sensitivities, not estimates of a true region count.

Selected candidate-mask agreement is Otsu/adaptive IoU 0.680, Otsu/watershed
0.908, and adaptive/watershed 0.653. Boundary overlap is substantially lower:
0.182, 0.357, and 0.136, respectively. Thus similar foreground coverage does
not imply similar candidate boundaries.

The raw-topography audit likewise shows high feature sensitivity: upper-level
component counts are 271, 331, and 308 for intensity quantiles 0.55, 0.65, and
0.75; detected local maxima fall from 704 to 335 to 204 when the required
separation grows from 3 to 5 to 7 pixels. These are robustness diagnostics only.

## Visual inspection and observed candidate behaviour

The actual combined panel and all individual overlays were inspected.

- **Otsu:** captures broad bright topographic features with relatively fewer
  internal boundaries, but visibly merges neighbouring bright areas where the
  global threshold is bridged. The opening operation materially changes the
  partition, so it cannot be treated as innocuous cleanup.
- **Adaptive:** follows local bright/dark variation more closely, but produces
  dense, jagged candidate boundaries and many more components. Several apparent
  subdivisions follow local texture/contrast variation inside larger bright
  features; this is a clear noise/contrast-driven over-partitioning risk.
- **Watershed:** the selected larger marker separation yields fewer regions than
  adaptive thresholding and splits several joined high-intensity features that
  Otsu retains as one component. It still introduces internal boundaries in
  broad bright regions and labels at the image border. Reducing separation to 5
  increases the count to 144, demonstrating explicit residual oversegmentation
  sensitivity rather than resolving it.

None of these observations verifies a physical grain boundary. They describe
only the behaviour of image-processing candidates on one flattened topography
image.

## Limitations and recommended adjustment before a full experiment

- The methods see flattened stored intensity, not crystallography, phase,
  ferroelectric domains, calibrated height, or an expert reference mask.
- The audit is intentionally dependency-light rather than persistent homology.
- All minimum-area and marker-distance settings are pixels; no physical scale
  can be inferred.
- A visual result cannot choose a scientifically correct method. The broad grid
  sensitivity supports retaining all configurations in a full diagnostic run,
  reporting representative outputs only for inspection, and avoiding a single
  preferred configuration until an independent reference/annotation is obtained.
- Before processing the remaining eight images, review the explicit grid and
  overlays with the data provider, confirm whether intensity maxima are useful
  morphology proxies, and decide whether the 16-pixel minimum-area screen is
  scientifically acceptable. Do not add multimodal fusion, registration, or
  learning.

## Test status

`../../.venv/bin/python -m pytest tests -q` completed successfully: **21
passed**. The suite includes previous Phase 1/2 tests and baseline tests for
constant and low-contrast inputs, empty watershed output, isolated/border
regions, preserved watershed partitions, reproducibility, topology-audit
settings, and parameter-grid file generation.
