# Hi, I'm Amirreza (Amir) Shahraki

**Data Scientist at the UK Health Security Agency (UKHSA)** · computational neuroscientist by training · London

I turn messy, high-dimensional data into models people can trust. My PhD research at the University of Leeds used machine learning and tensor methods to decode EEG and to study how the brain combines sight and sound in autism and schizophrenia. I now apply the same habits to public health data: careful statistics, honest uncertainty and reproducible pipelines.

<p align="center">
  <img src="assets/neural-traces-2024.jpg" alt="Amir presenting the poster 'Decoding EEG Representations of Multisensory Perception in Autism and Schizophrenia' at Neural Traces 2024" width="760">
  <br>
  <sub>Presenting <i>Decoding EEG Representations of Multisensory Perception in Autism and Schizophrenia</i> at Neural Traces 2024.</sub>
</p>

## What I work on

- **Public health data science.** Forecasting, surveillance-style analysis and dashboards that people use to make decisions.
- **Neural data and signal processing.** EEG preprocessing, single-trial decoding (LDA, EEGNet) and time-series analysis.
- **Tensor decomposition.** Multi-way non-negative CP/PARAFAC models (3D to 7D) that factor trials × channels × time × condition × group × participant together, with rank selection and stability checks so the components hold up.
- **Statistical modelling.** Mixed-effects models (GLMMs), mixed-design ANOVA, FDR control, race-model tests of multisensory gain, and effect sizes alongside p-values.
- **Trustworthy AI tooling.** Checking what language models claim against the evidence (see [Trust Gate](https://github.com/amirbnash-star/trust-gate)).

## Research highlights

From my thesis, *Characterizing Cognitive and Neurocomputational Mechanisms Underlying Multisensory Processing in Autism and Schizophrenia* (University of Leeds):

- Found low-dimensional, reproducible audiovisual EEG components in early (~180–220 ms), intermediate (~250–350 ms) and late (~400–600 ms) windows. The same components appear in controls, autism and schizophrenia.
- Found a late parietal-occipital audiovisual component in all three groups that is amplified in the clinical groups.
- Linked behaviour to brain activity: how much faster people respond to combined sight and sound (race-model gain) maps onto specific spatiotemporal EEG components, and single-trial decoders agree with the tensor results.

**Publications and talks**

- Shahraki, A. N., Toumaian, M., Liu, J. K., Delis, I., et al. (2023). *Neurocomputational characterisation of differences in multisensory processing in autism and schizophrenia.* Cognitive Computational Neuroscience (CCN 2023). [doi:10.32470/CCN.2023.1545-0](https://doi.org/10.32470/CCN.2023.1545-0)
- Nammazi, A. H., Shahraki, A. N., et al. (2023). *Deep learning application to EEG reveals sensory processing differences in autism and schizophrenia.*
- Presented at Neural Traces 2024 (talk), COSYNE 2024, AREADNE 2024, CCN 2023, IMRF 2023 and 2025, and UK Neural Computation 2024.

## Featured projects

**Health and public data**

| Project | What it does | Stack |
|---|---|---|
| [**Bed State Forecaster**](https://github.com/amirbnash-star/bed-state-forecaster) · [live demo](https://amirbnash-star.github.io/bed-state-forecaster/) | Forecasts hospital G&A bed occupancy 7–28 nights ahead, with and without operational actions such as escalation beds or a discharge push. Synthetic data. | TypeScript, Vite |
| [**spikemap-uk**](https://github.com/amirbnash-star/spikemap-uk) | Glowing 3D spike maps of UK cities from ONS Census 2021 and Scotland's Census 2022, rendered to 9:16 video and an interactive viewer. | Python, three.js |
| [**Dry Run**](https://github.com/amirbnash-star/dry-run) | Turns a real problem, such as running an A&E department through a winter surge, into a turn-based simulation you can rehearse. | HTML/JS, Claude artifacts |

**Trustworthy AI and research tools**

| Project | What it does | Stack |
|---|---|---|
| [**Trust Gate**](https://github.com/amirbnash-star/trust-gate) | Claude Code plugin that checks citations against PubMed, scores claims with a Bayesian model, and sends back answers that cite papers that don't exist. | TypeScript, PubMed API |
| [**Trust Ledger**](https://github.com/amirbnash-star/trust-ledger) | Scores how far you can trust an AI-researched answer, claim by claim, with a tamper-evident hash-chain audit log. | Next.js, Prisma |
| [**StudyBuddy AI**](https://github.com/amirbnash-star/studybuddy-ai) | AI avatar study partner for PhD students: voice, long-term memory, RAG over your papers, and mock viva practice. | Next.js, Claude, Turborepo |
| [**Voice Translator**](https://github.com/amirbnash-star/voice-translator) · [live demo](https://amirbnash-star.github.io/voice-translator/) | Live two-way voice interpreter in the browser. | Vanilla JS, Gemini |

**Quantitative finance and personal tools**

| Project | What it does | Stack |
|---|---|---|
| [**Algo Signal Lab**](https://github.com/amirbnash-star/algo-signal-lab) | Intraday mean-reversion research: VIX + random-forest regime filter and a vectorised backtester. | Python, scikit-learn, Flask |
| [**gbpusd-signal**](https://github.com/amirbnash-star/gbpusd-signal) | GBPUSD signal tool with risk sizing, a backtest that honestly reports no proven edge, and a Telegram bot. | Python |
| [**Financehub**](https://github.com/amirbnash-star/Financehub) | Personal portfolio strategist that builds and rebalances from documented rules. It never trades. | Python |
| [**Pocket Ledger**](https://github.com/amirbnash-star/pocket-ledger) | Phone-first personal finance app. | JavaScript |
| [**Telegram Weekly Planner**](https://github.com/amirbnash-star/telegram-weekly-planner) | Telegram bot that builds a weekly schedule from your tasks. | Python |

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?logo=mathworks&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)

Also: Seaborn, Matplotlib, ggplot2, SPSS, HPC clusters.

## How I work

I build with AI coding assistants such as Claude Code, and I design, review and test everything I publish.

---

<sub>Views and code here are my own and do not represent UKHSA.</sub>
