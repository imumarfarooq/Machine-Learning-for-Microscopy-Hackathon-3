# Project status — Project 1.17

[Extended analysis and reproduction instructions](../extended/README.md) cover the
27-image transfer, paired spacing control, external benchmarks and exploratory
adaptive pilot. The original joint and weak-boundary checks remain limited to
HZO Position 2. Candidate regions have no independent grain validation.

## Original review package and subsequent transfer

**Publication scope:** The review package includes code, tests, configs,
documentation, reports, and output-cleared notebook copies. It excludes all
files under `results/` and adds no copies of the 36 original TIFFs. The
repository's existing public history already tracks those TIFFs; no history is
rewritten. Paths to result files below refer to local outputs not included in
this branch. See the [publication inventory](PUBLICATION_INVENTORY.csv).

| Phase | Status | Evidence / deliverable |
| --- | --- | --- |
| Phase 1: Dataset exploration | **COMPLETED** | [Results summary](../reports/results_summary.md), inventory and quality outputs in `../results/` |
| Phase 2: Preprocessing and channel analysis | **COMPLETED** | [Preprocessing report](../reports/phase2_preprocessing_report.md), [channel analysis](../reports/phase2_channel_analysis.md) |
| Phase 3A: Literature research and methodology | **COMPLETED** | [Literature review](../reports/literature_review.md), [Valency log](../reports/valency_research_log.md), [recommendations](../reports/phase3_methodology_recommendations.md) |
| Phase 3B.1: Baseline implementation and nine-image experiment | **COMPLETED** | Z Height-only candidate diagnostics; [baseline report](../reports/phase3b_baseline_report.md), `../results/phase3b_baselines/` |
| Physical grain-boundary validation | **INCOMPLETE** | No expert masks, independent structural reference, or physical pixel calibration |
| Phase 3B.2: Refinement methodology | **DEFERRED** | Revisit after baseline failure-case review and obtaining validation evidence |
| Independent SDM amplitude/phase segmentation | **PILOT COMPLETED** | Separate Aux4 and Aux5 runs for HZO Position 2 with the unchanged eight-setting grid |
| AFM error/deflection analysis | **NOT STARTED** | Corresponding source data has not been identified |
| Joint SDM segmentation | **EXPLORATORY RUN COMPLETED** | Three variants on the stored HZO Position 2 grids. Registered integration remains pending. |
| Full-field boundary segmentation | **TECHNICAL PILOT COMPLETED** | HZO Position 2, three channels independently. High candidate fragmentation. The nine-field transfer reported by the PR author used the single-scale control and refined markers; its outputs are not in the repository and were not verified locally. |
| Full-field marker refinement | **LIMITED PILOT COMPLETED; NINE-FIELD REFINED TRANSFER REPORTED BY PR AUTHOR, NOT VERIFIED LOCALLY** | [HZO Position 2 spacing and weak-boundary diagnostics](MARKER_PILOT.md). The nine-field refined transfer outputs are not in the repository. The joint and weak-boundary checks remain limited to HZO Position 2. Physical accuracy remains unverified. |
| HZO Position 2 experimental package | **LOCAL, HASH-VERIFIED** | Extracted archive copy is in ignored `../results/HZO_Experimental_Results/`; original acquisition TIFFs are absent. See [closeout report](../reports/hzo_experimental_results_closeout.md). |
| Channel-effectiveness comparison | **PENDING** | Exploratory channel similarity exists; controlled boundary-effectiveness testing is pending |
| Candidate region-size analysis | **PARTIAL** | Pixel areas and equivalent diameters are available for three channels on nine fields. Physical calibration remains unverified. |
| Material comparison | **PENDING** | Existing material-wise values are candidate diagnostics, not validated grain-size comparisons |
| Processing-condition comparison | **BLOCKED** | Position 1–3 meanings and processing metadata are unconfirmed |
| Deep learning | **NOT STARTED** | Requires suitable annotations and independent validation |
| Independent structural validation | **REQUIRES EXTERNAL DATA** | Expert masks or correlated structural reference required |

## Completed evidence

### Dataset and preprocessing

- 36 readable, single-page 256 × 256 `uint8` TIFFs were inventoried: HZO,
  HfO₂, and ZrO₂ at three positions, with four channels per position.
- No unreadable input, expected-channel omission, duplicate channel, or
  dimension mismatch was found in the supplied dataset.
- All preprocessing is recorded as exploratory and does not alter raw TIFFs.
- The HZO Position 1 KPFM `044` / other-channel `043` pairing discrepancy is
  unresolved and remains relevant to any future multimodal work.
- The repository-level `[ Channel Information ].txt` legend identifies Aux4
  as SDM amplitude and Aux5 as SDM phase. Their acquisition settings,
  calibration, units, and channel registration are not established by that
  label mapping. AFM error/deflection data has not been identified in the
  supplied dataset.

### Literature and methodology

- Phase 3A used a Valency MCP-recorded workflow. The reviewed set contains 19
  deduplicated inspected records; the Kim review does not claim an
  identity-resolved or complete Professor Kim bibliography.
- The resulting methodology explicitly treats Z Height segmentation as a
  morphology-proxy diagnostic and prohibits unvalidated grain/domain/interphase
  claims, fusion, registration, or learning at this stage.

### Nine-image Phase 3B.1 diagnostic experiment

- Nine original flattened Z Height source TIFFs were processed with eight
  predeclared configurations each: 72 candidate-label outputs and 72 boundary
  maps.
- The run produced 27 overlays, nine per-image comparison panels, three
  material panels, parameter-sensitivity tables, cross-method agreement, and a
  raw-topography robustness audit.
- Selected Otsu, adaptive, and watershed diagnostics respectively produced
  47–68, 100–127, and 99–123 candidate regions per image. These are not
  physical grain counts.
- Candidate-method mask IoU was 0.648–0.931. This measures algorithm agreement,
  not segmentation accuracy.
- At Phase 3B.1 closeout, 21 tests passed. After PR #1, the merged project
  suite contains 49 tests; the current local run passed all 49 with no failures
  or skips. It emitted 11 deprecation warnings from scikit-image 0.26
  gray-reconstruction code under NumPy 2.5.5 (deprecated ndarray shape
  mutation).

The nine-image experiment establishes the Z Height candidate-morphology
baseline. Physical validation and controlled channel-effectiveness testing
remain pending.

### Independent SDM pilot on HZO Position 2

The local Windows follow-up reproduced the Z Height masks and boundaries for
HZO Position 2, then ran the same eight Phase 3B.1 configurations separately
on the original Aux4 and Aux5 TIFFs. The manifests identify the source
channel and configuration. See the [experiment index](EXPERIMENT_INDEX.md)
for the local run locations.

| Selected configuration | Aux4 candidate regions | Aux5 candidate regions | Cross-channel boundary IoU |
| --- | ---: | ---: | ---: |
| `otsu_open1_close1_min16` | 66 | 152 | 0.086 |
| `adaptive_b31_o0_open1_close1_min16` | 144 | 240 | 0.103 |
| `watershed_s1_d9_min16` | 115 | 151 | 0.108 |

Across all eight settings, candidate foreground IoU was 0.309–0.529 and
candidate boundary IoU was 0.072–0.123 in the stored pixel coordinates.
Registration and correspondence still need independent confirmation before
interpreting spatial differences. The observed counts describe algorithm
outputs on a single position.

### Joint SDM pilot on HZO Position 2

The gradient correlation peaked at zero shift. Absolute rank correlation
peaked at an Aux5 shift of (+6, +3) pixels, with inconsistent quadrant
maxima. No shift was applied to the nominal segmentation. The exploratory
pilot retains the stored coordinate grids and reports the effect of small
Aux5 translations separately.

Mask intersection, equal-weight edge watershed, and Aux4-weighted edge
watershed produced 206, 148, and 150 nominal candidate regions, respectively.
The two watershed variants had boundary IoU 0.951 with each other. Relative
to the nominal maps, preprocessing perturbations yielded boundary IoU
0.174–0.954 across the three variants, and shifts of 1–2 pixels yielded
0.228–0.489. These diagnostics measure output sensitivity on one field.

The local workspace run `outputs/hzo_position2_aux4_aux5_joint/` contains
the Russian report, manifest, TIFF masks and boundary maps, figures, and
tables. It includes comparisons against all eight previous configurations
for each individual channel. See the [experiment index](EXPERIMENT_INDEX.md).

### Archived HZO Position 2 experimental package

The extracted package contains 251 files: 144 TIFF result maps, 42 PNGs,
41 CSVs, 12 JSONs, eight Markdown files, two YAMLs, one TXT, and one LOG.
Its 250-entry checksum inventory verifies every listed file. A separate copy
is preserved in ignored `../results/HZO_Experimental_Results/`; the extracted
source remains untouched. No separate ZIP binary was present, so ZIP-container
integrity could not be checked. The package excludes the three original
acquisition TIFFs; manifests retain their source names and hashes and point
to absent `external_inputs/` paths.

Single-channel controls use the eight Phase 3B.1 Otsu, adaptive, and
marker-controlled watershed settings on each channel independently. For the
selected settings, candidate-region counts are 51/125/99 for Z Height,
66/144/115 for Aux4, and 152/240/151 for Aux5 (Otsu/adaptive/watershed).
These counts are algorithm outputs, not physical grain counts.

The full-field pilot reports 901 regions for both watershed variants on
Z Height, 2,113 on Aux4, and 2,242 on Aux5, with complete coverage by
construction. Its boundary-frequency maps reflect a small, correlated
parameter ensemble; they are not probabilities of physical boundaries.
Marker refinement reduces counts to 459, 658, and 658, respectively, but
there is no independent reference to establish improved quality. The weak
pairwise merge accepted zero pairs across 21 runs.

The joint pilot's rank-correlation peak at (+6,+3) pixels conflicts with the
gradient-correlation peak at zero shift and inconsistent quadrant maxima.
No shift was used for nominal results. The package demonstrates no validated
improvement from channel fusion; channels remain separate pending verified
correspondence and calibration. The [consolidated closeout](../reports/hzo_experimental_results_closeout.md)
records methods, parameters, negative results, provenance, and limitations.

### Next milestone: one-field validation feasibility

The local `data/` hierarchy contains no files. The supplied acquisition tree
contains 36 TIFFs and no separate files with other extensions. File inventory
and [methodology](RESEARCH_METHODOLOGY.md) leave a matched expert or structural
reference unconfirmed. The repository README documents dataset provenance.
Ask the organizers to confirm any official scoring rubric before selecting
project evaluation metrics.

- Request the HZO Position 2 acquisition IDs; confirm that Z Height, Aux4,
  Aux5, and the proposed reference cover the same field of view. Obtain the
  scan size or pixel spacing, orientation, and any transforms.
- Obtain expert boundary annotations or a correlated structural map for that
  field. Record who produced it, which boundaries it represents, and how
  uncertain or out-of-frame regions are marked.
- Record registration residuals and decide the boundary-matching tolerance
  before looking at method scores. Keep the existing baseline grid fixed.
  Use the single field to test whether the reference and evaluation protocol
  are usable. Generalization and processing-condition comparisons require
  independently sampled fields and confirmed metadata.

## Prioritized remaining roadmap

1. Resolve missing inputs and metadata: identify AFM error/deflection data;
   obtain scan size, pixel calibration, units, acquisition settings,
   orientation/channel-pairing information, and the meanings of Positions 1–3.
2. Obtain expert-annotated masks or a correlated structural reference and
   review Phase 3B.1 parameter sensitivity/failure cases with the data provider.
3. Review the HZO Position 2 SDM pilot with the data provider and record
   ambiguous image features for the reference review.
4. Compare channel effectiveness with a controlled, predeclared test against
   an independent boundary reference.
5. Evaluate multimodal segmentation/fusion only after field-of-view
   correspondence and registration have been independently assessed.
6. Review candidate-area and equivalent-diameter distributions; report
   physical grain sizes only after calibration and physical validation.
7. Compare HZO, HfO₂, and ZrO₂, then processing conditions, only with validated
   measurements, confirmed position/sample metadata, and suitable replication.
8. Complete scientific validation and report algorithm agreement separately
   from accuracy. Keep deep learning deferred unless annotation and validation
   requirements can be met.

## Scientific limitations to preserve

- No expert ground-truth masks or physical pixel calibration are confirmed.
- Candidate regions are not verified physical grains; cross-method IoU is
  algorithm agreement, not accuracy.
- No AFM error/deflection input has been identified.
- Positions 1–3 have no confirmed processing-condition interpretation.
- Multichannel integration and controlled channel-effectiveness comparison
  remain pending.
