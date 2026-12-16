# Publication safety audit — Project 1.17

## Scope and outcome

This audit scopes the Project 1.17 review commit to code, tests, configurations,
documentation, reports, the inventory, and output-cleared notebook copies.
The commit excludes the 36 original TIFFs and all 263 files under `results/`.
Data redistribution permission remains unresolved, so this is not a complete
data/results release.

The local `development` branch inherits public history containing the original
TIFFs, added in commit `f71b256`. The ignore rule does not remove tracked
history, and no existing files or history are rewritten.

## Permission evidence and inventory

No `LICENSE` file or dataset-specific redistribution terms were found in the
local repository or its upstream GitHub repository; GitHub reports no license
for the upstream repository. The hackathon website and Organizer Q&A encourage
open workflows and sharing, but do not grant permission to redistribute this
particular supplied dataset or its derived images. Public availability of the
existing fork is not evidence of a redistribution grant.

The complete path-level list is maintained in
[PUBLICATION_INVENTORY.csv](PUBLICATION_INVENTORY.csv). It records all 36
original TIFFs (11,914,488 bytes), all 263 files under `results/`
(135,274,466 bytes), the three notebooks with embedded image outputs and local
paths, the supplied channel legend, and reports containing data-derived
results. The result inventory includes processed TIFFs, masks, boundary maps,
overlays, comparison and material panels, experiment tables, manifests, and
figures. The inventory does not alter or omit any experimental output.

The original TIFFs were added to public history in commit `f71b256` and are
already reachable from public `main`. This history is being preserved; neither
that prior publication nor this audit changes the unresolved permission status.
The `results/dataset_inventory.csv` and several provenance/statistics files
also contain machine-specific absolute paths; redact those only in a reviewed
publication copy, preserving the local originals.

TIFF metadata inspection found email-like values in custom tags 50434 and/or
50435 in all 36 original TIFFs. The values are not reproduced in this audit or
the inventory. These originals are not staged by this commit; they remain
reachable in existing public history. No email-like metadata match was found
in the 168 generated TIFFs or 74 PNGs. The three staged notebook copies have
their outputs cleared and contain no machine-specific paths; their original
output-bearing versions remain local and unstaged.

The targeted text scan found no matches for common credential patterns
(including GitHub/AWS tokens, private-key headers, bearer tokens, or password
assignments); this is not a guarantee that every sensitive value is absent.

The inventory contains one row for each of the 343 repository files it covers,
excluding the inventory file itself; its `bytes` and `sha256` columns support a
path-level review and should be refreshed after any publication-copy
sanitization. The
largest individual project file is
`results/dataset_inventory.csv` at 32,720,554 bytes, below GitHub's 50 MiB
warning and 100 MiB hard limit. No Git LFS configuration is present; LFS is not
technically required for these files. Size compliance does not establish
permission to publish them.

## Excluded files and handling

1. The repository already tracks 36 original TIFFs under
   `2026_SKKU_Hackathon/Hackathon/`; they were added in an existing historical
   commit. No dataset license or written redistribution grant was found.
   `.gitignore` prevents adding new untracked copies; it cannot remove the
   already-tracked files from the branch's inherited history.
2. All 263 files in `results/` are excluded: 19 CSVs, 74 PNGs, 168 TIFFs, and
   two JSON manifests. They include processed images, masks, boundary maps,
   overlays, figures, tables, and provenance. Their data-derived nature means
   local generation alone does not authorize redistribution.
3. The original notebooks contain embedded image/text outputs and machine
   paths. The included `notebooks/publication/` copies keep the code but clear
   outputs and execution counts; original notebooks are not staged.
4. Six result manifests/statistics files contain absolute machine paths. They
   remain under the excluded `results/` directory and are not staged.

## Classification

| Classification | Files / groups | Handling |
| --- | --- | --- |
| **INCLUDED IN THIS REVIEW COMMIT** | Source code, tests, configs, requirements, project docs/reports, inventory, output-cleared notebook copies | User-authorized for public technical review; no reuse license is added by this commit |
| **EXCLUDED FROM THIS COMMIT** | Original TIFF copies; all files under `results/`; original output-bearing notebooks | Inventory records these files; no data/results are staged |
| **SENSITIVE / HISTORY CAVEAT** | Email-like values in custom TIFF tags 50434/50435 | Not copied into new files, but original TIFFs remain in existing public history; preserving history means this commit cannot redact them |
| **DO NOT SHARE** | Credentials, tokens, passwords, private correspondence | Targeted text scan found no common credential patterns; scan is not a guarantee |

## Required authorization before publishing data/results

Obtain written confirmation that specifies whether public distribution may
include: raw TIFFs, preprocessing products, label/boundary maps, overlays,
plots, numeric summaries, acquisition metadata, and source/provenance paths.
Also confirm the required attribution and any retention/removal conditions.

## Pre-push checks for this scoped commit

1. Stage only explicit code/documentation paths and `notebooks/publication/`;
   never use a broad `git add .`.
2. Verify staged names contain no TIFFs and no path under `results/`.
3. Run tests and inspect the staged summary.
4. Push only to `origin/development`; never force-push or push to `upstream`.

The branch remains incomplete as a data/results package until the provider
authorizes those excluded materials. The README and experiment index label
result paths as local-only rather than implying the files are included.
