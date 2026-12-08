<!-- Optional banner: drop an image at banner_.png in this repo and uncomment
<div align="center">
  <img src="banner_.png" alt="" style="width:100%; max-width:1000px;" />
</div>
-->

<div align="center">

# Janmajay Kumar

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=900&color=2F81F7&center=true&vCenter=true&width=800&lines=Physicist+who+builds+research+software;Neural+operators+%E2%80%A2+PyTorch+%E2%80%A2+HPC;Simulation%2C+measurement+data%2C+reproducible+pipelines" alt="Typing SVG" />
</a>

<br/>

[![Website](https://img.shields.io/badge/Portfolio-janmajay.de-2F81F7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://janmajay.de)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jkiit-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jkiit/)
[![Email](https://img.shields.io/badge/Email-contact@janmajay.de-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@janmajay.de)
[![Location](https://img.shields.io/badge/Tübingen-Germany-16A34A?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

## 🧭 About

I work where a hard numerical problem meets code that other people have to run — **simulation**,
**machine learning on measurement data**, and the pipelines and validation around both.

```python
class JanmajayKumar:
    role        = "Physicist · Research Software Engineer"
    doctorate   = "Neural operator models (Univ. Tübingen, dissertation in writing)"
    current     = "Doppler lidar wind retrievals @ Deutscher Wetterdienst"
    background  = ["LEGEND @ Gran Sasso", "GEANT4 Monte Carlo", "production RAG systems"]
    principle   = "A model that works is not a model that is understood."
```

> Everything I build I try to make reproducible by someone who is not me:
> **tests, containers, CI — and a written account of where the method stops working.**

---

## 🛠️ Stack

<div align="center">

**Core**

<img src="https://skillicons.dev/icons?i=py,cpp,pytorch,sklearn,linux,bash&theme=dark" />

**Services & data**

<img src="https://skillicons.dev/icons?i=fastapi,flask,django,react,ts,neo4j,mysql,nginx&theme=dark" />

**Practice**

<img src="https://skillicons.dev/icons?i=docker,git,githubactions,latex&theme=dark" />

</div>

<div align="center">

![HPC](https://img.shields.io/badge/HPC_&_GPU_clusters-444?style=flat-square)
![HDF5](https://img.shields.io/badge/HDF5-444?style=flat-square)
![ROOT](https://img.shields.io/badge/ROOT-444?style=flat-square)
![GEANT4](https://img.shields.io/badge/GEANT4-444?style=flat-square)
![CMake](https://img.shields.io/badge/CMake-444?style=flat-square)
![Optuna](https://img.shields.io/badge/Optuna-444?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain-444?style=flat-square)

</div>

---

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

### 🌀 neuralFRG
**Neural operators for numerical simulation**

The full codebase behind my doctoral research — public so the results can be reproduced.

- Classical solver validated against published reference values across **four universality classes**, numerical error separated from truncation error
- Parallelised data generation (HDF5) on HPC clusters, GPU training in PyTorch
- **Fourier Neural Operator** mapping initial conditions → full solution trajectories
- Physics-informed variant using an analytic decomposition to absorb stiff dynamics

I also published the **failure** of the naive physics-informed approach — 25–52 % error — as a standalone result with its cause, rather than tuning until it looked acceptable.

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HDF5](https://img.shields.io/badge/-HDF5-555?style=flat-square)

[`→ repository`](https://github.com/QED137/PINN-electroweak/tree/main/neuralfrag_V.0.2)

</td>
<td width="50%" valign="top">

### ⚛️ GEANT4 Neutron Capture
**Monte Carlo transport in C++**

Standalone simulation for the water Cherenkov veto of the LEGEND neutrinoless double beta decay experiment.

- Neutron thermalisation and capture in Gd-doped water; QGSP_BIC_HP with thermal S(α,β) scattering; run-time material switching
- Reproduces the accepted **~85–90 %** Gd capture share at 0.1 wt% (100k events, ±0.3 %), cross-checked independently
- Parameter scans that informed a **detector design parameter**
- ROOT output, Python analysis layer, Dockerfile for reproducible builds

![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/-CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[`→ repository`](https://github.com/QED137/GEANT4_Neutron_Capture_LEGEND1000)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎬 CineBot
**Multimodal retrieval system** · [live](https://cinebot.janmajay.de)

Retrieval-augmented system over text *and* images. Built as my WBS Coding School graduation project, since rebuilt and deployed on a server I administer.

- Visual identification from posters and clips (CLIP)
- Semantic retrieval over plots and reviews
- **Neo4j** knowledge graph connecting queries to entities
- Prototyped in Streamlit → rebuilt with FastAPI/Pydantic + React/TypeScript

![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square)
![Neo4j](https://img.shields.io/badge/-Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

[`→ repository`](https://github.com/QED137/CineBot)

</td>
<td width="50%" valign="top">

### 📡 Doppler lidar retrievals
**Machine learning on remote-sensing data** · *in progress*

Joint project with the **Deutscher Wetterdienst** correcting systematic error in lidar wind measurements.

- 600,000+ records across several independently operated instruments and locations
- Seven model families benchmarked under Bayesian hyperparameter search
- **Spatial leave-location-out** cross-validation rather than random splits, plus demonstrated transfer to a second instrument
- Per-prediction uncertainty via quantile regression

*Publication in preparation — code not yet public.*

![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Optuna](https://img.shields.io/badge/-Optuna-035?style=flat-square)

</td>
</tr>
</table>

### Also here
[`PIML`](https://github.com/QED137/PIML) physics-informed ML experiments ·
[`HiggsBosonML`](https://github.com/QED137/HiggsBosonML) signal/background classification ·
[`Probabilistic-Machine-Learning`](https://github.com/QED137/Probabilistic-Machine-Learning) Bayesian inference

---

## 🎓 Background

| | |
|---|---|
| **Doctoral candidate, Physics** | University of Tübingen — neural operator models · dissertation in writing |
| **M.Sc. Astro- and Particle Physics** | University of Tübingen |
| **M.Sc. Physics** | Indian Institute of Technology (IIT) Delhi |
| **Research** | 4 years in the LEGEND collaboration (Gran Sasso) · ongoing project with the DWD |
| **Industry** | Production RAG system shipped and maintained · full-stack engineering |

---

<div align="center">

<img height="150" src="https://github-readme-stats.vercel.app/api?username=QED137&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=QED137&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

<br/>

<img src="https://streak-stats.demolab.com?user=QED137&theme=tokyonight&hide_border=true" />

</div>

<div align="center">
  <sub>Open to research software engineering, scientific computing and ML research roles.</sub>
</div>
