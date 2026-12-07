[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Computer Networks - Complete Interview Notes.pdf](<Computer Networks - Complete Interview Notes.pdf>)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Computer Networks: Complete Interview Notes

*Taught from zero to advanced, like a semester course. Networking appears in Qualcomm, Apple, MathWorks, Oracle, SAP, Microsoft, Navi and Typeface interviews, usually as: **"what happens when you type a URL?"**, TCP vs UDP, the TCP handshake and congestion control, DNS, HTTP vs HTTPS and TLS, certificates, REST/SOAP/gRPC, sockets, and routing/subnetting. The last units contain the **PYQs with model answers** and **extra expected questions**.*

**How to use:** read in order, and **run the commands** (`ping`, `traceroute`, `nslookup`, `curl -v`, `netstat`, `tcpdump` /Wireshark) while reading. Each unit ends with a "Say it in the interview" line or traps.

### Table of Contents

1. Basics: network types, switching, delays, the OSI and TCP/IP models
2. Physical and Data Link layer: Ethernet, ARP, switches, error detection, flow control
3. Network layer: IP addressing, subnetting, NAT, DHCP, ICMP, routing
4. Transport layer: TCP, UDP, handshake, flow and congestion control, slow start
5. Application layer: HTTP/1.1, HTTP/2, HTTP/3, cookies, REST vs SOAP vs gRPC, WebSockets, DNS, email
6. Network security: cryptography, hashes, certificates (X.509), TLS and HTTPS, JWT, attacks
7. Socket programming, I/O models and servers
8. Load balancers, proxies, CDNs, P2P and BitTorrent
9. "What happens when you type a URL?" and networking tools
10. PYQs with model answers
11. More expected questions

## UNIT 1: Basics, Delays, OSI and TCP/IP Models

### 1.1 What is a computer network?

A **computer network** is a set of devices (hosts) connected by **links** that exchange data using agreed rules called **protocols**.

- **Node/host/end system:** computers, phones, servers. **Intermediate devices:** routers, switches.
- **Links:** wired (copper, fibre) or wireless (Wi-Fi, 5G).
- **Protocol:** a set of rules defining the **format** and **order** of messages and the **actions** on sending/receiving them (HTTP, TCP, IP).

**By scale: PAN** (personal, Bluetooth) < **LAN** (building/campus, Ethernet/Wi-Fi) < **MAN** (city) < **WAN** (country/world; the Internet is the network of networks). **Topologies:** bus, star (most LANs, with a central switch), ring, mesh, tree. **Client–server vs peer-to-peer:** in client–server a dedicated server serves many clients; in **P2P** every peer is both client and server (BitTorrent).

### 1.2 Switching

|  | Circuit switching |  | Packet switching |  |
|---|---|---|---|---|
| Path | A dedicated end-to-end circuit is set up before data flows |  | Data is split into packets, each routed independently (store-and-forward) |  |
| Resource use | Reserved even when idle (wasteful) |  | Statistical multiplexing: shared by many users (efficient) |  |
| Delay | Setup delay, then constant |  | Variable (queuing) |  |
| Example | Old telephone network |  | The Internet |  |
| Reliability | Predictable QoS |  | Possible loss/reordering (handled by upper layers) |  |
| Store-and-forward: a router must receive the whole packet before forwarding it. Packet switching can be datagram (connectionless, like IP) or virtual circuit (connection-oriented, like MPLS/ATM). 1.3 Delays, throughput, bandwidth (numerical questions) Total nodal delay = processing + queuing + transmission + propagation. |  |  |  |  |
| Delay |  | Formula |  | Meaning |
| Transmission (Tt) |  | L / R (packet length bits / link rate bps) |  | time to push all bits onto the link |

| Delay | Formula | Meaning |
|---|---|---|
| Propagation (Tp) | d / s (distance / signal speed, ~2×10⁸ m/s in fibre/copper) | time for a bit to travel the length of the link |
| Queuing | depends on traffic | waiting in the router buffer |
| Processing | microseconds | header check, routing lookup |

**Example:** L = 1500 bytes = 12,000 bits, R = 10 Mbps, d = 2000 km. Tt = 12000 / 10⁷ = **1.2 ms**; Tp = 2×10⁶ / 2×10⁸ = **10 ms**. For N hops with store-and-forward and one packet: total ≈ N·(L/R) + propagation.

- **Bandwidth:** capacity (bits per second) of a link. **Throughput:** actual achieved rate (limited by the bottleneck link). **Latency/RTT:** time for a small packet to go and come back. **Jitter:** variation in delay. **Bandwidth–delay product** = bandwidth × RTT = bits "in flight" (the window size needed to keep a pipe full).
- **Pipe analogy:** bandwidth is the width of the pipe, latency is its length.

### 1.4 Layered architecture: why layers?

Layering **divides the complex problem** of communication into smaller pieces. Each layer provides a **service to the layer above** and uses the service of the layer below; layers can change independently (modularity, interoperability).

#### The OSI model (7 layers) and the TCP/IP model (4/5 layers)

```
   OSI (7)                   TCP/IP (4)            PDU            Examples / devices
+--------------+
| 7 Application|                                               HTTP, DNS, SMTP, FTP, SSH
| 6 Presentation|----------> Application          Data         encryption, compression, encoding (TLS, JPEG)
| 5 Session    |                                               sessions, sockets, RPC
+--------------+
| 4 Transport  |----------> Transport            Segment/      TCP, UDP (ports)
|              |                                    Datagram +--------------+
| 3 Network    |----------> Internet             Packet        IP, ICMP, routers
+--------------+
| 2 Data Link  |----------> Network access       Frame         Ethernet, Wi- Fi, ARP, switches, MAC
| 1 Physical   |            (Link)               Bits          cables, hubs, repeaters, signals
+--------------+
```

**Mnemonic (7 → 1):** *All People Seem To Need Data Processing.*

| Layer | Main job |
|---|---|
| Application | Network services for apps (HTTP, DNS, SMTP) |
| Presentation | Data translation, encryption/decryption, compression |
| Session | Establish, manage, terminate sessions; synchronization |
| Transport | End-to-end process-to-process delivery (ports), reliability, flow and congestion control |
| Network | Host-to-host logical addressing (IP), routing across networks |
| Data Link | Node-to-node delivery on one link, framing, MAC addressing, error detection, access control |
| Physical | Bits on the wire: voltage, cables, connectors, signalling |

**OSI vs TCP/IP:** OSI is a **reference/theoretical** model (protocol-independent, 7 layers); TCP/IP is the **implemented** one (protocols first, 4 layers: application merges the top 3 OSI layers; link merges the bottom 2). In practice we use the **5-layer hybrid** (application, transport, network, link, physical).

#### Encapsulation and de-encapsulation

On sending, each layer **adds its header** (the data link layer also adds a trailer); on receiving, each layer **strips** its header.

```
Application:      [ HTTP request data ]
Transport:   [TCP hdr][ HTTP request data ]                 -> segment Network:  [IP hdr][TCP hdr][ HTTP request data ]            -> packet
Link: [Eth hdr][IP hdr][TCP hdr][ HTTP data ][Eth trailer]  -> frame
```

**Addressing at each layer:** application: domain name/URL; transport: **port**; network: **IP address** (logical, end-to-end, may be rewritten by NAT); link: **MAC address** (physical, changes at every hop).

**Say it in the interview:** *"The transport layer delivers data between processes using ports; the network layer delivers packets between hosts using IP and routing; the link layer delivers frames between adjacent nodes using MAC addresses."*

## UNIT 2: Physical and Data Link Layers

### 2.1 Physical layer in brief

Transmission media: **twisted pair** (UTP, Ethernet), **coaxial**, **optical fibre** (light, high bandwidth, immune to EM noise), **wireless** (radio, microwave, satellite). Signals: **analog/digital**; encoding (NRZ, Manchester). **Hub:** a multi-port repeater that broadcasts bits to all ports (layer 1; one collision domain). **Repeater:** regenerates the signal.

### 2.2 Data link layer: functions

1. **Framing:** marking where a frame begins/ends (flag bytes with byte stuffing, bit stuffing, length fields).
2. **Physical (MAC) addressing.**
3. **Error detection (and sometimes correction).**
4. **Flow control** between adjacent nodes.
5. **Media access control** on shared media.

**MAC address:** 48-bit hardware address (e.g. `3C:22:FB:9A:01:7E`), first 24 bits = **OUI (vendor)**, unique per NIC. Broadcast MAC = `FF:FF:FF:FF:FF:FF`.

**Ethernet frame:** `Preamble(7) | SFD(1) | Dest MAC(6) | Src MAC(6) | Type/Length(2) | Payload(46–1500) | FCS/CRC(4)`. The payload limit **1500 bytes = MTU** (Maximum Transmission Unit); minimum frame 64 bytes.

### 2.3 Hub vs switch vs router (frequently asked)

| Device | Layer | Forwards based on | Collision domain | Broadcast domain |
|---|---|---|---|---|
| Hub | 1 | nothing (repeats to all ports) | one for all ports | one |
| Bridge/Switch | 2 | MAC address | one per port | one (unless VLANs) |
| Router | 3 | IP address | per port | one per port (separates broadcast domains) |

**Switch learning:** a switch keeps a **MAC address table (CAM table)**: when a frame arrives on port *p* with source MAC *S*, it records *S → p*. For a frame to destination *D*: if *D* is in the table, forward only to that port; if unknown (or broadcast), **flood** to all ports except the incoming one. Self-learning and no loops (need **Spanning Tree Protocol** if the topology has loops).

**VLAN:** logically splits one physical switch into several broadcast domains (security, less broadcast traffic); inter-VLAN traffic needs a router.

### 2.4 ARP: Address Resolution Protocol (VERY common)

**Problem:** the IP layer knows the next hop's **IP address**, but the frame needs its **MAC address**. ARP maps IP → MAC **within the same LAN**.

**Steps:** Host A (IP 192.168.1.10) wants to send to B (192.168.1.20):

1. A checks its **ARP cache**. Miss → A **broadcasts** an *ARP request* (dest MAC `FF:FF:FF:FF:FF:FF`): *"Who has 192.168.1.20? Tell 192.168.1.10."*
2. All hosts on the LAN receive it; only B replies with a **unicast ARP reply**: *"192.168.1.20 is at MAC BB:BB..."*.
3. A caches the mapping (with a timeout) and sends the frame.
- **For a destination on another network:** A ARPs for the **default gateway's** MAC (the IP stays the final destination; the Ethernet destination is the router).
- **Gratuitous ARP** announces/updates a host's own mapping. **RARP/DHCP** do the reverse role. **ARP spoofing/poisoning** (a malicious host sends fake replies) enables man-in-the-middle attacks.
- `arp -a` shows the cache.

### 2.5 Media access control

- **CSMA/CD** (Ethernet on shared media): *carrier sense* (listen first), *multiple access*, *collision detection* (stop on collision, send a jam signal, **binary exponential backoff**). Needs minimum frame size ≥ 2×propagation delay. Obsolete with full-duplex switches (no collisions).
- **CSMA/CA** (Wi-Fi 802.11): radio can't detect collisions while transmitting, so it **avoids** them with random backoff and optional **RTS/CTS**; uses ACKs; solves the **hidden terminal problem**.
- Other: ALOHA (pure efficiency 18.4%, slotted 36.8%), token ring.

### 2.6 Error detection

- **Parity bit** (detects odd number of bit errors), **2D parity**, **Checksum** (sum of 16-bit words, 1's complement; used in IP/TCP/UDP), **CRC** (Cyclic Redundancy Check; very strong, used in Ethernet FCS).
- **CRC computation (mod-2 division):** to send data D with generator G of r+1 bits: append **r zeros** to D, divide by G using **XOR**, and append the **remainder** to D. The receiver divides the received frame by G; **remainder 0 → no detected error**.

**Example:** D = `1101011011`, G = `10011` (r = 4). Append four zeros → `11010110110000`. The mod-2 division gives remainder **`1110`** , so transmit `1101011011 1110`. CRC detects all single-bit errors, all odd-count errors (when G has factor x+1), all burst errors ≤ r bits.

- **Error correction: Hamming code** (check bits at power-of-2 positions; corrects 1-bit errors; needs `2^r ≥ m + r + 1`), FEC.

### 2.7 Flow control and sliding window

**Flow control** stops a fast sender from overwhelming a slow receiver. Let **a = Tp / Tt** (propagation delay / transmission time).

- **Stop-and-wait:** send one frame, wait for ACK. **Efficiency = 1 / (1 + 2a)** (poor on long, fat links).
- **Go-Back-N (GBN):** sender window up to **N = 2ᵏ − 1** frames (k-bit sequence numbers), receiver window **1** (accepts only in order, cumulative ACKs). On a timeout/loss, the sender **retransmits that frame and every frame after it**. Efficiency **N / (1 + 2a)**.
- **Selective Repeat (SR):** sender and receiver windows both **2ᵏ⁻¹** (receiver buffers out-of-order frames; **individual ACKs**); only the lost frame is retransmitted. Better with high error rates, more complex.
- **Piggybacking:** carry ACK in a data frame going the other way.
- TCP's window mechanism is a **byte-oriented sliding window** (Unit 4).

## UNIT 3: Network Layer: IP, Subnetting, NAT, DHCP, ICMP, Routing

### 3.1 Functions

**Logical addressing**, **forwarding** (moving a packet from a router's input port to the correct output port using the forwarding table: *data plane*), **routing** (computing the forwarding tables/paths: *control plane*), fragmentation, congestion control. Service model: IP is **best-effort**, **connectionless**, unreliable: it may drop, duplicate, delay or reorder packets; reliability is TCP's job.

### 3.2 IPv4 header (20–60 bytes)

```
Version(4) | IHL | ToS/DSCP | Total Length | Identification | Flags(DF,MF) | Fragment Offset | TTL | Protocol | Header Checksum | Source IP | Destination IP | Options
```

- **TTL (Time To Live):** decremented at every router; at 0 the packet is dropped and an ICMP *Time Exceeded* is sent. Prevents infinite loops (and is how `traceroute` works).
- **Protocol:** 6 = TCP, 17 = UDP, 1 = ICMP.
- **Fragmentation:** if a packet > the link's MTU, a router splits it (Identification, MF flag, Fragment offset in 8-byte units); only the **destination** reassembles. The **DF** (Don't Fragment) bit makes the router drop and signal instead (used by **Path MTU Discovery**).

### 3.3 IPv4 addressing

A 32-bit address written in dotted decimal (`192.168.10.130`), split into a **network (prefix)** part and a **host** part.

**Classful (historical):**

| Class | First octet | Default mask | Hosts | Use |
|---|---|---|---|---|
| A | 1–126 | /8 (255.0.0.0) | 16.7 M | huge networks |
| B | 128–191 | /16 | 65,534 |  |
| C | 192–223 | /24 | 254 | small LANs |
| D | 224–239 | — | — | multicast |
| E | 240–255 | — | — | experimental |

(127.0.0.0/8 is **loopback**, `127.0.0.1` = localhost.)

**Private (RFC 1918) ranges** (not routable on the Internet): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. **APIPA/link-local:** `169.254.0.0/16`. **Special:** `0.0.0.0` (unspecified/default route), `255.255.255.255` (limited broadcast).

**CIDR (Classless Inter-Domain Routing):** the prefix length is arbitrary: `a.b.c.d/n` (n network bits). It enables **subnetting** (splitting) and **supernetting/route aggregation** (merging).

#### Subnetting worked example

Network `192.168.10.0/24` split into 4 subnets: borrow **2 host bits** → `/26`, mask `255.255.255.192`.

- Block size = 256 − 192 = **64**. Subnets: `.0`, `.64`, `.128`, `.192`.
- Each subnet has 2⁶ = 64 addresses → **62 usable hosts** (minus the network and broadcast addresses).
- For `192.168.10.130/26`: **network = 192.168.10.128**, **broadcast = 192.168.10.191**, usable hosts **.129–.190**.
- **Formulas:** usable hosts = 2^(32−n) − 2; number of subnets = 2^(borrowed bits).
- **Network address:** IP AND mask. **Broadcast:** network OR (NOT mask).
- **VLSM:** different masks for different subnets to avoid waste. **Route aggregation:** `192.168.0.0/24` + `192.168.1.0/24` → `192.168.0.0/23`.

#### Same-subnet test (how a host decides whether to use the gateway)

If `(my IP AND mask) == (dest IP AND mask)` the destination is on the **same LAN** (ARP for it directly); otherwise send to the **default gateway**.

### 3.4 IPv6 in brief

128-bit addresses (`2001:db8::1`), eliminating NAT's necessity, **no fragmentation by routers**, simplified header (40 bytes), no broadcast (multicast/anycast instead), built-in autoconfiguration (SLAAC), mandatory IPsec support. Transition: dual stack, tunneling, translation.

### 3.5 NAT/PAT

**Network Address Translation** lets many hosts with **private** addresses share **one public IP**. A **NAT router** rewrites the source IP (and, for **PAT/NAPT**, the **source port**) of outgoing packets and keeps a **translation table**: `(private IP:port) ↔ (public IP:port)`; replies are translated back.

- **Pros:** saves IPv4 addresses; hides internal hosts. **Cons:** breaks end-to-end principle, problems for inbound connections/P2P (need port forwarding, STUN/hole punching), complicates some protocols (FTP, IPsec).

### 3.6 DHCP (how a device gets an IP): DORA

**D**iscover (client broadcasts, src 0.0.0.0 → 255.255.255.255, UDP 68→67) → **O**ffer (server proposes an IP) → **R**equest (client requests that IP) → **A**cknowledge (server confirms with a **lease** time). Provides IP, subnet mask, **default gateway, DNS servers**. Renewal at 50% of lease.

### 3.7 ICMP (Internet Control Message Protocol)

Error reporting and diagnostics carried in IP packets (protocol 1): *Echo request/reply* (**ping**), *Destination unreachable*, *Time exceeded* (TTL expired), *Redirect*. **Traceroute** sends packets with TTL = 1, 2, 3...; each router that drops one returns *Time Exceeded*, revealing the path and per-hop RTT.

### 3.8 Routing

**Forwarding table lookup uses longest prefix match:** among all matching prefixes, choose the most specific. Example: routes `10.0.0.0/8 → A`, `10.1.0.0/16 → B`; a packet for `10.1.2.3` goes to **B**. The **default route** `0.0.0.0/0` matches everything.

#### Routing algorithms

- **Static vs dynamic** routing. **Intra-domain (IGP)** vs **inter-domain (EGP)**.
- **Distance Vector (Bellman–Ford):** each router tells **neighbors** its distance to every destination; `D_x(y) = min over neighbors v { c(x,v) + D_v(y) }`. Simple, but slow convergence and the **count-to-infinity problem** (bad news travels slowly). Mitigations: **split horizon**, **poison reverse**, hold-down timers, max hop count (16 in **RIP**). Protocol: **RIP**.
- **Link State (Dijkstra):** every router **floods** its link costs (LSAs) to **all** routers, so each has the full topology map and runs **Dijkstra's shortest path** locally. Fast convergence, more memory/CPU. Protocol: **OSPF** (areas, cost metric, IS-IS similar).
- **Path Vector: BGP (Border Gateway Protocol)** between **autonomous systems (AS)**: advertises full **AS paths** (prevents loops), applies **policies** (business relationships), runs over **TCP port 179**; the glue of the Internet.

|  | Distance Vector | Link State |
|---|---|---|
| Knowledge | Distances to destinations via neighbors | Entire topology |
| Messages | To neighbors only | Flooded to all |
| Algorithm | Bellman–Ford | Dijkstra |
| Convergence | Slow, count-to-infinity | Fast |
| Example | RIP | OSPF |

**Router internals:** input ports → switching fabric → output ports with buffers (queuing/loss), plus the routing processor. **Default gateway:** the router a host uses for off-subnet traffic.

**Say it in the interview:** *"IP is best-effort and connectionless; routers forward each packet by longest-prefix match on the destination IP, and routing protocols (OSPF inside an AS, BGP between ASes) build the forwarding tables."*

*(Document continues: Unit 4 Transport layer onward.)*

## UNIT 4: Transport Layer: Ports, UDP, TCP, Flow and Congestion Control

### 4.1 What the transport layer does

The network layer delivers packets **host to host**; the transport layer delivers data **process to process** (between two applications), adding **multiplexing/demultiplexing**, and (for TCP) reliability, ordering, flow control and congestion control.

- **Port:** a 16-bit number (0–65535) identifying a process on a host. **Well-known** 0–1023 (HTTP 80, HTTPS 443, SSH 22, DNS 53, SMTP 25), **registered** 1024–49151, **ephemeral/dynamic** 49152–65535 (chosen by the OS for client sockets).
- **Socket:** an endpoint = **(IP address, port)**. A TCP **connection** is uniquely identified by the **4-tuple (src IP, src port, dst IP, dst port)** (plus protocol): that's how a server on port 443 can serve thousands of clients on the same port.
- **Multiplexing** (sender): many apps share one network layer, each segment tagged with ports. **Demultiplexing** (receiver): deliver each segment to the right socket.

| Port | Service | Port | Service |
|---|---|---|---|
| 20/21 | FTP data/control | 80 | HTTP |
| 22 | SSH | 110 / 143 | POP3 / IMAP |
| 23 | Telnet | 123 | NTP |
| 25 | SMTP | 443 | HTTPS |
| 53 | DNS (UDP/TCP) | 3306 / 5432 | MySQL / PostgreSQL |
| 67/68 | DHCP | 6379 / 27017 | Redis / MongoDB |

### 4.2 UDP: User Datagram Protocol

**Connectionless, unreliable, message-oriented, minimal.**

- Header only **8 bytes**: `Source port | Dest port | Length | Checksum`.
- **No handshake, no ACKs, no retransmission, no ordering, no flow/congestion control.** Each datagram is independent; datagram boundaries are preserved.
- **Why use it?** Lower **latency** and **overhead**, no connection setup, can **broadcast/multicast**, the application decides how to handle loss. **Uses:** DNS, DHCP, VoIP/video calls, live streaming, online games, NTP, SNMP, **QUIC (HTTP/3)**.

### 4.3 TCP: Transmission Control Protocol

**Connection-oriented, reliable, ordered, byte-stream, full-duplex, with flow control and congestion control**, point-to-point (no multicast).

#### TCP header (20–60 bytes)

```
| Source port (16)        | Destination port (16)   |
| Sequence number (32)                              |
| Acknowledgment number (32)                        |
| Data offset | Reserved | Flags | Window size (16)  |
| Checksum (16)           | Urgent pointer (16)     |
| Options (MSS, Window Scale, SACK, Timestamps) ... |
```

**Flags:** `SYN` (open connection, sync sequence numbers), `ACK` (acknowledgment field valid), `FIN` (sender is finished), `RST` (abort/reset), `PSH` (push data to the application now), `URG`.

#### Sequence and acknowledgment numbers

TCP numbers **bytes**, not segments. The **sequence number** is the byte number of the first data byte in the segment; the **ACK number** is the **next byte expected** (cumulative ACK: "I've received everything up to byte N−1"). **MSS** (Maximum Segment Size, typically 1460 = MTU 1500 − 20 IP − 20 TCP) is negotiated in the SYN.

### 4.4 Connection establishment: the three-way handshake (asked at Typeface, Microsoft)

```
Client                                   Server (LISTEN)
  |---- SYN, seq = x ------------------>|        client picks Initial Sequence Number x
  |<--- SYN+ACK, seq = y, ack = x+1 ----|        server picks its ISN y, acknowledges x
  |---- ACK, ack = y+1 ---------------->|        client acknowledges y; both are ESTABLISHED
  |==== data ===========================|
```

**Why three steps?** Both sides must (1) **synchronize their initial sequence numbers** and (2) **confirm the other can receive**. Two steps would leave the server unsure the client got its ISN; it also protects against **old delayed duplicate SYNs** creating phantom connections. ISNs are **random** (security against spoofing/blind injection).

- A SYN "consumes" one sequence number, so the ACK is x+1.
- **SYN flood attack:** an attacker sends many SYNs and never completes, filling the server's half-open queue. **Defence: SYN cookies** (encode state in the ISN, allocate nothing until the final ACK), rate limiting, bigger backlog.
- Handshake costs **1 RTT** before data (TLS adds more; HTTP/3 reduces this).

### 4.5 Reliable data transfer

TCP provides reliability using: **sequence numbers** (ordering, duplicate detection), **cumulative ACKs**, **retransmission timers**, **checksum** (error detection), **flow control**, **congestion control**.

- **Retransmission timeout (RTO):** the sender starts a timer per window; if no ACK arrives in time, retransmit. RTO must exceed the RTT, so TCP measures it: `EstimatedRTT = (1−α)·EstimatedRTT + α·SampleRTT` (α = 0.125), `DevRTT = (1−β)·DevRTT + β·|SampleRTT − EstimatedRTT|` (β = 0.25), **`RTO = EstimatedRTT + 4·DevRTT`** ; exponential back-off on repeated timeouts. (Karn's rule: don't sample retransmitted segments.)
- **Fast retransmit:** if the sender gets **3 duplicate ACKs** for the same number (the receiver keeps ACKing the last in-order byte because a later segment arrived), it assumes that segment was lost and **retransmits immediately** without waiting for the timeout.
- **SACK (Selective ACK):** receiver reports non-contiguous blocks received, so the sender retransmits only the missing ones (TCP is a hybrid of Go-Back-N and Selective Repeat).
- **Delayed ACK:** receiver waits (up to ~200 ms) to piggyback/combine ACKs. **Nagle's algorithm:** buffer small writes until the previous data is ACKed to avoid tiny packets (disable with `TCP_NODELAY` for latency-sensitive apps).
- **TCP keepalive:** periodic probes to detect dead peers.

### 4.6 Flow control (receiver protects itself)

The receiver advertises its free buffer space in the **receive window (rwnd)** field of every ACK. The sender may have at most **min(rwnd, cwnd)** unacknowledged bytes in flight. If `rwnd = 0` the sender stops and sends **zero-window probes**. The 16-bit field is extended by the **Window Scale option** (up to 1 GB windows) for high bandwidth-delay-product links.

### 4.7 Congestion control (the network protects itself) — slow start explained

Congestion = too much data in the network → router queues overflow → packet loss → retransmissions → even more load (**congestion collapse**). TCP infers congestion from **loss (timeout or 3 duplicate ACKs)** and adapts its **congestion window (cwnd)**. Sending window = **min(cwnd, rwnd)**. Throughput ≈ cwnd / RTT.

**The phases (classic TCP Reno):**

1. **Slow start:** start with `cwnd = 1 MSS` (modern: 10 MSS). **Every ACK increases cwnd by 1 MSS, so cwnd doubles each RTT (exponential growth).** Continues until `cwnd >= ssthresh` (slow-start threshold) or a loss occurs. *"Slow"* only relative to blasting a full window at once.
2. **Congestion avoidance:** after `ssthresh`, **additive increase**: cwnd += 1 MSS per RTT (linear).
3. **On loss:**

    **Timeout (severe):** `ssthresh = cwnd/2`, `cwnd = 1 MSS`, go back to slow start

    (**Tahoe** does this for any loss).

    **3 duplicate ACKs (mild), Reno: fast retransmit** the lost segment, then **fast**

    **recovery**: `ssthresh = cwnd/2`, `cwnd = ssthresh (+3 MSS)`, continue in

    congestion avoidance (no return to 1).
- This is **AIMD: Additive Increase, Multiplicative Decrease** (the sawtooth), which converges to a **fair** and **efficient** share between competing flows.

**Worked example:** ssthresh = 16 MSS. cwnd per RTT: 1, 2, 4, 8, **16** (reaches ssthresh) → 17, 18, 19, 20 (linear) → a timeout at cwnd = 20 → **ssthresh = 10, cwnd = 1** → 1, 2, 4, 8, **10** → 11, 12...

**Modern variants: CUBIC** (Linux default; window grows as a cubic function of time since the last loss, good for high-BDP links), **BBR** (Google; models bandwidth and RTT instead of reacting to loss), **ECN** (routers mark packets instead of dropping).

|  | Flow control | Congestion control |
|---|---|---|
| Protects | The receiver | The network |
| Mechanism | Receiver window (rwnd) in ACKs | cwnd, ssthresh, slow start/AIMD |
| Information from | Receiver's buffer | Loss / delay signals |
| Scope | Between two end hosts | Whole path |

### 4.8 Connection termination: four-way handshake

```
Client                                  Server
  |---- FIN, seq=u -------------------->|   client has no more data (half- close)
  |<--- ACK, ack=u+1 -------------------|   server can still send data
  |<--- FIN, seq=v ---------------------|   server finished
  |---- ACK, ack=v+1 ------------------>|
  |   (TIME_WAIT 2×MSL, then CLOSED)    |
```

- Each direction is closed **independently** (TCP is full duplex), so four segments (the middle two can be combined into FIN+ACK → 3 segments).
- **TIME_WAIT (2×MSL, about 30–60 s)** on the side that closes first: (1) lets the **last ACK be retransmitted** if lost, and (2) ensures **old duplicate segments** from this connection die out before the same 4-tuple is reused. Many TIME_WAIT sockets on a busy server are normal; mitigate with connection reuse (keep-alive), `SO_REUSEADDR`.
- **RST:** abrupt abort (e.g. connecting to a closed port, or a crash); no graceful close.
- **"The FIN flag" trick question (Chubb):** receiving a **FIN** from a peer tells you it has **finished sending**, i.e. you've received all its data. That's how a host can know a particular sender has delivered all its input, but any application-level message boundary must be handled separately, since TCP is a **byte stream** with no message boundaries.

**TCP state machine (common states):** `CLOSED → LISTEN (server) → SYN_RCVD → ESTABLISHED`; client: `CLOSED → SYN_SENT → ESTABLISHED`; closing: `FIN_WAIT_1 → FIN_WAIT_2 → TIME_WAIT → CLOSED` (active closer), `CLOSE_WAIT → LAST_ACK → CLOSED` (passive closer). `netstat -an` / `ss -tan` shows them.

### 4.9 TCP vs UDP (always asked)

|  | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | Reliable: ACKs, retransmission | Best-effort, may lose/duplicate |
| Ordering | In-order delivery | No ordering |
| Data model | Byte stream (no message boundaries) | Datagrams (boundaries preserved) |
| Flow & congestion control | Yes | No |
| Header | 20–60 bytes | 8 bytes |
| Speed / overhead | Slower, more overhead | Faster, lightweight |
| Broadcast/multicast | No | Yes |
| Uses | Web, email, file transfer, SSH, databases | DNS, streaming, VoIP, gaming, DHCP, QUIC |

**Why does DNS use UDP?** A query/response is tiny, a handshake would double the latency, and the client can simply retry; it falls back to **TCP** for large responses (> 512 bytes without EDNS), zone transfers, and DNS over TLS. **Why does HTTP use TCP?** It needs reliable, ordered delivery of web pages. **Can you build reliability over UDP?** Yes: **QUIC** does.

**Say it in the interview:** *"TCP gives a reliable ordered byte stream using sequence numbers, ACKs, retransmissions, a receiver window for flow control and a congestion window (slow start, congestion avoidance, fast retransmit/recovery) for congestion control; UDP is a thin, connectionless datagram service."*

## UNIT 5: Application Layer: HTTP, REST/SOAP/gRPC, WebSockets, DNS, Email

### 5.1 HTTP basics

**HTTP (HyperText Transfer Protocol)** is the application protocol of the Web: **request– response**, **client–server**, **stateless** (each request is independent; state is added by cookies/tokens), runs over **TCP** (port 80; **HTTPS** = HTTP over TLS, port 443).

**Request:**

```
GET /api/users/42 HTTP/1.1          <- request line: method, path, version Host: www.example.com               <- required in 1.1 (virtual hosting) User-Agent: curl/8.0
Accept: application/json
Authorization: Bearer eyJhbGciOi... <- credentials
Cookie: sid=abc123
                                    <- blank line
(optional body)
```

**Response:**

```
HTTP/1.1 200 OK                     <- status line
Content-Type: application/json
Content-Length: 58
Cache-Control: max-age=3600
Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Lax
```

#### Methods

| Method | Purpose | Safe (no side effects) | Idempotent (same effect if repeated) |
|---|---|---|---|
| GET | Read a resource | Yes | Yes |
| HEAD | GET without body (metadata) | Yes | Yes |
| POST | Create / submit / non-idempotent actions | No | No |
| PUT | Replace a resource (full update) / create at a known URL | No | Yes |
| PATCH | Partial update | No | Not guaranteed |
| DELETE | Remove | No | Yes |
| OPTIONS | Supported methods / CORS preflight | Yes | Yes |

**GET vs POST:** GET parameters are in the URL (visible, cacheable, bookmarkable, length-limited, must not change state); POST has a body (not cached by default, for sensitive/large data and state changes). **PUT vs POST:** PUT is idempotent and addresses the exact resource; POST is not and the server chooses the URL.

#### Status codes

**1xx** informational (101 Switching Protocols) · **2xx** success (200 OK, 201 Created, 204 No Content) · **3xx** redirection (301 Moved Permanently, 302 Found, 304 Not Modified) · **4xx** client error (400 Bad Request, 401 Unauthorized (unauthenticated), 403 Forbidden (not allowed), 404 Not Found, 405, 409 Conflict, 429 Too Many Requests) · **5xx** server error (500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout).

### 5.2 HTTP versions

- **HTTP/1.0:** one TCP connection **per request** (slow: handshake each time).
- **HTTP/1.1: persistent connections** (keep-alive), the `Host` header (virtual hosting), chunked transfer encoding, caching improvements, optional **pipelining** (rarely used). **Problem: application-level head-of-line (HOL) blocking:** on one connection responses must come back **in order**, so a slow response blocks the ones behind it; browsers open ~6 parallel connections as a workaround.
- **HTTP/2 (2015):** same semantics, new **binary framing layer**. **Multiplexing:** many **streams** interleaved over **one TCP connection**, so **no HTTP-level HOL blocking**; **HPACK header compression**; **stream prioritization**; **server push**; mandatory in practice over TLS. **Remaining problem: TCP-level HOL blocking**: one lost TCP packet stalls **all** streams because TCP delivers bytes in order.
- **HTTP/3 (2022):** runs over **QUIC on UDP**. QUIC implements reliability, congestion control and **TLS 1.3** itself with **independent streams**, so a lost packet blocks only its own stream (**fixes TCP HOL blocking**), faster setup (**1-RTT, 0-RTT** resumption), and **connection migration** (a connection survives IP changes, e.g. Wi-Fi → cellular via a connection ID).

**"How does HTTP/2 solve head-of-line blocking, and what does it not solve?"** It multiplexes independent streams of frames on one connection so a slow response doesn't hold up others (fixes HTTP/1.1's in-order response problem), but because it still rides on a single TCP byte stream, a **packet loss blocks every stream** until retransmitted; HTTP/3/QUIC fixes that.

### 5.3 Cookies, sessions and caching

- **Cookie:** a small piece of data the server sends (`Set-Cookie`) and the browser returns on every request to that site; adds **state** to stateless HTTP. Attributes: `Expires/Max-Age`, `Domain`, `Path`, **`HttpOnly`** (JS can't read it → limits XSS theft), **`Secure`** (HTTPS only), **`SameSite`** (Strict/Lax/None → CSRF defence).
- **Session:** server-side state keyed by a **session id** stored in a cookie (state lives on the server, e.g. in Redis). **Token-based (JWT):** self-contained signed token sent in `Authorization: Bearer ...` (stateless; Unit 6.9).
- **Caching:** `Cache-Control: max-age=3600`, `no-store`, `no-cache` (revalidate). **Validation:** `ETag` / `Last-Modified` + conditional request `If-None-Match` → server replies **304 Not Modified** (no body). Layers: browser cache, proxy/CDN, reverse proxy.
- **CORS:** a browser policy: a page from origin A can't read responses from origin B unless B sends `Access-Control-Allow-Origin` (preflight with OPTIONS).

### 5.4 REST vs SOAP vs gRPC vs GraphQL (asked at SAP, Apple, Navi)

#### REST (Representational State Transfer): an architectural style

**Properties/constraints:** (1) **Client–server** separation, (2) **Stateless** (each request carries all needed info; no server session), (3) **Cacheable** responses, (4) **Uniform interface** (resources identified by URIs, manipulated through representations like JSON, standard HTTP verbs, self-descriptive messages, HATEOAS), (5) **Layered system** (proxies, gateways, CDNs), (6) optional **code on demand**.

- Resources as nouns: `GET /users/42`, `POST /users`, `PUT /users/42`, `DELETE /users/42`. Typically JSON over HTTP. Status codes carry results.

#### SOAP (Simple Object Access Protocol)

A **protocol** with a strict XML **envelope** (`Header` + `Body`), described by a **WSDL** contract; transport-independent (HTTP, SMTP, JMS); built-in standards for security (**WS-Security**), transactions and reliability. Heavier, verbose, harder to debug; common in enterprise/banking/legacy (SAP PI/CPI interfaces).

|  | REST | SOAP |
|---|---|---|
| Type | Architectural style | Protocol (strict standard) |
| Format | JSON, XML, others | XML only |
| Transport | HTTP (mostly) | HTTP, SMTP, TCP, JMS |
| Contract | OpenAPI (optional) | WSDL (mandatory) |
| Performance | Lightweight, cacheable | Heavier, not cacheable |
| Security | HTTPS, OAuth, JWT | WS-Security, built-in standards |
| Use | Web/mobile/public APIs | Enterprise integrations needing strict contracts and ACID-like guarantees |

#### gRPC (Google Remote Procedure Call): asked at Apple and Typeface

- **RPC framework** over **HTTP/2** using **Protocol Buffers** (compact **binary** serialization) defined in `.proto` files; **code generation** for many languages (strongly typed stubs).
- **Four call types:** unary, server streaming, client streaming, **bidirectional streaming**. Built-in deadlines/timeouts, cancellation, interceptors, TLS, load balancing.
- **Benefits vs REST:** smaller payloads (binary), lower latency, HTTP/2 multiplexing, streaming, strict schema/contract, generated clients.
- **Limitations:** not human-readable (hard to debug with curl), **limited browser support** (needs gRPC-Web proxy), harder HTTP caching, L7 (HTTP/2-aware) load balancers needed, schema evolution discipline, less tooling than REST.
- **"Why is REST still popular if gRPC is better?"** REST/JSON is **simple, ubiquitous, human-readable, browser-native, cache-friendly and has universal tooling and developer familiarity**; it is ideal for **public APIs** and web clients. gRPC shines for **internal microservice-to-microservice** calls where performance, streaming and strict contracts matter. "Better" depends on the use case.
- **"Can you use REST over HTTP/2? Then why gRPC?"** Yes, REST works over HTTP/2 (multiplexing, header compression benefit it too), but gRPC adds binary Protobuf encoding, schema-first contracts with codegen, built-in streaming and deadlines, which plain REST/JSON doesn't give you.

#### GraphQL (bonus)

A query language over a single endpoint: the client asks for **exactly the fields it needs** (no over/under-fetching). Trade-offs: caching and rate limiting are harder, complex queries can overload the server.

### 5.5 Real-time communication

- **Polling:** the client repeatedly asks (wasteful). **Long polling:** the server holds the request open until data arrives. **Server-Sent Events (SSE):** one-way server→client stream over HTTP.
- **WebSocket:** a **full-duplex, persistent** connection over a single TCP connection, started with an **HTTP Upgrade handshake** (`Upgrade: websocket`, server replies `101 Switching Protocols`), then low-overhead frames both ways. Used for chat, live feeds, collaborative editing, games.
- **How WhatsApp-style messaging works (Apple asked):** each online client keeps a **persistent connection** (XMPP-derived protocol over TCP/TLS) to the chat servers; a sent message goes to the server, is stored until delivered, then **pushed** over the recipient's connection; if the recipient is offline, the server stores it and triggers a **push notification** via **FCM/APNs** (the platform's own persistent channel), and the app fetches on wake. Delivery receipts (sent/delivered/read) are small ACK messages. **Why group size limits?** Every group message must be **fanned out** to every member, encrypted (E2E with per-sender keys that must be redistributed whenever membership changes), stored per recipient, and acknowledged, so cost, latency, key-management complexity and spam/abuse risk grow with group size.

### 5.6 DNS: Domain Name System (asked at Apple, MathWorks, Oleria)

**Problem:** humans use names (`www.apple.com`), packets need IP addresses. DNS is a **distributed, hierarchical database** that maps names to IPs (and more). Runs on **UDP/TCP port 53**.

**Hierarchy:**

```
               . (root: 13 logical root server clusters, anycast)
      /          |          \
    com         org         in   ...   <- TLD servers
   /   \
apple  google                         <- authoritative name servers for the domain
 |
www                                    <- host records
```

**Server roles: Root** servers (know the TLD servers), **TLD** servers (`.com`, `.in`), **Authoritative** servers (hold the actual records for a domain), **Recursive resolver** (ISP, 8.8.8.8, 1.1.1.1: does the lookup on the client's behalf and **caches**), **stub resolver** (the OS client).

**Resolving `www.apple.com` (typical flow):**

1. The browser checks its cache → the OS cache and `/etc/hosts` → asks the **recursive resolver** (recursive query).
2. Resolver cache miss → asks a **root server**: *"who handles .com?"* → referral to the `.com` TLD servers (iterative).
3. Asks a **.com TLD server**: *"who handles apple.com?"* → referral to Apple's **authoritative** name servers.
4. Asks the **authoritative server** for `www.apple.com` → gets the **A record** (e.g. `17.253.144.10`) with a **TTL**.
5. The resolver **caches** it for the TTL and returns it to the client; the client now opens a TCP connection to that IP.

**Recursive vs iterative queries:** *recursive*: "get me the final answer" (client → resolver); *iterative*: "tell me who to ask next" (resolver → root/TLD/authoritative). **Caching and TTL** make DNS fast; changes propagate as caches expire.

**Record types:**

| Type | Meaning |
|---|---|
| A / AAAA | hostname → IPv4 / IPv6 |
| CNAME | alias → canonical name |
| MX | mail servers (with priority) |
| NS | authoritative name servers for the zone |
| TXT | arbitrary text (SPF, DKIM, verification) |
| PTR | reverse lookup IP → name |
| SOA | zone start of authority (serial, refresh) |

**Other points:** DNS load balancing (multiple A records, round robin, GeoDNS), **anycast** for roots/CDNs, **DNSSEC** (signed records, authenticity), **DNS over HTTPS/TLS** (privacy), **DNS spoofing/cache poisoning** attack. Tools: `nslookup`, `dig +trace example.com`.

### 5.7 Email and other protocols

- **SMTP (25/587): push**, sends mail client→server and server→server. **POP3 (110)** downloads and typically deletes from the server; **IMAP (143/993)** keeps mail on the server and synchronizes across devices.
- **FTP:** control connection on **21**, data on **20** (active) or a negotiated port (**passive** mode, firewall-friendly); sends credentials in clear text (use SFTP/FTPS). **SSH (22):** secure remote login, tunneling, `scp/sftp`. **Telnet (23):** insecure. **NTP (123):** time sync. **SNMP:** network management.

*(Document continues: Unit 6 Network security onward.)*

## UNIT 6: Network Security, Cryptography, Certificates, TLS/HTTPS, JWT

### 6.1 Security goals

| Goal | Meaning | Achieved by |
|---|---|---|
| Confidentiality | Only authorized parties can read the data | Encryption |
| Integrity | Data was not altered in transit | Hashes, MACs, digital signatures |
| Authentication | You are talking to who you think you are | Passwords, certificates, signatures, MFA |
| Non-repudiation | A sender cannot deny having sent a message | Digital signatures |
| Availability | Service stays usable | Redundancy, DDoS protection |
| Authorization | What an authenticated party may do | Access control, roles, OAuth scopes |

**Authentication vs authorization:** authentication = *who are you?* (login); authorization = *what are you allowed to do?* (permissions). HTTP **401** = not authenticated, **403** = authenticated but not allowed.

### 6.2 Symmetric-key cryptography (AES)

The **same secret key** encrypts and decrypts. **Fast**, ideal for bulk data. **Problem: key distribution** (how do two strangers share the key safely?).

- **Block ciphers** (encrypt fixed-size blocks): **AES** (block 128 bits; key 128/192/256; **10/12/14 rounds**; each round = *SubBytes* (S-box substitution), *ShiftRows*, *MixColumns*, *AddRoundKey*), DES/3DES (obsolete). **Stream ciphers:** ChaCha20, RC4 (broken).
- **Modes of operation: ECB** (each block independently; identical plaintext blocks → identical ciphertext, leaks patterns: never use), **CBC** (chained with an IV), **CTR** (turns a block cipher into a stream cipher), **GCM** (CTR + authentication tag = **AEAD**:

    confidentiality **and** integrity; used in TLS). Always use a unique **IV/nonce**.
- Provides confidentiality; **does not by itself prove integrity** (use AEAD).

### 6.3 Asymmetric (public-key) cryptography: RSA and ECC

A **key pair**: a **public key** (shared with everyone) and a **private key** (secret). What one key encrypts, only the other can decrypt. **Solves key distribution** but is **much slower** than symmetric crypto.

- **Encryption:** encrypt with the **receiver's public key** → only the receiver's private key decrypts (confidentiality).
- **Digital signature:** sign with **your private key** → anyone verifies with your public key (authentication, integrity, non-repudiation).

#### RSA

Security rests on the difficulty of **factoring** a large product of two primes.

1. Pick primes **p, q**; compute **n = p·q** and **φ(n) = (p−1)(q−1)**.
2. Choose public exponent **e** (coprime with φ; commonly 65537). Compute private **d = e⁻¹ mod φ(n)**.
3. **Public key = (e, n); private key = (d, n).** Encrypt: **c = mᵉ mod n**. Decrypt: **m = cᵈ mod n**.
- **Toy example:** p = 3, q = 11 → n = 33, φ = 20, e = 7, d = 3 (7·3 = 21 ≡ 1 mod 20). Encrypt m = 2: c = 2⁷ mod 33 = 128 mod 33 = **29**. Decrypt: 29³ mod 33 = 24389 mod 33 = **2**. ✓
- Real keys: **2048–4096 bits**. Use padding (OAEP for encryption, PSS for signatures); never "textbook RSA".

#### ECC (Elliptic Curve Cryptography)

Security rests on the **elliptic-curve discrete logarithm problem**: given points P and Q = k·P on a curve, finding k is hard. Provides **ECDH** (key agreement), **ECDSA/EdDSA (Ed25519)** (signatures). Curves: P-256, Curve25519.

|  | RSA | ECC |
|---|---|---|
| Hard problem | Integer factorization | Elliptic-curve discrete log |
| Key size for ~128-bit security | 3072 bits | 256 bits |
| Speed, power, bandwidth | Slower, bigger keys/signatures | Faster, smaller (great for mobile/IoT) |
| Maturity / support | Ubiquitous, legacy-friendly | Widely supported now (TLS 1.3, SSH, Bitcoin) |
| Complexity | Simple math | Subtle math, more implementation pitfalls |
| Quantum threat | Broken by Shor's algorithm | Also broken (post-quantum crypto needed) |

**"Which is better, RSA or ECC?"** For the same security level **ECC is faster with far smaller keys and signatures**, so it's preferred in modern protocols and constrained devices; RSA remains for compatibility. Both are vulnerable to future quantum computers. (ECC is also used in things like **ring signatures** and blockchain.)

#### Diffie–Hellman key exchange (and ECDH)

Two parties agree on a shared secret over a public channel. Public: prime **p = 23**, generator **g = 5**. Alice picks secret a = 6 → sends A = 5⁶ mod 23 = **8**. Bob picks b = 15 → sends B = 5¹⁵ mod 23 = **19**. Alice computes 19⁶ mod 23 = **2**; Bob computes 8¹⁵ mod 23 = **2**. Shared secret = 2; an eavesdropper sees only p, g, 8, 19 (needs the discrete log). Vulnerable to man-in-the-middle unless the public values are **authenticated** (signatures/certificates). Ephemeral versions (**DHE/ECDHE**) give **forward secrecy**.

#### Hybrid encryption (how it's actually used)

Use **asymmetric** crypto (or DH) to **agree on a symmetric session key**, then use **fast symmetric encryption (AES-GCM)** for the data. This is exactly TLS.

### 6.4 Hash functions, MAC, HMAC, password storage

A **cryptographic hash** maps any input to a fixed-size digest (SHA-256 → 256 bits). Properties: **deterministic**, **one-way (pre-image resistant)**, **second-pre-image resistant**, **collision resistant**, **avalanche effect** (tiny input change → totally different digest). Examples: **SHA-256/SHA-512 (SHA-2)**, SHA-3, BLAKE2/3; **MD5 and SHA-1 are broken** for security use.

- **Uses:** integrity checks (file checksums, BitTorrent piece hashes use SHA-1/SHA-256), digital signatures (sign the hash), password storage, Merkle trees/blockchain, commit IDs (git).
- **Hash vs encryption:** hashing is **one-way**, no key; encryption is **reversible** with a key.
- **MAC (Message Authentication Code)** = a keyed tag that proves **integrity + authenticity** (only someone with the shared key could produce it). **HMAC** = `H(key ⊕ opad || H(key ⊕ ipad || message))`; used in TLS records, JWT `HS256`, API request signing. **Authenticated encryption (AES-GCM, ChaCha20-Poly1305)** combines encryption + MAC.
- **Passwords:** never store plaintext or a plain fast hash. Store **salted, slow, memory-hard hashes** (**bcrypt, scrypt, Argon2, PBKDF2**) so rainbow tables and brute force are impractical.

### 6.5 Confidentiality and integrity in two-party communication

*"In two-party communication, how do you ensure confidentiality? How do you ensure integrity?"*

- **Confidentiality:** authenticate the peers, establish a shared **session key** (ECDHE key exchange), and encrypt all data with **AES-GCM** (that's TLS).
- **Integrity:** attach a **MAC/HMAC** (or use AEAD) to each message so any modification is detected; for non-repudiation, a **digital signature**. Add **sequence numbers/nonces** to stop replays.

### 6.6 Digital signatures

**Sign:** compute `hash(message)`, encrypt the hash with the **sender's private key** → signature. **Verify:** recompute the hash of the received message, decrypt the signature with the **sender's public key**, and compare. A match proves (1) **who signed** (authentication, non-repudiation) and (2) the message was **unchanged** (integrity). Algorithms: RSA-PSS, ECDSA, Ed25519.

| Goal | Encrypt with | Decrypt with |
|---|---|---|
| Confidentiality | Receiver's public key | Receiver's private key |
| Signature | Sender's private key (on the hash) | Sender's public key (verify) |

### 6.7 Digital certificates and X.509 (asked at Qualcomm, Samiksha)

**Problem:** if you receive a public key, how do you know it really belongs to `bank.com` and not an attacker (man-in-the-middle)? Answer: a **digital certificate**: a document that **binds an identity (domain/organization) to a public key**, **digitally signed by a trusted Certificate Authority (CA)**.

**X.509 certificate fields:** Version · **Serial number** · **Signature algorithm** · **Issuer** (the CA) · **Validity** (not before/not after) · **Subject** (the owner, e.g. CN=www.example.com) · **Subject Public Key Info** · **Extensions** (**Subject Alternative Name (SAN)** = the hostnames covered, **Key Usage**, **Basic Constraints** (is it a CA?), CRL/OCSP URLs) · the CA's **signature** over all of the above.

**How a CA issues one:** (1) the site owner generates a **key pair** and a **CSR** (Certificate Signing Request containing the public key + identity, signed with the private key); (2) the CA **validates control** (DV: domain control; OV/EV: organization checks); (3) the CA signs and returns the certificate. The **private key never leaves the owner.**

**Chain of trust:** `Leaf (www.example.com) ← signed by → Intermediate CA ← signed by → Root CA`. **Root CA certificates are pre-installed in the OS/browser "trust store"** (self-signed, trusted by definition), so you trust a site if its chain leads to a **trusted root**. **Trusted CAs** are those in this store (Let's Encrypt, DigiCert, GlobalSign...).

**How the client validates a certificate:**

1. **Signature chain:** verify each certificate's signature using the issuer's public key, up to a trusted root.
2. **Validity period** (not expired, not yet valid).
3. **Hostname match** (the requested domain is in the SAN/CN).
4. **Revocation:** not revoked, via **CRL** (a list) or **OCSP** (online status; **OCSP stapling** = the server attaches a fresh signed response).
5. **Key usage/constraints** appropriate (e.g., intermediate has CA:TRUE).
6. Then proves **possession of the private key** during the handshake (signature over handshake data).
- **Self-signed certificates** aren't trusted by default (fine for testing/internal). **Certificate pinning**, **Certificate Transparency logs**, and **mutual TLS (mTLS)** (the client also presents a certificate; used between microservices and in IoT) strengthen this further.

### 6.8 TLS and HTTPS (asked at Microsoft, Typeface)

**TLS (Transport Layer Security, the successor of SSL)** sits between the application and TCP and provides **confidentiality, integrity and server authentication** (optionally client authentication). **HTTPS = HTTP over TLS** (port 443). Browser padlock = TLS in use with a valid certificate.

**How HTTPS achieves security:** (1) **Authentication:** the server proves its identity with a CA-signed certificate and by signing handshake data with its private key; (2) **Key exchange:** (EC)DHE derives a fresh shared secret; (3) **Confidentiality:** bulk data encrypted with a symmetric session key (AES-GCM / ChaCha20); (4) **Integrity:** every record carries an AEAD tag (MAC), so tampering is detected.

#### TLS 1.2 handshake (2 RTT after TCP)

```
Client                                              Server
  |--- ClientHello: TLS versions, cipher suites, client random, SNI -->|
  |<-- ServerHello: chosen version/cipher, server random ------------|
  |<-- Certificate (X.509 chain) -------------------------------------|
  |<-- ServerKeyExchange (ECDHE params, signed) + ServerHelloDone ----|
  | [client validates the certificate chain, hostname, signature]      |
  |--- ClientKeyExchange (client's ECDHE public value) -------------->|
  |  both compute: premaster -> master secret -> session keys          |
  |--- ChangeCipherSpec + Finished (encrypted, MAC of the handshake) ->|
  |<-- ChangeCipherSpec + Finished -----------------------------------|
  |=========== encrypted application data (HTTP) ======================|
```

#### TLS 1.3 (1 RTT, faster and safer)

The client sends `ClientHello` **with its key share already** (guessing the key exchange group); the server replies with `ServerHello + key share + {Certificate, CertificateVerify, Finished}` **encrypted** from the start. Only **ECDHE/DHE** (forward secrecy always), only strong AEAD ciphers, removed RSA key transport, renegotiation and old ciphers. **0-RTT resumption** for repeat visits (replay caveats).

- **Forward secrecy:** session keys come from **ephemeral** DH exchanges, so stealing the server's long-term private key later cannot decrypt past recorded traffic.
- **SNI** (Server Name Indication) lets one IP host many HTTPS sites; **ALPN** negotiates HTTP/2 or HTTP/3.
- **Full sequence for `https://example.com`:** DNS → **TCP handshake (1 RTT)** → **TLS handshake (1–2 RTT)** → HTTP request/response (HTTP/3 merges transport + crypto setup into QUIC).

|  | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Encryption | None (plain text) | TLS encryption |
| Integrity/authentication | None | Yes (MAC, certificates) |
| Vulnerable to sniffing/MITM | Yes | Protected |
| SEO/browser trust | Marked "Not secure" | Padlock; required for HTTP/2, service workers |
| Overhead | Lower | Handshake (small), negligible with TLS 1.3 + session resumption |

**"Why not use asymmetric encryption for all data?"** Too slow and CPU-heavy; so TLS uses asymmetric crypto only for authentication/key agreement, then fast symmetric crypto.

### 6.9 JWT: JSON Web Token (asked at Apple, Typeface)

A compact, **self-contained, signed** token used for **stateless authentication/authorization**.

```
xxxxx.yyyyy.zzzzz   =   base64url(header) . base64url(payload) . signature
header  = {"alg":"HS256","typ":"JWT"}
payload = {"sub":"42","name":"Asha","role":"admin","iat":1700000000,"exp":1700003600}
signature (HS256) = HMAC-SHA256( base64url(header) + "." + base64url(payload), secret )
signature (RS256) = RSA/ECDSA signature with the PRIVATE key (verify with the public key)
```

- **Claims:** registered (`iss` issuer, `sub` subject, `aud` audience, `exp` expiry, `nbf`, `iat`, `jti`) and custom ones.
- **Flow:** user logs in → server verifies credentials and issues a JWT → client sends it in `Authorization: Bearer <token>` (or an **HTTP-only cookie**) → the server **verifies the signature and `exp`** on each request (no DB lookup) and trusts the claims.
- **Validation steps:** split into 3 parts; recompute the signature over `header.payload` using the secret/public key and compare; check `exp`, `nbf`, `iss`, `aud`; reject unexpected algorithms.
- **HS256 (symmetric, shared secret)** vs **RS256/ES256 (asymmetric)**: asymmetric lets many services **verify** with a public key without being able to **issue** tokens.
- **The payload is only base64-encoded, NOT encrypted**: anyone can read it. Never put secrets in it (use JWE if you need encryption).
- **Storage: HTTP-only, Secure, SameSite cookie** protects against XSS token theft (but needs CSRF defence); `localStorage` is readable by any injected JS (XSS risk).
- **Pitfalls:** can't be easily **revoked** before expiry (use short-lived access tokens + **refresh tokens**, denylist, rotation); the `alg: none` attack and algorithm confusion (RS256→HS256), weak secrets, tokens too large.
- **JWT vs server sessions:** JWT is stateless and scales across services; sessions (cookie + Redis) are revocable and keep data private on the server.
- **OAuth 2.0 / OpenID Connect** (bonus): delegated authorization ("Login with Google"); the **authorization code flow** returns a code exchanged for access/ID tokens (JWTs); scopes define permissions.

### 6.10 Common attacks and defenses

| Attack | What | Defense |
|---|---|---|
| Eavesdropping/sniffing | Reading traffic (Wi-Fi, hubs) | TLS/HTTPS, VPN, switches |
| Man-in-the-middle (MITM) | Attacker relays and alters traffic | TLS with certificate validation, HSTS, pinning |
| ARP spoofing / MAC flooding | Fake ARP replies redirect LAN traffic / overflow switch table | Dynamic ARP inspection, port security |
| DNS spoofing/cache poisoning | Fake DNS answers | DNSSEC, randomized ports/IDs, DoH/DoT |
| IP spoofing | Forged source address | Ingress filtering |
| SYN flood / DoS / DDoS | Exhaust resources or bandwidth | SYN cookies, rate limiting, CDNs/scrubbing, anycast |
| Session hijacking / replay | Stealing or reusing a session/token | HTTPS, HttpOnly/Secure cookies, nonces, short expiry |
| XSS | Injecting JS into pages | Output encoding, CSP, HttpOnly |
| CSRF | Forcing a logged-in user's browser to send a request | SameSite cookies, CSRF tokens |
| SQL injection | Malicious SQL via input | Prepared statements |
| Phishing / brute force | Social engineering / password guessing | MFA, rate limiting, user education |

**Defensive devices: Firewall** (packet filter on IP/port; **stateful** firewall tracks connections; **application firewall/WAF** inspects HTTP), **IDS/IPS**, **VPN** (IPsec, WireGuard, OpenVPN: encrypted tunnel), **proxies**, network segmentation/DMZ, zero trust.

## UNIT 7: Socket Programming, I/O Models and Server Architectures

### 7.1 What is a socket?

A **socket** is the OS-provided **endpoint** for network communication, represented by a **file descriptor**; the application uses it through the **Berkeley sockets API** (`socket`, `bind`, `listen`, `accept`, `connect`, `send/recv`, `close`).

- **SOCK_STREAM** = TCP (reliable byte stream); **SOCK_DGRAM** = UDP; `AF_INET` (IPv4), `AF_INET6`.

### 7.2 TCP client–server flow

```
   SERVER                                    CLIENT
socket()                                  socket()
bind(ip, port)      assign the address
listen(backlog)     mark as passive; kernel handles handshakes
accept()  <------------ 3-way handshake ------------ connect(ip, port)
   |  returns a NEW socket for this client                |
recv() <------------------ data ---------------------- send()
send() ------------------- data ---------------------> recv()
close()                                               close()
```

**The "basic 5 lines" you must know (server):** `fd = socket(AF_INET, SOCK_STREAM, 0);`

```cpp
bind(fd, &addr, sizeof addr); listen(fd, 5); cfd = accept(fd, NULL, NULL); n
= read(cfd, buf, sizeof buf);
```

**How is a TCP connection established through the API?** `connect()` makes the **kernel** send SYN; `listen()` puts the socket into LISTEN and the kernel completes handshakes on its own, placing finished connections in the **accept queue** (size ≈ backlog); `accept()` **dequeues** one and returns a **new connected socket** (the listening socket stays open for more clients). Half-open (SYN-received) connections wait in a **SYN queue**.

#### Complete TCP echo server and client in C

```cpp
// server.c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

int main(void) {
    int srv = socket(AF_INET, SOCK_STREAM, 0);
    int yes = 1; setsockopt(srv, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
// allow quick restart (TIME_WAIT)

    struct sockaddr_in addr = {0};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);       // all interfaces
    addr.sin_port = htons(8080);                    // host-to-network byte order (big-endian)
    if (bind(srv, (struct sockaddr*)&addr, sizeof addr) < 0) {
perror("bind"); return 1; }
    listen(srv, 16);

    for (;;) {
        int cli = accept(srv, NULL, NULL);          // blocks until a client connects
        if (cli < 0) continue;
        char buf[1024]; ssize_t n;
        while ((n = recv(cli, buf, sizeof buf, 0)) > 0)   // n == 0: peer closed (FIN); n < 0: error
            send(cli, buf, n, 0);                          // echo back
        close(cli);
    }
}
// client.c
int main(void) {
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    struct sockaddr_in a = {0};
    a.sin_family = AF_INET; a.sin_port = htons(8080);
    inet_pton(AF_INET, "127.0.0.1", &a.sin_addr);
    if (connect(fd, (struct sockaddr*)&a, sizeof a) < 0) { perror("connect");
return 1; }
    send(fd, "hello", 5, 0);
    char buf[64]; ssize_t n = recv(fd, buf, sizeof buf - 1, 0); buf[n] = 0;
```

**UDP flow:** `socket(SOCK_DGRAM)` → (server) `bind` → `recvfrom(...)` / `sendto(...)`; no `listen/accept/connect` needed.

### 7.3 Important details

- **TCP is a byte stream, not messages:** one `send(100)` may arrive as two `recv` s (or two sends merged). `recv` may return **fewer bytes** than requested. You need **framing**: a **length prefix** (`4-byte length + payload`), delimiters (`\r\n`), or fixed-size messages, and loops to read exactly N bytes.
- **Byte order:** network = big-endian; use `htons/htonl/ntohs/ntohl`.
- **`SO_REUSEADDR`** (rebind during TIME_WAIT), `TCP_NODELAY` (disable Nagle), `SO_KEEPALIVE`, `SO_RCVBUF/SO_SNDBUF`.
- **Return values:** `recv() == 0` → orderly close; `-1` + `errno` (`EINTR` interrupted → retry, `EAGAIN/EWOULDBLOCK` non-blocking would block, `ECONNRESET`). `send` to a closed peer raises **SIGPIPE** (use `MSG_NOSIGNAL`).
- **`shutdown(fd, SHUT_WR)`** half-closes (sends FIN, can still read); `close` releases the descriptor.

### 7.4 I/O models and server designs (asked at Qualcomm: accept() blocking)

**I/O models:** (1) **blocking**, (2) **non-blocking** (returns immediately with EAGAIN; you poll), (3) **I/O multiplexing** (`select/poll/epoll`: wait on many descriptors at once), (4) signal-driven, (5) **asynchronous** (`io_uring`, Windows IOCP: the kernel completes the operation and notifies).

**How to handle many clients:**

| Model | How | Pros/cons |
|---|---|---|
| Iterative | One client at a time | Simple; others wait |
| Process per connection ( fork ) | Isolation | Heavy; IPC needed |

| Model | How |  |  | Pros/cons |
|---|---|---|---|---|
| Thread per connection | Cheap-ish |  |  | Thousands of threads → memory/context-switch cost, locking |
| Thread pool | Fixed workers pull from a queue |  |  | Bounded resources (common) |
| Event loop / multiplexing ( epoll ) | One thread waits on all sockets and handles whichever is ready |  |  | Scales to 10,000+ connections (C10K); Nginx, Redis, Node.js |
|  |  |  |  |  |
| select |  | poll | epoll (Linux) |  |
| FD limit (1024), copies the FD set every call, O(n) scan |  | No fixed limit, still O(n) | O(1) readiness notifications, scales to huge numbers; edge/level triggered |  |

**" `accept()` blocks, but my server must also notice a terminate flag set by another thread":** use `select/poll/epoll` on the **listening socket** with a **timeout** (and/or a **self-pipe/eventfd** the other thread writes to), then check the flag; or make the listener non-blocking; or close/ `shutdown` the listening socket from the other thread so `accept` fails.

```cpp
fd_set rfds; struct timeval tv = {1, 0};
FD_ZERO(&rfds); FD_SET(srv, &rfds);
int r = select(srv + 1, &rfds, NULL, NULL, &tv);    // waits up to 1 s
if (r > 0 && FD_ISSET(srv, &rfds)) cfd = accept(srv, NULL, NULL);   // will NOT block now
else if (r == 0 && stop_flag) break;                                 // timeout: check the flag
```

**Why use TCP in a project and how do you make sure its properties hold?** TCP gives reliability and ordering, so file pieces arrive intact and in order. Explain *what TCP provides* (sequence/ACK/retransmission/flow/congestion control) versus *what you must still do*: **application-level framing** (length-prefixed messages), **timeouts and reconnects**, handling partial reads/writes, **integrity of whole files** (hash such as SHA-1/SHA-256 per piece because TCP's 16-bit checksum is weak end-to-end), and heartbeat/keepalive to detect dead peers.

## UNIT 8: Load Balancers, Proxies, CDNs, P2P and BitTorrent

### 8.1 Proxies, gateways, CDNs

- **Forward proxy:** sits in front of **clients** (caching, filtering, anonymity). **Reverse proxy:** sits in front of **servers** (load balancing, TLS termination, caching, security): Nginx, HAProxy, Envoy.
- **Load balancer:** see DBMS notes 9.7: algorithms (round robin, least connections, IP hash, consistent hashing), L4 vs L7, health checks, sticky sessions; **API gateway:** a reverse proxy for APIs with auth, rate limiting, routing, aggregation.
- **CDN (Content Delivery Network):** geographically distributed edge servers caching content close to users (lower latency, offloads the origin, absorbs DDoS); requests routed by **DNS (GeoDNS)** or **anycast**.

### 8.2 Peer-to-peer and BitTorrent (asked at SAP, Typeface, Chubb, TCS; relevant to your P2P projects)

**P2P:** peers act as both client and server, so capacity **scales with the number of users** (no central bottleneck, resilient). **BitTorrent** distributes large files efficiently by splitting them into **pieces** that peers exchange.

**Components: .torrent file** (metainfo: tracker `announce` URL(s), file name/length, **piece length**, and the **SHA-1 hash of every piece**; the **info-hash** = SHA-1 of the `info` dictionary identifies the torrent), **tracker** (server that keeps a list of peers per torrent: peers announce and get a peer list), **seeders** (have the complete file) and **leechers** (still downloading), the **swarm** (all peers of a torrent).

**Protocol flow:**

1. Obtain the metadata (`.torrent` or a **magnet link**). 2. **Announce** to the tracker (info-hash, peer id, port, uploaded/downloaded) → receive a list of peers. 3. Open **TCP connections** to peers; **handshake** (protocol string, info-hash, peer id). 4. Exchange the **bitfield** (which pieces each has) and `have` messages. 5. `interested` / `unchoke`, then `request` blocks (16 KB sub-pieces) and receive `piece` messages. 6. **Verify each piece's SHA-1** against the metainfo; corrupt pieces are discarded and re-requested (and bad peers banned). 7. After completing, become a **seeder**.

**Magnet link:** `magnet:?xt=urn:btih:<info-hash>&dn=<display name>&tr=<tracker URL>` contains the **info-hash** (and optional trackers), but **not** the metadata. A client finds peers via the tracker or the **DHT** (Kademlia distributed hash table / **trackerless** operation) and **PEX**, then downloads the `info` dictionary from peers (`ut_metadata` extension) and checks that its SHA-1 equals the info-hash. Benefits: no `.torrent` file to host, shorter to share, works without a tracker.

**Piece selection — rarest first:** request the pieces that **fewest peers** have first. Why: it **maximizes replication of rare pieces** (keeps the swarm healthy even if a seeder leaves), balances load, and avoids everyone needing the same scarce piece at the end. Other strategies: **random first** (get something to trade quickly), **strict priority** (finish sub-pieces of a started piece), **endgame mode** (request the last blocks from many peers).

**Choking and incentives (tit-for-tat):** a peer **uploads to the ~4 peers that gave it the best download rate** (unchoked) and **chokes** the others; every ~30 s an **optimistic unchoke** gives a random peer a chance (discovers better partners, bootstraps newcomers). This discourages **free-riding**.

**"What if a seeder modifies the file and the tracker/metainfo isn't updated?"** The piece hashes in the metainfo won't match the modified data, so downloaders **reject** those pieces (and ban the peer); integrity is end-to-end through the hashes, not trust in peers.

**Multi-tracker / backup design:** the torrent lists **tiers of trackers** (`announce-list`): try trackers within a tier in random order, move to the next tier on failure, and **promote** the one that works; trackers can be **replicated** (shared peer state) or made **stateless**; combine with **DHT/PEX** so the swarm survives tracker failure.

**Slow start in TCP, relevant to P2P:** many short TCP connections between peers each begin in slow start, so BitTorrent clients keep **long-lived, pipelined connections** (several outstanding requests) to keep the pipe full and avoid repeated slow starts. (Also: `uTP`, a UDP-based, delay-sensitive transport, is used to avoid saturating home links.)

## UNIT 9: "What Happens When You Type a URL?" and Network Tools

### 9.1 The full story (the most famous networking interview question)

You type `https://www.example.com/index.html` and press Enter.

1. **URL parsing:** the browser splits scheme (`https`), host (`www.example.com`), port (default 443), path (`/index.html`), query, fragment. It checks the **HSTS list** (force HTTPS) and its **caches** (page, DNS).
2. **DNS resolution** (application layer, UDP/53): browser cache → OS cache/ `hosts` file → **recursive resolver** → (root → TLD → authoritative) → **IP address** (and CNAME chains, possibly a CDN's nearest edge via GeoDNS/anycast). *(Unit 5.6)*
3. **Routing decision:** the OS checks if the server IP is on the local subnet (using IP & netmask); it isn't, so the next hop is the **default gateway**. The host **ARPs** for the gateway's MAC (if not cached). *(Units 2.4, 3.3)*
4. **TCP three-way handshake** to `IP:443` (SYN, SYN-ACK, ACK) through the router hops, with **NAT** at the home router rewriting private → public IP:port. Each hop forwards by **longest-prefix match** and rewrites the **MAC addresses** while the IP addresses stay (except NAT). *(Unit 4.4)*
5. **TLS handshake:** ClientHello (SNI, ciphers), server certificate chain, **certificate validation**, key exchange (ECDHE), derive session keys; Finished. ALPN selects HTTP/2 or HTTP/3 (QUIC over UDP replaces steps 4–5 with one combined handshake). *(Unit 6.8)*
6. **HTTP request:** `GET /index.html HTTP/2` with `Host`, cookies, `Accept` headers, encrypted inside TLS, segmented by TCP into MSS-sized packets (**encapsulation**: HTTP → TLS record → TCP segment → IP packet → Ethernet frame → bits).
7. **Server side:** the request passes a **load balancer/reverse proxy/CDN** (TLS termination) → **web server** → **application** (auth, business logic) → **cache (Redis)** and **database** → builds the response.
8. **HTTP response:** status `200 OK`, headers (`Content-Type`, `Cache-Control`, `Set-Cookie`), body (HTML), returned along the reverse path (TCP ACKs, flow/congestion control manage delivery).
9. **Rendering:** the browser **parses HTML** into the DOM, discovers sub-resources (CSS, JS, images, fonts) and fetches them (reusing the connection with HTTP/2 multiplexing; more DNS lookups for other domains), builds the CSSOM, executes JS, lays out and paints the page.
10. **Connection management:** keep-alive for reuse, or FIN handshake and TIME_WAIT when closed; caches store resources for next time.

**Layers involved:** application (URL, HTTP, DNS, TLS-ish), transport (TCP/UDP), network (IP, routing, NAT, ICMP), link (ARP, Ethernet/Wi-Fi), physical.

### 9.2 Useful commands (practise these)

| Command | Use |
|---|---|
| ping host | ICMP echo: reachability and RTT |
| traceroute host / tracert | Path and per-hop latency (TTL trick) |
| nslookup host / dig +trace host | DNS queries and resolution path |
| curl -v https://host | See DNS, TCP, TLS and HTTP headers; -I for headers only |
| ip addr / ifconfig , ip route | Interfaces, IPs, routing table (default gateway) |
| arp -a / ip neigh | ARP cache |
| netstat -tulpn / ss -tan | Listening ports, connections and TCP states (ESTABLISHED, TIME_WAIT...) |
| tcpdump -i eth0 port 443 / Wireshark | Capture and inspect packets (see the SYN/SYN-ACK/ACK) |
| nc host port / telnet host port | Test whether a TCP port is open; send raw data |
| nmap | Port scanning |
| iperf3 | Measure bandwidth |
| whois , openssl s_client -connect | Domain info; inspect the TLS handshake and certificate chain |

works (`nslookup`) → port open (`nc -vz host 443`) → TLS/cert (`curl -v`, `openssl s_client`) → HTTP status codes/logs.

*(Document continues: Unit 10 PYQs with model answers, Unit 11 more expected questions.)*

## UNIT 10: Previous-Year Questions (PYQs) With Model Answers

*The networking questions your seniors were actually asked. Each answer is written to be spoken in 45–90 seconds; the unit named in brackets has the full explanation.*

### A. Layers, URL flow, DNS

**Q1. Explain the layer stack (OSI/TCP-IP). (Microsoft)** TCP/IP has four layers: **Application** (HTTP, DNS, SMTP), **Transport** (TCP/UDP: process-to-process delivery using ports, reliability/flow/congestion control for TCP), **Internet/Network** (IP: host-to-host addressing and routing, ICMP), **Link** (Ethernet/Wi-Fi: frames between adjacent nodes using MAC addresses, ARP) plus the **physical** layer (bits on the medium). OSI splits this into 7: Application, Presentation (encryption/encoding), Session, Transport, Network, Data Link, Physical. Data is **encapsulated** on the way down (HTTP data → TCP segment → IP packet → Ethernet frame → bits) and de-encapsulated on the way up. Addresses: port (transport), IP (network, end-to-end), MAC (link, hop-by-hop). (Unit 1.4)

**Q2. HTTP vs HTTPS, and how does HTTPS achieve security? (Microsoft)** HTTP is plain text over TCP (port 80); HTTPS is HTTP over **TLS** (port 443). TLS gives **authentication** (the server's X.509 certificate, signed by a trusted CA, plus proof it holds the private key), **confidentiality** (after an ECDHE key exchange, data is encrypted with a symmetric session key such as AES-GCM) and **integrity** (each record carries an authentication tag/MAC). So an eavesdropper can't read the traffic, a man-in-the-middle can't alter it undetected, and the client knows it reached the real domain. Asymmetric crypto is used only for authentication and key agreement because it is slow; bulk data uses symmetric crypto. (Unit 6.8)

**Q3. How is `www.apple.com` resolved by DNS? (Apple) / DNS query questions (MathWorks)** The browser/OS check their caches and the `hosts` file, then ask the **recursive resolver** (ISP, 8.8.8.8). On a miss the resolver queries a **root server** ("who handles .com?" → referral), then a **.com TLD server** (→ Apple's authoritative servers), then the **authoritative server**, which returns the **A/AAAA record** with a **TTL**. The resolver caches it and answers the client. Client→resolver is a **recursive** query; resolver→root/TLD/authoritative are **iterative**. DNS runs on UDP/53 (TCP for large responses/zone transfers). Mention CNAME chains (CDN), record types (A, AAAA, CNAME, MX, NS, TXT, PTR), and tools (`dig +trace`). (Unit 5.6)

**Q4. What happens when you enter a URL in a browser? (Oleria)** Walk the ten steps in Unit 9.1: parse URL/HSTS → DNS → route to the gateway (ARP) → TCP handshake (with NAT on the way) → TLS handshake (certificate validation, ECDHE) → HTTP request → load balancer/web server/app/cache/DB → response → render (DOM, CSS, JS, sub-resources over the same connection) → keep-alive or FIN. Name the layer for each step and mention one optimization (caching, CDN, HTTP/2, QUIC).

### B. Security

**Q5. X.509 SSL certificates and trusted CAs. (Qualcomm)** An X.509 certificate binds an identity (domain/organization) to a **public key** and is **signed by a Certificate Authority**. Fields: version, serial, issuer, validity, subject, subject public key, extensions (SAN, key usage, basic constraints, OCSP/CRL URLs), signature algorithm and signature. **Trust works through a chain:** leaf → intermediate CA → **root CA**, where root certificates are **pre-installed in the OS/browser trust store**. The client checks each signature up the chain, the validity dates, that the hostname matches the SAN, revocation (CRL/OCSP/stapling), and that the server can sign with the matching private key. A **trusted CA** is one in the trust store that follows strict issuance rules (audited, logged in Certificate Transparency); a self-signed or unknown-CA certificate triggers a browser warning. (Unit 6.7)

**Q6. Digital certificates: how do they work? AES, RSA vs ECC, authentication and integrity. (Qualcomm)** Certificates: see Q5. **AES:** a symmetric block cipher (128-bit blocks, 128/192/256-bit keys, 10/12/14 rounds of SubBytes, ShiftRows, MixColumns, AddRoundKey); fast; used in GCM mode for confidentiality + integrity. **RSA vs ECC:** RSA relies on factoring (needs ~3072-bit keys for 128-bit security); ECC relies on the elliptic-curve discrete log problem (256-bit keys give similar security), so ECC is faster with smaller keys/signatures (better for mobile/IoT, used in TLS 1.3, SSH, blockchain), while RSA is more legacy-compatible; both fall to quantum attacks. **Authentication** = proving identity (certificates, signatures, passwords/MFA); **integrity** = proving the data wasn't modified (hash/MAC/signature). (Units 6.2–6.6)

**Q7. Confidentiality and integrity in two-party communication; symmetric vs asymmetric; one-way hash functions. (Qualcomm)** *Confidentiality:* establish a shared session key (ECDHE, authenticated with certificates/signatures) and encrypt with AES-GCM. *Integrity:* MAC/HMAC or AEAD tag per message (+ sequence numbers against replay); signatures for non-repudiation. **Symmetric** = one shared key, fast (AES, ChaCha20), key-distribution problem. **Asymmetric** = public/private pair, slow, solves distribution and enables signatures (RSA, ECC, DH). **One-way hash** (SHA-256): fixed-size digest, irreversible, collision-resistant, avalanche effect; used for integrity checks, signatures, password storage (salted + slow hashes), HMAC. (Units 6.3–6.6)

**Q8. JWT: what is it, how is it created and validated, why use it, how do you store it securely? (Apple, Typeface)** A JWT is `base64url(header).base64url(payload).signature`. The **header** names the algorithm, the **payload** holds claims (`sub`, `exp`, `iat`, roles), the **signature** is HMAC-SHA256 with a secret (HS256) or an RSA/ECDSA signature with a private key (RS256/ES256) over `header.payload`. **Creation:** after login the server builds the claims and signs them with the secret (kept in an environment variable). **Validation:** recompute/verify the signature, check `exp` / `nbf` / `iss` / `aud`, and accept only the expected algorithm. **Why:** it's **stateless** (no session lookup), scales across services, and carries claims. **Security:** payload is **not encrypted**, so no secrets in it; store it in an **HTTP-only, Secure, SameSite cookie** (protects from XSS theft, needs CSRF protection) instead of `localStorage`; use short expiry + refresh tokens because JWTs can't be easily revoked. (Unit 6.9)

### C. TCP, sockets, P2P

**Q9. TLS and TCP handshakes, sockets, multi-tracker backup solution for P2P, gRPC. (Typeface)** Sequence for a secure connection: **TCP** SYN → SYN-ACK → ACK (1 RTT, synchronizes sequence numbers), then **TLS** (ClientHello → ServerHello + certificate + key share → client verifies certificate, both derive session keys → Finished; 1 RTT in TLS 1.3, 2 in TLS 1.2), then encrypted application data. **Sockets:** `socket/bind/listen/accept` on the server and `socket/connect` on the client; `accept` returns a new connected socket; the kernel does the TCP handshake. **Multi-tracker backup:** list trackers in tiers (BitTorrent `announce-list`), fail over to the next on error, replicate tracker state, and add DHT/PEX so peers can be found with **no tracker at all**. **gRPC:** HTTP/2 + Protobuf (Unit 5.4). (Units 4, 6, 7, 8)

**Q10. gRPC vs REST; why is REST still popular if gRPC is better? (Apple)** gRPC uses HTTP/2, binary Protocol Buffers, schema-first contracts with generated clients, streaming and deadlines: smaller payloads, lower latency, strong typing. REST/JSON is simple, human-readable, browser-native, cache-friendly, universally supported, with huge tooling and developer familiarity; gRPC has weak browser support (needs gRPC-Web), is harder to debug, and caching is harder. So REST dominates **public APIs and web clients**, while gRPC is chosen for **internal microservice communication** where performance and contracts matter. "Better" depends on context. (Unit 5.4)

**Q11. SOAP vs REST; properties of REST. (SAP, Apple)** SOAP is a **protocol** with strict XML envelopes, a **WSDL** contract, transport independence and built-in standards (WS-Security, transactions); heavy but formal (enterprise integration; SAP PI/CPI interfaces). REST is an **architectural style**: client–server, **stateless**, **cacheable**, **uniform interface** (resources identified by URIs, standard HTTP verbs, representations like JSON, HATEOAS), **layered system**; lightweight, ubiquitous. In integration work you choose SOAP when a rigid contract, WS-Security or reliable messaging is required and REST for lightweight web/mobile APIs. (Unit 5.4)

**Q12. HTTP/2 and head-of-line blocking; can you use REST on HTTP/2 — why gRPC then? (Navi)** In HTTP/1.1, responses on one connection come back in order, so a slow one blocks the rest (HOL blocking), forcing browsers to open many connections. **HTTP/2** multiplexes independent **streams** of binary frames over one TCP connection (plus HPACK header compression, prioritization), eliminating HTTP-level HOL blocking. It does **not** fix **TCP-level** HOL blocking: one lost packet delays every stream; **HTTP/3 (QUIC over UDP)** gives per-stream loss recovery. REST works fine over HTTP/2 and benefits from multiplexing, but gRPC adds Protobuf, generated stubs, streaming and deadlines on top of HTTP/2. (Unit 5.2)

**Q13. Why TCP in your project; features of TCP; how did you ensure its properties; how is socket communication established? (SAP)** TCP gives **reliable, ordered, byte-stream** delivery with **flow control** and **congestion control**, which is what a file/message transfer between peers needs. Features: three-way handshake, sequence numbers + ACKs, retransmission (RTO and fast retransmit), checksum, receive window, congestion window (slow start/AIMD), full-duplex, graceful close (FIN). How I ensured properties in my code: length-prefixed message **framing** (TCP has no message boundaries), loops for partial `send/recv`, timeouts/keepalives and reconnect, handling `recv()==0` (peer closed), per-piece hash verification (SHA-1/256) for end-to-end integrity, back-pressure through blocking or non-blocking I/O with `epoll`. **Socket setup:** server `socket → bind → listen → accept`; client `socket → connect`; the kernel performs the three-way handshake. (Units 4, 7)

**Q14. Slow start in TCP; BitTorrent protocol; magnet link. (SAP) Slow start:** cwnd starts at 1 (now 10) MSS and **doubles every RTT** (each ACK adds 1 MSS) until it hits `ssthresh` or loss; then **congestion avoidance** adds 1 MSS per RTT; on timeout `ssthresh = cwnd/2, cwnd = 1`; on 3 duplicate ACKs, fast retransmit and fast recovery (halve). **BitTorrent:** a `.torrent` file (tracker URL, piece length, SHA-1 per piece) → announce to tracker → peer list → TCP connections, handshake (info-hash, peer id) → bitfield/have → interested/unchoke → request/piece → verify hash; **rarest-first** selection and **tit-for-tat choking** with optimistic unchoke. **Magnet link:** `magnet:?xt=urn:btih:<info-hash>&dn=...&tr=...` identifies the torrent by its info-hash; the metadata is fetched from peers (found via tracker/DHT), so no `.torrent` file is needed. (Units 4.7, 8.2)

**Q15. P2P rarest-first, and "what if the seeder modifies the file but doesn't update the tracker/metadata". (TCS, Chubb) Rarest first:** request the piece that the fewest connected peers have, which replicates scarce pieces, keeps the swarm healthy if seeders leave, and balances load. If a seeder changes the file, the downloaded pieces won't match the SHA-1 hashes in the original metainfo, so they're **rejected, re-requested elsewhere, and the peer is banned**: trust comes from hashes, not peers. A tracker only lists peers; it can't vouch for content.

**Q16. A system of hosts connected in a chain, each sending input to the next only after it has all inputs from its connected hosts: how does a host know it has everything? (Chubb)** Use **TCP connections**: when a sending host finishes it closes its side, sending a **FIN**; the receiver sees an **EOF (`recv()` returns 0)**, meaning all that peer's bytes have been delivered **in order and reliably**. After EOFs from all upstream connections, the host knows its input is complete and starts sending downstream. Caveat to mention: TCP is a byte stream, so for multiple messages inside one connection use an application-level **end-of-stream marker or length/count header**; FIN only says "I won't send more".

**Q17. `accept()` is blocking, and my server must also check a terminate flag set by another thread. (Qualcomm)** Use **`select/poll/epoll`** on the listening socket **with a timeout** (or add a self-pipe/eventfd the other thread writes to), then check the flag when the call returns; or make the listening socket non-blocking; or `shutdown/close` it from the other thread so `accept` returns an error. (Unit 7.4)

### D. System-design-flavoured

**Q18. Load balancer: what and why? (Oracle)** Distributes requests over several servers for throughput, availability and horizontal scaling; health checks, TLS termination, sticky sessions; algorithms (round robin, weighted, least connections, IP hash, consistent hashing); L4 vs L7; avoid it becoming a single point of failure (active-passive/active-active, anycast/DNS). (DBMS Unit 9.7, CN Unit 8.1)

**Q19. How does WhatsApp deliver notifications, and why is group size limited? (Apple)** Online clients hold a **persistent TCP/TLS connection** to chat servers; messages are routed to the recipient's connection, or stored and a **push notification (FCM/APNs)** is sent if the recipient is offline; ACK messages give sent/delivered/read receipts. Groups are limited because each message must be **fanned out, encrypted per member (sender keys redistributed on every membership change), stored and acknowledged per recipient**, so server load, latency, key-management cost and abuse risk grow with the member count. (Unit 5.5)

**Q20. "What are interfaces?" (SAP computer-networks round)** In networking, a **network interface** is the point where a host (or router) attaches to a network: a physical **NIC** or a virtual interface (`eth0`, `wlan0`, `lo`) with its own **MAC and IP address(es)**, MTU and state (`ip addr`). A router has multiple interfaces (one per attached network); a host with two interfaces is **multi-homed**. In software, an **interface** is a contract (API); in the project context, mention the socket API as the interface between the application and the transport layer.

**Q21. Routers on a 2D plane with communication range k: can a message reach the destination by hopping? (Flipkart; Qualcomm-style graph question)** Model routers as graph nodes; add an edge when the Euclidean distance is ≤ k (compare **squared** distances to avoid `sqrt`); run **BFS/DFS (or DSU)** from the source. Complexity O(n²) to build/traverse edges. Follow-up: minimum hops = BFS levels; the weighted/minimum-range version = binary search on k with BFS, or Dijkstra with minimax.

## UNIT 11: More Expected Questions With Answers

**E1. TCP vs UDP: when do you use which?** TCP for correctness-critical, ordered transfers (web, email, file transfer, databases, SSH); UDP for latency-sensitive or loss-tolerant traffic (DNS, VoIP, video/gaming, DHCP) or when you build your own reliability (QUIC). (Unit 4.9)

**E2. Why is the TCP handshake three-way? What is a SYN flood?** To synchronize both initial sequence numbers and confirm both directions work (and reject stale duplicate SYNs). SYN flood fills the server's half-open connection queue with SYNs that are never completed; mitigated with SYN cookies and rate limiting.

**E3. What is TIME_WAIT and why does it exist?** The side that closes first waits 2×MSL so the final ACK can be retransmitted and old duplicate segments of the connection expire before the 4-tuple is reused.

**E4. Flow control vs congestion control?** Flow control (receiver window) prevents overwhelming the **receiver**; congestion control (cwnd with slow start/AIMD) prevents overwhelming the **network**. The sender uses `min(rwnd, cwnd)`.

**E5. TCP sequence numbers: a segment with seq = 1000 carries 500 bytes. What ACK will the receiver send? 1500** (next expected byte; cumulative ACK).

**E6. What is the bandwidth–delay product?** Bandwidth × RTT, the amount of data "in flight" needed to fill the pipe, and the window size needed to reach full throughput (10 Mbps × 100 ms = 1 Mbit = 125 KB).

**E7. MAC vs IP address?** MAC: 48-bit link-layer hardware address, flat, identifies a NIC, used within one LAN, rewritten at every hop. IP: logical, hierarchical network-layer address, identifies a host's attachment to a network, used end-to-end for routing (changed only by NAT).

**E8. Hub vs switch vs router?** Hub (L1) repeats bits to all ports (one collision domain); switch (L2) forwards by MAC using a learned table (a collision domain per port); router (L3) forwards by IP between networks (separates broadcast domains).

**E9. What is ARP and how does it work?** Maps an IP to a MAC within a LAN: broadcast "who has IP X?", the owner replies unicast with its MAC, results cached. For off-subnet destinations the host ARPs for the default gateway. (Unit 2.4)

**E10. Subnetting: find the network and broadcast address of `192.168.1.130/25`.** Mask 255.255.255.128, block size 128 → network **192.168.1.128**, broadcast **192.168.1.255**, usable hosts .129–.254 (126). A /28 gives 16 addresses = 14 usable hosts; a /30 gives 2 usable hosts (point-to-point links).

**E11. How does NAT work, and what are its drawbacks?** Rewrites private source IP:port to a public IP:port and keeps a translation table; saves IPv4 addresses and hides hosts, but breaks end-to-end connectivity (inbound connections, P2P need port forwarding/STUN/hole punching).

**E12. DHCP steps?** Discover (broadcast) → Offer → Request → Acknowledge (**DORA**); gives IP, mask, gateway, DNS, lease time.

**E13. How does `traceroute` work?** It sends packets with TTL = 1, 2, 3...; each router that decrements the TTL to 0 drops the packet and returns an ICMP *Time Exceeded*, revealing each hop and its RTT; the destination answers when the packet finally arrives.

**E14. Distance vector vs link state routing?** DV (RIP, Bellman–Ford): routers share distance tables with neighbors, slow convergence/count-to-infinity. LS (OSPF, Dijkstra): routers flood link states so each knows the full topology, fast convergence, more memory. BGP is path-vector between autonomous systems.

**E15. What is longest prefix match?** A router picks, among matching forwarding entries, the one with the longest prefix (most specific), e.g. `10.1.0.0/16` beats `10.0.0.0/8` for `10.1.2.3`.

**E16. What is MTU and fragmentation? What is Path MTU Discovery?** MTU is the largest packet a link can carry (1500 for Ethernet). IPv4 routers can fragment oversize packets (reassembled only at the destination); with the DF bit set they drop and send ICMP "fragmentation needed", letting the sender find the path MTU. IPv6 routers never fragment.

**E17. GET vs POST; PUT vs PATCH; 401 vs 403?** GET is safe/idempotent/cacheable (params in URL); POST creates/changes state (body, not idempotent). PUT replaces a resource (idempotent), PATCH partially updates. 401 = unauthenticated, 403 = authenticated but forbidden.

**E18. Cookies vs sessions vs tokens?** Cookie: browser-stored key-value sent automatically. Session: server-side state referenced by a session-id cookie. Token (JWT): self-contained signed credential sent in the `Authorization` header; stateless but harder to revoke.

**E19. What are `HttpOnly`, `Secure`, `SameSite` cookie flags?** HttpOnly hides it from JavaScript (XSS), Secure sends it only over HTTPS, SameSite restricts cross-site sending (CSRF defence).

**E20. What is CORS?** A browser rule blocking cross-origin reads unless the server opts in with `Access-Control-Allow-Origin` (non-simple requests trigger an OPTIONS preflight).

**E21. HTTP/1.1 vs HTTP/2 vs HTTP/3?** 1.1: persistent connections, text, HOL blocking; 2: binary multiplexed streams, HPACK, one TCP connection; 3: QUIC over UDP with per-stream loss recovery, built-in TLS 1.3, faster setup, connection migration.

**E22. Recursive vs iterative DNS? Which record types?** Recursive: resolver does the whole job for the client; iterative: server returns referrals. Records: A, AAAA, CNAME, MX, NS, TXT, PTR, SOA.

**E23. What is a CDN and how does it route you to the nearest edge?** Geographically distributed caches that serve content close to users, reducing latency and origin load; routing through GeoDNS or anycast.

**E24. Forward vs reverse proxy?** Forward: represents clients (filtering, caching, anonymity). Reverse: represents servers (load balancing, TLS termination, caching, protection).

**E25. How is a digital signature different from encryption?** Signing uses the **sender's private key** on the message hash and anyone verifies with the public key (authenticity, integrity, non-repudiation); encryption uses the **receiver's public key** so only the receiver can decrypt (confidentiality).

**E26. How do you prevent man-in-the-middle attacks?** TLS with certificate validation (and HSTS, pinning), authenticated key exchange, secure DNS (DNSSEC/DoH), avoiding untrusted networks/VPN, dynamic ARP inspection on LANs.

**E27. What is forward secrecy?** Using ephemeral DH keys per session so compromise of the long-term private key doesn't expose past traffic.

**E28. XSS vs CSRF?** XSS injects attacker script into a trusted page (defend with output encoding, CSP, HttpOnly). CSRF tricks a logged-in browser into sending an unwanted request (defend with SameSite cookies and CSRF tokens).

**E29. WebSocket vs HTTP polling vs SSE?** Polling repeatedly asks (wasteful); long polling holds the request; SSE streams server→client over HTTP; WebSocket gives a persistent full-duplex channel after an HTTP Upgrade (101).

**E30. `select` vs `poll` vs `epoll` ?** select: 1024-fd limit and O(n) scan; poll: no fixed limit but still O(n); epoll: kernel keeps the interest list and returns only ready fds, scales to tens of thousands of connections.

**E31. How does a TCP socket detect a dead peer?** `recv()==0` for a graceful FIN, `ECONNRESET` after a RST, and for silent failures use application heartbeats or TCP keepalive (otherwise a half-open connection can hang for a long time).

**E32. Unicast vs broadcast vs multicast vs anycast?** One-to-one, one-to-all in a subnet, one-to-a-group, one-to-the-nearest-of-a-group (root DNS, CDNs).

**E33. How does Wi-Fi avoid collisions?** CSMA/CA: listen, random backoff, ACKs, optional RTS/CTS for the hidden-terminal problem.

**E34. What is QUIC and why was it created?** A UDP-based, encrypted transport with streams, built-in TLS 1.3, 0-RTT resumption and connection migration; avoids TCP head-of-line blocking and ossification.

**E35. How would you debug a slow website from the network side?** Measure DNS time, TCP connect, TLS handshake, TTFB and download with `curl -w` /browser dev tools; check packet loss/RTT with `ping/mtr`; inspect TCP retransmissions in Wireshark; look at CDN/caching, HTTP version, and server latency.

*End of the Computer Networks notes, PYQs and expected questions.*

---

## 🧩 Visual Guide: Architectures and Diagrams

*Added for quick visual revision. Draw these on paper in interviews: interviewers (Apple, Microsoft, Qualcomm) love a diagram before the explanation.*

### V.1 The layer stack and encapsulation (Microsoft: "explain the layer stack")

```
 OSI (7)            TCP/IP (4/5)        PDU name    Example protocols          Device
+----------------+ +---------------+
| 7 Application  | |               |
| 6 Presentation | |  Application  |   Data        HTTP, DNS, SMTP, TLS*,      -
| 5 Session      | |               |               FTP, SSH, gRPC
+----------------+ +---------------+
| 4 Transport    | |  Transport    |   Segment     TCP, UDP, QUIC             -
+----------------+ +---------------+
| 3 Network      | |  Internet     |   Packet      IP, ICMP, ARP*, OSPF, BGP  Router
+----------------+ +---------------+
| 2 Data Link    | |  Link         |   Frame       Ethernet, Wi-Fi, PPP       Switch
| 1 Physical     | |               |   Bits        cables, radio, fibre       Hub
+----------------+ +---------------+

Encapsulation going DOWN the sender's stack:
[ HTTP data ]
[ TCP hdr | HTTP data ]                                  <- segment (ports)
[ IP hdr | TCP hdr | HTTP data ]                         <- packet  (IP addresses)
[ Eth hdr | IP hdr | TCP hdr | HTTP data | Eth trailer ] <- frame   (MAC addresses)
```

### V.2 What happens when you type a URL (Oleria, Mathworks "DNS query", Apple "DNS with www.apple.com")

```
Browser                     DNS resolver               Root / TLD / Authoritative
   |  1. cache? (browser, OS, hosts file)  miss
   |---- 2. query www.apple.com -------->|
   |                                     |-- . (root) ------> "ask .com TLD"
   |                                     |-- .com TLD ------> "ask apple.com NS"
   |                                     |-- apple.com NS --> A 17.253.144.10
   |<--- 3. IP (cached with TTL) --------|
   |
   |== 4. TCP 3-way handshake with 17.253.144.10:443 ==|
   |== 5. TLS handshake (certificate check, key exchange) ==|
   |---- 6. HTTP GET / (encrypted) ------------------------> Load balancer -> web server
   |<--- 7. 200 OK + HTML ----------------------------------  (may come from a CDN edge)
   |  8. parse HTML -> fetch CSS/JS/images (more requests, HTTP/2 multiplexed)
   |  9. build DOM + CSSOM -> layout -> paint -> page visible
```
Also mention: ARP to find the gateway's MAC, NAT at the home router, caching at each step, HSTS redirect from http to https.

### V.3 TCP connection setup and teardown

```
  Client                                Server
    |  SYN (seq=x)                        |      LISTEN
    |------------------------------------>|
    |          SYN+ACK (seq=y, ack=x+1)   |      SYN_RCVD
    |<------------------------------------|
    |  ACK (ack=y+1)                      |      ESTABLISHED
    |------------------------------------>|
    |============ data transfer ==========|
    |  FIN                                |
    |------------------------------------>|      CLOSE_WAIT
    |                     ACK             |
    |<------------------------------------|
    |                     FIN             |      LAST_ACK
    |<------------------------------------|
    |  ACK                                |
    |------------------------------------>|      CLOSED
 TIME_WAIT (2*MSL) then CLOSED
```
*Why 3 and not 2?* Both sides must learn that the other's initial sequence number was received; it also stops old duplicate SYNs from opening connections.
*The FIN trick (CHUBB question):* "how does a host know it has received all input from every upstream host?" Use one TCP connection per upstream host; when a sender finishes it closes its side (FIN), and `read()` returns 0 (EOF). Once EOF is seen on every incoming connection, all input has arrived and the host can forward its own output.

### V.4 TCP congestion control (SAP: "what is slow start?")

```
cwnd
 ^                         timeout -> ssthresh = cwnd/2, cwnd = 1, slow start again
 |                  /\
 |                 /  \   3 dup ACKs -> fast retransmit, cwnd = ssthresh (fast recovery)
 |               /     |       /
 |      ssthresh/      |     /   congestion avoidance (+1 MSS per RTT, linear)
 |            /        |   /
 |          /          | /
 |        /  slow start: cwnd doubles every RTT (exponential)
 |      /
 |____/_____________________________________________> time (RTTs)
```
*Slow start:* begin with a small congestion window (1–10 MSS) and double it each RTT until loss or `ssthresh`; then grow linearly (AIMD). It probes the network's capacity without flooding it. **Flow control** (receiver window, protects the receiver) ≠ **congestion control** (cwnd, protects the network).

### V.5 TLS 1.3 handshake: how HTTPS achieves security (Microsoft, Typeface, Qualcomm)

```
Client                                                   Server
  | ClientHello: TLS versions, cipher suites, random,      |
  |              key share (ECDHE public key), SNI         |
  |------------------------------------------------------->|
  |   ServerHello: chosen cipher, random, key share        |
  |   {Certificate}  {CertificateVerify}  {Finished}       |  { } = already encrypted
  |<-------------------------------------------------------|
  | verify certificate chain up to a trusted root CA,      |
  | check hostname + expiry; both sides derive the same    |
  | session keys from the ECDHE shared secret (HKDF)       |
  | {Finished}                                             |
  |------------------------------------------------------->|
  |<========== application data, AES-GCM encrypted =======>|
```
- **Confidentiality:** symmetric encryption (AES-GCM / ChaCha20) with session keys; **key exchange:** ephemeral Diffie–Hellman (forward secrecy).
- **Authentication:** server's **X.509 certificate** signed by a **CA**; the browser trusts root CAs built into the OS/browser.
- **Integrity:** AEAD tags / MACs detect tampering.
- TLS 1.2 needs 2 RTTs; TLS 1.3 needs 1 RTT (0-RTT resumption possible).

### V.6 Certificates and the chain of trust (Qualcomm: "X.509, trusted CAs, digital certificates")

```
[ Root CA cert ]  self-signed, preinstalled in OS/browser trust store
       | signs
[ Intermediate CA cert ]
       | signs
[ Server cert: CN/SAN = www.apple.com, public key, validity, issuer, signature ]
```
A **digital certificate** binds a public key to an identity, signed by a CA. Verification: check each signature up the chain with the issuer's public key, until a trusted root; check hostname, dates, and revocation (CRL/OCSP). A **digital signature** = hash the message, encrypt the hash with the private key; anyone verifies with the public key → authenticity + integrity + non-repudiation.

### V.7 Cryptography map (Qualcomm security questions)

```
                        Cryptography
        +---------------------+----------------------+
   Symmetric (1 shared key)   Asymmetric (key pair)    Hash (no key, one-way)
   AES, ChaCha20, DES         RSA, ECC (ECDSA, ECDH)   SHA-256, SHA-3, (MD5/SHA-1 broken)
   fast, bulk data            slow; key exchange,      integrity, passwords (with salt +
   problem: key distribution  signatures               slow hash: bcrypt/argon2), HMAC
```
- **AES:** block cipher, 128-bit blocks, 128/192/256-bit keys, rounds of SubBytes → ShiftRows → MixColumns → AddRoundKey; use with a mode like GCM (encryption + integrity).
- **RSA vs ECC:** RSA security rests on factoring; ECC on the elliptic-curve discrete log. ECC gives equal security with much smaller keys (256-bit ECC ≈ 3072-bit RSA): faster, less bandwidth/power → better for mobile/embedded. RSA is older, simpler to explain, very widely deployed.
- **Authentication** = proving who you are (passwords, certificates, signatures); **integrity** = data not altered (hashes, MACs, signatures); **confidentiality** = only intended parties can read (encryption).
- **One-way hash function:** easy to compute, infeasible to invert or to find collisions; fixed-size output (SHA-256 → 256 bits). *SHA-1 vs SHA-256 (asked about P2P projects):* SHA-1 has practical collision attacks (2017 SHAttered), so use SHA-256 for security; SHA-1 is still fine for non-adversarial checksums (git historically).

### V.8 HTTP versions (Navi: "what is HTTP/2, how does it solve head-of-line blocking?")

```
HTTP/1.1   one request at a time per TCP connection (pipelining rarely used)
           browser opens ~6 connections per host; text headers repeated every request
           req1 ---- resp1 ---- req2 ---- resp2           <- application-level HOL blocking

HTTP/2     ONE TCP connection, many STREAMS multiplexed as binary frames
           [s1 hdr][s3 data][s1 data][s5 hdr][s3 data]...  HPACK header compression,
           stream priorities, server push            <- fixes HTTP-level HOL blocking
           BUT a lost TCP packet still stalls ALL streams (TCP-level HOL blocking)

HTTP/3     runs on QUIC (over UDP): streams are independent at the transport layer,
           so one lost packet only stalls its own stream; 0/1-RTT setup with TLS 1.3 built in
```
*Can REST run on HTTP/2?* Yes: REST is an architectural style, HTTP/2 is a transport. **gRPC** uses HTTP/2 plus Protocol Buffers (binary, schema, codegen) and adds streaming RPCs (client, server, bidirectional), deadlines and strongly typed contracts. REST stays popular because it is human-readable (JSON), works natively in browsers, is cacheable via HTTP semantics, and needs no special tooling.

### V.9 REST vs SOAP vs gRPC (SAP, Apple, Meltwater)

| | REST | SOAP | gRPC |
|---|---|---|---|
| Style | architectural style over HTTP; resources + verbs | protocol with XML envelope | RPC framework |
| Format | JSON (usually) | XML only | Protocol Buffers (binary) |
| Contract | optional (OpenAPI) | strict WSDL | strict `.proto` |
| Transport | HTTP/1.1 or 2 | HTTP, SMTP, ... | HTTP/2 |
| Features | stateless, cacheable, uniform interface | WS-Security, transactions, reliable messaging | streaming, deadlines, codegen |
| Use | public web APIs | enterprise/banking legacy | internal microservices |

**REST properties:** client–server, **stateless**, cacheable, uniform interface (resources identified by URIs, standard methods GET/POST/PUT/PATCH/DELETE), layered system, (optional) code on demand. **REST vs CRUD:** CRUD is the set of data operations (Create/Read/Update/Delete); REST maps them onto HTTP methods (POST/GET/PUT-PATCH/DELETE) on resources.

### V.10 JWT authentication flow (Apple, Typeface)

```
1. POST /login {user, pass} ---------------------------> Auth server verifies password (bcrypt)
2. <-- JWT = base64url(header).base64url(payload).signature
          header  {"alg":"HS256","typ":"JWT"}
          payload {"sub":"42","role":"admin","exp":1735689600}
          signature = HMAC-SHA256(header + "." + payload, SECRET)   (or RSA/ECDSA private key)
   stored in an HttpOnly, Secure, SameSite cookie (not localStorage -> XSS can steal it)
3. GET /orders  (cookie or Authorization: Bearer <JWT>) --> API
4. API recomputes the signature with the secret/public key, checks exp/iss/aud -> no DB lookup
```
JWT is **stateless** (scales across servers) but hard to revoke before expiry → short expiry + refresh tokens + deny-list. Payload is only encoded, **not encrypted**: never put secrets in it.

### V.11 Socket programming flow (Shantanu, Viraj: "know the basic 5-line code")

```
        SERVER                                   CLIENT
 fd = socket(AF_INET, SOCK_STREAM, 0)     fd = socket(AF_INET, SOCK_STREAM, 0)
 bind(fd, addr:port)                             |
 listen(fd, backlog)                             |
 c = accept(fd)   <-- blocks --- 3-way handshake --- connect(fd, server_addr)
 read(c)/write(c) <=========== data ===========> write(fd)/read(fd)
 close(c)                                         close(fd)
```
`accept()`/`read()` block. To serve many clients or stay responsive (Qualcomm: "accept blocks, so your thread can't check a shutdown flag"): use a **thread per connection / thread pool**, or **I/O multiplexing** with `select()`/`poll()`/`epoll()` (wait on many fds plus a timeout or a self-pipe/eventfd used to signal shutdown), or non-blocking sockets.

### V.12 NAT, private networks and cloud VPC (SAP problem-solving round)

```
                 Internet
                    |
        +-----------+------------+        VPC 10.0.0.0/16 (one region)
        |  Internet Gateway      |        +--------------------------------+
        +-----------+------------+        | Public subnet 10.0.1.0/24      |
                    |                     |   load balancer, NAT gateway   |
        Route table: 0.0.0.0/0 -> IGW     | Private subnet 10.0.2.0/24     |
                                          |   app servers, databases       |
                                          | Security group = stateful      |
                                          |   firewall per instance        |
                                          | NACL = stateless per subnet    |
                                          +--------------------------------+
```
- **NAT:** many private IPs share one public IP; the router rewrites source IP:port and keeps a translation table.
- **VPC** (1-to-many with subnets), **security group** (1-to-many with rules). *Atomic creation question:* create VPC → security group → rules as one workflow; on any failure, run compensating deletes in reverse order (saga) or use infrastructure-as-code (Terraform/CloudFormation) which tracks state and rolls back.
- **S3 bucket access** (SAP): IAM policies (who), bucket policies (resource-based), ACLs (legacy), Block Public Access, pre-signed URLs for temporary access, encryption (SSE-S3/KMS).

### V.13 Push notifications and WhatsApp group limits (Apple)

```
Sender app --> WhatsApp server --(store message, look up recipient device token)--> APNs (Apple) / FCM (Google)
                                                                                      |
Recipient phone <--- one persistent TLS connection kept by the OS for ALL apps <------+
   OS wakes the app / shows the banner; the app then fetches the full message over its own connection
```
*Why a group size limit?* Every message fans out to N members (N deliveries, N receipts, N notifications); with **end-to-end encryption** the sender must encrypt for every member's devices (or manage sender keys and rekey on membership changes), so cost grows with N. Limits keep latency, server load, battery/bandwidth and abuse (spam) bounded.

## ➕ Gaps Filled: Seniors' Questions Not Covered Above

- **Interfaces (Shantanu, SAP: "what are interfaces?")** A network interface is the point where a host attaches to a network (NIC or virtual: `eth0`, `wlan0`, `lo`, `docker0`), each with its own MAC and IP configuration; a host with several interfaces is multi-homed. In software design, an interface is the contract between components.
- **Why TCP in a P2P/distributed project?** Reliable, ordered byte stream, flow and congestion control, and connection semantics (you know when a peer disconnects); file chunks must arrive intact. Use UDP for latency-critical tolerant data (voice, games, DNS) or when building your own reliability (QUIC). *How did you ensure TCP properties?* You don't re-implement them; you rely on the kernel, but you must handle partial `send`/`recv` (loop until all bytes sent/read), framing (length-prefix messages), timeouts and reconnects, and verify chunk hashes.
- **BitTorrent (SAP, CHUBB):** a `.torrent` file (or **magnet link** = a URI containing the info-hash, so metadata is fetched from peers via DHT) describes the file split into pieces with SHA-1/SHA-256 hashes; peers find each other through **trackers** or the **DHT**; download uses **rarest-first** piece selection (keeps rare pieces alive), **tit-for-tat choking** (upload to those who upload to you, plus optimistic unchoke), endgame mode; each piece is hash-verified so a modified seeder file is detected (hash mismatch → piece rejected, peer banned). Real-world relatives: Plex/streaming CDNs, game patch distribution, Windows Update delivery optimization.
- **gRPC limitations:** not natively callable from browsers (needs gRPC-Web proxy), binary payloads are hard to debug, HTTP/2 needed end-to-end (some proxies/load balancers struggle; L7 balancing needed because of long-lived connections), tighter coupling via shared `.proto` files.
- **DNS in Kubernetes (Rinish, SAP):** CoreDNS gives every Service a name `my-svc.my-namespace.svc.cluster.local` resolving to its ClusterIP; headless services return pod IPs; StatefulSet pods get stable names `pod-0.svc...`.

---

## 📘 Additions: Remaining Concepts (Layer by Layer, With Numericals)

*Added so that every concept from the MCQ-practice notes is covered here too. Numericals are asked in OAs (Oracle, MathWorks, Qualcomm MCQs).*

### N.1 Network basics

- **Transmission modes:** simplex (one direction only: keyboard, TV broadcast), half-duplex (both directions, not simultaneously: walkie-talkie, classic shared Ethernet), full-duplex (both at once: telephone, switched Ethernet).
- **Topologies:** bus (single cable; one break kills all), star (central switch; most common LAN today), ring, mesh (n(n−1)/2 links for full mesh; very reliable), tree, hybrid.
- **Network types:** PAN < LAN < MAN < WAN. **Media:** guided (twisted pair, coaxial, **fibre optic**: highest bandwidth, immune to EMI) vs unguided (radio, microwave, infrared, satellite).
- **Devices by layer:** hub/repeater (L1, one collision domain), bridge/switch (L2, MAC learning, each port = own collision domain, one broadcast domain), router (L3, separates broadcast domains), **layer-3 switch** (switching + routing in hardware), gateway (protocol conversion, any layer), modem (digital ↔ analog modulation).
- **Transport is end-to-end; data link is hop-to-hop.** PDUs: data → segment → packet → frame → bits. Session layer: dialog control and **synchronization/checkpoints**; presentation: encoding, compression, encryption.
- **Switching techniques:** circuit switching (dedicated path reserved before data: telephone; no queuing, wastes idle capacity), packet switching (store-and-forward, shared links: the Internet; datagram vs virtual circuit), message switching (whole message stored and forwarded; obsolete).
- **Signal impairments:** attenuation (loss of strength), distortion (different frequency components travel at different speeds), noise.

### N.2 Delay and capacity numericals

```
Transmission delay  Tt = L / B          (frame bits / bandwidth)       "time to PUSH bits onto the wire"
Propagation delay   Tp = d / v          (distance / signal speed, ~2×10⁸ m/s in cable)
Queuing + processing delays at routers
Total (one hop)     = Tt + Tp + Tqueue + Tproc
RTT ≈ 2·Tp (ignoring Tt)     Bandwidth-delay product = B × Tp = bits "in flight" on the link
Throughput = data transferred / total time ; K = 10³ for bandwidth, KB = 2¹⁰ bytes for data (MCQ trap)

Nyquist (noiseless channel):  max bit rate = 2·B·log₂(L)          L = signal levels
Shannon (noisy channel):      capacity C = B·log₂(1 + SNR)         SNR(dB) = 10·log₁₀(SNR)
e.g. B = 3 kHz, SNR = 30 dB (=1000): C = 3000·log₂(1001) ≈ 30 kbps
```

### N.3 Data link layer

- **Framing:** character/byte count (fragile: one error desynchronizes), byte stuffing (flag + ESC bytes), **bit stuffing** (HDLC: flag 01111110; insert a 0 after **five consecutive 1s**), physical-layer coding violations.
- **Error detection:**
  - **Parity:** single parity detects odd numbers of bit errors; 2-D parity detects more and can correct single errors.
  - **Checksum:** ones'-complement sum (used by IP, TCP, UDP).
  - **CRC:** treat data as a polynomial; append r zero bits (r = degree of **generator polynomial G**), divide (XOR) by G, the remainder is the CRC; receiver divides again: remainder 0 = no error (nonzero remainder = **syndrome**). Detects all burst errors of length ≤ r. Used in Ethernet, Wi-Fi.
- **Error correction: Hamming code:** need r check bits with **2ʳ ≥ m + r + 1** (m data bits); parity bits at positions that are powers of 2 (1, 2, 4, 8…); the syndrome gives the position of the single-bit error. Hamming distance d: detect d−1 errors, correct ⌊(d−1)/2⌋.
- **Flow control and ARQ** (a = Tp/Tt):

| Protocol | Sender window | Receiver window | On error | Efficiency |
|---|---|---|---|---|
| Stop-and-Wait | 1 | 1 | resend that frame after timeout | η = 1/(1 + 2a) |
| Go-Back-N | N ≤ 2ᵐ − 1 | 1 | **retransmit the erroneous frame and all after it** | η = N/(1 + 2a) (≤ 1) |
| Selective Repeat | ≤ 2ᵐ⁻¹ | ≤ 2ᵐ⁻¹ | **retransmit only the erroneous frame** (receiver buffers out-of-order) | η = N/(1 + 2a) (≤ 1) |

  m = sequence-number bits. Optimal window to keep the pipe full: N = 1 + 2a. Cumulative ACKs (GBN) vs individual ACKs/NAKs (SR).
- **Multiple access (MAC) protocols:** *channel partitioning* (FDMA, TDMA, CDMA), *random access*, *taking turns* (polling, token passing).
  - **Pure ALOHA:** transmit any time; vulnerable period 2×Tf; max throughput **1/(2e) ≈ 18.4%**.
  - **Slotted ALOHA:** transmit only at slot starts; max **1/e ≈ 36.8%**.
  - **CSMA:** listen before talking (1-persistent, non-persistent, p-persistent).
  - **CSMA/CD** (wired Ethernet, half-duplex): detect a collision while sending, jam, then binary exponential backoff; requires **Tt ≥ 2·Tp**, i.e. minimum frame size = 2 × Tp × B (hence Ethernet's 64-byte minimum). Efficiency ≈ 1/(1 + 6.44a).
  - **CSMA/CA** (Wi-Fi): collisions can't be detected over radio, so avoid them with backoff, RTS/CTS and ACKs (the hidden-terminal problem).
- **Ethernet (IEEE 802.3) frame:** preamble (7) + SFD (1) | destination MAC (6) | source MAC (6) | EtherType/Length (2) | payload 46–1500 | CRC (4). **Min frame 64 B, max 1518 B, MTU 1500 B.** MAC address = 48 bits, the first 24 = **OUI (manufacturer)**. Speeds: 10 Mbps → Fast (100 M) → Gigabit → 10/40/100 G.
- **Switching details:** MAC learning table, flooding unknown destinations; **VLANs** split one switch into separate broadcast domains (802.1Q tagging adds a 4-byte tag); **Spanning Tree Protocol (STP)** elects a root bridge and blocks redundant ports to prevent broadcast loops.
- **Other data-link protocols:** PPP (point-to-point, used on serial/DSL links, with authentication PAP/CHAP), HDLC (bit-oriented, flag framing).

### N.4 Network layer extras

- **IPv4 header:** version, IHL (header length in 4-byte words; header 20–60 B), TOS/DSCP, total length, identification, **flags (DF = don't fragment, MF = more fragments)**, **fragment offset** (in 8-byte units), TTL, protocol (6 TCP, 17 UDP, 1 ICMP), header checksum, source/destination IP, options.
- **Fragmentation numerical:** 4000-byte datagram (20 B header + 3980 B data) over MTU 1500: each fragment carries ≤ 1480 data bytes (a multiple of 8) → fragments of 1480, 1480, 1020 data bytes, offsets 0, 185, 370, MF = 1, 1, 0. IPv6 routers don't fragment (only the source; Path MTU discovery).
- **Special addresses:** network address (host bits 0), **directed broadcast** (host bits all 1: to all hosts of a specific network), limited broadcast 255.255.255.255 (local network only), loopback 127.0.0.0/8, private 10/8, 172.16/12, 192.168/16, APIPA 169.254/16. Usable hosts = **2^h − 2**.
- **Subnetting recipe:** company needs 500 hosts → 2^h − 2 ≥ 500 → h = 9 → prefix **/23**. **VLSM:** allocate the largest subnet first from the block, then the next largest in the remaining space (variable-length subnet masks avoid waste). Mask ↔ prefix: /24 = 255.255.255.0, /25 = .128, /26 = .192, /27 = .224, /28 = .240, /29 = .248, /30 = .252.
- **IPv6:** 128 bits written as **8 groups of 4 hex digits** (`2001:db8::1`, `::` compresses zeros once); **fixed 40-byte header**, no header checksum, no router fragmentation, extension headers, no broadcast (multicast/anycast instead), **SLAAC auto-configuration**, NDP replaces ARP. Transition: dual stack, tunnelling, NAT64.
- **ICMP:** echo (ping), destination unreachable, time exceeded (used by traceroute), redirect; source quench is deprecated. **IGMP:** hosts join/leave multicast groups.
- **Routing basics:** routers forward by **longest prefix match**; static vs dynamic routing; interior (IGP) vs exterior (EGP) protocols.

| | Distance Vector | Link State |
|---|---|---|
| Algorithm | **Bellman-Ford** | **Dijkstra** (non-negative weights, O(V²) or O(E log V)) |
| Knows | neighbours' distance tables only | the full topology (LSAs flooded) |
| Shares with | **neighbours only**, periodically | all routers, on change |
| Problems | slow convergence, **count-to-infinity** (fixes: split horizon, poison reverse, hold-down) | more memory/CPU |
| Protocols | **RIP** (hop count, max 15, **UDP port 520**, updates every 30 s) | **OSPF** (cost based on bandwidth, areas, IP protocol 89) |

  **EIGRP** (Cisco, advanced distance vector/hybrid, DUAL algorithm). **BGP** (path-vector, the Internet's inter-AS protocol, TCP port 179; **eBGP** between ASes, **iBGP** within an AS; policy-based routing).
- **Congestion/traffic shaping:** **leaky bucket** (output at a constant rate, smooths bursts, drops overflow) vs **token bucket** (tokens accumulate at rate r up to b; allows bursts).
- **SDN:** separates the control plane (central controller) from the data plane (switches) via OpenFlow; **NFV** runs network functions (firewalls, load balancers) as software on commodity servers.

### N.5 Transport layer extras

- A connection is identified by the **5-tuple** (protocol, src IP, src port, dst IP, dst port); ports 16 bits; well-known 0–1023, registered 1024–49151, ephemeral 49152–65535.
- **TCP header:** source/destination ports (16 bits each), **sequence number (32 b)**, **acknowledgement number (32 b)** (next byte expected), header length, flags (SYN, ACK, FIN, RST, PSH, URG), window (16 b; scaled by the window-scale option), checksum, urgent pointer, options (MSS, SACK, timestamps). Header 20–60 B; UDP header fixed 8 B.
- **Sequence-number wrap-around:** 2³² bytes; at 10 Gbps this wraps in ~3.4 s → PAWS (timestamps) protects against old duplicates.
- **TCP termination is 4-way** (FIN, ACK, FIN, ACK; can be 3 with FIN+ACK combined); TIME_WAIT lasts 2·MSL. Main states: CLOSED, LISTEN, SYN_SENT, SYN_RCVD, ESTABLISHED, FIN_WAIT_1/2, CLOSE_WAIT, LAST_ACK, TIME_WAIT.
- **Effective window = min(rwnd, cwnd).** Retransmission: timeout (RTO from smoothed RTT, Jacobson/Karn) or 3 duplicate ACKs (fast retransmit). TCP uses Go-Back-N-like cumulative ACKs plus **selective ACK (SACK)**.
- **Silly window syndrome:** tiny segments waste bandwidth; **Nagle's algorithm** (sender buffers small writes until an ACK returns) and **Clark's solution** (receiver advertises a zero window until it can accept an MSS or half its buffer).
- **UDP uses:** DNS, DHCP, VoIP, video streaming, online games, TFTP, SNMP (low latency, no connection setup, multicast/broadcast, the app tolerates loss).
- TCP does **segmentation & reassembly** of the byte stream; UDP preserves message boundaries.

### N.6 Application layer extras

- **Port numbers to memorize:** FTP 20 (data)/21 (control), SSH 22, Telnet 23, SMTP 25 (587 submission, 465 SMTPS), DNS 53, DHCP 67 (server)/68 (client), TFTP 69, HTTP 80, POP3 110, NTP 123, IMAP 143, SNMP 161/162, LDAP 389, HTTPS 443, MySQL 3306, RDP 3389, PostgreSQL 5432, Redis 6379.
- **HTTP connection models:** **non-persistent** (new TCP connection per object: **2 RTT per object**; a page with n objects ≈ 2RTT + n·2RTT serially) vs **persistent** (HTTP/1.1 keep-alive: one connection, ≈ 1 RTT per object after setup; with pipelining ≈ 1 RTT for all). HTTP is stateless (cookies add state) and half-duplex request–response.
- **Status codes:** 1xx info, 2xx success (200, 201, 204), 3xx redirect (301 permanent, 302/307 temporary, 304 not modified), 4xx client (400, 401 unauthenticated, 403 forbidden, 404, 405, 409, 429), 5xx server (500, 502 bad gateway, 503 unavailable, 504 gateway timeout). Methods: GET (safe, idempotent), POST, PUT (idempotent), PATCH, DELETE (idempotent), HEAD, OPTIONS.
- **Email:** SMTP pushes mail (sending/relaying, port 25); POP3 downloads and usually deletes, IMAP keeps mail on the server and syncs folders (retrieve); **MIME** allows attachments/non-ASCII content; anti-spoofing: **SPF, DKIM, DMARC**.
- **FTP** uses two connections (control 21 + data 20), state on the server, active vs passive mode, sends credentials **unencrypted** (use SFTP/FTPS). **TFTP:** UDP 69, no authentication, simple (boot images). **DHCP:** DORA (Discover, Offer, Request, Ack). **DNS records:** A, AAAA, CNAME, MX, NS, TXT, PTR, SOA; iterative vs recursive queries. **LDAP** (directory services), **RDP** (remote desktop), **SNMP** (network management), Telnet (unencrypted remote login) vs SSH.
- **Application architectures:** client–server vs peer-to-peer vs hybrid.

### N.7 Security extras

- **Common attacks and defences:**

| Attack | What | Defence |
|---|---|---|
| DoS / DDoS | flood a service (SYN flood, amplification) | rate limiting, SYN cookies, CDN/scrubbing |
| Man-in-the-middle | intercept/alter traffic (ARP spoofing, rogue Wi-Fi) | TLS with certificate validation, HSTS |
| Spoofing | fake IP/MAC/email sender | ingress filtering, SPF/DKIM/DMARC |
| Phishing | trick users into giving credentials | training, MFA, link checks |
| SQL injection | user input executed as SQL | parameterized queries, least privilege |
| **XSS** | injected script runs in other users' browsers | output encoding, CSP, HttpOnly cookies |
| CSRF | forged request using the victim's cookies | CSRF tokens, SameSite cookies |
| Replay | resend captured valid messages | nonces, timestamps |
| Ransomware / malware / worm / trojan | encrypt-and-extort / malicious code / self-propagating / disguised as legit | backups, patching, EDR, least privilege |
| **Zero-day** | exploit of an unknown, unpatched vulnerability | defence in depth, monitoring, fast patching |

- **Firewalls:** packet filter (stateless, rules on IP/port), stateful (tracks connections), **application-layer/proxy firewall and WAF** (HTTP-aware: blocks SQLi/XSS patterns), **NGFW** (deep packet inspection + app awareness + IDS/IPS). **IDS** detects and alerts, **IPS** blocks inline (signature-based vs anomaly-based). **VPN:** encrypted tunnel (IPsec, SSL/TLS, WireGuard). **Proxy** (forward, on behalf of clients) vs **reverse proxy** (in front of servers: load balancing, TLS termination, caching). **DMZ** hosts public-facing servers.
- **Principles:** CIA triad, **principle of least privilege**, **defence in depth**, separation of duties. **Authentication factors:** something you know (password), have (phone/token), are (biometrics) → MFA. **Authentication vs authorization** (who you are vs what you may do).
- **PKI:** CAs, certificates, revocation (CRL/OCSP), registration authorities. **Hybrid approach (real world):** asymmetric crypto to exchange/agree a session key, symmetric crypto for the bulk data (TLS).
- **Same-Origin Policy and CORS:** browsers block scripts from reading responses from a different origin (scheme + host + port); **CORS** headers (`Access-Control-Allow-Origin`, preflight OPTIONS) let a server explicitly allow other origins.
- **Wireless and emerging:** Wi-Fi security WEP (broken) → WPA → **WPA2** (AES-CCMP) → **WPA3** (SAE, forward secrecy); Bluetooth (PAN), **Zigbee / LoRa** (low-power IoT), **MQTT** (lightweight publish–subscribe IoT protocol over TCP), 5G. Scaling servers: **horizontal vs vertical scaling**.
- **Network utilities:** `ping` (ICMP reachability/RTT), `traceroute`/`tracert` (path via TTL expiry), `nslookup`/`dig` (DNS), `netstat`/`ss` (connections and ports), `ifconfig`/`ip addr`, `arp -a`, `curl`, `tcpdump`/Wireshark (packet capture), `nmap` (port scan).
