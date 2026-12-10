<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cloud In-Memory Database Banner" width="100%" />
</p>

# Awesome-Cloud-In-Memory-Database

## ⚡ Top Cloud In-Memory Database, Distributed Cache &amp; Redis/Valkey Tools Ecosystem



<p align="center">

  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>

  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>

  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-In-Memory-Database?style=flat-square" alt="Stars"/>

  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-In-Memory-Database?style=flat-square" alt="Forks"/>

  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-In-Memory-Database?style=flat-square" alt="Issues"/>

  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-In-Memory-Database?style=flat-square" alt="License"/>

  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>

  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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



> 📈 **Market Size &amp; Concentration:** The global **In-Memory Database and Distributed Cache** market exceeds **$11.5 billion+** in 2026 and is projected to surpass **$26 billion by 2033** (**12.4%+ CAGR**), catalyzed by AI semantic caching, real-time personalization, and the Linux Foundation's **Valkey** ecosystem shift. The sector is **moderately fragmented** rather than winner-take-all: hyperscale cloud providers (**Amazon ElastiCache**, **Azure Managed Redis**) and enterprise incumbents (**SAP HANA Cloud**) hold large shares, while specialized memory-first platforms (**Redis Cloud**, **MongoDB Atlas**, **Couchbase Capella**, **SingleStore**) and open-source/serverless challengers (**Valkey**, **Dragonfly**, **Microsoft Garnet**, **Apache Ignite**) compete aggressively on latency, cost-efficiency, and developer experience.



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

---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

> 🌟 All open-source in-memory databases, distributed caches, and caching libraries below are **sorted by GitHub stars (descending)**. Click any star badge to view its stargazers.

| Project | GitHub Stars | Focus &amp; Core Architecture | Language |
|:---|:---|:---|:---|
| **[Redis](https://github.com/redis/redis)** | [![GitHub stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers) | 🔴 Classic in-memory key-value data structure store, cache, message broker, and streaming engine (`RESP2/RESP3`). | C |
| **[DuckDB](https://github.com/duckdb/duckdb)** | [![GitHub stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers) | 🦆 High-performance in-process, memory-first analytical SQL OLAP database with vectorized execution. | C++ |
| **[Dragonfly](https://github.com/dragonflydb/dragonfly)** | [![GitHub stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers) | 🐉 Modern multi-threaded, shared-nothing Redis &amp; Memcached-compatible in-memory datastore built for vertical scaling. | C++ |
| **[Valkey](https://github.com/valkey-io/valkey)** | [![GitHub stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers) | 🛡️ Linux Foundation-backed open-source, high-performance key-value &amp; distributed cache (community fork of Redis). | C |
| **[Caffeine](https://github.com/ben-manes/caffeine)** | [![GitHub stars](https://img.shields.io/github/stars/ben-manes/caffeine?style=social&color=white)](https://github.com/ben-manes/caffeine/stargazers) | ☕ High-performance, near-optimal in-memory caching library for Java using Window TinyLfu eviction. | Java |
| **[Memcached](https://github.com/memcached/memcached)** | [![GitHub stars](https://img.shields.io/github/stars/memcached/memcached?style=social&color=white)](https://github.com/memcached/memcached/stargazers) | ⚡ Battle-tested, multi-threaded distributed memory object caching system for speeding up dynamic web apps. | C |
| **[KeyDB](https://github.com/EQ-Alpha/KeyDB)** | [![GitHub stars](https://img.shields.io/github/stars/EQ-Alpha/KeyDB?style=social&color=white)](https://github.com/EQ-Alpha/KeyDB/stargazers) | 🔑 High-performance, multi-threaded fork of Redis with active-active replication and FLASH storage support. | C++ |
| **[Microsoft Garnet](https://github.com/microsoft/garnet)** | [![GitHub stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers) | 💎 Remote cache-store from Microsoft Research with `RESP` compatibility, tiered storage, and Tsavorite engine. | C# |
| **[Hazelcast](https://github.com/hazelcast/hazelcast)** | [![GitHub stars](https://img.shields.io/github/stars/hazelcast/hazelcast?style=social&color=white)](https://github.com/hazelcast/hazelcast/stargazers) | ⚙️ Distributed in-memory data grid (IMDG) and real-time stream processing platform. | Java |
| **[Apache Ignite](https://github.com/apache/ignite)** | [![GitHub stars](https://img.shields.io/github/stars/apache/ignite?style=social&color=white)](https://github.com/apache/ignite/stargazers) | 🔥 Distributed memory-centric database and compute platform for ACID transactions and SQL at scale. | Java |
| **[Apache Kvrocks](https://github.com/apache/kvrocks)** | [![GitHub stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers) | 🪨 Distributed key-value NoSQL database using RocksDB for storage while maintaining Redis `RESP` compatibility. | C++ |
| **[Tarantool](https://github.com/tarantool/tarantool)** | [![GitHub stars](https://img.shields.io/github/stars/tarantool/tarantool?style=social&color=white)](https://github.com/tarantool/tarantool/stargazers) | 🕷️ In-memory computing platform combining a Lua application server with an ACID-compliant database. | C |
| **[Memgraph](https://github.com/memgraph/memgraph)** | [![GitHub stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers) | 🕸️ High-throughput, real-time in-memory graph database compatible with Neo4j Cypher and streaming pipelines. | C++ |
| **[Redict](https://github.com/redict/redict)** | [![GitHub stars](https://img.shields.io/github/stars/redict/redict?style=social&color=white)](https://github.com/redict/redict/stargazers) | 🔓 Copyleft (LGPL-3.0) distributed key-value store forked from Redis 7.2.4 for open-source sustainability. | C |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-In-Memory-Database&type=date&legnnd=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-In-Memory-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome-Cloud-In-Memory-Database**! 🙏 If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** it for your own reference
- 📢 **Sharing** it with your team and the community
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to:
- ➕ Add a new **Cloud In-Memory Database** or **Open-Source** engine.
- 💰 Update **pricing**, **free tier limits**, or **company valuation** figures.
- 🐛 Fix broken links or outdated benchmarks.

---

## ⚖️ Disclaimer

> Pricing, free tier limits, and company valuations/market caps are sourced from public documentation and financial disclosures and may change over time. Always verify current pricing on the respective vendor's official website.
