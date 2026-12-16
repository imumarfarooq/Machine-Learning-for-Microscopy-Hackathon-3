# Experiment index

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

## Pending challenge work

| Activity | Status | Prerequisite |
| --- | --- | --- |
| Independent SDM amplitude/phase segmentation | Not started | Aux4/Aux5 labels are confirmed by the supplied channel legend; segmentation is pending, with acquisition settings/calibration still needed for interpretation |
| AFM error/deflection analysis | Not started | Identify the corresponding source data |
| Multichannel segmentation/fusion | Not started | Confirm correspondence/metadata and evaluate registration |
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

Generated images and data-derived outputs require separate publication approval;
see [Publication safety audit](PUBLICATION_SAFETY_AUDIT.md).
