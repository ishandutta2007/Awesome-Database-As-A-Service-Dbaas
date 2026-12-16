# Awesome-Database-As-A-Service-Dbaas

## Top Database-as-a-Service (DBaaS) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Managed Cloud Databases, Self-Hosted DBaaS Control Planes, Kubernetes Database Operators, Serverless Branching Databases & High-Availability Clustering*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Database-as-a-Service (DBaaS)**. These tools automate database provisioning, high-availability failover, point-in-time recovery (PITR) backups, read-replica scaling, copy-on-write branching, TLS certificate rotation, and observability across relational, document, distributed SQL, and streaming datastores.



**Examples** include Oracle Database Cloud Service (OCI Base Database / Autonomous DB), Amazon RDS & Aurora, MongoDB Atlas, Google Cloud SQL & AlloyDB, Azure SQL Database, PlanetScale, Supabase, Neon, CockroachDB Cloud, and Aiven (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted DBaaS control planes & PaaS platforms (`KubeBlocks`, `Percona Everest`, `Coolify`, `Dokku`, `Supabase Self-Hosted`), production Kubernetes Database Operators (`CloudNativePG`, `Zalando Postgres Operator`, `Vitess`, `Strimzi`, `Percona Operators`), serverless & branching open-source databases (`Neon OSS`, `CockroachDB`, `YugabyteDB`, `TiDB`, `FerretDB`), and high-availability clustering engines (`Patroni`, `pgBackRest`, `PgBouncer`) — ideal for platform engineers, DBAs, and DevOps teams building internal DBaaS clouds.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[CloudNativePG](https://github.com)**  

  CNCF-incubating Kubernetes operator for PostgreSQL managing the full database lifecycle—automated failover, rolling updates, WAL archiving to S3/GCS, and read replicas—without external HA tools.



- **[Percona Everest](https://github.com)**  

  Open-source private DBaaS platform (self-hosted RDS/Atlas alternative) providing a unified web UI and API to provision and manage PostgreSQL, MySQL, and MongoDB clusters on Kubernetes.



- **[KubeBlocks](https://github.com)**  

  Cloud-native open-source DBaaS control plane on Kubernetes managing production clusters, backups, scaling, and observability across 35+ database engines (PostgreSQL, MySQL, Redis, Kafka, ClickHouse, Qdrant).



- **[Neon (Open-Source Serverless Postgres)](https://github.com)**  

  Open-source storage engine (`Pageserver` and `Safekeepers`) written in Rust that decouples PostgreSQL storage from compute to enable copy-on-write branching and bottomless object storage.



- **[Supabase (Self-Hosted Stack)](https://github.com)**  

  Complete open-source Postgres platform bundling PostgreSQL, PgBouncer, PostgREST, GoTrue auth, Realtime, Storage, and Supabase Studio via Docker Compose or Kubernetes.



- **[Vitess (CNCF)](https://github.com)**  

  CNCF-graduated database clustering and horizontal sharding system for scaling massive MySQL deployments on Kubernetes (the open-source engine powering PlanetScale and Slack).



- **[Patroni (Zalando)](https://github.com)**  

  Battle-tested open-source template for PostgreSQL High Availability using Python and distributed consensus stores (etcd, Consul, ZooKeeper) for automated leader election and failover.



- **[Zalando Postgres Operator](https://github.com)**  

  Production-proven Kubernetes operator built atop Patroni and Spilo automating PostgreSQL cluster creation, connection pooling, logical backups, and user role management.



- **[FerretDB](https://github.com)**  

  Open-source MongoDB-compatible document database proxy translating MongoDB wire-protocol queries into SQL executed on PostgreSQL and DocumentDB engines.



- **[CockroachDB](https://github.com)** & **[YugabyteDB](https://github.com)**  

  Distributed SQL databases engineered for cloud-native horizontal scalability, Raft-based fault tolerance, and multi-region ACID transactions.



- **[TiDB (PingCAP)](https://github.com)**  

  Open-source distributed MySQL-compatible Hybrid Transactional and Analytical Processing (HTAP) database featuring separated compute (`TiDB`), storage (`TiKV`), and columnar (`TiFlash`) tiers.



- **[Coolify](https://github.com)** & **[Dokku](https://github.com)**  

  Self-hosted PaaS platforms offering one-click managed database provisioning, automated S3 backups, TLS encryption, and volume management for PostgreSQL, MySQL, MariaDB, MongoDB, and Valkey.



- **[Percona Operators (MongoDB, MySQL/XtraDB & PostgreSQL)](https://github.com)**  

  Enterprise-grade open-source Kubernetes operators automating automated backups, point-in-time recovery, PMM monitoring, and zero-downtime upgrades.



- **[pgBackRest](https://github.com)** & **[Barman](https://github.com)**  

  Reliable, high-performance PostgreSQL backup and disaster-recovery managers supporting parallel S3/GCS/Azure streaming, incremental/differential backups, and PITR.



- **[PgBouncer](https://github.com)** & **[PgCat (Instacart)](https://github.com)**  

  Lightweight, high-throughput PostgreSQL connection poolers supporting transaction pooling, read-replica load balancing, and sharding for serverless and high-concurrency workloads.



- **[Appwrite](https://github.com)** & **[PocketBase](https://github.com)**  

  Self-hosted Backend-as-a-Service platforms combining managed document/SQL databases, real-time APIs, authentication, and web admin consoles out of the box.



- **[MinIO](https://github.com)**  

  High-performance Kubernetes-native S3-compatible object storage serving as the durable backup, WAL archive, and tiered cold-storage target for self-hosted DBaaS clusters.



### Additional Strong Open-Source Options



- **[Prometheus Postgres Exporter](https://github.com)** + **[Grafana](https://github.com)** for full-stack DBaaS replication lag, lock contention, cache hit ratio, and IOPS dashboards.

- **[Teleport](https://github.com)** and **[OpenBao](https://github.com)** for zero-trust database access, short-lived certificates, and dynamic database credential rotation.

- **[CloudBeaver](https://github.com)** and **[pgAdmin 4](https://github.com)** for browser-based SQL consoles embedded inside internal DBaaS portals.

- **[Strimzi](https://github.com)** and **[Valkey Operator](https://github.com)** for extending internal DBaaS platforms with managed Apache Kafka streaming and Valkey caching.

- Many community **Crossplane Database Compositions** allowing developers to self-service provision cloud RDS or Kubernetes database clusters via `kubectl apply`.
