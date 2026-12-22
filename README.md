<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img alt="Suriyanshu Satapathy — Computer Science, ML Systems, Cloud Infrastructure" src="./assets/header-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://suriyansu.pages.dev/">Website</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/suriyanshu/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://doi.org/10.5281/zenodo.24119744">Preprint (Zenodo)</a> &nbsp;·&nbsp;
  <a href="mailto:suriyanshu72hk@gmail.com">suriyanshu72hk@gmail.com</a>
</p>

---

### About

Computer Science graduate (**B.Tech, Silicon University**), researcher at **IIT Bhubaneswar**, and Cloud Engineer at **Logile Inc**.

My work sits at the intersection of **ML Systems, Cloud Infrastructure, and Reliable AI**. Language models and learned localizers are compelling right up until they fail silently in production — so I focus on the verification, calibration, and accounting layers around them: learned routing under cost/latency budgets, differential privacy accounting, fault-tolerant telemetry analysis, and deterministic citation & safety checks.

---

### Preprint

**Silence Is Not Guilt: Fault-Correlated Missing Telemetry as a Shortcut in Learned Root-Cause Localization**
*Zenodo Preprint, 2026* — [DOI: 10.5281/zenodo.24119744](https://doi.org/10.5281/zenodo.24119744)

> Across 213 fault-injection incidents on an 8-service microservice benchmark and 9 pre-registered studies, we show that learned root-cause localizers exploit missing telemetry as a spurious shortcut, blaming whichever service goes silent. Training with innocent-silence perturbations removes the shortcut and recovers **+37.1 points** in localization accuracy.

---

### Selected Systems & Research

| System | Area | Architecture & Highlights | Stack |
| :--- | :--- | :--- | :--- |
| [**strataroute**](https://github.com/Suriyanshuu/strataroute) | ML Systems · Serving | Cost- & latency-aware multi-model LLM gateway with a Platt-calibrated ML router (~2 ms, 0.90–0.93 ROC-AUC), LinUCB contextual bandit, prefix-aware bounded-load consistent hashing, and KEDA autoscaling. Cuts inference cost by **48.1%** at ≥95% holdout accuracy. | `Python` `FastAPI` `Redis` `K8s/KEDA` `Terraform` |
| [**Hierarchical-Shuffle-DP-FL**](https://github.com/Suriyanshuu/Hierarchical-Shuffle-DP-FL) | Privacy · Federated Learning | Federated learning simulator for hierarchical shuffle-model differential privacy: local Gaussian randomizers, edge shufflers, multi-level routing, and FMT, numerical-clone, RDP, and Monte Carlo worst-case privacy accounting. | `Python` `PyTorch` `Hydra` `DP Accounting` |
| [**infra-agent**](https://github.com/Suriyanshuu/infra-agent) | Cloud · Observability | Evidence-first AWS rightsizing engine for EC2, EKS, ECS, EBS, S3, RDS, and EFS. Rust collector/server with Prometheus HTTP SD and a bounded Python forecasting worker that withholds recommendations when coverage or history gates fail. | `Rust` `Python` `Prometheus` `AWS` `React` |
| [**velltrace-rag**](https://github.com/Suriyanshuu/velltrace-rag) | Retrieval · Verification | Self-hosted hybrid-search RAG (dense + BM25 RRF in Qdrant, MiniLM cross-encoder reranking) with deterministic span verification that strips unverified citations and refuses ungrounded answers. | `FastAPI` `Qdrant` `FastEmbed` `Docker` |
| [**health-insights**](https://github.com/Suriyanshuu/health-insights) | Applied AI · Guardrails | DPDP-aligned wearable health analytics with deterministic clinical red-flag rules before LLM inference, guideline-cited RAG, 28-day baselines, Welch's t-test experiments, and a clinician review learning loop (validated on PMData, LifeSnaps, Fitabase). | `TypeScript` `Fastify` `Next.js` `Expo` `pgvector` `AWS CDK` |
| [**nook-cs**](https://github.com/Suriyanshuu/nook-cs) | CS Education · HCI | Self-paced, autism-friendly CS fundamentals platform built on W3C COGA, WCAG 2.2, and computing-education research — deterministic screen layout, zero timers/streaks, offline-first progress. | `TypeScript` `React` `IndexedDB` |

---

### Background

- **Cloud Engineer** — *Logile Inc*
- **Research** — *IIT Bhubaneswar* · Root-cause localization under missing telemetry; reliability of learned observability systems
- **B.Tech in Computer Science** — *Silicon University*

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | `Python` · `Rust` · `TypeScript` · `JavaScript` · `SQL` |
| **ML & Privacy** | `PyTorch` · `Differential Privacy` · `Federated Learning` · `LLM Routing` · `Qdrant` · `FastEmbed` · `Hybrid RAG` |
| **Cloud & Infra** | `AWS (EC2, EKS, ECS, CDK, CloudFormation)` · `Kubernetes` · `KEDA` · `Terraform` · `Prometheus` · `Grafana` · `Docker` |
| **Backend & Web** | `FastAPI` · `Fastify` · `PostgreSQL (pgvector)` · `Redis` · `React` · `Next.js` · `Expo` |

---

<p align="center">
  <sub>Suriyanshu Satapathy · <a href="https://suriyansu.pages.dev/">suriyansu.pages.dev</a></sub>
</p>
