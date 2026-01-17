# 20 MHz vs 10 MHz on 2.4 GHz OFDM 2x2 MIMO (SDR)

This note summarizes the trade-offs of moving from a 20 MHz to a 10 MHz
channel on 2.4 GHz using OFDM with 2x2 MIMO on an SDR platform, and gives a
range estimate based on link budget math.

## Assumptions for the range estimate
- Same total transmit power (EIRP) for 20 MHz and 10 MHz.
- Same modulation and coding scheme (MCS) and target packet error rate.
- Same antenna gains, noise figure, and receiver implementation.
- 2x2 MIMO used for reliability (STBC or MRC) rather than spatial multiplexing.

If local regulations limit power spectral density (PSD) rather than total
power, the range improvement from narrowing bandwidth can be smaller or
nearly zero. If the system is PSD-limited, total transmit power may need to
drop by about 3 dB when moving from 20 MHz to 10 MHz.

## Link budget impact of halving bandwidth
Thermal noise power scales with bandwidth:

Noise power = -174 dBm/Hz + 10*log10(B) + NF

Halving bandwidth from 20 MHz to 10 MHz reduces noise power by 3 dB.
If total transmit power is unchanged, the receiver sees about a 3 dB SNR
improvement at the same range.

## How much farther can it go
Path loss scales approximately with 10*n*log10(d), where n is the path loss
exponent. A 3 dB SNR improvement translates to:

d_new = d_old * 10^(3/(10*n))

Example range multipliers from the 3 dB gain:
- n = 2.0 (free space): 10^(3/20) = 1.41x
- n = 3.0 (light urban): 10^(3/30) = 1.26x
- n = 4.0 (indoor/obstructed): 10^(3/40) = 1.19x

If you are PSD-limited and must reduce total transmit power by 3 dB, the
range improvement can drop to roughly 1.0x (no real change), because the
signal power and noise power both drop by about 3 dB.

Note on 2x2 MIMO: if you are already using 2x2 MIMO for receive combining or
transmit beamforming, that gain applies in both cases and does not change the
relative benefit of 10 MHz vs 20 MHz. The change in range is still driven by
bandwidth and regulatory power limits.

## Pros of 10 MHz vs 20 MHz
- Lower noise floor (about 3 dB) at the same total transmit power.
- Improved link margin in interference-limited 2.4 GHz environments.
- Easier spectral placement in crowded channels and less adjacent-channel
  interference.
- Lower SDR sample rate reduces compute load, FFT size, and ADC data rate.
- Potentially longer OFDM symbols if subcarrier spacing is reduced, which can
  improve multipath tolerance (implementation-dependent).

## Cons of 10 MHz vs 20 MHz
- About half the PHY data rate and throughput for the same MCS.
- Longer airtime for the same payload, which can increase collision risk.
- Less frequency diversity, which can hurt performance in selective fading.
- Tighter filtering can increase group delay and needs careful equalization.
- If PSD-limited, total transmit power may be reduced, offsetting range gain.

## SDR implementation considerations
- Ensure the RF front-end filters and baseband resampling chain are updated
  for the new bandwidth and spectral mask.
- Recalculate OFDM parameters (FFT size, cyclic prefix, pilot spacing) to
  match the 10 MHz channel plan.
- Verify CFO and phase noise tolerance if subcarrier spacing changes.
- Re-tune AGC and packet detection thresholds for the new noise floor.

## Bottom line
If total transmit power stays the same, switching to 10 MHz yields about 3 dB
more SNR and roughly 1.2x to 1.4x range improvement, depending on the
environment. If you are PSD-limited, the range improvement may be minimal, but
you still trade throughput for a more interference-resilient link.