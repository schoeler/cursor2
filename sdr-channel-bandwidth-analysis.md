# SDR Channel Bandwidth Analysis: 20 MHz vs 10 MHz on 2.4 GHz OFDM 2x2 MIMO

## Executive Summary

This document analyzes the trade-offs of reducing channel bandwidth from 20 MHz to 10 MHz on a 2.4 GHz Software Defined Radio (SDR) platform using OFDM modulation with 2x2 MIMO. The key finding is that **halving the bandwidth can theoretically extend range by approximately 41% (√2 ≈ 1.41x)** at the cost of halving the maximum data rate.

---

## Table of Contents

1. [Theoretical Background](#theoretical-background)
2. [Range Extension Analysis](#range-extension-analysis)
3. [Pros of 10 MHz Channel](#pros-of-10-mhz-channel)
4. [Cons of 10 MHz Channel](#cons-of-10-mhz-channel)
5. [Practical SDR Considerations](#practical-sdr-considerations)
6. [Numerical Examples](#numerical-examples)
7. [Recommendations](#recommendations)

---

## Theoretical Background

### Shannon-Hartley Theorem

The channel capacity is given by:

```
C = B × log₂(1 + SNR)
```

Where:
- **C** = Channel capacity (bits/second)
- **B** = Bandwidth (Hz)
- **SNR** = Signal-to-Noise Ratio (linear)

### Noise Power Relationship

Thermal noise power is directly proportional to bandwidth:

```
N = k × T × B
```

Where:
- **N** = Noise power (Watts)
- **k** = Boltzmann constant (1.38 × 10⁻²³ J/K)
- **T** = Temperature (Kelvin)
- **B** = Bandwidth (Hz)

**Key Insight**: Halving the bandwidth halves the noise power, which corresponds to a **3 dB improvement in SNR**.

### Free Space Path Loss (FSPL)

```
FSPL(dB) = 20 × log₁₀(d) + 20 × log₁₀(f) + 20 × log₁₀(4π/c)
```

At 2.4 GHz, path loss increases by approximately **6 dB for every doubling of distance**.

---

## Range Extension Analysis

### The 3 dB Gain from Bandwidth Reduction

| Parameter | 20 MHz Channel | 10 MHz Channel | Change |
|-----------|----------------|----------------|--------|
| Bandwidth | 20 MHz | 10 MHz | -50% |
| Noise Floor | -101 dBm | -104 dBm | -3 dB |
| SNR Improvement | Reference | +3 dB | +3 dB |

### Converting SNR to Range

Using the path loss model where **6 dB = 2× distance**:

```
Range Improvement = 10^(3 dB / 20) = 10^0.15 ≈ 1.41 (41% increase)
```

**Alternatively**, using the inverse square law approximation:

```
3 dB SNR gain → √2 × range improvement → 1.414× original range
```

### Range Extension Examples

| Original Range (20 MHz) | Extended Range (10 MHz) | Gain |
|-------------------------|-------------------------|------|
| 100 meters | 141 meters | +41 m |
| 500 meters | 707 meters | +207 m |
| 1 km | 1.41 km | +410 m |
| 5 km | 7.07 km | +2.07 km |
| 10 km | 14.1 km | +4.1 km |

---

## Pros of 10 MHz Channel

### 1. Extended Range (+41%)

The primary benefit is the theoretical 41% increase in communication range due to the 3 dB improvement in SNR from reduced noise bandwidth.

### 2. Improved Link Reliability

- Better fade margin for the same distance
- More robust against interference
- Improved performance in challenging propagation environments

### 3. Reduced Interference Footprint

- Narrower spectrum occupancy
- Less susceptibility to adjacent channel interference
- Better spectral efficiency in congested environments
- Easier to find clear spectrum in the crowded 2.4 GHz band

### 4. Lower Processing Requirements

| Parameter | 20 MHz | 10 MHz | Reduction |
|-----------|--------|--------|-----------|
| Sample Rate | 20+ MSPS | 10+ MSPS | 50% |
| FFT Size (for same subcarrier spacing) | 64 | 32 | 50% |
| ADC/DAC Requirements | Higher | Lower | Relaxed |
| FPGA/DSP Load | Higher | Lower | ~50% |

### 5. Improved Multipath Tolerance

For the same number of subcarriers with halved bandwidth:
- **Symbol duration doubles** → better tolerance to delay spread
- **Guard interval can be longer** → improved ISI immunity
- Better performance in urban/indoor environments with significant multipath

### 6. Power Efficiency

- Lower processing power consumption
- Potential for reduced transmit power while maintaining link quality
- Extended battery life for portable SDR platforms

---

## Cons of 10 MHz Channel

### 1. Reduced Maximum Throughput (-50%)

This is the primary trade-off:

| Modulation | 20 MHz Max Rate | 10 MHz Max Rate |
|------------|-----------------|-----------------|
| BPSK 1/2 | ~6.5 Mbps | ~3.25 Mbps |
| QPSK 1/2 | ~13 Mbps | ~6.5 Mbps |
| QPSK 3/4 | ~19.5 Mbps | ~9.75 Mbps |
| 16-QAM 1/2 | ~26 Mbps | ~13 Mbps |
| 16-QAM 3/4 | ~39 Mbps | ~19.5 Mbps |
| 64-QAM 2/3 | ~52 Mbps | ~26 Mbps |
| 64-QAM 3/4 | ~58.5 Mbps | ~29.25 Mbps |

*Note: Rates shown for single spatial stream; 2x2 MIMO can theoretically double these.*

### 2. Reduced Frequency Diversity

- Fewer subcarriers means less frequency diversity
- Potentially worse performance under frequency-selective fading
- May require more aggressive interleaving/coding

### 3. Non-Standard Implementation

- 10 MHz is not a standard Wi-Fi channel width
- Interoperability issues with commercial equipment
- Custom PHY layer implementation required

### 4. Reduced MIMO Capacity Scaling

While 2x2 MIMO still provides spatial multiplexing gain, the absolute capacity is halved:

```
C_MIMO = min(Nt, Nr) × B × log₂(1 + SNR/min(Nt,Nr))
```

### 5. Timing Synchronization Challenges

- Longer symbols mean slower acquisition
- Doppler sensitivity increases (narrower subcarrier spacing)
- May be problematic for mobile applications

### 6. Latency Considerations

- Longer symbol duration = higher latency per symbol
- May impact real-time applications
- Larger buffers needed for the same data volume

---

## Practical SDR Considerations

### Popular SDR Platforms and Bandwidth Support

| SDR Platform | Max Bandwidth | 10 MHz Support | Notes |
|--------------|---------------|----------------|-------|
| USRP B200/B210 | 56 MHz | ✓ Excellent | Full duplex, good for MIMO |
| USRP X310 | 160 MHz | ✓ Excellent | High performance |
| LimeSDR | 61.44 MHz | ✓ Good | 2x2 MIMO native |
| PlutoSDR | 20 MHz | ✓ Limited | Single channel |
| HackRF | 20 MHz | ✓ Limited | RX or TX, not both |
| BladeRF | 40 MHz | ✓ Good | 2x2 MIMO available |

### Implementation Considerations

#### 1. Filter Design
```
10 MHz Channel Filter Requirements:
- Passband: 10 MHz
- Transition band: ~1-2 MHz  
- Stopband attenuation: >40 dB
- Filter order: Typically 32-64 taps FIR
```

#### 2. OFDM Parameters Adjustment

| Parameter | 20 MHz (WiFi-like) | 10 MHz (Narrowed) |
|-----------|-------------------|-------------------|
| FFT Size | 64 | 64 (or 32) |
| Subcarrier Spacing | 312.5 kHz | 156.25 kHz (or 312.5 kHz) |
| Symbol Duration | 3.2 μs | 6.4 μs (or 3.2 μs) |
| Guard Interval | 0.8 μs | 1.6 μs (or 0.8 μs) |
| Data Subcarriers | 48 | 48 (or 24) |

#### 3. 2x2 MIMO Specific Considerations

- **Channel estimation**: Narrower bandwidth means fewer frequency points for channel estimation
- **Beamforming**: Spatial diversity still effective
- **Spatial multiplexing**: Full rank achievable but with halved capacity
- **STBC (Space-Time Block Coding)**: Still provides diversity gain

### Software Framework Support

| Framework | 10 MHz Support | MIMO Support | Notes |
|-----------|---------------|--------------|-------|
| GNU Radio | ✓ Flexible | ✓ Yes | Full customization |
| srsRAN | ✓ Yes | ✓ Yes | LTE-based, good reference |
| OpenAirInterface | ✓ Yes | ✓ Yes | 5G NR compatible |
| Matlab/Simulink | ✓ Yes | ✓ Yes | Excellent for prototyping |

---

## Numerical Examples

### Example 1: Link Budget Comparison

**Scenario**: Point-to-point link, 2.4 GHz, 20 dBm TX power, 3 dBi antennas

| Parameter | 20 MHz | 10 MHz |
|-----------|--------|--------|
| TX Power | 20 dBm | 20 dBm |
| TX Antenna Gain | 3 dBi | 3 dBi |
| RX Antenna Gain | 3 dBi | 3 dBi |
| Noise Figure | 6 dB | 6 dB |
| Thermal Noise Floor | -174 dBm/Hz | -174 dBm/Hz |
| **Noise Power** | **-101 dBm** | **-104 dBm** |
| Required SNR (QPSK 1/2) | 10 dB | 10 dB |
| **Sensitivity** | **-91 dBm** | **-94 dBm** |
| **Max Path Loss** | **117 dB** | **120 dB** |

### Example 2: Range Calculation

Using Free Space Path Loss at 2.4 GHz:

```
FSPL = 40 + 20×log₁₀(d_km) dB  (simplified for 2.4 GHz)
```

| Max Path Loss | Calculated Range |
|---------------|------------------|
| 117 dB (20 MHz) | ~5.6 km |
| 120 dB (10 MHz) | ~7.9 km |
| **Improvement** | **+2.3 km (+41%)** |

### Example 3: Real-World Adjusted (with obstacles)

Using a more realistic path loss exponent (n=3.5 for suburban):

| Environment | 20 MHz Range | 10 MHz Range | Improvement |
|-------------|--------------|--------------|-------------|
| Free Space (n=2) | 5.6 km | 7.9 km | +41% |
| Suburban (n=3.5) | 1.2 km | 1.5 km | +25% |
| Urban (n=4) | 750 m | 890 m | +19% |
| Indoor (n=4.5) | 45 m | 52 m | +16% |

*Note: Range improvement is less dramatic in high path-loss environments.*

---

## Trade-off Summary Matrix

| Factor | 20 MHz | 10 MHz | Winner |
|--------|--------|--------|--------|
| Maximum Range | ★★★☆☆ | ★★★★★ | 10 MHz |
| Maximum Throughput | ★★★★★ | ★★★☆☆ | 20 MHz |
| Interference Resistance | ★★★☆☆ | ★★★★☆ | 10 MHz |
| Spectral Efficiency | ★★★★☆ | ★★★☆☆ | 20 MHz |
| Processing Requirements | ★★★☆☆ | ★★★★★ | 10 MHz |
| Latency | ★★★★☆ | ★★★☆☆ | 20 MHz |
| Multipath Tolerance | ★★★☆☆ | ★★★★☆ | 10 MHz |
| Standards Compliance | ★★★★★ | ★★☆☆☆ | 20 MHz |
| Doppler Tolerance | ★★★★☆ | ★★★☆☆ | 20 MHz |
| Power Efficiency | ★★★☆☆ | ★★★★☆ | 10 MHz |

---

## Recommendations

### Use 10 MHz When:

1. **Range is the primary concern** - Telemetry, remote sensing, IoT backhaul
2. **Throughput requirements are modest** - Control channels, low-rate data
3. **Operating in congested spectrum** - Dense 2.4 GHz environments
4. **Power-constrained applications** - Battery-powered nodes
5. **Long-range point-to-point links** - Rural connectivity
6. **Multipath-rich environments** - Indoor industrial, urban canyons

### Use 20 MHz When:

1. **Throughput is critical** - Video streaming, high-speed data transfer
2. **Latency sensitivity** - Real-time control, gaming
3. **Interoperability needed** - Working with standard Wi-Fi equipment
4. **Mobile applications** - Higher Doppler tolerance needed
5. **Frequency diversity important** - Severe frequency-selective fading

### Hybrid Approach

Consider implementing **adaptive bandwidth** that can switch between 10 MHz and 20 MHz based on:
- Current link quality (RSSI, SNR)
- Required throughput
- Interference conditions
- Battery state

---

## Conclusion

Switching from 20 MHz to 10 MHz channel bandwidth on a 2.4 GHz OFDM 2x2 MIMO SDR platform provides a **theoretical range extension of approximately 41%** (or about 3 dB link budget improvement). This comes at the cost of **halving the maximum achievable throughput**.

For applications where range is more critical than speed, such as:
- Long-range telemetry
- IoT sensor networks
- Emergency communications
- Rural connectivity

...the 10 MHz option is highly attractive.

For applications requiring maximum throughput or standard interoperability, the 20 MHz channel remains the better choice.

The flexibility of SDR platforms makes it feasible to implement both options and switch dynamically based on operational requirements.

---

## References

1. IEEE 802.11-2016 Standard
2. Goldsmith, A. "Wireless Communications" - Cambridge University Press
3. Rappaport, T.S. "Wireless Communications: Principles and Practice"
4. Ettus Research USRP Documentation
5. GNU Radio Project Documentation

---

*Document Version: 1.0*  
*Last Updated: January 2026*
