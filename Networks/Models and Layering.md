## Core Concepts & Design Issues

### Layering Analogy

Modeled like postal systems:

**Writing/Dropping → Sorting/Transport → Delivery/Reading**

### Hierarchical Rules

Each layer:

- Utilizes services of the layer directly below it.
- Exposes an interface to the layer above.

### Layer Interfaces

Define primitive operations and services exposed to upper layers.

### Key Design Issues

- **Process Identification & Addressing:** Unique addressing to target specific processes across machines.
- **Data Transfer:** Directionality (simplex/duplex), logical channel counts, and priorities.
- **Error Control:** Error detection/correction codes and ACK mechanisms for imperfect channels.
- **Flow Control:** Managing out-of-order delivery and rate-matching fast senders with slow receivers.
- **Message Size:** Handling segmentation, fragmentation, and reassembly.
- **Multiplexing / Demultiplexing:** Sharing single physical connections across multiple conversations.
- **Routing:** Selecting optimal paths across multi-hop topologies.

---

## OSI Reference Model Architecture

Standardized **7-layer framework** (ISO standard, late 1970s) for open system intercommunication.

### Abstraction Principles

- Standardized protocol boundaries.
- Encapsulated domain logic.
- Minimized cross-interface data flow.

### Data Units

|Layer|Data Unit|
|---|---|
|**Transport**|TPDU|
|**Network**|Packet|
|**Data Link**|Frame|
|**Physical**|Bit Stream|

---

## Services vs. Protocols

### Services

Abstract primitives (operations) provided to the layer above.

Services define **what a layer does (semantics)**, not how it is implemented.

### Protocols

Rules governing the format and meaning of peer-to-peer packet exchange across networks.

Protocols define **how communication is implemented**.

### Decoupling

Protocols can change without altering the exposed services provided to upper layers.

```text
  Layer k+1  <---------->  Layer k+1
      |                       |
      |                       |
======|===== Interface =======|======   (Service Endpoint)
      |                       |
      v                       v
   Layer k   <--- Protocol ---> Layer k
```

---

## Service Types & Primitives

### Service Categories

|Category|Type|Example|
|---|---|---|
|**Connection-Oriented**|Reliable Message Stream|Sequence of pages|
|**Connection-Oriented**|Reliable Byte Stream|Remote login|
|**Connection-Oriented**|Unreliable Connection|Digitized voice|
|**Connectionless**|Unreliable Datagram|Electronic junk mail|
|**Connectionless**|Acknowledged Datagram|Registered mail|
|**Connectionless**|Request-Reply|Database query|

