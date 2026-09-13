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
