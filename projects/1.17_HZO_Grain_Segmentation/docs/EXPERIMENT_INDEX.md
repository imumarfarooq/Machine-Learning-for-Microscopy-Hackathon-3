# Experiment index

[Extended analysis and reproduction instructions](../extended/README.md) cover the
27-image transfer, paired spacing control, external benchmarks and exploratory
adaptive pilot. The original joint and weak-boundary checks remain limited to
HZO Position 2. Candidate regions have no independent grain validation.

This index links completed records without relabeling candidate morphology as
physical grain segmentation.

Notebook paths below refer to output-cleared publication copies. All paths
under `results/` describe local experiment outputs and are intentionally not
included in this branch.

| Activity | Status | Configuration / notebook | Main outputs | Report |
| --- | --- | --- | --- | --- |
| Dataset exploration | Completed | `notebooks/publication/01_dataset_exploration.ipynb`, `configs/config.yaml` | Local-only: `results/dataset_inventory.csv`, `results/image_quality_report.csv`, `results/figures/` | [Results summary](../reports/results_summary.md) |
| Preprocessing and quality assessment | Completed | `notebooks/publication/02_image_preprocessing.ipynb`, `configs/config.yaml` | Local-only: `results/quality_assessment/`, `results/processed_images/` | [Phase 2 preprocessing](../reports/phase2_preprocessing_report.md) |
| Channel correspondence analysis | Completed | `notebooks/publication/03_channel_analysis.ipynb` | Local-only: `results/channel_analysis/`, correlation figures | [Phase 2 channel analysis](../reports/phase2_channel_analysis.md) |
| Literature and methodology | Completed | Valency MCP retrieval log | `reports/literature_review.md` | [Valency log](../reports/valency_research_log.md), [Kim review](../reports/professor_yunseok_kim_research_review.md) |
| One-image baseline validation | Completed | `configs/phase3b_baseline_config.yaml` | HZO Position 2 candidate maps/overlays and diagnostics | [Checkpoint 3 report](../reports/phase3b_checkpoint3_validation.md) |
| Nine-image baseline diagnostics | Completed | `configs/phase3b_baseline_config.yaml` | `results/phase3b_baselines/{masks,boundaries,overlays,figures,tables,manifests}/` | [Phase 3B.1 report](../reports/phase3b_baseline_report.md) |
| HZO Position 2 Windows control | Completed | Phase 3B.1 grid, default Z Height | Local Windows workspace `outputs/phase3b_hzo_position2_windows/` | Local `outputs/phase3b_windows_report.md` |
| HZO Position 2 independent SDM pilot | Completed | Phase 3B.1 grid, `--channel Aux4` and `--channel Aux5` in separate runs | Local Windows workspace `outputs/phase3b_hzo_position2_aux4/` and `outputs/phase3b_hzo_position2_aux5/` | [Pilot results](PROJECT_STATUS.md#independent-sdm-pilot-on-hzo-position-2) |
| HZO Position 2 joint SDM pilot | Exploratory run completed | `python -m src.segmentation.joint_experiment` with the original Phase 3B.1 grid and two independent run directories | Local Windows workspace `outputs/hzo_position2_aux4_aux5_joint/` | Local `report.md` and [project status](PROJECT_STATUS.md#joint-sdm-pilot-on-hzo-position-2) |
| HZO Position 2 full-field boundary pilot | Technical pilot completed | `python -m src.segmentation.boundary_pilot` with three archived single-channel runs | Local Windows workspace `outputs/hzo_position2_boundary_pilot/` | [Methods and reproducibility](BOUNDARY_PILOT.md), local `report_ru.md` |
| HZO Position 2 marker refinement | Limited pilot completed | `python -m src.segmentation.marker_pilot` with legacy full-field and three single-channel runs | Local Windows workspace `outputs/hzo_position2_marker_refinement/` | [Settings and run instructions](MARKER_PILOT.md), local `report_ru.md` |
| HZO Position 2 experimental package | Extracted package verified against its checksum inventory; no separate ZIP binary was present | Preserved source tree `HZO_Experimental_Results/`; local copy `results/HZO_Experimental_Results/` | [Consolidated closeout](../reports/hzo_experimental_results_closeout.md) |

## Pending challenge work

| Activity | Status | Prerequisite |
| --- | --- | --- |
| SDM registration and interpretation | Pending | Confirm acquisition settings, field correspondence and calibration across nine groups |
| AFM error/deflection analysis | Not started | Identify the corresponding source data |
| Registered multichannel segmentation | Pending | Confirm metadata and evaluate registration against independent landmarks |
| Systematic channel-effectiveness comparison | Pending | Current diagnostics are exploratory only; a controlled comparison requires an external boundary reference |
| Grain-size comparison | Partial | Candidate pixel areas exist; physical grain sizes require validated labels and calibration |
| Processing-condition comparison | Blocked | Position meanings and processing-condition metadata are unconfirmed |

## Phase 3B.1 output guide

| Location | Contents |
| --- | --- |
| `manifests/input_provenance.json` | Original-source input provenance and embedded run configuration |
| `manifests/experiment_summary.json` | Machine-readable scope, input/output counts, configuration IDs, and table list |
| `masks/` | 72 candidate label TIFFs (8 configurations × 9 images) |
| `boundaries/` | 72 binary candidate-boundary TIFFs |
| `overlays/` | 27 selected-method candidate-boundary overlays |
| `figures/` | Per-image, material, sensitivity, distribution, and failure-case figures |
| `tables/segmentation_diagnostics.csv` | Per-configuration candidate-region diagnostics and runtime |
| `tables/region_areas_pixels.csv` | Candidate region areas in pixels² |
| `tables/selected_method_agreement.csv` | Candidate-method agreement, explicitly not accuracy |
| `tables/topography_robustness_audit.csv` | Raw-topography sensitivity diagnostics |

The independent SDM runs each contain eight label maps, eight boundary maps
and three designated-method overlays. Their `tables/intensity_robustness_audit.csv`
records sensitivity to stored channel intensities.

Generated images and data-derived outputs require separate publication approval;
see [Publication safety audit](PUBLICATION_SAFETY_AUDIT.md).

The local HZO Position 2 package preserves the single-channel controls, joint
SDM pilot, full-field boundary pilot, marker-refinement pilot, configurations,
and original run records. It excludes original acquisition TIFFs. The extracted
source and its separate results copy are local-only; the package's candidate
masks are not expert reference masks.
