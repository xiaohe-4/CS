# Computer Networks — Final Examination (Mock Exam 2)

**Time Allowed:** 120 Minutes  
**Total Score:** 100 Points  
**Instructions:**
1. This examination paper consists of **five parts**: Terminology Explanation (10 pts), Multiple-Choice Questions (30 pts), True or False Questions (10 pts), Short-Answer Questions (20 pts), and Application & Calculation Problems (30 pts).
2. Unless otherwise stated, network transmission rates follow standard networking decimal prefixes ($1\text{ kbps} = 10^3\text{ bit/s}$, $1\text{ Mbps} = 10^6\text{ bit/s}$, $1\text{ Gbps} = 10^9\text{ bit/s}$), and $1\text{ Byte (B)} = 8\text{ bits}$.
3. Show all necessary formulas, intermediate steps, and units in Part V.

---

## Part I. Terminology Explanation (10 Points; 5 items × 2 points each)

Briefly define each of the following networking terms, including its core mechanism/function and key distinguishing feature:

1. **Store-and-Forward Transmission**
2. **Conditional GET (in Web Caching)**
3. **Flow Control vs. Congestion Control (in TCP)**
4. **Forwarding vs. Routing (Data Plane vs. Control Plane)**
5. **ARP (Address Resolution Protocol)**

---

## Part II. Multiple-Choice Questions (30 Points; 20 questions × 1.5 points each)

*Choose the **ONE** best answer for each question.*

**1.** A $2\text{ Mbps}$ link is shared by multiple users. Each user generates data at a constant rate of $200\text{ kbps}$ when active, and is active only $10\%$ of the time. Under **circuit switching with TDM**, what is the maximum number of simultaneous users that can be supported on this link?  
A. $10$  
B. $20$  
C. $35$  
D. $100$  

**2.** Suppose $10$ servers are connected to a core network via $10\text{ Mbps}$ dedicated server access links, and $10$ clients are connected to the core network via $5\text{ Mbps}$ dedicated client access links. All $10$ server-client pairs simultaneously transfer large files across **one shared $40\text{ Mbps}$ core backbone link**, which divides its capacity equally among active flows. What is the maximum achievable end-to-end throughput for each server-client pair?  
A. $4\text{ Mbps}$  
B. $5\text{ Mbps}$  
C. $10\text{ Mbps}$  
D. $40\text{ Mbps}$  

**3.** Which network security threat involves a passive receiver silently recording copies of frames or packets passing over a shared medium (such as an unencrypted wireless LAN) without injecting any packets into the channel, and what is the primary countermeasure against it?  
A. IP spoofing; countered by increasing link bandwidth  
B. Distributed Denial-of-Service (DDoS); countered by ARP caching  
C. Packet sniffing; countered by cryptographic encryption  
D. SYN flooding; countered by fragmented IPv4 headers  

**4.** Which HTTP request method asks a Web server to respond with **only the HTTP status line and response headers**, omitting the requested object from the entity body (commonly used for testing, link validation, or metadata checks)?  
A. `GET`  
B. `HEAD`  
C. `POST`  
D. `PUT`  

**5.** Which of the following statements comparing **SMTP** and **HTTP** is **CORRECT**?  
A. Both SMTP and HTTP are primarily pull protocols that use UDP port 25.  
B. SMTP is primarily a push protocol that places all message parts/attachments into one message (traditionally restricted to 7-bit ASCII, using MIME for binary data), whereas HTTP is primarily a pull protocol that encapsulates each object in its own response message.  
C. HTTP requires 7-bit ASCII encoding for JPEG images, whereas SMTP natively transmits raw unencoded binary payloads.  
D. In Web-based email (e.g., browser-based mail), HTTP completely replaces SMTP even for mail transfer *between* different organizations' mail servers.  

**6.** Why does **DNS** typically use **UDP** (port 53) for standard name-resolution queries, yet also support **TCP** (port 53)?  
A. Standard DNS queries are small single-round exchanges that avoid TCP's 1-RTT connection-setup overhead over UDP, whereas TCP port 53 is used for zone transfers and large responses.  
B. UDP guarantees reliable in-order delivery for DNS queries, whereas TCP does not.  
C. Root DNS servers only implement UDP, whereas local DNS servers only implement TCP.  
D. DNS uses TCP port 53 exclusively for DHCP address leasing.  

**7.** Host C runs a connectionless UDP server process bound to UDP port `6789`. Host A (`10.0.1.2`, source port `5000`) and Host B (`10.0.2.8`, source port `5000`) both send UDP segments to Host C (`10.0.9.9`, destination port `6789`). How does Host C's transport layer demultiplex these two arriving UDP segments?  
A. It delivers them to two separate UDP connection sockets distinguished by their 4-tuples.  
B. It delivers both segments to the **same** UDP socket because standard UDP demultiplexing uses the 2-tuple `(Destination IP, Destination Port)`.  
C. It drops Host B's segment because both senders used source port `5000`.  
D. It forwards Host B's segment to TCP port `6789` instead.  

**8.** A standard UDP header has a fixed length of $8\text{ bytes}$ ($4$ fields $\times$ $2\text{ bytes}$ each). What exact quantity is represented by the 16-bit **Length** field in the UDP header?  
A. Length of the application payload only (in bytes)  
B. Length of the UDP header only (in 32-bit words)  
C. Length of the entire UDP segment, including both the $8\text{-byte}$ UDP header and the application data (in bytes)  
D. Length of the encapsulating IPv4 header plus UDP header (in bytes)  

**9.** Host A uses a **stop-and-wait** reliable transport protocol to send $1,500\text{-byte}$ packets over a $10\text{ Mbps}$ link whose round-trip propagation delay is $RTT = 28.8\text{ ms}$. Ignoring ACK transmission time and processing delay, what is the sender's channel utilization $U_{\text{sender}}$?  
A. $2\%$ ($0.02$)  
B. $4\%$ ($0.04$)  
C. $8\%$ ($0.08$)  
D. $40\%$ ($0.40$)  

**10.** Suppose a sliding-window protocol has a **sequence number space of size $K = 12$** (i.e., there are exactly $12$ distinct sequence numbers $\{0, 1, \dots, 11\}$, *not* a 12-bit field). What are the maximum valid sender window sizes for **Go-Back-N (GBN)** and equal-window **Selective Repeat (SR)**?  
A. GBN: $11$, SR: $6$  
B. GBN: $12$, SR: $6$  
C. GBN: $4095$, SR: $2048$  
D. GBN: $11$, SR: $11$  

**11.** During an active TCP connection, Host B sends a segment to Host A with the `ACK` flag set and `Acknowledgment Number = 2400`. What does `Ack = 2400` indicate?  
A. Host B has received segment number `2400` and is acknowledging only that single segment.  
B. Host B has cumulatively received all data bytes up through byte `2399` without gaps, and expects byte `2400` next from Host A.  
C. Host B has received `2400` bytes in the most recent segment alone.  
D. Byte `2400` is guaranteed to have been lost and must be retransmitted via UDP.  

**12.** Which statement correctly describes TCP's **`TIME_WAIT`** state and **`SYN cookies`**?  
A. `TIME_WAIT` occurs before the three-way handshake begins, and `SYN cookies` encrypt HTTP cookies using TLS.  
B. The side performing the active close enters `TIME_WAIT` (typically $2 \cdot MSL$) to handle a potentially lost final `ACK` and allow old duplicate segments to expire; `SYN cookies` defend against `SYN flood` attacks by encoding state into the server's initial sequence number instead of allocating half-open state immediately.  
C. Only UDP servers enter `TIME_WAIT`, while `SYN cookies` double the TCP receive window `rwnd`.  
D. `TIME_WAIT` permanently blocks port 80 on a Web server until reboot.  

**13.** A router output port uses **Weighted Fair Queuing (WFQ)** across three traffic classes with weights $w_1 = 1$, $w_2 = 2$, and $w_3 = 5$ on an $80\text{ Mbps}$ outgoing link. During a congested interval in which all three class queues remain continuously non-empty, what transmission rate is allocated to **Class 2**?  
A. $10\text{ Mbps}$  
B. $16\text{ Mbps}$  
C. $20\text{ Mbps}$  
D. $40\text{ Mbps}$  

**14.** Which of the following IPv4 addresses belongs to an **RFC 1918 private IPv4 address block**, and how do intermediate IPv4 routers handle the **IPv4 Header Checksum** field?  
A. `172.20.15.8`; every intermediate IPv4 router must recompute/update the IPv4 header checksum because the `TTL` field is decremented at each hop.  
B. `172.35.10.1`; intermediate IPv4 routers never modify or recompute the IPv4 header checksum.  
C. `192.169.1.10`; only the final destination host computes the IPv4 header checksum.  
D. `11.0.0.1`; IPv4 has no header checksum field (only IPv6 has one).  

**15.** A regional ISP owns four contiguous `/24` address blocks: `198.51.100.0/24`, `198.51.101.0/24`, `198.51.102.0/24`, and `198.51.103.0/24`. Using **CIDR route aggregation**, into which single prefix can the ISP aggregate all four blocks without including any extra addresses?  
A. `198.51.100.0/20`  
B. `198.51.100.0/22`  
C. `198.51.96.0/22`  
D. `198.51.100.0/23`  

**16.** In classic UDP-based **`traceroute`**, how does the source host learn the IP addresses of intermediate routers along the path and detect that its probes have reached the final destination host?  
A. Intermediate routers return `DHCP Offer` messages, and the destination returns `HTTP 200 OK`.  
B. Probes are sent with `TTL = 1, 2, 3, ...`; intermediate routers return **ICMP Time Exceeded (Type 11)** messages when `TTL` hits $0$, and the destination host returns **ICMP Destination Port Unreachable (Type 3, Code 3)**.  
C. Every router appends its MAC address to the TCP options field, and the destination returns `ARP Reply`.  
D. Intermediate routers establish BGP TCP sessions directly with the end host.  

**17.** When a BGP router learns multiple valid routes to the same external destination prefix, in what priority order does the standard BGP route-selection decision process evaluate them?  
A. Lowest physical router hop count across the entire Internet $\rightarrow$ Highest `TTL` $\rightarrow$ Lowest MAC address  
B. Highest **Local Preference** $\rightarrow$ Shortest **`AS-PATH`** $\rightarrow$ **Hot-Potato Routing** (lowest intra-AS cost to `NEXT-HOP` gateway) $\rightarrow$ BGP identifiers  
C. Hot-Potato Routing first $\rightarrow$ Longest `AS-PATH` $\rightarrow$ Lowest Local Preference  
D. Alphabetical order of domain names in DNS `MX` records  

**18.** Which statement comparing **single-bit parity**, **two-dimensional (2-D) parity**, and an **$r\text{-bit}$ CRC** is **TRUE**?  
A. Single-bit parity can correct any 1-bit error, whereas 2-D parity can only detect errors.  
B. Two-dimensional parity can **both detect and correct** any single-bit error (by identifying the row and column intersection), and an $r\text{-bit}$ CRC detects **all** burst errors of length $\le r$ bits.  
C. An $r\text{-bit}$ CRC is computed by 1's-complement addition with end-around carry, identical to the UDP checksum.  
D. Single-bit even parity detects all 2-bit errors with $100\%$ certainty.  

**19.** In a standard untagged IEEE 802.3 Ethernet frame (excluding the $8\text{-byte}$ preamble and start-of-frame delimiter), what is the **minimum valid frame size**, and what happens when a host transmits a $30\text{-byte}$ IPv4 datagram over Ethernet?  
A. Minimum frame size is $46\text{ bytes}$; no padding is needed because $30 + 18 = 48 > 46$.  
B. Minimum frame size is $64\text{ bytes}$ ($14\text{ B}$ header $+ 46\text{ B}$ min data $+ 4\text{ B}$ CRC); the link layer adds **$16\text{ bytes}$ of padding** so the data field reaches $46\text{ bytes}$.  
C. Minimum frame size is $1,500\text{ bytes}$; the datagram is padded with $1,470\text{ bytes}$.  
D. Ethernet drops any IPv4 datagram smaller than $64\text{ bytes}$ and sends an ICMP error.  

**20.** In switched enterprise LANs, which standard inserts a **$4\text{-byte}$ tag** into Ethernet frames carried over a **VLAN trunk link** between switches, and which protocol prevents broadcast storms caused by physical loops among switches?  
A. IEEE 802.11 for trunking; OSPF for Layer-2 loop elimination  
B. IEEE 802.1Q for VLAN trunking; Spanning Tree Protocol (STP) for Layer-2 loop elimination  
C. ARP for VLAN trunking; DHCP for Layer-2 loop elimination  
D. MPLS for VLAN trunking; RIP for Layer-2 loop elimination  

---

## Part III. True or False Questions (10 Points; 10 statements × 1 point each)

*Mark each statement as **True (T)** or **False (F)**.*

1. **[ ]** Circuit-switched networks never use any form of multiplexing; multiplexing (such as FDM or TDM) exists exclusively in packet-switched networks.
2. **[ ]** Even when the long-term average packet arrival rate is strictly less than the link transmission capacity (traffic intensity $\rho = La/R < 1$), transient queuing delays and buffer-overflow losses can still occur if packets arrive in bursts.
3. **[ ]** Persistent HTTP (`HTTP/1.1` keep-alive) **always** uses pipelining; it is impossible to use persistent HTTP in a stop-and-wait request-response manner on a persistent connection.
4. **[ ]** Although DNS is an essential core directory service of the Internet used by web browsers and mail servers alike, DNS itself is an **application-layer** protocol rather than a network-layer protocol.
5. **[ ]** An application running over **UDP** can never achieve reliable data delivery under any circumstances.
6. **[ ]** Unlike Selective Repeat (SR), a Go-Back-N (GBN) sender can **never** receive an ACK whose sequence number falls outside (below) its current `[send_base, nextseqnum - 1]` window.
7. **[ ]** When both the sender's and receiver's window sizes are set to $1$ and $1\text{-bit}$ (`0/1`) sequence numbers are used, both Go-Back-N (GBN) and Selective Repeat (SR) behave equivalently to the alternating-bit stop-and-wait protocol.
8. **[ ]** The `Total Length` (Datagram Length) field in an IPv4 header specifies the length in bytes of the **transport-layer payload only**, excluding the IPv4 header itself.
9. **[ ]** Inside an Autonomous System (AS), running **iBGP** completely replaces the need for an intra-AS routing protocol (IGP) such as OSPF or RIP.
10. **[ ]** Modern full-duplex switched Ethernet links (point-to-point between a host NIC and a switch port) have no collisions on the wire and therefore do not need to run CSMA/CD collision detection.

---

## Part IV. Short-Answer Questions (20 Points; 5 questions × 4 points each)

**1. (4 pts) Message Segmentation & Store-and-Forward Pipelining:**  
Explain why breaking a large application message into many smaller packets reduces total end-to-end transfer time across a multi-hop store-and-forward network. Give **two additional advantages** and **two disadvantages (overheads)** of message segmentation.

**2. (4 pts) DNS Distributed Hierarchy & Local DNS Cache Sampling:**  
Why does DNS adopt a *distributed, hierarchical* database design instead of a single centralized DNS server? Suppose you can inspect the cached resource records of your organization's Local DNS server: how could you roughly identify which external Web servers are most popular among local users, and why can this method **not** yield exact user visit counts? (Give at least 3 reasons for inaccuracy.)

**3. (4 pts) Why Choose UDP & Why TCP Uses a 3-Way (Not 2-Way) Handshake:**  
(a) Give **four** concrete reasons why certain applications (e.g., DNS, real-time multimedia, or QUIC/HTTP3) prefer UDP over TCP, distinguishing control over *what* is sent and *when* it is sent.  
(b) Explain why TCP uses a **three-way handshake** rather than a two-way handshake to establish connections. What can go wrong in a two-way handshake when old delayed duplicate connection requests or data segments circulate in the network?

**4. (4 pts) IPv4 vs. IPv6 Design Comparison:**  
Compare **IPv4** and **IPv6** across at least **four** key header/protocol dimensions (address size, header length/options structure, router fragmentation behavior, and header checksum). Briefly explain *why* IPv6 eliminated router-level fragmentation and the network-layer header checksum.

**5. (4 pts) Collisions in CSMA, Minimum Frame Size in CSMA/CD, and Wireless CSMA/CA:**  
(a) Why can frame collisions still occur in CSMA even though every node listens to the channel before transmitting? Why does half-duplex CSMA/CD require a minimum frame size ($L/R \ge 2\tau$)?  
(b) Why does IEEE 802.11 Wi-Fi use **CSMA/CA** (Collision Avoidance with link-layer ACKs and optional `RTS/CTS`) rather than CSMA/CD? How does `RTS/CTS` mitigate the hidden terminal problem?

---

## Part V. Application & Calculation Problems (30 Points; 5 problems × 6 points each)

### Problem 1 (6 pts) — Batch FIFO Queuing Delay & Shared-Core Bottleneck Throughput (Ch 1)

1. **(3 pts) Batch Arrival Queuing Delay:** Suppose $N = 8$ packets, each of size $L = 1,500\text{ bytes}$, arrive **simultaneously** at $t = 0$ at an initially idle router output link operating at transmission rate $R = 12\text{ Mbps}$ with First-In-First-Out (FIFO) scheduling.
   - Compute the transmission delay $L/R$ of a single packet.
   - Derive the general expression for the **average queuing delay** (waiting time before transmission begins, *excluding* each packet's own transmission time) across $N$ simultaneously arriving packets, and calculate its exact numerical value (in $\text{ms}$) for $N = 8$.
   - Now suppose a batch of $N = 8$ such packets arrives deterministically **every $8\text{ ms}$** ($t = 0, 8\text{ ms}, 16\text{ ms}, \dots$). Note that the average traffic intensity is $\rho = 1$. Does the queue grow without bound, or what is the long-run average queuing delay per packet? Justify briefly.
2. **(3 pts) Bottleneck Throughput with Shared Backbone:** Suppose **5** origin servers (each with a dedicated $R_s = 20\text{ Mbps}$ server access link) simultaneously send a $60\text{ MB}$ file ($1\text{ MB} = 10^6\text{ bytes}$, so $F = 480\text{ Mbits}$) to **5** distinct clients (each with a dedicated $R_c = 15\text{ Mbps}$ client access link). All 5 transfers traverse a single shared core backbone link of capacity $R_{\text{core}} = 50\text{ Mbps}$, which divides its bandwidth equally among active transfers.
   - What is the end-to-end throughput achieved by each server-client transfer, which link is the bottleneck, and how long does each $60\text{ MB}$ file transfer take?
   - If the ISP upgrades the shared core link to $R_{\text{core}}' = 100\text{ Mbps}$, what are the new per-transfer throughput, the new bottleneck link, and the new file transfer time?

---

### Problem 2 (6 pts) — Institutional Web Caching & Access-Link Delay Analysis (Ch 2)

A university campus network ($100\text{ Mbps}$ LAN) connects to the public Internet via an institutional access link of bandwidth $R_{\text{access}} = 20\text{ Mbps}$.
- The average Web object size is $L = 1\text{ Mbit}$ ($10^6\text{ bits}$); HTTP request message sizes are negligible.
- Campus browsers generate requests to origin Web servers at an average rate of $\lambda = 20\text{ requests/s}$.
- The average Internet round-trip delay between the campus side of the access router and origin Web servers is $D_{\text{Internet}} = 2.0\text{ s}$.
- Model the average access-link delay (service + queuing) using $D_{\text{access}}(U) = \dfrac{D_0}{1 - U}$ for $U < 1$, where $D_0 = \dfrac{L}{R_{\text{access}}}$ is the unloaded access-link transmission time of one object and $U$ is the access-link traffic intensity (utilization). On a local cache hit, the total LAN response time is $D_{\text{hit}} = 10\text{ ms} = 0.01\text{ s}$; on a cache miss, total delay is $D_{\text{miss}} = D_{\text{Internet}} + D_{\text{access}}(U)$.

1. **(2 pts) Baseline (No Cache, $20\text{ Mbps}$ Access Link):** Calculate $D_0$ and the access-link traffic intensity $U_0$. Explain what happens to the queuing delay and total response time under this baseline configuration.
2. **(2 pts) Option A — Upgrade Access Link to $100\text{ Mbps}$ (Still No Cache):** Calculate the new unloaded service time $D_0'$, the new access-link utilization $U'$, the new access-link delay $D_{\text{access}}'$, and the resulting average total response time.
3. **(2 pts) Option B — Keep $20\text{ Mbps}$ Access Link, Install a Local Web Cache with Hit Rate $h = 0.40$ ($40\%$):** Calculate the new external traffic rate on the $20\text{ Mbps}$ access link, the new access-link utilization $U_1$, the access-link delay $D_{\text{access},1}$ on a cache miss, and the overall **average response time** across all requests. Compare Option B with Option A.

---

### Problem 3 (6 pts) — TCP Reno (vs. Tahoe) Congestion Control Trace (Ch 3)

Consider a **TCP Reno** connection with `MSS = 1 KB`, initial congestion window `cwnd = 1 MSS` at **Transmission Round 1**, and initial slow-start threshold `ssthresh = 8 MSS`. Assume the receiver's advertised window `rwnd` is very large so transmission is constrained solely by `cwnd`. Use the standard discrete per-RTT round model taught in lectures:
- In **Slow Start** (`cwnd < ssthresh`), `cwnd` doubles each round (capped at `ssthresh` if doubling would exceed `ssthresh`).
- In **Congestion Avoidance** (`cwnd >= ssthresh`), `cwnd` increases linearly by $+1\text{ MSS}$ per round.
- **Loss Event 1:** During **Round 8**, packet loss is detected via **three duplicate ACKs** (`ssthresh` becomes `cwnd / 2`, and after fast recovery completes, Round 9 transmits at `cwnd = ssthresh` in Congestion Avoidance).
- **Loss Event 2:** During **Round 13**, packet loss is detected via a **retransmission timeout** (`ssthresh` becomes `cwnd / 2`, and Round 14 restarts at `cwnd = 1 MSS` in Slow Start).

1. **(3 pts)** Construct a table listing **`cwnd` (in MSS)**, **`ssthresh` (in MSS)**, and the **operating phase** (Slow Start or Congestion Avoidance) for **every round from Round 1 through Round 16**. Also specify what transient inflated `cwnd` value TCP Reno sets at the instant it enters Fast Recovery upon receiving the 3rd duplicate ACK in Round 8.
2. **(1.5 pts)** During which transmission round is the **35th segment** transmitted? Show your cumulative segment count per round.
3. **(1.5 pts)** If the connection used **TCP Tahoe** instead of TCP Reno (with the exact same loss event occurring in Round 8 and no further losses through Round 13), list the values of `cwnd` and `ssthresh` from **Round 8 through Round 13**.

---

### Problem 4 (6 pts) — Longest Prefix Matching, NAPT Translation & SDN Flow Rules (Ch 4)

1. **(2.5 pts) Longest Prefix Matching:** A router uses longest prefix matching on **$8\text{-bit}$ binary destination addresses** (`00000000` to `11111111`, decimal `0` to `255`) with the following 5-entry forwarding table:

   | Prefix Match | Output Interface |
   |---|---|
   | `00` | Interface 0 |
   | `0` | Interface 1 |
   | `101` | Interface 2 |
   | `10` | Interface 3 |
   | `otherwise` | Interface 4 |

   For **each** of Interfaces `0, 1, 2, 3, 4`, determine: (i) the exact effective binary pattern(s) routed to that interface, (ii) the decimal address range, and (iii) the exact number of distinct $8\text{-bit}$ addresses matched (verify they sum to $256$).
2. **(2 pts) NAT / NAPT Translation:** Inside a home network (`192.168.0.0/24`), Host H (`192.168.0.15`) opens a TCP connection from ephemeral port `52000` to an external Web server (`198.51.100.25`, port `80`). The home NAT router's public WAN interface IP address is `203.0.113.9`, and the NAT router assigns external NAT port `60001` to this flow. Write the 4-tuple `(Source IP, Source Port, Destination IP, Destination Port)` of:
   - **(i)** the outbound request datagram on the home LAN;
   - **(ii)** the outbound request datagram on the public WAN;
   - **(iii)** the inbound reply datagram arriving from the Web server on the public WAN;
   - **(iv)** the inbound reply datagram forwarded onto the home LAN.
3. **(1.5 pts) Traditional Forwarding vs. SDN Generalized Forwarding:** Suppose Hosts `H1 (10.1.0.1)` and `H2 (10.1.0.2)` both send packets through switch/router `R1` to the same destination host `H3 (10.2.0.9)`. `R1` has two valid outgoing links toward `H3`: `Port 3` and `Port 4`. Can traditional destination-based IP forwarding at `R1` route packets from `H1` to `H3` out `Port 3` while routing packets from `H2` to `H3` out `Port 4`? Explain why or why not, and write two **SDN (OpenFlow) `Match + Action`** flow-table entries at `R1` that achieve this policy.

---

### Problem 5 (6 pts) — Distance-Vector Routing, Switch Self-Learning & CSMA/CD (Ch 5 & Ch 6)

1. **(3 pts) Distance-Vector (DV) Routing:** Consider node `x` with two direct neighbors `w` and `y`. The direct link costs are $c(x, w) = 3$, $c(x, y) = 8$, and $c(w, y) = 2$ (all link costs are positive and symmetric). Node `x` has received the latest distance-vector advertisements from `w` and `y`, which report their shortest path costs to a remote destination `u` as $D_w(u) = 4$ and $D_y(u) = 5$ (as well as $D_w(y) = 2$ and $D_y(w) = 2$).
   - **(a)** Using the Bellman-Ford equation, compute `x`'s minimum-cost distances $D_x(w)$, $D_x(y)$, and $D_x(u)$, along with `x`'s next-hop neighbor for each of `{w, y, u}`. *(Be careful not to check only direct links!)*
   - **(b)** Propose **one** specific positive new value for link cost $c(x, w)$ such that `x` **must** notify its neighbors of a changed shortest distance to `u`, and **one** specific positive new value for link cost $c(x, y)$ such that `x`'s shortest distance $D_x(u)$ **does not change**. Show your recalculation in both cases.
2. **(3 pts) Ethernet Switch Self-Learning & CSMA/CD Backoff:**
   - **(a) Switch Table Trace (2 pts):** An Ethernet switch initially has an **empty** switch table. Port 1 connects to a small legacy shared hub segment containing hosts `A` and `E`; Port 2 connects directly to host `B`; Port 3 connects directly to host `C`; Port 4 connects directly to host `D` (all in the same VLAN). Suppose the following 4 frames arrive sequentially at the switch:
     1. Frame 1: `A` $\rightarrow$ `C` (arrives on Port 1)
     2. Frame 2: `C` $\rightarrow$ `A` (arrives on Port 3)
     3. Frame 3: `E` $\rightarrow$ `B` (arrives on Port 1)
     4. Frame 4: `A` $\rightarrow$ `E` (arrives on Port 1)  
     For **each** of the 4 frames, present in a table: (i) what `(MAC -> Port)` entry the switch learns/refreshes, and (ii) which output port(s) the switch sends the frame to (or whether it **floods** or **filters/drops** the frame, explaining Frame 4 carefully).
   - **(b) CSMA/CD Minimum Frame & Backoff (1 pt):** On a $10\text{ Mbps}$ shared half-duplex Ethernet segment whose maximum one-way signal propagation delay is $\tau = 25.6\ \mu\text{s}$, verify the minimum frame size $L_{\min}$ (in bits and bytes) required for collision detection. If an adapter experiences its **3rd consecutive collision** on the same frame, from what integer set does binary exponential backoff pick $K$, and what is the maximum backoff wait time in $\mu\text{s}$?
