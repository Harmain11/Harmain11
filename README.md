<div align="center">

# Harmain Dastgir

**AI & Machine Learning Researcher · Tech Lead · Software Engineer**

Transformer weight-space research · Neural network reliability · Mathematical foundations of machine learning

I investigate how neural networks can be understood, modified and made more reliable through principled interventions in their parameters. My work combines mathematical analysis, controlled experiments and reproducible research with applied AI engineering.

[![Research profile](https://img.shields.io/badge/Research-Profile-176679?style=flat-square)](https://harmain11.github.io/fluid-tensors/harmain-dastgir.html)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--1090--545X-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0004-1090-545X)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Research-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/Harmain1)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square)](https://www.linkedin.com/in/harmain-mughal-7b1845379)

[![Fluid Tensors — open transformer weight-space research](https://raw.githubusercontent.com/Harmain11/fluid-tensors/main/docs/assets/social-cover.png)](https://harmain11.github.io/fluid-tensors/)

**Research update · December 5, 2026 · Pakistan**

[Publications](#publications) · [Featured research](#featured-research--fluid-tensors) · [Research directions](#ongoing-research-directions) · [Engineering](#selected-engineering-work) · [Collaboration](#collaboration)

</div>

## Research overview

My primary research interests are **weight-space programming, transformer interpretability, model editing, neural symmetry and functional information geometry**. I aim to connect mathematical principles with experimentally testable methods for understanding and controlling neural networks, with particular attention to failure cases, numerical stability and reproducibility.

## Publications

Four research publications: two solo-authored research preprints and two co-authored journal review articles. [Download BibTeX references](publications.bib) for citation managers, or visit the original publication records below.

| Date | Publication | Type & access |
| :--- | :--- | :--- |
| Dec 2, 2026 | **Fluid Tensors: Predicting Interactions Between Transformer Weight Edits** | Zenodo preprint · [DOI](https://doi.org/10.5281/zenodo.24746619) · [Code & supplement](https://github.com/Harmain11/fluid-tensors-edit-interactions) |
| Nov 16, 2026 | **One Frozen Edit, Four Ways to Ask: Prompt-Conditioned Functional Effects in a Transformer** | Zenodo preprint · [DOI](https://doi.org/10.5281/zenodo.24338059) · [Code & evidence](https://github.com/Harmain11/fluid-tensors) |
| Mar 30, 2026 | **Artificial Intelligence for Tax Revenue Forecasting and Compliance Risk Detection Using Economic Indicators and Historical Taxation Data in Pakistan** | Journal review article (co-authored) · [Publication](https://www.rcresearcharchive.com/index.php/Journal/article/view/1232) · [DOI](https://doi.org/10.5281/zenodo.24688988) |
| Mar 29, 2026 | **Machine Learning-Based Predictive Modeling of Microbial Community Shifts in Soil Ecosystems Under Climate-Induced Drought Stress** | Journal review article (co-authored) · [Publication](https://rcresearcharchive.com/index.php/Journal/article/view/1230) · [DOI](https://doi.org/10.5281/zenodo.24660450) |

## Featured research · Fluid Tensors

**Start here:** [Latest paper and numerical supplement](https://github.com/Harmain11/fluid-tensors-edit-interactions) · [Interactive Paper 1 results](https://huggingface.co/spaces/Harmain1/fluid-tensors-paper1) · [Open replication challenge](https://github.com/Harmain11/fluid-tensors/blob/main/docs/REPLICATION_CHALLENGE.md)

An open research program studying how interventions in transformer weights affect model behavior, how those effects depend on prompts, and how multiple interventions interact.

### Paper 2 — Predicting Interactions Between Transformer Weight Edits

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24746619.svg)](https://doi.org/10.5281/zenodo.24746619)

Can local curvature measurements near the original model predict interactions between weight edits at larger scales? This exploratory study analyzes archived experiments on Qwen2.5-0.5B and SmolLM2-360M, using ARC-Easy and BoolQ diagnostic tasks.

| Model | Mean NLL R² | Mean sign agreement | Recorded gate |
| :--- | ---: | ---: | :--- |
| Qwen2.5-0.5B | 0.907791 | 0.957522 | Pass |
| SmolLM2-360M | 0.937893 | 0.840341 | Fail |

**The overall two-model criterion failed.** The recorded interaction estimates are sensitive to finite-difference step size, numerical precision and small interaction magnitudes. The public numerical supplement supports offline arithmetic verification and figure regeneration, not full independent model-side replication.

[Read the preprint](https://doi.org/10.5281/zenodo.24746619) · [Research website & figures](https://harmain11.github.io/fluid-tensors-edit-interactions/) · [Repository](https://github.com/Harmain11/fluid-tensors-edit-interactions) · [Public numerical supplement](https://github.com/Harmain11/fluid-tensors-edit-interactions/blob/main/downloads/Paper_2_Public_Supplement.zip)

### Paper 1 — One Frozen Edit, Four Ways to Ask

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24338059.svg)](https://doi.org/10.5281/zenodo.24338059)

How does the measured effect of one frozen transformer weight intervention change when the same questions are presented with different wording? This study investigates Qwen2.5-1.5B-Instruct using signed and rotated control directions, wording comparisons and a separate 64-question within-model GPU confirmation. First published November 16, 2026; Version 3 updated November 18, 2026.

| Confirmation measure | Recorded observation |
| :--- | ---: |
| Fresh questions in the within-model check | **64** |
| Positive matched signed-edit contrasts | **62 / 64** |
| Mean matched signed-edit contrast | **+0.193491** |
| Question-bootstrap 95% interval | **[+0.166896, +0.219002]** |
| Mean matched rotated-direction control | **+0.004060** |

<p align="center">
  <a href="https://github.com/Harmain11/fluid-tensors/blob/main/docs/assets/p1_confirmation_condition_contrasts.png"><img src="https://raw.githubusercontent.com/Harmain11/fluid-tensors/main/docs/assets/p1_confirmation_condition_contrasts.png" alt="Fresh-question response contrast and rotated-direction control, with bootstrap intervals" width="48%"></a>
  <a href="https://github.com/Harmain11/fluid-tensors/blob/main/docs/assets/p1_confirmation_matched_vs_raw.png"><img src="https://raw.githubusercontent.com/Harmain11/fluid-tensors/main/docs/assets/p1_confirmation_matched_vs_raw.png" alt="Raw versus token-count matched response contrasts across 64 questions" width="48%"></a>
</p>

[Read the preprint](https://doi.org/10.5281/zenodo.24338059) · [Interactive Hugging Face explorer](https://huggingface.co/spaces/Harmain1/fluid-tensors-paper1) · [Research article](https://harmain11.github.io/fluid-tensors/papers/one-frozen-edit.html) · [Code & evidence](https://github.com/Harmain11/fluid-tensors) · [Replication challenge](https://github.com/Harmain11/fluid-tensors/blob/main/docs/REPLICATION_CHALLENGE.md)

> **Scientific scope:** Both Fluid Tensors papers are preprints and have not been peer reviewed. Paper 1 measures final-token logit-response contrasts rather than answer accuracy; its confirmation uses the same selected model and edit. Neither paper demonstrates general-purpose model repair or independent cross-model replication of Paper 1's finding. Paper 2 reports its failed overall criterion rather than claiming universal prediction.

## Ongoing research directions

Alongside the public Fluid Tensors studies, my current research explores mathematical foundations of neural network behavior and their connections to practical machine learning systems.

| Research direction | Focus |
| :--- | :--- |
| Neural symmetry & mathematical foundations | Function-preserving transformations, information geometry and the constraints governing parameter-space interventions. |
| Neural self-healing | Recovery of neural network functions following parameter corruption. |
| Programmable neural networks | Selective weight-space interventions and controlled functional changes. |
| Continual learning | Acquisition of new information while preserving previously learned behavior. |
| Computational efficiency | Investigating mathematical structure and methods for reducing unnecessary computation. |

Current work includes manuscript preparation, evidence consolidation, and assessing the scope and limitations of these research directions. They are ongoing research topics, not claims of general-purpose solved technologies. Unpublished results and technical materials are kept private.

## Applied machine learning publications

**Tax revenue forecasting and compliance risk detection** — Unzur Naveed, Harmain Dastgir and Aroob Bin Habib. *Research Consortium Archive*, 4(2), 6472–6486 (2026). A co-authored review of econometric and machine learning approaches to tax forecasting, anomaly detection, compliance risk monitoring, and responsible implementation in Pakistan.

**Soil microbiome and climate-induced drought stress** — Somal Munir, Muhammad Ikram, Tanveer Iqbal, Tauqeer Nasir and Harmain Dastgir. *Research Consortium Archive*, 4(2) (2026). A co-authored review of machine learning methods for predicting drought-related microbial community changes, including ensemble models, explainable AI, graph neural networks and multi-omics integration.

## Selected engineering work

My engineering work spans applied machine learning, model deployment and AI-enabled software systems. I prioritize working implementations, measurable evaluation and maintainable research tooling.

| Project | Focus |
| :--- | :--- |
| [Fluid Tensors](https://github.com/Harmain11/fluid-tensors) | Reproducible research infrastructure, Python analysis, archived evidence and scientific visualization. |
| [Fluid Tensors — edit interactions](https://github.com/Harmain11/fluid-tensors-edit-interactions) | Numerical verification, interaction diagnostics and reproducible figures. |
| [Cross-Chain-Hub](https://github.com/Harmain11/Cross-Chain-Hub) | AI-assisted smart-contract development tooling. |
| [Segment Anything 2 ONNX](https://github.com/Harmain11/segment-anything-2-onnx) | Computer vision and ONNX model deployment. |

## Research & engineering toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Research practice: controlled experiments, mathematical analysis, CPU/GPU validation, archived numerical evidence, transparent negative results and reproducible evaluation.

## Research standards

- **Evidence:** Distinguish mathematical feasibility, numerical verification, within-model confirmation and independent replication.
- **Transparency:** Report failed criteria and limitations alongside positive findings; do not treat a preprint as a peer-reviewed result.
- **Reproducibility:** Provide public analysis scripts, recorded configurations and numerical supplements where redistribution is permitted.
- **Responsible disclosure:** Keep unpublished technical materials private until they are ready for release.

## Collaboration

I welcome constructive criticism, independent replication and research collaborations in transformer interpretability, weight-space programming, neural network reliability and applied machine learning. For open research feedback, use [Fluid Tensors issues](https://github.com/Harmain11/fluid-tensors/issues) or [Paper 2 issues](https://github.com/Harmain11/fluid-tensors-edit-interactions/issues).

<div align="center">

[Researcher profile](https://harmain11.github.io/fluid-tensors/harmain-dastgir.html) · [ORCID](https://orcid.org/0009-0004-1090-545X) · [Hugging Face](https://huggingface.co/Harmain1) · [LinkedIn](https://www.linkedin.com/in/harmain-mughal-7b1845379)

<sub>Research author: Harmain Dastgir · GitHub: Harmain11 (Harmain Mughal) · AI and weight-space research in Pakistan.</sub>

</div>
