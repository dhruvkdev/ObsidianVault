
> **OSI (Open Systems Interconnection)** = 7-layer model explaining how data moves across a network.

|Layer|Name|Main Objective|Key Responsibilities|
|---|---|---|---|
|**7**|**Application**|Network services for applications|HTTP, DNS, FTP, SMTP, SSH|
|**6**|**Presentation**|Data representation|Encryption, decryption, compression, formatting|
|**5**|**Session**|Manage communication sessions|Establish, maintain, terminate sessions|
|**4**|**Transport**|End-to-end delivery|TCP/UDP, ports, segmentation, reliability, flow control|
|**3**|**Network**|Deliver packets between networks|IP addressing, routing, packet forwarding|
|**2**|**Data Link**|Local device-to-device delivery|MAC addresses, frames, error detection, switching|
|**1**|**Physical**|Transmit raw bits|Cables, signals, connectors, radio, bits|

---

## Quick Revision

### Layer 7 — Application

**Objective:** Provide network services to applications.

**Think:** `HTTP, DNS, FTP`

### Layer 6 — Presentation

**Objective:** Convert data into a usable format.

**Think:** `Encryption + Compression + Formatting`

### Layer 5 — Session

**Objective:** Manage communication sessions.

**Think:** `Start → Maintain → End`

### Layer 4 — Transport

**Objective:** Provide end-to-end communication.

**Think:** `TCP/UDP + Ports + Reliability`

### Layer 3 — Network

**Objective:** Move packets between networks.

**Think:** `IP + Routing`

### Layer 2 — Data Link

**Objective:** Move frames across the local network.

**Think:** `MAC + Frames + Switches`

### Layer 1 — Physical

**Objective:** Transmit raw bits.

**Think:** `Cables + Signals + Bits`

---

## PDU Cheat Sheet

```text
L7  Application    → Data
L6  Presentation   → Data
L5  Session        → Data
L4  Transport      → Segment / Datagram
L3  Network        → Packet
L2  Data Link      → Frame
L1  Physical       → Bits
```

## Addressing Cheat Sheet

```text
L4 → Port number
L3 → IP address
L2 → MAC address
L1 → Physical signals
```

## Easy Memory Trick

**7 → 1:**  
**A P S T N D P**
### One-line summary

> **Application → Presentation → Session → Transport → Network → Data Link → Physical**

**Application uses the network → data is formatted → session is managed → data is transported → packets are routed → frames are delivered locally → bits are transmitted.**
