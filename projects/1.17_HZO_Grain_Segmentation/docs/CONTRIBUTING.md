# Contributing to Project 1.17

## Workflow

1. Work on the `development` branch unless the team agrees otherwise.
2. Preserve raw TIFFs and completed outputs; do not overwrite them in place.
3. Record each new experiment's inputs, configuration, random seed (if any),
   outputs, and limitations.
4. Run the relevant tests, then the complete test suite before proposing a
   change.
5. Update the experiment index and report whenever a new analysis is completed.

## Scientific reporting rules

- Call segmentation output a candidate morphology region/boundary unless an
  independent reference supports a stronger term.
- Keep measurements in pixels or pixels² until calibration is documented.
- Do not report cross-method agreement as accuracy.
- Do not infer registration, channel correspondence, or physical meaning from
  equal array shapes.
- The repository-level `[ Channel Information ].txt` legend identifies Aux4
  as SDM amplitude and Aux5 as SDM phase. Do not infer acquisition settings,
  calibration, units, channel registration, or physical boundary meaning from
  those labels alone. Do not label Positions 1–3 as processing conditions
  unless supporting sample metadata is recorded.
- Do not claim AFM error/deflection analysis until the relevant source data is
  identified and analysed.
- Record literature source/provenance; do not invent citations or metadata.

## Data and publication rules

Do not add raw microscopy data, derived imagery, access credentials, private
correspondence, or restricted research material to a public commit without
written authorization. Review the
[publication-safety audit](PUBLICATION_SAFETY_AUDIT.md) before staging files.

## Review checklist

- [ ] Inputs and parameters are documented.
- [ ] Existing reports and completed outputs are preserved.
- [ ] Tests pass.
- [ ] Claims match available validation evidence.
- [ ] Publication classification has been checked.
