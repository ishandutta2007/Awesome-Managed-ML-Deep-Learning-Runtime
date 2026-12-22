# Awesome-Managed-ML-Deep-Learning-Runtime

# Awesome-Managed-ML-Deep-Learning-Runtime

# Top Managed ML & Deep Learning Runtime Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Managed Notebooks, GPU Compute & Self-Hosted ML Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed ML & Deep Learning Runtimes**. These services provide pre-configured compute environments—GPUs, notebooks, distributed training, and experiment tracking—so ML engineers can train and deploy models without managing Kubernetes clusters, CUDA drivers, or idle GPU reservations.

**Examples** include Databricks Runtime ML, Amazon SageMaker, Google Vertex AI, Weights & Biases, Domino Data Lab, Saturn Cloud, Paperspace, Lightning AI, Modal, Anyscale, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the framework and orchestration layers**. **Ray** is the open-source distributed computing framework beneath Anyscale—RayTurbo adds proprietary optimizations claiming 5× faster data preprocessing. **OME (Open Model Engine)** is a Kubernetes operator for enterprise-grade LLM serving—model management, intelligent runtime selection, and GPU bin-packing scheduling. **LaredoMLOps** simplifies creating, versioning, and deploying scalable ML pipelines. The gap versus SaaS is **managed GPU infrastructure and operational simplicity**—Modal's active-resource pricing and Lightning AI's free GPU hours are platform capabilities that self-hosted ML requires you to assemble.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Runtime for Machine Learning](https://learn.microsoft.com/en-us/azure/databricks/compute/runtime-ml)**  
  **Pre-built ML and DL infrastructure**—automates creation of compute resources with common ML/DL libraries, top-tier libraries with faster update cadence and embedded optimizations . **Photon**: improves performance for Spark SQL, DataFrames, feature engineering, GraphFrames, and xgboost4j—but **not** for Python packages like XGBoost, PyTorch, or TensorFlow . **Access mode**: Dedicated required for Unity Catalog access . **Critical note**: Databricks now **recommends AI Runtime** instead—a serverless GPU compute offering optimized for deep learning with simplified setup and faster provisioning . **Best for**: teams already on Databricks wanting ML libraries pre-installed on Spark clusters.

- **[Amazon SageMaker](https://aws.amazon.com/sagemaker/pricing/)**  
  **End-to-end ML platform with pay-as-you-go pricing**—no upfront commitments or minimum fees . **Pricing dimensions**: instance usage (training, hosting, notebooks), storage (EBS, S3), data processing jobs, model deployment, and MLOps (Pipelines, Model Monitor) . **SageMaker Unified Studio**: free tier includes core requests (domain setup, project/user management) and AWS Free Tier allocations for notebooks (250 hours/month sc.t3.medium for first 2 months) . **SageMaker Catalog**: metadata storage free up to 20 MB; $0.40/GB beyond . **Best for**: AWS-native teams wanting a comprehensive ML platform with pay-as-you-go pricing and broad AWS service integration.

- **[Google Vertex AI](https://cloud.google.com/vertex-ai)**  
  **End-to-end ML platform with Model Garden**—200+ models, Gemini-first with third-party options (Anthropic Claude, Llama) . **Pricing**: per-token on-demand or provisioned throughput; **context caching discounts** for Gemini . **Gemini 2.5 Flash**: $0.30/M input tokens, $2.50/M output; **Flash-Lite**: $0.10/M input, $0.40/M output . **Uptime SLA**: 99.5% for Gemini Enterprise Agent Platform online inference; 99.9% for several other Vertex AI services . **Data gravity**: grounds into BigQuery and Workspace—strong pull for analytics-heavy teams already on Google Cloud . **Best for**: teams wanting Gemini's long context windows and first-party multimodal grounding with BigQuery integration.

- **[Weights & Biases](https://wandb.ai/pricing)**  
  **Experiment tracking and AI application observability**—free tier includes experiment tracking, registry/lineage tracking, AI application evaluations, tracing, and scorers . **Pro from $60/month**: adds CI/CD automations, Slack/email alerts, unlimited teams, team-based access controls, service accounts, priority support . **Enterprise custom**: single-tenant option, HIPAA compliance, secure private connectivity, customer-managed encryption keys, SSO, dedicated CSM . **Personal free**: 1 user seat, experiment tracking, registry/lineage, local W&B server via Docker—**corporate use not allowed** . **Academic**: free Pro license for research not connected to a for-profit entity . **Best for**: teams wanting experiment tracking and LLM observability with a generous free tier and academic access.

- **[Domino Data Lab](https://domino.ai/pricing)**  
  **Enterprise MLOps platform with predictable subscription units**—pricing based on platform tier and number of users . **Deployment**: Domino Cloud (single-tenant SaaS) or **self-hosted** (VPC or on-premises, including air-gapped) . **Tiers**: **Premium** (growing AI initiatives, pooled CSM, 2-hour urgent SLA) and **Enterprise** (regulated industries, designated CSM, 1-hour urgent SLA) . **User licenses**: **Data Science Professional** (full development/MLOps, GPU access, distributed computing) and **Data Analyst** (Python/R environments, dashboard apps, limited compute) . **Add-ons**: **FinOps** (cost management, budget alerts, auto-shutdown, autoscaling) and **Nexus** (hybrid/multicloud data planes) . **Best for**: enterprises wanting a governed MLOps platform with self-hosted or SaaS deployment and predictable per-user pricing.

- **[Saturn Cloud](https://saturncloud.io/pricing/)**  
  **Serverless data science with pay-as-you-go hourly rates**—no per-request billing; pay per hour while a resource runs plus storage per GB-month . **Auto-shutoff**: workspaces can stop themselves after an idle period you set . **AWS pricing examples**: r5.large (2 vCPU, 16 GB) at **$0.13/hour**; g5.xlarge (A10G GPU, 4 vCPU, 16 GB) at **$1.00/hour**; p3.16xlarge (8× V100) at **$24.48/hour** . **Free plan** available; **Pro plan** unlocks resource usage capabilities without lengthy reservations . **Best for**: data scientists wanting on-demand GPU/CPU with auto-shutoff and no commitments.

- **[Paperspace (DigitalOcean)](https://docs.digitalocean.com/products/paperspace/pricing/)**  
  **Cloud GPU and CPU machines billed hourly**—no ingress or egress bandwidth charges . **Critical billing difference**: when a machine is **powered off**, compute billing stops—unlike DigitalOcean Droplets which bill per second for as long as the Droplet exists . **But**: attached storage, public IP addresses, and add-ons **continue billing until destroyed** . **GPU pricing**: GPU+ (M4000) $0.45/hr; RTX4000 $0.56/hr; A4000 $0.76/hr; A5000 $1.38/hr; A6000 $1.89/hr; V100 $2.30/hr; A100 $3.09/hr; A100-80G $3.18/hr; H100×8 **$47.60/hr** . **Free machines**: limited CPU/GPU for development and testing—Notebooks only in private workspaces . **Best for**: teams wanting hourly GPU access with the ability to stop compute billing by powering off machines.

- **[Lightning AI](https://lightning.ai/pricing)**  
  **Free GPU hours then pay-as-you-go**—up to **50 free GPU hours**; free CPU Studio runs 24/7 (requires restart every 4 hours) . **Pricing examples**: T4 16GB **$0.55/hr**; L4 24GB **$0.79/hr**; A100 40GB **$2.19/hr**; H100 80GB **$5.45/hr**; H200 141GB **$4.50/hr**; B200 180GB **$9.86/hr**; 8× TPU v5e **$4.72/hr** . **Plans**: **Free** (2 seats, 2 concurrent GPUs, 50 GB storage); **Pro $50/mo** (5 seats, 6 concurrent GPUs, 200 GB storage, 1 free 24/7 Studio, 64 core CPUs); **Teams $140/mo** (10 seats, 12 concurrent GPUs, 2 TB storage, full-node GPUs, real-time cost controls); **Enterprise** (unlimited seats/GPUs/storage, priority GPU access, SAML/SSO, SOC 2 Type 2, 99.95% uptime SLA) . **Storage**: **$0.10/GB-month**—the only line on your bill; **$0/GB out** (AWS meters at $0.09/GB); **$0/1K requests** . **Best for**: developers wanting free GPU hours and transparent per-hour pricing with a path to team plans.

- **[Modal](https://modal.com/pricing)**  
  **Serverless compute with active-resource pricing**—pay per second for what you use, with a small request floor . **Sandboxes burst**: start at 0.125 cores/128 MiB, grow as needed, give back when done—**pay for average usage, not peak** . **Pricing**: CPU **$0.00003942/core/sec** (equivalent to $0.00001389/core/sec fixed billing); memory **$0.00000667/GiB/sec** (equivalent to $0.000005/GiB/sec fixed billing); **A100 80GB $0.000694/sec (~$2.50/hr)**; **H100 SXM5 $0.001097/sec (~$3.95/hr)** . **Cost example**: 20-minute coding agent task—**8.4¢** with bursting vs. **20.0¢** with fixed reservation—**58% savings** . **Plans**: **Starter** (3 workspace seats, limited scheduled/web functions); **Team $250/month + compute** (unlimited seats, 10,000 containers + 50 GPU concurrency, 10 TiB free egress); **Enterprise** (volume discounts, audit logs, Okta SSO, HIPAA) . **Container timeout**: 60 seconds after last input by default—configurable; once scaled to zero, no charges . **Best for**: teams with spiky or unpredictable workloads wanting per-second billing without cluster management—saving up to **58% vs. fixed reservations** .

- **[Anyscale](https://www.anyscale.com/pricing)**  
  **Managed Ray—the distributed Python framework** from Ray's original creators . **Deployment**: Hosted (Anyscale-managed infrastructure) or **BYOC** (Bring Your Own Cloud—deploy in your VPC or on-prem, use existing GPU reservations) . **Pricing**: pay-as-you-go compute—**CPU only AC 0.0135/hr**; **T4 AC 0.5682/hr**; **L4 AC 0.9542/hr**; **A10G AC 1.3635/hr**; **A100 AC 4.9591/hr**; H/B/GB GPU families . **$100 free credits** to start . **Critical caveat**: rates are **Anyscale's rates, not the cloud provider's**—price the same GPU directly on your cloud account and the gap is the platform margin . When clusters run in your own cloud, **the cloud provider invoices the VMs, disks, and network, not Anyscale** . **Best for**: AI/ML teams running Ray workloads wanting managed clusters with BYOC flexibility—accepting Anyscale's platform margin on compute.

## Open-Source GitHub Projects

- **[Ray](https://github.com/ray-project/ray)**  
  **Open-source distributed computing framework for Python and AI**—parallelizes Python applications across heterogeneous clusters. **Anyscale advantage**: RayTurbo provides workload-specific optimizations not in open-source—**5× faster data preprocessing**, plus managed observability, cost controls, and SLA-backed support. **Best for**: AI/ML teams wanting distributed Python without managed-service pricing—accepting the operational burden of cluster management and the performance gap versus Anyscale.

- **[OME (Open Model Engine)](https://github.com/sgl-project/ome)**  
  **Kubernetes operator for enterprise-grade LLM management and serving** (MIT, v0.1.1)—model management (first-class custom resources, distributed storage with automated repair, double encryption), **intelligent runtime selection** (weighted scoring based on architecture, format, quantization, parameter size, framework compatibility), **optimized deployments** (prefill-decode disaggregation, multi-node inference, GPU bin-packing scheduling), and **runtime integrations** (SGLang, Triton) . **Kubernetes ecosystem**: Kueue for gang scheduling, LeaderWorkerSet for multi-node deployments, KEDA for autoscaling, Gateway API for traffic routing . **Automated benchmarking**: BenchmarkJob custom resource with configurable traffic patterns and concurrent load testing . **Production readiness**: v1beta1 API, unit/integration test coverage, production deployments with large-scale LLM workloads, RBAC, high availability mode . **Best for**: Kubernetes-native teams wanting enterprise LLM serving with intelligent runtime selection and GPU bin-packing—MIT licensed.

- **[LaredoMLOps](https://github.com/istr-uc/LaredoMLOps)**  
  **Open-source tool simplifying ML pipeline creation, versioning, deployment, and monitoring**—based on scikit-learn, autogluon, PyTorch (soon), and Keras (soon) . **Status**: Active development (v2, August 2026)—Python, funded by Spanish research agency . **Best for**: researchers and teams wanting a lightweight MLOps pipeline tool with scikit-learn/autogluon support—accepting early-stage maturity.

### Additional Strong Open-Source Options

- **KubeRay** — Open-source Kubernetes operator for Ray—helps teams get started with managing Ray workloads, but Anyscale notes that scaling Ray to production still requires building developer tooling, observability, cost controls, job queues, and user management. **Best for**: Kubernetes-native teams wanting to self-manage Ray.
- **SGLang** — Open-source inference engine with cache-aware load balancing, multi-node deployment, prefill-decode disaggregated serving, and multi-LoRA adapter serving—integrated with OME . **Best for**: teams wanting high-performance LLM serving with advanced caching and disaggregation.
- **MLflow** — Open-source platform for the ML lifecycle—experiment tracking, model registry, and deployment. **Best for**: teams wanting open-source experiment tracking without W&B licensing.

**Frameworks for building custom systems**: For **managed Ray with BYOC flexibility**, **Anyscale** provides RayTurbo optimizations and production tooling—accepting platform margin on compute . For **serverless compute with per-second active-resource billing**, **Modal** bursts sandboxes and bills for average usage—saving up to **58% vs. fixed reservations** . For **free GPU hours and transparent per-hour pricing**, **Lightning AI** offers **50 free GPU hours** and plans from $50/month . For **enterprise LLM serving on Kubernetes**, **OME** provides intelligent runtime selection and GPU bin-packing—MIT licensed . For **experiment tracking with a generous free tier**, **Weights & Biases** includes tracking, evaluations, and tracing at $0 . For **self-managed distributed Python**, **Ray** is the open-source framework—accepting operational ownership and the performance gap versus Anyscale.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Databricks now recommends AI Runtime over Runtime ML**: Databricks explicitly states "AI Runtime is a serverless GPU compute offering optimized for deep learning with simplified setup, faster provisioning, and better performance" . Runtime ML remains available but is no longer the recommended path for deep learning.
- **Anyscale's rates are not cloud provider rates**: The $4.9591/hr A100 rate is **Anyscale's rate, not your cloud provider's**—price the same GPU directly on your cloud account and the gap is the platform margin you're paying for managed scheduling . When clusters run in your own cloud, **the cloud provider invoices the VMs, disks, and network, not Anyscale** .
- **Paperspace stops compute billing on power-off—but storage/IPs keep billing**: Unlike DigitalOcean Droplets which bill for as long as the Droplet exists, Paperspace stops compute billing when a machine is powered off . **But** attached storage, public IP addresses, and add-ons **continue billing until destroyed** .
- **Modal's 58% savings claim is workload-dependent**: The 20-minute coding agent example shows **8.4¢** with bursting vs. **20.0¢** with fixed reservation—**58% savings** . This assumes bursty average usage well below peak—your savings will vary with workload spikiness.
- **W&B Personal is free but corporate use is prohibited**: The Personal plan is for personal projects only—**corporate use is not allowed** . Academic institutions can get a free Pro license for research not connected to a for-profit entity .
- **Domino's pricing is subscription-based on users, not compute**: Domino subscriptions are based on **platform tier and number of users**—not compute hours . User licenses distinguish **Data Science Professional** (full GPU/distributed access) from **Data Analyst** (limited compute, Python/R environments) .
- **Saturn Cloud's free plan is limited**: Free Plan provides access for familiarization; **Pro Plan** unlocks resource usage capabilities—but there are no lengthy reservations or commitments on Pro . **Auto-shutoff** can stop workspaces after an idle period you set .
- **OME is v0.1.1 with production deployments**: Despite the early version number, OME reports production deployments with large-scale LLM workloads, v1beta1 API, and high availability mode . Evaluate against your Kubernetes maturity.

---

**Made for ML engineers, platform teams, and data scientists evaluating managed ML and deep learning runtime infrastructure.**  
Let's make ML runtime choices more open, pricing-aware, and honestly scoped.
