![[Pasted image 20260914203126.png]]

![[Pasted image 20260914203156.png]]

## Guided Media (Wired)

Guided media confine data signals (electrical or optical) to a specific, physical path. They are generally preferred for point-to-point connections requiring high bandwidth, reliability, and security.

**1. Twisted Pair Cable** This consists of two insulated copper wires twisted around each other. The twisting is a crucial physical feature: it significantly reduces electromagnetic interference (EMI) and crosstalk from adjacent wires by balancing the radiation and absorption of signals.

- **Unshielded Twisted Pair (UTP):** The most common and inexpensive medium, widely used in standard Ethernet networks (e.g., Cat5e, Cat6). It is highly flexible but relatively susceptible to external noise.
    
- **Shielded Twisted Pair (STP):** Encapsulates the twisted pairs in a metallic foil or braided mesh. This provides superior protection against interference, making it suitable for electromagnetically noisy environments like factory floors, though it is bulkier and more expensive.
    

**2. Coaxial Cable (Coax)** Coaxial cables carry higher frequency signals than twisted pair cables. They consist of a central copper conductor surrounded by a dielectric insulator, which is then encased in a woven metallic braid (shielding) and an outer plastic jacket.

- The metallic shield acts both as a return path for the current and as a barrier to external interference.
    
- Traditionally used for analog cable television and legacy Ethernet (Bus topology), it is still heavily used today for high-speed broadband internet to the home.
    

**3. Fiber-Optic Cable** Instead of electricity, fiber optics transmit data as pulses of light over glass or plastic threads. It relies on the physics principle of **Total Internal Reflection**—light is fired into a dense **Core**, which is surrounded by a **Cladding** with a lower refractive index, trapping the light inside the cable as it bounces down the line.

- **Single-mode Fiber:** Features a very narrow core (around 8-10 microns) and uses focused lasers. It allows only one mode of light to propagate, virtually eliminating signal distortion over distance. Used for long-haul telecommunications (undersea cables).
    
- **Multimode Fiber:** Features a thicker core (50+ microns) and uses LEDs. It allows multiple light rays to bounce at different angles. It is cheaper but suffers from modal dispersion, limiting it to shorter distances (e.g., within a data center).
    
- **Key Advantage:** Completely immune to electrical noise and offers the highest theoretical bandwidth of any physical medium.
    

## Unguided Media (Wireless)

Unguided media do not use a physical conductor. Instead, they broadcast data via electromagnetic waves through the air or a vacuum, making them ideal for mobile devices and locations where running cables is physically impossible.

**1. Radio Waves (3 kHz to 1 GHz)**

- **Characteristics:** Radio waves are naturally **omnidirectional**. When an antenna transmits a radio wave, it propagates in all directions, meaning the transmitting and receiving antennas do not need to be precisely aligned.
    
- **Penetration:** Low-frequency radio waves can easily penetrate solid obstacles like walls, making them highly effective for indoor coverage.
    
- **Applications:** AM/FM radio, television broadcasting, standard Wi-Fi, and maritime communications.
    

**2. Microwaves (1 GHz to 300 GHz)**

- **Characteristics:** Microwaves are **unidirectional**. The waves travel in a strict straight line, which means the transmitting and receiving antennas must be precisely aligned (Line-of-Sight propagation).
    
- **Penetration:** Due to their higher frequency, microwaves cannot penetrate solid obstacles like walls effectively. They are also susceptible to environmental attenuation, such as rain fading (water absorbs microwave energy).
    
- **Applications:** Cellular networks (4G/5G), satellite communications (where signals beam straight up to orbit and back), and radar systems.
    

**3. Infrared (300 GHz to 400 THz)**

- **Characteristics:** Operating just below the visible light spectrum, infrared signals are highly directional and strictly line-of-sight.
    
- **Penetration:** Infrared cannot penetrate solid objects at all. While this limits its range, it provides excellent security; an infrared signal contained within a single room cannot be intercepted from outside.
    
- **Applications:** Short-range communication devices like TV remote controls, wireless peripherals, and legacy direct-device data transfers.