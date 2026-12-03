# ZC-CFCCC-100Hz-EEG-Lowpass-Filter
100 Hz EEG low-pass filter using ZC-CFCCC-based active R, L and C (LTspice, 0.18 µm CMOS)
# 100 Hz EEG Low-Pass Filter using ZC-CFCCC

B.Tech (ECE) project, Faculty of Technology, University of Delhi (2026–27).
Guide: Prof. Raj Senani

## Overview
A second-order RLC low-pass filter (≈100 Hz cutoff) for EEG signal conditioning.
The resistor, inductor and capacitor are all realized with a single active block,
the Z-copy current follower current controlled conveyor (ZC-CFCCC):
- Floating resistor: 3 ZC-CFCCCs
- Floating inductor: 2 ZC-CFCCCs + 1 grounded capacitor (Leq = C·R²)
- Capacitance multiplier: 8-stage chains (×1200)

## Results
- −3 dB cutoff: 97.16 Hz
- Roll-off: −40 dB/decade
- Supply: ±2.5 V, 0.18 µm TSMC CMOS

![Bode plot](images/bode_plot.png)

## Repository contents
| Folder | Contents |
|---|---|
| report/ | Full project report (PDF) |
| ltspice/ | LTspice XVII schematics and ZC-CFCCC symbol |
| images/ | Schematics and simulation plots |

## How to simulate
1. Install LTspice XVII.
2. Keep all `.asc` and `.asy` files in the same folder.
3. Add your own `tsmc018.lib` to that folder (not included).
4. Open `R_lpf_final.asc` and run the AC analysis.

## Reference
A. K. Singh, P. Kumar, R. Senani, "Electronically tunable grounded/floating
inductance simulators using Z-copy CFCCC," Turk. J. Elec. Eng. & Comp. Sci.,
vol. 26, no. 2, pp. 1041–1055, 2018. doi:10.3906/elk-1703-230

## Team
Nikhil Yadav, Inshal Ahmed, Abhishek Kumar

## License
MIT
