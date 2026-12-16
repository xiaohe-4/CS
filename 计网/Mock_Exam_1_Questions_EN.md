# Computer Networks — Final Examination (Mock Exam 1)

**Time Allowed:** 120 Minutes  
**Total Score:** 100 Points  
**Instructions:**
1. This examination paper consists of **five parts**: Terminology Explanation (10 pts), Multiple-Choice Questions (30 pts), True or False Questions (10 pts), Short-Answer Questions (20 pts), and Application & Calculation Problems (30 pts).
2. Unless otherwise stated, network transmission rates follow standard networking decimal prefixes ($1\text{ kbps} = 10^3\text{ bit/s}$, $1\text{ Mbps} = 10^6\text{ bit/s}$, $1\text{ Gbps} = 10^9\text{ bit/s}$), and $1\text{ Byte (B)} = 8\text{ bits}$.
3. Show all necessary formulas, intermediate steps, and units in Part V.

---

## Part I. Terminology Explanation (10 Points; 5 items × 2 points each)

Briefly define each of the following networking terms, including its core mechanism/function and key distinguishing feature:

1. **Statistical Multiplexing**
2. **Out-of-Band Control (in FTP)**
3. **Cumulative Acknowledgment (in TCP)**
4. **Longest Prefix Matching**
5. **CSMA/CD (Carrier Sense Multiple Access with Collision Detection)**

---

## Part II. Multiple-Choice Questions (30 Points; 20 questions × 1.5 points each)

*Choose the **ONE** best answer for each question.*

**1.** Which of the following residential or LAN access technologies uses a **shared broadcast physical medium** between the neighborhood junction/head-end and multiple homes, such that simultaneous heavy downloads by neighbors directly compete for downstream bandwidth?  
A. Asymmetric Digital Subscriber Line (ADSL) over dedicated twisted-pair telephone line  
B. Hybrid Fiber-Coax (HFC / Cable Internet)  
C. Point-to-point full-duplex switched Ethernet to an enterprise router  
D. Dedicated point-to-point dark fiber link  

**2.** Host A sends a $1,000\text{-byte}$ packet to Host B over a single direct link of length $d = 600\text{ km}$, transmission rate $R = 4\text{ Mbps}$, and signal propagation speed $s = 2 \times 10^8\text{ m/s}$. Ignoring processing and queuing delays, how long does it take from the instant Host A begins transmitting the first bit until the last bit arrives at Host B?  
A. $2\text{ ms}$  
B. $3\text{ ms}$  
C. $5\text{ ms}$  
D. $8\text{ ms}$  

**3.** Compared with the 7-layer ISO/OSI reference model, which two layers are **absent** as separate layers in the 5-layer Internet protocol stack (left to application developers if needed)?  
A. Data Link layer and Physical layer  
B. Transport layer and Network layer  
C. Session layer and Presentation layer  
D. Application layer and Session layer  

**4.** In HTTP/1.1, a Web cache sends a request containing an `If-Modified-Since:` header line to an origin Web server. If the cached object has **not** been modified since the specified date, which status code and body behavior will the server return?  
A. `200 OK` with the full object in the entity body  
B. `301 Moved Permanently` with an empty entity body  
C. `304 Not Modified` with an empty entity body  
D. `404 Not Found` with an error description in the entity body  

**5.** Which statement accurately contrasts **FTP** and **HTTP**?  
A. Both FTP and HTTP are stateless protocols running over UDP.  
B. FTP maintains per-session user state (such as authentication and current directory) and separates control (TCP port 21) from data transfer, whereas HTTP is stateless and sends control headers in-band.  
C. FTP always uses UDP port 20 for data transfer, whereas HTTP always uses TCP port 80.  
D. HTTP is a push protocol whereas FTP is strictly a peer-to-peer protocol.  

**6.** Which DNS Resource Record (RR) type maps a mail domain name (e.g., `example.com`) to the canonical hostname of the **mail server** handling electronic mail for that domain?  
A. `A`  
B. `NS`  
C. `CNAME`  
D. `MX`  

**7.** A Web server process listening on TCP port 80 uses persistent HTTP and is currently serving **two** distinct client hosts simultaneously: Client X has **2** active parallel TCP connections to this server, and Client Y has **1** active TCP connection to this server. Including the welcoming (listening) socket, how many TCP sockets are currently open for this Web server process on the server host?  
A. 1  
B. 2  
C. 3  
D. 4  

**8.** In BitTorrent file distribution, which mechanism is specifically designed to periodically give newly joined peers (who initially have no chunks to trade) a chance to receive chunks and discover better trading partners?  
A. Rarest-first chunk selection  
B. Optimistic unchoking (every 30 seconds)  
C. DNS round-robin load balancing  
D. Centralized file relay through the tracker  

**9.** In the evolution of reliable data transfer protocols in Chapter 3, what specific channel impairment motivated adding a **countdown timer** when upgrading from `rdt2.2` to `rdt3.0`?  
A. Bit errors occurring only in data payloads  
B. Bit errors occurring in ACK/NAK control packets  
C. Packet loss (either data packets or ACK packets may be completely lost in the channel)  
D. Out-of-order packet arrival across multi-path routes  

**10.** Suppose a sliding-window protocol uses a **$4\text{-bit}$ sequence number field** in its header. What are the maximum allowable sender window sizes for **Go-Back-N (GBN)** and **Selective Repeat (SR)** (assuming equal sender and receiver window sizes in SR) to avoid sequence-number ambiguity?  
A. GBN: $3$, SR: $2$  
B. GBN: $15$, SR: $8$  
C. GBN: $16$, SR: $8$  
D. GBN: $15$, SR: $15$  

**11.** Which of the following events in a TCP connection **does NOT consume** a sequence number in the byte-stream sequence space?  
A. Sending a `SYN` segment (with no application data) during connection setup  
B. Sending a `FIN` segment (with no application data) during connection teardown  
C. Sending a segment containing $1\text{ byte}$ of application data  
D. Sending a pure `ACK` segment carrying zero bytes of application data (with `SYN=0, FIN=0`)  

**12.** At a TCP sender, the receiver's advertised receive buffer capacity is `RcvBuffer = 12,000 bytes`, and the receiver currently has `5,000 bytes` of unread buffered data (`LastByteRcvd - LastByteRead = 5,000`). The sender's congestion window is `cwnd = 9,000 bytes`, and there are currently `2,500 bytes` of sent-but-unacknowledged data in flight. How many **additional** bytes of data can the TCP sender transmit right now?  
A. $4,500\text{ bytes}$  
B. $6,500\text{ bytes}$  
C. $7,000\text{ bytes}$  
D. $9,500\text{ bytes}$  

**13.** Why does TCP's RTT estimation algorithm (Karn's rule) **ignore** `SampleRTT` measurements from segments that have been retransmitted?  
A. Because retransmitted segments bypass routers and therefore always have zero queuing delay  
B. Because the sender cannot tell whether the arriving ACK corresponds to the original transmission or the retransmission  
C. Because retransmitted segments use UDP instead of TCP  
D. Because `DevRTT` is permanently reset to zero after every retransmission  

**14.** An arriving IPv4 datagram has header field `IHL (Header Length) = 6` and `Fragmentation Offset = 125`. What are the length of this IPv4 header and the starting byte position of this fragment's payload in the original unfragmented datagram's data payload?  
A. Header = $6\text{ bytes}$; starting payload byte = $125$  
B. Header = $20\text{ bytes}$; starting payload byte = $1,000$  
C. Header = $24\text{ bytes}$; starting payload byte = $1,000$  
D. Header = $24\text{ bytes}$; starting payload byte = $500$  

**15.** Inside a high-speed router using input queuing with a non-blocking crossbar fabric, a packet waiting at the front of Input Port 1's queue (destined for busy Output Port 3) prevents the second packet in Input Port 1's queue (destined for **idle** Output Port 2) from being switched during the current slot. What is this phenomenon called?  
A. Count-to-infinity routing loop  
B. Head-of-the-Line (HOL) blocking  
C. Tail-drop buffer starvation  
D. Hidden terminal interference  

**16.** How many **assignable host IP addresses** are available in a standard IPv4 `/26` broadcast subnet (excluding the subnet network address and directed broadcast address)?  
A. $26$  
B. $30$  
C. $62$  
D. $64$  

**17.** When a newly booted host with no IP configuration broadcasts a `DHCP Discover` message on its local Ethernet LAN, what are the IPv4 source address, IPv4 destination address, UDP source port, and UDP destination port in this packet?  
A. `0.0.0.0:68` $\rightarrow$ `255.255.255.255:67`  
B. `0.0.0.0:67` $\rightarrow$ `255.255.255.255:68`  
C. `127.0.0.1:68` $\rightarrow$ `255.255.255.255:53`  
D. `255.255.255.255:68` $\rightarrow$ `0.0.0.0:67`  

**18.** Which statement correctly identifies the underlying transport/carrier protocol and routing algorithm family of **RIP**, **OSPF**, and **BGP**?  
A. RIP: TCP 520 (Distance Vector); OSPF: UDP 89 (Link State); BGP: IP 179 (Path Vector)  
B. RIP: UDP 520 (Distance Vector); OSPF: directly over IP protocol 89 (Link State); BGP: TCP 179 (Path Vector)  
C. RIP: directly over IP (Link State); OSPF: TCP 89 (Distance Vector); BGP: UDP 179 (Link State)  
D. All three protocols run over TCP and use Dijkstra's Link-State algorithm  

**19.** For an ideal large-population random-access broadcast channel, the theoretical maximum channel efficiencies of **Pure ALOHA** and **Slotted ALOHA** are approximately:  
A. Pure ALOHA: $37\%$ ($1/e$); Slotted ALOHA: $74\%$ ($2/e$)  
B. Pure ALOHA: $18\%$ ($1/(2e)$); Slotted ALOHA: $37\%$ ($1/e$)  
C. Pure ALOHA: $50\%$; Slotted ALOHA: $100\%$  
D. Pure ALOHA: $10\%$; Slotted ALOHA: $20\%$  

**20.** Host A (`192.168.1.10/24`) sends an IPv4 datagram to a remote Web server S (`203.0.113.50/24`) via Host A's default gateway router R (`192.168.1.1/24` on the LAN side). Assuming no NAT is configured on R, what are the **destination IPv4 address** and **destination MAC address** inside the Ethernet frame transmitted by Host A onto its local LAN?  
A. Destination IP = `192.168.1.1`; Destination MAC = R's LAN interface MAC  
B. Destination IP = `203.0.113.50`; Destination MAC = S's Ethernet interface MAC  
C. Destination IP = `203.0.113.50`; Destination MAC = R's LAN interface MAC  
D. Destination IP = `203.0.113.50`; Destination MAC = `FF-FF-FF-FF-FF-FF`  

---

## Part III. True or False Questions (10 Points; 10 statements × 1 point each)

*Mark each statement as **True (T)** or **False (F)**.*

1. **[ ]** Increasing the transmission rate $R$ of a communication link directly reduces the packet's transmission delay $L/R$, and also proportionally reduces the signal's propagation delay $d/s$ on that link.
2. **[ ]** Because HTTP is a stateless application-layer protocol, an HTTP/1.1 client and server cannot keep the same underlying TCP connection open across multiple request-response pairs.
3. **[ ]** In POP3, a mail client is forced to delete every retrieved message from the mail server immediately; POP3 has no "download-and-keep" mode.
4. **[ ]** TCP treats application data as an unstructured, ordered byte stream and does **not** preserve message boundaries between consecutive application `write()` calls.
5. **[ ]** In Selective Repeat (SR), the sender can legitimately receive an ACK whose sequence number falls outside (below) the sender's current `[send_base, send_base + N - 1]` window.
6. **[ ]** In TCP Reno, detecting packet loss via **three duplicate ACKs** and detecting packet loss via a **retransmission timeout** both cause `cwnd` to be reset immediately to $1\text{ MSS}$.
7. **[ ]** Every IPv4 fragment produced from a single oversized IPv4 datagram carries its own IPv4 header, so fragmentation increases the total number of bytes transmitted over the link.
8. **[ ]** Unlike IPv4 routers, intermediate IPv6 routers do **not** fragment oversized IPv6 datagrams along the forwarding path; instead, they drop the oversized datagram and send an ICMPv6 "Packet Too Big" error message back to the source.
9. **[ ]** Poisoned reverse completely eliminates the count-to-infinity routing loop problem in Distance-Vector (DV) routing for arbitrary network topologies with three or more nodes in a cycle.
10. **[ ]** When a CRC receiver divides the received frame by the generator $G$ (using modulo-2 arithmetic) and obtains a remainder of zero, it guarantees with $100\%$ certainty that zero bit errors occurred during transmission.

---

## Part IV. Short-Answer Questions (20 Points; 5 questions × 4 points each)

**1. (4 pts) Circuit Switching vs. Packet Switching & CBR Traffic:**  
Compare circuit switching and packet switching in terms of resource reservation, bandwidth efficiency under bursty traffic, and delay predictability. Suppose a network carries *only* long-lived Constant-Bit-Rate (CBR) voice calls and the sum of all active call rates never exceeds any link's capacity: which switching paradigm is better suited, and is dynamic TCP-style congestion control needed in that scenario? Explain carefully.

**2. (4 pts) HTTP Statelessness, Cookies, and FTP Comparison:**  
Why is HTTP designed as a *stateless* protocol, and how do the four components of **Cookies** allow a Web site to maintain user session state on top of stateless HTTP? Briefly contrast HTTP's connection/state model with **FTP**.

**3. (4 pts) Reliable Data Transfer Mechanisms & SR Window Constraint:**  
State the specific role played by each of the four core mechanisms in reliable data transfer: (i) *checksum*, (ii) *sequence number*, (iii) *acknowledgment (ACK)*, and (iv) *timer*. Then explain why an equal-window **Selective Repeat (SR)** protocol with sequence number space size $K$ must satisfy window size $W \le \lfloor K/2 \rfloor$.

**4. (4 pts) Link-State (LS) vs. Distance-Vector (DV) Routing:**  
Compare Link-State (LS) and Distance-Vector (DV) routing algorithms with respect to topological knowledge, message complexity, and convergence behavior ("good news travels fast, bad news travels slowly"). Why does the **count-to-infinity** problem arise in DV?

**5. (4 pts) Layer-2 Ethernet Switch vs. Layer-3 IP Router:**  
Compare a standard Layer-2 Ethernet switch and a Layer-3 IP router in terms of: (i) protocol stack layers processed, (ii) how forwarding tables are built, (iii) handling of Layer-2 broadcast frames / broadcast domains, and (iv) whether source/destination MAC addresses change when forwarding a packet.

---

## Part V. Application & Calculation Problems (30 Points; 5 problems × 6 points each)

### Problem 1 (6 pts) — Multi-Hop Delay, Bandwidth-Delay Product & Message Segmentation (Ch 1)

Host A is connected to Host B through **two** intermediate store-and-forward packet switches (`Host A — R1 — R2 — Host B`, forming **3** communication links). Every link operates at transmission rate $R = 5\text{ Mbps}$ with signal propagation speed $s = 2.5 \times 10^8\text{ m/s}$. The lengths of the three links are $d_1 = 2,500\text{ km}$, $d_2 = 5,000\text{ km}$, and $d_3 = 1,000\text{ km}$. Each intermediate switch (`R1` and `R2`) incurs a nodal processing delay of $d_{\text{proc}} = 1\text{ ms}$, and queuing delay is negligible ($0\text{ ms}$).

1. **(2 pts)** Suppose Host A sends a single packet of size $L = 1,250\text{ bytes}$ to Host B. Calculate the total end-to-end delay from the time Host A starts transmitting the first bit until Host B receives the last bit.
2. **(2 pts)** Consider Link 2 ($d_2 = 5,000\text{ km}$, $R = 5\text{ Mbps}$, $s = 2.5 \times 10^8\text{ m/s}$) by itself. Compute: (i) the **bandwidth-delay product** ($R \cdot d_{\text{prop},2}$) of Link 2, and (ii) the physical spatial length (in meters) of a single bit traveling on Link 2.
3. **(2 pts)** Now ignore propagation, processing, and queuing delays to isolate the store-and-forward pipelining effect. Suppose Host A transfers a $4,000,000\text{-bit}$ ($4\text{ Mbit}$) file to Host B across the 3 links ($R = 5\text{ Mbps}$ each):
   - How long does the transfer take if the file is sent as **one single unsegmented message**?
   - How long does the transfer take if the file is segmented into **$P = 400$ packets** of $10,000\text{ bits}$ each (ignoring header overhead)? How much time is saved?

---

### Problem 2 (6 pts) — DNS Resolution & HTTP Connection Modes (Ch 2)

A client browser requests the Web page `http://www.netlab.edu/index.html`. The base HTML file references **8 very small image objects** stored on the same Web server `www.netlab.edu`. Assume:
- The transmission times of the base HTML file, the 8 objects, and all control/DNS messages are negligible ($0\text{ ms}$).
- The client's Local DNS server resides on the same high-speed LAN (client-to-Local-DNS RTT $\approx 0\text{ ms}$).
- The RTT between the client's LAN and **any** external server on the Internet (Root DNS server, `.edu` TLD DNS server, `netlab.edu` Authoritative DNS server, and the Web server `www.netlab.edu`) is $RTT_0 = 20\text{ ms}$.
- No TCP connection to `www.netlab.edu` exists initially, and the client only discovers the URLs of the 8 referenced objects after receiving the base HTML file.

1. **(2 pts)** Calculate the time spent on **DNS resolution** in:  
   (i) the **best case** (the IP address of `www.netlab.edu` is already cached at the Local DNS server), and  
   (ii) the **worst case** within the standard 3-tier hierarchy (uncached everywhere; Local DNS performs iterative queries to Root $\rightarrow$ `.edu` TLD $\rightarrow$ `netlab.edu` Authoritative DNS, with no CNAMEs or packet loss).
2. **(4 pts)** Assuming the **uncached DNS** scenario from part 1(ii), compute the **total elapsed time** (in $\text{ms}$, including DNS resolution) until the browser receives all 8 referenced objects under each of the following four HTTP configurations:
   - **(a)** Non-persistent HTTP with **no** parallel TCP connections (1 connection at a time);
   - **(b)** Non-persistent HTTP with up to **5 parallel** TCP connections;
   - **(c)** Persistent HTTP **without** pipelining (over 1 TCP connection);
   - **(d)** Persistent HTTP **with** pipelining (over 1 TCP connection).

---

### Problem 3 (6 pts) — TCP Handshake & Loss Recovery in GBN, SR, and TCP (Ch 3)

1. **(2 pts)** Host A initiates a TCP connection to Host B. Host A chooses Initial Sequence Number `ISN_A = 1000`, and Host B chooses `ISN_B = 5000`. Assuming the third handshake segment carries **no** application data, list the `SYN` flag, `ACK` flag, `Seq` number, and `Ack` number for each of the **three** handshake segments. What is the `Seq` number of the first byte of application data subsequently sent by Host A?
2. **(4 pts)** Immediately after the handshake completes, Host A sends **5 back-to-back data segments** (`S1, S2, S3, S4, S5`), each containing **$200\text{ bytes}$** of application data (assume the sender window is large enough to send all 5 at once). Suppose **`S2` is lost** on its initial transmission, while all other data segments (`S1, S3, S4, S5`), retransmissions, and ACKs arrive without error. Assume the retransmission timeout interval is much longer than $5 \cdot RTT$, and Host B sends ACKs immediately without delayed-ACK waiting.
   - **(a) Go-Back-N (GBN)** (label packets `1, 2, 3, 4, 5`): List the exact sequence of packet numbers transmitted by A (including retransmissions) and the exact sequence of ACK numbers sent by B, plus total counts.
   - **(b) Selective Repeat (SR)** (label packets `1, 2, 3, 4, 5`): List the exact sequence of packet numbers transmitted by A and ACK numbers sent by B, plus total counts.
   - **(c) TCP (with out-of-order receiver buffering and Fast Retransmit on 3 duplicate ACKs)**: List the exact `Seq` number of every data segment sent by A and the exact `Ack` number of every ACK segment sent by B. Among GBN, SR, and TCP, **which protocol finishes recovering from the lost segment earliest**, and why?

---

### Problem 4 (6 pts) — IPv4 Datagram Fragmentation & VLSM Subnet Design (Ch 4)

1. **(3 pts) IPv4 Fragmentation:** An IPv4 datagram of total length **$2,600\text{ bytes}$** (consisting of a standard $20\text{-byte}$ IPv4 header with no options and $2,580\text{ bytes}$ of data; `Identification = 777`, `DF = 0`, `MF = 0`, `Fragmentation Offset = 0`) arrives at a router and must be forwarded onto a link whose **$MTU = 800\text{ bytes}$**.  
   *Pay careful attention to the 8-byte alignment constraint for fragment payloads!*  
   Determine the total number of fragments generated, and present a table showing for **each** fragment:
   - Fragment index, `Identification`, Data payload length (bytes), Total IPv4 length (bytes), `MF` flag, and `Fragmentation Offset` field value.
2. **(3 pts) VLSM Subnetting:** An organization is allocated the CIDR address block **`202.118.64.0/24`** and needs to create three non-overlapping subnets for:
   - **Subnet A (Engineering):** at least **100** host/router interfaces;
   - **Subnet B (Sales):** at least **55** host/router interfaces;
   - **Subnet C (Admin):** at least **25** host/router interfaces.  
   Allocate appropriate CIDR blocks (largest first). For each subnet, specify: (i) CIDR network prefix (`a.b.c.d/x`), (ii) dotted-decimal subnet mask, (iii) directed broadcast address, and (iv) usable host IP address range. Also write down the remaining unallocated CIDR block.

---

### Problem 5 (6 pts) — Dijkstra's Link-State Routing & CRC Error Detection (Ch 5 & Ch 6)

1. **(4 pts) Dijkstra's Algorithm:** Consider an undirected 6-router network with nodes $\{u, v, w, x, y, z\}$ and the following positive link costs:
   $$c(u,x)=1,\quad c(u,v)=2,\quad c(u,w)=5,\quad c(x,v)=2,\quad c(x,w)=3,\quad c(x,y)=1,$$
   $$c(v,w)=3,\quad c(y,w)=1,\quad c(y,z)=2,\quad c(w,z)=5.$$
   (All other node pairs have no direct link.)
   - Run **Dijkstra's shortest-path algorithm** with source node **`u`** (if a tie occurs in $D(\cdot)$, break ties in alphabetical order). Show the complete step-by-step table containing Step, visited set $N'$, and $(D(n), p(n))$ for every destination $n \in \{v, w, x, y, z\}$.
   - Based on your shortest-path tree, write down router **`u`'s forwarding table** (Destination $\rightarrow$ Next-Hop neighbor from `u` and Shortest Cost).
2. **(2 pts) Cyclic Redundancy Check (CRC):** Suppose a link-layer sender wants to transmit the $6\text{-bit}$ dataword $D = 101011$ using the $4\text{-bit}$ generator $G = 1011$ ($r = 3$).
   - Show the modulo-2 (XOR) division steps to compute the $3\text{-bit}$ CRC remainder $R$, and write the complete $9\text{-bit}$ transmitted codeword.
   - If the **last (rightmost) bit** of the transmitted codeword is inverted by channel noise during transmission, what remainder does the receiver obtain when dividing the corrupted frame by $G$?
