# Phase 3B.1 Z Height-only candidate segmentation baselines

## Executive summary

All nine intended original flattened Z Height TIFFs were processed with eight predeclared configurations each (72 candidate-label outputs). These are diagnostic image-processing candidates, not verified physical grains, ferroelectric domains, or interphase boundaries.

## Experiment objective and provenance

Inputs are the nine immutable `original_flattened_source_tiff` TIFFs recorded in `results/phase3b_baselines/manifests/input_provenance.json`. The Phase 2 derived files covered only HZO Position 2 and were not mixed into this uniform experiment.

## Methodology and configurations

The experiment used global Otsu, adaptive local thresholding, and marker-controlled gradient watershed. All morphology/marker settings are the explicit YAML grid in `configs/phase3b_baseline_config.yaml`; no per-image tuning occurred.
Threshold configurations: otsu_open0_close1_min16, otsu_open1_close1_min16, adaptive_b31_o0_open1_close1_min16, adaptive_b51_o0_open1_close1_min16.
Watershed configurations: watershed_s1_d5_min16, watershed_s1_d9_min16, watershed_s2_d5_min16, watershed_s2_d9_min16.
The raw-topography audit reports excursion-component and local-maximum sensitivity because persistent-homology packages were unavailable. It is not a segmentation reference.

## Experimental execution and results

All 9 inputs had shape (256, 256). Candidate-region counts across all configurations range from 29 to 173; this is sensitivity, not a true-grain count.

### Per-image selected-configuration candidate counts

| material | position | otsu_regions | adaptive_regions | watershed_regions |
| --- | --- | --- | --- | --- |
| HZO | Position 1 | 54 | 108 | 108 |
| HZO | Position 2 | 51 | 125 | 99 |
| HZO | Position 3 | 53 | 124 | 104 |
| HfO2 | Position 1 | 47 | 108 | 105 |
| HfO2 | Position 2 | 56 | 127 | 110 |
| HfO2 | Position 3 | 48 | 117 | 108 |
| ZrO2 | Position 1 | 68 | 119 | 123 |
| ZrO2 | Position 2 | 51 | 109 | 121 |
| ZrO2 | Position 3 | 60 | 100 | 101 |

### Material-wise selected-configuration diagnostics

| material | family | images | mean_candidate_regions | mean_boundary_pixels | mean_foreground_fraction | mean_border_region_fraction |
| --- | --- | --- | --- | --- | --- | --- |
| HZO | threshold | 6 | 85.833 | 7063.833 | 0.469 | 0.000 |
| HZO | watershed | 3 | 103.667 | 7181.333 | 0.489 | 0.287 |
| HfO2 | threshold | 6 | 83.833 | 7072.500 | 0.473 | 0.000 |
| HfO2 | watershed | 3 | 107.667 | 7195.667 | 0.485 | 0.282 |
| ZrO2 | threshold | 6 | 84.500 | 7195.000 | 0.471 | 0.000 |
| ZrO2 | watershed | 3 | 115.000 | 7424.333 | 0.478 | 0.247 |

### Direct observations from the selected outputs

For the fixed selected configurations, Otsu produced 47–68 candidate regions per image, adaptive thresholding produced 100–127, and watershed produced 99–123. The higher adaptive counts are consistent with visual fragmentation of local-intensity structure; they are not evidence of greater physical fidelity.
The metric-selected adaptive diagnostic case is HfO2 Position 2 (127 candidate regions). The metric-selected watershed border case is HZO Position 2 (99 candidate regions; border-region fraction 0.313). Its overlay visibly includes candidate regions that touch the image edge, so edge behaviour remains a review item.
Inspection of the comparison and material panels shows that all three methods follow many bright topographic features, but nearby bright structures are alternatively merged or split by method and parameter choice. The watershed output is less densely partitioned than adaptive in the selected failure case, yet still has dense candidate boundaries and must not be treated as a verified grain map.

## Parameter sensitivity and cross-method agreement

Detailed values are in `tables/segmentation_diagnostics.csv`, `tables/parameter_sensitivity_summary.csv`, and `tables/topography_robustness_audit.csv`. Selected-method candidate-mask IoU ranges from 0.648 to 0.931; this is agreement between algorithms, not accuracy.

### Runtime summary

| family | config_id | outputs | mean_runtime_seconds | max_runtime_seconds |
| --- | --- | --- | --- | --- |
| threshold | adaptive_b31_o0_open1_close1_min16 | 9 | 0.018 | 0.018 |
| threshold | adaptive_b51_o0_open1_close1_min16 | 9 | 0.018 | 0.022 |
| threshold | otsu_open0_close1_min16 | 9 | 0.011 | 0.012 |
| threshold | otsu_open1_close1_min16 | 9 | 0.013 | 0.014 |
| watershed | watershed_s1_d5_min16 | 9 | 0.037 | 0.046 |
| watershed | watershed_s1_d9_min16 | 9 | 0.034 | 0.037 |
| watershed | watershed_s2_d5_min16 | 9 | 0.034 | 0.036 |
| watershed | watershed_s2_d9_min16 | 9 | 0.032 | 0.033 |

## Visual outputs and failure cases

Nine selected-method panels are `figures/comparison_*.png`; material panels are `figures/material_*.png`. All candidate labels and boundary maps are in `masks/` and `boundaries/`; overlays are in `overlays/`.
`figures/failure_case_panels.png` selects the highest selected adaptive candidate-count and highest selected watershed border-fraction examples by table values, not by subjective appearance. Summary plots are `region_count_comparison.png`, `region_area_distributions.png`, `boundary_length_comparison.png`, and `parameter_sensitivity.png`.

## Scientific interpretation and limitations

Adaptive thresholding can partition local contrast more densely than global Otsu; watershed labels are sensitive to smoothing and marker separation. Neither observation validates a boundary physically. No annotations, crystallographic reference, calibrated pixel size, registration, or non-Z-Height channel was used. Pixel quantities remain pixels or pixel-squared only, and three undocumented positions per material do not support statistical material or condition claims.

## Recommended next step

Review the parameter-sensitivity/failure panels and candidate overlays with Professor Yunseok Kim or the data provider. Obtain scan metadata plus an independent structural or expert boundary reference before selecting a candidate baseline or attempting any fusion, registration, or learning.

## Unresolved questions for Professor Yunseok Kim

- What are the scan size, pixel calibration, orientation, and flattening procedure for each Z Height TIFF?
- Are correlated SEM/TEM/EBSD/4D-STEM maps or expert boundary annotations available for these fields of view?
- Which visible morphology features correspond to verified grains versus terraces, defects, or other contrast?
