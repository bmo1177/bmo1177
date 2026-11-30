<div align="center">

  <h1>Mohamed Oussama Belalia</h1>

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=1400&color=0EA5E9&center=true&vCenter=true&width=720&height=40&lines=Medical+AI+that+runs+on+a+CPU;Edge+inference+and+quantization;Agentic+systems+that+ship;Open+to+remote+AI%2FML+roles" alt="Medical AI that runs on a CPU, edge inference, agentic systems, open to remote AI/ML roles" />

  <p><strong>AI Engineer · Medical AI · Edge Inference · Agentic Systems</strong></p>
  <p>MSc Software Engineering, Université Ibn Khaldoun Tiaret. Graduated 2026 with 18/20, ranked 3rd in class.<br/>Based in Algeria (UTC+1), working remotely.</p>

  <p>
    <a href="https://www.linkedin.com/in/mohamed-oussama-belalia-946481229/"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc%2BPHBhdGggZmlsbD0nIzM4QkRGOCcgZD0nTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Jy8%2BPC9zdmc%2B" alt="LinkedIn" /></a>&nbsp;
    <a href="mailto:mohamedoussama.belalia@gmail.com"><img src="https://img.shields.io/badge/Email-0F172A?style=flat-square&logo=gmail&logoColor=38BDF8" alt="Email" /></a>&nbsp;
    <a href="https://neuro-detect-lite.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-0F172A?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Live Demo" /></a>&nbsp;
    <a href="https://huggingface.co/subarufly17/neurodetectlite-models"><img src="https://img.shields.io/badge/Hugging_Face-0F172A?style=flat-square&logo=huggingface&logoColor=38BDF8" alt="Hugging Face" /></a>&nbsp;
    <img src="https://img.shields.io/badge/Status-Open_to_remote_roles-0F172A?style=flat-square&labelColor=0F172A&color=38BDF8" alt="Open to remote roles" />
  </p>

  <br/>

  <p>
    <a href="#profile">Profile</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#featured-work">Featured Work</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#more-work">More Work</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#how-i-can-help">How I Can Help</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#tech-stack">Tech Stack</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="#github-activity">GitHub Activity</a>
  </p>

  <!-- TODO: add verified Upwork profile URL -->
  <!-- TODO: add verified CV or portfolio URL -->
</div>

---

## Profile

I spent two years in medical school before switching to software engineering, and I kept both. That means I can sit with a clinician, understand why a model output is or is not usable in practice, and then build the pipeline, the evaluation and the deployment around it.

I build for three audiences at once: a CPU with no GPU behind it, a clinician who has to trust the output, and a peer reviewer who will check the statistics.

**Right now:** extending NeuroDetect Lite into a journal manuscript, using LFM2.5-VL-450M with 4-bit QLoRA on OASIS-3, targeting *Computers in Biology and Medicine*.

**What I am looking for:** remote AI/ML Engineering, MLOps and Agentic Systems roles, whether full-time, contract or freelance. The skills carry well beyond healthcare: quantization and edge deployment, rigorous evaluation on small datasets, LLM agent pipelines, and full-stack delivery with React, TypeScript and Supabase.

**Longer term:** building AI products in health and biotech, with doctoral research as a parallel track.

---

## Featured Work

### NeuroDetect Lite · MSc Thesis

CPU-only 3-class Alzheimer's clinical decision support from structural MRI. A 7-channel 2.5D pipeline and LightAlzNet feed Grad-CAM explanations and a 7-rule DSM-5 MMSE gate. Co-authored with Kheireddine Belghitar, supervised by Prof. Tahar Zioual.

<div align="center">
<table>
  <tr>
    <td align="center"><strong>0.63 M</strong><br/>parameters</td>
    <td align="center"><strong>1.93 MB</strong><br/>INT8 model size</td>
    <td align="center"><strong>~10 ms</strong><br/>CPU inference</td>
    <td align="center"><strong>55.68% to 73.86%</strong><br/>accuracy with MMSE gate<br/>(McNemar <em>p</em> = 0.003)</td>
  </tr>
</table>
</div>

```mermaid
flowchart LR
    A["Structural MRI"] --> B["7-channel<br/>2.5D slices"]
    B --> C["LightAlzNet<br/>0.63 M params, INT8"]
    C --> D["Grad-CAM<br/>explanation"]
    C --> E["3-class<br/>prediction"]
    M["MMSE score"] --> F{"7-rule<br/>DSM-5 gate"}
    E --> F
    F --> G["Final decision<br/>73.86% accuracy"]
```

[Repo](https://github.com/bmo1177/NeuroDetectLite) · [Live Demo](https://neuro-detect-lite.vercel.app) · [Thesis PDF](https://github.com/bmo1177/NeuroDetectLite/blob/main/writing-article/main.pdf) · [Weights](https://huggingface.co/subarufly17/neurodetectlite-models)

### ClinReasonViz · IEEE PAIS'26

Visual reasoning platform for LLM-generated clinical cases, designed to build critical thinking in medical education. Co-author and presenter with Prof. Abdelkader Ouared.

[Paper (DOI)](https://doi.org/10.1109/PAIS69842.2026.11605307)

<!-- TODO: add verified ClinReasonViz repository or demo URL -->

### ai-research-agent · Autonomous LLM workflow

A daily arXiv and tech-intelligence pipeline that runs without me touching it: scheduled Telegram digests, OpenRouter model routing, lightweight agent orchestration and a hardened systemd deployment.

[Repo](https://github.com/bmo1177/ai-research-agent)

### HARIS · Live full-stack

Bilingual (English and Arabic) phishing, smishing and vishing awareness platform for high school students, with LLM-assisted analysis, branching scenarios and simulated calls. Built with React, Supabase, Deno and Vercel.

[Live](https://haris-two-xi.vercel.app) · [Repo](https://github.com/bmo1177/HARIS)

<details>
<summary><strong>Engineering Notes</strong></summary>

<br/>

- **Selective INT8:** Conv2d layers are quantized, while Linear and classifier layers stay FP32. The cost is about 0.26% F1 against full precision.
- **Evaluation:** patient-level 5-fold cross-validation, saliency maps on the final convolution block, plus calibration and error analysis for the MCI/AD confusion.
- **Deployment:** ONNX Runtime CPU path, FastAPI service, Docker image, deterministic preprocessing and pinned model versions.

</details>

---

## More Work

- **GRADE-Med Studio:** AI-powered authoring platform for medical practical sessions.
- **ReasoningLab:** adaptive medical simulation platform that selects cases with multi-criteria decision analysis (MCDA).
- **Stroop benchmark:** multi-model Stroop test study across vision-language models, testing a language-binding hypothesis.
- **Demand forecasting:** end-to-end forecasting project built as a portfolio piece for food manufacturing ML.

<!-- TODO: add a verified repo or write-up link for each item above, or delete the ones you cannot link -->

---

## How I Can Help

- **Edge and CPU deployment:** shrinking vision and language models so they run fast without a GPU, with quantization that is measured, not assumed.
- **Clinical and research AI:** prototypes with proper evaluation, explainability and statistics, built to survive a reviewer.
- **Agentic pipelines:** scheduled, observable LLM workflows with model routing and sane failure handling.
- **Full-stack AI products:** React, TypeScript and Supabase front ends wired to Python services, shipped to production.

Reach me by [email](mailto:mohamedoussama.belalia@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/mohamed-oussama-belalia-946481229/).

---

## Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,sklearn,fastapi,flask,docker,postgres,linux,nix,githubactions,ts,react,nextjs,supabase,vercel&perline=15" alt="Python, PyTorch, scikit-learn, FastAPI, Flask, Docker, PostgreSQL, Linux, Nix, GitHub Actions, TypeScript, React, Next.js, Supabase, Vercel" />
</div>

<br/>

| Domain | Tools |
|---|---|
| **AI / ML & Edge** | PyTorch · ONNX Runtime · Hugging Face Transformers · QLoRA · TorchIO · scikit-learn |
| **Agentic & Backend** | FastAPI · Flask · LangChain · LLM / RAG Agent Orchestration · PostgreSQL · SQL |
| **Full-Stack & Desktop** | TypeScript · React · Next.js · Supabase · Tauri · Leaflet · Vercel |
| **Systems & MLOps** | Python · Linux (NixOS) · Docker · GitHub Actions · MLflow |

---

## GitHub Activity

<div align="center">

<!-- Streak -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=bmo1177&hide_border=true&background=0F172A&ring=38BDF8&fire=38BDF8&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=38BDF8&sideLabels=94A3B8&dates=94A3B8&stroke=1E293B&border_radius=12" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=bmo1177&hide_border=true&background=F8FAFC&ring=0284C7&fire=0284C7&currStreakNum=0F172A&sideNums=0F172A&currStreakLabel=0284C7&sideLabels=475569&dates=475569&stroke=E2E8F0&border_radius=12" />
  <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=bmo1177&hide_border=true&border_radius=12" width="560" />
</picture>

<br/><br/>

<!-- Row 1: profile details with yearly contribution chart, and stats -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=bmo1177&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=bmo1177&theme=default" />
    <img alt="Profile details" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=bmo1177&theme=default" width="48%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=bmo1177&theme=github_dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=bmo1177&theme=default" />
    <img alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=bmo1177&theme=default" width="48%" />
  </picture>
</p>

<!-- Row 2: top languages and productive time -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=bmo1177&layout=compact&langs_count=6&hide=jupyter%20notebook,nsis,cython&title_color=38BDF8&text_color=CBD5E1&bg_color=0F172A&border_color=1E293B&border_radius=12" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=bmo1177&layout=compact&langs_count=6&hide=jupyter%20notebook,nsis,cython&title_color=0284C7&text_color=334155&bg_color=F8FAFC&border_color=E2E8F0&border_radius=12" />
    <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=bmo1177&layout=compact&langs_count=6&hide=jupyter%20notebook,nsis,cython&border_radius=12" width="48%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bmo1177&theme=github_dark&utcOffset=1" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bmo1177&theme=default&utcOffset=1" />
    <img alt="When I commit during the day" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bmo1177&theme=default&utcOffset=1" width="48%" />
  </picture>
</p>

<br/>

<!-- Snake -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bmo1177/bmo1177/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bmo1177/bmo1177/output/github-contribution-grid-snake.svg" />
  <img alt="Contribution grid snake animation" src="https://raw.githubusercontent.com/bmo1177/bmo1177/output/github-contribution-grid-snake.svg" />
</picture>

</div>

---

<div align="center">
  <em>وَأَنَّ سَعْيَهُ سَوْفَ يُرَىٰ</em>
</div>
