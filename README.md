<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data Lifecycle Management (ILM) — Hot-Warm-Cold Tiering, Automated Retention Policies & Data Archival" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ♻️ Awesome Data Lifecycle Management (ILM)

## 🌐 Top Data Lifecycle Management (ILM) & Data Archival Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Hot-Warm-Cold Storage Tiering, Automated Retention Policies, Data Archival, Lakehouse Compaction & Compliance Governance (GDPR, HIPAA, SOC 2)*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Lifecycle Management (ILM / DLM)**. These tools automate data movement across hot, warm, cold, and frozen storage tiers, enforce retention and expiration policies, manage index rollovers, optimize cloud storage costs, and ensure regulatory compliance from ingestion to defensible deletion.

**Category leaders** include **Databricks**, **Snowflake**, **Veeam Data Cloud**, **Elastic Data Lifecycle Management (ILM)**, **Cohesity**, **Rubrik**, **Cribl Lake**, **Druva**, **Own Company (Salesforce)**, and **BigID**.

> [!TIP]
> **Open-source emphasis**: This guide features major active open-source projects for self-hosting, automated index rollover, S3 object storage lifecycle rules, Apache Iceberg / Delta Lake table compaction and expiration, and data privacy governance — ideal for data engineers, platform architects, and storage administrators.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted ILM Platforms](#️-saas--hosted-ilm-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Data Lifecycle Management (ILM) and enterprise data protection market is estimated at **$18B–$25B+ annually**, driven by exponential cloud data growth, AI/lakehouse adoption, and strict regulatory retention mandates (GDPR, HIPAA, SOC 2). The sector is **moderately fragmented**: hyperscale data platforms (Databricks, Snowflake) dominate analytical lakehouse tiering, while specialized cyber-resilience and backup vendors (Veeam, Rubrik, Cohesity, Druva) and observability/governance platforms (Elastic, Cribl, BigID) compete across distinct workload niches.

## ☁️ SaaS / Hosted ILM Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks](https://databricks.com)** | Data intelligence platform offering Unity Catalog governance, automated Delta table vacuuming, predictive optimization, and tiered lakehouse storage management. | `$0.07/DBU` (Jobs Light Compute) | Community Edition (free, shared AWS cluster) or 14-day Enterprise trial | `$236B valuation ($8B+ ARR)` |
| **[Snowflake](https://snowflake.com)** | Cloud data platform featuring automated Time Travel retention windows, Fail-safe recovery tiers, zero-copy cloning, and storage lifecycle policies. | `$2.00/credit` (Standard Edition) + `$23–$40/TB/mo` storage | 30-day free trial with `$400` in credits | `~$100B market cap ($4.7B+ product rev)` |
| **[Veeam Data Cloud](https://veeam.com)** | Cloud backup and storage lifecycle management service orchestrating automated tiering from operational snapshots to immutable object storage archives. | `$3–$7/user/mo` (M365) or `$14/TB/mo` (Vault) | 14-day SaaS trial; 30-day Data Platform trial; Community Edition (up to 10 workloads) | `$15B valuation ($1.7B+ ARR)` |
| **[Elastic Data Lifecycle Management (ILM)](https://elastic.co)** | Automated index lifecycle engine in Elastic Cloud and Elastic Stack managing hot, warm, cold, and frozen data tiers, rollovers, shrink operations, and retention deletion. | `$99/mo` (Standard Hosted tier) | 14-day free trial (8 GB RAM, 240 GB storage, 1 deployment) | `~$10B+ market cap ($1.3B+ ARR)` |
| **[Cohesity](https://cohesity.com)** | Enterprise data management platform providing policy-based lifecycle tiering, automated snapshot expiration, and WORM-compliant archival across hybrid clouds. | `$29,100/yr` for 10 BETB (AWS Marketplace DPaaS) | 30-day sales-assisted cloud trial (no perpetual free tier) | `$5.7B–$8B valuation` |
| **[Rubrik](https://rubrik.com)** | Zero-trust data security platform automating SLA-driven backup policies, immutable archival tiering to cloud object storage, and compliance retention. | Custom enterprise quote (Business / Enterprise editions) | Scoped SaaS trials (M365: max 500 users / 10 TB; Google Workspace: 10 users / 500 GB) | `$5.6B+ market cap ($1.66B+ ARR)` |
| **[Cribl Lake](https://cribl.io)** | Observability data lake automating telemetry retention policies, hot-to-cold tiering, and scheduled data replay on low-cost object storage. | `$0.02–$0.05/GB/mo` (BYOS / Cribl-managed) | Free tier up to `1 TB/day` ingestion, 1 worker group, 50 GB lake capacity | `$3.5B valuation ($300M+ ARR)` |
| **[Druva](https://druva.com)** | 100% SaaS cloud data protection and management platform automating long-term retention, cold-tier archival, and legal hold lifecycles for enterprise workloads. | Consumption-based per TB-month (Business / Enterprise / Elite) | Guided free trial available via sales/portal | `$2.0B valuation ($200M+ ARR)` |
| **[Own Company (Salesforce)](https://owndata.com)** | SaaS data protection and archiving platform automating retention policies, sandbox seeding, and compliance purging for CRM and enterprise cloud apps. | `~$5,000–$6,000+/yr` est. entry (custom quote) | Guided sandbox PoC / trial via Salesforce AppExchange | `$1.9B acquisition ($135M–$300M est. ARR)` |
| **[BigID](https://bigid.com)** | AI-driven data intelligence platform automating data discovery, retention policy enforcement, data minimization, and defensible deletion across cloud and on-prem stores. | `~$25,000/yr` est. entry (Express / Business / Enterprise) | Guided PoC / AWS Marketplace trial (no self-serve free tier) | `$1.0B valuation ($108M est. ARR)` |

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count.*

- **[MinIO (Object Lifecycle Management)](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance open-source S3-compatible object store supporting automated bucket lifecycle rules for tiering, transitioning, and expiring objects.

- **[ClickHouse (TTL & Tiered Storage)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-performance open-source columnar OLAP database supporting column- and table-level Time-To-Live (TTL) expressions to automatically move, aggregate, or delete aging data.

- **[SeaweedFS](https://github.com/seaweedfs/seaweedfs)** [![GitHub_Stars](https://img.shields.io/github/stars/seaweedfs/seaweedfs?style=social&color=white)](https://github.com/seaweedfs/seaweedfs/stargazers)  
  Fast open-source distributed file and object store with built-in TTL expiration, tiered cloud storage migration, and automated volume compaction.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Cloud-native open-source log aggregation system featuring table manager and compactor retention policies to automatically expire logs in object storage.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series extension for PostgreSQL featuring automated chunk compression, data retention drop policies, and tiered object storage movement.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective open-source time-series database supporting configurable retention periods, downsampling, and automated storage compaction.

- **[Ceph (RGW Lifecycle Management)](https://github.com/ceph/ceph)** [![GitHub_Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers)  
  Open-source unified distributed storage system supporting S3-compatible bucket lifecycle policies for automated tier transitions and object expiration.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata, data lineage, and governance platform enabling teams to track dataset ownership, PII classification, and lifecycle status.

- **[Kopia](https://github.com/kopia/kopia)** [![GitHub_Stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers)  
  Fast, encrypted open-source backup and snapshot management tool supporting customizable GFS (Grandfather-Father-Son) retention policies and automated pruning.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible open-source metadata platform supporting automated data governance, deprecation workflows, PII tagging, and lifecycle compliance tracking.

- **[Velero](https://github.com/vmware-tanzu/velero)** [![GitHub_Stars](https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white)](https://github.com/vmware-tanzu/velero/stargazers)  
  Open-source Kubernetes backup and migration tool enabling scheduled cluster snapshots with automated TTL expiration and object storage lifecycle integration.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open-source lakehouse table format featuring built-in snapshot expiration, orphan file cleanup, partition evolution, and compaction procedures for data lifecycle control.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage layer offering ACID transactions, configurable log retention intervals, time travel, and `VACUUM` lifecycle commands to purge stale data files.

- **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open-source data lakehouse platform providing automated file sizing, asynchronous compaction, clustering, and timeline cleaning for streaming and batch datasets.

- **[pg_partman](https://github.com/pgpartman/pg_partman)** [![GitHub_Stars](https://img.shields.io/github/stars/pgpartman/pg_partman?style=social&color=white)](https://github.com/pgpartman/pg_partman/stargazers)  
  Open-source PostgreSQL partition management extension that automates time- and serial-based partition creation, retention detachment, and archival cleanup.

- **[Apache Ranger](https://github.com/apache/ranger)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/ranger?style=social&color=white)](https://github.com/apache/ranger/stargazers)  
  Open-source data governance framework providing centralized security, tag-based retention policies, and audit tracking across Hadoop, Hive, Iceberg, and Kafka.

- **[Fides](https://github.com/ethyca/fides)** [![GitHub_Stars](https://img.shields.io/github/stars/ethyca/fides?style=social&color=white)](https://github.com/ethyca/fides/stargazers)  
  Open-source privacy engineering platform automating data mapping, DSAR fulfillment, consent enforcement, and automated retention erasure across databases.

- **[OpenSearch Index State Management (ISM)](https://github.com/opensearch-project/index-management)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/index-management?style=social&color=white)](https://github.com/opensearch-project/index-management/stargazers)  
  Open-source policy engine for OpenSearch that automates index rollovers, replica adjustments, force merges, cold snapshots, and retention-based deletions.

### 🧩 Additional Strong Open-Source Options

- **[Rclone](https://github.com/rclone/rclone)** [![GitHub_Stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers) — Automated, policy-driven cold-storage synchronization and archival transfers across 70+ cloud storage backends.
- **[Apache Airflow](https://github.com/apache/airflow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers) — Workflow orchestrator for scheduled data archival, compaction, anonymization, and retention purge DAGs.
- **[Presidio (Microsoft)](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers) — Open-source PII detection and anonymization before moving datasets into long-term cold archives.
- Many community **S3 bucket lifecycle Terraform modules** and **Iceberg/Delta maintenance Spark jobs** for automated lakehouse hygiene.

**Frameworks for building custom systems**: Combine **Apache Iceberg** or **Delta Lake** on **MinIO** with **OpenSearch ISM** (log tiering), **OpenMetadata + Fides** (governance & PII erasure), and **Apache Airflow** for automated end-to-end data lifecycle management.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Automated retention expiration and deletion policies permanently destroy data once TTL thresholds are reached; always verify legal hold requirements, regulatory compliance rules, and backup snapshots before enabling automated purges.
- Transitioning data to cold archive tiers (such as S3 Glacier Deep Archive) often imposes minimum storage duration penalties and delayed retrieval times; model access patterns carefully.

---

**Made for data engineers, platform architects, compliance officers, and open-source developers.**  
Let's make data lifecycle management more open, automated, and cost-effective.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Lifecycle-Management-ILM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Lifecycle-Management-ILM&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Data Lifecycle Management (ILM)**! If this curated resource helped you design better data tiering, archival, or compliance pipelines, please consider **starring, forking, and sharing** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)
