# Anton Osipov

ML Research Engineer and CS student (BSc AI Algorithms, Ural Federal University) based in Yekaterinburg.  
Focused on **3D face geometry, gaze & head-pose estimation, synthetic data pipelines, ranking/RecSys**, and **local-first AI tools**.

Leading author of an upcoming paper on cross-domain gaze estimation and synthetic data.

---

### Selected Open-Source Projects

- [**Study Studio**](https://github.com/k0luchiy/study-studio) — Local-first study & RAG workbench *(solo)*. Hybrid dense + exact BM25 search with line/page/timestamp anchors, DTW lecture-slide alignment, SM-2 flashcards, glossary, and verbatim citations tutor across six interfaces (CLI, TUI, Web Studio, VS Code, MCP, daemon); 1,800+ tests.
- [**Avito ML Cup 2026 (`avito-rank`)**](https://github.com/k0luchiy/AvitoMLHack) — Personal feed ranking framework *(primary contributor)*. Four model families (`SoloTransformerRanker`, `DecoupledTransformerRanker`, `FeedGraphRanker`, LightGBM/CatBoost + RQ-KMeans semantic IDs) + 5-fold OOF Stage-2 under zero-leakage temporal validation (**+0.0392 Val NDCG**, **+0.0366 Public LB** over baseline); 91 hypotheses, 343 tests.
- [**TMK Decision Studio**](https://github.com/k0luchiy/tmk-decision-studio) — IT make-or-buy estimation tool (**1st place at RadioHack 4.0**, TMK++ track). Models in-house, contractor, and hybrid scenarios with P10–P90 ranges, TCO, break-even, Data Hub versioning, and PDF/XLSX/JSON export (React 18, Fastify 5, TypeScript/zod); 321 tests.
- [**R2D2 (`R2_yandex_station`)**](https://github.com/k0luchiy/R2_yandex_station) — Voice & text gateway between a private Yandex Station (Alice) skill and an `opencode` agent *(solo)*. Built around Alice's 4.5s timeout (`p50 = 1.67s` fast voice path) with persistent SQLite sessions, async Telegram escalation, and Telegram-brokered agent permissions; 1,068 tests.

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

- **`behan`** *(primary author)* — Research framework for gaze estimation, head-pose estimation, and multi-task facial analysis. Includes 20+ dataset loaders, 50+ evaluation protocols, 6D/quaternion geodesic losses, `QuatRoPE` transformer blocks, quantile uncertainty estimation, and reproducible SLURM experiment tracking.
- **`mpfbgen`** *(primary author)* — Multi-backend 3D synthetic human generator (Blender/HumGen3D, GNM, ICT, Unreal) producing multi-pass ground truth (RGB, normals, head/eye masks, Canny edges), raycast occlusion-aware landmarks, and dual world/head-space 3D coordinates for cluster-scale rendering.

---

### Earlier Work

- [**TransportationApp**](https://github.com/k0luchiy/TransportationApp) — Modular C++ / Qt QML / CMake / MySQL desktop application (graduation project).
- [**CatDeputy**](https://github.com/k0luchiy/CatDeputy) — Cross-platform React / TypeScript / Capacitor hackathon prototype.
- **C++ SWE Intern** *(Novye Telecom Solutions / Phoenix Education)* — LTE UE/eNodeB simulation, ASN.1 serialization, ITTI messaging, RapidJSON.

---

### Stack

- **CV & 3D Geometry:** PyTorch, `timm`, OpenCV, ViT/MAE, HRNet, 3D rotations (quaternions, 6D), `solvePnP`, Blender Python API
- **Ranking & Tabular ML:** LightGBM, CatBoost, heterogeneous GNNs, listwise/lambda NDCG losses, temporal holdout validation, Optuna
- **AI Systems & Tooling:** Hybrid RAG (dense + BM25 + RRF), FastAPI, MCP, Textual, SSE streaming
- **Languages & Infra:** Python, TypeScript, C++ (Qt/QML, CMake), SLURM (V100/A100), Docker, Linux, `pytest`

---

### Contact

[anton.osipov.ml@gmail.com](mailto:anton.osipov.ml@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anton-osipov42) · [Telegram @osipov5](https://t.me/osipov5) · [GitLab](https://gitlab.com/k0luchiy)
