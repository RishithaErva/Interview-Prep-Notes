[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [P2P File Sharing System.pdf](<P2P File Sharing System.pdf>)

# P2P File Sharing System – Interview Prep

#### The pitch

#### 30 seconds

"I built a BitTorrent-style file sharing system in C++. A tracker only stores metadata: who the users are, which groups exist, which files are in each group and which peers hold them. The file bytes never pass through the tracker. A downloader gets the list of seeders, splits the file into 512 KB pieces and pulls different pieces from different peers in parallel, checking each piece with SHA1. I ran two trackers that sync every change, so if one dies the client switches to the other and restores its session."

#### 2 minutes (add these in order, stop when they interrupt)

1. **Problem.** With one central server, every download uses that server's bandwidth. A thousand downloads need a thousand times the bandwidth, and if the server dies, nobody gets the file. In P2P, every downloader also becomes an uploader, so capacity grows with the number of users.
2. **Split of roles.** The tracker is the "phone book": it answers "who has this file?". Peers do the heavy work of moving bytes.
3. **Integrity.** You cannot trust random peers, so the uploader computes a SHA1 of each 512 KB piece and of the whole file. The tracker stores these hashes. A downloader checks every piece as it arrives and throws away bad ones. (Hash checking only protects the downloader. To protect seeders, I'd make the tracker give a pass to group members, make seeders check it, and limit how many requests each peer can make. I'd also serve peers who upload back before those who only download.)
4. **Parallelism.** Up to 4 worker threads share one download. Each claims a piece nobody else is fetching, downloads it, checks it, and writes it at its exact offset in a pre-sized file. When all pieces are done, the whole-file hash is checked and the `.part` file (the .part file stores **raw bytes**, not just text) is renamed.

**(How they avoid taking the same piece**

All 4 workers share one object (DownloadState) with a piece_status array: 0 = not started, 1 = someone is downloading it, 2 = done A worker locks a mutex, finds the first piece with status 0, sets it to 1, and unlocks. Because of the lock, two workers can never claim the same piece.)

- thread t(function, arguments...) creates the thread and starts it immediately.
- **join()** makes the main thread wait until t finishes.
- **detach()** lets the thread run on its own, and you don't wait for it.
5. **Availability.** Two trackers replicate every change (user, group, upload, seeder) to each other over a separate sync port. The client knows both. If its tracker dies, it reconnects to the other and sends a session-restore message.
6. **Groups.** Files are shared inside groups with an owner who approves join requests. That models access control: only members can upload to a group.

### The old way: client-server

Normally, when you download a file, there's one server that stores it. Every downloader pulls from that server, so the server needs lots of bandwidth, and if it goes down, nobody can download.

### The BitTorrent way: peer-to-peer

With BitTorrent, the people who download the file also share it with others. Each person is a **peer**, acting as both downloader and uploader.

- A big file is split into small **pieces**.
- You download different pieces from **many peers at the same time**.
- As soon as you have a piece, you can serve it to others.
- The more people have the file, the faster it gets for everyone.

### Where yours differs from real BitTorrent

Real BitTorrent is more advanced. It has rarest-first piece selection, choking and unchoking to reward fair sharing, and a DHT so it works even without a tracker. Yours has none of these, which is why interviewers may ask "how would you improve it?"

**-Choking and Unchoking: Choking** means a peer temporarily refuses to upload to another peer. **Unchoking** means it allows the upload. It's BitTorrent's way of deciding who gets your upload bandwidth.Your upload bandwidth is limited. If you tried to send pieces to 50 peers at once, each would get a tiny trickle, and everything would be slow. So each peer picks only a few others to actively upload to and chokes the rest) Imagine you have 4 upload slots and 10 peers asking for pieces:

1. You check which peers sent you the most data recently.
2. The top 3 get unchoked.
3. One random peer gets an optimistic unchoke.
4. The other 6 are choked until the next round.

-A **DHT (Distributed Hash Table)** is a way for many computers to work together as one big shared lookup table, with no central server. You give it a key, and it tells you the value, even though the data is spread across thousands of machines.

**How it works:**

1. Every peer and every file gets an ID, a large number produced by hashing (for example a 160-bit SHA1 value).
2. Each peer is responsible for storing the entries whose keys are **close to its own ID**.
3. To look up a file, you ask a peer you know. If it doesn't have the answer, it points you to a peer whose ID is closer to the key. You repeat, getting closer each time, until you reach the peer that holds the entry.
4. Lookups take about **log(N)** steps, so even with millions of peers it takes only a handful of hops.

#### Motivation, if asked "why this project?"

It was the course assignment (Advanced Operating Systems style), and it touches every core systems topic at once: sockets, TCP, threads, locks, file I/O, hashing and replication. Say it honestly: "It was a course project, and I chose to go deeper on the concurrency and failover parts.

#### Architecture and flows

There are three kinds of TCP conversation: client to tracker (commands), tracker to tracker (sync) and peer to peer (pieces).

system architecture · 2 trackers, 3 clients

Every client talks to one tracker at a time but knows both. Client B is fetching different pieces from A and C at the same time.

#### Threads in each program

**Tracker** (4 kinds of thread):

- Main thread: accepts client connections. The listening socket is set non-blocking and polled every 100 ms, so the loop can notice the shutdown flag instead of blocking forever in `accept()`.
- 

    One detached thread per connected client: reads a command, runs it, replies. (A detached thread

    runs independently and releases its resources automatically when it ends, so the creator doesn't have to

    wait for it. I use detached threads for per-client handlers on the tracker and for download workers on the

    client, because the main thread must keep serving other work. The tradeoff is that I can't join them, so I

    rely on shared flags and shared_ptr to manage shutdown and lifetime.)
- Sync listener thread: accepts connections from the other tracker and replays each change.
- Console thread: waits for `quit` on stdin and clears the running flag.

**Client** (3 kinds of thread):

- Main thread: the command prompt, talks to the tracker.
- Peer listener thread: accepts requests from other peers and spawns one thread per request to send the piece.
- Download worker threads: up to min(number of seeders, 4) per file.

#### Upload flow

1. User runs `upload_file <gid> <path>`.
2. The client reads the file once to compute the whole-file SHA1, and again in 512 KB chunks to compute one SHA1 per piece.
3. It sends metadata only to the tracker: group, file name, size, whole hash, piece count, its own IP and peer port, and every piece hash.
4. The tracker checks the user is a member of the group, stores a `FileInfo` and adds the uploader to the file's seeder set.
5. The tracker forwards the same message to the other tracker.
6. The client records the file in its local seeding table, so its listener can now serve it.

#### Download flow

1. User runs `download_file <gid> <name> <dest>`.
2. The tracker replies: size, whole SHA1, piece count, one hash per piece, then the list of seeders as ip:port.
3. The client creates `<dest>.part` and pre-sizes it to the full file size (seek to the last byte, write one byte).
4. It starts up to 4 worker threads sharing one `DownloadState` (piece status array, counters, a mutex).
5. Each worker locks, claims the first piece with status 0 (not started) and marks it 1 (in progress), then unlocks.
6. It opens a TCP connection to a seeder, sends `GET_PIECE gid file index`, reads a 4-byte length, then reads bytes in a loop until it has them all.
7. It hashes the bytes. If the hash matches, it writes the bytes at offset index × 512 KB and marks the piece 2 (done). If not, it resets the piece to 0 so it is retried.
8. When every piece is done, it hashes the whole file. On a match it renames `.part` to the final name and starts seeding it; otherwise it deletes the file.

#### Group flow

Creating a group makes you owner and first member. `join_group` adds you to a pending list; only the owner can see and accept requests. If the owner leaves, the next member becomes owner; if nobody is left, the group is deleted.

#### Failover flow

1. The client sends a command. Either the write fails, or the read returns nothing (the tracker closed or crashed).
2. The client closes the socket and connects to the other tracker from `tracker_info.txt`.
3. If a user was logged in, it sends `session_restore <user>`; the new tracker marks that user logged in for this connection.
4. The client resends the failed command. This works because the second tracker already has the same users and groups through sync.

#### Concept 1: P2P, the BitTorrent model and pieces

#### Client-server vs peer-to-peer

In **client-server**, one machine has the file and everyone downloads from it. To send a file of size F to N users, the server's upload link must carry N × F bytes. Time grows linearly with N, and the server is a single point of failure.

In **peer-to-peer**, every downloader also uploads. Once user 1 has piece 5, user 2 can get piece 5 from user 1 instead of the source. Total upload capacity = the sum of every peer's upload, so it grows as users join. The classic result: client-server distribution time grows with N, while P2P time levels off, because each new user brings their own upload bandwidth.

The cost: peers are untrusted (they can send garbage), unreliable (they leave at any moment) and hard to find (they have no fixed address). Every other part of your design answers one of these three problems.

|  | Problem in P2P |  | Your answer |
|---|---|---|---|
| Untrusted peers |  | SHA1 per piece and per file, stored by the tracker |  |
| Peers leave |  | Multiple seeders; a failed piece is reset and retried from another seeder |  |
| Finding peers |  | The tracker keeps a seeder list per file |  |
| A single tracker can die |  | Two synced trackers and client failover |  |

#### Types of P2P systems

- **Centralised index (Napster, 1999).** A central server knows who has what; transfers go peer to peer. Your design is this type: the tracker is the index.
- **Pure / unstructured (Gnutella).** No server; a search is flooded to neighbours. Robust but wasteful, and searches can miss files.
- **Structured / DHT (Kademlia, used by BitTorrent's "trackerless" mode and IPFS).** Each peer owns part of a hash space; finding who has key K takes O(log N) hops. No central server at all.
- **Hybrid / super-peer (old Skype, Kazaa).** Strong nodes become mini-indexes for weaker ones.

If asked "why a tracker and not a DHT?": a tracker is simple, consistent and fast to look up, and you also needed users, groups and access control, which are natural on a central server and very hard in a DHT. The price is that the tracker is a central point of failure, which you reduced with a second tracker.

#### BitTorrent vocabulary

- **Tracker:** the server that tells a peer which other peers have a file. It never holds file data.
- **Seeder:** a peer that has the complete file. **Leecher:** a peer still downloading. In your system only complete files are seeded, so every peer in the list is a seeder.
- **Swarm:** all peers sharing one file.
- **.torrent file / metadata:** file name, size, piece size and the list of piece hashes. In your system the tracker stores this metadata instead of a separate .torrent file.
- **Info-hash:** in real BitTorrent, the SHA1 of the metadata, used as the file's ID. A **magnet link** is just this hash, so you can find the swarm without a .torrent file.
- **Piece vs block:** BitTorrent splits a piece (commonly 256 KB to 4 MB) further into 16 KB blocks for requests. You request whole pieces.

#### Why split a file into pieces at all

1. **Parallelism.** Different pieces can come from different peers at once.
2. **Cheap error recovery.** If one byte is corrupt, you re-download 512 KB, not the whole 1 GB file.
3. **Early sharing.** In real BitTorrent, a peer can upload piece 3 as soon as it has it, before it has the whole file.
4. **Memory.** The program holds one 512 KB piece in memory at a time, not the whole file.
5. **Resume.** The piece status array tells you exactly what is missing after a crash (if you persist it).

#### Why 512 KB?

It was the assignment's fixed size. Be ready to discuss the trade-off:

- **Smaller pieces:** more parallelism and less to re-fetch on error, but more hashes to store and send (a 1 GB file at 512 KB already has 2,048 hashes × 20 bytes = 40 KB of metadata) and more per-request overhead.
- **Larger pieces:** less metadata and fewer requests, but less parallelism for small files and more wasted work per corrupt piece.
- Real BitTorrent clients pick a piece size so that the total piece count stays manageable (often aiming for roughly 1,000 to 2,000 pieces), which is why large files use 2 to 4 MB pieces.
- The last piece is usually smaller: size = file size − (pieces − 1) × 512 KB. Number of pieces = ceil(file size / 512 KB).

#### Concept 2: Hashing, SHA1 and integrity

#### What a cryptographic hash function is

A function that turns any amount of data into a fixed-size "fingerprint". For SHA1 that is 160 bits = 20 bytes, printed as 40 hex characters. Properties, in increasing strength:

1. **Deterministic:** same input, same output, on any machine. This is why the downloader can recompute and compare.
2. **Avalanche effect:** flip one input bit and about half the output bits change. So any corruption, even one bit, gives a totally different hash.
3. **Preimage resistance:** given a hash, you cannot find any input that produces it.
4. **Second-preimage resistance:** given a file, you cannot find a different file with the same hash. This is the property that stops a peer from swapping in a fake piece.
5. **Collision resistance:** you cannot find any two inputs with the same hash. This is the property SHA1 has lost.

#### How SHA1 works inside

- It follows the **Merkle–Damgård** construction: pad the message to a multiple of 512 bits (append a 1 bit, zeros, then the 64-bit message length).
- The state is five 32-bit words (160 bits), starting from fixed constants.
- Each 512-bit block is mixed into the state through **80 rounds** of additions, rotations and bitwise functions (AND, OR, XOR).
- After the last block, the five words are the hash.
- Because it processes block by block, you can feed data in chunks. That is exactly what the OpenSSL EVP calls do: **Init** (set the start state), **Update** (feed 8 KB at a time) and **Final** (pad and output). So hashing a 1 GB file never needs 1 GB of memory.
- Simple : SHA1 pads the data into 64-byte blocks, then mixes each block into a 160-bit running state through 80 rounds of bit operations. The final state is the hash. Since it works block by block, I use OpenSSL's EVP Init, Update and Final to hash large files in chunks without loading them into memory. I'd move to SHA-256 for stronger security, which is a one-line change with EVP.

| than the old | SHA1() |  | call: EVP i |
|---|---|---|---|
| EVP_sha1() | to | EVP_sha256() |  |

Why EVP rather than the old `SHA1()` call: EVP is OpenSSL's generic interface. Swapping to SHA-256 means changing `EVP_sha1()` to `EVP_sha256()`; the low-level SHA1 functions are deprecated in OpenSSL

3. 

#### Why SHA1 and not SHA-256? (asked to a senior at Navi)

Answer in three parts:

1. **It matches BitTorrent v1,** which uses SHA1 piece hashes, and the assignment specified it.
2. **For accidental corruption it is more than enough.** A random corrupt piece matching a 160-bit hash has probability about 1 in 2^160.

Subtle point that impresses: an attacking peer needs a **second preimage** (match a hash someone else already published), not just a collision. That is still infeasible for SHA1. The real danger is a malicious **uploader** who prepares two colliding files in advance, publishes the hash of the good one and later serves the bad one.

#### Other choices you might be asked to compare

|  | Option |  | Size |  | Good for |  | Why not here |
|---|---|---|---|---|---|---|---|
| CRC32 |  | 32 bits |  | Catching random transmission errors (Ethernet, ZIP) |  | Trivial to forge; a bad peer can craft data with any CRC |  |
| MD5 |  | 128 bits |  | Legacy checksums |  | Collisions found in 2004; easier to break than SHA1 |  |
| SHA1 |  | 160 bits |  | Your choice; BitTorrent v1 |  | Collision attacks exist |  |
| SHA-256 |  | 256 bits |  | Modern default (TLS certificates, Git v2, BitTorrent v2) |  | Slightly larger metadata; otherwise the better choice |  |
| BLAKE3 |  | 256 bits |  | Very fast, parallel hashing |  | Newer, less universally available |  |

Also know the difference between a hash, a **MAC** (HMAC: hash plus a shared secret, proves who sent it) and a **digital signature** (private key signs, anyone verifies with the public key). Your system only needs integrity, so a plain hash works, as long as the hashes themselves come from a trusted place (the tracker).

#### Why two levels of hashing (piece and whole file)?

- **Piece hash:** catches a bad piece immediately, so only 512 KB is re-fetched, and tells you which peer sent bad data.
- **Whole-file hash:** a final end-to-end check. It catches mistakes in your own code, such as a piece written at the wrong offset or a file truncated to the wrong size, which every piece hash would miss.

Better design to mention: a **Merkle tree** (hash pairs of piece hashes up to one root hash). The tracker then only needs to store the 32-byte root, and a peer can prove any single piece belongs to the file with log₂(N) sibling hashes. BitTorrent v2 and IPFS use this.

#### "What if the seeder changes the file after uploading?"

The tracker still holds the old hashes. Every piece a downloader gets from the modified file fails its hash check, so it is reset and retried. If other seeders have the original file, the download still succeeds from them. If that was the only seeder, the download never completes, but **corrupt data is never accepted**, which is the guarantee that matters.

Improvements: blacklist a seeder after repeated hash failures and report it to the tracker; have the seeder check the file's modification time (or re-hash) before serving and remove itself as seeder if the file changed; treat a changed file as a new version with new hashes.

#### Concept 3: Networking, TCP and sockets

#### Why TCP and not UDP

You are moving files, where every byte must arrive, in order, exactly once. TCP gives you that for free:

- **Reliability:** sequence numbers plus acknowledgements; lost segments are retransmitted.
- **Ordering:** the receiver reassembles segments in sequence order.
- **Flow control:** the receiver advertises a window, so a fast sender cannot overflow a slow receiver.
- **Congestion control:** the sender backs off when the network drops packets (slow start, congestion avoidance).

UDP has none of these; you would have to rebuild them yourself. UDP fits when late data is useless (video calls, games, DNS). Note: modern BitTorrent also has **uTP**, a UDP-based protocol with its own congestion control designed to give way to other traffic, so torrents do not slow your browsing. That is a good "what would you change" answer.

#### The socket call sequence

**Server side** (tracker, and each client's peer listener):

1. `socket(AF_INET, SOCK_STREAM, 0)`: create an endpoint. AF_INET = IPv4, SOCK_STREAM = TCP. Returns a file descriptor, just like a file.
2. `setsockopt(SO_REUSEADDR)`: let you bind the port again immediately after a restart (explained below).
3. `bind()`: attach the socket to an IP and port. `INADDR_ANY` = listen on every network interface of the machine.
4. `listen(fd, 5)`: mark it passive. The 5 is the **backlog**: how many fully set-up connections can wait in the kernel's queue before you call `accept`.
5. `accept()`: take one connection off that queue. It returns a **new** descriptor for that one client; the listening socket keeps listening. This is why one port can serve many clients: each connection is identified by the 4-tuple (source IP, source port, destination IP, destination port).

**Client side:** `socket()` then `connect()` to the server's IP and port. The kernel picks a temporary (ephemeral) source port.

`htons()` converts the port to **network byte order** (big-endian). `inet_pton()` turns "127.0.0.1" into a 32-bit binary address.

#### What happens during connect (three-way handshake)

1. Client sends SYN with its starting sequence number.
2. Server replies SYN-ACK with its own sequence number, acknowledging the client's.
3. Client sends ACK. The connection is now in the server's accept queue.

Closing uses FIN and ACK in each direction. When the other side closes, your `read()` returns **0**. That is how your client detects a dead tracker (read returns nothing) and how a receiver knows a sender has finished sending

#### TIME_WAIT and SO_REUSEADDR

The side that closes first keeps the connection in TIME_WAIT for 2 × MSL (often about 60 seconds on Linux), so stray delayed packets from the old connection cannot be mistaken for a new one. Without `SO_REUSEADDR`, restarting your tracker within that window fails with "Address already in use". Your peer listener and sync listener set it; the tracker's main client socket does not, which is a small inconsistency worth knowing.

#### TCP is a byte stream: message framing

This is the most important networking idea in the project, and a common follow-up.

TCP does not keep message boundaries. Two `write()` calls of 100 bytes can arrive as one `read()` of 200 bytes, or as reads of 37 and 163. A program must decide where one message ends. Three standard ways:

1. **Delimiter:** end each message with a special byte. Your client-to-tracker commands end with `\n`.
2. **Length prefix:** send the size first, then exactly that many bytes. Your piece transfer sends a 4-byte length, then the data, and the receiver loops on `read()` until it has every byte. This is the correct pattern.
3. **Fixed size:** every message is the same length.

The weakness: on the command side, your code calls `read()` once and assumes the whole command arrived. See Weak spots for why this breaks large uploads.

**Byte order:** the piece length is sent as a raw `int` in the machine's native byte order. Two little-endian x86 machines agree, but an ARM big-endian device would not. The fix is `htonl()` before sending and `ntohl()` after receiving, with a fixed-width `uint32_t`.

#### Blocking, non-blocking and I/O multiplexing

`accept()` and `read()` **block**: the thread sleeps until something arrives. A Qualcomm interviewer asked a senior: "accept is blocking, so how does your server notice it should shut down?"

- **Your tracker's answer:** the listening socket is set `O_NONBLOCK` with `fcntl`. `accept()` then returns -1 immediately when no client is waiting, the loop sleeps 100 ms and checks the `tracker_running` flag. Simple, but it wakes 10 times a second for nothing and adds up to 100 ms of delay.
- **Better: `select()` / `poll()`** wait on several descriptors at once with a timeout. Wake on "a client is waiting" or "the timeout expired", then check the flag.
- **Best at scale: `epoll` (Linux) / `kqueue` (BSD, macOS).** `select` scans every descriptor on each call (O(n)) and is limited to 1,024 descriptors; `epoll` registers descriptors once and returns only the ready ones. Nginx and Redis use this event-loop model with a few threads instead of one thread per connection.
- **Self-pipe trick:** to wake a blocked `select` for shutdown, include a pipe in the set and write one byte to it.

#### Why one connection per piece is costly

Each piece opens a fresh TCP connection. That costs one round trip for the handshake, and each new connection starts in **slow start**: the congestion window begins small (about 10 segments, around 14 KB) and doubles each round trip until loss. A 512 KB piece finishes before the connection reaches full speed. Reusing one long-lived connection per peer and **pipelining** several piece requests on it (as BitTorrent does) avoids both costs.

#### Errors when a peer disappears

- `read()` returns 0: the peer closed normally.
- `read()` returns -1 with ECONNRESET: the peer crashed or reset the connection.

| write() | to a clos |  |
|---|---|---|
| relies on | write() |  |
| SIG_IGN) |  | ) or sen |

- `write()` to a closed socket raises **SIGPIPE**, which by default kills the whole process. Your failover relies on `write()` returning -1, so in production you would ignore SIGPIPE (`signal(SIGPIPE, SIG_IGN)`) or send with `MSG_NOSIGNAL`.
- A peer that hangs without closing makes `read()` wait forever. Fix with `SO_RCVTIMEO` / `SO_SNDTIMEO` or `poll()` with a timeout.

#### Concept 4: Multithreading and synchronization

#### Process vs thread

A **process** is a running program with its own address space: code, global data, heap, stack, open files, all described by a Process Control Block (PCB). A **thread** is one path of execution inside a process.

|  |  | Shared by all threads |  | Private to each thread |
|---|---|---|---|---|
| Memory | Code, globals, heap |  | Stack |  |
| CPU state |  |  | Registers, program counter, stack pointer |  |
| OS resources | Open files and sockets, signal handlers |  | Thread ID, signal mask, thread-local storage |  |

On Linux, `std::thread` and `pthread_create` both create real kernel threads (a 1:1 model, through the `clone()` system call), so the scheduler can run them on different cores at the same time.

#### Why threads and not fork()?

1. **Shared state is the whole point.** All download workers must update the same piece status array. With `fork()` each child gets its own copy of memory (copy-on-write), so you would need shared memory or pipes to coordinate.
2. **Cheaper to create.** No new address space or page tables to set up.
3. **Cheaper to switch.** Switching between threads of one process keeps the same address space, so there is no page-table switch and the TLB stays useful. Switching processes changes the address space.
4. **The trade-off:** isolation. A bug in one thread (a bad pointer, a segfault) kills the **entire process**, every thread included. A crashed child process would not take down the parent. That is also the answer to "what happens if one thread page-faults and crashes?": an ordinary page fault is handled transparently by the OS, but an invalid access becomes SIGSEGV, which terminates the whole process.

#### Your threading model

Thread per connection: the tracker starts a detached thread per client; the client's listener starts a detached thread per piece request.

- **Pros:** simple code; one slow client cannot block another.
- **Cons:** each thread reserves a stack (8 MB of virtual memory by default on Linux); 10,000 clients means 10,000 threads and heavy context switching; there is no limit, so a flood of connections can exhaust the machine.

**Thread pool** (the fix): create N threads once (say, the number of cores). New connections go into a queue; idle threads take work from it. This caps resource use and avoids thread creation cost. It is the producer-consumer pattern: a queue, a mutex and a condition variable.

**Detached vs joinable:** a joinable thread must be `join()`ed or its resources leak, and destroying a joinable `std::thread` calls `std::terminate`. You detach because nobody waits for these threads. The cost is that you cannot shut them down cleanly or know when they finish.

#### Race conditions in this project

A **race condition** occurs when the result depends on the timing of threads touching shared data, with at least one writing. Concrete examples from your code:

- **Claiming a piece.** Two workers both see piece 7 as "not started" and both download it. Your fix: the check and the change from 0 to 1 happen inside one locked section, so they act as one step.
- **`completed++`** is really three steps: load, add, store. Two threads can both load 5 and both store 6, losing a count. It is done under the lock.
- **Seeder sets and group maps on the tracker:** many client threads read and write them, so every operation in `operations.cpp` takes the mutex first.

#### Mutex and lock_guard

| lock_guard | uses R |
|---|---|
| on an early | return |

A **mutex** (mutual exclusion lock) lets one thread at a time into a **critical section**. `lock_guard` uses **RAII**: it locks in its constructor and unlocks in its destructor, so the lock is released even on an early `return` or an exception.

| ups), | group_files_mtx |  |
|---|---|---|
| DownloadState |  | . Separa |

group join do not wait for each other. A per-download lock means two downloads never contend.

Good practice you followed: workers **release the lock before network I/O**. Downloading 512 KB while holding the lock would make every other worker wait for it, destroying the parallelism.

#### Mutex vs semaphore

- **Mutex:** ownership (only the thread that locked it should unlock it); protects a critical section; count of 1.
- **Counting semaphore:** a counter with no owner. `wait` decrements (blocks at 0), `signal` increments. It limits how many threads may do something at once.
- In your project: a mutex protects the piece table. A semaphore with count 4 would be the natural way to cap "at most 4 simultaneous uploads to other peers", which is what BitTorrent's unchoke slots do.

#### Condition variables

When no piece is free to claim but the download is not finished (other workers still hold pieces in progress), your worker sleeps 100 ms and checks again. That is **polling**: it wastes wakeups and adds delay.

A **condition variable** lets a thread sleep until another thread says "something changed". A worker waits on it while holding the mutex (`wait` releases the mutex while sleeping and re-takes it on waking); a worker that resets a failed piece to 0 calls `notify_one`. Always wait in a loop that re-checks the condition, because of **spurious wakeups**. Classic follow-up: print odd and even numbers alternately with two threads, using one mutex, one condition variable and a turn flag.

#### Deadlock

Deadlock needs all four **Coffman conditions**: mutual exclusion, hold and wait, no preemption, circular wait. Your code never holds two of its locks at the same time, so circular wait cannot happen. That is the answer to "can your code deadlock?". If you ever need two locks, always take them in a fixed global order, or use `std::scoped_lock`, which locks several mutexes without deadlocking.

#### volatile vs atomic

`tracker_running` is a plain `int` written by the console thread and read by others. Strictly, that is a data race (undefined behaviour in C++); the compiler may keep it in a register and never re-read it. `volatile` is **not** the fix: it stops the compiler caching the value, but gives no atomicity or ordering between cores; it is meant for memory-mapped hardware registers. The correct type is `std::atomic<bool>`.

#### shared_ptr for download state

Each `DownloadState` is held by a `shared_ptr` because detached worker threads and the main thread all use it, and nobody knows who finishes last. The reference count is updated atomically, so the object is freed only when the last user drops it. Note: the **count** is thread-safe, the object it points to is not; that is why the state still has its own mutex.

#### Concept 5: Tracker replication, consistency and CAP

#### What your sync is, in proper terms

- **Replication:** keeping copies of the same data on several machines, so one failure does not lose service.
- **Active-active (multi-master):** both trackers accept writes from clients. The alternative, **primary-backup**, sends all writes to one leader and copies them to the follower.
- **Operation-based replication:** you send the *operation* ("create_group g1 alice"), and the other tracker runs the same function. The alternative is **state-based**: send the resulting data. This idea underlies **state machine replication**: if every replica starts in the same state and applies the same operations in the same order, they end in the same state. Same order is the hard part.
- **Asynchronous and fire-and-forget:** the tracker replies to the client first and pushes the change afterwards, opening a new TCP connection per message, with no acknowledgement and no retry.

Result: **eventual consistency at best.** When both trackers are up and messages arrive, they converge quickly. There are three ways they can diverge for good:

1. **Lost update.** Tracker 2 is down when tracker 1 sends a change. The message is dropped. When tracker 2 restarts, it starts empty (state is in memory only) and only receives future changes. Every earlier user, group and file is missing on tracker 2.
2. **Conflicting writes.** Alice creates group "g1" on tracker 1 while Bob creates "g1" on tracker 2 at the same moment. Each succeeds locally, each sync is rejected by the other side ("already exists"). Now g1 has a different owner on each tracker.
3. **Network partition (split brain).** The link between trackers breaks but both stay up and keep serving clients. Their states drift apart, and nothing reconciles them when the link returns.

#### CAP theorem

When a **network partition** happens, a distributed system must choose between:

- **Consistency:** every read sees the latest write (behaves like a single machine), or
- **Availability:** every request to a live node gets a non-error answer.

Partitions cannot be avoided in real networks, so the real choice is C or A *during a partition*. Your system chooses **AP**: both trackers keep answering, and consistency is sacrificed. For a file-sharing tracker that is a reasonable choice: a slightly stale seeder list costs little, because the downloader verifies everything with hashes anyway.

Where you would want **CP** instead: user accounts and group ownership. Two different owners of one group, or two passwords for one user, is a real bug. A good answer: "I would make identity and group metadata CP (go through a leader or consensus) and keep seeder lists AP (cheap, self-correcting)."

**PACELC** extends CAP: if there is a Partition, choose A or C; **E**lse (normal operation) choose **L**atency or **C**onsistency. Your async sync picks latency in normal operation: the client gets an answer before the other tracker knows.

#### How to make it correct (the improvement interviewers want to hear)

**Step 1: reliable, ordered sync (still two trackers).**

- Give every operation a **sequence number** and write it to an **append-only log** on disk before applying it.
- Keep one long-lived sync connection; the receiver **acknowledges** each sequence number.
- Unacknowledged operations stay in an outbound queue and are resent. On restart, a tracker loads a **snapshot** plus the log, then asks its partner for every operation after its last sequence number ("catch-up").
- Make operations **idempotent** (applying one twice has no extra effect), so a resend after a lost ack is harmless. "Add seeder X" into a set is already idempotent; "increment counter" is not.

**Step 2: remove conflicts with a single leader.** Only the primary accepts writes; the backup forwards client writes to it, or rejects them. Then there is one order of operations. Failure detection uses **heartbeats**: if the backup misses several, it takes over.

**Step 3: the catch with two nodes.** If tracker 2 stops hearing tracker 1, it cannot tell "tracker 1 crashed" from "the link between us broke". If it promotes itself in the second case, there are two leaders: split brain. The standard solution is **consensus with a majority quorum** (Raft or Paxos) on **3 or 5 nodes**. A majority of 3 is 2, so one node can fail and the other two still agree. With exactly 2 nodes, a majority is both nodes, so a strongly consistent 2-node cluster cannot survive any failure. That is why etcd, ZooKeeper and Consul run 3 or 5 nodes.

**Raft in four lines:** nodes elect one leader per numbered term by majority vote; the leader appends each client write to its log and sends it to followers; an entry is **committed** once a majority has stored it, and only then applied and answered; if the leader dies, a new election picks a node whose log is at least as up to date as the majority's.

#### Failover and sessions

- Your client does **client-side failover**: it knows every tracker address from `tracker_info.txt` and tries the next one. Real systems put the trackers behind a load balancer or a DNS name with health checks, or use a service registry, so clients do not need a hard-coded list.
- "Logged in" is stored per connection on the tracker. After failover the new connection is not

| session_restore <user> |  | . Security hole: th |
|---|---|---|
| anyone could send | session_restore alice |  |

**token**: on login the tracker returns a random, unguessable token (or a signed token such as a JWT), both trackers can check it, and the client presents it on reconnect.

- **Retrying a command after failover** is only safe if the command is idempotent. If tracker 1 ran `join_group` and then crashed before replying, the retry on tracker 2 may apply it twice ("Request already pending"). Fix: give each request an ID so the server can recognise a duplicate.

#### Concept 6: The download engine and piece selection

#### Piece states

Each piece is in one of three states, kept in the `piece_status` array:

- **0, not started** → a worker claims it (under the lock) → **1, in progress**.
- **1 → 2, done** if the bytes arrive and the hash matches.
- **1 → 0** if every seeder fails or the hash does not match, so another attempt can claim it.

The middle state is what stops two workers fetching the same piece. Without it, "not done" would be the only information, and every worker would grab piece 0.

#### Sequential vs rarest-first

Your code picks the **lowest-numbered** free piece: sequential. In your system every seeder has the whole file, so rarity does not matter yet. In real swarms it matters a lot.

**Rarest-first** (what BitTorrent does): count how many connected peers have each piece, and download the piece the fewest peers have.

- If everyone downloads pieces in the same order, all peers hold the same early pieces and nobody can trade. Rarest-first spreads different pieces across peers, so peers can exchange with each other instead of all depending on the original seeder.
- If the only seeder leaves, the swarm can still finish the file as long as every piece exists somewhere. Rarest-first makes it likely that every piece has been copied before the seeder leaves.
- It needs each peer to announce which pieces it has (in BitTorrent, a **bitfield** message on connect, then **have** messages for each new piece).

Three refinements BitTorrent adds:

1. **Random first piece:** a new peer has nothing to trade, so it grabs any piece quickly instead of the rarest (rare pieces are slow to get).
2. **Strict priority:** once part of a piece is downloaded, finish it before starting others, so complete, shareable pieces appear sooner.
3. **Endgame mode:** near the end, request the last few missing pieces from *all* peers at once and cancel the duplicates when one arrives, so one slow peer cannot hold up 99% of a finished download.

When **sequential** is better: streaming. A video player needs piece 0 first. Streaming torrent clients use sequential order near the playback position and rarest-first elsewhere.

#### Which seeder to ask

Each worker tries seeders in the same list order, so the first seeder in the list gets almost every request while the others sit idle. Better options:

- Start each worker at a different seeder (round-robin), or pick randomly.
- Measure each seeder's speed and prefer fast ones.
- After a hash failure, skip that seeder for the rest of the download (blacklist).

#### Incentives: choking and tit-for-tat

Open P2P systems suffer from **free-riders**: people who download and never upload. BitTorrent answers with **tit-for-tat**: each peer uploads to the few peers (typically 4) that upload to it fastest, and **chokes** (refuses) the rest. Every 30 seconds it **optimistically unchokes** one random peer, to discover better partners and give newcomers a start. Your system needs none of this because groups are closed and trusted, but it is a good "what would change on the open internet" answer.

#### Writing pieces to disk

- **Pre-sizing the file:** you seek to the last byte and write one byte. On Linux this creates a **sparse file**: the size is set, but disk blocks are only allocated when written. It lets workers write any piece at its offset, in any order. `fallocate()` reserves the real disk space up front, so a full disk fails at the start instead of halfway through.
- **Writing at an offset:** piece i goes to byte i × 512 KB. Workers write different, non-overlapping ranges, so they do not need the lock for the write itself. Your code opens a new `ofstream` for each piece; a single file descriptor with `pwrite()` (write at an offset, without moving a shared file position) is cheaper and safe across threads.
- **`.part` then rename:** the file is downloaded as `name.part` and renamed only after the whole-file hash matches. `rename()` is **atomic** on one filesystem: other programs see either the old state or the complete file, never a half-written one. Browsers use the same trick (`.crdownload`, `.part`).

#### Worker count: min(seeders, 4)

More workers than seeders would mostly queue on the same peers; past a few parallel streams, the downloader's own bandwidth is the limit, and more threads only add switching and connection overhead. Four is a reasonable fixed cap. A better design adapts: keep a few requests open per peer and scale with measured throughput, as BitTorrent's request pipelining does.

#### Seeding after download

When a download completes, your client adds the file to its **local** seeding table, so its listener will serve it. It does **not** tell the tracker (the tracker supports an `add_seeder` command, but the client never sends it). So other peers never learn about the new copy, and the swarm does not grow. The fix is one message after the final hash check. Going further, BitTorrent lets a peer serve pieces it already has before finishing (partial seeding), which needs the bitfield and have messages above.

#### Design decisions: why A and not B

|  | Decision |  | Why you chose it |  | Alternative |  | When the alternative wins |
|---|---|---|---|---|---|---|---|
| Central tracker |  | Simple, instant lookup, natural home for users, groups and access control |  | DHT (Kademlia) |  | Open public network with no trusted server; no single point of failure |  |
| TCP |  | Files need every byte, in order; reliability and congestion control come free |  | UDP (or uTP, QUIC) |  | Real-time media; custom congestion control that gives way to other traffic |  |
| Plain-text commands |  | Easy to debug with nc, easy to parse, human-readable |  | Binary protocol with length prefix; gRPC with Protocol Buffers |  | High message rates, typed schemas, many services in different languages |  |
| Threads, one per connection |  | Simple blocking code; shared memory for download state |  | Thread pool; event loop with epoll; async I/O |  | Thousands of connections; bounded memory |  |
| SHA1 |  | Matches BitTorrent v1 and the assignment; fine for accidental corruption |  | SHA-256, BLAKE3, Merkle tree |  | Any untrusted or adversarial setting |  |
| 512 KB pieces |  | Fixed by the assignment; good balance for MB to GB files |  | Size chosen per file (256 KB to 4 MB) |  | Very large files (fewer hashes) or very small files (more parallelism) |  |
| State in memory |  | Fast; no database to set up |  | Database (SQLite, PostgreSQL) or |  | Any real deployment: a restart must not lose every |  |

|  | Decision |  | Why you chose it | Alternative snapshot plus log | user | When the alternative wins |
|---|---|---|---|---|---|---|
| Operation-based sync, async |  | Small messages; reuses the same functions for local and replicated changes |  | Ack-based log replication; Raft | When the copies must never disagree |  |
| 2 trackers |  | Survives one crash; simplest redundancy |  | 3 or 5 nodes with a majority quorum | Strong consistency plus fault tolerance |  |
| Pre-sized .part file, then rename |  | Pieces can be written in any order; the final file only appears once verified |  | Append in order; temporary chunk files merged at the end | Streaming in order; filesystems without sparse files |  |
| Hashes stored on the tracker |  | No separate .torrent file to distribute |  | .torrent file or magnet link plus DHT | No central server |  |
| Groups with owner approval |  | Access control: only members upload and share |  | Open sharing | Public content distribution |  |
| C++ with POSIX sockets |  | Full control over threads and memory; required by the course |  | Go (goroutines), Rust (safety), Python (speed of writing) | Production network service: Go or Rust remove whole classes of bugs |  |

#### Data structure choices (asked when you mention a map or set)

- **`std::map` for users and groups:** a red-black tree, O(log n) lookups, keys kept sorted, which makes `list_groups` print in alphabetical order for free.
- **`std::unordered_map` for group files:** a hash table, O(1) average lookups; order is not needed. Worst case O(n) if many keys collide.
- **`unordered_set<SeederInfo>` for seeders:** no duplicate seeders, O(1) insert and remove on `stop_share`. It needs a custom hash and `==`. Your hash is `hash(ip) XOR hash(port)`. XOR is a weak way to combine: equal parts cancel to 0, and swapped fields give the same result. A better combine is the `hash_combine` pattern from Boost (multiply, shift and add a constant), or hashing the string "ip:port".
- **`vector` for group members and requests:** checking membership is O(n) with `find`. Fine for small groups; an `unordered_set` would make it O(1) for large ones. A vector keeps join order, which you use to pick the next owner when the owner leaves.
- **`vector<int>` for piece status:** O(1) access by index. Finding a free piece is O(pieces) per claim, so O(pieces²) over a download. For 2,048 pieces that is negligible; a queue of free pieces would make each claim O(1).

#### Weak spots and honest answers

"I know that is a limitation, and this is how I would fix it" reads as mature engineering. Defending a bug reads badly.

#### Serious: these break things

1. **Large uploads do not fit in one read.** The upload message carries every piece hash on one line (about 41 bytes per piece). The tracker reads commands with a single `read()` into a 1,024-byte buffer. So any file above roughly 10 MB (about 22 pieces) arrives cut short: the hash count does not match and the upload fails, and the rest of the message is read as a garbage next command. The download reply has the same problem at a larger size: a 1 GB file has 2,048 hashes, about 84 KB, but the client reads once into a 64 KB buffer. *Fix:* proper framing. Read in a loop until the `\n` delimiter, or send a length prefix and read exactly that many bytes, as you already do for pieces. *Careful:* your README says 1 GB files were tested. If an interviewer asks, do not insist it worked unless you have re-checked it.
2. **Sync messages are lost when the other tracker is down,** and a restarted tracker comes back empty. Your report says messages are queued and resent; the code does not do that. *Fix:* sequence numbers, a persistent log, acknowledgements and catch-up on restart (Concept 5).

| e tracker sends | accept_request <gid> <owner> |  |
|---|---|---|
| gid owner user |  | ), so the parse fails and the other |

tracker never adds the member. After a failover, that member is not in the group. *Fix:* include the accepted user in the sync message. This is a one-line bug; say "I found it while revising".

4. **Downloaders never become seeders on the tracker.** The client starts serving locally but never sends `add_seeder`, so the swarm never grows beyond the original uploaders.
5. **Session restore trusts any user ID,** and passwords are stored and sent in plain text. *Fix:* a random session token returned at login; passwords stored as salted slow hashes (bcrypt, scrypt or Argon2); TLS on every connection.

#### Concurrency issues

| local_seeding_files |  | is written b |
|---|---|---|
| rving threads; | ongoing_downloads |  |

protects them. A `std::map` being modified while another thread reads it can crash. *Fix:* a mutex around each map (or a reader-writer lock, `std::shared_mutex`, since reads dominate).

7. **The wrong lock on upload.** The membership check reads `groups` while holding `session_mtx`, but `groups` is protected by `mtx`. A concurrent `leave_group` can modify the vector during the check. *Fix:* take `mtx`, or move the check into `operations.cpp`.
8. **`login_sync` writes `logged_in_users` without its lock,** and `tracker_running` is a plain `int` shared between threads. *Fix:* lock `session_mtx`; make the flag `std::atomic<bool>`.
9. **Polling instead of waiting:** workers sleep 100 ms when no piece is free. *Fix:* a condition variable.

#### Robustness and performance

10. **No timeouts:** a seeder that accepts and then hangs blocks a worker forever. *Fix:* `SO_RCVTIMEO` or `poll()` with a timeout.
11. **SIGPIPE:** writing to a crashed tracker can kill the client before failover runs. *Fix:* ignore SIGPIPE or use `MSG_NOSIGNAL`.
12. **A new TCP connection per piece:** handshake and slow start every 512 KB. *Fix:* one persistent connection per peer with pipelined requests.
13. **First-seeder hotspot and sequential selection** (Concept 6). *Fix:* spread workers across seeders; rarest-first once partial seeding exists.
14. **A bad seeder is retried:** after a hash mismatch the worker resets the piece but does not skip that seeder, so the next attempt often hits it again. *Fix:* per-seeder failure count and blacklist.

| streamsize |  | va |
|---|---|---|
| Fix: | uint32_t |  |

15. **Native byte order for the piece length;** writes a `streamsize` variable but only its first 4 bytes. Works between two little-endian machines only. *Fix:* `uint32_t` with `htonl`/`ntohl`.
16. **Unbounded threads:** one per connection on both sides. *Fix:* a thread pool or an event loop.
17. **Small gaps:** the tracker does not check group membership on `download_file`; `stop_share` only matches the exact IP and port; an empty (0-byte) file would make the pre-sizing seek to -1.

#### Scaling, production and real-world use

Navi asked a senior "how would you make each project cloud-native?"; Chubb asked "which real application works like this?"

#### Where this design is used for real

- **BitTorrent:** the direct model. Tracker, pieces, SHA1, seeders.
- **Napster (1999):** central index plus direct peer transfers, the same split as yours.
- **Code and container deployment inside companies:** Twitter's Murder and Facebook used BitTorrent-style transfer to push builds to thousands of servers; Uber's Kraken and Alibaba's Dragonfly distribute Docker images peer to peer, so a registry is not hit by every server at once.
- **Large model weights:** the same problem appears when hundreds of GPU machines must fetch the same multi-GB model file. P2P distribution (Dragonfly-style) is one answer. This is a good reply to "how would you combine this with GenAI?".
- **OS and game updates:** Windows Update Delivery Optimization can fetch update pieces from other PCs on your network; game launchers have used P2P for patches.
- **IPFS:** content addressed by hash, found through a Kademlia DHT, with Merkle-tree verification.

P2P vs a **CDN**: a CDN caches the file on servers near users; it is simpler and predictable but you pay for all the bandwidth. P2P shifts bandwidth cost to users, which pays off for very large files shared by many users at the same time.

#### Scaling the tracker

1. **Make trackers stateless.** Move users, groups and files into a shared store (PostgreSQL for accounts and groups, Redis for seeder lists with an expiry time). Then run many identical trackers behind a load balancer.
2. **Shard metadata** by file ID using **consistent hashing**, so each tracker node owns part of the key space and adding a node moves only about 1/N of the keys.
3. **Seeders announce periodically** (a heartbeat every few minutes) and expire if they stop. Today a seeder that crashes stays listed forever, and every download wastes attempts on it.
4. **Return a random subset of seeders** (BitTorrent returns about 50), not the full list, so the response stays small and load spreads.
5. **Cache hot metadata** in memory; piece hashes never change once uploaded.

#### Scaling the peers

- An **event loop** (`epoll`) or thread pool instead of a thread per connection.
- **Persistent connections with pipelined requests,** and 16 KB blocks within pieces.
- **Rarest-first and partial seeding,** so new peers contribute bandwidth immediately.
- **Upload slots and rate limits,** so one peer cannot saturate another's connection.

#### NAT: the big real-world problem you did not have to solve

On a home network, your machine sits behind a router doing **NAT** and has no public IP address. Other peers cannot connect to your listening port. Your system works because every test peer was on one machine or one LAN. The solutions:

- **UPnP / NAT-PMP:** the client asks the home router to forward a port.
- **Hole punching:** both peers learn their public address from a **STUN** server and send packets to each other at the same time, so each router lets the other's replies in. Easier with UDP than TCP.
- **Relay (TURN):** when nothing else works, traffic goes through a relay server, at a cost in bandwidth.

#### Cloud-native version

- Package tracker and peer as **containers**; run trackers on Kubernetes as a Deployment with several replicas behind a Service, with **liveness and readiness probes** replacing your hand-written failover.
- Store state in a managed database, so a crashed pod restarts with nothing lost.
- **TLS** on every connection (mutual TLS between services); secrets such as signing keys in a secret manager.
- Use **gRPC with Protocol Buffers** for client-tracker calls: typed messages, built-in framing and HTTP/2 streams, instead of hand-parsed text. Keep the peer transfer as raw TCP (or QUIC) for speed.

#### What to monitor (Navi asked a senior "which metrics would you watch?")

|  | Metric |  | What it tells you |
|---|---|---|---|
| Tracker request latency (p50, p99) and error rate |  | Is the index healthy and fast? |  |
| Sync lag (last operation applied vs last sent) |  | Are the replicas drifting apart? |  |
| Active seeders per file |  | Which files are at risk of becoming unavailable? |  |
| Download throughput per peer and time to complete |  | User experience |  |

|  | Metric |  | What it tells you |  |  |
|---|---|---|---|---|---|
| Piece hash failure rate, per seeder |  | Corrupt or malicious peers |  |  |  |
| Piece retries and connection failures |  | Dead seeders still listed; network trouble |  |  |  |
| Threads, open sockets, memory per process |  | Resource leaks; thread-per-connection limits |  |  |  |
| Logging: structured logs (JSON with request ID, user, group, file, piece index) instead of |  |  |  | cout | , so you can |

trace one download across client and tracker. Add a request ID that travels with each command, which also makes retries after failover idempotent.

#### Question bank

#### Opening questions

1. **Explain your project.** Use the 2-minute pitch, then offer to draw the architecture.
2. **What problem does it solve?** Distributing one file to many users without one server paying for all the bandwidth or being a single point of failure.
3. **What was the hardest part?** Concurrency in the downloader: making sure workers never fetch the same piece, while not holding a lock during network transfers. (Or: keeping two trackers consistent.)
4. **What did you learn?** TCP is a byte stream, so framing is your job; shared state must be designed before threads are added; replication is easy until something fails.

#### P2P and design

5. **Does the file go through the tracker?** No, only metadata and hashes. Bytes go peer to peer.
6. **What if the only seeder goes offline mid-download?** Pieces already done stay done; remaining pieces fail and are retried; the download waits until a seeder returns. Data on disk is never corrupt, because only verified pieces are written.
7. **What if a seeder sends wrong data?** The piece hash fails, the piece is reset and retried. Improvement: blacklist that seeder.
8. **Why a tracker and not a DHT?** Simpler, consistent, and you need users, groups and access control anyway.
9. **How is this different from BitTorrent?** Same core (tracker, pieces, SHA1). Missing: rarest-first, partial seeding, choking, persistent pipelined connections, DHT and magnet links.
10. **Why groups?** Access control: only members can upload and see files, with the owner approving members.

#### Hashing

11. **Why SHA1 and not SHA-256?** BitTorrent v1 compatibility and assignment spec; fine for accidental corruption; for adversarial peers SHA-256 is better because SHA1 collisions are practical since 2017.
12. **Why hash both pieces and the whole file?** Pieces localise errors to 512 KB and identify bad peers; the whole-file hash checks end to end, including your own write logic.
13. **Can two different pieces have the same SHA1?** In theory yes (pigeonhole: infinite inputs, 2^160 outputs). By accident, practically never. Deliberately, collisions can be manufactured, but forging data to match an *existing* hash (second preimage) is still infeasible.
14. **How does hashing a 1 GB file avoid using 1 GB of memory?** SHA1 processes 64-byte blocks; you stream 8 KB chunks through Init, Update, Final.

#### Networking

15. **Why TCP?** Every byte must arrive in order; you get retransmission, ordering, flow and congestion control.
16. **TCP is a stream: how do you know where a message ends?** Newline delimiter for commands, 4-byte length prefix for pieces. Admit the single-read weakness on commands.
17. **How does one port serve many clients?** `accept()` returns a new socket per connection; connections are told apart by the 4-tuple.
18. **accept() blocks. How does your tracker shut down?** Non-blocking listen socket, polled every 100 ms against a running flag. Better: `select`/`poll` with a timeout, or `epoll`.
19. **What does `listen(fd, 5)` mean?** Up to 5 completed connections wait in the kernel queue for `accept()`.
20. **What is SO_REUSEADDR for?** Restart the server immediately while old connections sit in TIME_WAIT.
21. **How do you detect a dead tracker?** `write()` fails or `read()` returns 0 or -1, then the client fails over.
22. **What is TCP slow start, and how does it affect you?** A new connection starts with a small window that doubles each round trip; with one connection per piece, each piece starts slow.

#### Concurrency

23. **Where did you use a mutex and why?** On tracker maps (many client threads) and on each download's piece table (many workers). Without it, two workers could claim the same piece and the completed count could lose updates.
24. **Why threads and not processes?** Workers share the piece table; threads are cheaper to create and switch. The trade-off is that one crashing thread kills the process.
25. **What are thread pools and why use one?** A fixed set of threads taking tasks from a queue; it bounds resource use and removes creation cost. You use thread-per-connection and would move to a pool to scale.
26. **Can your code deadlock?** No: no thread ever holds two locks at once, so there is no circular wait.
27. **Mutex vs semaphore: where would a semaphore fit?** Capping concurrent uploads at N (a counting semaphore initialised to N).
28. **Why condition variables?** To replace the 100 ms sleep-and-check loop: sleep until notified.
29. **Why does a worker release the lock before downloading?** Holding it during network I/O would serialise all workers.
30. **Is `volatile` enough for your shutdown flag?** No; use `std::atomic<bool>`. `volatile` gives no atomicity or memory ordering between threads.

#### Distributed systems

31. **How are the trackers kept in sync?** Each change is sent as an operation to the other tracker, which runs the same function. Asynchronous, fire-and-forget.
32. **What if tracker 2 is down during a sync?** The message is lost; when tracker 2 restarts it is empty. Fix: log, sequence numbers, acks, catch-up.
33. **Where does your system sit in CAP?** AP: both trackers keep serving during a partition and may diverge.
34. **Why not just use 3 trackers?** With a majority quorum, 3 nodes tolerate 1 failure while staying consistent; 2 nodes cannot.
35. **Explain Raft in a minute.** Leader election by majority per term; leader replicates log entries; committed when a majority stores them; a new leader must have an up-to-date log.
36. **Is session restore secure?** No, it trusts the user ID. Use a session token.

#### OS questions that grow out of this project

37. **What happens when you call `read()` on a socket?** A system call: the CPU switches from user mode to kernel mode via a trap; the kernel copies data from the socket's receive buffer into your buffer, or puts the thread to sleep until data arrives; then it returns to user mode.
38. **What is a file descriptor?** An index into the process's table of open files; sockets and files are both descriptors, which is why `read`/`write` work on both.
39. **When you write a piece to the file, is it on disk?** Not necessarily: it lands in the OS page cache and is flushed later. `fsync()` forces it to disk, which matters if you want downloads to survive a power cut.
40. **What is a sparse file?** A file whose size is set but whose unwritten regions have no disk blocks yet; reading them returns zeros.

#### "What would you improve?"

Pick three, in this order: framing for large messages; reliable, ordered replication with a log (or 3 nodes with Raft); security (tokens, hashed passwords, TLS). Then mention rarest-first with partial seeding if they want more.

#### HR angle and words to avoid

#### HR and managerial questions about this project

- **How did you plan it?** Break it into milestones: user and group commands, then upload metadata, then single-peer download, then parallel download, then tracker sync and failover. Testing each layer before the next.
- **What went wrong?** A real bug you hit and how you found it: say, a race on the piece table, or a socket read returning fewer bytes than expected. Debugging story in STAR form: Situation, Task, Action, Result.
- **If you did it again?** Design the protocol and framing first; persistence and replication log from day one; tests for tracker failure earlier.

#### Words to use only if you can defend them

|  | If you say |  | Expect |  | Safer wording |
|---|---|---|---|---|---|
| "Strongly consistent" or "ordered and atomic sync" |  | "Show me how", then the lost-message case |  | "Eventually consistent while both trackers are up" |  |
| "Queued and resent" |  | "Where is the queue?" (there is none) |  | "Lost if the peer is down; I would add a log and acks" |  |
| "Fault tolerant" |  | Split brain, restart with empty state |  | "Survives one tracker crash for new operations" |  |
| "Rarest-first" |  | It is not implemented |  | "Sequential now; rarest-first is the next step" |  |
| "Scalable to millions" |  | Thread per connection, NAT, in-memory state |  | "Designed for a LAN; here is how I would scale it" |  |
| "Secure" |  | Plain-text passwords, session restore |  | "Integrity is protected; authentication is basic" |  |
| "Tested with 1 GB files" |  | The single-read framing limit |  | Only if you have re-checked it on the code you show |  |

#### Final checklist before the interview

- ☐ Draw the architecture from memory in under a minute
- ☐ Explain the download flow step by step, including the three piece states
- ☐ Explain framing (delimiter vs length prefix) and why TCP needs it
- ☐ Explain why SHA1, and when you would switch to SHA-256
- ☐ Explain one race condition in your code and how the mutex prevents it
- ☐ Explain the sync design, its three divergence cases and CAP
- ☐ Name three improvements and say how you would build each
- ☐ Re-check weak spots 1 to 5 against your final code
