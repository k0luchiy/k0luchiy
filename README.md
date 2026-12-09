# Anton Osipov

**ML Research Engineer** · BSc AI Algorithms, Ural Federal University · Yekaterinburg  
[anton.osipov.ml@gmail.com](mailto:anton.osipov.ml@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anton-osipov42) · [Telegram @osipov5](https://t.me/osipov5) · [GitLab](https://gitlab.com/k0luchiy)

> **Research:** 3D face geometry, gaze & head-pose estimation, synthetic data pipelines *(leading author of an upcoming paper on cross-domain gaze & synthetic data)*  
> **Stack:** PyTorch, `timm`, OpenCV, LightGBM, CatBoost · Python, TypeScript, C++ (Qt/QML) · Hybrid RAG, FastAPI, MCP · SLURM (V100/A100), Docker, Linux

---

### Selected Open-Source Projects

| Project | What it is | Architecture & Measured Results |
|---|---|---|
| [**Study Studio**](https://github.com/k0luchiy/study-studio) | Local-first study & RAG workbench *(solo)* | Hybrid dense (`EmbeddingGemma 2`) + exact BM25 + RRF search with line/page/timestamp anchors; DTW lecture-slide alignment; SM-2 flashcards, glossary & verbatim citations tutor; 36-method daemon API across 6 interfaces (CLI, TUI, Web Studio, VS Code, MCP, daemon); ~111k LOC, **1,800+ tests**. |
| [**Avito ML Cup 2026**](https://github.com/k0luchiy/AvitoMLHack) | Personal feed ranking (`avito-rank`, *primary contributor*) | 4 orthogonal model families (`SoloTransformerRanker`, `DecoupledTransformerRanker`, heterogeneous `FeedGraphRanker`, LightGBM/CatBoost + RQ-KMeans semantic IDs) + 5-fold OOF Stage-2 under zero-leakage temporal validation; **+0.0392 Val NDCG** (`0.3533 → 0.3925`) & **+0.0366 Public LB** (`0.3461 → 0.3827`); 91 hypotheses, 212 experiments, **343 tests**. |
| [**TMK Decision Studio**](https://github.com/k0luchiy/tmk-decision-studio) | IT make-or-buy estimator — **1st Place at RadioHack 4.0** *(TMK++ track)* | Decomposes IT briefs into 3 execution scenarios (in-house / contractor / hybrid) with P10–P90 cost & schedule ranges, TCO, break-even, Data Hub versioning & PDF/XLSX/JSON export; React 18 + Fastify 5 + shared TypeScript/zod; **321 tests**. |
| [**R2D2 (`R2_yandex_station`)**](https://github.com/k0luchiy/R2_yandex_station) | Voice & text gateway for Yandex Station → `opencode` *(solo)* | Engineered around Alice's hard 4.5s timeout (`p50 = 1.67s` voice path) with persistent SQLite sessions, async Telegram escalation, and Telegram-brokered agent permissions; **1,068 tests**. |

<details>
<summary>Product screenshots — Study Studio &amp; TMK Decision Studio</summary>
<br>

| Study Studio — Search & Reader | TMK Decision Studio — Scenario Overview |
|---|---|
| <img src="https://raw.githubusercontent.com/k0luchiy/study-studio/main/docs/assets/screenshots/web-studio-search.png" alt="Study Studio Search & Reader" width="420"> | <img src="https://raw.githubusercontent.com/k0luchiy/tmk-decision-studio/main/docs/screenshots/02-overview.png" alt="TMK Decision Studio Overview" width="420"> |

</details>

---

### Private Research (GitLab — *access available on request*)

My core Computer Vision and synthetic-data research lives in private repositories on [**gitlab.com/k0luchiy**](https://gitlab.com/k0luchiy):

| Repository | Role | Scope & Capabilities |
|---|---|---|
| **`behan`** | Primary author | Research framework for **gaze estimation, head-pose estimation & multi-task facial analysis**: 20+ dataset loaders, 50+ evaluation protocols, 6D/quaternion geodesic losses, `QuatRoPE` transformer blocks, quantile uncertainty estimation, and reproducible SLURM experiment tracking. |
| **`mpfbgen`** | Primary author | Multi-backend **3D synthetic human generator** (Blender/HumGen3D, GNM, ICT, Unreal) producing multi-pass ground truth (RGB, normals, head/eye masks, Canny edges), raycast occlusion-aware landmarks, and dual world/head-space 3D coordinates for cluster-scale rendering. |

---

### Earlier Work

- [**TransportationApp**](https://github.com/k0luchiy/TransportationApp) — Modular C++ / Qt QML / CMake / MySQL desktop application (graduation project).
- [**CatDeputy**](https://github.com/k0luchiy/CatDeputy) — Cross-platform React / TypeScript / Capacitor hackathon prototype.
- **C++ SWE Intern** *(Novye Telecom Solutions / Phoenix Education)* — LTE UE/eNodeB simulation, ASN.1 serialization, ITTI messaging, RapidJSON.
