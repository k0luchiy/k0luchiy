I work on 3D face geometry and cross-domain gaze estimation — specifically when synthetic faces actually help a model generalize, and when the evaluation framing is the thing doing the work.

Most of that research lives in private GitLab repositories. The public side is local-first AI tools, ranking systems, and small interfaces that have to survive real constraints.

### Now (December 2026)

- Writing up a fixed-budget study of synthetic substitution for cross-domain gaze estimation.
- Building **Study Studio** — a local-first study workbench that answers from your own materials and points to the exact line, page or timestamp.
- Looking at ranking models under temporal distribution shift: what still works when the candidate pool changes between train and test.

---

### Selected work

| Project | The question | What I built |
|---|---|---|
| [**Avito ML Cup 2026**](https://github.com/k0luchiy/AvitoMLHack) | How far can ranking go when train and test come from different candidate pools and drift in time? | Four model families (two Transformers, a feed graph, GBDT) plus a 5-fold OOF stage-2 under strict temporal holdout. **+0.0392 Val NDCG**, **+0.0366 Public LB** over baseline. |
| [**Study Studio**](https://github.com/k0luchiy/study-studio) | Can a study tool answer from your own materials and point to the exact line, page or timestamp — without sending anything to the cloud? | Hybrid dense + BM25 search, DTW lecture-slide sync, SM-2 cards, glossary, citations tutor, six interfaces. |
| [**TMK Decision Studio**](https://github.com/k0luchiy/tmk-decision-studio) | Can an IT make-or-buy estimate be a range with explicit assumptions instead of a single number? | Three scenarios, P10–P90, TCO, break-even, Data Hub versioning, PDF/XLSX/JSON export. **1st place at RadioHack 4.0** (TMK++ track). |
| [**R2D2**](https://github.com/k0luchiy/R2_yandex_station) | What does an LLM agent look like when the platform gives it 4.5 seconds? | Voice fast path + async Telegram escalation, persistent sessions, Telegram-brokered permissions. |

<details>
<summary>Two product screenshots</summary>
<br>

| Study Studio — Search & Reader | TMK Decision Studio — Scenario Overview |
|---|---|
| <img src="https://raw.githubusercontent.com/k0luchiy/study-studio/main/docs/assets/screenshots/web-studio-search.png" alt="Study Studio Search & Reader" width="420"> | <img src="https://raw.githubusercontent.com/k0luchiy/tmk-decision-studio/main/docs/screenshots/02-overview.png" alt="TMK Decision Studio Overview" width="420"> |

</details>

---

### Private research (GitLab — access on request)

Most of my Computer Vision work is private on [gitlab.com/k0luchiy](https://gitlab.com/k0luchiy). Two repositories are worth mentioning:

| Repository | Focus | What's inside |
|---|---|---|
| **`behan`** | Gaze, head pose, multi-task facial analysis | 20+ dataset loaders, 50+ evaluation protocols, 6D/quaternion geodesic losses, `QuatRoPE`, quantile uncertainty, SLURM experiment tracking. |
| **`mpfbgen`** | 3D synthetic humans | Multi-backend generation (HumGen3D, GNM, ICT, Unreal), multi-pass ground truth, raycast landmarks, world/head-space coordinates. |

---

### Talks

- **Face swapping** — internal lab seminar.
- **RoPE and rotary position embeddings** — internal lab seminar.

---

### Earlier work

- [**TransportationApp**](https://github.com/k0luchiy/TransportationApp) — C++ / Qt QML / CMake / MySQL desktop app for transportation operations (graduation project).
- [**CatDeputy**](https://github.com/k0luchiy/CatDeputy) — React / TypeScript / Capacitor hackathon prototype.
- **C++ SWE Intern** at Novye Telecom Solutions — LTE UE/eNodeB simulation, ASN.1, ITTI messaging.

---

[anton.osipov.ml@gmail.com](mailto:anton.osipov.ml@gmail.com) · [LinkedIn](https://www.linkedin.com/in/anton-osipov42) · [Telegram @osipov5](https://t.me/osipov5) · [GitLab](https://gitlab.com/k0luchiy)

Open to research internships and ML engineering roles.
