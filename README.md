![Awesome Database-as-a-Service (DBaaS) Banner](./assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome Database-as-a-Service (DBaaS)

## 🚀 Top Cloud & Self-Hosted Database-as-a-Service (DBaaS) Ecosystem

**Curated List of Managed Cloud Databases, SaaS Platforms & Open-Source GitHub Projects**  

*Focused on Managed Cloud Databases, Self-Hosted DBaaS Control Planes, Kubernetes Database Operators, Serverless Branching Databases & High-Availability Clustering*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Database-as-a-Service (DBaaS)**. These tools automate database provisioning, high-availability failover, point-in-time recovery (PITR) backups, read-replica scaling, copy-on-write branching, TLS certificate rotation, and observability across PostgreSQL, MySQL, MongoDB, distributed SQL, and streaming datastores.

**Open-source emphasis**: Includes major active projects for self-hosted DBaaS control planes & PaaS platforms (`KubeBlocks`, `Percona Everest`, `Coolify`, `Dokku`, `Supabase`), production Kubernetes Database Operators (`CloudNativePG`, `Zalando Postgres Operator`, `Vitess`, `Strimzi`), serverless & branching open-source databases (`Neon`, `CockroachDB`, `YugabyteDB`, `TiDB`, `FerretDB`), and high-availability clustering engines (`Patroni`, `pgBackRest`, `PgBouncer`) — ideal for platform engineers, DBAs, and DevOps teams building internal DBaaS clouds.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Database-as-a-Service (DBaaS)** market is estimated at **$27.1 billion to $29.5 billion in 2026** (up from ~$23.6B–$25.5B in 2025), growing at a 12%–17%+ CAGR. The sector is **highly concentrated at the top**—with hyperscalers and major platform leaders (AWS, Microsoft Azure, Google Cloud, Oracle, and MongoDB) controlling over 80% of total market share—while remaining **moderately fragmented** across specialized niches such as serverless Postgres, distributed SQL, AI/vector databases, and self-hosted Kubernetes operators.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation) |
| --- | --- | --- | --- | --- |
| **[Microsoft Azure SQL Database & Cosmos DB](https://microsoft.com)** | Managed intelligent SQL Server cloud database with elastic pools and hyperscale storage, paired with globally distributed multi-model Azure Cosmos DB. | **$5/month** (Azure SQL S0 10 DTU) | **Free forever:** 100,000 vCore seconds/mo, 32 GB data & 32 GB backup storage (up to 10 databases/subscription) | **~$3T+ market cap** (Microsoft) |
| **[Amazon RDS & Amazon Aurora](https://amazon.com)** | Managed cloud relational database service supporting PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, and cloud-native Aurora with Multi-AZ failover and automated backups. | **$0.016/hour** (~$12/mo for `db.t3.micro`/`db.t4g.micro` + $0.115/GB-mo storage) | **12-month free tier:** 750 hrs/mo Single-AZ micro instance, 20 GB SSD storage, 20 GB backup storage | **~$2.3T+ market cap** (Amazon) |
| **[Google Cloud SQL & AlloyDB](https://google.com)** | Fully managed PostgreSQL, MySQL, and SQL Server service alongside AlloyDB's high-throughput, AI-accelerated PostgreSQL-compatible cloud database engine. | **$0.04/vCPU-hour** + $0.007/GB-hr RAM + $0.17/GB-mo SSD | **90-day free trial:** $300 in free Google Cloud credits (no permanent always-free tier) | **~$2.2T+ market cap** (Alphabet / Google) |
| **[Oracle Database Cloud Service (OCI Autonomous & Base DB)](https://oracle.com)** | Enterprise cloud database platform featuring self-driving Autonomous Database patching/tuning, Exadata Cloud infrastructure, and Oracle Database@AWS/Azure/Google Cloud. | **$0.0807/ECPU-hour** (JSON/APEX; min 2 ECPUs) or **$0.336/ECPU-hour** (ATP/Lakehouse) | **Always Free:** 2 Autonomous DB instances, 20 GB storage each, 1 OCPU equiv (pauses after 7 days inactivity) | **~$450B+ market cap** (Oracle) |
| **[MongoDB Atlas](https://mongodb.com)** | Multi-cloud developer data platform delivering automated MongoDB clusters, global sharding, vector search, time-series collections, and continuous point-in-time recovery. | **$8/month** (Flex tier, $0.011/hr base, capped at $30/mo); **$57/month** (M10 dedicated) | **Free forever (M0):** 512 MB storage, shared RAM/vCPU, no automated backups | **~$20B+ market cap** (MongoDB) |
| **[Supabase](https://supabase.com)** | Open-source Firebase alternative and managed PostgreSQL DBaaS uniting dedicated Postgres instances, instant REST/GraphQL APIs, authentication, storage, and database branching. | **$25/month** (Pro plan, includes $10 compute credit & 8 GB DB) | **Free forever:** 500 MB DB, 2 active projects, 50K MAUs, 1 GB file storage (pauses after 7 days inactivity) | **~$10.5B–$11B valuation** (Series F, 2026) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Managed distributed SQL DBaaS delivering survivability across availability zones and regions with PostgreSQL wire compatibility and automated multi-region data placement. | **$0.20/1M RUs** + $0.50/GiB-mo (Basic pay-as-you-go beyond free allowance) | **Free forever:** $15/mo credit covering 50M Request Units (RUs) and 10 GiB storage/month | **$5B valuation** (Series F) |
| **[Aiven](https://aiven.io)** | Multi-cloud managed open-source data platform offering hosted PostgreSQL, MySQL, Valkey/Redis, Apache Kafka, ClickHouse, OpenSearch, and Dragonfly across AWS, GCP, and Azure. | **$5/month** (Developer plan, 1 CPU / 1 GB RAM / 8 GB storage); **$75/month** (Startup) | **Free forever:** 1 VM, 1 CPU, 1 GB RAM, 1 GB storage (powers off after prolonged inactivity) | **$3B valuation** (Series D) |
| **[Neon](https://neon.tech)** | Serverless PostgreSQL DBaaS separating storage and compute to provide scale-to-zero autoscaling, sub-second copy-on-write database branching, and instant point-in-time restore. | **$0.106/CU-hour** + $0.35/GB-mo storage (Launch usage-based, no monthly minimum) | **Free forever:** 0.5 GB storage/project, 100 CU-hours, scales to zero after 5 mins inactivity | **$1B valuation** (Acquired by Databricks, 2025) |
| **[PlanetScale](https://planetscale.com)** | Serverless and dedicated MySQL DBaaS built on Vitess offering non-blocking schema migrations, database branching, horizontal sharding, and sub-millisecond NVMe performance. | **$5/month** (Single-node Postgres); **$15/month** (HA Postgres); **$39/month** (Vitess MySQL) | **No free tier** (hobby plan retired; minimum $5/mo paid plan required) | **~$565M valuation** (Series C) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Supabase (Self-Hosted Stack)](https://github.com/supabase/supabase)** <a href="https://github.com/supabase/supabase/stargazers"><img src="https://img.shields.io/github/stars/supabase/supabase?style=social&color=white" alt="GitHub_Stars"/></a>  
  Complete open-source Postgres platform bundling PostgreSQL, PgBouncer, PostgREST, GoTrue auth, Realtime, Storage, and Supabase Studio via Docker Compose or Kubernetes.

- **[Grafana](https://github.com/grafana/grafana)** <a href="https://github.com/grafana/grafana/stargazers"><img src="https://img.shields.io/github/stars/grafana/grafana?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source observability and visualization platform for monitoring DBaaS replication lag, lock contention, cache hit ratio, and IOPS dashboards.

- **[Coolify](https://github.com/coollabsio/coolify)** <a href="https://github.com/coollabsio/coolify/stargazers"><img src="https://img.shields.io/github/stars/coollabsio/coolify?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hosted PaaS platform offering one-click managed database provisioning, automated S3 backups, TLS encryption, and volume management for PostgreSQL, MySQL, MariaDB, MongoDB, and Valkey.

- **[PocketBase](https://github.com/pocketbase/pocketbase)** <a href="https://github.com/pocketbase/pocketbase/stargazers"><img src="https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Go backend in 1 file with embedded SQLite (WAL mode), real-time subscriptions, built-in authentication, and admin dashboard UI.

- **[MinIO](https://github.com/minio/minio)** <a href="https://github.com/minio/minio/stargazers"><img src="https://img.shields.io/github/stars/minio/minio?style=social&color=white" alt="GitHub_Stars"/></a>  
  High-performance Kubernetes-native S3-compatible object storage serving as the durable backup, WAL archive, and tiered cold-storage target for self-hosted DBaaS clusters.

- **[Appwrite](https://github.com/appwrite/appwrite)** <a href="https://github.com/appwrite/appwrite/stargazers"><img src="https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hosted Backend-as-a-Service platform combining managed document/SQL databases, real-time APIs, authentication, and web admin consoles out of the box.

- **[TiDB (PingCAP)](https://github.com/pingcap/tidb)** <a href="https://github.com/pingcap/tidb/stargazers"><img src="https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source distributed MySQL-compatible Hybrid Transactional and Analytical Processing (HTAP) database featuring separated compute (`TiDB`), storage (`TiKV`), and columnar (`TiFlash`) tiers.

- **[CockroachDB](https://github.com/cockroachdb/cockroach)** <a href="https://github.com/cockroachdb/cockroach/stargazers"><img src="https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white" alt="GitHub_Stars"/></a>  
  Distributed SQL database engineered for cloud-native horizontal scalability, Raft-based fault tolerance, and multi-region ACID transactions.

- **[Dokku](https://github.com/dokku/dokku)** <a href="https://github.com/dokku/dokku/stargazers"><img src="https://img.shields.io/github/stars/dokku/dokku?style=social&color=white" alt="GitHub_Stars"/></a>  
  Docker-powered mini-Heroku PaaS supporting plugin-based provisioning and linking for PostgreSQL, MySQL, MongoDB, and Redis.

- **[Neon (Open-Source Serverless Postgres)](https://github.com/neondatabase/neon)** <a href="https://github.com/neondatabase/neon/stargazers"><img src="https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source storage engine (`Pageserver` and `Safekeepers`) written in Rust that decouples PostgreSQL storage from compute to enable copy-on-write branching and bottomless object storage.

- **[Vitess (CNCF)](https://github.com/vitessio/vitess)** <a href="https://github.com/vitessio/vitess/stargazers"><img src="https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF-graduated database clustering and horizontal sharding system for scaling massive MySQL deployments on Kubernetes (the open-source engine powering PlanetScale and Slack).

- **[Teleport](https://github.com/gravitational/teleport)** <a href="https://github.com/gravitational/teleport/stargazers"><img src="https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white" alt="GitHub_Stars"/></a>  
  Zero-trust database access plane providing short-lived certificates, identity-based RBAC, and session recording for PostgreSQL, MySQL, MongoDB, and Redis.

- **[FerretDB](https://github.com/FerretDB/FerretDB)** <a href="https://github.com/FerretDB/FerretDB/stargazers"><img src="https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source MongoDB-compatible document database proxy translating MongoDB wire-protocol queries into SQL executed on PostgreSQL and DocumentDB engines.

- **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** <a href="https://github.com/yugabyte/yugabyte-db/stargazers"><img src="https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white" alt="GitHub_Stars"/></a>  
  PostgreSQL-compatible distributed SQL database built for high-performance, cloud-native, multi-region transactional workloads.

- **[CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg)** <a href="https://github.com/cloudnative-pg/cloudnative-pg/stargazers"><img src="https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF-incubating Kubernetes operator for PostgreSQL managing the full database lifecycle—automated failover, rolling updates, WAL archiving to S3/GCS, and read replicas—without external HA tools.

- **[OpenBao](https://github.com/openbao/openbao)** <a href="https://github.com/openbao/openbao/stargazers"><img src="https://img.shields.io/github/stars/openbao/openbao?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source secrets management platform (Linux Foundation fork of Vault) for dynamic database credential rotation and encryption-as-a-service.

- **[Patroni (Zalando)](https://github.com/zalando/patroni)** <a href="https://github.com/zalando/patroni/stargazers"><img src="https://img.shields.io/github/stars/zalando/patroni?style=social&color=white" alt="GitHub_Stars"/></a>  
  Battle-tested open-source template for PostgreSQL High Availability using Python and distributed consensus stores (etcd, Consul, ZooKeeper) for automated leader election and failover.

- **[Strimzi](https://github.com/strimzi/strimzi-kafka-operator)** <a href="https://github.com/strimzi/strimzi-kafka-operator/stargazers"><img src="https://img.shields.io/github/stars/strimzi/strimzi-kafka-operator?style=social&color=white" alt="GitHub_Stars"/></a>  
  CNCF-incubating Kubernetes operator for running Apache Kafka clusters, MirrorMaker, and Kafka Connect as part of an internal streaming DBaaS.

- **[Zalando Postgres Operator](https://github.com/zalando/postgres-operator)** <a href="https://github.com/zalando/postgres-operator/stargazers"><img src="https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white" alt="GitHub_Stars"/></a>  
  Production-proven Kubernetes operator built atop Patroni and Spilo automating PostgreSQL cluster creation, connection pooling, logical backups, and user role management.

- **[CloudBeaver](https://github.com/dbeaver/cloudbeaver)** <a href="https://github.com/dbeaver/cloudbeaver/stargazers"><img src="https://img.shields.io/github/stars/dbeaver/cloudbeaver?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight web-based SQL database manager and query console ideal for embedding inside internal DBaaS portals.

- **[pgBackRest](https://github.com/pgbackrest/pgbackrest)** <a href="https://github.com/pgbackrest/pgbackrest/stargazers"><img src="https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white" alt="GitHub_Stars"/></a>  
  Reliable, high-performance PostgreSQL backup and disaster-recovery manager supporting parallel S3/GCS/Azure streaming, incremental/differential backups, and PITR.

- **[PgBouncer](https://github.com/pgbouncer/pgbouncer)** <a href="https://github.com/pgbouncer/pgbouncer/stargazers"><img src="https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight, high-throughput PostgreSQL connection pooler supporting transaction pooling and low-overhead connection multiplexing.

- **[KubeBlocks](https://github.com/apecloud/kubeblocks)** <a href="https://github.com/apecloud/kubeblocks/stargazers"><img src="https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white" alt="GitHub_Stars"/></a>  
  Cloud-native open-source DBaaS control plane on Kubernetes managing production clusters, backups, scaling, and observability across 35+ database engines (PostgreSQL, MySQL, Redis, Kafka, ClickHouse, Qdrant).

- **[Percona Everest](https://github.com/percona/everest)** <a href="https://github.com/percona/everest/stargazers"><img src="https://img.shields.io/github/stars/percona/everest?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source private DBaaS platform (self-hosted RDS/Atlas alternative) providing a unified web UI and API to provision and manage PostgreSQL, MySQL, and MongoDB clusters on Kubernetes.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-As-A-Service-Dbaas&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-As-A-Service-Dbaas&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome Database-as-a-Service (DBaaS)**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new DBaaS tools
- 📢 **Share** it with your engineering, DevOps, and DBA teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
