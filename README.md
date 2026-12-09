<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Anton Osipov — ML Research Engineer" src="assets/banner-dark.svg" width="100%">
</picture>

Computer Vision researcher and ML systems engineer based in Yekaterinburg (BSc AI Algorithms, Ural Federal University). I work on **3D face geometry, gaze & head-pose estimation, synthetic data pipelines, large-scale ranking/RecSys**, and **local-first AI tools**.

Leading author of an upcoming research paper on cross-domain gaze estimation and fixed-budget synthetic data substitution.

---

### Selected Open-Source Systems

| Project | What it is | Architecture & Measured Results |
|---|---|---|
| [**Study Studio**](https://github.com/k0luchiy/study-studio) | Local-first RAG & study workbench *(solo)* | Hybrid dense (`EmbeddingGemma 2`) + exact BM25 + RRF search with line/page/timestamp anchors; DTW lecture-slide alignment; SM-2 flashcards, glossary & verbatim citations tutor; 36-method daemon API; 6 interfaces (CLI, TUI, Web Studio, VS Code, MCP, daemon); ~111k LOC, **1,800+ tests**. |
| [**Avito ML Cup 2026**](https://github.com/k0luchiy/AvitoMLHack) | Personal feed ranking (`avito-rank`, *primary contributor*) | 4 orthogonal model families (`SoloTransformerRanker`, `DecoupledTransformerRanker`, heterogeneous `FeedGraphRanker`, LightGBM/CatBoost + RQ-KMeans semantic IDs) + 5-fold OOF Stage-2; strict zero-leakage temporal validation; **+0.0392 Val NDCG** (`0.3533 → 0.3925`) & **+0.0366 Public LB** (`0.3461 → 0.3827`); 91 formal hypotheses, 212 experiments, **343 tests**. |
| [**TMK Decision Studio**](https://github.com/k0luchiy/tmk-decision-studio) | IT make-or-buy estimator — **1st Place at RadioHack 4.0** *(TMK++ track)* | Decomposes IT briefs into 3 execution scenarios (in-house / contractor / hybrid) with P10–P90 cost & schedule ranges, TCO, break-even, Data Hub versioning & PDF/XLSX/JSON export; React 18 + Fastify 5 + shared TypeScript/zod; **321 tests**. |
| [**R2D2 (`R2_yandex_station`)**](https://github.com/k0luchiy/R2_yandex_station) | Voice & text gateway for Yandex Station → `opencode` *(solo)* | Engineered around Alice's hard 4.5s timeout (`p50 = 1.67s` voice path) with persistent SQLite sessions, async Telegram escalation, and Telegram-brokered agent permissions; **1,068 tests**. |

<details>
<summary>Product snapshots — Study Studio &amp; TMK Decision Studio</summary>
<br>

| Study Studio — Search & Reader | TMK Decision Studio — Scenario Overview |
|---|---|
| <img src="https://raw.githubusercontent.com/k0luchiy/study-studio/main/docs/assets/screenshots/web-studio-search.png" alt="Study Studio Search & Reader" width="420"> | <img src="https://raw.githubusercontent.com/k0luchiy/tmk-decision-studio/main/docs/screenshots/02-overview.png" alt="TMK Decision Studio Overview" width="420"> |

</details>

---

### Private Research Work (GitLab — *access available on request*)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/research-pipeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/research-pipeline-light.svg">
  <img alt="Private Research Ecosystem — mpfbgen, faceswap_gen, behan" src="assets/research-pipeline-dark.svg" width="100%">
</picture>

My core Computer Vision and synthetic-data research lives in private repositories on [**gitlab.com/k0luchiy**](https://gitlab.com/k0luchiy):

- **`behan`** *(primary author, 75%+ commits)* — Research framework for **gaze estimation, head-pose estimation & multi-task learning** (~50k LOC Python: 20+ dataset loaders, 50+ experimental protocols, 6D/quaternion geodesic losses, `QuatRoPE` transformer, Pinball quantile uncertainty, 22-backbone benchmark). Studies fixed-budget synthetic substitution (**−2.66° on Columbia**, **−1.13° on MPII** at 25% synthetic share) and test-framing effects (**18.20° → 2.66°** matched crop).
- **`mpfbgen`** *(primary author, 86% commits)* — Multi-backend **3D synthetic human generator** (~28.9k LOC Python across Blender/HumGen3D, GNM, ICT & Unreal backends) with multi-pass ground truth, raycast occlusion-aware landmarks, dual world/head-space 3D coordinates, and SLURM cluster orchestration.
- **`faceswap_gen`** *(solo)* — Cluster-scale **identity-preserving photorealistic augmentation** (LivePortrait, InstantID, SDXL, FLUX.2) that preserves exact pose & gaze annotations across 18 generation methods and 24 SHA-pinned models.

---

### Earlier Engineering

- [**TransportationApp**](https://github.com/k0luchiy/TransportationApp) — Modular C++ / Qt QML / CMake / MySQL desktop application (graduation project).
- [**CatDeputy**](https://github.com/k0luchiy/CatDeputy) — Cross-platform React / TypeScript / Capacitor hackathon prototype.
- **C++ Software Engineering Intern** *(Novye Telecom Solutions / Phoenix Education)* — LTE UE/eNodeB simulation, ASN.1 serialization, ITTI messaging, RapidJSON.

---

### Engineering Stack

| Layer | Tools & Concepts |
|---|---|
| **CV & 3D Geometry** | PyTorch, `timm`, OpenCV, ViT/MAE, HRNet, 3D rotation representations (quaternions, 6D), `solvePnP`, Blender Python API |
| **Ranking & Tabular ML** | LightGBM, CatBoost, heterogeneous GNNs, listwise/lambda NDCG losses, temporal holdout validation, Optuna |
| **AI & LLM Systems** | Hybrid RAG (dense + BM25 + RRF), FastAPI, MCP, Textual, SSE streaming, diffusion/portrait pipelines |
| **Systems & Tooling** | Python, TypeScript, C++ (Qt/QML, CMake), SLURM (V100/A100), Docker, Linux, Git/GitLab, `pytest` |

---

### Contact

- Email: [anton.osipov.ml@gmail.com](mailto:anton.osipov.ml@gmail.com)
- LinkedIn: [linkedin.com/in/anton-osipov42](https://www.linkedin.com/in/anton-osipov42)
- Telegram: [@osipov5](https://t.me/osipov5)
- GitLab: [gitlab.com/k0luchiy](https://gitlab.com/k0luchiy)
