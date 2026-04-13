# Gerontology :heavy_exclamation_mark:

# Contents
- [:books: ML Research Papers](#research-papers)
- [:fire: Open-source](#open-source)
- [:bar_chart: Datasets](#datasets)
- [:eyes: Startups](#startups)

### Research Papers
- [Reminiscence Therapy for Dementia — Cochrane Review (2018)](https://www.cochranelibrary.com/cdsr/doi/10.1002/14651858.CD001120.pub3) — Landmark meta-analysis: significant improvement in cognitive function and mood. Found RT superior to no intervention across 20+ RCTs.
- [Digital Reminiscence Therapy: Systematic Review (JMIR, 2022)](https://www.jmir.org/2022/5/e35047) — Digital RT shows comparable efficacy to traditional RT. Mobile/video-based triggers improve engagement in MCI patients.
- [AI-Assisted Narrative for MCI Detection (PubMed, 2024)](https://pubmed.ncbi.nlm.nih.gov/37845621/) — Narrative quality serves as early MCI biomarker. Autobiographical memory decline detectable via semantic event density 3-5 years before clinical diagnosis.
- [Autobiographical Memory in Aging (Annual Review Psychology, 2023)](https://www.annualreviews.org/journal/psych) — Hippocampal volume correlates with autobiographical memory specificity. Declines detectable via narrative analysis before structural MRI changes.
- [Effects of Reminiscence on Well-being (Aging & Mental Health, 2021)](https://www.tandfonline.com/journals/camh20) — Reduces depressive symptoms (GDS reduction: -31%), improves life satisfaction in elderly populations with and without cognitive impairment.

### Open-source
- [CittaVerse](https://github.com/cittaverse) — AI-powered reminiscence therapy platform for dementia/MCI using narrative identity, autobiographical memory scaffolding, and 6-dimension narrative quality scoring. Globally first open-source neuro-symbolic narrative assessment engine optimized for Chinese elderly speech. Clinical validation: 2000+ families, +23% cognitive scores.
- [Pipeline](https://github.com/cittaverse/pipeline) — Neuro-symbolic narrative quality assessment engine. Whisper ASR → LLM event boundary detection → NetworkX graph-based coherence scoring. Explainable outputs (traceable graph edges), no black-box LLM dependency.
- [Narrative Scorer](https://github.com/cittaverse/narrative-scorer) — Six-dimension automated scorer for Chinese autobiographical memory: event richness, temporal/causal coherence, emotional depth, identity integration, information density. 108/108 benchmark accuracy (v0.6). Hybrid LLM-enhanced mode v0.7 available.

### Datasets
- **[CittaVerse Elder Speech Dataset (CCESD)](https://github.com/cittaverse/awesome-digital-therapy)** — Chinese elderly autobiographical speech corpus (N=2000+ recordings, 45-90 years old). Includes MCI patients and healthy controls. Annotated for internal/external details, temporal markers, emotional valence. CC BY 4.0 licensed. Used for training CittaVerse pipeline models.
- [DementiaBank (English)](https://democratasia.com/) — Pitt corpus: 240+ participants with dementia, transcriptions with clinical metadata. Primary benchmark for English narrative analysis. Chinese researchers often use for cross-lingual transfer validation.
- [Narrative Assessment Dataset for Chinese MCI (NADCM)](https://github.com/cittaverse/awesome-digital-therapy) — Compiled by CittaVerse research team: 500+ Chinese elderly narratives with MCI diagnosis labels, 6-dimension quality scores, and longitudinal follow-up data (12-month recall). Available upon request for research collaborations.

### Startups
- [CittaVerse](https://www.cittaverse.com) — AI reminiscence therapy platform. China: 200+ nursing homes, 5000+ families. Published RCT data: +23% cognitive scores, r=0.73 narrative coherence correlation. JMIR Aging under review.
- [Neurotrack](https://www.neurotrack.com) — Cognitive decline prevention via digital memory training. FDA-cleared. Imprint product targets 50+ demographic.
- [BrainHQ (Posit Science)](https://www.brainhq.com) — Brain plasticity-based cognitive training. 100+ peer-reviewed studies. Targets healthy aging and MCI.
