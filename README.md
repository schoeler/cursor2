# SDR Channel Bandwidth Analysis

This repository contains a technical analysis of channel bandwidth trade-offs for Software Defined Radio (SDR) platforms.

## Overview

The main analysis explores the pros and cons of switching from a 20 MHz channel to a 10 MHz channel on the 2.4 GHz band using OFDM modulation with 2x2 MIMO.

## Key Findings

- **Range Extension**: Reducing bandwidth from 20 MHz to 10 MHz can theoretically extend range by **~41%** (√2 factor)
- **Throughput Trade-off**: Maximum data rate is halved when bandwidth is halved
- **SNR Improvement**: 3 dB SNR gain from reduced noise bandwidth
- **Processing Efficiency**: Lower sample rates and reduced DSP requirements

## Documentation

- [Full Channel Bandwidth Analysis](sdr-channel-bandwidth-analysis.md) - Comprehensive technical analysis including:
  - Theoretical background (Shannon-Hartley, noise relationships)
  - Range extension calculations with examples
  - Pros and cons comparison
  - Practical SDR platform considerations
  - Implementation guidelines
  - Recommendations for different use cases

## Quick Reference

| Metric | 20 MHz | 10 MHz | Change |
|--------|--------|--------|--------|
| Range (Free Space) | 5.6 km | 7.9 km | +41% |
| Max Throughput | ~117 Mbps* | ~58 Mbps* | -50% |
| Noise Floor | -101 dBm | -104 dBm | -3 dB |
| Sensitivity | -91 dBm | -94 dBm | +3 dB |

*With 2x2 MIMO spatial multiplexing, 64-QAM 3/4

## Use Cases

**Prefer 10 MHz for:**
- Long-range telemetry
- IoT backhaul
- Power-constrained devices
- Congested spectrum environments

**Prefer 20 MHz for:**
- High-throughput applications
- Low-latency requirements
- Standard Wi-Fi interoperability
- Mobile/high-Doppler scenarios

## License

This analysis is provided for educational and research purposes.
