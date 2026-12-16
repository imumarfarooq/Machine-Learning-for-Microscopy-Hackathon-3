# Project status — Project 1.17

## Current state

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
| Independent SDM amplitude/phase segmentation | **NOT STARTED** | Aux4/Aux5 labels are confirmed by the supplied channel legend; segmentation and acquisition-specific interpretation remain pending |
| AFM error/deflection analysis | **NOT STARTED** | Corresponding source data has not been identified |
| Multimodal integration | **NOT STARTED** | Requires metadata, correspondence confirmation, and registration evaluation |
| Channel-effectiveness comparison | **PENDING** | Exploratory channel similarity exists; controlled boundary-effectiveness testing is pending |
| Candidate region-size analysis | **PARTIAL** | Pixel-area diagnostics exist; equivalent diameters and calibrated physical sizes are not established |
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
- The complete test suite passed: 21 tests.

The nine-image experiment is complete, but its output remains a Z Height-only
candidate-morphology baseline. It does not validate physical grain boundaries.
No independent segmentation has been run on Aux4 or Aux5, and no multichannel
segmentation or controlled channel-effectiveness comparison has been completed.

## Prioritized remaining roadmap

1. Resolve missing inputs and metadata: identify AFM error/deflection data;
   obtain scan size, pixel calibration, units, acquisition settings,
   orientation/channel-pairing information, and the meanings of Positions 1–3.
2. Obtain expert-annotated masks or a correlated structural reference and
   review Phase 3B.1 parameter sensitivity/failure cases with the data provider.
3. Run independent, recorded segmentation on SDM amplitude (Aux4) and phase
   (Aux5), retaining candidate-only interpretation until reference validation.
4. Compare channel effectiveness with a controlled, predeclared test against
   an independent boundary reference.
5. Evaluate multimodal segmentation/fusion only after field-of-view
   correspondence and registration have been independently assessed.
6. Calculate candidate-area and equivalent-diameter distributions; report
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
