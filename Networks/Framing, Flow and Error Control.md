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



