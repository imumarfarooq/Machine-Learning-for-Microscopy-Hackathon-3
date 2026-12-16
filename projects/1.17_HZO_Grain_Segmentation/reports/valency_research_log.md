# Phase 3A Valency research log

## Provenance

- Date: 2026-12-16; Valency MCP server `0.12.6`.
- Ordinary web search: not used.
- `list_sources` reported nine enabled sources: PubMed, arXiv, bioRxiv, medRxiv,
  PsyArXiv, ChemRxiv, SocArXiv, EarthArXiv, and Valency Hub.
- Final selection: 19 deduplicated inspected records; 15 were additionally
  expanded through `get_paper_by_id`, while four were retained from complete
  semantic-result metadata/abstracts. Semantic rank was used for discovery only.

## Actual calls and queries

| Tool | Exact query / input | Result |
| --- | --- | --- |
| `list_sources` | `{}` | 9 enabled sources. |
| `get_author_profile` | `author: "Yunseok Kim"` (twice) | Both degraded/timeout; no identity record. |
| `search_by_author` | `Yunseok Kim`, fuzzy, limit 50 | Timed out; not used. |
| `search_by_author` | `Kim, Yunseok`, prefix, limit 50 | 50 name-matched records. |
| `semantic_search_papers` | `grain boundary identification hafnium oxide hafnia HfO2 thin film microscopy` | 8. |
| same | `hafnium zirconium oxide HZO grain boundaries ferroelectric thin film` | 8. |
| same | `zirconium oxide ZrO2 grain boundaries atomic force microscopy segmentation` | 8. |
| same | `atomic force microscopy topography grain segmentation watershed thresholding` | 8. |
| same | `scanning dielectric microscopy amplitude phase interpretation ferroelectric thin films` | 8. |
| same | `Kelvin probe force microscopy surface potential ferroelectric thin film grain boundary` | 8. |
| same | `multimodal microscopy image segmentation feature fusion materials` | 8. |
| same | `image segmentation evaluation without ground truth unsupervised microscopy` | 8. |
| same | `Yunseok Kim Sungkyunkwan ferroelectric hafnium zirconium oxide scanning probe microscopy` | 20. |
| same | `Yunseok Kim scanning dielectric microscopy Kelvin probe force microscopy` | 20. |
| same with author `Kim, Yunseok` | `hafnium oxide HfO2 hafnium zirconium oxide HZO ferroelectric thin films`; `atomic force microscopy scanning probe microscopy local electrical characterization`; `Kelvin probe force microscopy surface potential`; `machine learning deep learning microscopy image processing autonomous microscopy`; `grain boundaries material microstructure` | 10 each (50). |
| same | `scanning dielectric microscopy amplitude phase interpretation thin film` | 5. |
| same | `AFM topography grain segmentation Otsu watershed morphology` | 5. |
| same | `multimodal microscopy segmentation feature fusion registration validation` | 5. |
| same | `ferroelectric hafnium zirconium oxide microstructure grain boundary segmentation` | 5. |
| same | `Kelvin probe force microscopy surface potential grain boundary ferroelectric` | 5. |
| same | `segmentation evaluation without expert ground truth microscopy` | 4. |
| same | `Yunseok Kim atomic force microscopy piezoresponse force microscopy` | 5. |
| `get_paper_by_id` | `34310129`, `34927955`, `28139715`, `32995111`, `24113291`, `31494481`, `1709.08110v1`, `38754074`, `2506.19183v1`, `2206.07171v3`, `33249346`, `29719750`, `2104.02977v1`, `22407131`, `36515991` | 15/15 found. |

## Counts and limitations

- Successful discovery calls produced **238 result rows before deduplication**:
  64 broad-topic, 50 author-name, 40 Kim/topic, 50 author-filtered Kim/topic,
  and 34 targeted-topic rows.
- The reports retain **19 relevant records**: six Kim-coauthored and thirteen
  problem-centred external records. This is a curated evidence set, not all
  literature on the topic.
- Several broad semantic calls returned `ambiguous_match`; only inspected
  abstract/metadata claims were carried into the reports.
- The author-profile retry also failed, so name matching may conflate namesakes
  and cannot establish Professor Kim's complete output or group membership.
- No directly matching SDM amplitude/phase segmentation validation and no
  instrument metadata were recovered. Dielectric records are used only for
  interpretation cautions.
- Some entries are preprints or lack a venue field in Valency; reports say so
  rather than inventing publication metadata.
