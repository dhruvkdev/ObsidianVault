---
tags:
  - computer-networks
  - revision
  - exam-prep
---
## 1. Data Communication & Components

- **Data Communication:** Exchange of data between two devices via a transmission medium.
- **5 Essential Components:**
    - **Message:** Information/data (text, images, audio, video).
    - **Sender:** Device sending the message (computer, workstation, phone).
    - **Receiver:** Device receiving the message.
    - **Transmission Medium:** Physical path (twisted-pair, coax, fiber-optic, radio waves).
    - **Protocol:** Set of governing rules for communication.

---

## 2. Direction of Data Flow

- **Simplex:** Unidirectional (e.g., Mainframe $\rightarrow$ Monitor).
- **Half-Duplex:** Bidirectional, but only one direction at a time (e.g., Walkie-talkie).
- **Full-Duplex:** Simultaneous bidirectional transmission.

---

## 3. Networks & Core Criteria

- **Network:** Set of devices (nodes) connected by communication links. Uses **distributed processing** (tasks divided among machines).
- **Performance:** Measured by **Throughput** (data transferred successfully in bps/Mbps) and **Delay** (time taken for a bit to travel end-to-end).
- **Reliability:** Measured by failure rate, recovery time, and availability/robustness.
- **Security:** Protection against data corruption, errors, and malicious access.

---

## 4. Connection Types & Physical Topologies

### Connection Types

- **Point-to-Point:** Dedicated link between two devices; entire capacity reserved.
- **Multipoint:** Single shared link between more than two devices.

### Topologies Comparison

|Topology|Connection Type|Link Formula ($n$ nodes)|Primary Advantage|Primary Disadvantage|
|---|---|---|---|---|
|**Mesh**|Point-to-Point|$\frac{n(n-1)}{2}$|High privacy, security, no traffic congestion|High cabling cost, difficult installation|
|**Star**|Point-to-Point to Hub|$n$ links|Easy installation/fault isolation; low cost vs. Mesh|Single point of failure (central hub)|
|**Bus**|Multipoint (backbone)|$n$ drop lines + 1 bus|Easy installation; minimal cabling|Cable break halts whole network; hard to isolate faults|
|**Ring**|Point-to-Point to neighbors|$n$ links|Easy fault isolation (uses signal repeaters)|Single break disables entire network|
|**Hybrid**|Combination|Varies|Scalable and versatile|Complex architecture|

---

## 5. Network Categories & Scale

|Type|Full Name|Geographic / Interprocessor Scale|Key Context|
|---|---|---|---|
|**LAN**|Local Area Network|Room (10m), Building (100m), Campus (1km)|Privately owned; single office/building|
|**MAN**|Metropolitan Area Network|City (10km)|Town/city wide (e.g., Cable TV network)|
|**WAN**|Wide Area Network|Country (100km), Continent (1000km)|Long-distance transmission|
|**Internet**|Internetwork|Planet (10000km)|Interconnected networks|

---

## 6. Protocols & Standards

### Key Elements of Protocols

- **Syntax:** Structure/format of data (field delineation).
- **Semantics:** Meaning of bits and field actions.
- **Timing:** When data is sent and at what speed.

### Standards Categories

- **De facto ("by fact"):** Adopted through widespread usage, not formally approved.
- **De jure ("by law"):** Officially legislated by recognized bodies (ISO, ITU-T, ANSI, IEEE, EIA).

---

## Quick Exam Checklist

- [ ]  Calculate physical link counts for **Mesh** ($\frac{n(n-1)}{2}$), **Star** ($n$), and **Ring** ($n$).
- [ ]  Contrast **Point-to-Point** vs. **Multipoint**.
- [ ]  Differentiate **Simplex**, **Half-Duplex**, and **Full-Duplex**.
- [ ]  Define **Syntax**, **Semantics**, and **Timing**.
- [ ]  Explain **De facto** vs. **De jure** standards.