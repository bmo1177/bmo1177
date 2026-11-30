<div align="center">
  <h1>Mohamed Oussama Belalia</h1>
  <p><strong>Medical AI · Edge Inference · Agentic Systems</strong></p>
  <p>MSc Software Engineering, Université Ibn Khaldoun Tiaret — 18/20, 3rd in class</p>
  <p>
    <a href="https://www.linkedin.com/in/mohamed-oussama-belalia-946481229/"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>&nbsp;
    <a href="mailto:mohamedoussama.belalia@gmail.com"><img src="https://img.shields.io/badge/Email-0F172A?style=flat-square&logo=gmail&logoColor=38BDF8" alt="Email" /></a>&nbsp;
    <a href="https://neuro-detect-lite.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-0F172A?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Live Demo" /></a>&nbsp;
    <a href="https://huggingface.co/subarufly17/neurodetectlite-models"><img src="https://img.shields.io/badge/Hugging_Face-0F172A?style=flat-square&logo=huggingface&logoColor=38BDF8" alt="Hugging Face" /></a>
  </p>
  <!-- TODO: add verified Upwork profile URL -->
  <!-- TODO: add verified CV or portfolio URL -->
</div>

---

## Profile

Two years of medical school, then software engineering. I build clinical decision support that survives a CPU, a clinician, and a peer reviewer. Currently extending NeuroDetect Lite into a journal manuscript — LFM2.5-VL-450M + 4-bit QLoRA on OASIS-3, targeting *Computers in Biology and Medicine*. Open to remote AI/ML Engineering, MLOps, and Agentic Systems roles (full-time, contract, freelance).

---

## Featured Work

**NeuroDetect Lite** — MSc Thesis<br/>
CPU-only 3-class Alzheimer's CDSS from structural MRI. A 7-channel 2.5D pipeline and LightAlzNet (0.63 M params, 1.93 MB INT8, ~10 ms CPU) feed Grad-CAM explanations and a 7-rule DSM-5 MMSE gate that lifts accuracy from 55.68% to 73.86% (McNemar *p* = 0.003). Co-authored with Kheireddine Belghitar; supervised by Prof. Tahar Zioual. [Repo](https://github.com/bmo1177/NeuroDetectLite) · [Live Demo](https://neuro-detect-lite.vercel.app) · [Thesis PDF](https://github.com/bmo1177/NeuroDetectLite/blob/main/writing-article/main.pdf) · [Weights](https://huggingface.co/subarufly17/neurodetectlite-models)

**ClinReasonViz** — IEEE PAIS'26 · [Paper (DOI)](https://doi.org/10.1109/PAIS69842.2026.11605307)<br/>
Visual reasoning platform for LLM-generated clinical cases, designed to build critical thinking in medical education. Co-author and presenter with Prof. Abdelkader Ouared.
<!-- TODO: add verified ClinReasonViz repository or demo URL -->

**ai-research-agent** — Autonomous LLM workflow<br/>
Daily arXiv and tech-intelligence pipeline: scheduled Telegram digests, OpenRouter model routing, lightweight agent orchestration, hardened systemd deployment. [Repo](https://github.com/bmo1177/ai-research-agent)

**HARIS** — Live full-stack<br/>
Bilingual phishing, smishing, and vishing awareness platform with LLM-assisted analysis, branching scenarios, and simulated calls. React, Supabase, Deno, Vercel. [Live](https://haris-two-xi.vercel.app) · [Repo](https://github.com/bmo1177/HARIS)

---

<details>
<summary><strong>Engineering Notes</strong></summary>

- **Selective INT8** — Conv2d layers quantized; Linear and classifier layers kept FP32; ~0.26% F1 degradation versus full precision.
- **Evaluation** — Patient-level 5-fold cross-validation; saliency maps on the final convolution block; calibration and error analysis for MCI/AD confusion.
- **Deployment** — ONNX Runtime CPU path; FastAPI service; Docker image; deterministic preprocessing and pinned model versions.

</details>

---

## Tech Stack

| Domain | Tools |
|---|---|
| **AI / ML & Edge** | PyTorch · ONNX Runtime · Hugging Face Transformers · QLoRA · TorchIO · scikit-learn |
| **Agentic & Backend** | FastAPI · Flask · LLM / RAG Agent Orchestration · PostgreSQL · SQL |
| **Full-Stack & Desktop** | TypeScript · React · Next.js · Tauri · Leaflet · Vercel |
| **Systems & MLOps** | Python · Linux (NixOS) · Docker · GitHub Actions · MLflow |

---

## Contribution Activity

<div align="center">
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
