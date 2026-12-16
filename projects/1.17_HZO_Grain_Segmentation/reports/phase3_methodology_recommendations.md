# Phase 3A methodology recommendations

## Recommendation

This report records the methodology recommendation made before Phase 3B.1.
The recommended **Z Height-only morphology-proxy baseline has since been
implemented and run on nine images**; see the [Phase 3B.1 baseline
report](phase3b_baseline_report.md). Do not call its outputs grain-boundary
truth, phase maps, ferroelectric domain maps, or validated segmentations.
Scientific validation of physical grain boundaries remains incomplete.

AFM grain methods support transparent threshold/watershed experiments but warn
of topology changes and oversegmentation [P4--P6](literature_review.md#external-problem-centred-records). HfO2 evidence separately shows that domain
and interphase walls can occur within a grain [P1](literature_review.md#external-problem-centred-records).

## Constraints carried forward

- 36 single-page 256 x 256 TIFFs: HZO, HfO2, ZrO2; three positions; Z Height,
  Aux4, Aux5, KPFM Potential.
- The supplied repository-level `[ Channel Information ].txt` legend identifies
  Aux4 as SDM amplitude and Aux5 as SDM phase. Acquisition settings,
  calibration, units, phase convention, and channel registration remain
  unconfirmed.
- Z Height has the most raw contrast/variation. Aux4--Aux5 has highest mean
  raw Pearson correlation (about 0.243); that does not prove complementarity.
- Phase correlation is unreliable (error 1.0), so same shape does not mean
  registration. HZO Position 1 KPFM `044` versus other-channel `043` is an
  unresolved pairing issue.
- No pixel calibration and no expert masks: retain pixel units and make no
  accuracy/physical-size claim.

## Completed Phase 3B.1 baseline

The nine-image baseline tested marker-controlled gradient/watershed,
Otsu, and adaptive thresholding on original flattened Z Height TIFFs using a
predeclared parameter grid. It records candidate labels, border contact,
pixel-area and boundary-length diagnostics, method agreement, and a
raw-topography sensitivity audit. The audit is not persistent homology, and
none of these diagnostics validates physical grains.

Defer deep learning: 36 images and no independent masks cannot support a valid
train/test evaluation. The hafnia DNN study used a different preparation and
imaging workflow [P3](literature_review.md#external-problem-centred-records).

## Do not fuse yet

Do not form a four-channel feature stack, register by Phase 2 shifts, or use
Aux4/Aux5/KPFM intensity to declare a grain/domain boundary. Fusion requires:

1. confirmed same field of view, orientation, time, and scan direction;
2. SDM/KPFM mode, units, bias/frequency, probe, and processing metadata;
3. independently evaluated registration with landmarks/features and residual
   errors; and
4. a predeclared test showing a registered auxiliary channel improves an
   externally checked outcome over Z Height alone.

## Evaluation without masks

Report diagnostics only: parameter-sweep stability, cross-method agreement,
instance-count/area-distribution changes, boundary-length-in-pixels, and visual
failure panels (tiny regions, border regions, obvious over-splitting). No
reference-free criterion is segmentation accuracy. If reference masks arrive,
freeze image-level splits before tuning and use annotations/independent
structural measurements for boundary/instance metrics.

## Remaining work, in priority order

1. Resolve missing acquisition metadata, calibration/units, scan correspondence,
   and the meanings of Positions 1--3; identify the missing AFM error/deflection
   input if available.
2. Obtain expert masks or an appropriate structural reference and review the
   existing baseline failure cases before refining a method.
3. Segment Aux4 (SDM amplitude) and Aux5 (SDM phase) independently using
   recorded settings; compare channel effectiveness against the external
   reference.
4. Evaluate registration and multichannel methods only after field-of-view
   correspondence is established.
5. Report physical grain-size and material/processing-condition comparisons
   only after ground-truth/structural validation, calibration, and sample
   metadata are available.
6. Keep deep learning deferred unless adequate annotations and independent
   validation become available.

## Questions for the data provider

- What are the Aux4/Aux5 acquisition settings, frequency, units, calibration,
  phase convention, filtering, and sign?
- Which KPFM mode/reference/environment produced KPFM Potential, and was
  topographic cross-talk controlled?
- Are all four channels co-located/co-temporal/identically oriented? Is HZO P1
  KPFM `044` a different acquisition?
- What are pixel size, scan size, and orientation?
- Are expert masks or correlated SEM/TEM/EBSD/4D-STEM/acquisition logs available?
