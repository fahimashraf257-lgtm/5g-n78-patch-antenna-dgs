# 3.5 GHz Inset-Fed Patch Antenna with Central Slot and Dumbbell DGS

Design and simulation of a microstrip patch antenna for the 5G n78 band (3.3–3.8 GHz), centred at 3.5 GHz on a low-cost FR-4 board. A central slot and a dumbbell-shaped defected ground structure (DGS) are added to a plain inset-fed patch, one at a time, to see how each affects size, matching, bandwidth and radiation.

> **Status:** simulation only. The antenna has not been fabricated or measured yet.

## Results

Simulated in CST Studio Suite 2019, at 3.5 GHz unless stated:

| Quantity | Target | Plain patch | Final design |
|---|---|---|---|
| Resonant frequency (GHz) | 3.50 | 3.514 | 3.496 |
| S11 (dB) | < −10 | −16.66 | −14.69 |
| VSWR | ≤ 2 | 1.34 | 1.45 |
| −10 dB bandwidth (MHz) | > 100 | 164 | 162 |
| Input impedance (Ω) | ≈ 50 | 39.95 + j8.67 | 53.57 + j19.08 |
| Directivity (dBi) | – | 8.81 | 8.89 |
| Max. realized gain (dBi) | > 2.5 | 2.87 | 2.97 |
| Total efficiency (%) | – | 25.5 | 25.6 |
| Front-to-back ratio (dB) | – | 16.6 | 12.8 |

**Main finding:** the final patch is 2.8% shorter and uses about 10.3% less top-layer copper, with nearly the same bandwidth and gain. The trade-off is a slightly shallower match and more back radiation. The slot causes most of the downward frequency shift (108 MHz, against a further 12 MHz from the DGS).

## Dimensions

| Parameter | Plain patch (mm) | Final (mm) |
|---|---|---|
| Board | 120 × 60 | 120 × 60 |
| Substrate thickness | 1.65 | 1.65 |
| Patch width, Wp | 26.08 | 26.08 |
| Patch length, Lp | 19.75 | 19.20 |
| Inset depth, Fi | 5.0 | 5.8 |
| Inset gap | 1.0 | 1.0 |
| Feed line width | 3.15 | 3.15 |
| Central slot | none | 6 × 6 |
| DGS heads (two, each) | none | 8 × 4 |
| DGS channel | none | 6 × 1 |

## Design steps

1. Size the patch with the transmission-line model.
2. Simulate the plain inset-fed patch.
3. Add the central slot.
4. Add the dumbbell DGS under the patch.
5. Retune patch length and inset depth to return to 3.5 GHz.

## Simulation setup

- **Software:** CST Studio Suite 2019, time-domain solver, hexahedral mesh
- **Substrate:** lossy FR-4, εr = 4.3, tan δ = 0.025
- **Conductors:** 0.035 mm PEC, so conductor loss is not included
- **Frequency range:** 2.5–4.5 GHz
- **Boundaries:** open (add space) on all six sides

## Limitations and future work

- The −10 dB band (3.417–3.579 GHz) covers only part of the n78 band.
- Efficiency is low, attributed to dielectric loss in FR-4.
- Next steps: fabricate and measure the antenna, optimise the DGS, shorten the feed line, and try a lower-loss substrate.

## Author

**Md Fahim Talukder**: antenna design, CST modelling and simulation, tuning, analysis and report

Department of Electrical and Electronic Engineering, Shahjalal University of Science and Technology (SUST), Sylhet, Bangladesh

Submitted as Group 04 coursework for EEE 476: RF and Microwave Engineering Lab. The full author list is in the project report.

**Acknowledgment:** Md Tasfiq Rahman, Lecturer, Department of EEE, SUST, for his guidance.


