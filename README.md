# Awesome-Cloud-In-Memory-Database

# Top Cloud In-Memory Database Tools Ecosystem

<p align="center">
  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <img src="https://shields.io" alt="Stars"/>
  <img src="https://shields.io" alt="Forks"/>
  <img src="https://shields.io" alt="Issues"/>
  <img src="https://shields.io" alt="License"/>
  <img src="https://shields.io" alt="PRs Welcome"/>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
</p>

---

# 🚀 Awesome Cloud In-Memory Database

> 🌟 A curated directory of leading Cloud In-Memory Databases, Ultra-Low-Latency Key-Value & Distributed Caches, Memory-First HTAP Engines, and open-source Redis-compatible stores (`Valkey`, `Dragonfly`, `KeyDB`, `Garnet`, `Kvrocks`, `Redict`), distributed compute grids (`Apache Ignite`, `Hazelcast`), and in-memory SQL/graph engines (`Memgraph`, `VoltDB`, `DuckDB`) repositories.

---

## 📌 Overview

Modern real-time applications—spanning AI inference caching, high-frequency trading, gaming leaderboards, session stores, feature stores, and enterprise HTAP analytics—demand **sub-millisecond p99 read/write latencies** and millions of operations per second. **Cloud In-Memory Databases** store primary datasets directly in DRAM/NVMe-tiered memory with append-only/snapshot durability (`AOF`, `RDB`, `Raft`), multi-threaded shared-nothing architectures, and native vector search.

This repository tracks the modern Cloud In-Memory Database landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Managed cloud in-memory caches, Redis/Valkey-compatible clouds, memory-first multi-model databases, and enterprise in-memory HTAP engines (e.g., Azure Cache for Redis / Managed Redis, Amazon ElastiCache, SAP HANA Cloud, MongoDB Atlas, Redis Cloud, Couchbase Capella, SingleStore Helios, Aerospike Cloud, Upstash, Dragonfly Cloud).
- 🛠️ **Open-Source GitHub Projects**: High-throughput Redis/RESP-compatible engines (`Valkey`, `Dragonfly`, `KeyDB`, `Garnet`, `Kvrocks`, `Redict`, `Redis`), classic distributed memory caches (`Memcached`, `Hazelcast`, `Apache Ignite`, `Apache Geode`), in-memory graph & SQL engines (`Memgraph`, `DuckDB`, `Tarantool`), and multi-tier caching libraries (`Caffeine`, `Ristretto`, `BigCache`).

---

## 📑 Table of Contents

- [💡 Core Cloud In-Memory Database Concepts](#-core-cloud-in-memory-database-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud In-Memory Database Concepts

| Concept / Mechanism | Full Form / Standard | Primary Focus |
|:---|:---|:---|
| **Shared-Nothing Multi-Threading & RESP** | Thread-per-Core Architecture + Redis Serialization Protocol (`RESP2/RESP3`) | ⚡ Eliminating single-threaded event-loop bottlenecks on modern multi-core CPUs while preserving 100% drop-in client SDK compatibility. |
| **DRAM + NVMe Tiered Memory & Persistence** | Hybrid Memory Architecture + `AOF` / `RDB` / `Raft` Consensus | 💾 Scaling datasets beyond raw RAM limits using flash/NVMe tiering while guaranteeing crash durability and zero-RPO replication. |
| **In-Memory HTAP & AI Semantic Caching** | Hybrid Transactional/Analytical Processing + HNSW Vector Indexing | 🧠 Running real-time SQL analytics, graph traversals, and LLM prompt/semantic vector lookups directly in memory at sub-millisecond speed. |

---

## 📊 Sector Overview & Market Dynamics

> The global In-Memory Database and Distributed Cache market exceeds **$11.5 billion+** in 2026 and is projected to surpass **$26 billion by 2033** (**12.4%+ CAGR**), catalyzed by AI semantic caching, real-time personalization, and the Linux Foundation's **Valkey** ecosystem shift. Hyperscale and enterprise leaders (**SAP HANA Cloud**, **Amazon ElastiCache**, **Azure Managed Redis**, **Redis Cloud**, **MongoDB Atlas**, **Couchbase Capella**, **SingleStore**, **Aerospike**) alongside serverless/modern clouds (**Upstash**, **Dragonfly Cloud**) anchor commercial adoption, while open-source engines (**Valkey**, **Dragonfly**, **Microsoft Garnet**, **Memcached**, **Apache Ignite**, **Kvrocks**) give engineers sovereign, high-throughput memory infrastructure.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud In-Memory Databases, Managed Caches, and Memory-First HTAP Platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Data Models & Protocols | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Azure Managed Redis / Cache for Redis](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Fully managed enterprise Redis & Redis Stack service on Azure with active geo-replication, Private Link, and Entra ID auth. | Key-Value, JSON, Vector Search, TimeSeries, Streams, Pub/Sub (RESP) | **Hourly instance-based** (Basic C0 from **~$16/month**; Balanced/Memory-Optimized tiers) | **No permanent free tier**; **$200 in free Azure credits** for new accounts (30 days) |
| **[Amazon ElastiCache](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Serverless and node-based managed in-memory caching supporting **Valkey**, **Redis OSS**, and **Memcached** with microsecond latency. | Valkey, Redis (RESP2/RESP3), Memcached; Multi-AZ, Global Datastore, KMS encryption | **Pay-as-you-go** (Serverless from **$0.06/GB-hr** + ECPUs; `cache.t4g.micro` from **~$11.50/mo**) | **Permanent Free Tier**: **750 hours/month** of `cache.t3.micro`/`t4g.micro` + 15 GB storage (12 months) |
| **[SAP HANA Cloud](https://sap.com)** | **~$250B+ Market Cap** (NYSE: SAP) | 🏢 Enterprise multi-model in-memory columnar database powering real-time HTAP analytics, spatial, graph, and Vector Engine workloads. | In-Memory Columnar SQL, Vector, Graph, Spatial, Document Store, Multi-tier storage | **Capacity Unit-based** (Starts around **~$300–$600+/month** metered by vCPU, memory & storage) | **Permanent Free Tier**: **SAP BTP Free Tier** includes a free SAP HANA Cloud instance (30 GB RAM) + **30-day trial** |
| **[MongoDB Atlas (Memory-Optimized & Search)](https://mongodb.com)** | **~$20B+ Public Market Cap** (NASDAQ: MDB) | 🍃 Multi-cloud developer data platform with WiredTiger in-memory cache engine, dedicated Low-CPU/High-RAM clusters, and Vector Search. | Document (BSON), In-Memory Working Set, Vector Search, Time Series, Stream Processing | **Usage-based** (Flex from **~$8–$30/mo**; Dedicated M10+ from **~$0.08/hr**; High-RAM tiers quoted) | **Permanent Free Tier**: **M0 Shared Cluster** (512 MB storage) free forever across AWS, GCP & Azure |
| **[Redis Cloud (Redis Ltd.)](https://redis.io)** | **$2B+ Valuation** ($347M+ raised, private unicorn) | 🔴 Fully managed enterprise Redis Enterprise cloud featuring Active-Active CRDT geo-distribution, Auto-Tiering (RAM+Flash), and Vector Search. | Key-Value, JSON, Vector Database, Probabilistic, Streams, Pub/Sub (RESP3) | **Usage-based** (Essentials from **$5/month**; Pro Active-Active & Auto-Tiering from **~$0.24/hr**) | **Permanent Free Tier**: **30 MB** managed Redis Cloud database with Vector/JSON modules free forever |
| **[Couchbase Capella](https://couchbase.com)** | **~$1B+ Public Market Cap** (NASDAQ: BASE) | 🛋️ Memory-first distributed NoSQL & JSON database cloud delivering sub-millisecond key-value caching alongside SQL++ queries and Vector Search. | Memory-first Key-Value, JSON Document, SQL++, Full-Text & Vector Search, Mobile Sync | **Pay-as-you-go** (Basic/Developer Pro from **~$0.22–$0.36/node-hr**; Enterprise custom-quoted) | **Permanent Free Tier**: Free forever developer cluster + **30-day free trial** with **$100 in credits** |
| **[SingleStore Helios](https://singlestore.com)** | **$1.3B+ Valuation** ($460M+ raised, private unicorn) | ⚡ Distributed, cloud-native in-memory rowstore + disk-backed columnstore HTAP database built for real-time SQL, JSON, and AI vector apps. | ANSI SQL, In-Memory Rowstore, Columnstore, Vector Search, Full-Text, Kafka pipelines | **Compute-based** (Standard from **~$0.75–$1.20/hr** per unit; Enterprise & BYOC custom-quoted) | **Permanent Free Tier**: **Free Shared Tier** (up to 1 GB storage + compute quota) + **$600 in free trial credits** |
