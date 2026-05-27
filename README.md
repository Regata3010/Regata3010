# Hi, I'm Arav Pandey 👋

MS Data Analytics Engineering @ Northeastern University (May 2026) · OPT from July 2026

I build AI systems that solve real problems and run in production — inference optimization, production agent infrastructure, and end-to-end ML pipelines.

---

## Featured Projects

### ⚡ SpecBench — Speculative Decoding Engine
> From-scratch speculative decoding on 72B+ models with novel quantization-K findings

- **3.30x average throughput** on Qwen-72B (FP16 draft, INT8 target, K=15) on NVIDIA H200
- Systematic study across 13 configurations identified **K-dependent crossover between INT4 and FP16** draft optimality — finding absent from existing literature
- Per-phase profiling identified draft model as structural bottleneck, driving architectural pivot to large quantized targets
- Pure-Python implementation reaches **75% of HuggingFace's optimized C++ performance** — gap fully explained by profiling data
- Validated lossless output via chi-squared testing across **52 automated tests**
- 🔗 [github.com/Regata3010/speculative-decoding](https://github.com/Regata3010/speculative-decoding)

---

### 🧠 Mnemosyne — Production Agent Memory System
> Agents should remember less, but remember better

- Importance scorer filtering **69.6% of observations at ingestion** using VADER sentiment, spaCy NER, and actionability heuristics
- **1.8x retrieval precision improvement** over Zep and LangChain on adversarial noise-injected benchmark (n=100 pairs, live LLM judge)
- **6.8x latency advantage** at 100k memories — 16ms vs 110ms Zep p99
- Zero write conflicts under 50-agent adversarial concurrency stress test
- **110 automated tests**, ruff linting, mypy type checking
- 🔗 [github.com/Regata3010/Mnemosyne](https://github.com/Regata3010/Mnemosyne)

---

### 🔍 Cross-Cloud Fraud Detection ML Pipeline
> Production ML system that detects fraud pattern shifts and retrains automatically

- XGBoost + neural network ensemble achieving **0.944 AUC and 0.007 FPR** on 590k real Vesta payment transactions
- PSI-based concept drift detection across 59 features with automated Azure Functions retraining trigger
- AUC recovering from 0.913 to 0.918 after drift; merchant shift revealing **84% recall strategy adaptation**
- **Sub-135ms p99 inference latency** on DigitalOcean Kubernetes under Locust load test
- Identified and fixed two critical production bugs before deployment — categorical frequency data leakage and PSI boundary condition error
- Full Datadog observability pipeline with real-time PSI scores, AUC, and latency dashboard
- 🔗 [github.com/Regata3010/FraudDetection](https://github.com/Regata3010/Fraud-Detection)

---

## Open Source Contribution

**HuggingFace Transformers — PR #45320 (Merged)**
Fixed `AttributeError` crash in assisted generation for cross-vocabulary model pairs — `map_input_embeddings` guard missing in `unmap_input_ids()` causing silent failure when assistant vocab is a subset of target vocab. Discovered during SpecBench speculative decoding research on Qwen2.5-7B + 0.5B pairs.
🔗 [github.com/huggingface/transformers/pull/45320](https://github.com/huggingface/transformers/pull/45320)

---

## Tech Stack

**ML & Inference**
PyTorch · HuggingFace Transformers · bitsandbytes · XGBoost · TensorFlow · scikit-learn · CUDA 

**LLMs & Agents**
LangGraph · LangChain · FastAPI · sentence-transformers · spaCy · VADER

**Cloud & Infrastructure**
Azure ML Pipelines · Azure Data Factory · DigitalOcean Kubernetes · GKE · Cloud Run · Terraform · Docker

**Data & Monitoring**
PostgreSQL · pgvector · Redis · MLflow · Datadog · GitHub Actions

**Hardware**
NVIDIA H200 141GB · NVIDIA A100 80GB · Northeastern Explorer HPC Cluster

---

## Currently

- 🎓 Graduating May 2026 from Northeastern University
- 🔬 Working on Triton kernel optimization for SpecBench
- 💼 Seeking ML Engineering, Applied AI, and Data Science roles — OPT from July 5 2026
- 📬 [linkedin.com/in/aravpandey](https://linkedin.com/in/aravpandey)
