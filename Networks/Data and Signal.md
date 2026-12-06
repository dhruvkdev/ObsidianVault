![[Pasted image 20260914194227.png]]

In the frequency domain, we only show the frequency and the peak amplitude.

### Bit Length
The distance one bit occupies on the transmission medium.
Bit length = Propagation speed $\times$ Bit duration


Digital signal can be transmitted using two approaches: 
1) ***Baseband Transmission***
2) ***Broadband Transmission***
![[Pasted image 20260914194557.png]]


### Attenuation
- Attenuation means a loss of energy.
- When a signal travels through a medium it loses energy overcoming the resistance of the medium.
- This is why the wires carrying electrical signals gets warm as some of the electrical energy in the signal is converted to heat.
- Amplifiers are used to compensate for this loss of energy by amplifying the signal.

![[Pasted image 20260914194759.png]]

![[Pasted image 20260914194919.png]]


Noise is an unwanted disturbance that is added to the signal. The table lists four types.
Thermal noise is caused by the random motion of electrons in the wire, which creates an extra
signal. Induced noise comes from motors and appliances, which act as transmitting antennas,
while the medium acts as a receiving antenna. Crosstalk is the same effect between two wires.
Impulse noise consists of spikes from power lines, lightning and similar sources.

Thermal:  Random motion of electrons in the wire creates an extra signal
Induced:  Motors and appliances act as transmitting antennas; the medium acts as a receiving antenna
Crosstalk:  The same effect between two wires
Impulse:  Spikes from power lines, lightning and so on
### Noiseless Channel (Nyquist bit Rate)
Nyquist proved that if an arbitrary signal has been run through a lowpass filter of bandwidth B, the filtered signal can be completely reconstructed by making only 2B (exact) samples per second.

![[Pasted image 20260914195126.png]]

![[Pasted image 20260914195259.png]]

## Critical Formulas

**1. Signal-to-Noise Ratio (SNR)**

SNR measures the strength of the desired signal relative to background noise. It is the core metric for channel quality.

$$SNR = \frac{\text{Average Signal Power}}{\text{Average Noise Power}}$$

Because SNR can range over several magnitudes, it is typically expressed in decibels (dB) for engineering calculations:

$$SNR_{dB} = 10 \log_{10} (SNR)$$

**2. Shannon Capacity (For Noisy Channels)**

This formula determines the theoretical maximum data rate (capacity, $C$) of a channel subjected to noise, based on its bandwidth ($B$) in Hertz.

$$C = B \log_2 (1 + SNR)$$

The slide provided in "image_8ad2ec.png" perfectly illustrates the extreme lower bound of this theorem: if a channel is extremely noisy, the SNR approaches zero. Consequently, the capacity calculation becomes $C = B \log_2(1+0) = 0$. This mathematically proves that no data can be received through a channel where the noise completely overpowers the signal.

**3. Nyquist Bit Rate (For Noiseless Channels)**

While Shannon gives the limit for a noisy channel, Nyquist defines the maximum bit rate for a theoretical _noiseless_ channel based on the bandwidth ($B$) and the number of signal levels ($L$) used to represent data.

$$\text{Maximum Bit Rate} = 2B \log_2 (L)$$

**4. Bit Rate vs. Baud (Signal) Rate**

- **Bit Rate ($N$):** The number of bits transmitted per second (bps).
    
- **Baud Rate ($S$):** The number of signal elements (symbols) transmitted per second.
    
    If each signal element carries $r$ bits, the relationship is:
    
    $$S = \frac{N}{r}$$
### Performance
Criteria for network performance is:
- Bandwidth
- Throughput
- Latency
- Bandwidth Delay Product

**Throughput:** The actual, measured rate at which data successfully travels from source to destination, typically expressed in bits per second (bps). It reflects practical network speed, which is often lower than the theoretical maximum bandwidth due to overhead and congestion.

**Latency (Delay):** The total time it takes for a packet to travel from the sender to the receiver. It is calculated as the sum of propagation time (the physical travel time over a distance) and three node-specific delays:

- **Transmission Time:** The time required to push all the bits of a packet onto the physical communication link. It is dictated by the packet's total size divided by the link's bandwidth.
    
- **Processing Time:** The time a router or switch spends inspecting a packet's header, checking for bit-level errors, and determining its next routing path.
    
- **Queueing Time:** The time a packet spends waiting in a router's buffer before it can be processed and transmitted. This duration fluctuates heavily based on current network traffic and congestion.

## Multiplexing
#### 1) Frequency-Division Multiplexing (FDM):
FDM is an analog multiplexing technique that combines analog signals.

#### 2) Time-Division Multiplexing (TDM):
A digital process that allows multiple signals to share a single channel by dividing the transmission time into discrete, recurring time slots. Instead of splitting the frequency, each user takes turns occupying the entire bandwidth of the channel for a fraction of a second. This is the foundation of digital telephone networks, such as T1 lines.

![[Pasted image 20260914201625.png]]

#### 3) Wavelength-Division Multiplexing (WDM):
WDM is an analog multiplexing technique to combine optical signals.
![[Pasted image 20260914201554.png]]

#### 4) Code-Division Multiplexing (CDM):
A digital technique where multiple transmitters send data simultaneously over a single channel, sharing both the exact same frequency and the same time slots. It prevents interference by assigning a unique, mathematically orthogonal code to each sender's signal. The receiver applies the corresponding code to extract the desired data, treating all other overlapping signals as background noise. GPS and 3G cellular networks use this method.

