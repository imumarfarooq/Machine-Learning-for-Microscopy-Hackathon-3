# Project 1.17 — HfO₂-Based Thin-Film Candidate Morphology Segmentation

[Extended analysis and reproduction instructions](extended/README.md) cover the
27-image transfer, paired spacing control, external benchmarks and exploratory
adaptive pilot. The original joint and weak-boundary checks remain limited to
HZO Position 2. Candidate regions have no independent grain validation.

**Machine Learning for Microscopy Hackathon 3 · Project 1.17**

This active research project develops a reproducible, deliberately cautious
image-analysis workflow for scanning dielectric microscopy (SDM)-associated
TIFF data from HZO, HfO₂, and ZrO₂ thin films. The project is maintained for
the Yunseok Kim Group / Sungkyunkwan University hackathon context described in
the [repository README](../../README.md). No additional credentials,
affiliations, or experimental details are inferred here.

> **Scientific boundary:** a detected region or boundary is a *candidate
> morphological feature* in an image. It is not, by itself, a verified
> physical grain, grain boundary, ferroelectric domain, or interphase boundary.

## At a glance

| Item | Current scope |
| --- | --- |
| Materials | HZO, HfO₂, ZrO₂ |
| Acquisitions | 3 positions/material; 9 material-position groups |
| Channels/group | Z Height, Aux4 (SDM amplitude), Aux5 (SDM phase), KPFM Potential |
| Source images | 36 single-page `uint8` TIFFs, each 256 × 256 pixels |
| Phase 3B.1 input | Nine original flattened Z Height TIFFs |
| Local SDM follow-up | Separate Aux4 and Aux5 runs for HZO Position 2 using the Phase 3B.1 grid |
| Joint SDM pilot | Three candidate methods on the stored Aux4/Aux5 grid for HZO Position 2, with registration and preprocessing sensitivity checks |
| Current result | Reproducible candidate-morphology diagnostics, not validated segmentation |

## Research objective

The objective is to build a transparent workflow for finding and comparing
candidate morphological structures in SDM microscopy images while retaining a
clear separation between four different claims:

1. **Morphological feature detection** finds intensity/topographic patterns.
2. **Candidate segmentation** partitions image pixels by an algorithm and its
   recorded parameters.
3. **Physical grain identification** would require evidence that an image
   region corresponds to a crystallographic grain.
4. **Independent structural validation** requires expert annotations or an
   appropriate reference measurement (for example, a correlated structural
   modality) before physical boundary or accuracy claims can be made.

This distinction is particularly important for HfO₂-based films: domain and
interphase boundaries can occur within a grain. The literature review and
methodology therefore use Z Height as a morphology-proxy baseline only.

## Original challenge objectives

The challenge asks the team to identify grains using AFM topography, AFM
error/deflection, SDM amplitude, and SDM phase; develop and compare
segmentation methods; assess channel effectiveness for boundary identification;
and compare grain-size distributions across HZO, HfO₂, ZrO₂, and processing
conditions where metadata permit.

The nine-image Phase 3B.1 experiment covers Z Height. The local follow-up
applies the same grid independently to Aux4 and Aux5 for HZO Position 2.
Controlled channel-effectiveness testing requires an independent boundary
reference. AFM error/deflection data, physical pixel calibration, and
confirmed processing-condition meanings for Positions 1–3 remain open.

## Dataset

The supplied dataset has nine material-position combinations (three positions
for each of HZO, HfO₂, and ZrO₂), with four TIFF channels per position.

| Channel | Description |
| --- | --- |
| Z Height | Flattened topography |
| Aux4 | SDM amplitude, as identified in the repository-level `[ Channel Information ].txt` legend |
| Aux5 | SDM phase, as identified in the repository-level `[ Channel Information ].txt` legend |
| KPFM Potential | Additional exploratory surface-potential channel; not an explicit core challenge channel |

All observed inputs are 256 × 256, single-page, unsigned 8-bit TIFFs. The
existing inventory reported no unreadable inputs, missing channels, duplicate
channels, or dimension mismatches. It did identify an unresolved correspondence
question: HZO Position 1 KPFM has suffix `044`, while the other three channel
files have suffix `043`; the KPFM file also has a later TIFF timestamp.

The supplied channel legend confirms the Aux4/Aux5 labels, but physical pixel
calibration, scan dimensions, acquisition settings, units, orientation, exact
scan pairing, and registration have not been confirmed. Encoded intensity is
therefore not treated as calibrated physical height, electrical response, or
potential. The physical or processing meaning of Positions 1–3 is also
unconfirmed. AFM error/deflection data, an explicit challenge input, has not
been identified in the supplied files.

A local metadata scan found email-like values in custom TIFF tags in all 36
original images. The values are intentionally not reproduced here; the data
provider must confirm whether these fields may be shared or should be removed
from publication copies.

## Research progress

| Phase | Status | Main deliverable |
| --- | --- | --- |
| Phase 1 — Dataset exploration | **COMPLETED** | Inventory, quality checks, channel identification, display-only visualizations |
| Phase 2 — Preprocessing and channel analysis | **COMPLETED** | Recorded preprocessing examples, quality tables, channel correspondence diagnostics |
| Phase 3A — Literature research | **COMPLETED** | Valency-traceable literature review and methodology recommendations |
| Phase 3B.1 — Segmentation baselines | **COMPLETED** | Nine-image Z Height-only candidate-segmentation diagnostic experiment |
| Phase 3B.1 scientific validation | **INCOMPLETE** | Candidate regions are not verified physical grains; no expert masks or independent structural reference |
| Phase 3B.2 | **DEFERRED** | Revisit after reviewing baseline failure cases and obtaining defensible validation evidence |
| SDM amplitude/phase segmentation | **PILOT COMPLETED** | Separate Aux4 and Aux5 runs on HZO Position 2. See [project status](docs/PROJECT_STATUS.md#independent-sdm-pilot-on-hzo-position-2). |
| AFM error/deflection analysis | **NOT STARTED** | Corresponding source data has not been identified |
| Joint SDM pilot | **EXPLORATORY RUN COMPLETED** | Three methods on HZO Position 2. Registered integration requires independent spatial correspondence. |
| Full-field boundary and marker pilots | **PILOT COMPLETED; NINE-FIELD TRANSFER REPORTED BY PR AUTHOR, NOT VERIFIED LOCALLY** | The nine-field refined transfer outputs are not in the repository and were not verified locally. The joint and weak-boundary checks remain limited to HZO Position 2. Archived diagnostics on HZO Position 2; candidate counts and stability are not physical validation. Independent Z Height, Aux4, and Aux5 diagnostics on HZO Position 2 and the nine-field transfer. See the [boundary pilot](docs/BOUNDARY_PILOT.md), [marker refinement](docs/MARKER_PILOT.md) and [extended analysis](extended/README.md). |
| HZO Position 2 experimental package | **LOCAL, HASH-VERIFIED** | 251-file extracted package, separately copied to ignored `results/HZO_Experimental_Results/`; original acquisition TIFFs are not included. |
| Channel-effectiveness comparison | **PENDING** | Exploratory cross-channel diagnostics exist; controlled boundary-effectiveness comparison has not been performed |
| Candidate region-size analysis | **PARTIAL** | Pixel areas and equivalent diameters are available for three channels on nine fields. Physical calibration remains unverified. |
| Material comparison | **PENDING** | Candidate diagnostics span three materials; validated grain-size comparisons are not available |
| Processing-condition comparison | **BLOCKED** | Positions 1–3 have no confirmed processing-condition meanings |
| Deep learning | **NOT STARTED** | Requires suitable annotations and independent validation |
| Independent structural validation | **REQUIRES EXTERNAL DATA** | Expert/reference boundary validation |

Detailed status, decisions, and open questions are in
[docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

### Phase 1 — dataset exploration (completed)

The exploration workflow recursively inventories raw TIFFs, records metadata
and raw statistics, checks expected-channel completeness and basic image
quality, and produces rendering-only visualizations. See
[reports/results_summary.md](reports/results_summary.md) and
[reports/methodology.md](reports/methodology.md).

### Phase 2 — preprocessing and channel analysis (completed)

Phase 2 retained the raw TIFFs and generated explicitly recorded exploratory
normalization/denoising outputs for HZO Position 2. It also computed pairwise
raw-intensity, edge, SSIM, and phase-correlation diagnostics across channels;
these do not establish registration or physical complementarity. See
[preprocessing report](reports/phase2_preprocessing_report.md) and
[channel-analysis report](reports/phase2_channel_analysis.md).

### Phase 3A — literature research (completed)

The literature review was performed through the Valency MCP workflow, without
ordinary web-search substitution. It contains 19 deduplicated inspected records
and distinguishes **Kim-coauthored records returned by Valency** from external,
problem-centred literature; it is not presented as an identity-resolved,
complete Professor Kim bibliography. See the [literature review](reports/literature_review.md),
[Professor Yunseok Kim review](reports/professor_yunseok_kim_research_review.md),
[Valency research log](reports/valency_research_log.md), and
[methodology recommendations](reports/phase3_methodology_recommendations.md).

### Phase 3B.1 — nine-image baseline experiment (completed)

Phase 3B.1 ran global Otsu thresholding, adaptive local thresholding, and
marker-controlled gradient watershed on the nine **original flattened Z Height
TIFFs**. It additionally records a lightweight raw-topography robustness audit,
predeclared parameter grids, provenance, region/boundary statistics,
sensitivity, candidate-method agreement, and visual failure cases.

| Phase 3B.1 diagnostic result | Observed value |
| --- | --- |
| Configured candidate-label outputs | 72 |
| Candidate boundary maps | 72 |
| Candidate-boundary overlays | 27 |
| Per-image comparison panels | 9 |
| Material comparison panels | 3 |
| Selected Otsu candidates/image | 47–68 |
| Selected adaptive candidates/image | 100–127 |
| Selected watershed candidates/image | 99–123 |
| Selected cross-method mask IoU | 0.648–0.931 |
| Automated tests | 21 passed at Phase 3B.1 closeout; 49 passed on the merged branch locally |

The adaptive method can fragment locally varying intensity structure. Watershed
is sensitive to smoothing and marker separation, and its selected outputs
include border-touching candidate regions. The IoU values express agreement
between candidate methods; they are **not** segmentation accuracy. Full details
are in the [Phase 3B.1 report](reports/phase3b_baseline_report.md) and its
machine-readable experiment summary under the excluded local
`results/phase3b_baselines/manifests/` directory.

## Results inventory and excluded files

The local result panels are in `results/phase3b_baselines/figures/`, including
the nine-image comparison collection, `material_HZO.png`, `material_HfO2.png`,
`material_ZrO2.png`, `region_count_comparison.png`,
`region_area_distributions.png`, `parameter_sensitivity.png`, and
`failure_case_panels.png`.

These output files are local-only and are not included in this branch. The
36 original TIFFs and every file under `results/` are excluded from the new
publication commit; the existing repository history still contains the
original TIFFs as described above.

The path-level review inventory is in
[docs/PUBLICATION_INVENTORY.csv](docs/PUBLICATION_INVENTORY.csv). It records
the original TIFFs, every generated result file, saved notebook outputs, and
data-derived reports, including files excluded from this commit. The inventory
does not contain TIFF metadata email values and is not a permission grant.

The extracted `HZO_Experimental_Results/` source tree is preserved locally.
Its 250 checksum-listed files match `CONTENTS_SHA256.csv`; a complete copy is
at `results/HZO_Experimental_Results/`. The workspace did not contain a
separate ZIP binary, so the extracted contents were verified, not the ZIP
container. Both copies are local-only. The package contains derived candidate
maps, tables, figures, manifests, and reports, not the original acquisition
TIFFs. See the [consolidated closeout](reports/hzo_experimental_results_closeout.md).

## Publication scope for this branch

The Project 1.17 package added by this branch excludes all files under
`results/` and does not add copies of the 36 original TIFFs. Those files remain
local; the original TIFFs are already tracked in the repository's existing
public history, which this branch inherits and does not rewrite. The result
counts and report descriptions below document completed work, but the
visualizations, masks, boundary maps, tables, and manifests themselves are
not part of this package.

The three notebooks under `notebooks/publication/` preserve their code cells
but have saved outputs and execution counts cleared. The original output-bearing
notebooks remain unchanged locally and are not staged. Running the publication
copies requires the TIFF dataset at the repository-relative location expected
by the configuration; obtain authorized dataset access from the
[hackathon organizers](https://kaliningroup.github.io/mic_hackathon_3/) or the
[Yunseok Kim Group](https://spm.skku.edu). These are request/contact routes,
not direct dataset-download links. No public download URL or redistribution
license was identified.

## Repository layout

```text
repository root/
├── 2026_SKKU_Hackathon/Hackathon/ # 36 original supplied TIFFs; permission unresolved
└── projects/1.17_HZO_Grain_Segmentation/
    ├── configs/       # Exploration and Phase 3B.1 parameter configurations
    ├── data/          # Reserved for project-local data/annotations; currently no source-data release
    ├── docs/          # Status, methodology, experiment index, contribution and safety guidance
    ├── notebooks/
    │   ├── publication/ # Output-cleared copies included in this branch
    │   └── *.ipynb       # Original output-bearing notebooks; local only
    ├── reports/       # Completed phase reports and literature traceability
    ├── results/       # Local-only outputs; excluded from this branch
    ├── src/           # Data, preprocessing, channel-analysis and segmentation implementation
    ├── tests/         # Automated regression and baseline-method tests
    └── requirements.txt
```

The ignored local `results/` tree separates preprocessing products, figures,
quality/channel analyses, candidate masks and boundaries, overlays,
comparison panels, experiment tables, and provenance manifests. It is not
included in this branch. The existing `.gitignore` rule already keeps the
local experimental-results copy out of Git.

The [experiment index](docs/EXPERIMENT_INDEX.md) maps reports, configurations,
and generated outputs. The [research methodology](docs/RESEARCH_METHODOLOGY.md)
collects the scientific decisions and limitations.

## Installation and reproducibility

From the repository root, create an environment and install the project
requirements:

```bash
python -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r projects/1.17_HZO_Grain_Segmentation/requirements.txt
```

Obtain authorized access to the supplied TIFF dataset from the hackathon
organizers or data provider, then place it at the repository-relative location
expected by the existing configuration. The repository does not provide a
direct download link; do not redistribute the dataset without authorization.

Run all automated tests:

```bash
.venv/bin/python -m pytest projects/1.17_HZO_Grain_Segmentation/tests -q
```

Run the output-cleared publication notebooks from the repository root (they
write only under this project's ignored `results/` tree):

```bash
.venv/bin/jupyter nbconvert --to notebook --execute \
  --ExecutePreprocessor.timeout=120 \
  --output 01_dataset_exploration.ipynb \
  projects/1.17_HZO_Grain_Segmentation/notebooks/publication/01_dataset_exploration.ipynb

.venv/bin/jupyter nbconvert --to notebook --execute \
  --ExecutePreprocessor.timeout=120 \
  --output 02_image_preprocessing.ipynb \
  projects/1.17_HZO_Grain_Segmentation/notebooks/publication/02_image_preprocessing.ipynb

.venv/bin/jupyter nbconvert --to notebook --execute \
  --ExecutePreprocessor.timeout=120 \
  --output 03_channel_analysis.ipynb \
  projects/1.17_HZO_Grain_Segmentation/notebooks/publication/03_channel_analysis.ipynb
```

Run the completed Phase 3B.1 diagnostic experiment from the project directory:

```bash
cd projects/1.17_HZO_Grain_Segmentation
../../.venv/bin/python -m src.segmentation.experiment_runner \
  --config configs/phase3b_baseline_config.yaml
```

The configuration grid is in
[configs/phase3b_baseline_config.yaml](configs/phase3b_baseline_config.yaml).
It writes labels, boundaries, overlays, figures, tables, and provenance to
`results/phase3b_baselines/`. Experimental parameters are never inferred from
filenames or tuned silently per image.

The runner defaults to `Z Height`. To apply the same grid independently to
SDM amplitude or phase for HZO Position 2, run from the project directory
using the Python interpreter in your project environment.

```bash
python -m src.segmentation.experiment_runner --material HZO --position "Position 2" --channel Aux4 --output-dir results/hzo_position2_aux4
python -m src.segmentation.experiment_runner --material HZO --position "Position 2" --channel Aux5 --output-dir results/hzo_position2_aux5
```

Each explicit output directory must be new. The CSVs and manifests identify
the source channel. For Aux4 and Aux5, `intensity_robustness_audit.csv` records
the same sensitivity diagnostics on the stored channel intensity.

Run the joint SDM pilot from the project directory using the two independent
output directories. Point the command at a new destination.

```bash
python -m src.segmentation.joint_experiment --aux4-results results/hzo_position2_aux4 --aux5-results results/hzo_position2_aux5 --output-dir results/hzo_position2_joint
```

The pilot compares mask intersection and two edge-driven watersheds. It
reports correspondence checks and sensitivity to preprocessing and Aux5
translations. The masks use the original pixel grids. See [project status](docs/PROJECT_STATUS.md#joint-sdm-pilot-on-hzo-position-2).

The [full-field boundary pilot](docs/BOUNDARY_PILOT.md) uses the archived
single-channel runs as controls. The [marker refinement pilot](docs/MARKER_PILOT.md)
follows it with a fixed spacing and depth diagnostic and a weak-boundary
merge check. The next scientific milestone is to evaluate one matched
reference field before selecting a setting or expanding the analysis.

## Scientific limitations

- No expert-annotated ground-truth masks are confirmed.
- Physical pixel calibration, scan size, and acquisition metadata are missing.
- Candidate morphology boundaries are not confirmed grain boundaries.
- Grain, domain, and interphase boundaries are distinct physical concepts.
- The supplied channel legend identifies Aux4 as SDM amplitude and Aux5 as
  SDM phase. Their acquisition settings, calibration, units, and detailed
  channel correspondence remain unconfirmed.
- The independent SDM runs cover HZO Position 2. The AFM error/deflection
  signal remains unavailable for analysis.
- Multichannel comparison or fusion requires confirmed field-of-view
  correspondence and evaluated registration, not merely equal image shapes.
- The meaning of Positions 1–3 and any processing-condition comparison are
  unconfirmed.
- Cross-method agreement is not segmentation accuracy.
- No validated physical grain counts, grain dimensions, or material comparisons
  can presently be claimed.

## Prioritized remaining roadmap

1. **Resolve data and metadata gaps:** identify the AFM error/deflection input;
   obtain scan size, pixel calibration, units, acquisition settings, channel
   pairing/orientation, and the meanings of Positions 1–3.
2. **Obtain validation evidence:** determine whether expert boundary masks or
   correlated structural measurements are available. Keep all existing
   Phase 3B.1 outputs labelled as candidate morphology until then.
3. **Review the SDM pilot:** use the HZO Position 2 overlays to prepare the
   independent reference review and document candidate failure cases.
4. **Compare channel effectiveness:** use a controlled, predeclared comparison
   against an independent boundary reference. Pairwise image similarity is not
   a boundary-effectiveness result.
5. **Evaluate multichannel methods:** only after same-field correspondence and
   registration are established; compare any fusion against single-channel
   baselines using the independent reference.
6. **Quantify candidate/grain sizes:** report pixel-area and equivalent-
   diameter distributions only with explicit labels; claim physical grain
   dimensions only after calibration and validation.
7. **Compare materials and processing conditions:** first confirm sample
   metadata, position meanings, and suitable independent replication.
8. **Complete scientific validation and reporting:** distinguish algorithm
   agreement from accuracy and candidate morphology from verified physical
   grains. Deep learning remains deferred unless annotations and independent
   validation justify it.

## Collaboration

Work on the `development` branch. Preserve original TIFFs and completed outputs;
do not overwrite them without team discussion. Record new experiment parameters,
input provenance, outputs, and literature retrievals. State all scientific
assumptions and keep any result reproducible. See
[docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) and the
[publication-safety audit](docs/PUBLICATION_SAFETY_AUDIT.md).

## References and traceability

All project claims should trace to a report, table, configuration, or inspected
publication record. The existing Phase 3A documents retain the available DOI
and record links; this README intentionally does not add citations or make new
literature claims.
