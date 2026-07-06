<div align="center">

# 🚀 Enterprise ML & Agentic MLOps Engine — Production ML Systems

**Production-first portfolio for Senior MLOps / ML Engineering roles · 3 Production Services · Fully Automated Multi-Cloud Architecture · 18 Documented ADRs · 395+ Production Tests**

[![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue?logo=python&logoColor=white)](https://python.org)
[![Kubernetes](https://img.shields.io/badge/K8s-GKE%20%2B%20EKS-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)](https://terraform.io)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

> **⚙️ Operational Status:** Infrastructure (GKE + EKS) clusters are deployed on-demand using Terraform modules during production sprint cycles and torn down post-verification to optimize resource spend. See [**ADR-018**](docs/decisions/018-portfolio-maintenance-mode.md) for the automated maintenance mode and standby architecture.

---

## ⚡ Why This Architecture Is Different

Most ML code repositories focus solely on model scoring. This production engine showcases what happens **after a model or an LLM workflow becomes a mission-critical service**: high-throughput asynchronous APIs, scalable state-management, rigorous adversarial test suites, multi-cloud isolation, and metric drift monitoring under live traffic.

### Three real-world production incidents diagnosed & fixed:

| Incident | Root Cause | Fix | Outcome | ADR |
|----------|------------|-----|---------|-----|
| 81% error rate under concurrent load | `uvicorn --workers N` on Kubernetes: workers share one hard CPU budget → context thrashing | Implemented `asyncio.run_in_executor` + custom `ThreadPoolExecutor(4)` releasing GIL in C-extensions | Errors 81% → 0% · CPU usage optimized 2000m → 1000m | [014](docs/decisions/014-single-worker-pod-ml-inference.md) / [015](docs/decisions/015-async-inference-threadpool.md) |
| SHAP explainability returning all zeros | `TreeExplainer` structurally incompatible with ensemble `StackingClassifier` meta-learners | Integrated `KernelExplainer` localized within the core 10-feature interpretable space | Valid real-time SHAP feature attributions in production | [010](docs/decisions/010-shap-kernelexplainer-bankchurn.md) |
| Horizontal Pod Autoscaler (HPA) never scaling down | Memory-based HPA + constant internal ML footprint: `ceil(replicas × usage/target)` always locked high | Rewrote HPA metrics to compute CPU metrics only (directly correlating with live API traffic) | Scaled from 3 down to 1 active pod in 8 minutes flat | [001](docs/decisions/001-cpu-only-hpa.md) |

---

## 🗺️ System Navigation

| I want to understand... | Start here |
|------------------------|-----------|
| Architecture Design Decisions | [18 Documented ADRs ↓](#-architectural-decision-records--18-documented) |
| Operational Monitoring & Diagnostics | [ENGINEERING_HIGHLIGHTS.md →](ENGINEERING_HIGHLIGHTS.md) |
| Automated Agent Constraints | [AGENTS.md ↓](#-agentic-development-configuration) |
| Production Projects & Performance | [Core Services ↓](#production-style-projects) |
| Local Deployment inside Docker | [Quick Start ↓](#-quick-start) |

---

## 📐 Architectural Decision Records — 18 Documented

Production engineering isn't just about what was built—it's about documenting **what was evaluated, rejected, and why**.

| ADR | Decision | The Harder Choice / Trade-off |
|-----|----------|-------------------|
| [001](docs/decisions/001-cpu-only-hpa.md) | CPU-only HPA | Proved mathematically that memory-bound HPA cannot handle static memory footprints of ML weights. |
| [003](docs/decisions/003-stacking-classifier-bankchurn.md) | StackingClassifier | Chosen over a single LightGBM to squeeze out an additional +0.01 AUC-ROC for enterprise financial targeting. |
| [005](docs/decisions/005-compatible-release-pinning.md) | Strict Version Pinning | numpy 2.x dependency updates silently corrupted previous model serializations; enforced rigid lock gates. |
| [006](docs/decisions/006-drift-triggered-retraining.md) | Lightweight CronJobs | Avoided heavy Airflow overhead for isolated model components to minimize enterprise cloud spend. |
| [010](docs/decisions/010-shap-kernelexplainer-bankchurn.md) | SHAP KernelExplainer | Evaluated 4 matrix alternatives before resolving structural ensemble explanation bug in production. |
| [014](docs/decisions/014-single-worker-pod-ml-inference.md) | Single-worker Pods | Eliminated the multi-worker uvicorn anti-pattern under K8s limits to maximize container predictability. |
| [015](docs/decisions/015-async-inference-threadpool.md) | Async Task Offloading | Offloaded heavy CPU prediction loops to background native threads to prevent main event loop starvation. |

---

## 🤖 Agentic Development Configuration

Our architectural constraints are not just static text—they are embedded directly into the localized IDE agent workflows (`.windsurf/` or `.cursorrules`) to automate continuous validation during coding.

*   **HPA Targets Lock:** Enforces strict 50%/60%/60% CPU allocation benchmarks on all Kubernetes manifest generation.
*   **Worker Patterns:** Automatically blocks any code generation attempting to spin up `workers > 1` inside isolated containers.
*   **Explainer Bounds:** Flags any automated scripts using native `TreeExplainer` over ensemble stacks.

---

## 📊 Core Production Services

### 🏦 1. Financial Analytics & Churn Predictor
Production-grade risk analytics engine utilizing an ensemble **StackingClassifier** (RandomForest, GradientBoosting, XGBoost, and LightGBM routed into a Meta-Logistic Regression learner). Implements a highly optimized feature-engineering layer handling enterprise class imbalances.

| AUC-ROC | F1-Score | Target Resolution | GKE Latency (In-Pod) |
|---------|----------|-------------------|----------------------|
| **0.87** | 0.62 | 0.35 Optimal Threshold | 103ms p50 / 111ms p95 |

*   **Key Engineering:** Powered by a customized `ThreadPoolExecutor` async loop that completely bypassed an 81% error rate artifact found under heavy load testing.

---

### 📝 2. Legal-Tech & Financial Sentiment Analyzer
An NLP insight pipeline processing complex, noisy text containing informal syntax and conversational syntax strings. Employs an optimized high-throughput TF-IDF + Logistic Regression engine built specifically for rapid, resource-constrained real-time inference.

| Baseline Accuracy | F1 (Weighted) | F1 (Macro) | Serving Layer Strategy |
|-------------------|---------------|------------|------------------------|
| **80.6%** | 0.810 | 0.748 | Dual-Backend (CPU Optimized / GPU Ready) |

*   **Key Engineering:** Architected with abstract dual-backend interfaces allowing transparent hot-swaps between lightning-fast CPU classification and contextual transformers based on dynamic client request loads.

---

### 🚕 3. Enterprise Anomaly & Batch Prediction Pipeline
A high-throughput batch intelligence processing framework running distributed ETL mechanics to clean data leakage anti-patterns and run temporal splits over heavy chronological transactional pools.

| Throughput | Target Model R² | Volumetric Input | Compression Metric |
|------------|-----------------|------------------|--------------------|
| **3,320 rows/sec** | **0.96** | 6.36M Raw Records | 97% Data Footprint Reduction |

*   **Key Engineering:** Caught and engineered out a critical semantic future data leakage bug (historical cross-contamination of aggregates) to stabilize actual production inference profiles.

---

## 🛠️ Unified Enterprise Stack

*   **ML Frameworks:** Scikit-learn, XGBoost, LightGBM, Hugging Face (Transformers), Pandas, NumPy, SHAP, Optuna
*   **Agentic & Orchestration:** FastAPI Async Runtimes, LangChain components, Custom state wrappers
*   **Infrastructure & MLOps:** Kubernetes (GKE + EKS), Terraform IaC, MLflow, Docker Engine, Kustomize Overlays
*   **Monitoring Stack:** Prometheus Operator, Grafana Dashboards, EvidentlyAI (Data/Prediction Drift Engine)
*   **Security & Gatekeeping:** Trivy Image Scanning, Bandit Security Checkers, Gitleaks, Non-root Container Contexts

---

## 🚀 Quick Start (Local Run)

Spin up the entire production setup—including the FastAPI microservices, container routing, and local MLflow tracking instances—in under 5 minutes:

```bash
# 1. Clone the clean architecture engine
git clone [https://github.com/Aditi1778/ML-MLOps-Portfolio.git](https://github.com/Aditi1778/ML-MLOps-Portfolio.git) && cd ML-MLOps-Portfolio

# 2. Setup localized production-grade weights
bash scripts/setup_demo_models.sh

# 3. Spin up full microservices stack via Docker Compose
docker compose -f docker-compose.demo.yml up -d --build

# 4. Trigger isolated sanity verification suites
sleep 60 && bash scripts/run_demo_tests.sh