# Phase 3A literature review: grain-segmentation foundation

## Scope, provenance, and conclusion

All literature in this review was retrieved through Valency MCP on 2026-12-16;
ordinary web search was not used. Citation keys link to the Valency-returned
stable record. The reviewed evidence set has 19 deduplicated records. It
does not contain a directly matching validation study for segmentation from this
dataset's flattened topography, SDM amplitude, SDM phase, and KPFM potential.

The defensible Phase 3B starting point is therefore a transparent, single-channel
Z Height morphology-proxy baseline. It must not be described as validated grain,
phase, or ferroelectric-domain segmentation. HfO2 literature directly shows why:
domain and interphase boundaries can occur *within one grain* [P1], while
crystallographic phase/orientation needs independent structural measurements
[P2].

## Scientific comparison

| Question | Retrieved evidence | Project conclusion |
| --- | --- | --- |
| What is a grain boundary? | STEM identified orthorhombic domain walls and orthorhombic/monoclinic interphase boundaries within individual HfO2 grains [P1]. 4D-STEM maps phase/orientation in multiphase HZO [P2]. | Do not equate grain, domain, and interphase boundaries. A surface-image edge is only a candidate morphology boundary. |
| Which channel is suitable first? | AFM grain analysis commonly uses height thresholding/watershed, but can alter topographic conclusions [P5]. | Z Height is the strongest morphology baseline candidate, consistent with Phase 2's greatest raw variation, but is not truth. |
| What do SDM channels establish? | AFM dielectric response depends on probe/sample geometry and model-aware interpretation [P8]. | The supplied channel legend identifies Aux4 as SDM amplitude and Aux5 as SDM phase. Their acquisition settings/calibration remain unknown, and the labels do not establish physical boundary meaning. |
| What does KPFM establish? | KPFM can reconstruct surface-electrostatic quantities [P9], but rough polycrystals can have mode/environment/topography-driven GB contrast [P7]. | KPFM Potential is not a grain-boundary label without mode metadata and controls. |
| Which classical methods have support? | AFM grain work discusses threshold/watershed [P5]; watershed oversegmentation is a documented failure [P4]; AFM flattening affects later segmentation [P6]. | Test Otsu/adaptive thresholds, gradients, marker-controlled watershed and minimal morphology as auditable baselines. |
| Is deep learning ready? | Hafnia DNN segmentation exists after ion-beam visibility treatment [P3]; EM literature describes semantic/instance learning [P10]. | Different images/preparation plus 36 images and no masks: defer training and accuracy claims. |
| Is fusion justified? | Multimodal registration needs explicit landmark/boundary evaluation [P11]; Kim's oxide work correlates deliberately acquired modalities [K5]. | No: equal 256 x 256 shapes, weak raw correlations, and unreliable phase correlation do not establish correspondence. |
| How to evaluate without masks? | No-reference metrics/ensembles support method comparison but their authors validate against labels [P12, P13]. | Use stability and failure diagnostics only; do not report segmentation accuracy. |

### Channel interpretation, with limitations

- **Z Height:** represents surface morphology. Use it as the image source for
  baseline boundary hypotheses only. Height edges may be terraces, roughness,
  processing artifacts, or grains; no pixel calibration is available.
- **Aux4 (SDM amplitude) and Aux5 (SDM phase):** these identities are given in
  the supplied repository-level channel legend. Their specific acquisition
  settings, frequency, units, phase convention, calibration, and
  topographic-cross-talk handling remain unknown. Treat each as an
  uncalibrated image, not dielectric-permittivity or grain-boundary truth.
  Phase 2's Aux4--Aux5 correlation of about 0.243 does not establish physical
  complementarity.
- **KPFM Potential:** a surface-potential/electrostatic contrast channel in
  principle, but the retrieved KPFM evidence warns that rough-sample contrast
  can be mode and distance sensitive [P7]. HZO Position 1's `044` suffix versus
  `043` for its other channels makes paired use additionally unsafe.

### Method limitations that must be designed into Phase 3B

Thresholding is simple and reproducible but expresses an intensity-distribution
decision. Gradient/watershed can split touching morphology candidates but can
oversegment due to noise/local minima [P4]. Morphological operations make
post-processing explicit but alter topology. Persistent homology is a useful
audit because it can summarize granular AFM topography without changing it [P5].
None replaces independently labelled/structurally verified grains.

## Annotated, traceable bibliography

Each entry gives the returned exact title, complete returned byline, year and
venue (or the fact that Valency did not return a venue), stable identifier,
Valency ID, objective/method, finding, limitation, and relevance.

### Kim-coauthored records

**[K1] [Unveiling the Origin of Robust Ferroelectricity in Sub-2 nm Hafnium Zirconium Oxide Films.](https://pubmed.ncbi.nlm.nih.gov/34310129/)** Valency ID `34310129`; 2021; *ACS Applied Materials & Interfaces* 13(30):36499-36506; DOI `10.1021/acsami.1c08718`. Authors: Hyangsook Lee; Duk-Hyun Choe; Sanghyun Jo; Jung-Hwa Kim; Hyun Hwi Lee; Hyun-Joon Shin; Yeehyun Park; Seunghun Kang; Yeonchoo Cho; Seontae Park; Taehwan Moon; Deokjoon Eom; Mirine Leem; Yunseok Kim; Jinseong Heo; Eunha Lee; Hyoungsub Kim.

- Objective/method: structural analysis and theory of about-2-nm HZO.
- Finding: preferred (112) texture was associated with higher net polarization than randomly oriented thicker-film grains.
- Limitation/relevance: microstructure/ferroelectricity, not AFM segmentation; demonstrates why morphology does not identify phase.

**[K2] [Quantitative Local Probing of Polarization with Application on HfO2 -Based Thin Films.](https://pubmed.ncbi.nlm.nih.gov/34927955/)** Valency ID `34927955`; 2021; *Small Methods* 5(11):e2100781; DOI `10.1002/smtd.202100781`. Authors: Owoong Kwon; Seunghun Kang; Sanghyun Jo; Yun Do Kim; Hee Han; Yeehyun Park; Xiaoli Lu; Woo Lee; Jinseong Heo; Marin Alexe; Yunseok Kim.

- Objective/method: continuous-waveform, high-frequency AFM-PUND, evaluated on Hf0.5Zr0.5O2.
- Finding: reports nanoscale polarization measurements under an AFM tip up to 100 kHz.
- Limitation/relevance: PUND/CAFM is not Aux4/Aux5/KPFM; it contextualizes local electrical measurement rather than boundary segmentation.

**[K3] [Electrostatic-free piezoresponse force microscopy.](https://pubmed.ncbi.nlm.nih.gov/28139715/)** Valency ID `28139715`; 2017; *Scientific Reports* 7:41657; DOI `10.1038/srep41657`. Authors: Sungho Kim; Daehee Seol; Xiaoli Lu; Marin Alexe; Yunseok Kim.

- Objective/method: quantify/minimize electrostatic contributions in AFM/PFM.
- Finding: field and cantilever stiffness affect electrostatic contributions.
- Limitation/relevance: PFM rather than SDM/KPFM, but directly cautions against single-mechanism interpretation of electrical AFM contrast.

**[K4] [Recent Progress in the Nanoscale Evaluation of Piezoelectric and Ferroelectric Properties via Scanning Probe Microscopy.](https://pubmed.ncbi.nlm.nih.gov/32995111/)** Valency ID `32995111`; 2020; *Advanced Science* 7(17):1901391; DOI `10.1002/advs.201901391`. Authors: Owoong Kwon; Daehee Seol; Huimin Qiao; Yunseok Kim.

- Objective/method: review of nanoscale SPM, especially PFM and conductive AFM.
- Finding: discusses mode-specific nanoscale ferro/piezoelectric evaluation.
- Limitation/relevance: review; no validation of the present channels or masks.

**[K5] [Correlative multimodal probing of ionically-mediated electromechanical phenomena in simple oxides.](https://pubmed.ncbi.nlm.nih.gov/24113291/)** Valency ID `24113291`; 2013; *Scientific Reports* 3:2924; DOI `10.1038/srep02924`. Authors: Yunseok Kim; Evgheni Strelcov; In Rok Hwang; Taekjib Choi; Bae Ho Park; Stephen Jesse; Sergei V. Kalinin.

- Objective/method: correlative current-voltage FORC and electrochemical-strain microscopy of NiO.
- Finding: co-measured electrical/electromechanical response separated reversible and electroforming regimes.
- Limitation/relevance: NiO and explicit correlative acquisition; supports validating correspondence before fusion.

**[K6] [Significance of electrostatic interactions due to surface potential in piezoresponse force microscopy.](https://pubmed.ncbi.nlm.nih.gov/31494481/)** Valency ID `31494481`; 2019; *Ultramicroscopy* 207:112839; DOI `10.1016/j.ultramic.2019.112839`. Authors: Daehee Seol; Seunghun Kang; Changhyo Sun; Yunseok Kim.

- Objective/method: test surface-potential-induced electrostatic interaction in PFM.
- Finding: electrostatically induced amplitude varied linearly with surface-potential magnitude when noise was considered.
- Limitation/relevance: not KPFM calibration; supports treating electrical and potential contrast as potentially coupled/confounded.

### External problem-centred records

**[P1] [Atomic Structure of Domain and Interphase Boundaries in Ferroelectric HfO$_2$](https://arxiv.org/abs/1709.08110)** Valency ID `1709.08110v1`; 2017; arXiv preprint `1709.08110`; no DOI or journal returned. Authors: Everett D. Grimley; Tony Schenk; Thomas Mikolajick; Uwe Schroeder; James M. LeBeau.

- Objective/method: STEM of ferroelectric polycrystalline HfO2 boundaries.
- Finding: orthorhombic domain walls and coherent orthorhombic/monoclinic interphase boundaries occur within individual grains.
- Limitation/relevance: atomic STEM rather than AFM; direct evidence to keep domain and grain labels separate.

**[P2] [Nanoscale Phase and Orientation Mapping in Multiphase Polycrystalline Hafnium Zirconium Oxide Thin Films Using 4D-STEM and Automated Diffraction Indexing.](https://pubmed.ncbi.nlm.nih.gov/38754074/)** Valency ID `38754074`; 2024; *Small Methods* 8(12):e2400395; DOI `10.1002/smtd.202400395`. Authors: Garrett Baucom; Eitan Hershkovitz; Paul Chojecki; Toshikazu Nishida; Roozbeh Tabrizian; Honggyu Kim.

- Objective/method: automated diffraction indexing in 4D-STEM of multiphase HZO.
- Finding: maps phase composition, orientations, polarization-axis alignment and distributions.
- Limitation/relevance: confirms structural information that a surface-only mask lacks.

**[P3] [A Novel Analysis Framework for Microstructural Characterization of Ferroelectric Hafnia: Experimental Validation and Application.](https://arxiv.org/abs/2506.19183)** Valency ID `2506.19183v1`; 2025; arXiv preprint `2506.19183`; no DOI/journal returned. Authors: Yoonsang Park; Jaeduck Jang; Hyangsook Lee; Kihong Kim; Kyooho Jung; Yunseong Lee; Jaewoo Lee; Eunji Yang; Sanghyun Jo; Sijung Yoo; Hyun Jae Lee; Donghoon Kim; Duk-Hyun Choe; Seunggeol Nam.

- Objective/method: ion-beam visibility enhancement and DNN grain segmentation for ferroelectric hafnia.
- Finding: reports altered grain-size conclusions and links grain-size trends with electrical tests.
- Limitation/relevance: preprint with different preparation/modality; do not transfer performance to this dataset.

**[P4] [Adaptive striping watershed segmentation method for processing microscopic images of overlapping irregular-shaped and multicentre particles.](https://pubmed.ncbi.nlm.nih.gov/25521859/)** Valency ID `25521859`; 2014; venue not returned; DOI `10.1111/jmi.12207`. Authors: X. Xiao; B. Bai; N. Xu; K. Wu.

- Objective/method: marker-searching adaptive watershed.
- Finding: specifically reduces watershed oversegmentation.
- Limitation/relevance: particle images, not HZO; supports marker/sensitivity experiments.

**[P5] [Grain analysis of atomic force microscopy images via persistent homology.](https://pubmed.ncbi.nlm.nih.gov/33249346/)** Valency ID `33249346`; 2021; *Ultramicroscopy* 220:113176; DOI `10.1016/j.ultramic.2020.113176`. Author: Ali Nabi Duman.

- Objective/method: persistent homology from unprocessed AFM granular surfaces.
- Finding: threshold/watershed processing can change topography and mislead conclusions.
- Limitation/relevance: no masks/material match; strongest rationale for a raw-topography robustness audit.

**[P6] [Automated image segmentation-assisted flattening of atomic force microscopy images.](https://pubmed.ncbi.nlm.nih.gov/29719750/)** Valency ID `29719750`; 2018; *Beilstein Journal of Nanotechnology* 9:975-985; DOI `10.3762/bjnano.9.91`. Authors: Yuliang Wang; Tongda Lu; Xiaolai Li; Huimin Wang.

- Objective/method: foreground masks followed by polynomial/sliding-window AFM flattening.
- Finding: flattening choices affect morphological characterization and segmentation.
- Limitation/relevance: preserve Phase 2 provenance; do not silently alter inputs.

**[P7] [The impact of Kelvin probe force microscopy operation modes and environment on grain boundary band bending in perovskite and Cu(In,Ga)Se2 solar cells.](https://arxiv.org/abs/2104.02977)** Valency ID `2104.02977v1`; 2021; arXiv preprint `2104.02977`; DOI `10.1016/j.nanoen.2021.106270`; no journal returned. Authors: Evandro Martin Lanzoni; Thibaut Gallet; Conrad Spindler; Omar Ramirez; Christian Kameni Boumenou; Susanne Siebentritt; Alex Redinger.

- Objective/method: KPFM mode/environment comparison on rough polycrystalline absorbers.
- Finding: AM-KPFM can misrepresent work-function variation on rough samples; air alters GB/facet contrast.
- Limitation/relevance: different materials; direct caution against treating present KPFM contrast as GB truth.

**[P8] [Dielectric constant measurement sensitivity in electrostatic force and force gradient microscopy-based modes.](https://pubmed.ncbi.nlm.nih.gov/42891215/)** Valency ID `42891215`; 2023; venue not returned; DOI `10.1063/5.0160540`. Author: Gheorghe Stan.

- Objective/method: analytical and finite-element treatment of AFM dielectric-measurement sensitivity.
- Finding: geometry/material parameters and modelling matter for dielectric interpretation.
- Limitation/relevance: not the project mode; supports withholding physical SDM claims without metadata.

**[P9] [Open-loop band excitation Kelvin probe force microscopy.](https://pubmed.ncbi.nlm.nih.gov/22407131/)** Valency ID `22407131`; 2012; *Nanotechnology* 23(12):125704; DOI `10.1088/0957-4484/23/12/125704`. Authors: Senli Guo; Sergei V. Kalinin; Stephen Jesse.

- Objective/method: full response-frequency-potential KPFM acquisition per pixel.
- Finding: reconstructs work function, tip-surface capacitance gradient, resonance and can decouple topographic/voltage terms.
- Limitation/relevance: no evidence the supplied KPFM Potential is acquired/processed this way.

**[P10] [Segmentation in large-scale cellular electron microscopy with deep learning: A literature survey.](https://arxiv.org/abs/2206.07171)** Valency ID `2206.07171v3`; 2022 preprint; DOI `10.1016/j.media.2023.102920`; no journal returned. Authors: Anusha Aswath; Ahmad Alsahaf; Ben N. G. Giepmans; George Azzopardi.

- Objective/method: survey of semantic/instance deep-learning EM segmentation.
- Finding: documents labelled-data and label-free trends.
- Limitation/relevance: cellular EM differs strongly from thin-film AFM; background only for a future annotated phase.

**[P11] [A Multistep Registration Framework for Multimodal Histology Across Same and Consecutive Sections.](https://pubmed.ncbi.nlm.nih.gov/42722955/)** Valency ID `42722955`; 2026; venue not returned; DOI `10.1007/s10278-026-02278-3`. Authors: Fatemehzahra Darzi; Rodrigo Escobar Díaz Guerrero; Thomas Bocklitz.

- Objective/method: rigid/deformable multimodal registration assessed with landmarks and boundaries.
- Finding: methods trade point and boundary alignment.
- Limitation/relevance: unrelated material/modality; demonstrates that registration must be tested, not presumed.

**[P12] [Evaluation of cell segmentation methods without reference segmentations.](https://pubmed.ncbi.nlm.nih.gov/36515991/)** Valency ID `36515991`; 2023; *Molecular Biology of the Cell* 34(6):ar50; DOI `10.1091/mbc.E22-08-0364`. Authors: Haoran Chen; Robert F. Murphy.

- Objective/method: quality metrics and PCA over 14 methods/four multiplexed microscopy modalities.
- Finding: enables no-reference ranking; postprocessing affects results.
- Limitation/relevance: cells/tissues, not grains; diagnostic ranking is not accuracy.

**[P13] [SEG: Segmentation Evaluation in absence of Ground truth labels.](https://pubmed.ncbi.nlm.nih.gov/36865198/)** Valency ID `36865198`; 2023; bioRxiv/PMC-indexed preprint; DOI `10.1101/2023.02.23.529809`; no journal returned. Authors: Zachary Sims; Luke Strgar; Dharani Thirumalaisamy; Robert Heussner; Guillaume Thibault; Young Hwan Chang.

- Objective/method: weighted ensemble-relative segmentation evaluation.
- Finding: validates the ensemble concept against labels before applying it to unlabelled data.
- Limitation/relevance: use only as exploratory comparison after predeclared checks; it cannot replace grain labels.

## Traceability rule

Claims above are tied to the linked, retrieved record or to the existing Phase 2
report. Statements marked candidate, unknown, not established, or requires are
recommendations rather than claims of published validation.
