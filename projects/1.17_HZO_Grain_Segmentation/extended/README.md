# Extended analysis for Project 1.17

PR #1 provided the single-field pilots. This extension uses the merged implementations without replacing them. The 27-image transfer, paired spacing control, external comparison and exploratory adaptive pilot are separate analyses. Generated data, scores, fitted rules and figures stay outside Git.

## Interpretation

The partitions describe candidate morphological regions. No matched expert masks or structural reference validate grains. Independent physical calibration is unavailable. The supplied files lack AFM error/deflection. KPFM cannot fill that role. Positions lack processing labels. Report diameter in pixels and area in pixels² only. Neither boundary agreement nor external performance establishes accuracy in the film images.

- **Transfer.** Compare Z Height, SDM amplitude and SDM phase separately on three positions in each of HZO, HfO₂ and ZrO₂. The original extension reused HZO P2. Its equal Aux4 and Aux5 counts were coincidental. The portable runner can now generate the grid from the source TIFFs without access to the private pilot directory.
- **Stability.** The legacy control uses (Gaussian σ, minimum depth h, spacing d) = (1, .12, 0). The nominal setting uses (1.5, .20, 6). Vary one factor at a time to σ 1.25/1.75, h .16/.24 or d 5/7. Only these six variants and nominal enter the frequency maps. The additional (1.5, .20, 0) control isolates spacing. Nominal marker selection compressed the apparent SDM size range. Changes in smoothing displaced contours even where counts changed little.
- **Size.** Calculate D = 2√(area/π) per positive label. Aggregate within images before comparing fields. For N labels partitioning A pixels the exact RMS diameter is 2√[A/(πN)]. A median cannot be recovered from counts. Historical local perturbation medians were available on HZO P2 only. The new export records direct quantiles for every future run. The direction of the AFM–SDM contrast persisted across the matched controls. SDM material ordering changed with spacing. Report both all-label and interior-only summaries.
- **External checks.** The fixed refined comparator improved on legacy on most boundary-positive fields, but a foreground comparator led on the UO₂ subset. D6 had an empty reference window and stays out of positive-field F1 means. Pixel tolerance and contour density affect the scores. The method-selection analysis describes the same observations and supplies no independent confirmation.
- **Adaptive pilot.** Filename groups are imperfect specimen proxies. The frozen adaptive policy changed only one of 13 held-out decisions relative to fixed refinement. Its small gain on SEM fell below the proposed .01 practical threshold. Forced switching degraded both domains. Preserve the fixed controls. Threshold adaptation in the baseline and this routing experiment are different methods.

## Reproduction in a fresh directory

Use Python 3.13 without optimization so integrity assertions run. From the project directory, in a clean virtual environment, run these PowerShell commands. Keep the same shell for the later blocks. The scratch copy is important because several scripts write beside themselves. Use a new directory for each study. No archive is downloaded automatically.

```powershell
$project = (Get-Location).Path
python -m pip install -r requirements.txt -r extended/adaptive_pilot/requirements.txt
python -m pytest tests -q
$run = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
Copy-Item -LiteralPath extended -Destination $run -Recurse
Set-Location -LiteralPath $run
$env:PYTHONPATH = $project
$env:MPLBACKEND = "Agg"
New-Item -ItemType Directory -Path cache
$data = Join-Path $project "../../2026_SKKU_Hackathon/Hackathon"
python headers.py $data headers.csv
python transfer/run.py $project
python transfer/figures.py $project
python transfer/size_figures.py
```

The current tree layout is expected under the repository root, with one backward TIFF per selected channel under each material and Position N/SDM. The metadata reader is restricted to matching Park v2 float grids. It reports nominal header fields following the [Gwyddion PSIA layout](https://raw.githubusercontent.com/cbuehler/gwyddion/master/modules/file/psia.c). A setpoint unit, signed signal gain and lateral extent serve different purposes. Verify scan calibration and any export changes with the provider before converting measurements.

Check transfer/tables/images.csv for 27 unique inputs and transfer/tables/sensitivity.csv for 243 image–setting records. The size script reads the three main label maps and the sensitivity records. It writes within-image contrasts, material tables and plots. The legacy and nominal maps use the same full-field support. Comparing foreground-only counts directly to these maps can be misleading.

## External reference workflow

Place the original [TBM archive](https://zenodo.org/records/8386997) as cache/TBM.zip and [UO₂ archive](https://zenodo.org/records/17986530) as cache/Data.zip. See [the protocol](external_validation/VALIDATION_PROTOCOL.md) and [input configuration](external_validation/config.json). Archive fingerprints are checked before reading members. The 20 TBM crops and ten UO₂ windows each have six entries. A means foreground, B legacy, C refined at d = 6. The other three entries hold σ and h fixed at C and vary d.

```powershell
$external = "external_validation/results"
python external_validation/evaluate.py $project cache $external
python external_validation/audit.py $external
python external_validation/review.py $external
python method_selection/analysis.py
```

## Exploratory adaptive workflow

Complete the external workflow first. Its 30 reference input windows are used in overlap screening. Supply [Wang's perovskite SEM archive](https://zenodo.org/records/21263625) under the local filename cache/seg6 and [WUT-AI-AI4Mat Grain](https://zenodo.org/records/24402746) as cache/Grain.zip. Use the original archive bytes. See the [pilot plan](adaptive_pilot/PLAN.md). The overlap screen cannot rule out common specimens. The ABX3 polygons and RG masks are provisional references.

```powershell
python adaptive_pilot/prepare.py
python adaptive_pilot/run.py $project development
python adaptive_pilot/run.py $project holdout
python adaptive_pilot/summarize.py
python adaptive_pilot/segment.py --help
```

Check for 27 development groups × 11 settings and 13 holdout groups × five policies. The development command creates a new lock, and holdout checks its digest. Do not mix historical cached records with a new run. Formatting and portability changes affect source hashes. A is now the selected foreground control, B fixed refined, C adaptive and D routed. The switch probe is diagnostic only. The optional CLI requires the newly generated rule and the project on PYTHONPATH. It accepts SEM or RG inputs only. No fitted artifacts or images are distributed here.
