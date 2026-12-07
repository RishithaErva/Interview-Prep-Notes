[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [System Design and Cloud-DevOps - Complete Interview Notes.pdf](<System Design and Cloud-DevOps - Complete Interview Notes.pdf>)

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# System Design, Distributed Systems and Cloud/DevOps: Complete Interview Notes

*For SAP Labs, Oracle, Apple, Navi, FinBox, Typeface, Atlassian, Google and Microsoft. Freshers are usually tested on **(1) the thinking process, (2) the building blocks (caching, queues, databases, load balancers, consistency), and (3) a few classic designs**: chat/WhatsApp, URL shortener, rate limiter, key-value store, notification system, scheduler, Google-Docs-style editor. SAP and Oracle also probe **Docker, Kubernetes, AWS and Git** when they appear on your resume. Low-level (class-diagram) design is covered in the **OOP notes (Unit 13)**; database internals in the **DBMS notes (Units 7–9)**; protocols in the **Computer Networks notes**. The last units contain **PYQs with model answers** and **extra expected questions**.*

**How to use:** for each design problem, **draw it on paper yourself** and talk through it aloud for 30–45 minutes before reading the solution.

### Table of Contents

1. The system-design interview framework and back-of-the-envelope estimation
2. Core building blocks (scaling, load balancing, caching, databases, queues, rate limiting, reliability patterns, observability)
3. Distributed-systems fundamentals (consistency, consensus, ordering, IDs, failure handling)
4. Classic designs: URL shortener, rate limiter, key-value store, chat/WhatsApp, notifications, news feed, collaborative editor, data pipeline
5. Systems-flavoured design problems from your seniors: expiring map, scheduler, resource manager, cluster coordinator, ticket/interview system
6. Cloud and DevOps: Linux, Docker internals, Kubernetes, AWS, Git, CI/CD, SDLC, microservices
7. PYQs with model answers
8. More expected questions

## UNIT 1: The Framework and Back-of-the- Envelope Estimation

### 1.1 What the interviewer is testing

Not a perfect architecture, but whether you can **turn an ambiguous problem into a structured, justified design**, discuss **trade-offs**, and **go deep** where asked. Talk continuously; draw boxes and arrows; say "I'm choosing X over Y because...".

### 1.2 A 7-step framework (use it every time)

1. **Clarify requirements (5 min).**

    **Functional:** what must the system do? (post a message, shorten a URL, send a

    notification). Pick the **core 3–4 features**; explicitly leave others out.

    **Non-functional:** scale (users, QPS), **latency**, **availability** (99.9%?), **consistency**

    (strong vs eventual), durability, security, cost, read/write ratio.
2. **Estimate scale (3 min):** users, QPS, storage, bandwidth (Unit 1.3).
3. **API design (3 min):** the main endpoints/RPCs with parameters and responses.
4. **Data model (5 min):** entities, relationships, key access patterns, SQL vs NoSQL choice, partition key.
5. **High-level design (10 min):** boxes: clients → load balancer → services → cache → DB/queue/blob store; trace the main read and write flows.
6. **Deep dive (10 min):** the hardest parts: sharding, hot keys, consistency, fan-out, ID generation, failure handling.
7. **Bottlenecks, trade-offs, extensions:** single points of failure, monitoring, scaling 10×, security, cost, what you'd build next.

**Habits:** start simple (one server, one DB), then scale step by step; **justify every component** ("a cache because reads are 100:1"); name **trade-offs** (consistency vs availability, latency vs cost); never say "just use Kafka" without saying *why*.

### 1.3 Back-of-the-envelope estimation

**Numbers every engineer should know (approximate):**

| Operation | Latency |
|---|---|
| L1 cache reference | ~0.5 ns |
| Main memory (RAM) reference | ~100 ns |
| Compress 1 KB | ~3 µs |
| Read 1 MB sequentially from RAM | ~10–50 µs |
| SSD random read | ~100 µs |
| Round trip within the same data center | ~0.5 ms |
| Read 1 MB sequentially from SSD | ~0.1–1 ms |
| HDD seek | ~5–10 ms |
| Packet round trip US ↔ Europe | ~100–150 ms |

**Takeaways:** memory is ~1000× faster than SSD and ~100,000× faster than a disk seek; network hops cost; avoid cross-region calls on the hot path; **sequential I/O beats random I/O**.

**Powers of two:** 2¹⁰ ≈ 1 thousand (KB), 2²⁰ ≈ 1 million (MB), 2³⁰ ≈ 1 billion (GB), 2⁴⁰ ≈ 1 trillion (TB). **1 day = 86,400 s ≈ 10⁵ s.**

**Availability ("nines"):**

| Availability | Downtime per year | per month |
|---|---|---|
| 99% | 3.65 days | 7.3 h |
| 99.9% (three nines) | 8.76 h | 43.8 min |
| 99.99% | 52.6 min | 4.4 min |
| 99.999% | 5.3 min | 26 s |

Serial dependencies multiply (two 99.9% services in a chain = 99.8%); redundancy in parallel improves it.

**QPS math:** `QPS = (daily active users × requests per user per day) / 86,400`. **Peak ≈ 2–3× average.**

**Worked example: URL shortener.**

- 100 M new URLs per month → 100M / (30×86,400) ≈ **40 writes/s**; read:write = 100:1 → **4,000 reads/s** (peak ~10,000).
- Storage for 5 years: 100M × 12 × 5 = 6 billion URLs × ~500 bytes ≈ **3 TB**. Short key length: 62⁷ ≈ 3.5 trillion, so **7 characters** of base62 suffice.
- Bandwidth: 4,000 reads/s × 500 B ≈ 2 MB/s (tiny); cache the hot ~20% of URLs: 4,000 × 86,400 × 500 B × 20% ≈ 35 GB/day, fits in a few cache nodes.

**Worked example: chat (WhatsApp-like).** 500 M DAU × 40 messages/day = 20 B messages/day ≈ **230 K messages/s** average (peak ~700 K). 100 bytes per message → 2 TB/day of text. Persistent connections: 500 M users online × ~10% concurrent = 50 M connections → at ~100K connections per server → ~500+ gateway servers.

## UNIT 2: Core Building Blocks

### 2.1 Scaling basics

- **Vertical scaling (scale up):** bigger machine. Simple, but a hard ceiling and a single point of failure. **Horizontal scaling (scale out):** more machines behind a load balancer. Needs **stateless** services (no user state kept in server memory: keep sessions in Redis/DB or in tokens) so any server can handle any request.
- **Single point of failure (SPOF):** every component should be replicated (load balancers, caches, databases, queues).
- **Latency vs throughput:** latency = time per request; throughput = requests per second; improving one can hurt the other (batching).

```
 Clients --> DNS/CDN --> Load Balancer --> App servers (stateless, N copies)
                                              |        |          |
                                           Cache(Redis) DB primary  Message queue --> Workers
                                                         |  replicas      |
                                                    Object store (S3)
Search / Analytics
```

### 2.2 Load balancing

Distributes requests across servers (see **DBMS notes 9.7** and **CN notes 8.1**).

- **Algorithms:** round robin, weighted round robin, least connections, least response time, IP hash, consistent hashing.
- **L4** (TCP; fast, routes by IP/port) vs **L7** (HTTP; routes by URL/header/cookie; can terminate TLS, do auth, compression).
- **Health checks** remove dead servers; **sticky sessions** pin a client to a server (avoid by keeping services stateless).
- Make the LB itself redundant (active-passive with a floating IP, or DNS/anycast to several LBs). **Global load balancing:** GeoDNS or anycast routes users to the nearest region.
- **Reverse proxy** (Nginx, HAProxy, Envoy) and **API gateway** (routing, authentication, rate limiting, request aggregation).

### 2.3 Caching

**Why:** serve hot data from fast memory to cut latency and database load. **Where:** browser/client → **CDN** (static assets, even API responses) → **reverse proxy** → **application cache (Redis/Memcached)** → **database buffer pool**.

| Pattern | How it works | Notes |
|---|---|---|
| Cache-aside (lazy loading) | App checks the cache; on a miss reads the DB and populates the cache | Most common; cache only holds requested data; first request is slow; stale data possible |
| Read-through | The cache itself loads from the DB on a miss | Simpler app code |
| Write-through | Write to cache and DB synchronously | Consistent, higher write latency |
| Write-back (write-behind) | Write to the cache, flush to the DB asynchronously | Fast writes; risk of data loss if the cache crashes |
| Write-around | Write to the DB only; the cache fills on reads | Avoids polluting the cache with rarely read data |

- **Eviction policies:** LRU (default choice), LFU, FIFO, TTL-based, random. **TTL** bounds staleness.
- **Invalidation** is the hard part: on update, **delete** the cache key (preferred to updating) or use short TTLs; use versioned keys (`user:42:v7`).
- **Cache problems:**

    **Cache stampede / thundering herd:** a hot key expires and thousands of requests

    hit the DB. Fix: **request coalescing** (one request rebuilds, others wait), locks,

    **staggered TTL with jitter**, refresh-ahead.

    **Cache penetration:** requests for keys that never exist bypass the cache. Fix:

    cache the "not found" result, **Bloom filter** in front.

    **Hot key:** one key gets huge traffic. Fix: replicate the key across nodes/local in-

    process cache, add a suffix to spread it.

    **Cache avalanche:** many keys expire together. Fix: random TTL jitter.
- **Distributed cache scaling:** shard keys with **consistent hashing**; replicate for availability.
- **CDN:** edge servers cache static content close to users (images, JS, video segments); cuts latency and origin load; invalidate by versioned file names or purge APIs.

### 2.4 Databases: choosing and scaling (refer to DBMS notes Units 7– 9)

- **SQL (relational):** structured data, joins, ACID transactions: users, orders, payments. **NoSQL:** key-value (Redis, DynamoDB) for sessions/counters/caches, **document** (MongoDB) for flexible entities, **wide-column** (Cassandra) for massive write-heavy time series, **graph** (Neo4j) for relationships, **search** (Elasticsearch) for full-text, **object store** (S3) for blobs/media.
- **Read scaling: read replicas** (replication lag!), caching.
- **Write scaling: sharding** (partition by a key: user_id, hash or range; beware hot shards and cross-shard joins), batching, queues, LSM-tree databases.
- **Indexes** for access patterns; **denormalize** for read-heavy paths; **CQRS** (separate write and read models) when needs diverge; **event sourcing** (store events, derive state).
- **Never store large blobs in the DB:** keep files in an **object store** and the URL/metadata in the DB.
- **Polyglot persistence:** use the right store for each need.

### 2.5 Message queues and streaming (Kafka, RabbitMQ, SQS)

**Why queues: decouple** producers from consumers, **absorb traffic spikes** (buffer), enable **async processing** (send email, resize images), **retry** and scale consumers independently, provide **ordering/durability**.

- **Queue (point-to-point):** each message is consumed by **one** consumer (work distribution): SQS, RabbitMQ queues.
- **Pub/Sub:** each message goes to **all subscribers**.
- **Kafka (distributed log): topics** split into **partitions** (an ordered, append-only log on disk); **ordering is guaranteed only within a partition** (choose the partition key, e.g. `user_id`); **consumer groups**: each partition is consumed by one consumer in the group (parallelism = number of partitions); consumers track **offsets** (can replay); data is **replicated** across brokers (leader/followers); retention by time/size; very high throughput via sequential disk I/O and batching.
- **Delivery semantics: at-most-once** (may lose), **at-least-once** (may duplicate: the usual default), **exactly-once** (hard; achieved with **idempotent consumers** + transactional writes). **Design consumers to be idempotent** (dedupe by message id).
- **Dead-letter queue (DLQ)** for poison messages; **backpressure** and consumer lag monitoring; **outbox pattern** (write the event in the same DB transaction, then publish) to avoid dual-write inconsistency.

### 2.6 Rate limiting algorithms

Protects services from abuse/overload, enforces fair use. Return **HTTP 429** with `Retry-After`.

| Algorithm | Idea | Pros / cons |
|---|---|---|
| Fixed window counter | Count per window (e.g. per minute); reject above N | Simple, O(1); boundary burst (2N in a short span around the window edge) |
| Sliding window log | Store timestamps; drop those older than the window; count | Exact; memory O(requests) |
| Sliding window counter | Weighted combination of the current and previous window counts | Approximate, memory-efficient |
| Token bucket | Bucket of capacity B refilled at rate r; each request takes a token | Allows bursts; O(1) per user; most popular |
| Leaky bucket | Requests enter a queue drained at a constant rate | Smooth output; no bursts |

Distributed: keep counters in **Redis** (atomic `INCR` + `EXPIRE`, or a Lua script for token bucket) keyed by `user/IP/API key`; or per-node local limits with periodic sync. Different tiers (premium vs free) = different limits per key.

### 2.7 API design essentials

- **REST** resources and verbs (see CN notes 5.4); **gRPC** for internal low-latency calls; **GraphQL** when clients need flexible queries.
- **Pagination: offset/limit** (simple, slow and unstable for large offsets) vs **cursor/keyset** (`WHERE id > last_id LIMIT n`, stable and fast): prefer cursor for feeds.
- **Idempotency:** `PUT/DELETE` are idempotent; make `POST` safe to retry with an **idempotency key** header (store key → result) — essential for payments.
- **Versioning** (`/v1/`), **authentication** (sessions, JWT, OAuth 2.0), **authorization** (RBAC), input validation, consistent error format, **rate limiting**, **timeouts**.
- **Long-running operations:** return `202 Accepted` + a status URL, or use webhooks/WebSocket for notification.

### 2.8 Reliability patterns

- **Timeouts** on every remote call (no timeout = a stuck thread forever). **Retries with exponential backoff + jitter** (avoid retry storms); retry only **idempotent** operations or use idempotency keys.
- **Circuit breaker:** after repeated failures, "open" the circuit and fail fast for a cool-down period, then half-open to probe. **Bulkhead:** isolate resources (thread pools) per dependency so one failing dependency can't exhaust everything. **Graceful degradation/fallbacks:** serve stale cache or a reduced feature set. **Load shedding** under overload.
- **Redundancy:** multi-AZ and multi-region; **failover**; **health checks**; **replication**; backups and tested restores (RPO/RTO: recovery point/time objectives).
- **Heartbeats**, leader election, **gossip protocols** for membership.
- **Chaos testing** and game days to validate resilience.

### 2.9 Observability and SLOs

- **Logs** (structured, with request ids), **metrics** (RED: Rate, Errors, Duration; USE: Utilization, Saturation, Errors; p50/p95/p99 latency), **distributed tracing** (trace ids across services: Jaeger, OpenTelemetry). Tools: Prometheus + Grafana, ELK/Loki, Datadog.
- **SLI** (what you measure: e.g. % requests under 300 ms), **SLO** (target: 99.9% over 30 days), **SLA** (contract with penalties); **error budget** = 1 − SLO.
- **Alerting** on symptoms (user-visible errors, latency), not just causes; dashboards; runbooks.

### 2.10 Microservices vs monolith

|  | Monolith | Microservices |
|---|---|---|
| Deployment | One unit | Independent services |
| Scaling | Scale everything together | Scale hot services independently |
| Team autonomy | Low (shared codebase) | High |
| Complexity | Simple to start, debug, test | Distributed-system complexity: network failures, latency, data consistency, observability |
| Data | One shared DB | Database per service (consistency via events/sagas) |
| When | Early stage, small team | Large org, clear domain boundaries |

Supporting pieces: **API gateway**, **service discovery** (Consul, Kubernetes DNS), **config service**, **service mesh** (Istio/Envoy: mTLS, retries, traffic shaping), **sagas** for cross-service transactions (see DBMS 9.6). Start with a **modular monolith** and extract services when needed.

*(Document continues: Unit 3 Distributed-systems fundamentals onward.)*

## UNIT 3: Distributed-Systems Fundamentals

### 3.1 Why distributed systems are hard

**Fallacies to avoid assuming:** the network is reliable, latency is zero, bandwidth is infinite, the network is secure, topology doesn't change, there is one administrator, transport cost is zero, the network is homogeneous. In a distributed system **parts fail independently and partially**, messages are **lost, duplicated, delayed, reordered**, and **clocks disagree**, so you design for failure.

### 3.2 Consistency, availability and replication (recap of DBMS Unit 9)

- **CAP:** during a partition choose **CP** (reject some requests to stay consistent: payments, inventory, leader election) or **AP** (stay available, reconcile later: feeds, carts, likes). **PACELC:** else (no partition) trade **latency vs consistency**.
- **Models:** strong/linearizable, sequential, causal, **read-your-writes**, monotonic reads, **eventual**.
- **Replication:** leader–follower (sync, async, semi-sync), multi-leader, leaderless with **quorums** (N replicas, write to W, read from R, **R + W > N** for overlap; e.g. N = 3, W = 2, R = 2).
- **Consensus (Raft/Paxos):** agree on a leader/log despite failures; a majority (quorum) decides; tolerates f failures with 2f + 1 nodes; used by etcd, ZooKeeper, Consul, Kafka's KRaft.
- **Split brain:** two nodes both think they are the leader. Prevent with **quorum-based election** and **fencing tokens** (every write carries a monotonically increasing token; storage rejects stale leaders).

### 3.3 Time and ordering

- **Physical clocks drift** (NTP gives ms accuracy at best), so you can't order events across machines with timestamps alone.
- **Lamport logical clock:** each process keeps a counter; increment on every event; on receive set `counter = max(local, message) + 1`. If A → B (happens-before) then L(A) < L(B) (not the converse).
- **Vector clocks:** a vector of counters, one per node; detect **concurrent** (conflicting) updates vs causally ordered ones (Dynamo). **Last-write-wins (LWW)** is simple but can silently drop writes. **CRDTs** (conflict-free replicated data types: counters, sets, registers, text) merge automatically without coordination; **Operational Transformation (OT)** transforms concurrent operations (Google Docs).
- **Hybrid logical clocks (HLC)** and **TrueTime** (Spanner: bounded clock uncertainty) give practical ordering.

### 3.4 Unique ID generation

| Approach | Notes |
|---|---|
| UUID v4 | 128-bit random; no coordination; poor index locality (random inserts fragment B-trees); UUID v7 / ULID are time-ordered |
| DB auto-increment / ticket server | Simple but a bottleneck/SPOF; use ranges: each app server grabs a block of 1000 ids |
| Snowflake (Twitter) | 64-bit: 1 bit sign + 41 bits timestamp (ms, ~69 years) + 10 bits machine id + 12 bits sequence (4096 ids/ms/machine); roughly time-sortable, no coordination at runtime; needs unique machine ids and clock-skew handling |
| Hash of content | Deduplication (content-addressed storage, git) |

### 3.5 Idempotency, retries and delivery guarantees

Networks drop acknowledgements, so the sender can't know whether the receiver processed a request. **Retries create duplicates**, so make operations **idempotent**: unique **request/idempotency key** stored with the result (or upsert by a natural key), version checks (compare-and-set), dedup tables with TTL. **Exactly-once effect = at-least-once delivery + idempotent processing.**

### 3.6 Distributed locks and coordination

- A lock needs a **single authority**: use **ZooKeeper/etcd** (consensus-backed, ephemeral nodes/leases, watches) rather than hand-rolled schemes.
- **Redis lock:** `SET key token NX PX 30000` (set if not exists with expiry) + release only if the token matches (Lua script). **Pitfalls:** lock expiry while the holder is paused (GC) → two holders. Use **fencing tokens** so the resource rejects stale writers; Redlock is debated for correctness-critical uses.
- **Leader election, service discovery, configuration, barriers** are coordination services' jobs.

### 3.7 Failure detection and membership

**Heartbeats** with timeouts; **phi-accrual** detectors adapt to network conditions; **gossip protocols** spread membership/state (each node periodically exchanges state with random peers; O(log n) rounds to converge; used in Cassandra, Consul). Distinguish a **slow** node from a **dead** one: you can't, so use timeouts and tolerate false positives.

### 3.8 Handy data structures and algorithms for scale

- **Consistent hashing with virtual nodes** (DBMS 9.3): minimal data movement when nodes join/leave.
- **Bloom filter:** probabilistic set membership (no false negatives, tunable false positives) in a bit array with k hash functions; avoids disk lookups for absent keys (LSM stores, "cache penetration", crawlers).
- **HyperLogLog:** approximate distinct count in ~12 KB; **Count-Min Sketch:** approximate frequencies / heavy hitters.
- **Geohash / quadtree / S2:** map locations to prefixes for "nearby" queries (Uber, Yelp).
- **Merkle tree:** hash tree to find differing data ranges between replicas quickly (**anti-entropy**: Dynamo, Cassandra, git).
- **LSM-tree vs B-tree:** LSM (Cassandra, RocksDB, LevelDB): writes go to a **WAL + in-memory memtable**, flushed as immutable **SSTables**, merged by **compaction**; very fast writes, reads check memtable + several SSTables (use Bloom filters). B-tree (MySQL, PostgreSQL): in-place updates, faster point reads, more write amplification on random writes.
- **Skip lists, tries, inverted indexes** (search), **write-ahead log** (durability/replication), **snapshots**.

## UNIT 4: Classic System Designs

For each: **requirements → estimates → API → data model → design → deep dive → trade-offs.**

### 4.1 URL shortener (bit.ly)

**Functional:** `shorten(longUrl, [alias], [ttl]) → shortUrl`; `GET /{key}` redirects; optional analytics, expiry, custom alias. **Non-functional:** very high availability and low latency for redirects, read-heavy (100:1), short keys never collide, durable. **Estimates:** ~40 writes/s, ~4,000 reads/s, ~3 TB over 5 years, 7-char base62 keys (Unit 1.3).

```
Client --> LB --> App servers --> Cache (Redis: key -> longUrl)  --miss--> KV store / DB (key -> longUrl, userId, createdAt, expiresAt)
                       |
                       +--> Key generation service (ID ranges)      Async: click events -> Kafka -> analytics store
```

- **API:** `POST /v1/shorten {url, alias?, ttl?}` → `{shortUrl}`; `GET /{key}` → **HTTP 301/302 with `Location`** . **301** (permanent) is cached by browsers (less load, loses analytics); **302** (temporary) hits your server every time (analytics, ability to change/expire).
- **Key generation (the deep dive):**
    1. **Counter + base62:** a unique increasing id (from a distributed ID generator or **ranges handed out to each app server**, e.g. via ZooKeeper) encoded in base62 (`0-9a-zA-Z`). No collisions, predictable (add random shuffling/obfuscation if keys must be unguessable).
    2. **Hash the URL** (MD5/SHA-256), take 7 characters; **collision check** in the DB and retry with a salt; same URL maps to the same key (dedupe) unless aliases differ.
    3. **Pre-generated key pool (KGS):** a service pre-generates unique keys into a table; app servers take batches. Mark used keys atomically.
- **Storage:** a **key–value store** (DynamoDB/Cassandra) keyed by short key (**shard by hash(key)**); a relational table for users/ownership; **TTL index** for expiry.
- **Reads:** cache-aside with Redis (LRU); popular links dominate (80/20); **CDN** for very hot links; **replicas** for the DB.
- **Other:** rate limit creation per user/IP; **malware/abuse** detection; custom aliases need a uniqueness check (conditional write); delete/expire with a background cleaner; analytics via async events.
- **Bottlenecks:** key generator SPOF (replicate, ranges), hot keys (local caches), cache stampede on viral links.

### 4.2 Distributed rate limiter

**Requirements:** limit requests per user/IP/API key (e.g. 100/min), different limits per tier, **low added latency (<1–2 ms)**, work across many servers, accurate enough, **fail-open or fail-closed** policy decided explicitly, clear 429 responses.

```
Client --> API Gateway / middleware --> [Rate-limit check: Redis (token bucket per key)] --allowed--> Service
                                                        \--rejected--> 429 + Retry-After + X-RateLimit-* headers
Rules service (limits per tier/endpoint) --cached in the gateway
```

- **Where:** at the **API gateway/edge** (best), or as a library/sidecar in each service.
- **Algorithm: token bucket** (allows bursts) per key. State: `{tokens, lastRefillTime}`. On request: `tokens = min(B, tokens + (now - last) * rate)`; if `tokens >= 1` take one else reject. **Implement atomically in Redis** with a **Lua script** (read-modify-write in one step) or `INCR` + `EXPIRE` for fixed windows; sliding-window log with a **sorted set** (`ZADD`, `ZREMRANGEBYSCORE`, `ZCARD`).
- **Races:** two servers reading and writing the same counter non-atomically allow more than the limit → use atomic ops/Lua.
- **Scale:** shard Redis by key (consistent hashing); **local in-memory counters + periodic sync** to reduce Redis round-trips (approximate); multi-region: per-region limits, or a global budget split across regions.
- **Failure:** if Redis is down: **fail-open** (allow; protects availability) for general APIs, **fail-closed** for sensitive ones (login, payments).
- **Rules:** keyed by `(userId or IP, endpoint)`; premium vs free tiers = config. (Class-level LLD: OOP Unit 13.)

### 4.3 Distributed key-value store (Dynamo-style): the SAP/"sharded KV project" design

**Requirements:** `put(key, value)`, `get(key)`, `delete(key)`; huge data, high availability, low latency, tunable consistency, horizontal scaling, tolerates node failures.

```
         Client --> any node (coordinator)
                       |   consistent-hash ring (virtual nodes)
     +---------+--------+--------+---------+
     N1        N2       N3       N4        N5       each key stored on N=3 consecutive nodes (preference list)
[commit log + memtable + SSTables + Bloom filters on every node]
```

- **Partitioning: consistent hashing with virtual nodes** (DBMS 9.3): even load, minimal movement when nodes change; weight vnodes by machine capacity.
- **Replication:** each key is stored on the **next N distinct nodes** clockwise (the *preference list*), ideally in different racks/AZs.
- **Consistency: quorum** reads/writes with tunable **R, W, N**: `R + W > N` gives read-your-writes/strong-ish consistency; `W = 1` for fast, available writes (**AP**); `W = N` for strong durability.
- **Failures: sloppy quorum + hinted handoff** (if a replica is down, another node accepts the write with a hint and forwards it when the replica returns), **read repair** (when a read sees divergent replicas, write back the latest), **anti-entropy** with **Merkle trees** (background sync of replicas).
- **Conflicts:** concurrent writes to different replicas produce multiple versions: resolve with **vector clocks** (return siblings to the client to merge) or **LWW timestamps** (simple, may lose data).
- **Membership: gossip** for node lists and failure detection (no central master); or a **coordination service** (etcd/ZooKeeper) for CP designs.
- **Local storage engine: write-ahead (commit) log** for durability → **memtable** (sorted in-memory) → flushed as immutable **SSTables** → **compaction**; **Bloom filters** skip SSTables that can't contain a key; an in-memory block cache.
- **CP variant** (like etcd/HBase/Spanner): a **leader per partition** with **Raft** replication; writes need a majority; reads from the leader (linearizable) — lower availability during partitions.
- **Choosing C or A (the CAP question):** a user-profile/session/cart store → **AP**; an account-balance/inventory/lock store → **CP**. Offer **tunable consistency per request**.
- **Extras:** TTL expiry, range scans (not with plain hashing; use range partitioning), secondary indexes, rebalancing (move vnodes, throttled), backups/snapshots, monitoring of hot partitions.

### 4.4 Chat system (WhatsApp/Messenger): asked at Apple

**Functional:** 1:1 chat, group chat (limited size), sent/delivered/read receipts, online presence, media sharing, offline delivery with push notifications, multi-device (optional). **Non-functional: low latency (<~100 ms)**, **reliable delivery (no message loss)**, per-chat **ordering**, high availability, E2E privacy. **Scale:** 500 M DAU × 40 messages ≈ **230 K msg/s** average; **tens of millions of concurrent connections** (Unit 1.3).

```
 Sender --WebSocket--> [Gateway (connection servers)] --> [Chat service] -- persist--> [Message store (Cassandra/HBase)]
                              |  ^                           |   \
  [Session registry (Redis): userId -> gateway]               |    +--> [Offline queue/inbox] --> [Push service: FCM / APNs]
                              |                              v
 Recipient <--WebSocket-- [Gateway] <------ route via registry ---+
[Media: object store + CDN]   [Presence service]
```

**Flow (1:1):**

1. A's client sends the message (with a **client-generated message id** for dedup) over its **persistent WebSocket/TCP connection** to a **gateway server**.
2. The chat service **assigns a per-conversation sequence number/timestamp** (ordering), **persists** the message (durability first), then sends **ACK "sent"** (single tick) to A.
3. It looks up B's gateway in the **session registry** (Redis: `userId → gateway server`). If B is **online**, push over B's connection → B's client ACKs → **"delivered"** (double tick) → later **"read"** (blue ticks).
4. If B is **offline**, store in B's **inbox/offline queue** and send a **push notification** (FCM/APNs); when B reconnects the client **syncs** messages after its last seen sequence number, and the server deletes delivered messages (retention policy).
5. **At-least-once delivery + client-side dedup by message id** gives effectively exactly-once display.
- **Why persistent connections?** Server push without polling; HTTP polling would waste battery and server capacity. One gateway holds ~100K+ connections (epoll-based event loop); **heartbeats** detect dead connections; gateways are **stateless apart from the connection**, so a client can reconnect to any gateway (via LB) and re-register in the registry.
- **Storage:** write-heavy, append-mostly, partitioned by `conversation_id`, sorted by `message_id/time`: **Cassandra/HBase/DynamoDB**. Hot data in cache. Message ids: **Snowflake-like time-ordered ids** + a per-chat sequence for strict ordering within a conversation (route all writes of one chat to the same partition/leader).
- **Groups: fan-out on write** to each member's inbox (delivery per member, receipts aggregated). **Why group-size limits?** Each message is replicated and acknowledged **per member**, encryption **sender keys** must be redistributed whenever membership changes, and the fan-out cost, latency, storage and abuse potential grow with size. For very large channels, use **fan-out on read** (members pull from a shared log) or broadcast channels.
- **Presence ("online/last seen"):** heartbeats update a TTL key in Redis; broadcast changes **only to contacts who are watching** (subscribe-based) to avoid a storm.
- **Media:** client uploads to an **object store via a pre-signed URL**, sends only the **URL + thumbnail + key** in the message; downloads through a **CDN**; transcode asynchronously.
- **End-to-end encryption (Signal protocol):** devices hold identity/pre-keys; **X3DH key agreement + Double Ratchet** (a new key per message → forward secrecy); servers store and route **ciphertext only**; groups use **sender keys**. The server cannot read content; push payloads contain no plaintext.
- **Notifications (push):** the server hands a message summary to **FCM/APNs**, which maintain their own persistent channel to the phone; the app wakes, connects and fetches the content.
- **Scaling and reliability:** shard by user/conversation; gateways scale horizontally; **multi-region**; **backpressure** and rate limits for abusers; **multi-device** needs per-device queues and key sets.

### 4.5 Notification system

**Requirements:** send push, SMS and email notifications triggered by events or schedules; millions per hour; respect **user preferences**, **rate limits**, quiet hours; **no duplicates**, retries on failure, high availability, delivery tracking.

```
Producers (services, cron) --> Notification API --> validate, dedupe, check preferences, render template
      --> Priority queues per channel (Kafka/SQS):  push | SMS | email
      --> Channel workers (scale independently) --> Providers: APNs/FCM, Twilio, SES/SendGrid
      --> retries with backoff, Dead-letter queue, delivery status + analytics store
```

- **Key ideas: queue per channel** (a slow SMS provider shouldn't block push); **priority** (OTP/security alerts before marketing); **idempotency key** to prevent duplicate sends; **retry with exponential backoff + jitter** and a **DLQ**; **provider failover** (two SMS vendors); **template service** and localization; **user preference/opt-out/unsubscribe** store (checked before sending); **rate limiting per user and per provider**; **batching** for digests; **scheduling** (delayed queue/timer service); **tracking** delivered/opened/clicked via callbacks/webhooks; device-token management (invalid tokens pruned).
- **Broadcast to millions:** fan-out via the queue in **shards/batches**, throttled to protect providers.

### 4.6 News feed / timeline (Twitter, Instagram)

- **Post service** stores posts (partitioned by user); **graph service** stores follows.
- **Fan-out on write (push):** when a user posts, write the post id into **each follower's precomputed feed** (a capped Redis list/sorted set). **Reads are O(1) and fast**; writes are expensive for users with millions of followers.
- **Fan-out on read (pull):** at read time, fetch posts from everyone the user follows and merge. Cheap writes, slow reads.
- **Hybrid (production):** push for normal users; for **celebrities** skip the push and **merge their recent posts at read time**.
- Feed read = fetch feed ids from cache → hydrate post/user data (batch reads from cache/DB) → **rank** (ML scoring) → return a **cursor-paginated** page. Media on object store + CDN. Likes/counters via sharded counters or async aggregation.

### 4.7 Collaborative editor (Google Docs): asked at Typeface (Docs/Word design)

**Challenge:** several users edit the same document at once with low latency and **no lost edits**, plus presence, history and offline support.

- **Transport:** clients keep a **WebSocket** to the server; each edit is an **operation** (`insert(position, text)`, `delete(position, length)`), not the whole document.
- **Conflict resolution: Operational Transformation (OT)** — a central server orders operations and **transforms** concurrent ones against each other so every replica converges (Google Docs); or **CRDTs** (e.g. sequence CRDTs with unique character ids) which merge without a central transformer (good for peer-to-peer/offline, more metadata).
- **Server design:** all edits for one document are routed to **one owner server** (consistent hashing by `docId`, sticky routing), which **serializes the operations**, assigns a revision number, applies them to the in-memory document, persists to an **append-only operation log** and takes periodic **snapshots**; broadcasts the transformed ops to the other clients; clients **optimistically apply** their own edits locally and rebase on server acks.
- **Storage:** op log + snapshots in a DB/object store; **version history** = replay ops; permissions (ACLs), comments as annotations anchored to ranges.
- **Presence/cursors:** ephemeral state through the same channel (not persisted). **Offline editing:** buffer ops and sync on reconnect (OT transforms against the missed server ops; CRDTs merge directly).
- **Scale:** shard by `docId`; documents are small, so concurrency is per-document; hot documents (thousands of editors) need operation batching and read-only fan-out. **LLD:** `Document`, `Paragraph`, `Character` / `Run`, `Cursor`, **Command** objects for undo/redo, **Observer** for broadcasts (OOP Unit 13).

### 4.8 Event data pipeline → analytics dashboard (Atlassian)

```
Apps (events) --> Collector/API --> Kafka (topics, partitions by tenant/user) --> Stream processing (Flink/Spark Streaming): validate, enrich, dedupe, windowed aggregates
        |                                     |
|
        |                                     +--> Raw archive: object store (Parquet) --> Batch jobs (Spark) --> Warehouse
        +-- schema registry                   Warehouse / OLAP store (ClickHouse, Druid, BigQuery) <-- aggregates
                                              Query API + cache (Redis) --> Dashboard
```

- **Ingestion** is **asynchronous** (producers don't wait on processing; the queue buffers spikes and gives **backpressure**); dashboards use **synchronous** queries over precomputed aggregates.
- **Storage:** OLTP DB for operational state; **columnar OLAP** (Parquet files, ClickHouse) for analytics (reads a few columns, compresses well); **object storage** as the data lake; Redis for hot dashboard results.
- **Correctness: idempotent/dedup by event id** (exactly-once effect), **event-time windows with watermarks** for late events, **schema evolution** via a registry, **partitioning by time/tenant** (pruning, retention), **multi-tenant isolation** and quotas.
- **Lambda** (batch + speed layer) vs **Kappa** (everything as a stream, reprocess by replaying the log).
- Operations: monitoring consumer lag, data-quality checks, backfills, cost control (tiered storage, TTL).

*(Document continues: Unit 5 systems-flavoured design problems from your seniors.)*

## UNIT 5: Systems-Flavoured Design Problems From Your Seniors

These are the "design it, and keep it correct" questions SAP, Navi, FinBox, Typeface and Apple asked. Answer in the same framework: requirements → invariants → data structures → concurrency → failure handling → scaling. (Code for the data-structure parts is in **DSA notes 11.4**.)

### 5.1 Thread-safe ExpiringMap for high throughput in a resource- constrained environment (SAP)

**Requirements:** `put(key, value, ttl)`, `get(key)` (never returns an expired value), `remove`; **many threads**, **high throughput**, bounded memory/CPU, **correctness** (no stale reads, no lost updates, no leaks).

**Design:**

1. **Storage:** hash map `key → (value, expiresAt)`. **Expiry is checked on every read** (lazy expiration) so correctness never depends on a background thread.
2. **Active expiration** (to reclaim memory) with one of: a **min-heap/priority queue by expiry time** (O(log n)); a **timing wheel** (O(1) insert/expire when TTLs are bounded: buckets per tick, each holding keys expiring then; the Kafka/Netty approach); or **sampling** (Redis: periodically test random keys, repeat if many were expired). Use **versions/stamps** so an old heap entry for an overwritten key is ignored.
3. **Concurrency:** one global lock is simplest but serializes everything. **Lock striping/sharding:** `N` shards (e.g. 16–256) chosen by `hash(key) % N`, each with its own mutex, map and expiry structure; operations on different shards run in parallel (this is how Java's `ConcurrentHashMap` and Guava/Caffeine caches work). For read-mostly loads use **reader–writer locks** or **lock-free reads** (immutable entries swapped atomically). A **single background reaper** thread (or a few) handles cleanup; avoid doing heavy cleanup inside `put`.
4. **Clock:** use a **monotonic clock** (`steady_clock`, `System.nanoTime`) so system time changes can't resurrect or prematurely expire entries; compute expiry as `now + ttl` once.
5. **Memory constraints:** cap the entry count/bytes with an **eviction policy** (LRU/LFU) in addition to TTL, compact structures (store 64-bit expiry, avoid per-entry heap objects), avoid unbounded heaps of stale entries (rebuild or use a timing wheel), and shed load rather than grow without limit.
6. **Correctness tests:** concurrent put/get/expire stress tests with a fake clock, boundary conditions (`ttl = 0`, expiry exactly `now`), overwrite while expiring, ABA-like stale heap entries, linearizability checks.
7. **Extensions:** per-key refresh-on-read (sliding TTL), expiry callbacks/listeners, persistence/snapshots, distributed version (consistent hashing + replicas: this becomes Redis).

### 5.2 Scheduler for a resource-constrained environment: maximize CPU utilization with no starvation; and a "fail-proof resource manager" (SAP, FinBox)

**Scheduling algorithm (single machine or cluster of workers):**

- **Work-conserving:** never leave a CPU idle if a runnable task exists → maximizes utilization.
- **Priority queues + aging (starvation prevention):** each waiting task's effective priority increases with its waiting time; or use **Multilevel Feedback Queue**: new/short/interactive tasks start high, CPU hogs sink, and **periodic boosting** returns everything to the top queue. **Weighted fair queuing / CFS** give each task a share proportional to its weight using **virtual runtime** (smallest vruntime runs next): starvation-free by construction.
- **Time slices** bound how long one task can run; **preemption** lets urgent tasks in; **I/O-bound** tasks get priority bumps (they use little CPU and keep devices busy).
- **Resource-aware placement (cluster):** treat it as **bin packing** across CPU/memory dimensions (best-fit/first-fit-decreasing), **backfilling** (run small jobs in gaps without delaying the head job), **gang scheduling** for tightly-coupled jobs, **quotas/fair share** per tenant, **preemption of low-priority jobs** with checkpointing.
- **Constraints to discuss:** context-switch overhead (don't slice too finely), cache affinity (keep tasks on the same core), deadlines (EDF for real-time), priority inversion (priority inheritance), fairness vs throughput trade-off, admission control (reject or queue when overloaded).

**Fail-proof resource manager (allocation of shared resources: connections, GPUs, memory blocks, licences):**

- **Source of truth:** a durable store (replicated DB or Raft-backed store) with each resource's state `(FREE, ALLOCATED(owner, lease_expiry))`; allocation is an **atomic conditional update** (compare-and-set / transaction) so two requests can never get the same resource.
- **Leases, not permanent grants:** an owner must **renew via heartbeats**; if it crashes, the lease expires and the resource is **reclaimed** (no leaks).
- **Idempotent API:** `allocate(requestId)` and `release(resourceId, token)` are safe to retry; a **fencing token** on each grant prevents a stale owner (paused, then resumed) from using a resource already given to someone else.
- **Durability and recovery:** write-ahead log; on restart, **reconcile** the in-memory view with the durable state and the live owners.
- **Overload and fairness:** quotas per tenant, queue with timeouts, backpressure, priority + aging; deadlock avoidance (allocate in a fixed order or all-or-nothing).
- **HA:** run replicas with a **leader elected via consensus**; failover without double allocation (fencing); monitoring (utilization, wait times, leaked leases).

### 5.3 A coordinator that manages multiple clusters across zones: how do you scale it? (SAP)

**Role:** a control plane that creates/updates/monitors workloads in many remote clusters (like Kubernetes federation, Nomad, Borg, Cluster API).

```
 Users/API --> Coordinator API (stateless replicas behind LB) --> Desired- state store (etcd/Raft or replicated DB)
                                   |
                    Controllers (shard owners; leader per shard) --reconcile- -> Cluster agents (in each zone) --> workloads
                                   ^
|  heartbeats / status (pull or stream)
                                   +------------ observed state <------------ ----+
```

- **Desired vs observed state + reconciliation loops** (the Kubernetes controller pattern): users declare the **desired state**; controllers continuously compare with the **observed state** and take idempotent actions to converge. **Level-triggered** (act on the current state difference) is more robust than edge-triggered (act on events), because missed events don't matter.
- **Scale the coordinator:** (1) make the **API tier stateless** and horizontally scaled; (2) **shard the clusters** among controller instances (consistent hashing or a shard assignment table), with **one leader per shard** elected by a lease in etcd/ZooKeeper, and automatic rebalancing on failure; (3) a **hierarchical design**: per-zone/regional coordinators handle local clusters and report summaries to a global one, so the global tier handles only policy and placement; (4) **agents in each cluster pull** their desired state/long-poll (no inbound firewall holes, scales with agent count), send **batched heartbeats**; (5) use **watch/stream APIs** instead of polling; (6) throttle and prioritize reconciliation with **work queues, rate limits and exponential backoff**.
- **Correctness and reliability:** persist state in a **consensus-backed store (Raft)** so a coordinator crash loses nothing; **idempotent operations with resource versions** (optimistic concurrency) to prevent lost updates; **fencing/lease** for leaders to avoid split brain; operations are **retried with backoff**; **timeouts everywhere**.
- **Partition tolerance:** data-plane clusters **keep running** when cut off from the coordinator (control and data planes are separated); on reconnect they reconcile. Mark clusters `Unknown` after missed heartbeats (don't instantly evict), handle **zone failure** by rescheduling elsewhere only after a safe delay.
- **Consistency choices:** the coordinator's own metadata is **CP** (strong consistency via Raft); per-cluster workload status is **eventually consistent**.
- **Operability:** audit logs, metrics (reconcile latency, queue depth, lag), multi-tenancy quotas, safe rollouts (canary, staged by zone), RBAC, secrets management.
- **Consensus (what to say when they "grill" you):** Raft's leader election (terms, randomized timeouts, majority votes), log replication (append entries, commit when stored on a majority), safety (a committed entry survives leader changes), membership changes, why odd cluster sizes, performance limits (a single leader per group → shard across many Raft groups).

### 5.4 Distributed job scheduler (cron at scale, delayed tasks)

**Requirements:** schedule jobs at a time or recurring (`cron`), run them **at least once** (ideally effectively once), retries, priorities, millions of jobs, survive node failures, no double execution.

- **Storage:** a `jobs` table `(job_id, schedule, next_run_at, status, payload, attempts, lock_owner, lock_until)` indexed by `(status, next_run_at)`, **partitioned by time/job id**.
- **Dispatch: pollers** (sharded by `job_id % N`) fetch due jobs with a **lease** (`UPDATE ...`

```
SET lock_owner = me, lock_until = now()+30s WHERE status = 'READY' AND
```

`next_run_at <= now() LIMIT 100`, or `SELECT ... FOR UPDATE SKIP LOCKED`) and push them to a **work queue**; **workers** execute and **extend the lease** (heartbeat); if a worker dies the lease expires and the job is re-dispatched (**at-least-once**) → jobs must be **idempotent**.

- **Recurring jobs:** on completion compute the next `next_run_at` and write it in the same transaction as the status change.
- **Delayed queue** alternatives: Redis sorted set by timestamp, Kafka + timing wheel, SQS delay queues, **hierarchical timing wheels**.
- **Reliability:** retries with exponential backoff, **DLQ**, max attempts, **leader election** if a single scheduler is used, **backpressure**, observability (lag between scheduled and actual time), **clock skew** (use DB time).
- **Priority/regular tasks (Apple's CPU scheduling question):** two queues, priority first with preemption of the running regular task, aging to avoid starving regular tasks (DSA notes Unit 12, Apple).

### 5.5 Payment system (the Navi staff-engineer deep dive)

**Core principles:** money must **never be lost or duplicated**, every action must be **auditable**, and the system must handle **unknown outcomes** (timeouts) safely.

- **Double-entry ledger:** every transfer = a **debit and an equal credit** in an **append-only** `ledger_entries` table inside **one ACID transaction** (balances are derived or kept as a cached running balance). Never `UPDATE balance` without a ledger row.
- **Payment state machine:** `CREATED → PENDING → SUCCESS | FAILED (| REFUNDED)`; transitions are **conditional updates** (`WHERE status = 'PENDING'`) so each happens once.
- **Idempotency:** the client sends an **idempotency key**; the server stores `(key → result)` with a **unique constraint**; retries return the same result instead of charging twice.
- **Unknown outcome / timeouts:** if the bank/PSP call times out, the payment stays **PENDING** and a **reconciliation job** queries the provider (or consumes webhooks/settlement files) to finalize it; never assume failure.
- **Multi-step (wallet → merchant, hold → capture): saga** with compensating actions, or **outbox pattern** (write the event with the DB change; a relay publishes it) so DB and message broker never disagree.
- **Consistency:** strong consistency (CP) for the ledger/balance (single-leader SQL, serializable or `SELECT ... FOR UPDATE` on accounts, consistent lock ordering to avoid deadlocks); eventual consistency for notifications/analytics.
- **Concurrency:** prevent double-spend with row locks or optimistic version checks; limit per-account concurrency.
- **Security and compliance:** TLS, tokenized card data (PCI), HMAC-signed webhooks, secrets in a vault, audit logs, fraud checks/rate limits, KYC, immutable records.
- **User experience:** what latency will a user tolerate? (seconds): return **pending** quickly and update via push/polling; **retry-safe** UI. **Scaling:** shard by account/merchant id; hot merchants need queuing/batching.
- **Reconciliation** between internal ledger and the bank statement daily is a must.

### 5.6 Real-time multiplayer game (Nine Men's Morris, Typeface)

- **Authoritative server:** the server owns the game state and **validates every move** (turn order, legal placement/move/fly, mills and captures); clients only send intents and render state — prevents cheating and desync.
- **Transport: WebSocket** per player; messages `JOIN`, `MOVE`, `STATE_UPDATE`, `GAME_OVER`; **sequence numbers** and acks; **reconnect** with the last seen sequence to resume; heartbeat for disconnect detection and forfeits.
- **Game rooms:** a `Game` object (board, players, turn, phase) held in memory by **one server**; **sticky routing by `gameId`** (consistent hashing), state also persisted (Redis/DB) so another server can take over; matchmaking service pairs players (queues by rating).
- **Win condition algorithm:** the board is a **graph** with 24 points and 16 mill lines; after each move check the lines through the moved point (O(1)); a player loses with fewer than 3 pieces or no legal move; to check "is there a line" on a large generic board graph use DFS in each direction (**multi-directional DFS**, O(n) for n nodes).
- **Scaling:** rooms are independent, so shard by room; spectators via pub/sub. Persist finished games for history/ELO.

### 5.7 Mini version control ("GitHub clone")

- **Content-addressable object store:** `blob` (file contents), `tree` (directory: names → blob/tree hashes), `commit` (tree hash, parent hash(es), author, message), each stored under its **SHA-1/256 hash**; identical content is stored once (dedup); history is a **DAG** of commits; **branches and tags are just refs** (files naming a commit hash); `HEAD` points to the current branch.
- **Commands:** `add` (stage into an index), `commit` (write tree + commit object, move the branch ref), `checkout/switch` (restore a tree), `log` (walk parents), `diff` (compare trees; file diff via **LCS/Myers algorithm**), `merge` (find the **merge base** (lowest common ancestor in the DAG), do a **three-way merge**; conflicts where both sides changed the same lines), `rebase`, `cherry-pick` (re-apply one commit's diff on another branch).
- **Storage efficiency: packfiles** with **delta compression**; garbage collection of unreachable objects. **Remote:** push/pull transfers missing objects; **merge conflicts** detection and scaling questions (large repos: partial clones, sparse checkout).

### 5.8 Interview-scheduling system (SAP) — the high-level view

Students move through rounds 1–4; each round has several interviewers with daily capacity. **Entities/state machine:** `student.round_status` (`PENDING → SCHEDULED → PASS/FAIL`); a **scheduler** assigns students to interviewers by **least loaded** (round robin or min-heap by assigned count), respecting per-day limits; **queues per round** feed the next round after a PASS; **notifications** to students/interviewers; **SQL** queries (DBMS notes 10.1); concurrency: two schedulers must not assign the same slot (unique constraint on `(interviewer, slot)` or conditional update).

*(Document continues: Unit 6 Cloud and DevOps, then PYQs and expected questions.)*

## UNIT 6: Cloud and DevOps (Linux, Docker, Kubernetes, AWS, Git, CI/CD, SDLC)

SAP Labs and Oracle interviewers ask this **when it appears on your resume or in the job description** (one senior was rejected after a perfect DSA round because they had no Kubernetes/AWS exposure). Read the JD, know the basics below, and be honest about your depth.

### 6.1 Linux essentials

| Topic | Know |
|---|---|
| Process tools | ps aux , top/htop , kill -SIGTERM/-9 , nice , jobs , & , nohup ; zombie/orphan (OS notes 3.8) |
| Files and permissions | ls -l , chmod 755 , chown , umask, setuid; everything is a file; /proc , /etc , /var/log |
| Text processing | grep -rn , awk , sed , cut , `sort |
| Disk/memory/network | df -h , du -sh , free -m , vmstat , iostat , ss -tulpn , lsof -i , curl , dig , tcpdump |
| Debugging | strace (system calls), ltrace , gdb , journalctl -u svc , dmesg , core dumps |
| Services | systemd ( systemctl start/status ), cron ( crontab -e ), environment variables, ssh keys, scp/rsync |
| Scripting | bash: variables, if/for/while , exit codes ( $? ), set -euo pipefail |

### 6.2 Virtual machines vs containers

|  | Virtual machine | Container |
|---|---|---|
| Isolation unit | A full guest OS on a hypervisor (KVM, VMware) | A process (tree) isolated by the host kernel |
| Kernel | Own kernel per VM | Shares the host kernel |
| Size / startup | GBs / minutes | MBs / milliseconds–seconds |
| Density | Fewer per host | Many per host |
| Isolation strength | Stronger (hardware-level) | Weaker (kernel is shared; escape bugs matter) |

**Why containers are lightweight:** no guest OS to boot; they are just **processes with restricted views and limits** (namespaces + cgroups) running from a **layered filesystem image**.

### 6.3 Docker internals (asked at SAP)

**Architecture:** `docker` CLI → **`dockerd`** (daemon, REST API) → **`containerd`** (container lifecycle manager) → **`runc`** (OCI runtime that actually creates the container using kernel features). **Registry** (Docker Hub, ECR) stores images.

#### Image = read-only layers (union filesystem)

- An **image** is a stack of **read-only layers**, one per Dockerfile instruction that changes the filesystem (`RUN`, `COPY`, `ADD`), plus metadata (entrypoint, env, ports). Layers are **content-addressed (SHA-256 digest)**, **shared** between images and cached, so pulls/builds only transfer or rebuild changed layers.
- The layers are combined with a **union (overlay) filesystem**: Docker's default storage driver is **`overlay2`** (earlier: AUFS, devicemapper, btrfs, zfs). OverlayFS merges several **lower (read-only) directories** and one **upper (writable) directory** into a single **merged** view. A running container adds a thin **writable container layer** on top.
- **Copy-on-write:** when a container modifies a file from a lower layer, the file is **copied up** to the writable layer first; deletions are recorded with **whiteout files**. When the container is removed, the writable layer is discarded (so **persistent data must live in volumes**).

```
FROM python:3.12-slim            # base image (first layers)
WORKDIR /app
COPY requirements.txt .          # copy dependencies first: this layer is cached until requirements change
RUN pip install --no-cache-dir -r requirements.txt
COPY . .                         # app code changes often: put it AFTER the dependency layers
EXPOSE 8000                      # documentation only (does not publish the port)
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]   # default command (ENTRYPOINT = fixed executable; CMD = default args)
```

**Best practices:** small base images (alpine/slim/distroless), **multi-stage builds** (compile in one stage, copy artifacts into a tiny runtime stage), order instructions for cache hits, `.dockerignore`, run as **non-root**, pin versions, no secrets in layers (they persist in history), one process per container.

#### Container lifecycle

`docker create` → **Created** → `docker start` → **Running** → (`pause` / `unpause` → **Paused** via cgroup freezer) → `stop` (sends **SIGTERM**, waits 10 s, then **SIGKILL**) → **Exited** → `docker rm` → **Removed**; `docker run` = create + start. `restart` policies: `no`, `on-failure`, `always`, `unless-stopped`. **PID 1 caveat:** the main process receives signals directly and must reap zombies and handle SIGTERM (use `tini` / `--init`).

#### Isolation: namespaces and cgroups (the key interview answer)

- **Namespaces** give each container its **own view** of system resources:

| Namespace | Isolates |
|---|---|
| PID | Process IDs (the container's first process is PID 1) |
| NET | Network interfaces, IPs, routing tables, ports |
| MNT | Mount points / filesystem view |
| UTS | Hostname and domain name |
| IPC | System V IPC, POSIX message queues |
| USER | UID/GID mapping (root in the container ≠ root on the host) |
| CGROUP | View of the cgroup hierarchy |

- **cgroups (control groups) limit and account for resources**: CPU shares/quota, **memory limit (exceeding it triggers the OOM killer)**, block I/O, PIDs, devices. `docker run --memory=512m --cpus=1.5`.
- Extra hardening: **Linux capabilities** (drop unneeded root powers), **seccomp** (filter system calls), **AppArmor/SELinux**, read-only root filesystem, rootless mode.
- So a container = **namespaces (what it can see) + cgroups (what it can use) + a layered root filesystem (what it runs from)**.

#### Networking and storage

- **Networking:** default **bridge** (`docker0`): each container gets a **veth pair** and a private IP; `-p 8080:80` adds **iptables DNAT** from host port 8080 to container port 80; **host** mode shares the host stack; **none**; **overlay** (multi-host, Swarm/Kubernetes-style); user-defined bridges give **DNS by container name**.
- **Storage: volumes** (managed by Docker, persist beyond the container), **bind mounts** (host path), **tmpfs** (memory).
- **Docker Compose:** a YAML file describing multi-container apps (`docker compose up`).
- Useful commands: `docker build -t app .`, `run -d -p 8080:80 --name web app`, `ps`, `logs -f`, `exec -it web sh`, `images`, `inspect`, `stats`, `system prune`.

### 6.4 Kubernetes (asked at SAP/Oracle: pod lifecycle, deployments, StatefulSets, DNS)

**Kubernetes (K8s)** is a **container orchestrator**: it schedules containers onto a cluster of machines, keeps them running (self-healing), scales them, routes traffic and rolls out updates, based on **declared desired state**.

```
Control plane:  kube-apiserver <-> etcd (cluster state, Raft)   kube- scheduler   kube-controller-manager   cloud-controller
Worker nodes:   kubelet (runs pods via the container runtime: containerd/CRI-O)   kube-proxy (Service networking)   [Pods...]
```

- **API server:** the only component that talks to **etcd**; all others watch it. **Scheduler:** assigns unscheduled pods to nodes (**filter** nodes that fit, **score** the rest). **Controllers:** run **reconciliation loops** (observe actual state, act to match desired state: ReplicaSet, Deployment, Node, Job). **kubelet:** ensures the containers of pods assigned to its node are running and healthy and reports status.
- **Creating a pod end to end:** `kubectl apply` → API server validates and stores in etcd → scheduler binds the pod to a node → kubelet on that node sees it, pulls images, creates containers via the runtime, sets up networking (CNI) → status updates flow back to etcd.

#### Pod and its lifecycle

- A **Pod** is the **smallest deployable unit**: one or more containers sharing **one network namespace (one IP, localhost between them)**, storage volumes and lifecycle; typical sidecar patterns (logging, proxy). Pods are **ephemeral**: they get a new IP when recreated.
- **Phases: Pending** (accepted, not yet running: scheduling/image pull) → **Running** → **Succeeded** / **Failed** (terminal) ; **Unknown** (node unreachable). **Container states:** Waiting, Running, Terminated (`CrashLoopBackOff` = repeated crashes with growing back-off delay; `ImagePullBackOff`).
- **Startup: init containers** run to completion first (migrations, waiting for dependencies); then app containers start.
- **Probes: liveness** (is it alive? failing → container **restarted**), **readiness** (can it serve? failing → **removed from Service endpoints**, not restarted), **startup** (for slow starters).
- **Termination:** pod marked terminating → removed from endpoints; `preStop` hook runs; container gets **SIGTERM**; after `terminationGracePeriodSeconds` (30 s default) **SIGKILL**. Handle SIGTERM for graceful shutdown. `restartPolicy`: Always / OnFailure / Never.
- **Resources:** `requests` (used for scheduling) and `limits` (enforced via cgroups; memory over limit → OOMKilled; CPU over limit → throttled); **QoS classes** Guaranteed / Burstable / BestEffort decide eviction order.

#### Workload controllers

- **ReplicaSet:** keeps N identical pods running. **Deployment:** manages ReplicaSets for **stateless** apps: **rolling updates** (`maxSurge`, `maxUnavailable`: new pods come up while old ones go down), **rollbacks** (`kubectl rollout undo`), scaling, revision history, strategies (`RollingUpdate`, `Recreate`).
- **StatefulSet:** for **stateful** apps (databases, Kafka, ZooKeeper).
- **DaemonSet:** one pod per node (log/monitoring agents). **Job/CronJob:** run-to-completion and scheduled tasks. **HPA:** autoscale pods by CPU/metrics; **Cluster Autoscaler** adds nodes.

|  | Deployment | StatefulSet |
|---|---|---|
| Pod identity | Random names ( web-7c9d-xk2p ), interchangeable | Stable, ordered names ( db-0, db-1, db-2 ) |
| Network identity | Via a Service load balancer | Stable DNS per pod via a headless Service ( db-0.db.ns.svc ) |
| Storage | Shared or none; volumes not tied to a replica | Per-pod persistent volume from volumeClaimTemplates that sticks to the pod identity across rescheduling |
| Start/stop order | All in parallel | Ordered create (0…N-1), reverse-ordered delete/scale-down (configurable) |
| Use for | Stateless web/API services | Databases, brokers, anything needing stable identity/storage |

#### Networking, Services, DNS

- **Model:** every pod gets its **own IP**; pods can reach all other pods **without NAT** (flat network implemented by a **CNI plugin**: Calico, Cilium, Flannel).
- **Service:** a **stable virtual IP + DNS name** that load-balances to the healthy pods matching a **label selector** (EndpointSlices). Types: **ClusterIP** (internal), **NodePort** (opens a port on every node), **LoadBalancer** (cloud LB), **Headless** (`clusterIP: None`: DNS returns the pod IPs, used by StatefulSets), **ExternalName**. **kube-proxy** programs **iptables/IPVS** rules on each node to implement the virtual IP. **Ingress** (+ controller such as Nginx) does **L7 HTTP routing** and TLS termination.
- **DNS in a cluster: CoreDNS** runs as a Service and kubelet configures each pod's `/etc/resolv.conf` to use it. A Service `orders` in namespace `shop` gets `orders.shop.svc.cluster.local` (A/AAAA record → ClusterIP); within the same namespace just `orders`; the **search domains** (`shop.svc.cluster.local svc.cluster.local cluster.local`) and `ndots:5` make short names work. A **headless** Service returns **all pod IPs**; StatefulSet pods get `pod-0.service.namespace.svc.cluster.local`. Pods can have DNS records too (`10-1-2-3.ns.pod.cluster.local`).
- **Config and secrets: ConfigMap** (config), **Secret** (base64-encoded, not encrypted by default: enable encryption at rest/use external secret managers), mounted as env vars or files.
- **Storage: PersistentVolume (PV)** / **PersistentVolumeClaim (PVC)** / **StorageClass** (dynamic provisioning).
- **Scheduling control:** `nodeSelector`, **node/pod affinity and anti-affinity**, **taints and tolerations**, topology spread constraints, priority/preemption.
- **Security: RBAC** (Roles, ClusterRoles, bindings), service accounts, NetworkPolicies, Pod Security standards, namespaces for multi-tenancy.
- **Helm** (package manager for manifests), **kubectl** (`get/describe/logs/exec/apply/rollout/top`), operators/CRDs.
- **"One thing you didn't like about Kubernetes"** (an honest, balanced answer): a **steep learning curve and operational complexity** (many moving parts, YAML sprawl), hard-to-debug networking/DNS/storage problems, resource overhead for small teams, and cluster upgrade/security hardening effort; mention you'd use managed services (EKS/GKE/AKS) and keep manifests in Git (GitOps) to tame it.

### 6.5 AWS essentials (asked at SAP/Oracle)

- **Global infrastructure: Regions** (independent geographic areas) contain several **Availability Zones (AZs)** (separate data centers); **edge locations** for CloudFront. Design for multi-AZ.
- **IAM (Identity and Access Management):** users, groups, **roles** (temporary credentials assumed by services/people), **policies** (JSON: Effect, Action, Resource, Condition); **least privilege**, **MFA**, no root usage, instance profiles for EC2.
- **EC2:** virtual machines (instance types, AMIs, key pairs); **EBS** (network block storage, persistent) vs **instance store** (ephemeral); **Auto Scaling groups** + **ELB** (ALB L7, NLB L4); **Spot** vs On-Demand vs Reserved pricing.
- **S3 (Simple Storage Service):** object storage (bucket + key), **11 nines durability**, objects up to 5 TB, **multipart upload**, **storage classes** (Standard, IA, Glacier), **versioning**, **lifecycle rules**, **encryption** (SSE-S3, SSE-KMS), strong read-after-write consistency, static website hosting, event notifications. **How to give different access to buckets (asked at SAP):** (1) **IAM policies** attached to users/roles (who may do what); (2) **bucket policies** (resource-based JSON on the bucket: cross-account access, require TLS, restrict by IP/VPC endpoint); (3) **ACLs** (legacy, avoid); (4) **pre-signed URLs** (time-limited access to a single object without sharing credentials); (5) **Block Public Access** settings; (6) **VPC endpoints** to keep traffic private; (7) **access points** for per-application policies; (8) **CORS** for browser access. Evaluation rule: an **explicit Deny wins**; otherwise access needs an **Allow** (IAM or bucket policy).
- **VPC (Virtual Private Cloud):** your private network: a **CIDR block** (e.g. `10.0.0.0/16`) split into **subnets** (each in one AZ). **Public subnet:** route table has a route to an **Internet Gateway**. **Private subnet:** outbound-only internet via a **NAT Gateway** (placed in a public subnet). **Route tables**, **security groups (SG)** (**stateful**, instance-level, allow rules only, default deny inbound) vs **network ACLs** (**stateless**, subnet-level, allow and deny, ordered rules). **VPC peering / Transit Gateway** connect VPCs; **VPC endpoints** reach AWS services privately; **VPN/Direct Connect** to on-premises. Relationship sketch (from SAP): **VPC 1→N subnets**, **security group 1→N rules**, a VPC contains security groups; resources are attached to subnets and security groups.
- **Databases: RDS** (managed MySQL/PostgreSQL/…: backups, multi-AZ failover, read replicas), **Aurora**, **DynamoDB** (managed key-value/document, single-digit ms, partition key design), **ElastiCache** (Redis/Memcached), **Redshift** (warehouse).
- **Messaging/streaming: SQS** (queue), **SNS** (pub/sub fan-out), **Kinesis/MSK** (streams). **Serverless: Lambda** (functions on events; cold starts, time/memory limits), **API Gateway**, Step Functions. **Containers:** ECS/EKS/Fargate. **CDN/DNS: CloudFront**, **Route 53**. **Observability: CloudWatch** (metrics, logs, alarms), X-Ray, CloudTrail (API audit log). **IaC: CloudFormation / Terraform / CDK**.

#### Atomic multi-resource creation with rollback (SAP problem-solving question)

*"Create a VPC (1→many subnets) and a security group (1→many rules). If any creation fails, roll back to the previously committed state."* There is no cross-resource transaction in a cloud API, so implement it as a **saga with compensating actions** (this is what **CloudFormation stacks** and **Terraform** do):

```cpp
def create_network(spec):
    created = []                                   # stack of undo actions, newest last
    try:
        vpc = api.create_vpc(spec.cidr);
created.append(lambda: api.delete_vpc(vpc))
        for s in spec.subnets:
            sn = api.create_subnet(vpc, s);
created.append(lambda sn=sn: api.delete_subnet(sn))
        sg = api.create_security_group(vpc, spec.sg);
created.append(lambda: api.delete_security_group(sg))
        for r in spec.rules:
            rule = api.add_rule(sg, r);
created.append(lambda rule=rule: api.remove_rule(sg, rule))
        return vpc
    except Exception:
        for undo in reversed(created):             # compensate in REVERSE dependency order
            try: undo()
            except Exception: log_and_retry_later(undo)    # undo steps must be idempotent and retried
        raise
```

Points to mention: **idempotent creates** (client tokens/names so retries don't duplicate), **record state durably** (a log of created resource ids) so rollback survives a crash, **dependency order** (delete rules → SG → subnets → VPC), eventual consistency of APIs (wait/poll), and that **IaC engines** already provide this.

#### Upgrading a PostgreSQL database from version X to Y with intermediate steps (SAP)

Model versions as **graph nodes** and the **allowed direct upgrades** as directed edges (the predefined rules). Find a **path from X to Y** with **BFS** (fewest upgrades) or **Dijkstra** (edge cost = downtime/risk/time); if no path exists, report impossible. Execute step by step: **backup/snapshot**, run the upgrade ( **`pg_upgrade`** in place for speed, **dump/restore** or **logical replication** for near-zero downtime), run **verification/smoke tests**, keep **rollback** (restore snapshot) if a step fails, then move to the next version; plan extension compatibility, config changes and a maintenance window.

```python
from collections import deque
def upgrade_path(rules, start, target):      # rules: {version: [versions
reachable in one step]}
    q, parent = deque([start]), {start: None}
    while q:
        v = q.popleft()
        if v == target:
            path = []
            while v is not None: path.append(v); v = parent[v]
            return path[::-1]
        for nxt in rules.get(v, []):
            if nxt not in parent: parent[nxt] = v; q.append(nxt)
    return None                                # no valid sequence of upgrades
```

### 6.6 Git (asked at SAP/Meltwater: cherry-pick, merge conflicts, "explain git")

**Git** is a **distributed version control system**: every clone has the **full history**. Objects (**blob, tree, commit, tag**) are stored **content-addressed by SHA** and history is a **DAG** (design: Unit 5.7). **Three areas: working directory** → `git add` → **staging area (index)** → `git commit` → **local repository** → `git push` → **remote**.

| Command | Meaning |
|---|---|
| git clone / init / status / log -- | Get a repo, inspect Get a repo, |
| oneline --graph |  |
| git branch / switch -c / checkout | Create/switch branches (a branch = a movable pointer to a commit) |
| git fetch vs git pull | fetch downloads remote changes without touching your branch; pull = fetch + merge (or rebase) |
| git merge | Join histories; fast-forward if linear, else creates a merge commit (three-way merge) |
| git rebase | Replays your commits on top of another base → linear history, rewrites commits (never rebase shared/public branches) |
| git cherry-pick <sha> | Applies the changes of one specific commit onto the current branch as a new commit (new SHA) — used for hotfixes/backports to a release branch without merging everything; may conflict; -x records the original SHA |
| git reset --soft/--mixed/--hard | Move the branch pointer; soft keeps changes staged, mixed (default) unstages, hard discards working changes |
| git revert <sha> | Creates a new commit that undoes a commit (safe for shared history) |
| git stash / stash pop | Shelve uncommitted work |
| git commit --amend , rebase -i | Rewrite/squash recent commits (local only) |
| git reflog | Log of where HEAD has been (recover "lost" commits) |
| git bisect | Binary-search the commit that introduced a bug |
| git tag | Mark releases |

- **Merge vs rebase:** merge preserves true history (and branching); rebase gives a clean linear history but rewrites it. **Reset vs revert:** reset rewrites history (local), revert adds a compensating commit (shared).
- **Merge conflicts:** happen when two branches change the **same lines** (or one deletes what the other edits). Git does a **three-way merge** using the **merge base**; it marks conflicts with `<<<<<<<`, `=======`, `>>>>>>>`; resolve by editing, then `git add` and `git commit` (or `git rebase --continue`). Prevent with small, frequent merges and clear ownership.
- **Workflows: feature branches + pull requests + code review**, **GitFlow** (develop/release/hotfix branches) vs **trunk-based development** (short-lived branches, feature flags: better for CI/CD).

### 6.7 CI/CD, deployment strategies, SDLC

- **CI (Continuous Integration):** every commit triggers an automated **build + tests + static analysis** (Jenkins, GitHub Actions, GitLab CI); keep the main branch always green. **CD: Continuous Delivery** (always deployable; manual approval) / **Continuous Deployment** (auto-deploys every green build). **Pipeline stages:** build → unit tests → package (Docker image) → integration/e2e tests → security scan → deploy to staging → deploy to production → smoke tests/monitor.
- **Deployment strategies: rolling** (replace gradually), **blue–green** (two identical environments; switch traffic atomically; instant rollback), **canary** (send 1–5% of traffic to the new version, watch metrics, then ramp up), **feature flags/dark launches**, **A/B tests**. Always have a **rollback plan** and **database migrations that are backward-compatible** (expand → migrate → contract).
- **Infrastructure as Code: Terraform** (declarative, multi-cloud, state file, `plan` / `apply`), **Ansible** (configuration management), CloudFormation. **GitOps:** Git is the source of truth for cluster state (Argo CD, Flux). **12-factor app** principles: config in environment variables, stateless processes, logs to stdout, disposable processes, dev/prod parity.
- **SDLC (Software Development Life Cycle)** (asked at Chubb): phases **requirements → design → implementation (coding) → testing → deployment → maintenance**. Models: **Waterfall** (sequential, rigid), **Iterative/Spiral**, **Agile** (short sprints, working software each iteration, customer feedback; **Scrum**: product owner, scrum master, team; backlog, sprint planning, daily stand-up, review, retrospective; **Kanban**), **DevOps** (dev + ops collaboration, automation, monitoring). **Testing pyramid:** many **unit** tests, fewer **integration**, few **end-to-end**; plus performance and security testing; **TDD/BDD**. **"How would you lead a team implementing a project using SDLC concepts?"** gather and prioritize requirements with stakeholders (user stories), design the architecture and break work into small increments/sprints, assign owners and define "done", set up CI/CD and code review, test continuously, release incrementally behind flags, monitor, collect feedback in retrospectives, and manage risks and communication.

### 6.8 Big data primer (the "explain Hadoop to a 5-year-old" question)

- **Hadoop** = **HDFS** (distributed file system: files split into 128 MB **blocks**, each **replicated ×3** across **DataNodes**, with a **NameNode** holding metadata) + **MapReduce** (programming model: **Map** each chunk in parallel → **Shuffle/sort** by key → **Reduce** per key) + **YARN** (resource manager). It brings the **computation to the data** and **tolerates machine failures** by re-running tasks and using replicas. **Spark** does the same in memory (much faster for iterative jobs), with DataFrames/SQL/streaming.
- **For a 5-year-old:** *"Imagine a giant pile of 1 million toy blocks that is too big for one table. You ask all your friends to help. Each friend takes a small box of blocks (that's HDFS: we split the pile and keep spare copies in case a friend goes home). Each friend counts the red blocks in their own box at the same time (Map). Then one friend adds up everybody's counts (Reduce). Many helpers means it finishes super fast, and if one friend leaves, someone else has a copy of their box." (Document continues: Unit 7 PYQs with model answers, Unit 8 more expected questions.)*

## UNIT 7: Previous-Year Questions (PYQs) With Model Answers

*The system-design, distributed-systems and DevOps questions your seniors were actually asked. Answers are structured as you'd speak them; the unit in brackets has the full design.*

### A. System-design questions

**Q1. Why does WhatsApp limit group size, and how does it send notifications? (Apple)** Messages in a group are **fanned out to every member**, each needs storage, a delivery attempt, an acknowledgement, and (with end-to-end encryption) **sender keys that must be redistributed on every membership change**, so cost, latency and abuse risk grow with member count; a limit keeps delivery fast and reliable. Notifications: online clients keep a **persistent WebSocket/TCP connection** to a gateway; the chat service looks up the recipient's gateway in a **session registry** and pushes the message; if offline, it queues the message and sends a **push notification through FCM/APNs**, and the app fetches the content on wake-up. (Unit 4.4)

**Q2. Design and implement a task-scheduling system: one CPU, "regular" tasks run in arrival order, "priority" tasks run immediately on arrival. (Apple)** Two queues: `priorityQ` and `regularQ` (FIFO). Scheduler loop: always run the **priority queue first**; a priority arrival **preempts** the running regular task, which is **put back at the front** of `regularQ` with its remaining time. Discuss: **thread safety** (mutex + condition variable), **starvation of regular tasks** and **aging**, time slices, task states, and extending to multiple CPUs/priorities (a priority queue keyed by `(priority, arrival)`), plus classes (`Task`, `Scheduler`, `Worker`). (Units 5.4; DSA notes Unit 12)

**Q3. Thread-safe `ExpiringMap` handling high throughput in a resource-constrained environment. (SAP)** `unordered_map` of `(value, expiresAt)` with **lazy expiry on read**; **sharded locks (striping)** for parallelism; background **reaper** using a **timing wheel or min-heap** (with version stamps to ignore stale entries); **monotonic clock**; **bounded memory** with LRU/LFU eviction on top of TTL; stress tests with a fake clock. (Unit 5.1; code in DSA Unit 11.4)

**Q4. A scheduling algorithm for a resource-constrained environment with maximum CPU utilization and no starvation. (SAP)** A **work-conserving** scheduler (never idle with runnable work) using **priority with aging** or a **multilevel feedback queue with periodic priority boosts**, or **CFS-style virtual-runtime fairness**; time slices to bound hogging, preemption for urgency, I/O-bound boosts, priority inheritance, and for clusters **bin-packing/backfilling with quotas**. Aging/boosting is the explicit anti-starvation guarantee. (Unit 5.2)

**Q5. A coordinator managing multiple clusters across zones: scale it with correctness and reliability; then Raft and consensus. (SAP)** Stateless API replicas + **consensus-backed desired-state store (etcd/Raft)**; **sharded controllers** (one leader per shard via leases) running **level-triggered reconciliation loops**; **agents in each cluster pull/stream** desired state and send batched heartbeats; **hierarchical regional coordinators**; **idempotent operations + resource versions**; **fencing** against split brain; data planes keep running during partitions. **Raft:** leader election with terms and majority votes, log replication committed on a majority, safety of committed entries, `2f+1` nodes to tolerate `f` failures; scale by sharding across many Raft groups. (Unit 5.3)

**Q6. Sharded key-value store: consistent hashing with virtual nodes, replication with consistency management, CAP. Which two properties would you keep? (SAP)** Ring with vnodes; replicate each key to the next N nodes; tunable quorum `R + W > N`; hinted handoff, read repair, Merkle-tree anti-entropy, vector clocks/LWW; gossip membership. **CAP:** choose per use case: profile/cart store → **AP** with eventual consistency; ledger/lock store → **CP** with Raft per partition. (Unit 4.3; DBMS Unit 9.2–9.5)

**Q7. A client receives a file in multiple chunks from different servers: design and implement. (SAP)** A **manifest** (file id, size, chunk size, **hash per chunk**, list of servers); the client keeps a **work queue of chunk indices** and a **thread pool** (a thread per server connection) that **requests chunks in parallel** (HTTP range requests or a chunk protocol); each chunk is **verified by hash**, written to the **correct offset** (`pwrite`) of a pre-allocated file or a temp file; failed/slow chunks are **retried on another server** (timeouts, back-off); bookkeeping with a **mutex-protected bitmap/state per chunk** (pending / in-flight / done), a **condition variable** to wake waiters, and a final whole-file hash check; **resume** support by persisting the bitmap; bound parallelism and use **rarest/least-loaded** chunk selection. (Pseudo-code on paper first, then runnable code with threads and locks.)

**Q8. Design a rate limiter with premium (50) and normal (20) queries per time window; scale it for more user types. (Typeface)** Per-user **sliding-window queue/token bucket**, limits from a **tier policy** (Strategy), thread safety via mutex/sharding; for more tiers/thresholds make rules **data-driven** (config/DB) and cache them; distributed version with **Redis + Lua**. (Unit 4.2; OOP Unit 13; DSA Unit 11.4)

**Q9. Design Microsoft Word / Google Docs (class diagram + implement classes; justify text feature). (Typeface)** Domain classes `Document`, `Page`, `Paragraph`, `Run` / `Character`, `Style`, `Cursor`, **Command** (undo/redo), **Observer** (UI updates), **Composite** for nested elements; **justify:** greedy line packing, distribute extra spaces between words (left-biased), last line left-aligned; collaboration via OT/CRDT. (Unit 4.7; OOP Unit 13) **Q10. Describe your Kafka project's architecture; how would it scale, become cloud-native, handle async requests and keep consistency across services? (Navi)** Explain **why Kafka** (decoupling, buffering, replay, ordering per partition), topics/partitions/consumer groups, replication and acks, delivery semantics; scalability: more partitions/consumers, stateless services, backpressure, autoscaling by consumer lag; **cloud-native**: containerize, Kubernetes, config via ConfigMaps/Secrets, health probes, managed Kafka, IaC, observability; **async handling**: return `202` + job id/status endpoint, queues, webhooks; **consistency across services**: database per service, **outbox pattern**, **sagas** with compensation, **idempotent consumers**, eventual consistency, unique event ids. (Units 2.5, 2.10, 3.5)

**Q11. A payment system with real constraints (users waiting, failures, duplicate requests, refinements). (Navi)** Double-entry **ledger** in one ACID transaction, **state machine** with conditional updates, **idempotency keys**, handling **timeouts with reconciliation**, outbox/sagas, strong consistency for money, eventual for notifications, fraud/rate limits, security/PCI, **return "pending" fast and finalize asynchronously**. Be ready to defend each assumption: interviewers will challenge them. (Unit 5.5)

**Q12. A load-balancer architecture diagram, node-selection procedures and where data structures come in. (FinBox)** Clients → L4/L7 LB → server pool with **health checks**. Selection: **round robin** (circular index/queue), **weighted round robin** (weighted list/priority queue), **least connections** (a **min-heap or ordered set keyed by active connections**, updated on connect/close), **least response time** (EWMA latency per server), **IP hash/consistent hashing** (**hash ring = sorted array/balanced tree** with binary search for the next node; used for stickiness and cache locality), **random with power of two choices** (pick two random servers and choose the less loaded: near-optimal and O(1)). Discuss failures (remove unhealthy nodes, graceful draining), sticky sessions, the LB's own redundancy. (Unit 2.2; DBMS 9.7)

**Q13. Backend design for a given set of APIs: preprocessing incoming data, DB schema, keys, indexes, sessions, Redis, auth tokens. (FinBox)** Validate/normalize at the edge, queue heavy work, **idempotency keys**, surrogate primary keys, secondary indexes for access paths, constraints; **Redis sessions with TTL** or **JWT + refresh tokens**. (DBMS Unit 10.4; CN Unit 6.9)

**Q14. Design a database-consultancy website; a platform for artwork with comments/likes/recommendations; a travel-planning app. (Oracle)** Entities/schema, scoring or recommendation logic, UI flows and APIs, caching/CDN/object storage, scaling (replicas, sharding), and tech stack; travel app: `Trip`, `Place`, `Attraction`, `Review`, `Challenge/Tip` entities, user-generated content, search, recommendations from similar trips (collaborative filtering), moderation. (DBMS Unit 10) **Q15. Data pipeline from user events in a product to a client dashboard; async vs sync; databases; row vs column storage. (Atlassian)** Events → Kafka → stream/batch processing → columnar OLAP store/Parquet → cached query API → dashboard; ingestion async, queries sync over aggregates; OLTP row stores for operations, columnar for analytics; dedup, late events, schema evolution, multi-tenancy. (Unit 4.8; DBMS 9.8)

**Q16. Ingest a large number of incoming video frames and run real-time inference efficiently. (CloudPhysician)** Cameras/clients stream (RTSP/WebRTC) to an **ingest service** that **decodes and samples frames** (e.g. every n-th frame, resize), puts them on a **bounded queue/Kafka partitioned per camera** (keeps order per camera); **inference workers** with GPUs consume with **dynamic micro-batching** (batch frames to raise GPU utilization within a latency budget), run the model (Triton/TorchServe, TensorRT/quantization for speed), and write results (alerts, metadata) to a DB/stream. **Efficiency:** drop or skip frames under load (**real-time → freshness over completeness**), backpressure, **zero-copy/shared-memory buffers**, pinned memory, avoid Python overhead in the hot path, track **end-to-end latency (p95)**, autoscale workers by queue depth, store only events/clips (not every frame).

**Q17. Design a chess board system (classes). (Microsoft)** `Game` (players, turn, state, history), `Board` (8×8 `Cell` s), abstract `Piece` with subclasses (`King`, `Queen`, …) overriding `getValidMoves(board)` (**polymorphism**), `Move` (from, to, captured piece, promotion), `Player`, `MoveValidator` (check/checkmate/stalemate, castling, en passant), **Command/Memento** for undo, **Observer** for UI, move history in algebraic notation. (OOP Unit 13)

**Q18. Design the interview-scheduling system and write SQL for it. (SAP)** Entities and state machine, assignment by least-loaded interviewer, uniqueness constraints; SQL for "cleared exactly 2 rounds" and daily `LIMIT`. (Unit 5.8; DBMS Unit 10.1)

**Q19. Design entities, classes and APIs for the interview system; REST vs CRUD; how is Postman handled? (SAP)** REST maps resources to URIs and CRUD operations to HTTP verbs (`POST /students`, `GET /students/{id}`, `PUT`, `DELETE`); "CRUD" is the set of data operations, REST is the architectural style over HTTP. **Postman** is an API client for building requests, saving collections, environments (variables), tests/assertions and mock servers. (CN Unit 5.4)

### B. DevOps / Cloud questions

**Q20. Docker internals: the filesystem used by Docker images, the container lifecycle, how containers are isolated. (SAP) Layered read-only images merged by a union filesystem (`overlay2`) with a thin copy-on-write writable layer;** lifecycle `created → running → (paused) → stopped/exited → removed` (stop = SIGTERM then SIGKILL); isolation via **namespaces (PID, NET, MNT, UTS, IPC, USER)** for the view and **cgroups** for resource limits, plus seccomp/capabilities. (Unit 6.3)

**Q21. Kubernetes: pod lifecycle, deployments, Deployment vs StatefulSet, DNS in clusters, something you dislike. (SAP)** Unit 6.4: phases Pending/Running/Succeeded/Failed, probes, graceful termination; Deployments = rolling updates of interchangeable pods; StatefulSets = stable names, stable storage and ordered rollout; CoreDNS: `svc.ns.svc.cluster.local`, headless services for per-pod DNS; honest critique: **complexity/learning curve**.

**Q22. Explain Hadoop to a 5-year-old. (SAP)** The toy-block story: many friends each count their own box of blocks at the same time (Map), one friend adds the counts (Reduce), and spare copies of boxes protect against a friend leaving (HDFS replication). (Unit 6.8)

**Q23. AWS: how do you give different types of access to S3 buckets? Design VPC + security groups with atomic creation and rollback; PostgreSQL version migration with predefined intermediate steps. (SAP)** IAM policies, bucket policies, pre-signed URLs, Block Public Access, VPC endpoints; **saga with compensating deletes in reverse order** (or CloudFormation/Terraform); **BFS/Dijkstra over the allowed-upgrade graph** with backups and verification between steps. (Unit 6.5)

**Q24. What is cherry-picking in Git? Explain Git. What is sharding in MySQL/MongoDB? (SAP, Meltwater)** `git cherry-pick <sha>` re-applies the changes of a single commit onto the current branch as a new commit (hotfix/backport); Git = distributed content-addressed VCS with a commit DAG; sharding: DBMS Unit 9.3. (Unit 6.6)

**Q25. SDLC and leading a team with it. (Chubb)** Unit 6.7: phases, Agile/Scrum vs Waterfall, CI/CD, testing pyramid; for leading: requirements → design → sprints → CI/CD → testing → release → feedback; define "done", communicate risks.

## UNIT 8: More Expected Questions With Answers

### A. Design problems (core idea in 3–5 lines; then use the framework)

**E1. Design a distributed cache (Memcached/Redis cluster).** Consistent hashing with vnodes for sharding; replicas for HA; LRU/TTL eviction per node; client-side or proxy routing; hot-key mitigation (local cache, key replication); stampede protection; write policies; monitoring hit ratio.

**E2. Design YouTube/Netflix (video streaming).** Upload → object store → **transcoding pipeline** (queue + workers) into multiple resolutions/bitrates split into small **segments** (HLS/DASH) → **CDN** with **adaptive bitrate** streaming chosen by the client; metadata in a DB, recommendations offline, view counts via async aggregation; thumbnails/search separately.

**E3. Design Uber/ride hailing. Geospatial index** (geohash/quadtree/S2) of drivers updated by frequent location pings (in-memory store like Redis GEO); matching service finds nearby drivers and offers rides with timeouts; WebSocket for live updates; trip state machine; ETA/pricing services; payments (Unit 5.5); shard by city/geo cell.

**E4. Design a search autocomplete/typeahead. Trie** with top-k completions cached per node (or prefix → top-k in Redis), built offline from query logs (aggregated counts), refreshed periodically; client debouncing; shard by prefix; low latency via caching and CDN.

**E5. Design a web crawler.** Seed URLs → **frontier** (priority queues + per-host politeness/rate limits) → fetchers → parser → **dedup** (URL set via Bloom filter/hash, content hash) → store + new links; respect robots.txt, handle traps, distribute by host hash, DNS caching, retries.

**E6. Design Dropbox/Google Drive.** Split files into **chunks (e.g. 4 MB)** with hashes; **upload only changed chunks** (dedup/delta); metadata service (SQL) maps file → chunks; chunks in object storage; sync clients with a **notification channel** and conflict resolution (versions/copies); sharing/permissions; resumable uploads.

**E7. Design a seat/ticket booking system (BookMyShow) / hotel booking (double booking).** The critical section is **seat allocation**: use **row locks/transactions** (`SELECT ... FOR UPDATE`), or **optimistic versioning**, or a **temporary hold with TTL** (Redis lock/DB hold) during payment, then confirm or release; unique constraint on `(show, seat)` guarantees no double booking; queue flash-sale traffic (virtual waiting room).

**E8. Design a leaderboard. Redis sorted set** (`ZADD`, `ZREVRANGE`, `ZRANK`): O(log n) updates and rank queries; shard by game/season for scale; periodic persistence to the DB; top-N cached.

**E9. Design an e-commerce system (cart, inventory, orders).** Catalog (read-heavy, cached/search index), cart (Redis/DB per user), **inventory with strong consistency** (reserve stock atomically when the order is placed, release on timeout), order saga across services (payment, inventory, shipping), idempotent order creation, eventual consistency for recommendations/search.

**E10. Design a logging/metrics monitoring system.** Agents ship logs/metrics → **Kafka** → processors → time-series DB (Prometheus/Influx) and log store (Elasticsearch/Loki); downsampling/retention tiers; alert rules evaluated on streams; dashboards (Grafana); sampling for traces; high-cardinality control.

**E11. Design a unique ID generator.** Snowflake (timestamp + machine + sequence), handling clock moving backwards (wait/refuse), machine-id assignment via ZooKeeper, versus UUIDv7 or DB ranges. (Unit 3.4)

**E12. Design a pastebin/text-sharing service.** Like a URL shortener but with larger content in **object storage**, metadata (key, expiry, owner) in a DB, key generation service, TTL cleanup, caching, optional syntax highlighting and rate limiting.

### B. Concepts

**E13. Horizontal vs vertical scaling?** Vertical = bigger machine (simple, limited, SPOF); horizontal = more machines (needs stateless services, load balancing, sharding; practically unlimited).

**E14. Replication vs sharding?** Replication copies the **same** data to several nodes (availability, read scaling). Sharding splits **different** data across nodes (write/storage scaling). Real systems use both (each shard replicated).

**E15. How do you handle a cache outage / cache stampede / hot key?** Fall back to the DB with rate limiting and circuit breakers (protect the DB), warm caches, request coalescing/locks and TTL jitter, replicate or locally cache hot keys. (Unit 2.3)

**E16. What is eventual consistency? Give an example.** If no new updates occur, all replicas converge to the same value eventually; e.g. a like count or DNS update that appears at different times on different nodes. Acceptable when staleness is harmless.

**E17. Strong vs eventual consistency: when each?** Strong for money, inventory, uniqueness, locks; eventual for feeds, counters, recommendations, caches.

**E18. REST vs gRPC vs message queue between services?** REST for public/simple synchronous APIs; gRPC for low-latency internal calls and streaming; queues for async, decoupled, buffered workflows needing retries.

**E19. Synchronous vs asynchronous communication?** Sync: caller waits (simple, coupled, latency adds up, cascading failures). Async: caller continues, messages buffered (resilient, scalable, more complex: ordering, duplicates, eventual consistency).

**E20. How do you achieve zero-downtime deployments?** Rolling/blue-green/canary with health/readiness checks, connection draining, backward-compatible schema migrations (expand → migrate → contract), feature flags, quick rollback.

**E21. What is a circuit breaker, bulkhead, retry with backoff?** Fail fast after repeated errors (circuit breaker), isolate resource pools per dependency (bulkhead), retry transient failures with exponential delay and jitter, only for idempotent calls. (Unit 2.8) **E22. What does exactly-once delivery really mean?** Networks can't guarantee it; you get **at-least-once delivery plus idempotent processing (dedup by id)**, or transactional writes (Kafka transactions) for an exactly-once *effect*.

**E23. How would you design for 10× traffic?** Find bottlenecks with load tests and metrics; add caching/CDN; scale stateless tiers horizontally; replicas then sharding; queue and batch writes; async non-critical work; autoscaling; capacity plan; degrade gracefully.

**E24. How do you monitor a production system?** Logs, RED/USE metrics, distributed tracing, SLIs/SLOs with error budgets, alerts on user-visible symptoms, dashboards and runbooks, synthetic checks. (Unit 2.9)

**E25. Monolith vs microservices: which first?** Start with a well-structured **modular monolith**; split into services when team size, scaling needs or release independence justify the operational cost. (Unit 2.10)

**E26. What is service discovery and how does it work in Kubernetes?** Finding the current addresses of service instances; Kubernetes gives each Service a stable DNS name/virtual IP (CoreDNS + kube-proxy) that load-balances to ready pods; outside K8s use Consul/Eureka or client-side discovery.

**E27. Difference between a process, container and VM?** Process = a program in execution; container = a process (tree) isolated with namespaces/cgroups sharing the host kernel; VM = full guest OS on a hypervisor. (Unit 6.2)

**E28. Docker image vs container? CMD vs ENTRYPOINT?** Image = immutable layered template; container = running (or stopped) instance with a writable layer. ENTRYPOINT = fixed executable; CMD = default arguments (overridable at `docker run`).

**E29. Liveness vs readiness probes?** Liveness failure → the container is restarted; readiness failure → the pod is removed from the Service's endpoints (no restart).

**E30. Git merge vs rebase vs cherry-pick?** Merge joins histories (merge commit); rebase replays commits on a new base (linear, rewrites history); cherry-pick copies a single commit's changes onto the current branch. (Unit 6.6)

### C. A 30-minute answer template (memorize)

1. **0–5 min:** clarify functional + non-functional requirements; state assumptions; core features only.
2. **5–8 min:** back-of-the-envelope: users, QPS, storage, bandwidth; read/write ratio.
3. **8–11 min:** API and data model; SQL vs NoSQL and the partition key.
4. **11–20 min:** draw the high-level diagram and walk the main read and write paths (LB → services → cache → DB/queue).
5. **20–28 min:** deep-dive 1–2 hard areas the interviewer cares about (sharding/hot keys/consistency/fan-out/failures/ID generation).
6. **28–30 min:** bottlenecks, SPOFs, monitoring, security, next steps, and the trade-offs you made.

**Always say:** what you're optimizing for, what you gave up, and **what you would measure** to know it works.

*End of the System Design and Cloud/DevOps notes, PYQs and expected questions.*

---

## 🧩 Visual Guide: Architectures and Diagrams

### V.1 The standard scalable web architecture (draw this first in any HLD round)

```
 Users ──> DNS ──> CDN (static assets, edge cache)
             │
             v
       [ Load Balancer ]  (L4/L7: round robin, least connections, consistent hashing; health checks)
        /      |      \
   [App 1] [App 2] [App 3]    stateless services (sessions in Redis), autoscaled
      │  \     |     /  │
      │   [ Cache: Redis ]    cache-aside: read cache -> miss -> DB -> populate (TTL)
      │          │
      │   [ DB primary ] ──replication──> [ read replicas ]     sharded by key when large
      │
      └──> [ Message queue: Kafka/RabbitMQ ] ──> [ workers ] (emails, notifications, analytics)
                                                      │
                                              [ Object store S3 ] [ Search: Elasticsearch ]
 Cross-cutting: API gateway (auth, rate limit), observability (logs, metrics, traces), CI/CD
```

### V.2 Consistent hashing with virtual nodes (SAP, Oracle, Mathworks)

```
                 0 / 2^32
              A1 *       * B2           keys hash onto the ring and go CLOCKWISE to the next node
          C2 *               * A2       virtual nodes (A1, A2, ... per physical server) spread load evenly
            *       ring       *        adding/removing a server moves only ~1/N of the keys
          B1 *               * C1       (vs hash % N, which remaps almost everything)
              k1 ->  * A3               replication: store each key on the next R distinct servers
```

### V.3 Kafka architecture (Navi, Mathworks managerial, Flipkart)

```
 Producers ──> Topic "orders"  (append-only, partitioned, replicated log)
               ├─ Partition 0: [0][1][2][3][4] ...   leader on broker 1, followers on 2,3 (ISR)
               ├─ Partition 1: [0][1][2] ...          leader on broker 2
               └─ Partition 2: [0][1][2][3] ...       leader on broker 3
                       │ key -> partition (same key = same partition = ordered)
                       v
 Consumer group "billing": C1 <- P0, C2 <- P1, C3 <- P2   (one consumer per partition per group)
 Consumer group "analytics": reads the SAME data independently, own offsets
 Offsets committed per (group, partition); retention by time/size; KRaft (or ZooKeeper) for metadata
```
**Why Kafka (what problem it solves):** decouples producers from consumers, absorbs traffic spikes (buffer), lets many independent consumers replay the same event stream, scales horizontally via partitions, durable (replicated log). Guarantees: ordering within a partition; at-least-once by default, exactly-once with idempotent producers + transactions. **vs RabbitMQ:** RabbitMQ is a broker that pushes and deletes messages after ack (task queues, routing); Kafka is a log retained for replay and high throughput streaming.

### V.4 Kubernetes architecture (SAP Gardener role: pod lifecycle, Deployment vs StatefulSet)

```
 CONTROL PLANE                                   WORKER NODE (many)
 ┌─────────────────────────────────┐            ┌────────────────────────────────────┐
 │ kube-apiserver  <- kubectl      │<──────────>│ kubelet (starts/monitors pods)     │
 │ etcd (cluster state, Raft)      │            │ kube-proxy (Service networking)    │
 │ scheduler (pod -> node)         │            │ container runtime (containerd)     │
 │ controller-manager (Deployment, │            │  ┌─Pod──────────┐ ┌─Pod──────────┐  │
 │  ReplicaSet, node controllers)  │            │  │ app container│ │ app + sidecar│  │
 └─────────────────────────────────┘            │  └──────────────┘ └──────────────┘  │
                                                └────────────────────────────────────┘
 Deployment -> ReplicaSet -> Pods (identical, replaceable)      Service = stable IP/DNS + load balancing
 StatefulSet -> pod-0, pod-1 (stable names, ordered start, own PersistentVolume each)
```
- **Pod lifecycle:** Pending (scheduled, pulling images) → Running → Succeeded/Failed (Unknown if node lost); container states Waiting/Running/Terminated; probes: **liveness** (restart if failing), **readiness** (remove from Service endpoints), **startup**; on delete: SIGTERM → `terminationGracePeriodSeconds` → SIGKILL; restart policy Always/OnFailure/Never; CrashLoopBackOff when it keeps failing.
- **Deployment vs StatefulSet:** Deployment for stateless apps (interchangeable pods, random names, rolling updates); StatefulSet for databases/queues (stable network identity, ordered rollout, per-pod persistent storage).
- **One thing people dislike about Kubernetes:** steep complexity/YAML sprawl and operational overhead for small apps; networking/debugging is hard.

### V.5 Raft consensus in one picture (SAP: "raft algorithm, consensus mechanisms")

```
 states: Follower --(election timeout)--> Candidate --(majority votes)--> Leader
 term 5: Leader L receives client write x=3
   L appends to its log -> AppendEntries to followers -> majority ack -> COMMIT -> apply -> reply
   Followers that lag are repaired by the leader (log matching property)
 Leader dies -> no heartbeats -> a follower times out (randomized 150–300 ms), becomes candidate,
   term 6, requests votes; voters grant only if candidate's log is at least as up-to-date
 Needs a majority: 2f+1 nodes tolerate f failures.  Used by etcd, Consul, CockroachDB.
```
**Why consensus?** So replicas agree on the same sequence of operations despite crashes and network delays (leader election, configuration, distributed locks). Paxos is the classic theory; Raft is designed to be understandable.

### V.6 Rate limiter (Typeface, Viraj)

```
 Sliding-window log (per user):   deque<timestamp>; on request at t: pop while front <= t - window;
                                  if size < limit(userTier) -> push t, ALLOW else DENY
 Token bucket (most common):      tokens refill at rate r up to capacity b; request takes 1 token;
                                  allows bursts up to b, smooth average r
 Fixed window counter:            count per (user, minute) in Redis INCR + EXPIRE; simple, burst at edges
 Distributed: Redis + Lua script (atomic), limits per user/IP/API key, return HTTP 429 + Retry-After
```
```cpp
class RateLimiter {                                     // premium: 50 / window, normal: 20 / window
    std::unordered_map<std::string, std::deque<long long>> log_;
    std::unordered_map<std::string, int> limitOf_;      // tier config injected: STRATEGY-friendly
    long long window_;
public:
    RateLimiter(long long windowMs, std::unordered_map<std::string,int> tierLimits)
        : limitOf_(std::move(tierLimits)), window_(windowMs) {}
    bool allow(const std::string& user, const std::string& tier, long long now) {
        auto& q = log_[user];
        while (!q.empty() && q.front() <= now - window_) q.pop_front();
        if ((int)q.size() >= limitOf_[tier]) return false;
        q.push_back(now); return true;
    }
};
```

### V.7 Expiring map / TTL cache (SAP: thread-safe ExpiringMap with high throughput)

```
 put(k, v, ttl):  map[k] = (v, now + ttl);  push (expireAt, k) into a min-heap (or timing wheel)
 get(k):          lookup; if expired -> delete lazily and return null
 cleaner thread:  while heap.top().expireAt <= now: if map[k].expireAt matches -> erase  (skip stale)
 Thread safety:   striped locks (N shards, each with its own mutex + map) or a concurrent hash map;
                  readers use shared_mutex; avoid one global lock for throughput
 Memory-constrained: cap size + LRU eviction; timing wheel = O(1) scheduling of expiries
```

### V.8 Producer–consumer chip interface with a bottleneck link (Qualcomm)

```
 [Memory] --fast--> [Producer thread / DMA] --> [ bounded ring buffer (N slots) ] --> slow link --> [Chip]
                                                   ^ head (write)      tail (read)
 Producer blocks (or applies back-pressure) when the buffer is full; consumer blocks when empty.
 Two semaphores (empty = N, full = 0) + a mutex, or condition variables; DMA moves data without
 the CPU; batch transfers to amortize per-transfer overhead; double-buffering lets the producer
 fill one buffer while the link drains the other.
```

### V.9 Notification / WhatsApp-style messaging (Apple)

```
 Sender ──WebSocket──> Chat server ──> message store (Cassandra: partition by chat_id, sort by time)
                          │  recipient online? (presence service in Redis: user -> gateway server)
                          ├─ yes: route to recipient's gateway ──WebSocket──> Recipient  (ack: ✓✓)
                          └─ no : push via APNs/FCM; deliver on reconnect from the store
 Group message: fan-out to every member (write per member inbox or read from group log)
```

### V.10 Payment system essentials (Navi: grilled by a Zomato payments engineer)

```
 Client ─(idempotency key)─> Payment service ─> create PAYMENT(id, status=PENDING) in DB
                                  │ call PSP/bank (Razorpay/Stripe) with the same idempotency key
                                  ├─ success webhook -> status=SUCCESS -> emit event -> order service
                                  ├─ failure         -> status=FAILED
                                  └─ timeout/unknown -> keep PENDING; RECONCILE by polling PSP / daily
                                                         settlement files; never double-charge
 Ledger: double-entry, append-only; amounts in integer paise; state machine with allowed transitions
```

## ➕ Gaps Filled: Seniors' Questions

- **How to scale a coordinator managing clusters across zones (SAP):** don't make it a single point: run replicas with leader election (Raft/etcd lease), shard responsibility (each coordinator owns a set of clusters via consistent hashing), keep state in a replicated store, make operations idempotent and reconcile-based (desired vs actual state, like Kubernetes controllers), use per-zone agents that act locally and report up, fence stale leaders with epochs/terms.
- **Scheduling for resource-constrained environments, max utilization, no starvation (SAP):** multi-level feedback queue or weighted fair queuing; bin-packing for placement (best-fit decreasing); **aging** raises priority of waiting jobs (no starvation); admission control + back-pressure; preemption for priority classes.
- **Resource manager that is fail-proof (Shreyansh):** leases with expiry for allocations (resources return automatically if a client dies), heartbeats, write-ahead log/replicated state, idempotent APIs, retries with exponential backoff and jitter, timeouts and circuit breakers.
- **Load balancer node-selection strategies (Finbox):** round robin (array index mod n), weighted round robin, least connections (min-heap keyed by active connections), least response time, IP/consistent hashing (sticky sessions; hash ring = sorted map + binary search), power-of-two-choices (pick 2 random, choose less loaded: near-optimal, O(1)).
- **Async request handling and consistency across services (Navi):** accept request → return 202 + job id → queue → worker → status endpoint/webhook; cross-service consistency with the **saga** pattern (local transactions + compensating actions), **outbox pattern** (write event in the same DB transaction, relay publishes it), idempotent consumers, eventual consistency.
- **Converting a project to cloud-native (Navi):** containerize (Docker), 12-factor config via env, stateless services + managed DB/cache, Kubernetes deployment with health probes and autoscaling, CI/CD, centralized logging/metrics/tracing, secrets manager.
- **Logging and metrics after deployment (Navi):** structured logs with request ids (ELK/Loki), metrics (RED: rate, errors, duration; USE: utilization, saturation, errors) in Prometheus/Grafana, distributed tracing (OpenTelemetry/Jaeger), alerts on SLOs (p99 latency, error rate).
- **Hadoop to a 5-year-old (SAP):** "If you have to count all the Lego pieces in a huge pile, you split the pile among many friends (HDFS stores pieces of data on many computers), each friend counts their part (Map), and then one friend adds up everyone's counts (Reduce)."
- **Data pipeline: Jira user events → client dashboard (Atlassian DE):** events → Kafka (async ingestion) → stream processing (Flink/Spark) for aggregates → data lake in **Parquet** (columnar) + warehouse (Snowflake/BigQuery) → serving store for dashboards (pre-aggregated tables, OLAP like Druid/ClickHouse) → dashboard API with caching. Sync APIs only for small, user-facing reads.
- **PostgreSQL version X → Y migration with intermediate versions (SAP):** model versions as a graph (edges = allowed upgrade steps), run BFS for the shortest upgrade path (Dijkstra if steps have different costs/downtime).
- **Design a database-consultancy website / interview-scheduling system (Oracle, SAP):** gather requirements → entities (User, Requirement, Recommendation, Tool / Candidate, Interviewer, Round, Slot, Result) → APIs → DB schema with keys and indexes → UI flows → scale-out plan (read replicas, cache, queue for notifications).
- **SDLC (CHUBB):** requirements → design → implementation → testing → deployment → maintenance; models: waterfall, iterative, **agile/Scrum** (sprints, standups, retrospectives), DevOps (continuous integration and delivery). Leading a team: clear requirements and milestones, task breakdown, code reviews, CI, regular demos and feedback.
- **Git cherry-pick and merge conflicts (SAP, Meltwater):** `git cherry-pick <sha>` applies one commit's changes onto the current branch as a new commit (hotfix to a release branch). A **merge conflict** happens when both branches changed the same lines; git does a 3-way merge using the common ancestor, marks conflicts (`<<<<<<< ======= >>>>>>>`), you resolve, `git add`, and commit. **git diff** is computed with the Myers algorithm (shortest edit script = LCS-based).
- **Fuzzy logic in real systems (Qualcomm GenAI):** reasoning with degrees of truth (0–1) instead of true/false: washing machines (load/dirt → wash time), air conditioners and camera autofocus/auto-exposure, anti-lock brakes, battery charging control.
