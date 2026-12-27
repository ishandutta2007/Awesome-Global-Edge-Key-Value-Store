<p align="center">
  <img src="assets/banner.svg" alt="Awesome Global Edge Key-Value Store Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Global Edge Key-Value Store

> **Curated Directory of Global Edge Key-Value Databases, Serverless KV Stores, and Distributed Open-Source KV Engines**  
> *Focused on Sub-Millisecond Edge Reads, Multi-Region Replication, Serverless HTTP/RESP Access, CRDT/Raft Consensus, and Distributed In-Memory & Persistent KV Storage.*

**Last updated: December 2026**

This repository tracks the top **SaaS platforms** and **open-source GitHub projects** for **Global Edge Key-Value Stores**. Modern edge applications require datastores that replicate key-value pairs across globally distributed Points of Presence (PoPs) and cloud regions—delivering sub-millisecond read latency near end users, serverless HTTP/REST APIs, CRDT/Raft conflict resolution, and ultra-high-throughput caching or persistent state storage.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Market Size:** The global key-value stores market was valued at approximately **$2.79 billion in 2025** and is projected to grow at an **11.2% CAGR** through 2034, driven by edge computing, real-time caching, serverless architectures, and AI agent state management.
- **Market Structure:** The sector is **moderately concentrated**—hyperscalers (AWS, Cloudflare, Google, Microsoft) and a handful of well-funded DBaaS vendors (Redis, Vercel) capture the majority of commercial revenue, while the underlying developer ecosystem remains technically diverse with strong open-source alternatives (Valkey, Dragonfly, TiKV, etcd).

---

## ☁️ SaaS / Hosted Platforms

*(Sorted descending by company size — revenue / valuation)*

| Platform | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon DynamoDB (Global Tables)](https://amazon.com)** | Fully managed serverless key-value and document database offering active-active multi-region replication and single-digit millisecond performance at any scale. | **~$2.3T+ Market Cap** (AWS ~$100B+ ARR) | **$0.25/GB-month** (Standard storage) + $0.125/M read units & $0.625/M write units (On-Demand) | **Free Forever (Always-Free):** 25 GB storage, 25 WCU, 25 RCU, 25 rWCUs (Global Tables), 2.5M Streams reads/month |
| **[Cloudflare Workers KV](https://cloudflare.com)** | Globally distributed, low-latency key-value data store cached across Cloudflare's 300+ edge locations for high-read-volume serverless applications. | **~$139B–$142B Market Cap** (~$2.17B FY25 Revenue) | **$5/month** (Workers Paid plan; includes 10M reads/mo, then $0.50/M reads) | **Free Forever:** 100,000 reads/day, 1,000 writes/day, 1,000 deletes/day, 1,000 list requests/day, 1 GB storage |
| **[Vercel KV](https://vercel.com)** | Serverless, durable Redis-compatible edge key-value store tightly integrated with Vercel Edge Functions and Next.js (powered by Upstash Redis via Vercel Marketplace). | **~$9.3B Valuation** (~$500M–$700M ARR) | **$0.20 per 100K commands** + $0.25/GB-month (via Upstash Marketplace) or **$20/month** (Vercel Pro) | **Free Forever:** 256 MB storage, ~3,000–10,000 commands/day (~500,000 commands/month) |
| **[Redis Enterprise (Active-Active Geo-Distribution)](https://redis.io)** | Enterprise-grade managed in-memory platform utilizing CRDTs (Conflict-Free Replicated Data Types) for local sub-millisecond reads and writes across global regions. | **~$2B+ Valuation** (~$100M+ ARR) | **$5/month** (Essentials plan; Pro dedicated tier starts at $200/month) | **Free Forever:** 1 database, 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB bandwidth/month |
| **[Momento Cache](https://gomomento.com)** | True serverless, zero-configuration in-memory edge cache providing predictable sub-millisecond latency and instant global elastic scaling via gRPC and HTTP APIs. | **~$30M+ Funding** (Series A) | **$0.05/GB** data transfer (after 200 GB/month included) | **Free Forever:** 50 GB data transfer/month, 100 MB hot storage/region, 100 ops/sec/region, 3 namespaces/region |
| **[Deno KV (Deno Deploy)](https://deno.com)** | Globally distributed key-value database built directly into the Deno runtime with ACID transactions, secondary indexes, and automatic multi-region replication. | **~$10M–$17M Valuation** (~$9M+ Est. Revenue, ~$26M Raised) | **$20/month** (Deno Deploy Pro; includes 5 GiB KV storage & 5M requests/mo) | **Free Forever:** 1 GiB KV storage, 1,000,000 read units/month, 500,000 write units/month |
| **[Dragonfly Cloud](https://dragonflydb.io)** | Managed cloud service for Dragonfly delivering multi-threaded, vertically and horizontally scalable Redis-compatible in-memory performance across regions. | **~$10M–$15M+ Valuation** (~$3.5M Est. ARR, ~$21M Raised) | **$36/month** (Flex Tier baseline; provisioned memory from $5.60–$8.00/GB-month) | **Free Trial:** $25 in trial credits (no credit card required; expires upon credit exhaustion) |
| **[Upstash Redis](https://upstash.com)** | Serverless, globally replicated Redis-compatible key-value database featuring per-request pricing, durable storage, and edge-friendly REST APIs. | **~$3M+ Est. ARR** (~$12M Raised) | **$0.20 per 100K commands** + $0.25/GB-month (Pay-As-You-Go) or **$10/month** (Fixed 250 MB) | **Free Forever:** 1 database, 250 MB storage, 500,000 commands/month, 10 GB bandwidth/month |
| **[KeyDB Enterprise / Managed](https://keydb.dev)** | High-performance multi-threaded fork of Redis offering active-active multi-master replication and flash storage tiering for global edge deployments. | **Open-Source / 3rd-Party Hosted** (e.g., Elestio) | **$11–$16/month** (Third-party managed hosting e.g., Elestio 2 vCPU / 4 GB RAM; no first-party SaaS) | **Free Trial (Third-Party e.g., Elestio):** $20 trial credit valid for 3 days on entry-level VM (2 vCPU / 4 GB RAM) |
| **[Fauna](https://fauna.com)** | Globally distributed serverless database combining key-value lookup speed with document-relational flexibility and strict serializability across regions. | **Defunct** (Shut down May 30, 2025) | **Defunct** (Hosted cloud service sunsetted May 30, 2025) | **Defunct** (Previously 5 databases, 1–5 GB storage, 100K TROs, 50K TWOs/month) |

---

## 🛠️ Open-Source GitHub Projects

*(Sorted descending by GitHub Stars_Count)*

- **[etcd](https://github.com/etcd-io/etcd)** [![GitHub_Stars](https://img.shields.io/github/stars/etcd-io/etcd?style=social&color=white)](https://github.com/etcd-io/etcd/stargazers)  
  CNCF graduated distributed, reliable key-value store powered by Raft consensus for strongly consistent configuration, service discovery, and metadata across regions.

- **[RocksDB (Meta)](https://github.com/facebook/rocksdb)** [![GitHub_Stars](https://img.shields.io/github/stars/facebook/rocksdb?style=social&color=white)](https://github.com/facebook/rocksdb/stargazers)  
  High-performance embeddable persistent key-value storage engine in C++ optimized for fast flash/NVMe storage and high-concurrency edge workloads.

- **[Consul (HashiCorp)](https://github.com/hashicorp/consul)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/consul?style=social&color=white)](https://github.com/hashicorp/consul/stargazers)  
  Distributed service networking and hierarchical key-value store supporting multi-datacenter WAN federation and real-time configuration watches.

- **[Dragonfly](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  Modern, multi-threaded in-memory datastore fully compatible with Redis and Memcached APIs, utilizing shared-nothing architecture and Dash hash tables for massive throughput.

- **[Valkey](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Linux Foundation-backed, BSD-licensed open-source high-performance key-value datastore forked from Redis with multi-threaded I/O and cluster replication.

- **[NATS Server (JetStream KV)](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  Globally federated, geo-distributed key-value buckets built directly into the NATS messaging mesh for edge-to-cloud state synchronization.

- **[TiKV](https://github.com/tikv/tikv)** [![GitHub_Stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated distributed transactional key-value database built in Rust on RocksDB and Raft, engineered for horizontal scalability and geo-replicated storage.

- **[FoundationDB](https://github.com/apple/foundationdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Open-source, distributed, multi-region transactional key-value store designed for strict ACID guarantees, fault tolerance, and deterministic simulation testing.

- **[BadgerDB (Dgraph)](https://github.com/dgraph-io/badger)** [![GitHub_Stars](https://img.shields.io/github/stars/dgraph-io/badger?style=social&color=white)](https://github.com/dgraph-io/badger/stargazers)  
  Fast, embeddable LSM-tree key-value database written in pure Go, optimized for SSDs and widely used as the storage engine for custom edge KV services.

- **[Memcached](https://github.com/memcached/memcached)** [![GitHub_Stars](https://img.shields.io/github/stars/memcached/memcached?style=social&color=white)](https://github.com/memcached/memcached/stargazers)  
  Ultra-lightweight, multi-threaded distributed in-memory key-value caching system battle-tested at massive scale.

- **[Groupcache](https://github.com/golang/groupcache)** [![GitHub_Stars](https://img.shields.io/github/stars/golang/groupcache?style=social&color=white)](https://github.com/golang/groupcache/stargazers)  
  Distributed caching and cache-filling library in Go designed as a decentralized, peer-to-peer replacement for memcached pools at the edge.

- **[Garnet (Microsoft Research)](https://github.com/microsoft/garnet)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/garnet?style=social&color=white)](https://github.com/microsoft/garnet/stargazers)  
  Remote cache-store from Microsoft Research offering ultra-low tail latency, high throughput, RESP protocol compatibility, and tiered memory/SSD storage.

- **[KeyDB (Snapchat)](https://github.com/Snapchat/KeyDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Snapchat/KeyDB?style=social&color=white)](https://github.com/Snapchat/KeyDB/stargazers)  
  High-performance open-source drop-in replacement for Redis featuring true multithreading, active-active multi-master replication, and MVCC snapshots.

- **[sled](https://github.com/spacejam/sled)** [![GitHub_Stars](https://img.shields.io/github/stars/spacejam/sled?style=social&color=white)](https://github.com/spacejam/sled/stargazers)  
  Pure-Rust embedded key-value database offering lock-free operations and zero-copy reads for lightweight edge compute workers.

- **[Pika (OpenAtom)](https://github.com/OpenAtomFoundation/pika)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenAtomFoundation/pika?style=social&color=white)](https://github.com/OpenAtomFoundation/pika/stargazers)  
  Large-capacity, Redis-compatible persistent key-value store backed by RocksDB supporting master-slave replication and multi-terabyte datasets.

- **[Aerospike Community Edition](https://github.com/aerospike/aerospike-server)** [![GitHub_Stars](https://img.shields.io/github/stars/aerospike/aerospike-server?style=social&color=white)](https://github.com/aerospike/aerospike-server/stargazers)  
  Flash-optimized, low-latency distributed key-value storage engine with cross-datacenter replication.

- **[Kvrocks (Apache)](https://github.com/apache/kvrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kvrocks?style=social&color=white)](https://github.com/apache/kvrocks/stargazers)  
  Distributed key-value NoSQL database compatible with the Redis protocol that uses RocksDB as its storage engine to scale beyond RAM limits with cross-datacenter replication.

- **[redb](https://github.com/cberner/redb)** [![GitHub_Stars](https://img.shields.io/github/stars/cberner/redb?style=social&color=white)](https://github.com/cberner/redb/stargazers)  
  Pure-Rust, ACID-compliant embedded key-value store inspired by LMDB, ideal for memory-safe edge compute workers and local state caches.

- **[Redka](https://github.com/nalgeon/redka)** [![GitHub_Stars](https://img.shields.io/github/stars/nalgeon/redka?style=social&color=white)](https://github.com/nalgeon/redka/stargazers)  
  Lightweight open-source Redis-compatible key-value database built on top of SQLite, combining Redis data structures with ACID persistence and SQL querying.

- **[LMDB (Lightning Memory-Mapped Database)](https://github.com/LMDB/lmdb)** [![GitHub_Stars](https://img.shields.io/github/stars/LMDB/lmdb?style=social&color=white)](https://github.com/LMDB/lmdb/stargazers)  
  Ultra-fast, zero-copy memory-mapped B+tree embedded key-value store delivering nanosecond read latencies for edge nodes and read-heavy workloads.

- **[Olric](https://github.com/olric-data/olric)** [![GitHub_Stars](https://img.shields.io/github/stars/olric-data/olric?style=social&color=white)](https://github.com/olric-data/olric/stargazers)  
  Distributed, embeddable in-memory key-value store and cache written in Go using a gossip protocol and consistent hashing across cluster nodes.

- **[Corrosion (Fly.io)](https://github.com/superfly/corrosion)** [![GitHub_Stars](https://img.shields.io/github/stars/superfly/corrosion?style=social&color=white)](https://github.com/superfly/corrosion/stargazers)  
  Open-source CRDT-based distributed state and key-value replication service built in Rust using SWIM gossip to synchronize state across globally distributed edge machines.

- **[Riak KV](https://github.com/basho/riak_kv)** [![GitHub_Stars](https://img.shields.io/github/stars/basho/riak_kv?style=social&color=white)](https://github.com/basho/riak_kv/stargazers)  
  Dynamo-inspired, masterless, high-availability key-value storage resilient to network partitions.

- **[Denokv (Open-Source Self-Hosted Engine)](https://github.com/denoland/denokv)** [![GitHub_Stars](https://img.shields.io/github/stars/denoland/denokv?style=social&color=white)](https://github.com/denoland/denokv/stargazers)  
  Open-source implementation of Deno KV backed by SQLite (single-node) or FoundationDB (distributed multi-region) with an HTTP KV Connect protocol.

- **[Upstash SRH (Serverless Redis HTTP)](https://github.com/upstash/serverless-redis-http)** [![GitHub_Stars](https://img.shields.io/github/stars/upstash/serverless-redis-http?style=social&color=white)](https://github.com/upstash/serverless-redis-http/stargazers)  
  Open-source HTTP-to-Redis proxy enabling edge runtimes (Cloudflare Workers, Vercel Edge, Deno) to query self-hosted Valkey/Redis/Dragonfly instances over HTTP.

> **💡 Architecture Tip:** Combine **Valkey** or **Dragonfly** (ultra-fast in-memory KV) with **TiKV** or **Denokv + FoundationDB** (strongly consistent distributed persistence), **Upstash SRH** (edge HTTP access), and **NATS JetStream KV** or **Corrosion** for globally synchronized edge state.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Global-Edge-Key-Value-Store&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Global-Edge-Key-Value-Store&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring this curated list! If you found it helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new entries
- 📢 **Sharing** it with your team and community
- ☕ **[Buying me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance.

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Global edge key-value stores involve CAP theorem trade-offs between strong consistency and eventual consistency; verify conflict-resolution behavior (last-write-wins vs. CRDTs vs. Raft) for transactional data.
