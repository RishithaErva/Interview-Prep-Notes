[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Dynamo-Inspired Key-Value Store – Interview Prep.pdf](<Dynamo-Inspired Key-Value Store – Interview Prep.pdf>)

# Dynamo-Inspired Key-Value Store – Interview Prep

### How to use this doc

This project is a replicated key-value store modelled on Amazon's Dynamo: 5 nodes, 3 replicas per key on a consistent-hash ring, client-chosen read and write quorums (R, W), vector clocks, siblings or last-writer-wins, read repair, anti-entropy, tombstones, a durable log, and a network shim that injects delays and partitions. It is written from your code, `docs/API.md` and the Team 46 report.

It is the best project you have for **distributed systems and system design** rounds. Your seniors were asked, from projects like this: "which two CAP properties does your system keep, and why?" (SAP), "what metrics would you watch after deployment?" and "if forced, how would you prioritise differently?" (Navi), "explain consistent hashing with virtual nodes and replication" (SAP), "sharding vs partitioning, load balancers" (Oracle). All of that is here.

**It was a team project of three** (Jagadish Kollu, Erva Rishitha, a third teammate). The repo splits ownership as Person A (vector clocks, storage, policies, partition and crash tests), Person B (ring, network shim, server, coordinator) and Person C (client library and experiments). The repo does not say which letter is which person. Know which one was yours, lead with it, and be able to explain the rest.

#### Suggested resume bullets

- Built a Dynamo-style replicated key-value store in Python (asyncio, aiohttp): consistent hashing with virtual nodes, N = 3 replicas, per-request read and write quorums, client-ID vector clocks with sibling reconciliation or last-writer-wins, read repair and digest-based anti-entropy.
- Added fault injection (partitions, delays) and measured the consistency trade-off over 7 quorum settings: 0 stale reads in 13,555 checked reads when R + W > N, against 11% (22% during a partition) for R = W = 1.
- Showed that last-writer-wins lost 52 to 67% of concurrent updates while sibling reconciliation lost none; added tombstone deletes and an append-only log so a killed node recovers and catches up with no client reads.

### The pitch

#### 30 seconds

"We built a small version of Amazon's Dynamo: a key-value store where every key lives on three of five nodes, and the client chooses per request how many replicas must answer a read (R) and acknowledge a write (W). Every version carries a vector clock, so when two clients write concurrently the store keeps both and lets the client merge them, instead of silently losing one. Then we measured the trade-off: with R + W greater than 3 we saw zero stale reads in over 13,000 checks, even during a partition; with R = W = 1, about 11% of reads were stale, but it stayed available everywhere."

#### 2 minutes (add in order, stop when interrupted)

1. **Problem.** A replicated store must choose what to do when replicas are slow or cut off: wait for many (fresh but slow, fails in partitions) or few (fast, available, but possibly stale and conflicting). Dynamo lets the application choose. We built it to measure that choice.
2. **Placement.** Consistent hashing with 64 virtual nodes per node; a key's replicas are the first 3 distinct nodes clockwise.
3. **Quorums.** Any node coordinates: it sends to all 3 replicas in parallel and answers after R or W replies; the rest continue in the background. It fails fast when the quorum becomes impossible.
4. **Versions.** Vector clocks keyed by **client ID** detect concurrent writes. Concurrent versions are kept as siblings with a merged context; the client reconciles and writes back. Or the cluster can use last-writer-wins.
5. **Convergence.** Read repair on every GET; anti-entropy (digest exchange every second) for keys nobody reads; tombstones for deletes; optional append-only log for crash recovery.
6. **Testing the claims.** A network shim injects delays and symmetric partitions. Automated tests partition the cluster, write on both sides, heal, and check the declared rule (20/20 pass); kill a node and check recovery (4/4 pass).
7. **Results.** R + W > N: 0 stale reads. R = W = 1: 11% (22% in a partition). Median latency about 16 / 30 / 43 ms for 1 / 2 / 3 replies. LWW lost 52 to 67% of concurrent updates; siblings lost none.

#### Why this project, if asked

It was the Distributed Systems major project (topic: Dynamo-inspired store with configurable consistency). What made it interesting was that every textbook claim (quorum overlap, vector clocks, LWW losing data) could be turned into a measured number.

### Architecture and request flows

Five identical node processes (n1 to n5, ports 8001 to 8005). No master: any node can coordinate any request. Everything between nodes passes through the network shim, so delays and partitions can be injected.

request path · one write with W = 2

The gap between the W-th acknowledgement and the last one is exactly what makes stale reads possible when R + W ≤ N.

#### Each component

| Part | File | Job |
|---|---|---|
| Ring | ring.py | MD5 ring, 64 virtual nodes per node, preference list = first 3 distinct nodes clockwise |
| Coordinator | coordinator.py | Quorum GET / PUT / DELETE, fail fast, read repair, anti-entropy |
| Store | storage.py | Per-key set of concurrent versions (siblings), tombstones, durable log, digests |
| Vector clock | vclock.py | Compare, merge, increment; actor = client ID |
| Policies | policies.py | siblings (return all) or lww (max of timestamp, coordinator, clock) |
| Server | server.py | aiohttp routes: client /kv , internal /internal , fault injection /admin |
| Shim | network_shim.py | All node-to-node traffic; random delay; symmetric partitions via an X-From-Node header |
| Client | client/client.py | R and W settings, context handling, client rules 1 to 4, reconcile() |

#### GET with R = 2

1. The coordinator sends `GET /internal/replica/{key}` to all 3 replicas.
2. Once 2 reply, it **reconciles**: drops every version that another returned version descends from, keeping only pairwise-concurrent ones.
3. **Context** = merge of all their clocks (computed before the policy, so the client's next write supersedes everything it was shown).
4. Apply the policy: all siblings, or the single LWW winner. Remove tombstones from what is shown.
5. In the background, wait (up to the timeout) for the third reply too, then send each replica only the versions it is missing: **read repair**.

#### Read-modify-write by a client (how siblings get resolved)

1. `GET cart` → two siblings: {milk} with clock {c1:1} and {eggs} with {c2:1}; context {c1:1, c2:1}.
2. The application merges: {milk, eggs}.
3. `PUT cart` with that context and its own client ID c3 → new clock {c1:1, c2:1, c3:1}, which descends from both siblings and replaces them on every replica.

#### A partition, end to end (your automated test)

1. Write v0 with W = 3, so all three replicas agree.
2. Partition so replica c is alone and a, b are with the other two nodes.
3. On c's side: R = 2 and W = 2 fail (only one replica reachable); R = 1 read works; write v2 with W = 1 succeeds.
4. On the majority side: R = 2 read sees v0; write v1 with W = 2 succeeds.
5. Heal. R = 3 read returns **both** v1 and v2 as siblings (siblings policy) or only v1 (LWW: larger timestamp).
6. Check via `/admin/state` that read repair made all three replicas hold the same versions.
7. Reconcile (or overwrite under LWW); exactly one version remains everywhere. 20 of 20 checks passed across both policies.

#### Crash recovery test

Write 20 keys with W = 3; kill one node with SIGKILL; overwrite every key with W = 2 while it is down; restart it. It reloads its own log, and anti-entropy delivers all 20 missed writes without a single client read. 4 of 4 checks passed.

### Concept 1: Partitioning with consistent hashing

#### The problem with hash mod N

The obvious way to spread keys over servers is `server = hash(key) mod N`. Add or remove one server and N changes, so almost **every** key moves (for N = 5 → 6, about 5 in 6 keys). In a storage system, moving data is expensive, and a crashed node would reshuffle the whole cluster.

#### Consistent hashing

1. Map the hash space onto a **ring**. You use MD5, giving a 128-bit ring (0 to 2¹²⁸ − 1).
2. Each node is placed on the ring by hashing its name.
3. A key is hashed onto the ring, then you **walk clockwise**; the first node you meet owns the key.
4. When a node joins or leaves, only the keys between it and its predecessor move: about **1/N** of all keys, not nearly all of them.

**Replication on the ring:** keep walking clockwise and collect the first **N = 3 distinct physical nodes**: that is the key's **preference list**. Nodes further along the walk are fallbacks (Dynamo uses them for sloppy quorums; you deliberately do not).

Lookup is a **binary search** over the sorted ring positions (`bisect_right`), O(log V) for V virtual nodes total.

#### Virtual nodes

With one point per node, five random points split the ring very unevenly: one node can own several times the range of another. Also, when a node fails, its whole range lands on a single neighbour.

With **64 virtual nodes** per physical node (hash `"n1#vn0"`, `"n1#vn1"`, ...), each node owns 64 small arcs scattered around the ring:

- Load evens out (more points = closer to an even split, roughly as the variance falls with more samples).
- When a node fails, its load spreads across **all** the others instead of one neighbour.
- Heterogeneous hardware: give a bigger machine more virtual nodes.

That is why the preference list must collect **distinct physical** nodes: two adjacent virtual nodes can belong to the same machine, and two copies on one machine is not replication.

#### Why MD5 here

It is used for spreading keys evenly, not for security, so speed and uniformity matter and collision resistance does not. Production systems often use faster non-cryptographic hashes (MurmurHash in Cassandra, xxHash).

#### Partitioning vs sharding vs replication (Oracle asked a senior)

- **Partitioning:** splitting data into pieces. Horizontal partitioning splits rows (keys); vertical splits columns.
- **Sharding:** horizontal partitioning across **different machines**. Your ring shards keys across 5 nodes.
- **Replication:** keeping **copies** of the same piece on several machines (N = 3), for availability and durability.
- Your system does both: each key is in one shard (its arc), and that shard is replicated on 3 nodes.

#### Alternatives

- **Range partitioning** (Bigtable, HBase, Spanner): keys sorted into ranges; efficient range scans, but hot ranges need splitting.
- **Rendezvous (highest random weight) hashing:** score every node per key, pick the highest; no ring, equally minimal movement.
- **Jump consistent hash:** tiny and fast, but nodes can only be added or removed at the end.
- Dynamo itself later moved to **fixed equal-sized partitions** assigned to nodes, to simplify bootstrapping and archiving.

#### Load balancers (Oracle asked)

A load balancer spreads client requests over servers (round robin, least connections, consistent hashing for sticky sessions), and removes unhealthy servers using health checks. In your store, any node can coordinate, so a load balancer in front of the five nodes would work directly; your experiments instead let clients pick a random node. Dynamo also offers **partition-aware clients** that send each request straight to a replica of the key, saving one hop.

### Concept 2: Quorums, replication and CAP

#### Quorum overlap: why R + W > N gives fresh reads

N replicas hold a key. A write is acknowledged once W of them store it; a read returns once R of them answer. If **R + W > N**, any set of R replicas and any set of W replicas must share at least one replica (pigeonhole: R + W items placed into N slots must collide). So every read contacts at least one replica that has the latest acknowledged write, and reconciliation picks it (its clock descends the older ones).

For N = 3: (2, 2), (1, 3), (3, 1), (3, 3) are **strict**; (1, 1), (1, 2), (2, 1) are not. Your measurement: 0 stale reads in 13,555 checked reads for every R + W > N setting, including during a partition.

**Careful wording:** R + W > N guarantees a read sees the latest write *acknowledged before the read started*. It is not linearizability: a write still in progress can be seen by one read and missed by the next, failed writes can still be partially applied, and concurrent writes produce siblings. Dynamo-style quorums give strong-ish reads, not a single global order.

A second classical condition, **W > N/2**, guarantees two writes overlap (no two conflicting writes both reach a majority). You do not need it because vector clocks keep concurrent writes as siblings instead of requiring a single order.

#### Your coordinator's algorithm, in detail

- **Fan out to all N, wait for the first R or W.** Sending to all and taking the fastest gives lower latency than contacting exactly R or W (the slowest of those would decide). Cost: more messages.
- **Never cancel the remaining sends.** The write keeps propagating to all replicas. This is what makes R = W = 1 only *sometimes* stale (11%), not always.
- **Fail fast:** if so many replicas have already failed that the quorum is now impossible (3 − failed < W), return 503 immediately. Measured: failed requests returned in about 1 ms instead of waiting the 1 s timeout.
- **Failed writes may still land.** A W = 2 write that got only one ack returns an error, but that one replica keeps it. Dynamo behaves the same: an error does not mean "no effect". Your partition test saw this and handles it correctly.
- **Latency:** a request's time is the time of the R-th (or W-th) fastest reply. With injected delays uniform in 5 to 50 ms each way, medians were about 16, 30 and 43 ms for 1, 2 and 3 replies: waiting for the 2nd or 3rd of three random delays costs more, which is order statistics.

#### Strict vs sloppy quorum and hinted handoff

- **Strict (yours):** only the key's own 3 replicas count.
- **Sloppy (Dynamo):** if a replica is unreachable, write to the next healthy node on the ring instead, with a **hint** saying "this belongs to n3". When n3 recovers, the hint is handed back (**hinted handoff**). Writes stay available during failures ("always writable" for the shopping cart).
- **Why you did not:** with a sloppy quorum, a W = 2 write might land on two fallback nodes while a later R = 2 read contacts the real replicas: R + W > N no longer guarantees overlap, and that guarantee was what the experiments set out to measure.

#### CAP, applied to your store

During a **network partition** a replicated system must choose between **Consistency** (every read sees the latest write) and **Availability** (every request to a working node gets a non-error answer). Partitions happen, so the real choice is C or A *while partitioned*.

Your store lets the **client choose per request**:

- **(2, 2):** consistent (0 stale reads in a partition), but on the minority side both reads and writes fail → behaves **CP**.
- **(1, 1):** available on both sides, but 22.3% stale reads during a partition and conflicting writes on both sides → behaves **AP**; vector clocks then keep both sides' writes as siblings.
- **(1, 3) / (3, 1):** consistent; push all unavailability onto writes or onto reads.

SAP asked a senior "which two CAP properties does your system keep?": the honest answer is "it is tunable; Dynamo's default (and the shopping-cart use case) is AP, and with R + W > N our store gives up availability on the minority side to keep reads fresh".

**PACELC** adds the normal case: if Partition, choose A or C; **Else**, choose **Latency** or **Consistency**. Your latency results show the "else" trade-off directly: (2, 2) costs about 30 ms, (1, 1) about 16 ms.

#### Availability, measured

All 56 measured cases matched one rule: **an operation succeeds if and only if the side the client is on can reach at least R (or W) replicas.** With one replica cut off: (2, 2) works on the majority side, fails on the minority side; R = 3 or W = 3 fails everywhere; only (1, 1) works everywhere.

#### Consistency models, so you can place yours

| Model | Guarantee | Example |
|---|---|---|
| Linearizable | Every operation appears to take effect at one instant between its start and end | etcd, ZooKeeper writes, Spanner |
| Sequential | All see one order, consistent with each client's order |  |
| Causal | Causally related writes are seen in order; concurrent ones in any order | COPS; what vector clocks track |
| Read-your-writes | A client sees its own writes | Your client rule 4 |
| Eventual | If writes stop, replicas converge | Dynamo, your (1, 1) |

Your store: eventual consistency with tunable quorum reads, plus read-your-writes enforced by the client library.

### Concept 3: Vector clocks, siblings and conflict resolution

#### Why physical time is not enough

Machines' clocks drift and can jump (NTP corrections), so "the later timestamp wins" can pick the wrong write. More fundamentally, two writes made without knowing about each other have **no** true order. A store needs to know whether one write *saw* another, not which happened first on a wall clock.

**Happened-before** (Lamport 1978): a → b if a and b are in the same process in that order, or a is a send and b its receive, or via a chain of these. If neither a → b nor b → a, they are **concurrent**.

**Lamport clocks** (one counter, max + 1 on receive) guarantee a → b implies L(a) < L(b), but not the reverse: you cannot tell concurrent from ordered. **Vector clocks** can.

#### Vector clocks

A map from actor to counter, e.g. {c1: 2, c2: 1}.

- **Increment:** the actor making a write adds 1 to its own entry.
- **Merge:** pointwise maximum (used for the read context).
- **A descends B** if A[i] ≥ B[i] for every actor i: A has seen everything B had.
- **Compare:** equal; A after B; A before B; or **concurrent** (neither descends the other).

Example: start {c0:1}. Client c1 writes on one side of a partition: {c0:1, c1:1}. Client c2 writes on the other: {c0:1, c2:1}. Each descends {c0:1} but not each other: concurrent, both kept. Reconciled by c3: {c0:1, c1:1, c2:1, c3:1}, which descends both and replaces them. This is exactly the output of your partition test.

#### The store's rule (siblings)

Per key, each replica keeps a set of **pairwise concurrent** versions. When a version arrives:

1. If a stored version already descends it → it is old or a duplicate: ignore.
2. Otherwise drop every stored version it descends, then add it.

The same function reconciles replies from R replicas. Because it only uses "descends", applying versions in any order, any number of times, gives the same result: replication, read repair and anti-entropy can never lose a concurrent version.

The **context** returned with a GET is the merge of all sibling clocks. The client sends it back with its PUT, so the new version descends everything the client was shown, and replaces it.

#### Your key design decision: actor = client ID, not node ID

The Dynamo paper increments the **coordinating node's** entry. Problem: clients X and Y both read {A:1} and write concurrently through the same coordinator A. X's write gets {A:2}, Y's gets {A:3}. Now {A:3} descends {A:2}, so X's update is **silently discarded**, although the writes were concurrent.

Your fix: the actor is the **client ID**. X writes {A:1, X:1}, Y writes {A:1, Y:1}: correctly concurrent. Your proposal had planned **dotted version vectors** (the published fix, used in Riak), which keep node-ID actors but attach a "dot" identifying each write; client-ID clocks solve the same problem with less code.

Costs you must name:

- **Clock size grows with the number of clients** that ever wrote the key. Dynamo trims clocks above about 10 entries (which can, rarely, lose causality information); with many clients you would need pruning or DVVs.
- **Correctness depends on the client behaving,** hence the four client rules.

#### The four client rules, and the bug behind each

1. **One client ID = one sequential actor.** Two in-flight writes with the same ID would get the same clock and one would be dropped as a duplicate. The client serialises its writes with a lock.
2. **Unique ID per process run** (random suffix). A restarted client reusing an old ID would restart its counter at 1, and its new writes would look older than its old ones.
3. **Track your own clock per key.** Without it, two blind writes from c1 both get {c1:1}; the replica treats the second as a duplicate and silently drops it (you have a unit test that shows this). With it, each write includes the previous one's clock, so it supersedes it.
4. **Read-your-writes.** With R + W ≤ N, a read can miss the client's own last write. Because of rule 3, the client's next write would then supersede that write *without including its content*: a lost update. The client remembers its last written version and adds it back if a read missed it. Measured: with rule 4 off, siblings lost 7 of 300 updates (2.3%) at R = W = 1; with it on, 0 (it added the client's own write back 74 times).

This is a strong interview story: "we found a lost-update bug with our own experiments, traced it to an interaction between two rules, and fixed it in the client".

#### Last-writer-wins (LWW)

Pick the version with the largest (timestamp, coordinator ID, clock): every replica and every read picks the same winner. Simple for applications (always one value), but:

- **It throws away concurrent updates.** Measured: 52 to 67% of acknowledged updates lost when four clients updated one key concurrently (siblings: 0%).
- **Clock skew:** timestamps come from the coordinator's wall clock. On one machine all nodes share a clock; on real machines a node whose clock runs fast wins every conflict, even with older data.
- It is fine when the newest value really is the only one that matters (a user's latest profile photo, a sensor's last reading). Cassandra uses LWW per column.
- In your store, replicas still keep all siblings even under LWW; the policy only decides what a read shows.

#### Better than both: CRDTs

**Conflict-free replicated data types** are structures whose merge is automatic and always correct: a grow-only counter (each replica counts its own increments; merge = max per replica; value = sum), an OR-set (add-wins set, ideal for a shopping cart), registers with defined rules. Riak and Redis Enterprise offer them. A great "what would you add?" answer: "for the cart workload, an OR-set CRDT would remove the need for application-side reconciliation."

### Concept 4: Convergence, deletes, durability and fault injection

#### Read repair

After answering a GET, the coordinator keeps waiting (in the background, up to the timeout) for the replies it did not need, reconciles everything, and sends each replica **only the versions it is missing** (a version is missing if none of that replica's versions descends it). Cheap, and it fixes keys exactly when they are used. Limit: keys that are never read never get repaired.

#### Anti-entropy

Every second, each node sends every other node a **digest** (a hash of the sorted sibling set) for every key they both replicate. The receiver replies with its versions of keys whose digest differs or that the sender lacks, plus the keys it wants; the sender then sends those in a batch. Both sides merge with the normal sibling rule, so anti-entropy can never lose a concurrent version. Partitioned peers are skipped and retried next round. Your crash test showed it working: a restarted node received all 20 missed writes with no client reads.

**Merkle trees (what Dynamo actually does, and the scaling answer):** build a hash tree over each key range: leaves are key hashes, each parent hashes its children. Two replicas compare roots; if equal, the whole range matches with one message. If not, descend only into differing children. Traffic grows with the number of **differences**, not the number of keys. Your scheme sends one digest per shared key every second: fine for a demo, but O(keys) per round. Also: you sync with every peer every second (n × (n − 1) exchanges); at scale you would pick one random peer per round, like gossip.

#### Deletes and tombstones

If a delete simply removed the key, a replica that missed the delete would still have the old value, and read repair or anti-entropy would **resurrect** it everywhere. So a DELETE writes a **tombstone**: a version with `deleted: true`, the same clock rule as a PUT, replicated like any write. GETs never show tombstones, but their clocks stay in the context, so:

- a later PUT with that context supersedes the tombstone (the key comes back intentionally);
- a write **concurrent** with the delete stays visible (the delete did not see it). "Add wins".

Tombstones are never garbage-collected in your store. Real systems remove them after a grace period long enough for every replica to have seen them (Cassandra's `gc_grace_seconds`, 10 days by default); a replica down longer than that must be rebuilt, or deleted data can come back.

#### Durability: the append-only log

With `--data-dir`, each node appends every change as one JSON line to its log **before** acknowledging it. On startup it replays the log, skipping a torn last line left by a crash, then **compacts** it: writes only the current versions to a temporary file, `fsync` s it, and atomically renames it over the old log (`os.replace`), so a crash during compaction leaves either the old or the new log, never a half one.

- **flush vs fsync:** `flush` moves data from the program's buffer to the operating system's page cache. That survives the **process** being killed (your SIGKILL test) but not a power cut or kernel crash. `fsync` forces it to disk; it is optional in your config (`storage.fsync`) because it costs milliseconds per write.
- This is the same idea as a database's **write-ahead log**. Production stores (Cassandra, RocksDB, Dynamo's BerkeleyDB/MySQL backends) use **LSM trees**: writes go to a log and an in-memory table, which is flushed to sorted immutable files (SSTables) that are periodically compacted. Reads check memory, then files, with Bloom filters to skip files that cannot contain the key.
- Replication itself adds durability: with W = 2, an acknowledged write is on two machines.

#### Fault injection: the network shim

Running 5 processes on one laptop means the network is nearly instant and never fails, so you could not observe anything interesting. Instead of Docker and iptables, **every** node-to-node message goes through a shim that can:

- **Delay** each message by a random 5 to 50 ms (5 to 200 ms in one run), including messages a node sends **to itself**. Otherwise the coordinator's own copy always answers first, and R = 1 or W = 1 would just measure "which node did the client happen to contact".
- **Partition:** a node drops messages to blocked peers, and the receiver also rejects messages from them (checked via an `X-From-Node` header), so cuts are symmetric. Admin endpoints create and heal partitions at runtime without restarts.

This is a small version of **chaos engineering** (Netflix's Chaos Monkey) and of **Jepsen**, the tool that partitions real databases and checks their consistency claims.

#### Concurrency inside a node: asyncio

Each node is one Python process running an **asyncio event loop** (aiohttp): a single thread that switches between tasks only at `await` points. Thousands of in-flight network requests cost little because waiting tasks use no thread. A useful consequence: the store's `put` contains no `await`, so it runs atomically with respect to other tasks, and needs no lock. The trade-off: CPU-heavy work (JSON parsing of large values) blocks the whole node; Python's GIL also limits one process to one core, so a real deployment would run several processes per machine.

#### Testing

62 pytest tests: unit tests for clock ordering, the sibling store (including the lost-blind-write case), both policies and the LWW tie-break, the ring, read repair; plus **in-process 5-node clusters** testing quorum success and failure, siblings, LWW, read-your-writes, deletes concurrent with writes, anti-entropy with and without partitions, log replay with a torn line, and a full cluster restart from logs. The partition and crash experiments end with automated PASS/FAIL checks.

### Results and what they mean

Know these numbers: they are the evidence that your theory sections are true.

Team 46 report, Table 4 · 5 trials (3 for the wide-delay and partition runs)

The partition triples stale reads for the weak settings because the cut-off replica keeps serving old data to reads that land on it. Strict quorums stay at zero because every read set still overlaps every acknowledged write set.

**How a stale read was counted:** one writer writes 1, 2, ..., 100 to a key while four readers read it from random nodes. A read is stale if its largest value is below the latest value acknowledged **before the read was sent**. Writes still in flight may or may not be visible; both are fine.

#### The trade-off in one table (delay 5 to 50 ms)

| R | W | GET p50 (ms) | PUT p50 (ms) | One replica cut off: majority side / minority side (GET/PUT) | Stale reads |
|---|---|---|---|---|---|
| 1 | 1 | 16 | 16 | ✓✓ / ✓✓ | 11.0% |
| 1 | 2 | 16 | 30 | ✓✓ / ✓✗ | 1.2% |
| 2 | 1 | 30 | 17 | ✓✓ / ✗✓ | 0.7% |
| 2 | 2 | 30 | 30 | ✓✓ / ✗✗ | 0 |
| 1 | 3 | 15 | 43 | ✓✗ / ✓✗ | 0 |
| 3 | 1 | 43 | 17 | ✗✓ / ✗✓ | 0 |
| 3 | 3 | 42 | 43 | ✗✗ / ✗✗ | 0 |

How to read it in an interview:

- **Latency depends only on how many replies an operation waits for:** about 16 / 30 / 43 ms for 1 / 2 / 3. Your proposal predicted (1, 3) and (3, 1) would be slowest overall; in fact only the operation with the quorum of 3 is slow, the other is as fast as (1, 1).
- **(2, 2)** is the usual compromise (Cassandra's QUORUM / QUORUM): no stale reads, moderate latency, survives one replica down on the majority side.
- **(1, 3)** suits read-heavy workloads (fast, available reads); **(3, 1)** write-heavy ones.
- **(1, 1)** is the fastest and most available and the most stale.

#### Concurrent writes: siblings vs LWW

Four writers each do 15 read-modify-write rounds on one key (adding a unique item to a set), 5 trials: 300 acknowledged updates per row.

| Policy | R = W | Versions per read | Reads with > 1 version | Updates lost |
|---|---|---|---|---|
| siblings | 1 | 2.69 | 92.1% | 0 |
| siblings | 3 | 2.14 | 72.5% | 0 |
| lww | 1 | 1.00 | 0% | 200 (66.7%) |
| lww | 3 | 1.00 | 0% | 156 (52.0%) |
| siblings, rule 4 off | 1 | 2.68 | – | 7 (2.3%) |

Siblings never lost an update but made the application handle up to four versions per read; LWW always showed one version but lost about half the updates. Stronger quorums helped LWW only a little because the writes were genuinely concurrent.

#### Partition and crash tests

Partition test: 20 of 20 checks passed (11 for siblings, 9 for LWW). Crash recovery: 4 of 4 (node restarts from its log; anti-entropy delivers 20 of 20 missed writes, no client reads).

#### Proposal vs results

Every prediction about stale reads and availability held. One was too simple (the latency of (1, 3) and (3, 1)). Scope grew beyond the proposal: anti-entropy, durable logs and deletes were built although the proposal said they would be dropped first.

### Design decisions: why A and not B

Navi asked a senior "if forced, how would you prioritise differently?". The last column is that answer for each choice.

| Decision | Why here | Alternative | Choose the alternative when |
|---|---|---|---|
| Consistent hashing + 64 vnodes | Minimal data movement, even load | hash mod N; range partitioning | Range scans needed (range); fixed cluster that never changes (mod N) |
| N = 3 replicas | Survives one failure with a majority left; standard | N = 5 | More failures to survive or higher read throughput |
| Leaderless, any node coordinates | No single point of failure; always writable | Single leader per key (primary-backup, Raft) | Strong consistency or transactions are required |
| Per-request R and W | The experiment is the trade-off itself | Fixed quorum | Simpler API; one workload |
| Fan out to all N, answer after R or W | Lowest latency; background propagation | Contact exactly R or W replicas | Bandwidth matters more than tail latency |
| Strict quorum | Keeps the R + W > N guarantee measurable | Sloppy quorum + hinted handoff | Writes must succeed during failures (shopping cart) |
| Vector clocks, actor = client ID | Detects concurrency; avoids the node-ID lost update | Node-ID clocks + dotted version vectors; Lamport timestamps | Many short-lived clients (clock growth); DVVs bound size |
| Siblings by default | Never loses an update | LWW | Only the newest value matters; app cannot merge |
| Context = merge of all siblings | Next write supersedes everything shown | Return clocks per sibling only | Never: the merge is what makes reconciliation work |
| Read repair + anti-entropy | Read keys fixed quickly, unread keys eventually | Read repair only; Merkle-tree sync | Large key counts (Merkle trees) |
| Tombstones, never collected | Simple, safe; no resurrection | GC after a grace period | Long-running systems (unbounded growth) |
| Append-only JSON log, optional fsync | Simple crash recovery | LSM tree (RocksDB); B-tree | Real data volumes and read performance |
| Static membership from config | Scope | Gossip membership + failure detector | Nodes join, leave and fail in production |
| HTTP/JSON with aiohttp | Debuggable, easy fault injection | gRPC with protobuf; raw TCP | Throughput and typed contracts |
| Python asyncio | Fast to build; many concurrent requests per process | Go, Java, Rust | CPU-heavy production service |
| Network shim instead of Docker/iptables | Works on a laptop, controllable at runtime | Docker networks, tc netem , Jepsen | Testing a real deployment |
| One frozen API spec (day 2) | Three people worked in parallel without breaking each other | Design as you go | Solo projects |

### Weak spots and honest answers

This code is careful and your report lists its own limitations, so there are no hidden bugs to worry about. These are the questions a sharp interviewer will push on.

1. **"Everything ran on one laptop. Do your numbers mean anything?"** The absolute latencies come from the injected 5 to 50 ms delay, so they are not real network numbers; the **trends** are the result (latency follows replies awaited; stale reads vanish when R + W > N; availability follows reachable replicas). Real networks add packet loss, asymmetric partitions and clock skew.
2. **"Does R + W > N make it linearizable?"** No. It guarantees a read sees writes acknowledged before it started, but in-flight writes, partially applied failed writes and concurrent siblings mean there is no single global order.
3. **"No sloppy quorum: so you are less available than Dynamo."** Deliberately: with it, the R + W > N guarantee you were measuring breaks. In production for an always-writable workload you would add sloppy quorum and hinted handoff and accept weaker read guarantees.
4. **"Static membership."** No gossip, no failure detector, no adding or removing nodes. Adding: gossip protocol for membership, phi-accrual failure detection, and data transfer of moved ranges when a node joins.
5. **"Your anti-entropy is O(keys) every second."** Each node sends one digest per shared key to every peer every round. Fine at this scale; Merkle trees make it proportional to differences, and syncing with one random peer per round spreads the cost.
6. **"Vector clocks grow with clients."** Client-ID actors add an entry for every client that writes a key. Pruning risks false concurrency or lost causality; dotted version vectors bound the size by the number of replicas.
7. **"Your correctness depends on well-behaved clients."** True: rules 1 to 4 are enforced only by your client library. A different client, or two processes sharing an ID, could lose updates. A server-side scheme (DVVs) removes that dependency.
8. **"Tombstones are never removed."** Storage grows forever with deletes. Real systems GC after a grace period and must then rebuild replicas that were down longer than that.
9. **"Durability: is an acknowledged write safe?"** Without `fsync` (the default), the log survives a process crash but not a power loss; replication to W nodes is the main protection. With `fsync` on, every write waits for the disk.
10. **"LWW with wall clocks."** On one machine all nodes share a clock; on real machines clock skew can make an older write win. Hybrid logical clocks are the usual fix.
11. **"Python for a database?"** One event loop per node, one core because of the GIL, JSON parsing on the hot path. Fine for measuring a protocol; a production store would use Go, Java or Rust with a binary protocol.
12. **"Admin endpoints are open."** Anyone who can reach a node can partition the cluster. Fine for a lab; production needs authentication, TLS and separate admin networks.
13. **"The coordinator may not be a replica."** A client can hit any node, adding one hop. Dynamo offers partition-aware clients that go straight to a replica.
14. **"Small samples."** 5 trials per setting (3 for the partition and wide-delay runs). The zero-stale result is strong (13,555 reads); differences of a few percent between weak settings are less certain.

#### What you would do next (have three ready)

1. Sloppy quorum with hinted handoff as a config option, and measure exactly how much availability it buys and how many stale reads it costs.
2. Merkle-tree anti-entropy and gossip-based membership, so the cluster can scale and change size.
3. An OR-set CRDT for the cart workload, removing client-side reconciliation.

### Question bank

First sentence first; go deeper only when pulled.

#### The project

1. **Explain the project.** The 2-minute pitch, then draw the write path.
2. **What was your part?** Your letter (A, B or C) and its files, then how they connect.
3. **Hardest problem?** A lost update at R = W = 1 that came from an interaction of client-ID clocks and weak quorums; fixed with the read-your-writes rule, measured 7 lost → 0.
4. **What did you learn?** Every textbook guarantee has conditions (R + W > N only covers acknowledged writes; LWW silently drops data), and the only way to know is to measure under faults.
5. **Why build a shim instead of using Docker?** Runs on a laptop, controllable at runtime, applies the delay to self-messages too.

#### Partitioning and replication

6. **Explain consistent hashing.** Keys and nodes on a hash ring; a key belongs to the next node clockwise; a node change moves only about 1/N of keys.
7. **Why virtual nodes?** Even load, failed node's load spreads to all, weight by capacity.
8. **How do you pick the 3 replicas?** Walk clockwise from the key's hash and take the first 3 distinct physical nodes.
9. **Sharding vs partitioning vs replication?** Splitting data; splitting across machines; copying data.
10. **Leaderless vs leader-based replication?** Any replica accepts writes (available, needs conflict handling) vs one leader orders writes (consistent, leader is a bottleneck and needs failover).

#### Quorums and consistency

11. **Why does R + W > N give fresh reads?** The read set and write set must overlap in at least one replica.
12. **What if R + W ≤ N?** Read and write sets can miss each other: 11% stale at R = W = 1.
13. **Which CAP properties does your system keep?** Tunable: (2, 2) is CP on the minority side, (1, 1) is AP; Dynamo's default stance is AP.
14. **What is PACELC?** Under partition choose A or C; else choose latency or consistency.
15. **What is a sloppy quorum and hinted handoff?** Write to fallback nodes with a hint during failures, hand it back later; more available, weaker read guarantee.
16. **Why fan out to all replicas?** The fastest R or W answer; the rest still propagate.
17. **What happens to a write that fails its quorum?** It may still be stored on the replicas it reached; an error is not a guarantee of no effect.
18. **Strong vs eventual consistency?** Every read sees the latest write vs replicas converge if writes stop.

#### Versions and conflicts

19. **What is a vector clock?** A counter per actor; compare pointwise to tell before, after, equal or concurrent.
20. **Lamport clock vs vector clock?** Lamport orders events but cannot detect concurrency; vector clocks can.
21. **Why client-ID actors?** Node-ID clocks make two concurrent writes through one coordinator look ordered, losing one.
22. **What are siblings and the context?** Concurrent versions kept together; the context is their merged clock so the next write supersedes them.
23. **How does a client resolve siblings?** Read, merge the values with application logic, write back with the context.
24. **Why did LWW lose 52 to 67% of updates?** Concurrent writes each overwrite the others instead of merging.
25. **What is a CRDT?** A data type whose replicas merge automatically and correctly (counters, OR-sets).
26. **Why do clocks from wall time fail?** Skew and jumps; a fast clock wins every conflict.

#### Convergence and durability

27. **What is read repair?** After a read, push missing versions to stale replicas.
28. **Why also anti-entropy?** Keys that are never read must converge too.
29. **What is a Merkle tree and why use it?** A hash tree; compare roots and descend only into differences, so sync cost follows the number of differences.
30. **Why tombstones?** A removed key would be resurrected by replicas that missed the delete.
31. **When can tombstones be deleted?** After a grace period longer than any replica outage.
32. **How does a node recover after a crash?** Replay its append-only log (ignoring a torn last line), compact it, then anti-entropy fills in missed writes.
33. **flush vs fsync?** To the OS page cache vs to the disk; only fsync survives power loss.
34. **What is an LSM tree?** Writes to a log and memory table, flushed to sorted files that are compacted; fast writes, reads use Bloom filters.

#### System design follow-ups

35. **How would you scale to 100 nodes?** Gossip membership and failure detection, Merkle-tree anti-entropy, partition-aware clients, more vnodes per bigger machine.
36. **How would you add a node?** Give it vnodes on the ring, stream the affected ranges from current owners, then switch ownership.
37. **Which metrics would you watch in production?** (Navi asked.) p50 / p99 latency per operation and quorum, 503 quorum failures, read-repair rate, sibling count per read, anti-entropy keys repaired per round, replica disk and log size, node heartbeat status.
38. **How would you log errors?** Structured logs with request ID, key, coordinator, replies received and quorum, so one request can be traced across nodes.
39. **Real systems built on these ideas?** Amazon DynamoDB (managed, different internals), Cassandra (tunable consistency, LWW per column), Riak (vector clocks / DVVs, CRDTs), ScyllaDB.
40. **When would you not use this design?** Bank balances, inventory with hard limits, anything needing transactions or strict ordering: use a consensus-based store (Raft, Spanner).

### HR angle and words to avoid

#### HR and managerial questions about this project

- **How did three people work in parallel?** The API spec was frozen on day 2 and any change needed all three to agree; ownership by file (A data model, B cluster and networking, C client and experiments); a hard integration deadline on day 9 with a rule to drop optional work if it slipped; every pull request reviewed by another member. These are excellent, concrete teamwork answers.
- **A disagreement or trade-off you made as a team:** the decision not to build sloppy quorums, because it would have broken the guarantee you wanted to measure. Or switching from node-ID clocks with dotted version vectors (the proposal) to client-ID clocks (simpler, with client rules).
- **A time you found a bug from data:** the 7 lost updates at R = W = 1, traced to client rule 3 without rule 4.
- **Going beyond scope:** the proposal said anti-entropy and the durable log would be cut first; you built both plus deletes, after the core was done.
- **Explain it simply:** "Three copies of every piece of data on different computers. You choose how many must answer before you trust the result: more answers means fresher data but slower, and it stops working if too many computers are unreachable. When two people edit at the same time while the computers can't talk, we keep both edits and let the app combine them, instead of silently throwing one away."

#### Words to use only if you can defend them

| If you say | Expect | Safer wording |
|---|---|---|
| "Strongly consistent with R + W > N" | Linearizability counterexamples | "No stale reads of acknowledged writes" |
| "Like DynamoDB" | DynamoDB's internals differ (leader per partition, Paxos) | "Based on the 2007 Dynamo paper" |
| "Fault tolerant" | Static membership, one machine | "Survives replica failures and partitions within its quorum settings" |
| "Production-ready" | Python, no auth, no GC of tombstones | "A faithful prototype for measuring the trade-offs" |
| "Merkle trees" | You used per-key digests | "Digest-based anti-entropy, a simpler form of Dynamo's Merkle-tree sync" |
| "Hinted handoff" | Deliberately not built | "We chose strict quorums; hinted handoff would be the next step" |

#### Final checklist

Say which part (A, B or C) was yours, and its files

Draw the ring with virtual nodes and the write path

Prove R + W > N overlap in one sentence, and its limits

Explain vector clocks with the partition example, and why client-ID actors

Explain client rules 3 and 4 and the lost-update bug

Siblings vs LWW, with 0% vs 52 to 67%

Read repair vs anti-entropy vs Merkle trees

Tombstones and why deletes cannot just remove the key CAP and PACELC with your measured numbers

Three improvements: hinted handoff, Merkle + gossip, CRDTs
