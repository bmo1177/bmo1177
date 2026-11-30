<div align="center">

  <h1>Mohamed Oussama Belalia</h1>

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=1400&color=0EA5E9&center=true&vCenter=true&width=720&height=40&lines=Medical+AI+that+runs+on+a+CPU;Edge+inference+and+quantization;Agentic+systems+that+ship;Open+to+remote+AI%2FML+roles" alt="Typing animation: Medical AI that runs on a CPU, edge inference, agentic systems, open to remote AI/ML roles" />

  <p><strong>AI Engineer · Medical AI · Edge Inference · Agentic Systems</strong></p>
  <p>MSc Software Engineering, Université Ibn Khaldoun Tiaret. Graduated 2026 with 18/20, ranked 3rd in class.</p>

  <p>
    <a href="https://www.linkedin.com/in/mohamed-oussama-belalia-946481229/"><img src="https://img.shields.io/badge/LinkedIn-0F172A?style=flat-square&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>&nbsp;
    <a href="mailto:mohamedoussama.belalia@gmail.com"><img src="https://img.shields.io/badge/Email-0F172A?style=flat-square&logo=gmail&logoColor=38BDF8" alt="Email" /></a>&nbsp;
    <a href="https://neuro-detect-lite.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-0F172A?style=flat-square&logo=vercel&logoColor=38BDF8" alt="Live Demo" /></a>&nbsp;
    <a href="https://huggingface.co/subarufly17/neurodetectlite-models"><img src="https://img.shields.io/badge/Hugging_Face-0F172A?style=flat-square&logo=huggingface&logoColor=38BDF8" alt="Hugging Face" /></a>&nbsp;
    <img src="https://img.shields.io/badge/Status-Open_to_remote_roles-0F172A?style=flat-square&labelColor=0F172A&color=38BDF8" alt="Open to remote roles" />
  </p>

  <p>
    <a href="#profile">Profile</a> ·
    <a href="#featured-work">Featured Work</a> ·
    <a href="#more-work">More Work</a> ·
    <a href="#tech-stack">Tech Stack</a> ·
    <a href="#github-activity">GitHub Activity</a>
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
  <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=bmo1177&hide_border=true&border_radius=12" width="540" />
</picture>

<br/><br/>

<!-- Stats + languages -->
<table>
  <tr>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=bmo1177&show_icons=true&include_all_commits=true&rank_icon=github&title_color=38BDF8&text_color=CBD5E1&icon_color=38BDF8&bg_color=0F172A&border_color=1E293B&border_radius=12" />
        <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=bmo1177&show_icons=true&include_all_commits=true&rank_icon=github&title_color=0284C7&text_color=334155&icon_color=0284C7&bg_color=F8FAFC&border_color=E2E8F0&border_radius=12" />
        <img alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=bmo1177&show_icons=true&include_all_commits=true&border_radius=12" width="400" />
      </picture>
    </td>
    <td align="center">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=bmo1177&layout=compact&langs_count=6&hide=jupyter%20notebook&title_color=38BDF8&text_color=CBD5E1&bg_color=0F172A&border_color=1E293B&border_radius=12" />
        <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=bmo1177&layout=compact&langs_count=6&hide=jupyter%20notebook&title_color=0284C7&text_color=334155&bg_color=F8FAFC&border_color=E2E8F0&border_radius=12" />
        <img alt="Most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=bmo1177&layout=compact&langs_count=6&hide=jupyter%20notebook&border_radius=12" width="340" />
      </picture>
    </td>
  </tr>
</table>

<br/>

<!-- Contribution graph -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=bmo1177&bg_color=0F172A&color=38BDF8&line=38BDF8&point=F8FAFC&area=true&area_color=38BDF8&hide_border=true&radius=12" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-activity-graph.vercel.app/graph?username=bmo1177&bg_color=F8FAFC&color=0284C7&line=0284C7&point=0F172A&area=true&area_color=0284C7&hide_border=true&radius=12" />
  <img alt="Contribution activity graph" src="https://github-readme-activity-graph.vercel.app/graph?username=bmo1177&hide_border=true" width="100%" />
</picture>

<br/><br/>

<!-- Productive time of day (UTC+1) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bmo1177&theme=github_dark&utcOffset=1" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bmo1177&theme=default&utcOffset=1" />
  <img alt="When I commit during the day" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=bmo1177&theme=default&utcOffset=1" width="540" />
</picture>

<br/><br/>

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
