# Phase 3A: Professor Yunseok Kim research review

## Retrieval boundary

All records were retrieved through Valency MCP on 2026-12-16. `get_author_profile`
for `Yunseok Kim` was retried once after a degraded response; both calls timed
out during discovery and returned no author ID/candidates. This is not a
complete, identity-resolved bibliography.

`search_by_author` for `Kim, Yunseok` returned 50 name-matched records. The
records below have Yunseok Kim explicitly in Valency's returned byline and are
called **Kim-coauthored**, not definitively Professor Kim's complete work.
Valency supplied no research-group roster or affiliation membership data, so it
cannot identify which other authors are Sungkyunkwan group members.

## Relevant Kim-coauthored evidence

- **HZO and ferroelectric thin films:** [K1](literature_review.md#k1-unveiling-the-origin-of-robust-ferroelectricity-in-sub-2-nm-hafnium-zirconium-oxide-films)
  (`34310129`) is direct HZO microstructure/ferroelectricity evidence; it uses
  structural analysis and theory rather than surface segmentation.
  [K2](literature_review.md#kim-coauthored-records)
  (`34927955`) evaluates local AFM-PUND on Hf0.5Zr0.5O2.
- **AFM/scanning-probe/local electrical:** [K3](literature_review.md#k3-electrostatic-free-piezoresponse-force-microscopy)
  (`28139715`) and [K6](literature_review.md#k6-significance-of-electrostatic-interactions-due-to-surface-potential-in-piezoresponse-force-microscopy)
  (`31494481`) identify electrostatic contributions as a measurement concern;
  [K4](literature_review.md#k4-recent-progress-in-the-nanoscale-evaluation-of-piezoelectric-and-ferroelectric-properties-via-scanning-probe-microscopy)
  (`32995111`) reviews PFM/conductive-AFM evaluation.
- **Correlative/multichannel SPM:** [K5](literature_review.md#k5-correlative-multimodal-probing-of-ionically-mediated-electromechanical-phenomena-in-simple-oxides)
  (`24113291`) combines deliberately co-measured electrical and
  electromechanical signals in NiO. It supports acquisition-aware correlation,
  not stacking same-size TIFFs.

## Requested-topic coverage

| Topic | Result |
| --- | --- |
| HfO2/HZO/ferroelectric thin films | Direct records [K1, K2]. |
| AFM and SPM | Direct records [K3, K4, K6]. |
| SDM/local electrical | Local AFM electrical work [K2, K5]; no verified Kim-authored SDM amplitude/phase interpretation paper. |
| KPFM/surface potential | [K6] covers surface-potential electrostatic coupling in PFM; no verified Kim-authored KPFM paper. |
| Grain boundaries/microstructure | [K1] concerns HZO texture; no verified Kim-authored AFM grain-boundary segmentation record. |
| ML/deep learning, multichannel processing, autonomous microscopy | No directly applicable Kim-authored record verified in the inspected results. |

## Phase 3A implication

The strongest relevant contribution from the retrieved set is methodological:
electrical SPM contrast needs mode-aware, electrostatic-aware interpretation,
and correlative claims require intentionally linked data. It supports a Z Height
morphology baseline first and rejects assigning grain, domain, or phase labels
from the other channels without metadata and independent confirmation.

Exact authorship, venue, identifier, objective, method, findings, limitations,
and links for all cited Kim-coauthored records appear in the shared
[annotated bibliography](literature_review.md#kim-coauthored-records).
