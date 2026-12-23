# Awesome-Managed-ML-Deep-Learning-Runtime

![Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
</p>

<p align="right">
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 📈 Sector Overview & Market Dynamics

The **Managed ML & Deep Learning Runtime** market is estimated at **$15–20B ARR (2024)** and growing at **~25% CAGR**, driven by enterprise GenAI adoption, GPU scarcity, and the shift from DIY Kubernetes to fully managed AI infrastructure. The sector is **moderately concentrated**—the top 3 cloud hyperscalers (AWS, Google, Azure) plus Databricks command ~60% of enterprise spend, but a vibrant long tail of specialist platforms (Modal, Lightning AI, Anyscale, Saturn Cloud, Paperspace) and open-source projects (Ray, vLLM, SGLang, OME) keeps innovation distributed and pricing competitive. No single winner-take-all dynamic has emerged; multi-cloud and hybrid deployments are the norm.

---

## 🏢 SaaS/Hosted Platforms

| Platform | Starting Price (Specific) | Free Tier / Trial Limits | Company Valuation / Revenue | Description |
|----------|---------------------------|--------------------------|----------------------------|-------------|
| **Amazon SageMaker** | **$0.046/hr** (ml.t3.medium notebook) • **$1.26/hr** (ml.g5.xlarge, 1×A10G) • **$4.48/hr** (ml.p4d.24xlarge, 8×A100) | **AWS Free Tier**: 250 hrs/mo `ml.t3.medium` notebook for 2 months; **SageMaker Unified Studio**: free core requests (domain setup, project/user mgmt) | **Amazon (AWS)**: ~$100B+ annual cloud revenue; SageMaker is a multi-billion $ run-rate service | End-to-end ML platform with pay-as-you-go pricing. SageMaker Unified Studio free tier includes core requests. Pricing dimensions: instance usage, storage, data processing, model deployment, MLOps. Best for AWS-native teams. |
| **Google Vertex AI** | **Gemini 2.5 Flash**: $0.30/M in / $2.50/M out • **Flash-Lite**: $0.10/M in / $0.40/M out • **Model hosting**: ~$0.10–$0.50/vCPU/hr + GPU | **$300 free credits** (90 days) for new GCP accounts; **Model Garden**: free tier for select models (rate-limited); **Notebooks**: no persistent free tier | **Alphabet (Google Cloud)**: ~$43B annual cloud revenue (2024); Vertex AI is a key growth driver | End-to-end ML platform with Model Garden (200+ models). Gemini-first with 3rd-party options. Context caching discounts. 99.5–99.9% SLA. Strong BigQuery/Workspace integration. Best for Gemini long-context + multimodal grounding. |
| **Microsoft Azure ML / Databricks** | **Databricks AI Runtime**: ~$0.40–$0.80/DBU + cloud infra • **Photon**: ~2× DBU premium • **Standard DS3 v2**: ~$0.50/hr | **Databricks**: 14-day free trial (all features); **Azure ML**: Free tier (limited compute, 100 hrs/mo `Standard_DS3_v2`); **Azure Free Account**: $200 credits (30 days) | **Microsoft (Azure)**: ~$135B annual cloud revenue (2024); **Databricks**: **$43B valuation** (2023), ~$2.5B ARR (2024) | Databricks Runtime ML automates ML/DL libraries on Spark. **Now recommends AI Runtime** (serverless GPU, faster provisioning). Photon accelerates Spark SQL/DataFrames. Unity Catalog requires Dedicated access. Best for teams on Databricks/Spark. |
| **Weights & Biases** | **Pro**: **$60/mo/user** • **Enterprise**: Custom (single-tenant, HIPAA, SSO, dedicated CSM) | **Personal Free**: 1 seat, experiment tracking, registry/lineage, local W&B server (Docker) — **corporate use prohibited** • **Academic**: Free Pro for non-profit research | **W&B**: **$1.25B valuation** (2023 Series C), ~$100M+ ARR | Experiment tracking, registry/lineage, AI app evaluations, tracing, scorers. Pro adds CI/CD automations, Slack/email alerts, unlimited teams, team-based access controls, service accounts. Best for experiment tracking + LLM observability with generous free tier. |
| **Domino Data Lab** | **Premium**: ~$15–$25k/yr/seat (est.) • **Enterprise**: ~$30–$50k/yr/seat (est.) + **FinOps** / **Nexus** add-ons | **No persistent free tier**; **30-day trial** (full platform); **Community Edition** (self-hosted, limited features) | **Domino**: **$5.2B valuation** (2021), ~$200M+ ARR (est.) | Enterprise MLOps with predictable per-user subscription. Deployment: Domino Cloud (single-tenant SaaS) or self-hosted (VPC/on-prem/air-gapped). Tiers: Premium (2hr SLA) vs Enterprise (1hr SLA). User licenses: Data Science Pro vs Data Analyst. Best for regulated enterprises wanting governed MLOps. |
| **Anyscale** | **CPU**: $0.0135/hr • **T4**: $0.5682/hr • **L4**: $0.9542/hr • **A10G**: $1.3635/hr • **A100**: $4.9591/hr • **BYOC**: Cloud provider rates + platform margin | **$100 free credits** to start; **No persistent free tier** | **Anyscale**: **$1B+ valuation** (2022 Series C), ~$50–100M ARR (est.) | Managed Ray from original creators. Deployment: Hosted or BYOC (your VPC/on-prem). Rates are **Anyscale's rates, not cloud provider's**—gap = platform margin. $100 free credits. Best for Ray workloads wanting managed clusters with BYOC flexibility. |
| **Lightning AI** | **T4 16GB**: $0.55/hr • **L4 24GB**: $0.79/hr • **A100 40GB**: $2.19/hr • **H100 80GB**: $5.45/hr • **Storage**: $0.10/GB-mo | **Free**: 50 GPU hrs, 2 seats, 2 concurrent GPUs, 50 GB storage, free CPU Studio (24/7, restart 4hr) • **Pro $50/mo**: 5 seats, 6 GPUs, 200 GB, 1 free 24/7 Studio | **Lightning AI**: **$300M+ valuation** (2023), ~$20–50M ARR (est.) | Free GPU hrs then pay-as-you-go. Transparent per-hour pricing. Plans: Free → Pro $50 → Teams $140 → Enterprise. $0 egress, $0/1K requests. Best for devs wanting free GPU hrs + transparent pricing with team path. |
| **Modal** | **CPU**: $0.00003942/core/sec (~$0.14/hr) • **Memory**: $0.00000667/GiB/sec • **A100 80GB**: $0.000694/sec (~$2.50/hr) • **H100**: $0.001097/sec (~$3.95/hr) | **Starter**: 3 workspace seats, limited scheduled/web functions • **No persistent free compute tier**; pay-per-second from $0 | **Modal**: **$500M+ valuation** (2024 Series B), ~$20–40M ARR (est.) | Serverless compute with active-resource pricing (pay for avg usage, not peak). Sandboxes burst: start 0.125 cores/128 MiB, grow as needed. 58% savings vs fixed reservations (example). Plans: Starter → Team $250/mo + compute → Enterprise. Best for spiky/unpredictable workloads. |
| **Saturn Cloud** | **r5.large** (2 vCPU, 16 GB): **$0.13/hr** • **g5.xlarge** (A10G, 4 vCPU, 16 GB): **$1.00/hr** • **p3.16xlarge** (8×V100): **$24.48/hr** | **Free Plan**: limited access for familiarization • **Pro Plan**: unlocks resource usage (no reservations) • **Auto-shutoff**: configurable idle timeout | **Saturn Cloud**: **~$100M+ valuation** (est.), ~$10–20M ARR (est.) | Serverless data science with pay-as-you-go hourly rates. Auto-shutoff stops workspaces after idle period. No per-request billing. Free plan for familiarization; Pro unlocks capabilities. Best for on-demand GPU/CPU with auto-shutoff. |
| **Paperspace (DigitalOcean)** | **GPU+ (M4000)**: $0.45/hr • **RTX4000**: $0.56/hr • **A4000**: $0.76/hr • **A5000**: $1.38/hr • **A6000**: $1.89/hr • **V100**: $2.30/hr • **A100**: $3.09/hr • **A100-80G**: $3.18/hr • **H100×8**: $47.60/hr | **Free Machines**: limited CPU/GPU for dev/test (Notebooks only, private workspaces) • **Powered off = compute billing stops** (storage/IPs/add-ons still bill) | **DigitalOcean**: **$3.5B market cap** (2024), ~$700M ARR; Paperspace acquired 2023 | Hourly cloud GPU/CPU. Critical: **powered off = compute billing stops** (unlike Droplets). Storage, public IPs, add-ons bill until destroyed. Free machines for dev/test. Best for hourly GPU with stop-compute-on-poweroff. |

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[huggingface/transformers](https://github.com/huggingface/transformers)** | [![Stars](https://img.shields.io/github/stars/huggingface/transformers?style=social&color=white)](https://github.com/huggingface/transformers/stargazers) **170,168** | State-of-the-art ML library for NLP, CV, Audio, and Multimodal. 2000+ pretrained models, unified API, training/inference pipelines. The foundation of modern open-source AI. |
| **[vllm-project/vllm](https://github.com/vllm-project/vllm)** | [![Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers) **99,362** | High-throughput LLM inference engine with PagedAttention, continuous batching, tensor parallelism, quantization (AWQ, GPTQ), and OpenAI-compatible API. Production-ready. |
| **[hiyouga/LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)** | [![Stars](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social&color=white)](https://github.com/hiyouga/LLaMA-Factory/stargazers) **76,673** | Unified framework for fine-tuning 100+ LLMs (LoRA, QLoRA, Full, Freeze) with web UI, CLI, and scripts. Supports DPO, PPO, KTO, ORPO. Best for accessible LLM fine-tuning. |
| **[ray-project/ray](https://github.com/ray-project/ray)** | [![Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers) **44,619** | Open-source distributed computing framework for Python/AI. Parallelizes apps across heterogeneous clusters. Anyscale adds RayTurbo (5× faster preprocessing), managed observability, cost controls. |
| **[sgl-project/sglang](https://github.com/sgl-project/sglang)** | [![Stars](https://img.shields.io/github/stars/sgl-project/sglang?style=social&color=white)](https://github.com/sgl-project/sglang/stargazers) **40,115** | Fast LLM serving runtime with RadixAttention, cache-aware load balancing, multi-node deployment, prefill-decode disaggregation, multi-LoRA. Integrated with OME. |
| **[mlflow/mlflow](https://github.com/mlflow/mlflow)** | [![Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers) **29,373** | Open-source ML lifecycle platform: experiment tracking, model registry, deployment, projects, recipes. Framework-agnostic. Best for open-source experiment tracking without W&B licensing. |
| **[kubeflow/kubeflow](https://github.com/kubeflow/kubeflow)** | [![Stars](https://img.shields.io/github/stars/kubeflow/kubeflow?style=social&color=white)](https://github.com/kubeflow/kubeflow/stargazers) **16,021** | Kubernetes-native ML platform: pipelines, training operators (TFJob, PyTorchJob), Katib (AutoML), KServe (serving), notebooks. Full MLOps on K8s. |
| **[huggingface/text-generation-inference](https://github.com/huggingface/text-generation-inference)** | [![Stars](https://img.shields.io/github/stars/huggingface/text-generation-inference?style=social&color=white)](https://github.com/huggingface/text-generation-inference/stargazers) **10,867** | Production-grade LLM inference server: continuous batching, tensor parallelism, quantization, Flash Attention, RoPE scaling. Powers Hugging Face Inference Endpoints. |
| **[bentoml/BentoML](https://github.com/bentoml/BentoML)** | [![Stars](https://img.shields.io/github/stars/bentoml/BentoML?style=social&color=white)](https://github.com/bentoml/BentoML/stargazers) **8,993** | Unified model serving framework: build, ship, scale ML services. Model management, API server, distributed runners, cloud deployment. Framework-agnostic. |
| **[zenml-io/zenml](https://github.com/zenml-io/zenml)** | [![Stars](https://img.shields.io/github/stars/zenml-io/zenml?style=social&color=white)](https://github.com/zenml-io/zenml/stargazers) **5,672** | Extensible MLOps framework for portable, production-grade pipelines. Clean Python API, stack components (orchestrators, artifact stores, model deployers), stack registry. |
| **[ray-project/kuberay](https://github.com/ray-project/kuberay)** | [![Stars](https://img.shields.io/github/stars/ray-project/kuberay?style=social&color=white)](https://github.com/ray-project/kuberay/stargazers) **2,803** | K8s operator for Ray: RayCluster, RayJob, RayService CRDs. Helps teams manage Ray on K8s. Anyscale notes: production scaling still needs tooling, observability, cost controls, job queues, user mgmt. |
| **[sgl-project/ome](https://github.com/sgl-project/ome)** | [![Stars](https://img.shields.io/github/stars/sgl-project/ome?style=social&color=white)](https://github.com/sgl-project/ome/stargazers) **530** | Kubernetes operator for enterprise-grade LLM management/serving (MIT, v0.1.1). Model mgmt (custom resources, distributed storage, double encryption), intelligent runtime selection, GPU bin-packing, prefill-decode disaggregation. Kueue, LeaderWorkerSet, KEDA, Gateway API. Production deployments at scale. |
| **[istr-uc/LaredoMLOps](https://github.com/istr-uc/LaredoMLOps)** | [![Stars](https://img.shields.io/github/stars/istr-uc/LaredoMLOps?style=social&color=white)](https://github.com/istr-uc/LaredoMLOps/stargazers) **2** | Lightweight MLOps pipeline tool (v2, Aug 2026): create, version, deploy, monitor pipelines. Based on scikit-learn, AutoGluon, PyTorch (soon), Keras (soon). Python, funded by Spanish research agency. |

---

### 🛠 Frameworks for Building Custom Systems

| Use Case | Recommended Platform | Why |
|----------|---------------------|-----|
| **Managed Ray with BYOC flexibility** | **Anyscale** | RayTurbo optimizations + production tooling (accepting platform margin on compute) |
| **Serverless compute with per-second active-resource billing** | **Modal** | Sandboxes burst, bill for average usage — up to **58% savings vs. fixed reservations** |
| **Free GPU hours + transparent per-hour pricing** | **Lightning AI** | **50 free GPU hours**, plans from $50/mo |
| **Enterprise LLM serving on Kubernetes** | **OME** | Intelligent runtime selection, GPU bin-packing, MIT licensed |
| **Experiment tracking with generous free tier** | **Weights & Biases** | Tracking, evaluations, tracing at $0 |
| **Self-managed distributed Python** | **Ray** | Open-source framework (accepting operational ownership + perf gap vs. Anyscale) |

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, SaaS vs open-source, pricing/free tier specifics
4. **Submit PR** with a short explanation

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Databricks now recommends AI Runtime over Runtime ML**: AI Runtime is a serverless GPU compute offering optimized for deep learning with simplified setup, faster provisioning, and better performance. Runtime ML remains available but is no longer the recommended path for deep learning.
- **Anyscale's rates are not cloud provider rates**: The $4.9591/hr A100 rate is **Anyscale's rate, not your cloud provider's** — price the same GPU directly on your cloud account and the gap is the platform margin you're paying for managed scheduling. When clusters run in your own cloud, **the cloud provider invoices the VMs, disks, and network, not Anyscale**.
- **Paperspace stops compute billing on power-off — but storage/IPs keep billing**: Unlike DigitalOcean Droplets which bill for as long as the Droplet exists, Paperspace stops compute billing when a machine is powered off. **But** attached storage, public IP addresses, and add-ons **continue billing until destroyed**.
- **Modal's 58% savings claim is workload-dependent**: The 20-minute coding agent example shows **8.4¢** with bursting vs. **20.0¢** with fixed reservation — **58% savings**. This assumes bursty average usage well below peak — your savings will vary with workload spikiness.
- **W&B Personal is free but corporate use is prohibited**: The Personal plan is for personal projects only — **corporate use is not allowed**. Academic institutions can get a free Pro license for research not connected to a for-profit entity.
- **Domino's pricing is subscription-based on users, not compute**: Domino subscriptions are based on **platform tier and number of users** — not compute hours. User licenses distinguish **Data Science Professional** (full GPU/distributed access) from **Data Analyst** (limited compute, Python/R environments).
- **Saturn Cloud's free plan is limited**: Free Plan provides access for familiarization; **Pro Plan** unlocks resource usage capabilities — but there are no lengthy reservations or commitments on Pro. **Auto-shutoff** can stop workspaces after an idle period you set.
- **OME is v0.1.1 with production deployments**: Despite the early version number, OME reports production deployments with large-scale LLM workloads, v1beta1 API, and high availability mode. Evaluate against your Kubernetes maturity.

---

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Managed-ML-Deep-Learning-Runtime&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Managed-ML-Deep-Learning-Runtime&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Managed-ML-Deep-Learning-Runtime&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Managed-ML-Deep-Learning-Runtime&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome-Managed-ML-Deep-Learning-Runtime**! If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** it for your own use
- 🔗 **Sharing** it with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this project alive and helps more ML engineers discover the best managed ML and deep learning runtimes!

---

**Made for ML engineers, platform teams, and data scientists evaluating managed ML and deep learning runtime infrastructure.**

Let's make ML runtime choices more open, pricing-aware, and honestly scoped. 🚀
