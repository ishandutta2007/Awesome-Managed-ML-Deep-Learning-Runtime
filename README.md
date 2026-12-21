# Awesome-Managed-ML-Deep-Learning-Runtime

# Top Managed MySQL Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Managed MySQL, Distributed SQL & Self-Hosted MySQL Operators*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed MySQL Databases**. These services run MySQL for you—handling provisioning, backups, replication, and patching—so teams can use the world's most popular open-source database without operating the infrastructure themselves.

**Examples** include Oracle MySQL Database Service (HeatWave), PlanetScale, Amazon RDS for MySQL, Google Cloud SQL, Azure Database for MySQL, Aiven for MySQL, DigitalOcean Managed MySQL, TiDB Cloud, ScaleGrid, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the engine and Kubernetes-operator layers**. **MySQL Community Server** itself is open source and runs everywhere. **Vitess** provides horizontal sharding for MySQL-compatible databases—the engine behind PlanetScale . **Percona Operator for MySQL** automates highly available MySQL clusters on Kubernetes with group replication and HAProxy . The gap versus SaaS is **managed infrastructure and operational simplicity**—PlanetScale's branching and sharding, RDS's Multi-AZ failover, and HeatWave's in-memory query accelerator are platform capabilities that self-hosted MySQL requires you to assemble.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle MySQL Database Service (HeatWave)](https://www.oracle.com/mysql/)**  
  **MySQL cloud service with integrated HeatWave query accelerator**—100% built on MySQL Enterprise Edition, managed by Oracle's MySQL engineering team . **Pricing**: Standard memory per physical core/month at **$41.37** (AMD Rome, 8GB/core)—compared to AWS RDS MySQL at **$127.22** (+208%), Azure at **$130.94** (+217%), and Google Cloud SQL at **$107.58** (+160%) . **High memory** at **$54.46** vs. AWS **$178.56** (+228%), Azure **$176.33** (+224%), and GCP **$140.17** (+157%) . **Storage**: **$0.040/GB-month** vs. AWS **$0.115** (+188%), Azure **$0.115** (+188%), and GCP **$0.170** (+325%) . **Backup**: **$0.040/GB-month** with free quota . **Best for**: OCI-centric teams wanting MySQL with HeatWave analytics at significantly lower list prices than hyperscaler MySQL offerings.

- **[PlanetScale](https://planetscale.com/pricing)**  
  **Fully-managed Vitess (MySQL-compatible), Neki (sharded Postgres preview), and Postgres databases**—Base plan is self-serve with 22 cluster sizes, sharding, branching, query insights, and network-attached or Metal storage . **Vitess Base**: **10 GB storage included**; additional storage at **$0.50/GB** (non-HA) or **$1.50/GB** (HA production branch with 1 primary + 2 replicas) . **Metal storage**: depends on selected NVMe drive size . **Development branches**: ~1,440 hours included (2× hours of current month) . **Horizontal sharding**: included on Vitess; Postgres horizontal sharding only in Neki . **Data Branching®**: included on Vitess only . **Free plan**: **no free plan**—all databases require a paid subscription starting with Base . **Single-node Postgres from $5/month**; **smallest Vitess cluster (PS-10, 1 primary + 2 replicas) at $39/month** on AWS us-east-1 . **Best for**: teams wanting MySQL-compatible sharding with branching workflows—accepting no free tier and network-attached or Metal storage trade-offs.

- **[Amazon RDS for MySQL](https://aws.amazon.com/rds/mysql/pricing/)**  
  **Managed MySQL on AWS**—on-demand pricing with no upfront costs; **Reserved Instances** for 1- or 3-year discounts; **Database Savings Plans** for flexible commitment-based savings . **Multi-AZ deployments**: one standby instance for high availability, or **two readable standby instances** across three AZs for enhanced availability and read scaling . **T4g and T3 CPU credits**: unlimited mode—if average CPU utilization over a rolling 24-hour period exceeds the baseline, CPU credits are billed at **$0.075 per vCPU-hour** . **Billing granularity**: per-second with a **10-minute minimum** after billable status changes (create, start, modify) . **Best for**: AWS-native teams wanting fully managed MySQL with broad instance options and reserved-capacity discounts.

- **[Google Cloud SQL for MySQL](https://cloud.google.com/sql/mysql/pricing)**  
  **Managed MySQL on GCP**—example estimates (7×24, us-central1, no egress): **test instance (1 CPU, 614 MB, 10 GB)** at **$9.37/month**; **production HA (4 CPU, 24 GB, 60 GB storage, 80 GB backup, 3-year commitment)** at **$273.55/month**; **high-performance HA (32 CPU, 208 GB, 10,230 GB storage, 1,000 GB backup, 3-year commitment)** at **$5,532.26/month** . **Best for**: GCP-native teams wanting managed MySQL with straightforward per-instance pricing and committed-use discounts.

- **[Azure Database for MySQL](https://azure.microsoft.com/en-us/products/mysql/)**  
  **Managed MySQL on Azure**—**Burstable compute** pricing: Basic (1 vCore, 1 GB) at **¥0.0723/hour**; B1MS (1 vCore, 2 GB) at **¥0.1449/hour**; B2S (2 vCore, 4 GB) at **¥0.5796/hour**; B4ms (4 vCore, 16 GB) at **¥2.315/hour** . **Storage**: **¥0.8100/GB-month** including 3 IOPS/GB; additional IOPS at **¥0.3528/IOPS/month** above included IOPS . **Backup**: no additional charge up to **100% of provisioned storage**; additional at **¥0.5472/GB-month** (GRS doubles storage) . **Billing**: hourly, with partial hours billed as full hours—**a server created and deleted after 5 minutes is charged for one full hour** . **Best for**: Azure-native teams wanting flexible server sizing with predictable hourly compute rates.

- **[Aiven for MySQL](https://aiven.io/mysql)**  
  **Three tiers with clear upgrade paths**—**Startup from $99/month** ($0.14/hour): 1 dedicated VM, 2–96 CPU, 4–384 GB RAM, 80 GB–7.17 TB storage, **99.99% uptime SLA** . **Business from $260/month** ($0.36/hour): **2 dedicated VMs** with high availability . **Premium $390/month** ($0.53/hour): **3 dedicated VMs** with a second standby node . **All networking cost included**; **seamless upgrade/downgrade**; **one-click version upgrade**; **PITR**: 2 days on Startup, 14 days on Business, 30 days on Premium . **Best for**: teams wanting a managed MySQL plan with included networking, clear HA upgrade paths, and PITR—accepting higher entry price than DigitalOcean.

- **[DigitalOcean Managed MySQL](https://docs.digitalocean.com/products/databases/mysql/details/pricing/)**  
  **Standard Edition single-node from $15.00/month** (1 GiB RAM)—not highly available but with automatic failover; recommended for development and testing . **Standard Edition HA from $30.00/month** (2 GiB RAM/1 vCPU primary + matching standby) . **Read-only nodes from $15.00/month** . **Additional storage**: **$0.215/GiB-month** (Standard) . **Advanced Edition from $130.00/month** (8 GiB RAM/2 vCPU node) + storage at **$0.115/GiB-month**; can add two standby nodes . **Traffic to/from managed databases does not count against bandwidth** . **Rolling restrictions**: some accounts cannot create Standard clusters with >4 GiB RAM or add standby/read-only nodes . **Best for**: SMBs wanting the lowest entry price for managed MySQL—accepting single-node HA limitations and rolling plan restrictions.

- **[TiDB Cloud Premium](https://www.pingcap.com/tidb-cloud/)**  
  **MySQL-compatible distributed SQL**—**Request Capacity Unit (RCU) at $0.36/RCU/month**; **row-based storage $0.20/GiB-month**; **columnar storage $0.05/GiB-month** . **Backup storage**: **$0.02829/GB-month** . **Network egress**: **$0.1/GB** (public), **$0.02/GB** (private) . **Changefeed (TiCDC)**: **$0.1307/CCU/hour** . **Public preview pricing**—may change at GA; customers creating Premium instances during preview offered a Price Protection Plan . **Best for**: teams needing MySQL compatibility with horizontal scalability and HTAP—accepting preview pricing and RCU-based billing.

- **[ScaleGrid for MySQL](https://scalegrid.io/)**  
  **Fully managed dedicated hosting**—**from $23/month** for MySQL; priced by data size, replica sets, and cloud provider . **All-inclusive**: 100% of network, disk, machine, data transfer, log rotation, OS patching, and version upgrade costs included—**no data transfer charges** . **Up to 5 free backups** (scheduled and on-demand); additional backups for a fee . **Full SSH access** and **superuser admin access**—unlike most managed services . **Deploy on** AWS, Azure, GCP, OCI, Linode, or DigitalOcean . **Best for**: teams wanting managed MySQL with SSH access and all-inclusive pricing—accepting smaller ecosystem than hyperscalers.

## Open-Source GitHub Projects

- **[MySQL Server](https://github.com/mysql/mysql-server)**  
  **The open-source relational database** beneath every managed service listed here—**12,434 GitHub stars**, 4,362 forks, C++ . **ACID-compliant**, widely deployed, with InnoDB storage engine, replication, and partitioning. **Best for**: teams wanting full control over their MySQL deployment—accepting operational ownership of backups, replication, patching, and monitoring.

- **[Vitess](https://github.com/vitessio/vitess)**  
  **Horizontal sharding for MySQL-compatible databases**—the engine behind PlanetScale . **Sharding model**: a keyspace can be sharded or unsharded; sharded keyspaces partition rows into databases of identical schema . **Horizontal sharding**: splitting or merging shards; **vertical sharding**: moving tables from an unsharded keyspace to a different keyspace . **Zero-downtime resharding**: copies, verifies, and keeps data up-to-date on new shards while existing shards serve live traffic—switchover occurs with **only a few seconds of read-only downtime** . **Best for**: teams needing MySQL-compatible horizontal scaling without a managed service—accepting Vitess operational complexity.

- **[Percona Operator for MySQL](https://github.com/percona/percona-server-mysql-operator)**  
  **Kubernetes operator for highly available MySQL clusters**—automates creation and management based on Percona Server for MySQL . **Group replication** with HAProxy or MySQL Router—**GA status** since version 1.0.0 . **Asynchronous replication** with Orchestrator and HAProxy—**tech preview** status, not recommended for production yet . **Features**: deploy clusters via Kubernetes Services, monitor with Percona Monitoring and Management, customize MySQL configuration, manage system user passwords . **Best for**: Kubernetes-native teams wanting automated MySQL HA—accepting group replication as the production-ready path.

### Additional Strong Open-Source Options

- **MySQL Community Edition** — The free, open-source version of MySQL Server—GPLv2 licensed. **Best for**: teams wanting MySQL without commercial licensing—accepting no Oracle Premier Support or Enterprise features.
- **Percona Server for MySQL** — Open-source MySQL fork with additional performance and management features—the foundation for the Percona Operator . **Best for**: teams wanting MySQL compatibility with enhanced observability and backup tooling.

**Frameworks for building custom systems**: For **managed MySQL with the lowest list prices**, **Oracle MySQL Database Service (HeatWave)** offers Standard memory at **$41.37/core/month** vs. AWS **$127.22** and Azure **$130.94** . For **MySQL-compatible horizontal sharding with branching**, **PlanetScale** provides Vitess with Data Branching®—accepting no free tier . For **AWS-native managed MySQL with Multi-AZ HA**, **Amazon RDS for MySQL** offers one or two readable standbys across three AZs . For **the lowest entry price**, **DigitalOcean Managed MySQL** starts at **$15/month** for single-node Standard Edition . For **self-managed Kubernetes MySQL**, **Percona Operator** provides GA group replication with HAProxy . For **horizontal sharding without a managed service**, **Vitess** provides zero-downtime resharding—accepting operational complexity .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Oracle's HeatWave pricing claims are vendor-published**: The comparison showing Oracle at **$41.37/core/month** vs. AWS **$127.22** (+208%) and Azure **$130.94** (+217%) is from Oracle's own materials . Verify current pricing and your specific configuration before committing.
- **PlanetScale has no free plan**: All databases require a paid subscription starting with Base—**single-node Postgres from $5/month**, smallest Vitess cluster at **$39/month** . **Neki (sharded Postgres) is in platform preview**—PlanetScale says not to run production workloads on Neki during the preview .
- **DigitalOcean Standard Edition has rolling restrictions**: Some accounts cannot create Standard clusters with **>4 GiB RAM** or add standby/read-only nodes—restrictions apply to all accounts when rollout finishes . **Single-node clusters are not highly available**—they feature automatic failover but no standby .
- **Azure bills partial hours as full hours**: A MySQL server created and deleted after **5 minutes is charged for one full hour** . **Backup storage is free up to 100% of provisioned storage**—beyond that, **¥0.5472/GB-month** (GRS doubles storage) .
- **TiDB Cloud Premium is public preview**: Prices may change at GA; customers creating Premium instances during preview are offered a Price Protection Plan . **Billing cycle**: if monthly usage reaches or exceeds **$500**, an automatic charge is initiated .
- **Percona Operator asynchronous replication is tech preview**: Only **group replication** is GA—asynchronous replication is not recommended for production yet .
- **MySQL Enterprise Edition licensing is per-server, not per-core**: At list, **$5,350/year for 1–4 socket servers** and **$10,700/year for 5+ sockets**—each chip counts as one socket however many cores it holds . **Development, testing, backup, and disaster recovery installations also require licenses**—a deployment of 20 production servers with matching non-production copies becomes **60 licensable servers** .

---

**Made for database administrators, platform teams, and developers evaluating managed MySQL and self-hosted MySQL infrastructure.**  
Let's make MySQL choices more open, pricing-aware, and honestly scoped.
