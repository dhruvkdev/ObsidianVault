The Data Link Layer (Layer 2 of the OSI model) is responsible for taking raw bit streams from the physical wire and turning them into a reliable, error-free link between two directly connected nodes. To achieve this, it relies on three core mechanisms: framing, flow control, and error control.

## 1. Framing: Packaging the Bits

The physical layer simply sends a continuous, unstructured stream of 0s and 1s. The receiver needs a way to know exactly where a piece of data begins and ends. Framing solves this by breaking the bit stream into manageable blocks called **frames**, and attaching a header (containing source and destination MAC addresses) and a trailer.

To mark the start and end boundaries of a frame, specific bit patterns called "flags" are used (for example, `01111110`).

**The Problem:** What if the actual payload data coincidentally contains the exact bit pattern of the flag? The receiver would mistakenly think the frame ended early and drop the rest of the data.

**The Solution:** Protocols use **Bit Stuffing**. The sender monitors the data payload before transmitting. If it sees five consecutive `1`s, it automatically inserts (stuffs) a `0`. The receiver reads the data, sees five `1`s followed by a `0`, and simply removes the `0` to restore the original data, guaranteeing the actual flag pattern only ever appears at the boundaries.

## 2. Flow Control: Pacing the Data

If a high-speed server blasts data to a slower device, the receiving device's memory buffers will quickly overflow, causing dropped packets. Flow control forces the sender to pace its transmission to match the receiver's processing capabilities.

There are two primary approaches:

- **Stop-and-Wait:** The sender transmits exactly one frame and stops. It will not send the next frame until it receives an acknowledgment (ACK) from the receiver. It is simple but highly inefficient over long distances, as the sender spends most of its time idle.
    
- **Sliding Window Protocol:** The sender is allowed to transmit multiple frames up to a certain limit (the "window size") before needing an ACK. As ACKs arrive, the window "slides" forward, allowing new frames to be sent continuously.

>[! Key insight] A larger window size drastically improves link utilization because it keeps the data pipeline full, minimizing the time the sender spends waiting for round-trip acknowledgments.

![[Pasted image 20260915025929.png]]

## 3. Error Control: Handling Corruption

During transmission, electrical noise, signal attenuation, or interference can flip bits (turning a `0` into a `1` or vice versa). Error control ensures these corrupted frames are detected and resolved.

1. **Error Detection:** The sender calculates a mathematical summary of the frame—typically a **Cyclic Redundancy Check (CRC)**—and appends it to the frame's trailer. The receiver performs the exact same calculation upon arrival. If the receiver's result doesn't match the trailer, it knows the frame was corrupted in transit.
    
2. **Automatic Repeat Request (ARQ):** The Data Link layer doesn't usually attempt to mathematically repair the bad bits. Instead, it drops the corrupted frame and relies on ARQ logic to get a fresh copy.
    
    - If the receiver detects an error, it may send a Negative Acknowledgment (NACK), or it might simply stay silent.
        
    - The sender maintains a timeout timer for every frame sent. If it does not receive a valid ACK before the timer expires, it assumes the frame (or the ACK itself) was lost or corrupted and automatically retransmits it.


### ARQ (Automatic Repeat Request)
Automatic Repeat reQuest (ARQ) is the strategy protocols use to guarantee data delivery even over an unreliable network. They all rely on the same basic tools: **Acknowledgments (ACKs)** from the receiver, and **Timers** on the sender.

The three versions represent an evolution from extreme simplicity to high efficiency.

### 1. Stop-and-Wait ARQ (The Walkie-Talkie)

This is the simplest possible flow and error control mechanism. It works exactly like a two-way radio conversation where one person says "Over" and waits for a response before continuing.

- **How it works:** The sender transmits exactly **one frame** (Frame 0). It then stops and starts a timer. It will do absolutely nothing else until it receives an ACK for that frame from the receiver. Once the ACK arrives, it sends the next frame (Frame 1).
    
- **If an error occurs:** If the frame is lost (or the ACK is lost), the sender's timer expires. The sender simply retransmits the same frame again.
    
- **The Problem:** It is incredibly inefficient. If you have a fast, long-distance connection (like a satellite link), the sender spends 99% of its time sitting idle waiting for the ACK to travel back and forth.
    

### 2. Go-Back-N ARQ (The Strict Assembly Line)

Go-Back-N uses a **Sliding Window** to solve the inefficiency of Stop-and-Wait. The sender doesn't wait for an ACK after every single frame; it can send a whole batch of frames (up to its window size $N$) into the pipeline at once.

- **How it works:** The sender transmits frames 0, 1, 2, 3... The receiver sends back **cumulative ACKs** (e.g., "I got everything up to 2, send me 3 next").
    
- **The Strict Rule:** The receiver _refuses_ to accept out-of-order frames. It has a buffer size of exactly 1.
    
- **If an error occurs:** Imagine the sender transmits frames 0, 1, 2, 3, 4. Frame **2** gets lost in transit, but 3 and 4 arrive safely.
    
    1. The receiver was expecting 2, but sees 3. It immediately discards 3 (and later discards 4) because they are out of order.
        
    2. The sender's timer for Frame 2 expires.
        
    3. The sender must "go back $N$" steps and retransmit Frame 2, _and_ Frame 3, _and_ Frame 4.
        
- **The Trade-off:** It keeps the receiver's logic incredibly simple and cheap (no need to sort or store out-of-order packets), but it wastes bandwidth by forcing the sender to resend perfectly good frames just because one earlier frame was dropped.
    

### 3. Selective Reject / Selective Repeat ARQ (The Smart Organizer)

Selective Repeat is the most efficient, but also the most complex. It also uses a sliding window, but it removes the "strict assembly line" rule of Go-Back-N.

- **How it works:** Both the sender and receiver have large windows. The receiver can accept and store out-of-order frames in its buffer.
    
- **If an error occurs:** Using the same example, the sender transmits 0, 1, 2, 3, 4. Frame **2** is lost.
    
    1. Frames 3 and 4 arrive safely. The receiver doesn't discard them; it saves them in its buffer.
        
    2. The receiver sends a **Negative Acknowledgment (NAK)** specifically for Frame 2 (or the sender's timer for Frame 2 expires).
        
    3. The sender retransmits **only** Frame 2.
        
    4. Once the receiver gets the missing Frame 2, it slides its window forward, instantly passing frames 2, 3, and 4 up to the application layer.
        
- **The Trade-off:** It maximizes network bandwidth because it never resends a frame that successfully arrived. However, both the sender and receiver need complex logic to sort, store, and track individual frames rather than just a cumulative sequence.
![[Pasted image 20260915030747.png]]

