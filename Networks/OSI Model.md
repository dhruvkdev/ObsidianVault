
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

 Flow Control:
 Like data link layer, the transport layer is also responsible for flow control.
 However, flow control at transport layer is performed end-to-end rather
than on each hop.
 Error Control:
 Like data link layer, the transport layer also responsible for error control.
 However, error control at transport layer is performed process-to-process
rather than on each hop.
 Error correction is usually achieved through retransmission.

**Think:** `TCP/UDP + Ports + Reliability`

### Layer 3 — Network

**Objective:** Move packets between networks.

 Logical addressing:
 The physical addressing implemented by the data link layer handles the addressing
problem locally.
 If packet passes the network boundary, we need another addressing system to help
distinguish the source and destination systems.
 The network layer adds a header to the packet coming from upper layer that includes
the logical addresses of the sender and receiver.
 Routing: When independent networks or links are connected to form internetwork
(network of networks), the connecting devices (called routers or switches) routes or
switch the packets to their final destination. The network layer ensures this
mechanism for source-to-destination delivery.
 Note: Data link layer adds physical address of current node and next hop in the
header, whereas network layer adds logical address of source and destination node.

**Think:** `IP + Routing`

### Layer 2 — Data Link

**Objective:** Move frames across the local network.

 Flow control: If the rate at which the data are absorbed by the receiver is
less than the rate at which data are produced in the sender, the data link
layer imposes a flow control mechanism to avoid overloading of receiver.
This flow control is at frame level.
 Error control:
 The data link layer adds reliability to the physical layer by adding mechanism to
detect and retransmit damaged or lost frames.
 It also uses a mechanism to recognize duplicate frames.
 A trailer is added to the end of frame for error control.
 Access control: When two or more devices are connected to the same link,
data link layer protocols determine which device has control over the link at
any given time.

**Think:** `MAC + Frames + Switches`

### Layer 1 — Physical

**Objective:** Transmit raw bits.

 Synchronization of bits: The physical layer ensures synchronization of
sender and receiver at the bit level.
 Line configuration: The physical layer is concerned with the connection
of devices to media. (point-to-point or multipoint configuration)
 Physical topology: The physical layer defined how devices are to be
connected to make a network by following the physical topology.
(mesh, star, ring, bus or hybrid topology already discussed)
 Transmission mode: The physical layer also defines the direction of
transmission between two devices. (simplex, half-duplex, or duplex)


**Think:** `Cables + Signals + Bits`


![[Pasted image 20260913171704.png]]

---

Source-to-destination Delivery (Explanation of Example)
A. Biswas
31
 Suppose A wants to send a packet to F.
 The network layer at A sends packet to the network layer at B.
 When the packet arrives at router B, the router makes a decision
based on the final destination (F) of the packet.
 Based on the routing table (discussed later) of B, network layer at B
sends packet to network layer at E.
 Finally, network layer at E sends packet to network layer at F.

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
