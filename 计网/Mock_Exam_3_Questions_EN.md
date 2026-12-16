# Computer Networks — Final Examination (Mock Exam 3)

**Time Allowed:** 120 Minutes  
**Total Score:** 100 Points  
**Instructions:**
1. This examination paper consists of **five parts**: Terminology Explanation (10 pts), Multiple-Choice Questions (30 pts), True or False Questions (10 pts), Short-Answer Questions (20 pts), and Application & Calculation Problems (30 pts).
2. Unless otherwise stated, network transmission rates follow standard networking decimal prefixes ($1\text{ kbps} = 10^3\text{ bit/s}$, $1\text{ Mbps} = 10^6\text{ bit/s}$, $1\text{ Gbps} = 10^9\text{ bit/s}$), and $1\text{ Byte (B)} = 8\text{ bits}$.
3. Show all necessary formulas, intermediate steps, and units in Part V.

---

## Part I. Terminology Explanation (10 Points; 5 items × 2 points each)

Briefly define each of the following networking terms, including its core mechanism/function and key distinguishing feature:

1. **Encapsulation (across the Five-Layer Internet Protocol Stack)**
2. **Recursive Query vs. Iterative Query (in DNS)**
3. **MSS (Maximum Segment Size) vs. MTU (Maximum Transmission Unit)**
4. **Autonomous System (AS) & Hot-Potato Routing**
5. **Hidden Terminal Problem & CSMA/CA**

---

## Part II. Multiple-Choice Questions (30 Points; 20 questions × 1.5 points each)

*Choose the **ONE** best answer for each question.*

**1.** At a packet switch output buffer of finite capacity, let $a$ be the average packet arrival rate (packets/s), $L$ be the packet length (bits), and $R$ be the outgoing link transmission rate (bits/s). When the traffic intensity $\rho = La/R$ exceeds $1$ ($\rho > 1$) over a sustained period, what happens?  
A. Average queuing delay drops to zero because the link operates in cut-through mode.  
B. The output queue builds up until the finite buffer fills, causing arriving packets to be dropped (lost).  
C. Propagation speed $s$ automatically increases to absorb the excess arrival rate.  
D. Only nodal processing delay increases while queuing delay remains constant.  

**2.** An IPv4 datagram travels from source Host A to destination Host B through **4 intermediate IP routers** (with no switches or hubs in between). How many **data-link-layer links (hops)** does the datagram traverse, and how many distinct link-layer frames carry this datagram along its end-to-end journey (assuming no IP fragmentation)?  
A. $3$ links; $3$ link-layer frames  
B. $4$ links; $1$ unchanged link-layer frame end-to-end  
C. $5$ links; $5$ distinct link-layer frames (re-encapsulated at every router hop)  
D. $5$ links; $1$ unchanged link-layer frame end-to-end  

**3.** In network security terminology, what key property distinguishes a **worm** from a **virus**, and what is a **botnet**?  
A. A worm self-replicates and infects vulnerable hosts without requiring explicit user interaction, whereas a virus typically requires user interaction; a botnet is a network of compromised hosts controlled remotely (often used for DDoS or spam).  
B. A virus only affects Layer-2 switches, whereas a worm only affects optical fibers; a botnet is an OSPF backbone area.  
C. A worm is a passive packet sniffer like Wireshark, whereas a virus is an active firewall.  
D. Viruses and worms are identical names for BGP route aggregation.  

**4.** In HTTP responses, what are the meanings of status codes **`301 Moved Permanently`** and **`400 Bad Request`**?  
A. `301`: cached copy is up-to-date; `400`: requested document does not exist on the server  
B. `301`: requested object has permanently moved to a new URL given in the `Location:` header; `400`: generic error indicating the request could not be understood by the server  
C. `301`: HTTP version not supported; `400`: server successfully created a new resource  
D. `301`: authentication succeeded; `400`: TCP connection closed cleanly  

**5.** Which statement accurately contrasts the mail access protocols **POP3** (TCP port 110) and **IMAP** (TCP port 143)?  
A. POP3 pushes mail between two mail servers, whereas IMAP pushes mail from user agent to sender's mail server.  
B. IMAP maintains server-side folder hierarchies and message state across user sessions (and permits fetching partial message components such as headers only), whereas POP3 does not maintain server-side folder state across sessions.  
C. POP3 runs over UDP port 110, whereas IMAP runs directly over IP protocol 143.  
D. IMAP forces all messages to be deleted from the server immediately upon login.  

**6.** Which statement accurately describes **FTP**'s control and data connections?  
A. Both control commands and file contents are multiplexed over a single persistent UDP port 21 connection.  
B. Control commands run over a persistent TCP port 21 connection, while each file or directory transfer uses a separate non-persistent TCP data connection (server port 20 in active mode, or a negotiated server port in passive mode).  
C. Control commands use non-persistent HTTP GET requests on port 80, while data uses TCP port 21.  
D. FTP is completely stateless and closes TCP port 21 after every single ASCII command.  

**7.** In a **BitTorrent** swarm (torrent), what are the respective purposes of the **rarest-first** strategy and the **tit-for-tat** strategy?  
A. Rarest-first selects *which chunks* to request first (maximizing chunk availability across peers), while tit-for-tat selects *which neighbors* to upload chunks to (rewarding the top 4 peers currently uploading to it at the highest rate).  
B. Rarest-first selects the closest DNS root server, while tit-for-tat encrypts the tracker's database.  
C. Rarest-first forces the tracker to upload the entire file, while tit-for-tat throttles TCP `rwnd` to zero.  
D. Both strategies apply only to client-server FTP downloads.  

**8.** When a concurrent TCP Web server listening on port `80` accepts a new incoming TCP connection from a client (`198.51.100.7:54321`), what happens to the server's sockets and port numbers?  
A. The server closes its welcoming socket permanently so no other clients can connect to port `80`.  
B. The server creates a new dedicated connection socket whose local port on the server is still `80`; incoming segments are demultiplexed using the full 4-tuple `(src IP, src port, dst IP, dst port)`.  
C. TCP forces every newly accepted connection socket on the server to switch its local port away from `80` to a random UDP port.  
D. All connected TCP clients share one single connection socket identified only by destination port `80`.  

**9.** In the `rdt` protocol progression, what flaw in **`rdt2.0`** required adding a $1\text{-bit}$ sequence number (`0/1`) in **`rdt2.1`**, and how does **`rdt2.2`** become NAK-free?  
A. `rdt2.0` could not detect data bit errors; `rdt2.2` uses countdown timers instead of ACKs.  
B. `rdt2.0` failed when an `ACK` or `NAK` itself suffered bit errors (causing ambiguity between new data and retransmission); `rdt2.2` eliminates `NAK` by having the receiver send a duplicate `ACK` carrying the sequence number of the last correctly received in-order packet.  
C. `rdt2.0` lacked congestion control; `rdt2.2` uses 32-bit byte sequence numbers and `rwnd`.  
D. `rdt2.1` removed all checksums, and `rdt2.2` switched from stop-and-wait to Selective Repeat.  

**10.** Over a standard Ethernet link with `MTU = 1,500 bytes`, assuming standard IPv4 (`20-byte` header, no options) and standard TCP (`20-byte` header, no options), what is the resulting TCP **Maximum Segment Size (`MSS`)**?  
A. $1,500\text{ bytes}$  
B. $1,480\text{ bytes}$  
C. $1,460\text{ bytes}$  
D. $1,446\text{ bytes}$  

**11.** Suppose a TCP receiver's buffer becomes completely full and it sends an acknowledgment advertising **`rwnd = 0`** to the TCP sender. How does the TCP sender avoid permanent deadlock if the receiver later frees buffer space but its non-zero `rwnd` update segment is lost?  
A. The sender immediately resets the connection with an `RST` segment.  
B. The sender periodically transmits small **$1\text{-byte}$ zero-window probe segments** to elicit a fresh `ACK` containing the current `rwnd`.  
C. The sender ignores `rwnd = 0` and continues transmitting at full `cwnd` rate.  
D. Intermediate routers broadcast an `ARP` request to reopen the window.  

**12.** How does **Explicit Congestion Notification (ECN)** differ from classical TCP loss-based congestion control?  
A. Classical TCP infers congestion end-to-end only from packet loss (timeouts or duplicate ACKs), whereas ECN allows congested routers to mark bits in the IP header that the receiver echoes back to the sender in the TCP header before packets are dropped.  
B. ECN requires every router to maintain per-TCP-connection sequence numbers and retransmit lost segments locally.  
C. ECN disables `cwnd` completely and reserves fixed TDM time slots on routers.  
D. Classical TCP is network-assisted, whereas ECN is purely application-layer over UDP.  

**13.** Among the three internal router switching fabric architectures — (1) switching via memory, (2) switching via a shared bus, and (3) switching via an interconnection network (crossbar) — which architecture allows **multiple packets from different input ports to be forwarded simultaneously in parallel** to different output ports?  
A. Switching via memory only  
B. Switching via a shared bus only  
C. Switching via an interconnection network (crossbar)  
D. None of them; a router can never switch more than one packet at a time  

**14.** In an IPv4 datagram header, which decimal values in the 8-bit **Protocol** field indicate that the network-layer payload is **ICMP**, **TCP**, and **UDP**, respectively?  
A. ICMP = `1`, TCP = `6`, UDP = `17`  
B. ICMP = `80`, TCP = `21`, UDP = `53`  
C. ICMP = `6`, TCP = `17`, UDP = `89`  
D. ICMP = `0x0800`, TCP = `0x0806`, UDP = `0x86DD`  

**15.** During the migration from IPv4 to IPv6, how does **IPv6 tunneling** transport an IPv6 datagram between two dual-stack routers across an intervening network of legacy IPv4-only routers?  
A. The entry dual-stack router strips off the IPv6 header and permanently converts the 128-bit addresses into 32-bit addresses by truncating the last 96 bits.  
B. The entry dual-stack router encapsulates the entire IPv6 datagram (header + payload) as the **data payload inside an IPv4 datagram** addressed to the exit dual-stack router, which decapsulates it.  
C. Legacy IPv4 routers natively parse 40-byte IPv6 headers without modification.  
D. Tunneling uses ARP broadcasts to carry IPv6 packets across the entire public Internet.  

**16.** In **RIP (Routing Information Protocol)**, what metric is used for path cost, what value denotes **infinity (unreachable)**, and what is the default periodic update interval?  
A. Bandwidth metric; infinity = `65535`; updates every `5 seconds` over TCP 179  
B. Hop count metric (max valid path = `15` hops); infinity = `16`; updates every `30 seconds` over UDP 520  
C. Propagation delay metric; infinity = `255`; updates every `180 seconds` over IP 89  
D. Monetary policy metric; infinity = `100`; updates only once at boot time  

**17.** Which statement accurately describes **OSPF hierarchical routing** and the **SDN control plane**?  
A. OSPF divides a large AS into areas connected through a **backbone area (Area 0)** via area border routers; SDN separates switch data planes from a **logically centralized controller** that computes and installs flow tables via a southbound interface (e.g., OpenFlow).  
B. OSPF forbids multiple equal-cost paths; SDN requires every switch to run BGP and RIP locally without any controller.  
C. OSPF is an inter-AS protocol replacing BGP; SDN only works on coaxial half-duplex hubs.  
D. Both OSPF and SDN forward frames solely by 48-bit MAC self-learning without IP prefixes.  

**18.** What delivery service model does **IEEE 802.3 Ethernet** provide to the network layer, and what `EtherType` values identify **IPv4** and **ARP** payloads in an Ethernet frame?  
A. Connection-oriented reliable service with per-frame link-layer ACKs; `0x0006` = IPv4, `0x0011` = ARP  
B. Connectionless, unreliable service (frames failing the 4-byte CRC check are discarded without link-layer ACK or NAK); `0x0800` = IPv4, `0x0806` = ARP  
C. Connectionless reliable service using Selective Repeat; `0x0080` = IPv4, `0x0053` = ARP  
D. Circuit-switched guaranteed-bandwidth service; `0xFFFF` = IPv4, `0x0000` = ARP  

**19.** The channel efficiency of shared half-duplex CSMA/CD Ethernet is approximated by $\text{Efficiency} = \dfrac{1}{1 + 5\, t_{\text{prop}} / t_{\text{trans}}}$. Under which change does CSMA/CD channel efficiency **increase** toward $100\%$?  
A. Increasing cable length so $t_{\text{prop}}$ becomes much larger than $t_{\text{trans}}$  
B. Decreasing $t_{\text{prop}} / t_{\text{trans}}$ (e.g., shorter maximum propagation delay $t_{\text{prop}}$ relative to frame transmission time $t_{\text{trans}}$)  
C. Shrinking frame size toward $1\text{ bit}$ while increasing link distance to $10,000\text{ km}$  
D. Disabling carrier sensing before transmission  

**20.** Suppose $6$ hosts are connected either to a $6\text{-port}$ legacy physical-layer **hub** or to a $6\text{-port}$ Layer-2 **Ethernet switch** (all ports in one single default VLAN). How many **collision domains** and **broadcast domains** exist in each case?  
A. Hub: $6$ collision domains, $6$ broadcast domains; Switch: $1$ collision domain, $1$ broadcast domain  
B. Hub: $1$ collision domain, $1$ broadcast domain; Switch: $6$ isolated per-port collision domains, $1$ broadcast domain  
C. Hub: $1$ collision domain, $6$ broadcast domains; Switch: $6$ collision domains, $6$ broadcast domains  
D. Both hub and switch create $6$ broadcast domains without VLANs or routers  

---

## Part III. True or False Questions (10 Points; 10 statements × 1 point each)

*Mark each statement as **True (T)** or **False (F)**.*

1. **[ ]** The first bit and the last bit of a $1,500\text{-byte}$ packet transmitted continuously over a link of rate $R$ arrive at the receiving end at the exact same instant.
2. **[ ]** A protocol specifies horizontal rules (format, order, and actions) between peer entities at the same layer on different machines, whereas a service describes the vertical capabilities a layer provides to the layer directly above it.
3. **[ ]** In TCP, standard cumulative acknowledgments can jump past a still-missing byte gap to acknowledge higher-numbered out-of-order segments already sitting in the receiver's buffer.
4. **[ ]** During TCP Slow Start, although the phase is named "slow", the congestion window `cwnd` actually grows **exponentially** (doubling roughly every RTT) rather than linearly.
5. **[ ]** When an IPv4 router forwards a normal unicast datagram (without NAT or fragmentation), every single bit of the $20\text{-byte}$ IPv4 header remains completely unchanged from source to destination.
6. **[ ]** BGP always selects the inter-AS route with the smallest total number of physical router hops across the entire global Internet.
7. **[ ]** When Host A sends an ARP query on a local Ethernet subnet, the ARP query is sent inside a **broadcast** Ethernet frame (`FF-FF-FF-FF-FF-FF`), whereas the target host's normal ARP reply is sent inside a **unicast** Ethernet frame.
8. **[ ]** When an unknown unicast Ethernet frame arrives at a Layer-2 switch configured with multiple VLANs, the switch floods the frame out all ports belonging to **every** VLAN on the switch, as well as across routers.
9. **[ ]** A "wireless network" necessarily implies that the communicating hosts are physically moving ("mobile") while connected.
10. **[ ]** Enabling `RTS/CTS` and CSMA/CA in an IEEE 802.11 wireless LAN guarantees with $100\%$ certainty that zero frame collisions (even among `RTS` frames) can ever occur on the wireless channel.

---

## Part IV. Short-Answer Questions (20 Points; 5 questions × 4 points each)

**1. (4 pts) Protocol Layering, Encapsulation & Reference Models:**  
List the **five layers** of the Internet protocol stack from top to bottom, stating the primary function and Protocol Data Unit (PDU) name at each layer. What are the main engineering benefits and potential drawbacks of organizing network functionality into layers?

**2. (4 pts) Electronic Mail Architecture & Protocols:**  
Trace the complete path of an email sent from Alice's user agent to Bob's user agent, explaining the exact roles of **SMTP**, **POP3**, **IMAP**, **HTTP** (in Webmail), and **MIME**. Why can Bob's user agent **not** use standard SMTP alone to pull messages on demand from Bob's mail server?

**3. (4 pts) TCP Congestion Control (AIMD) & Fairness Limitations:**  
Explain why TCP's **AIMD (Additive-Increase, Multiplicative-Decrease)** algorithm converges toward equal bandwidth sharing between two competing TCP flows with identical RTTs and MSS on a shared bottleneck. Then explain **three** real-world situations where TCP's congestion control does **not** achieve equal per-application or per-flow fairness (e.g., differing RTTs, parallel TCP connections, and unresponsive UDP traffic).

**4. (4 pts) Hierarchical Routing — Intra-AS (IGP) vs. Inter-AS (eBGP / iBGP) & Hot-Potato Routing:**  
Why does the Internet use different routing protocols *within* an AS (IGPs like OSPF/RIP) versus *between* ASes (BGP)? Explain how **eBGP**, **iBGP**, and **IGP (OSPF/RIP)** work together so an internal router inside `AS1` can construct its forwarding-table entry for an external prefix `x`, and define **hot-potato routing**.

**5. (4 pts) "A Day in the Life of a Web Page Request" (Full-Stack Synthesis):**  
A student plugs a newly booted laptop (with no IP configuration, an empty ARP cache, and an empty browser/DNS cache) into a campus Ethernet switch and types `http://www.example.org/index.html` into a browser. Walk through the chronological sequence of protocols invoked (**DHCP $\rightarrow$ ARP $\rightarrow$ DNS $\rightarrow$ TCP $\rightarrow$ HTTP**), stating the purpose and transport/link mechanism of each step until the Web page is rendered.

---

## Part V. Application & Calculation Problems (30 Points; 5 problems × 6 points each)

### Problem 1 (6 pts) — First/Last Bit Propagation & Geostationary Satellite Upload (Ch 1 & Ch 2)

1. **(3 pts) First/Last Bit Position & Equal-Delay Distance:** Host A and Host B are connected by a single direct link of length $m$, transmission rate $R = 100\text{ kbps}$, and propagation speed $s = 2.5 \times 10^8\text{ m/s}$. At $t = 0$, Host A begins transmitting a packet of length $L = 400\text{ bits}$.
   - **(a)** Write the algebraic formulas for $d_{\text{prop}}$ and $d_{\text{trans}}$, and compute $d_{\text{trans}}$ (in $\text{ms}$).
   - **(b)** Find the exact link distance $m^*$ (in $\text{km}$) at which $d_{\text{prop}} = d_{\text{trans}}$.
   - **(c)** Suppose the actual link distance is $m = 1,500\text{ km}$. At instant $t = d_{\text{trans}}$ (the exact moment the last bit leaves Host A), where is the **last bit** of the packet, and at what distance (in $\text{km}$) from Host A is the **first bit** of the packet?
2. **(3 pts) GEO Satellite Multi-Hop Transfer:** Remote host `H` connects via a $100\text{ Mbps}$ local Ethernet link (negligible distance) to ground router `R1`. Router `R1` transmits up to a geostationary (GEO) satellite at altitude $h = 36,000\text{ km}$ and down to headquarters router `R2` over a $100\text{ Mbps}$ satellite link (radio propagation speed $s = 300,000\text{ km/s}$; the satellite is a physical-layer transponder rather than a store-and-forward router, so the `R1` $\rightarrow$ satellite $\rightarrow$ `R2` path is **one** link of total propagation distance $2h = 72,000\text{ km}$). Router `R2` connects via a $100\text{ Mbps}$ LAN (negligible distance) to server `S`. Assume `R1` and `R2` are store-and-forward routers with $0\text{ ms}$ processing/queuing delays, and `H` sends a single $5,000\text{-byte}$ packet to `S`.
   - Calculate: (i) the one-way propagation delay on the satellite link (`R1` to `R2`), (ii) the transmission delay of the $5,000\text{-byte}$ packet on one $100\text{ Mbps}$ link, (iii) the delay across the satellite link alone (from `R1` starting transmission until `R2` receives the last bit), and (iv) the complete end-to-end delay from `H` starting transmission until `S` receives the last bit.

---

### Problem 2 (6 pts) — Client-Server vs. P2P File Distribution & Email Delay (Ch 2)

1. **(4 pts) Client-Server vs. P2P File Distribution:** A server distributes a file of size $F = 200\text{ Mbits}$ to $N$ peers. The server's upload rate is $u_s = 20\text{ Mbps}$. Every peer $i \in \{1, \dots, N\}$ has download capacity $d_i = d_{\min} = 10\text{ Mbps}$ and upload capacity $u_i = 2\text{ Mbps}$.
   - **(a)** Write the general lower-bound formulas for the minimum distribution time in **Client-Server** mode ($D_{\text{CS}}$) and **P2P** mode ($D_{\text{P2P}}$), briefly stating the physical meaning of each term inside $\max\{\dots\}$.
   - **(b)** Calculate the exact numerical values (in seconds) of $D_{\text{CS}}$ and $D_{\text{P2P}}$ for **$N = 10$ peers** and for **$N = 90$ peers**.
   - **(c)** Determine the asymptotic behavior of $D_{\text{CS}}(N)$ and $\lim_{N \to \infty} D_{\text{P2P}}(N)$ as $N \to \infty$, and explain how this demonstrates P2P **self-scalability**.
2. **(2 pts) Email Delivery & POP3 Retrieval Estimation:** Alice's mail server transmits a $5\text{ MB}$ email ($40\text{ Mbits}$, using $1\text{ MB} = 10^6\text{ bytes}$) to Bob's mail server over a $20\text{ Mbps}$ path with a single $100\text{ ms}$ server processing delay (ignoring SMTP command RTTs and propagation delay). Afterward, Bob fetches the $40\text{-Mbit}$ email from Bob's mail server using POP3 over a $10\text{ Mbps}$ access link with $RTT = 50\text{ ms}$ (assuming TCP connection and POP3 login are already completed, so retrieval consists of one `RETR` request-response RTT plus message transmission, with $0\text{ ms}$ extra processing). Compute: (i) the server-to-server transfer time, and (ii) Bob's POP3 retrieval time.

---

### Problem 3 (6 pts) — Internet Checksum, TCP RTT Estimation & Steady-State Throughput (Ch 3)

1. **(2 pts) 8-bit 1's-Complement Checksum (Instructional Word Width):** Using $8\text{-bit}$ words (note: real UDP/TCP uses $16\text{-bit}$ words), compute the $8\text{-bit}$ 1's-complement checksum for the following three $8\text{-bit}$ bytes:
   $$B_1 = \texttt{01010101}, \qquad B_2 = \texttt{01110000}, \qquad B_3 = \texttt{01001100}.$$
   Show the binary addition, end-around carry wrap, and final 1's-complement inversion. Also explain how the receiver verifies the checksum, and give one concrete example of a 2-bit error in $B_1, B_2$ that this checksum **cannot** detect.
2. **(2 pts) TCP RTT Estimation & Timeout:** Just prior to a new measurement, a TCP sender has `EstimatedRTT = 100 ms` and `DevRTT = 12 ms`. A non-retransmitted data segment is acknowledged, yielding `SampleRTT = 140 ms`. Using standard weights $\alpha = 0.125$ and $\beta = 0.25$ (compute the updated `EstimatedRTT` **first**, and then use that newly updated `EstimatedRTT` to compute the updated `DevRTT`):
   - Calculate the new `EstimatedRTT`, the new `DevRTT`, and the resulting `TimeoutInterval` (in $\text{ms}$).
   - If the very next segment times out before an ACK arrives, what value is `TimeoutInterval` immediately set to?
3. **(2 pts) TCP Steady-State Throughput & Header Overhead:**
   - **(a)** A single long-lived TCP Reno flow traverses a $12\text{ Mbps}$ bottleneck link (with negligible buffering) whose round-trip propagation time is $RTT = 100\text{ ms}$ and segment payload size is `MSS = 1,500 bytes`. Ignoring header overhead in the sawtooth model, find: (i) the maximum window size $W$ (in segments) before packet loss occurs, (ii) the average steady-state TCP throughput (in $\text{Mbps}$), and (iii) the time (in seconds) required for `cwnd` to climb linearly from $W/2$ back to $W$.
   - **(b)** Suppose a host transfers a $536,000\text{-byte}$ file back-to-back over a $10\text{ Mbps}$ link using `MSS = 536 bytes`, where every segment adds $66\text{ bytes}$ of combined transport, network, and link-layer headers. Ignoring handshake and flow/congestion pauses, how many segments are sent and how long (in seconds) does it take to transmit all resulting bits onto the link?

---

### Problem 4 (6 pts) — Tight-Budget CIDR Allocation ("Prefix Minus Sub-Prefix") & Router Forwarding Table (Ch 4)

An organization receives the **`/23`** IPv4 address block **`214.97.254.0/23`** (`512` total addresses: `214.97.254.0` through `214.97.255.255`). Its network consists of three routers (`R1, R2, R3`) interconnected in a triangle by three point-to-point WAN links (`D, E, F`), with each router serving one attached broadcast LAN (`A, B, C`):
- **LAN A** (attached to `R1`): requires at least **250** assignable interfaces;
- **LAN B** (attached to `R2`): requires at least **120** assignable interfaces;
- **LAN C** (attached to `R3`): requires at least **120** assignable interfaces;
- **Link D** (`R1 — R2`), **Link E** (`R2 — R3`), and **Link F** (`R1 — R3`): point-to-point links, each requiring **2** router interface addresses (using `/30` blocks).

1. **(3 pts) Budget Analysis & Prefix-Subtraction Allocation:**
   - First explain mathematically why six strictly disjoint single-prefix CIDR blocks **cannot** fit within a single `/23` block.
   - Next, using the textbook **"aggregate prefix minus specific `/30` sub-prefix"** scheme (supported by longest prefix matching), design a valid address assignment for `A, B, C, D, E, F` inside `214.97.254.0/23`, and verify that LANs `A, B, C` still retain $\ge 250$, $\ge 120$, and $\ge 120$ usable host/router interface addresses, respectively.
2. **(3 pts) Forwarding Table & Longest-Prefix Verification at `R1`:**
   - Using your address allocation from part 1, write a complete **6-entry forwarding table for Router `R1`** (Destination CIDR Prefix $\rightarrow$ Outgoing Link / Next-Hop Router).
   - Trace which forwarding-table entry `R1` selects under **longest prefix matching** for: (i) a packet destined for one of the router interfaces on remote point-to-point **Link E**, and (ii) a packet destined for a regular host `.10` inside **LAN B**. Explain why `R1` must include the `/30` entry for Link E even though Link E's addresses fall numerically inside LAN B's `/25` range.

---

### Problem 5 (6 pts) — BGP Route Selection, Wireless CDMA & Cross-Layer Hop-by-Hop Addressing (Ch 5 & Ch 6)

1. **(2 pts) Inter-AS / Intra-AS Routing & Hot-Potato Selection:** Prefix `x` originates in `AS4`.
   - `AS4` connects to `AS3` (`4c — 3c`) and also directly to `AS2` (`4b — 2c`).
   - `AS3` connects to `AS1` (`3a — 1c`), and `AS2` connects to `AS1` (`2a — 1b`).
   - Inside `AS1` (which runs **OSPF** as its IGP), internal router `1d` reaches border gateway `1c` via outgoing interface **`I_1`** with intra-AS OSPF cost **$12$**, and reaches border gateway `1b` via outgoing interface **`I_2`** with intra-AS OSPF cost **$5$**.
   - **(a)** From which routing protocol (`eBGP`, `iBGP`, or `OSPF`) does gateway `1c` learn prefix `x`, and from which protocol does internal router `1d` learn external prefix `x`?
   - **(b)** Assuming identical Local Preference on all routes, which outgoing interface (`I_1` or `I_2`) does `1d` select for packets destined to `x`, and which BGP rule decides this?
   - **(c)** Suppose the direct `AS2 — AS4` link is replaced by transit through `AS5` (so the route via `AS2` now has `AS-PATH = AS2 AS5 AS4`, while the route via `AS3` still has `AS-PATH = AS3 AS4`, with Local Preference still equal). Which outgoing interface (`I_1` or `I_2`) does `1d` select now, and why does hot-potato routing no longer choose `I_2`?
2. **(2 pts) Wireless CDMA Encoding & Inner-Product Decoding:** Two wireless senders `A` and `B` transmit simultaneously in the same frequency band using $4\text{-chip}$ bipolar sequences:
   $$c_A = (+1, -1, +1, -1), \qquad c_B = (+1, +1, -1, -1).$$
   Map data bit `1` to $+1$ and data bit `0` to $-1$.
   - Verify that $c_A$ and $c_B$ are orthogonal ($c_A \cdot c_B = 0$).
   - During one bit period, Sender `A` transmits data bit **`1`** ($d_A = +1$) and Sender `B` transmits data bit **`0`** ($d_B = -1$). Compute the combined additive 4-chip signal vector $Z = d_A c_A + d_B c_B$ on the wireless channel, and show step-by-step how a receiver recovers both `A`'s bit and `B`'s bit via normalized inner products $\frac{1}{4}(Z \cdot c_A)$ and $\frac{1}{4}(Z \cdot c_B)$.
3. **(2 pts) Cross-Layer Frame & Datagram Addressing Across Switch and Router:**  
   Client `A` (`192.168.10.5/24`, MAC `MA`) connects to Layer-2 Ethernet Switch `SW`, which connects to Router `R`'s left interface (`192.168.10.1/24`, MAC `MR1`). Router `R`'s right interface (`10.20.30.1/24`, MAC `MR2`) connects directly to Web Server `S` (`10.20.30.80/24`, MAC `MS`). Assume **no NAT** is enabled on `R`, and all ARP and switch tables are already populated.  
   Client `A` transmits an IPv4 datagram (initial `TTL = 64`) carrying a TCP segment to Server `S`. Fill in a 3-row table showing **`(Source MAC, Destination MAC, Source IP, Destination IP, IPv4 TTL)`** as the frame traverses:
   - **(i)** Link 1: `A` $\rightarrow$ `SW`
   - **(ii)** Link 2: `SW` $\rightarrow$ `R`
   - **(iii)** Link 3: `R` $\rightarrow$ `S`
