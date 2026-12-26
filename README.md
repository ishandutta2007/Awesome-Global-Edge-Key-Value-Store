# Awesome-Global-Edge-Key-Value-Store

## Top Global Edge Key-Value Store Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Sub-Millisecond Edge Reads, Multi-Region Replication, Serverless HTTP/RESP Access & Distributed In-Memory/Persistent KV Engines*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Edge Key-Value Stores**. These datastores replicate key-value pairs across globally distributed points of presence (PoPs) and cloud regions, offering sub-millisecond read latency near end users, serverless HTTP/REST APIs, CRDT/Raft conflict resolution, and ultra-high-throughput caching or persistent state storage.



**Examples** include Cloudflare Workers KV, Upstash Redis, Redis Enterprise, DynamoDB, Fauna, Momento, Deno KV, Vercel KV, Dragonfly, and KeyDB (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted multi-threaded KV engines, Raft/gossip-based distributed stores, embedded LSM-tree engines, and edge-ready Redis/HTTP proxies — ideal for edge developers, distributed systems architects, and platform engineers building low-latency global state infrastructure without vendor lock-in.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Cloudflare Workers KV](https://cloudflare.com)** | Globally distributed, low-latency key-value data store cached across Cloudflare's 300+ edge locations for high-read-volume serverless applications. | **$5/month** (Workers Paid plan; includes 10M reads/mo, then $0.50/M reads) | **Free Forever:** 100,000 reads/day, 1,000 writes/day, 1,000 deletes/day, 1,000 list requests/day, 1 GB storage |
| **[Upstash Redis](https://upstash.com)** | Serverless, globally replicated Redis-compatible key-value database featuring per-request pricing, durable storage, and edge-friendly REST APIs. | **$0.20 per 100K commands** + $0.25/GB-month (Pay-As-You-Go) or **$10/month** (Fixed 250 MB) | **Free Forever:** 1 database, 250 MB storage, 500,000 commands/month, 10 GB bandwidth/month |
| **[Redis Enterprise (Active-Active Geo-Distribution)](https://redis.io)** | Enterprise-grade managed in-memory platform utilizing CRDTs (Conflict-Free Replicated Data Types) for local sub-millisecond reads and writes across global regions. | **$5/month** (Essentials plan; Pro dedicated tier starts at $200/month) | **Free Forever:** 1 database, 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB bandwidth/month |
| **[Amazon DynamoDB (Global Tables)](https://amazon.com)** | Fully managed serverless key-value and document database offering active-active multi-region replication and single-digit millisecond performance at any scale. | **$0.25/GB-month** (Standard storage) + $0.125/M read units & $0.625/M write units (On-Demand) | **Free Forever (Always-Free):** 25 GB storage, 25 WCU, 25 RCU, 25 rWCUs (Global Tables), 2.5M Streams reads/month |
| **[Fauna](https://fauna.com)** | Globally distributed serverless database combining key-value lookup speed with document-relational flexibility and strict serializability across regions. | **Defunct** (Hosted cloud service shut down May 30, 2025) | **Defunct** (Previously 5 databases, 1–5 GB storage, 100K TROs, 50K TWOs/month) |
| **[Momento Cache](https://gomomento.com)** | True serverless, zero-configuration in-memory edge cache providing predictable sub-millisecond latency and instant global elastic scaling via gRPC and HTTP APIs. | **$0.05/GB** data transfer (after 200 GB/month included) | **Free Forever:** 50 GB data transfer/month, 100 MB hot storage/region, 100 ops/sec/region, 3 namespaces/region |
| **[Deno KV (Deno Deploy)](https://deno.com)** | Globally distributed key-value database built directly into the Deno runtime with ACID transactions, secondary indexes, and automatic multi-region replication. | **$20/month** (Deno Deploy Pro; includes 5 GiB KV storage & 5M requests/mo) | **Free Forever:** 1 GiB KV storage, 1,000,000 read units/month, 500,000 write units/month |
| **[Vercel KV](https://vercel.com)** | Serverless, durable Redis-compatible edge key-value store tightly integrated with Vercel Edge Functions and Next.js (powered by Upstash Redis via Vercel Marketplace). | **$0.20 per 100K commands** + $0.25/GB-month (via Upstash Marketplace) or **$20/month** (Vercel Pro) | **Free Forever:** 256 MB storage, ~3,000–10,000 commands/day (~500,000 commands/month) |
| **[Dragonfly Cloud](https://dragonflydb.io)** | Managed cloud service for Dragonfly delivering multi-threaded, vertically and horizontally scalable Redis-compatible in-memory performance across regions. | **$36/month** (Flex Tier baseline; provisioned memory from $5.60–$8.00/GB-month) | **Free Trial:** $25 in trial credits (no credit card required; expires upon credit exhaustion) |
| **[KeyDB Enterprise / Managed](https://keydb.dev)** | High-performance multi-threaded fork of Redis offering active-active multi-master replication and flash storage tiering for global edge deployments. | **$11–$16/month** (Third-party managed hosting e.g., Elestio 2 vCPU / 4 GB RAM; no first-party SaaS) | **Free Trial (Third-Party e.g., Elestio):** $20 trial credit valid for 3 days on entry-level VM (2 vCPU / 4 GB RAM) |



## Open-Source GitHub Projects



- **[Valkey](https://github.com)**  

  Linux Foundation-backed, BSD-licensed open-source high-performance key-value datastore forked from Redis with multi-threaded I/O and cluster replication.



- **[Dragonfly](https://github.com)**  

  Modern, multi-threaded in-memory datastore fully compatible with Redis and Memcached APIs, utilizing shared-nothing architecture and Dash hash tables for massive throughput.



- **[KeyDB (Snapchat)](https://github.com)**  

  High-performance open-source drop-in replacement for Redis featuring true multithreading, active-active multi-master replication, and MVCC snapshots.



- **[Garnet (Microsoft Research)](https://github.com)**  

  Remote cache-store from Microsoft Research offering ultra-low tail latency, high throughput, RESP protocol compatibility, and tiered memory/SSD storage.



- **[Kvrocks (Apache)](https://github.com)**  

  Distributed key-value NoSQL database compatible with the Redis protocol that uses RocksDB as its storage engine to scale beyond RAM limits with cross-datacenter replication.



- **[Pika (OpenAtom)](https://github.com)**  

  Large-capacity, Redis-compatible persistent key-value store backed by RocksDB supporting master-slave replication and multi-terabyte datasets.



- **[etcd](https://github.com)**  

  CNCF graduated distributed, reliable key-value store powered by Raft consensus for strongly consistent configuration, service discovery, and metadata across regions.



- **[TiKV](https://github.com)**  

  CNCF graduated distributed transactional key-value database built in Rust on RocksDB and Raft, engineered for horizontal scalability and geo-replicated storage.



- **[FoundationDB](https://github.com)**  

  Open-source, distributed, multi-region transactional key-value store designed for strict ACID guarantees, fault tolerance, and deterministic simulation testing.



- **[Consul (HashiCorp)](https://github.com)**  

  Distributed service networking and hierarchical key-value store supporting multi-datacenter WAN federation and real-time configuration watches.



- **[BadgerDB (Dgraph)](https://github.com)**  

  Fast, embeddable LSM-tree key-value database written in pure Go, optimized for SSDs and widely used as the storage engine for custom edge KV services.



- **[RocksDB (Meta)](https://github.com)**  

  High-performance embeddable persistent key-value storage engine in C++ optimized for fast flash/NVMe storage and high-concurrency edge workloads.



- **[redb & sled](https://github.com)**  

  Pure-Rust, ACID-compliant embedded key-value stores ideal for building lightweight, memory-safe edge compute workers and local state caches.



- **[LMDB (Lightning Memory-Mapped Database)](https://github.com)**  

  Ultra-fast, zero-copy memory-mapped B+tree embedded key-value store delivering nanosecond read latencies for edge nodes and read-heavy workloads.



- **[Denokv (Open-Source Self-Hosted Engine)](https://github.com)**  

  Open-source implementation of Deno KV backed by SQLite (single-node) or FoundationDB (distributed multi-region) with an HTTP KV Connect protocol.



- **[Upstash SRH (Serverless Redis HTTP)](https://github.com)**  

  Open-source HTTP-to-Redis proxy enabling edge runtimes (Cloudflare Workers, Vercel Edge, Deno) to query self-hosted Valkey/Redis/Dragonfly instances over HTTP.



- **[Miniredis / Redka](https://github.com)**  

  Lightweight open-source Redis-compatible key-value database built on top of SQLite, combining Redis data structures with ACID persistence and SQL querying.



- **[Olric](https://github.com)**  

  Distributed, embeddable in-memory key-value store and cache written in Go using a gossip protocol and consistent hashing across cluster nodes.



- **[Groupcache](https://github.com)**  

  Distributed caching and cache-filling library in Go designed as a decentralized, peer-to-peer replacement for memcached pools at the edge.



- **[Corrosion (Fly.io)](https://github.com)**  

  Open-source CRDT-based distributed state and key-value replication service built in Rust using SWIM gossip to synchronize state across globally distributed edge machines.



### Additional Strong Open-Source Options



- **[Memcached](https://github.com)** for ultra-lightweight, multi-threaded distributed in-memory key-value caching.

- **[NATS JetStream KV](https://github.com)** for globally federated, geo-distributed key-value buckets built directly into the NATS messaging mesh.

- **[Aerospike Community Edition](https://github.com)** for flash-optimized, low-latency distributed key-value storage with cross-datacenter replication.

- **[Riak KV](https://github.com)** for Dynamo-inspired, masterless, high-availability key-value storage resilient to network partitions.

- Many community **Cloudflare Workers KV local simulators (`miniflare`)** and **RESP-to-HTTP edge gateways** for local testing and multi-cloud deployment.



**Frameworks for building custom systems**: Combine **Valkey** or **Dragonfly** (ultra-fast in-memory KV) with **TiKV** or **Denokv + FoundationDB** (strongly consistent distributed persistence), **Upstash SRH** (edge HTTP access), and **NATS JetStream KV** or **Corrosion** for globally synchronized edge state.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Global edge key-value stores involve CAP theorem trade-offs between strong consistency and eventual consistency; verify conflict-resolution behavior (last-write-wins vs. CRDTs vs. Raft) for transactional data.
