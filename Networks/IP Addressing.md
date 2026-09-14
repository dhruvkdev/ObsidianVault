In the OSI model (Layer 3) and TCP/IP model (Internet Layer), data needs to know where it is going across different, interconnected networks. While your Transport layer protocols (TCP/UDP) handle _how_ the data is delivered between applications, IP (Internet Protocol) addressing handles _where_ the data is delivered across the globe.

## Logical vs. Physical Addresses

Every network interface has two identities:

- **Physical Address (MAC Address):** Burned into your network hardware at the factory. It operates at Layer 2 (Data Link) and never changes, no matter where you travel.
    
- **Logical Address (IP Address):** Assigned to your device by the network you connect to. It operates at Layer 3 (Network). If you take your laptop from your house to a coffee shop, your physical MAC address remains identical, but your logical IP address changes to match the coffee shop's network.
## The Anatomy of an IPv4 Address

An IPv4 address is fundamentally a **32-bit binary number** (a string of 32 ones and zeros). Because humans struggle to read long binary strings, we format them using **dotted-decimal notation**.

- The 32 bits are broken into 4 sections called **octets** (8 bits each).
    
- Each octet is separated by a dot.
    
- Because 8 bits can represent 256 unique values, each octet translates to a decimal number between **0 and 255**.
    
- _Example:_ `192.168.1.5`

## Network vs. Host Portions

Every single IP address is split into two distinct parts:

1. **Network ID:** Identifies the specific network you are on (think of this as the _Street Name_).
    
2. **Host ID:** Identifies your specific device on that network (think of this as the _House Number_).
    

Routers use the Network ID to get the data to the correct building. Once there, the local switch uses the Host ID to deliver it to the right computer.

To determine where the "Street Name" ends and the "House Number" begins, computers use a **Subnet Mask**. The subnet mask acts as a filter: wherever the mask has binary `1`s, that portion of the IP is the Network ID. Wherever it has `0`s, that is the Host ID.

![[Pasted image 20260913174050.png]]

Here, 8 bits give you 256 possible binary combinations ($2^8 = 256$). However, in IPv4 networking, the very first and very last combinations in any subnet are strictly reserved for system functions and cannot be assigned to individual devices like computers or phones.

Here is where those two missing addresses go:

- **`192.168.1.0` (The Network Address):** This occurs when the entire 8-bit host portion is `00000000`. This address is used by routing tables to identify the subnet as a whole, rather than pointing to a specific device inside it.
    
- **`192.168.1.255` (The Broadcast Address):** This occurs when the entire 8-bit host portion is `11111111`. It acts as a megaphone for the network. If a machine needs to talk to everyone at once (like asking "Who has the printer?"), it sends a packet to this address, and the local switch automatically copies and delivers it to _every_ active device on the `192.168.1.x` subnet.
    

Because these two addresses are always off-limits for individual devices, the universal formula for calculating usable hosts is $2^n - 2$ (where $n$ is the number of host bits).

![[Pasted image 20260913175805.png]]


## Classful IP Addresses Summarized
***Class A*** : Addresses begin with bit 0. It has 8 bit network number and 24 bit host number.
***Class B*** : Address begin with bit 10. It has 16 bit network number and 16 bit host number.
***Class C*** : Address begin with bits 110. It has 24 bit network number and 8 bit host number.
***Class D*** : Begins with 1110.
***Class E*** : Begins with 1111, unused.

| **Class**   | **First Octet Range (Decimal)** | **Leading Binary Pattern** | **Default Subnet Mask / CIDR** | **Total Usable Hosts (Default)** |
| ----------- | ------------------------------- | -------------------------- | ------------------------------ | -------------------------------- |
| **Class A** | $1 \text{ – } 126$              | `0...`                     | `255.0.0.0` (`/8`)             | $16,777,214$                     |
| **Class B** | $128 \text{ – } 191$            | `10...`                    | `255.255.0.0` (`/16`)          | $65,534$                         |
| **Class C** | $192 \text{ – } 223$            | `110...`                   | `255.255.255.0` (`/24`)        | $254$                            |
| **Class D** | $224 \text{ – } 239$            | `1110...`                  | _N/A (Multicast)_              | _N/A_                            |
| **Class E** | $240 \text{ – } 255$            | `1111...`                  | _N/A (Experimental)_           | _N/A_                            |

---
#### Gateway Address
The gateway address is the address of the router where the packet should be sent in case the destination host does not belong to the same subnet.

### Subnetting
Taking a single, large network and dividing it into multiple smaller, isolated networks by "borrowing" bits from the Host ID to use as a Network ID.

![[Pasted image 20260913184003.png]]

This snippet shows what happens when you take a standard network and cut it exactly in half to create two smaller `/25` subnets. To do this, the router borrows the very first bit of the 4th octet to use as a network identifier instead of a host identifier.

**`192.1.2.1000 0000 => 192.1.2.128/25`**

- The `1` at the beginning of the `1000 0000` sequence is the "borrowed" subnet bit. Because it is set to `1`, it indicates you are looking at the **2nd half** of the split network (the 1st half would start with a `0`.
    
- To find the **Network ID** (the absolute start of the range), the rules of IP addressing dictate that you turn all remaining 7 host bits to `0`.
    
- When you convert binary `10000000` back to a normal number, it equals exactly **128**.
    

**`192.1.2.1111 1111 => 192.1.2.255/25`**

- The `1` at the beginning stays the same because you are still operating inside the 2nd subnet.
    
- To find the **Broadcast Address** (the absolute end of the range), you turn all remaining 7 host bits to `1`.
    
- When you add up all those binary bits (`128 + 64 + 32 + 16 + 8 + 4 + 2 + 1`), it equals **255**.
    

**`Subnet Mask: 255.255.255.128`**

- The notation `/25` means there are exactly twenty-five `1`s in the mask: `11111111.11111111.11111111.10000000`.
    
- If you convert that 4th octet (`10000000`) into decimal, it is **128**. This mask tells the computer: "Look at the first 25 bits to find out what street you are on, and use the remaining 7 bits to find the specific house."

### Variable Length Subnet Mask (VLSM)
Standard subnetting divides a network into equal-sized chunks. VLSM allows you to subnet a subnet into _different_ sizes. For example, a point-to-point link between two routers only needs 2 usable IPs (a `/30` mask), while a student dorm might need 200 IPs. VLSM prevents wasting addresses on the router link.

#### ***Consider same network id 192.1.2.0. The organization now say requires 3 sets of IP address having 115, 45, 60.***


![[Pasted image 20260913185219.png]]

This snippet introduces **Variable Length Subnet Masking (VLSM)**. This is the process of taking a single network and cutting it into different-sized pieces so you don't waste IP addresses.

### 1. The Goal and the Golden Rule

You have a standard Class C network (`192.1.2.0/24`), which gives you 256 total IP addresses. You need to divide it to support three different groups: **115**, **60**, and **45** hosts.

The golden rule of VLSM is: **Always start by allocating the largest group first.**

### 2. Sizing the Largest Block (115 Hosts)

You need to provide IP addresses for 115 computers. However, remember the "minus-two" rule: you must also account for the Network Address and Broadcast Address. So, you actually need a block that can hold at least 117 addresses.

Because subnet sizes must be powers of 2 (4, 8, 16, 32, 64, 128, 256), a block of 64 is too small. You are forced to use the next size up: **a block of 128 addresses**.

To get a block of 128 addresses, you need 7 host bits ($2^7 = 128$). This leaves 25 bits for the network ($32 - 7 = 25$), resulting in a **`/25`** subnet mask.

### 3. Explaining the Snippet

When you cut your original 256-address network into blocks of 128, you get exactly two halves:

- **Half 1:** `192.1.2.0` to `192.1.2.127`
    
- **Half 2:** `192.1.2.128` to `192.1.2.255`
    

Now the snippet makes perfect sense:

- **"For set 115 either of two can be allocated."** Because both Half 1 and Half 2 provide 126 usable addresses, you could give either half to the 115-host group. They are mathematically identical in size.
    
- **"Say first set i.e. 192.1.2.0 to 192.1.2.127 is allocated."** The network administrator simply made a choice to assign the first half to the 115-host group.
    

### Why the 2nd Subnetwork Matters

This ties directly into your previous question. Because the first half (`.0` to `.127`) was just given to the 115-host group, the **2nd subnetwork (`.128` to `.255`) is now the "leftover" space**.

To satisfy the remaining requirements for the 60-host and 45-host groups, the administrator will take this leftover 2nd subnetwork and slice it in half _again_ to create smaller `/26` subnets.

### Classless Addressing (CIDR)
To fix the waste, engineers invented **Classless Inter-Domain Routing (CIDR)**. Instead of rigid classes, we now use **slash notation** to draw the line exactly where we need it. An address written as `192.168.1.5 /24` means exactly 24 bits are used for the Network ID, leaving 8 bits for the Host ID (allowing 254 usable devices).

![[Pasted image 20260914180512.png]]

![[Pasted image 20260914180553.png]]

Here, in this example, on the last line it should be 14.24.74.207/28 instead of /25.

![[Pasted image 20260914180918.png]]

![[Pasted image 20260914181028.png]]



![[Pasted image 20260914182358.png]]

The slide is demonstrating a step-by-step hierarchical aggregation. It is not combining all three networks at once in this specific calculation. Instead, it is showing the mathematical proof for combining just the two smaller `/26` networks (`.128` and `.192`) into a single `/25` supernet.

Here is the exact line-by-line breakdown of the calculations on the slide:

**1. "Total no of addresses in supernet=$2 \times 2^6=2^7$"**

The slide focuses only on the two `/26` subnets. Combining two blocks of 64 ($2^6$) creates one block of 128 ($2^7$).

**2. "First address 100.1.2.1000 0000 is divisible by $2^7$"**

A strict rule of CIDR is that a block's starting IP must be perfectly divisible by its size. The proposed supernet of 128 addresses starts at `100.1.2.128`. The binary sequence `1000 0000` is 128 in decimal. Because 128 is perfectly divisible by 128, this is a valid starting point for a `/25` block.

**3. Finding the Last Address using Binary Math**

To prove these two subnets can be safely merged, the slide calculates the exact end of the first `/26` network to ensure it touches the start of the next one without any gaps.

- **Network id = 100.1.2.1000 0000:** This is the starting IP (`.128`).
    
- **Complement of Mask = 0.0.0.0011 1111:** A `/26` subnet mask is `255.255.255.192` (in binary: `11111111.11111111.11111111.11000000`). The "complement" means flipping all the 1s to 0s and 0s to 1s, which yields `0.0.0.63`. This is also known as a wildcard mask, which defines the exact size of the host portion.
    
- **(OR) = 100.1.2.1011 1111 = 100.1.2.191:** The slide performs a bitwise OR operation. By adding the network ID (`.128`) to the wildcard mask (`.63`), it finds the broadcast address (the end of the range): `.191`.
    

**4. "First address of 2nd network is = 100.1.2.192 so they are contiguous"**

Because the first `/26` block ends exactly at `.191`, and the next block begins exactly at `.192`, they are perfectly contiguous.

By proving they are contiguous and the starting address is valid, the slide successfully supernets the two `/26` blocks into a new `100.1.2.128/25` block. If you were to take the final step of this hierarchical process, you would combine that new `.128/25` block with the original `100.1.2.0/25` block at the top of the slide, resulting in a single `100.1.2.0/24` supernet containing all 256 addresses.


## Network Address Translation (NAT)

Network Address Translation was developed as an emergency solution to the rapid depletion of the 4.3 billion available IPv4 addresses. Instead of giving every laptop, phone, and smart TV a unique global IP address, NAT allows an entire private home or corporate network to hide behind a single public-facing IP address.

Devices inside your local network are assigned **Private IP Addresses** (like `192.168.1.5` or `10.0.0.2`). These specific ranges are intentionally non-routable on the open internet.

When you request a webpage, here is how the NAT router bridges the gap:

1. **Outbound:** Your laptop sends a packet to the internet. The source is your private IP, and the destination is the web server.
    
2. **Translation (Masquerading):** The router intercepts the packet before it leaves the building. It strips away your private IP and replaces it with the router's single **Public IP**. Because multiple devices might be browsing at once, the router also assigns a random **Source Port** number to uniquely identify this specific connection.
    
3. **The NAT Table:** The router records this mapping (Private IP + Original Port -> Public IP + New Port) in its internal memory.
    
4. **Inbound:** The web server replies, addressing the packet to the router's Public IP and that newly assigned port.
    
5. **Re-translation:** The router receives the reply, looks up the port in its NAT Table, swaps the destination IP back to your private IP, and forwards the packet directly to your laptop.
    

This happens continuously in milliseconds, functioning much like a company receptionist receiving all mail at one public address and sorting it into internal employee mailboxes.

## IPv4 Packet Format
The Internet Protocol version 4 (IPv4) packet is the fundamental envelope carrying data across the internet. Every packet consists of a **Header** (routing and control instructions) and a **Payload** (the actual data).

![[Pasted image 20260914183422.png]]

The standard IPv4 header is a minimum of 20 bytes long and contains several critical fields:

- **Version:** Always set to 4 for IPv4.
- **Total Length:** The entire packet size (header + data) in bytes.
- **Time to Live (TTL):** Prevents packets from looping endlessly. It drops by 1 at each router hop; if it hits 0, the packet is discarded.
- **Protocol:** Identifies what type of transport protocol is inside the payload (e.g., 6 for TCP, 17 for UDP).
- **Source & Destination IP Addresses:** The 32-bit addresses of the sender and the intended receiver.

## IP Fragmentation
Networks have a physical limit on how large a frame they can carry, known as the **Maximum Transmission Unit (MTU)**. Standard Ethernet networks typically have an MTU of 1500 bytes. If an application generates an IPv4 packet larger than a network link's MTU, intermediate routers must slice it into smaller pieces to pass it through.

Fragmentation relies on three specific header fields to successfully reassemble the data at the destination:

1. **Identification:** A unique ID given to the original packet. All fragments receive a copy of this exact ID so the destination machine knows they belong together.
    
2. **Flags:** A 3-bit control field. The **More Fragments (MF)** bit is set to `1` on all fragments except the very last one, signaling "keep waiting, there is more." The **Don't Fragment (DF)** bit can be set to strictly forbid routers from breaking the packet (forcing the router to drop it and send an error if it's too large).
    
3. **Fragment Offset:** Tells the receiving device exactly where this specific chunk of data belongs sequentially in the reassembled original payload.

![[Pasted image 20260914184611.png]]

The numbers **0000**, **1400**, and **2800** represent the starting byte position of the data payload in each fragment, while the division by 8 is a structural requirement of the IPv4 packet header.

Here is the step-by-step breakdown of what is happening in the diagram:

- **The Original Data:** The large packet on the left holds 4,000 bytes of data (indexed from byte 0000 to byte 3999). Because this packet exceeds the network's Maximum Transmission Unit (MTU), a router is slicing it into three smaller fragments.
    
- **The Numerators (Starting Bytes):** The network in this example can only fit 1,400 bytes of data into a single fragment.
    
    - **Fragment 1** carries the first 1,400 bytes (0 to 1399), so its starting byte is **0000**.
        
    - **Fragment 2** carries the next 1,400 bytes (1400 to 2799), so its starting byte is **1400**.
        
    - **Fragment 3** carries the remaining 1,200 bytes (2800 to 3999), so its starting byte is **2800**.
        
- **The Denominators (Divide by 8):** The "Fragment Offset" field inside an IPv4 header is only 13 bits long, meaning the highest number it can store is 8,191. Because a maximum-sized IP packet can theoretically be up to 65,535 bytes, the 13-bit field isn't large enough to count every single byte. To fix this, the IP protocol mandates that the offset field must count in blocks of 8 bytes.
    

Before the router writes the starting position into the packet's header, it divides the actual byte number by 8:

- Offset 1: 0 / 8 = 0
    
- Offset 2: 1400 / 8 = 175
    
- Offset 3: 2800 / 8 = 350
    

When the destination machine receives these fragments, it simply multiplies the offset value by 8 to determine exactly where to stitch that chunk of data back into the original 4,000-byte sequence.

## IPv6
IPv6 replaces IPv4 to solve the address exhaustion problem by expanding the address space from 32 bits to 128 bits, providing roughly $3.4 \times 10^{38}$ unique addresses. Because IPv6 and IPv4 are fundamentally incompatible, they operate as entirely distinct protocols with different rules for packet structure and network transit.

## IPv6 Address Formatting

An IPv6 address is 128 bits long and is written as eight groups of four hexadecimal digits, separated by colons.

A full address looks like this: `2001:0db8:0000:0000:0000:ff00:0042:8329`

To make these lengthy addresses manageable, IPv6 uses strict compression rules:

- **Omit Leading Zeros:** You can drop the leading zeros in any block. `0db8` becomes `db8`, and `0042` becomes `42`.
    
- **Zero Compression:** You can replace a single contiguous sequence of blocks containing only zeros with a double colon `::`.
    

Applying both rules, the address above compresses to: `2001:db8::ff00:42:8329`. The `::` can only be used once per address to prevent ambiguity when the machine expands it back to 128 bits.

![[Pasted image 20260914185141.png]]

IPv6 completely redesigns the packet header. While the IPv4 header varies in size (20 to 60 bytes) due to optional fields, the IPv6 base header is a strictly fixed **40 bytes**. This fixed size drastically speeds up how fast hardware routers can process packets.

- **Version:** A 4-bit field set to 6.
    
- **Traffic Class:** Handles packet priority and Quality of Service (QoS).
    
- **Flow Label:** A 20-bit field that keeps packets of a specific communication stream together, preventing them from being reordered by different routing paths.
    
- **Payload Length:** The size of the data following the 40-byte header.
    
- **Next Header:** Replaces IPv4's "Protocol" field. It indicates what comes immediately after the IPv6 header—either a transport layer protocol (like TCP/UDP) or an IPv6 Extension Header.
    
- **Hop Limit:** Replaces IPv4's Time to Live (TTL). It decrements by 1 at each router; if it hits 0, the packet is dropped.
    
- **Source & Destination Addresses:** 128 bits each. These two addresses consume 32 of the 40 bytes in the base header.
    

**A major change regarding fragmentation:** IPv6 routers _do not_ fragment packets. If an IPv6 packet is larger than the network's MTU, the router drops it and sends an ICMPv6 "Packet Too Big" message back to the sender. The sender's machine must then slice the data into smaller chunks and attach an "Extension Header" containing the fragmentation details.

## Transition Mechanisms: Tunneling vs. Translation

Because an IPv4-only router cannot read an IPv6 packet (and vice versa), network engineers use specific mechanisms to bridge the gap.

**1. Tunneling (IPv6 over IPv4)** Tunneling is used when two isolated IPv6 networks need to communicate across a legacy IPv4 internet.

- **The Process:** The edge router of the sending IPv6 network takes the entire IPv6 packet (header and payload) and wraps it completely inside an IPv4 packet.
    
- **Transit:** The IPv4 internet simply sees a standard IPv4 packet and routes it normally. The IPv6 packet is hidden inside as the payload.
    
- **Decapsulation:** When the packet reaches the destination edge router, the IPv4 "wrapper" is stripped off, and the original IPv6 packet continues into the local network.
    

**2. Header Translation (NAT64)** Translation is used when an IPv6-only device needs to talk directly to an IPv4-only server. Instead of hiding the packet, translation rewrites the envelope entirely.

- **The Process:** A specialized router (NAT64) sits between the two networks. When it receives the IPv6 packet, it strips away the 40-byte IPv6 header and generates a completely new, valid 20-byte IPv4 header to replace it.
    
- **DNS64 Integration:** Because the IPv6 client cannot resolve an IPv4 address, a specialized DNS server (DNS64) intercepts the client's request. It takes the IPv4 address of the target server and synthesizes a fake IPv6 address for it. The client sends traffic to this fake IPv6 address, which routes exactly to the NAT64 translator.
    
- **State Tracking:** Just like standard NAT, the NAT64 router keeps a state table so that when the IPv4 server replies, the router knows how to translate the IPv4 header back into the correct IPv6 header for the client.

