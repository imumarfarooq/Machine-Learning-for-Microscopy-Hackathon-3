# Research methodology and interpretation boundary

## Governing principle

This project distinguishes algorithmic image partitioning from a physical
microstructural interpretation. A candidate region is an image-processing
output, not a verified crystallographic grain. In particular, grain, domain,
and interphase boundaries must not be conflated.

## Data handling

- Raw TIFFs are read-only source inputs.
- Rendering percentile limits affect display only, not stored raw values.
- All dimensions, areas, and boundary lengths are reported in pixels or pixels²
  unless validated physical calibration is provided.
- Phase 2 generated recorded exploratory outputs; Phase 3B.1 used original
  flattened Z Height TIFFs rather than Phase 2 derived images.

## Completed method sequence

1. **Phase 1:** inventory and TIFF metadata/statistics, channel completeness,
   quality screening, and display-only figures.
2. **Phase 2:** explicit normalization/denoising examples, quality indicators,
   and cross-channel diagnostics without registration.
3. **Phase 3A:** Valency-traceable evidence review and a constrained baseline
   methodology.
4. **Phase 3B.1:** Otsu, adaptive thresholding, and marker-controlled gradient
   watershed with a predeclared grid, provenance, candidate statistics,
   sensitivity, agreement, failure figures, and raw-topography audit.

Phase 3B.1 is a completed **Z Height-only, nine-image candidate-morphology
experiment**. It is not scientific validation of physical grain boundaries.
Independent SDM-channel segmentation, multichannel segmentation, and controlled
channel-effectiveness comparison remain pending.

## Phase 3B.1 interpretation

The baseline methods were applied only to nine original flattened Z Height
images. Otsu can merge nearby bright morphology under a global threshold;
adaptive thresholding can fragment local contrast; watershed is sensitive to
smoothing and marker separation and can retain border-touching candidates.
These are method-behaviour observations, not accuracy measurements.

The topography audit uses upper-excursion component and local-maximum
sensitivity summaries because persistent-homology dependencies were not
available. It is a robustness diagnostic, not a segmentation reference.

## Validation prerequisites

No method can be called physically accurate until there are suitably aligned
expert annotations or independent structural evidence. Any later validation
should freeze image-level splits before tuning and use an external reference for
boundary/instance measurements.

## Deferred work

The HZO Position 2 follow-up tests mask intersection and two edge-driven
watersheds on the stored Aux4/Aux5 grids. Its translation scores did not
establish a common registration. The results are exploratory segmentation
and perturbation diagnostics on exported codes. Complex amplitude/phase
combination requires a confirmed common harmonic, amplitude transfer
function, phase units, wrapping period, phase reference, and registered
fields of view. See [joint pilot status](PROJECT_STATUS.md#joint-sdm-pilot-on-hzo-position-2).

The repository-level `[ Channel Information ].txt` legend identifies Aux4 as
SDM amplitude and Aux5 as SDM phase. These channel labels are confirmed; their
acquisition settings, calibration, units, phase convention, and exact
field-of-view correspondence/registration are not. The independent single-channel
pilot covers HZO Position 2 and is recorded in [project status](PROJECT_STATUS.md#independent-sdm-pilot-on-hzo-position-2).
AFM error/deflection data has not been identified for analysis. KPFM Potential is an additional exploratory
channel, not an explicit core challenge input.

No channel may be fused solely because images have equal pixel dimensions.
Multimodal work requires confirmed field-of-view, timing, orientation,
mode/units, processing metadata, and evaluated registration. Positions 1–3
cannot be treated as processing conditions until their meaning is confirmed.
No expert ground-truth masks or physical pixel calibration are available;
candidate regions are not verified physical grains, and cross-method IoU is
algorithm agreement rather than accuracy. Deep learning requires sufficient
annotations and an independent validation strategy.

See the [Phase 3A recommendations](../reports/phase3_methodology_recommendations.md)
and [Phase 3B.1 baseline report](../reports/phase3b_baseline_report.md) for
the full evidence and recorded parameters.
