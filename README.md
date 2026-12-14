<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=00BFFF&width=700&lines=Research+Scientist;Neuroimaging+%26+MRI+Pipeline+Builder;Longitudinal+Cohort+Analyst;Neuroscience+PhD)](https://git.io/typing-svg)

# Travis Beckwith, PhD

### Neuroimaging · MRI Pipelines · Longitudinal Data · Reproducible Science

[![CV](https://img.shields.io/badge/CV-1A1A2E?style=for-the-badge&logo=readthedocs&logoColor=white)](https://travisbeckwith.github.io/CV)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-00CCBB?style=for-the-badge&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Travis_Beckwith)
[![ORCID](https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-6128-8464)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=wolY848AAAAJ&hl=en)
[![OpenAlex](https://img.shields.io/badge/OpenAlex-2C9CDB?style=for-the-badge&logoColor=white)](https://openalex.org/authors/A5067769252)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:travis.beckwith@gmail.com)

</div>

---

> *I turn my problems into programs. Neuroscience PhD. MRI pipelines, longitudinal data, reproducible science.*

15+ years extracting signal from complex biomedical and neuroimaging datasets, as principal neuroimaging analyst on three NIH-funded longitudinal cohorts, postdoctoral fellow in neurotrauma, neurotechnology consultant in 2025, and now as an AI domain expert. I build the infrastructure that makes analyses reproducible, not just the analyses.

**11 peer-reviewed publications · 405 citations · h-index: 10**

---

## 🧠 What I Work On

```
Multimodal MRI Analysis      fMRI · DTI · MRS · Volumetric
Pipeline Development         Containerized · HPC · BIDS-compliant
Longitudinal Modeling        Mixed-effects · MLM · Brain-behavior
AI & Neurotechnology         Model evaluation · Neurofeedback · Protocol design
```

---

## 🛠️ Tools & Pipelines

Organized by where each tool sits in a neuroimaging workflow, from acquisition through analysis.

**Data Acquisition & Conversion**

| Project | Description | Stack |
|---|---|---|
| [**BIDS_convert**](https://github.com/TravisBeckwith/BIDS_convert) | DICOM-to-BIDS converter across all major modalities with parallel processing and provenance archival | Shell |

**Processing Pipelines**

| Project | Description | Stack |
|---|---|---|
| [**dwiforge**](https://github.com/TravisBeckwith/dwiforge) | ML-enhanced DTI processing pipeline with checkpointing, structured logging, and automated QC; methods paper in preparation | Shell · Python |

**Extraction & Tabulation**

| Project | Description | Stack |
|---|---|---|
| [**fsglean**](https://github.com/TravisBeckwith/fsglean) | BIDS-aware extraction of FreeSurfer stats into tidy, longitudinal tables | Python |
| [**QSI-extract**](https://github.com/TravisBeckwith/QSI-extract) | BIDS-aware extraction of NODDI and DTI scalars from QSIPrep/QSIRecon into tidy longitudinal tables, with NODDI assumption auditing and QC propagation | Python |

**Statistical Analysis**

| Project | Description | Stack |
|---|---|---|
| [**neuromediate**](https://github.com/TravisBeckwith/neuromediate) | Mediation analysis framework for MRI data | Python |
| [**data-trance**](https://github.com/TravisBeckwith/data-trance) | Config-driven pipeline that diagnoses a column's distribution (skew, kurtosis, normality) before touching it, then recommends and applies the least-lossy appropriate transform; rule-based, ML, or DL recommender methods | Python |

**Novel Methods & Simulation**

| Project | Status | Description | Stack |
|---|---|---|---|
| [**SMILD**](https://github.com/TravisBeckwith/SMILD) | 🚧 Active: proof of concept verified on synthetic data; production two-branch solver (RotInv/LEMONADE) and ABCD Study validation planned (pending data access) | Novel voxelwise reliability measure for the Standard Model diffusion-MRI degeneracy; quantifies whether biophysical microstructure estimates (NODDI, SMT, WMTI) are actually identifiable from the data. Theory paper in `docs/` | Python |
| [**krige-bold**](https://github.com/TravisBeckwith/krige-bold) | 🧪 Pilot: synthetic-data validated (incl. ablation vs. rank-truncation alone); not yet benchmarked on real fMRI or against MPPCA/NORDIC | Geostatistical Functional Denoising for fMRI BOLD time series; combines Marchenko–Pastur random-matrix theory (objective signal/noise rank selection) with per-component functional kriging (spatially-varying smoothing) in place of one fixed isotropic kernel | Python |
| [**NERVES**](https://github.com/TravisBeckwith/NERVES) | ✅ Verified: core NDE math independently checked 3 ways; 2 real bugs found & fixed (report-writing crash, FA mislabeling); CI added | Normalized Entropy Representation of Voxelwise Eigenvalue Spectra for microstructural diffusion mapping | Python |
| [**kinetispect**](https://github.com/TravisBeckwith/kinetispect) | 🚧 Active | fMRS simulator for functional magnetic resonance spectroscopy | |

**Infrastructure & Utilities**

| Project | Description | Stack |
|---|---|---|
| [**NeuroRig**](https://github.com/TravisBeckwith/NeuroRig) | Assess your system's ability to run common MRI processing software | Python |
| [**maintainctl**](https://github.com/TravisBeckwith/maintainctl) | System-wide update & cache-cleanup CLI (merged successor to updoot-inator + del-doot-inator) | Shell |

**Other Research Tooling**

| Project | Description | Stack |
|---|---|---|
| [**surveykit-ml**](https://github.com/TravisBeckwith/surveykit-ml) | Statistical analysis and machine learning toolkit for survey data: factor analysis, reliability testing, group comparisons, and classification/clustering for reproducible research pipelines | Python |

---

## 📚 Other Projects

Outside the neuroimaging stack: writing, tooling, and career-adjacent projects.

| Project | Description | Stack |
|---|---|---|
| [**Comprehensive-Stats-Book**](https://github.com/TravisBeckwith/Comprehensive-Stats-Book) | In-depth statistics reference document | |
| [**gistcv**](https://github.com/TravisBeckwith/gistcv) | Uses your resume/CV to generate job search terms | JavaScript |
| [**NeuroVersatilist**](https://github.com/TravisBeckwith/NeuroVersatilist) | Website | HTML |

---

## 📄 Selected Publications

**Beckwith TJ**, Dietrich KN, Wright JP, Altaye M, Cecil KM. (2021). Criminal arrests associated with reduced regional brain volumes in an adult population with documented childhood lead exposure. *Environmental Research*, 201: 111559.
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.envres.2021.111559-blue)](https://doi.org/10.1016/j.envres.2021.111559)
Cited in a 2026 amicus brief filed by the American Academy of Pediatrics and others in the D.C. Circuit ([AWWA v. EPA](https://www.nrdc.org/sites/default/files/2026-04/2026-04-17_AAP_Corrected_Final_Amicus_Brief.pdf)).

**Beckwith T**, Cecil K, Altaye M, et al. (2020). Reduced gray matter volume and cortical thickness associated with traffic-related air pollution in a longitudinally studied pediatric cohort. *PLOS ONE*, 15(1): e0228092.
[![DOI](https://img.shields.io/badge/DOI-10.1371%2Fjournal.pone.0228092-blue)](https://doi.org/10.1371/journal.pone.0228092)
Altmetric Attention Score 431 (top 5% of all research outputs); covered by Reuters, Daily Mail, and ScienceDaily.

**Beckwith TJ**, Dietrich KN, Wright JP, Altaye M, Cecil KM. (2018). Reduced regional volumes associated with total psychopathy scores in an adult population with childhood lead exposure. *Neurotoxicology*, 67: 1–26.
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.neuro.2018.04.004-blue)](https://doi.org/10.1016/j.neuro.2018.04.004)

---

## 📊 GitHub Stats

<div align="center">

![Stats](./profile/stats.svg)
![Top Languages](./profile/top-langs.svg)

</div>

---

## 🔬 Core Stack

**Neuroimaging:** FSL · AFNI · FreeSurfer · fMRIPrep · SPM · MRtrix3 · ANTs · dipy

**Programming:** Python · R · SAS · MATLAB · Bash

**Infrastructure:** Docker · Singularity · HPC/SLURM · BIDS · Git

**Statistics:** Mixed-effects models · GLM · Mediation · Multivariate methods · Longitudinal trajectory analysis

**Languages:** English (native) · Spanish (basic)

---

## 📍 Currently

- 🤖 **Subject Matter Expert (Oracle)** @ [Outlier](https://outlier.ai): Neuroscience and biomedical AI model training and evaluation
- 🔭 **Independent software development:** open-source neuroimaging tools

---

<div align="center">

*Open to research scientist and imaging scientist roles at the intersection of rigorous science and real decisions.*

[![LinkedIn](https://img.shields.io/badge/Let's_Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/travisbeckwith-phd)

</div>
