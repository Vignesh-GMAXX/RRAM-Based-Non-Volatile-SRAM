# RRAM-based non-volatile SRAM

An SRAM cell that keeps its bit with the power off. In the **6T2R** cell, two resistive RAM (RRAM) devices take the place of the pull-up PMOS transistors of a standard 6T cell, so the bit is also held as a pair of resistances and comes back when power returns. Built in **180 nm CMOS at 1.8 V** in Cadence Virtuoso and Spectre, with a bipolar RRAM model written in Verilog-A, and compared with the 6T, 8T1R and 10T1R cells for stability.

EE 658 Memory Device Technologies and Applications, IIT Gandhinagar, April 2026 · Team: Govindu Vignesh, Arjun AV, G Raviteja · Portfolio page: <https://vignesh-gmaxx.github.io/#rram>

<p align="center"><img src="figures/6t2r-store-restore.webp" alt="Spectre waveforms of the 6T2R cell: store, read, power down and restore"></p>

## Results

| Metric | Value |
|---|---|
| RRAM model | 100 Ω LRS, 13 kΩ HRS, SET at +1.4 V, RESET at −1 V |
| Bit after a full power-down | Restored: Q back at 1.8 V, QB at 48.7 mV |
| Hold SNM, 6T baseline | 0.619 V |
| Hold SNM, 6T2R | 0.420 V, about a third lower |
| Hold SNM, 8T1R and 10T1R | 0.619 V, same as the 6T |

## The RRAM model

The device is an ideal bipolar switch. A state variable flips when the voltage across the device, V(TE,BE), crosses a threshold, and the current follows Ohm's law for the present state. Source: [`model/rram_cell.va`](model/rram_cell.va).

| Parameter | Name | Value |
|---|---|---:|
| LRS resistance | `rl` | 100 Ω |
| HRS resistance | `rh` | 13 kΩ |
| SET threshold: V(TE,BE) ≥ `vh` gives LRS | `vh` | +1.4 V |
| RESET threshold: V(TE,BE) < `vl` gives HRS | `vl` | −1 V |
| Initial state | `init_state` | 0 (HRS) |

A triangular sweep of about ±2 V on the top electrode traces the expected pinched hysteresis loop, and the markers match the model: 106.6 µA at 1.386 V (13 kΩ, just below SET), 15.06 mA at 1.506 V (100 Ω, just after), and 13 kΩ again once the voltage falls past −1 V.

| I–V curve | Resistance during the sweep |
|---|---|
| <img src="figures/rram-iv-curve.webp" alt="RRAM I-V curve showing the HRS and LRS branches with SET near 1.4 V and RESET near -1 V"> | <img src="figures/rram-resistance.webp" alt="Voltage, current and resistance of the RRAM over a triangular sweep"> |

## 6T SRAM baseline

Sizing at L = 180 nm: pull-down NMOS W = 1.4 µm, pull-up PMOS 1 µm, access NMOS 1 µm.

| Mode | WL | BL | BLB | VDD | Result |
|---|---|---|---|---|---|
| Hold | 0 | 0 | 0 | 1.8 V | Cross-coupled inverters keep the bit |
| Read | 1.8 V | 1.8 V, precharged | 1.8 V, precharged | 1.8 V | Bit sensed on BL/BLB |
| Write 1 | 1.8 V | 1.8 V | 0 | 1.8 V | Q = 1, QB = 0 |
| Write 0 | 1.8 V | 0 | 1.8 V | 1.8 V | Q = 0, QB = 1 |
| Power off | 0 | 0 | 0 | 0 | Bit lost |

| Read of a stored 0 | Write 1 |
|---|---|
| <img src="figures/6t-read.webp" alt="6T read transient: the bitline on the Q side discharges after WL rises"> | <img src="figures/6t-write-1.webp" alt="6T write transient: Q flips from 0 to 1.8 V when WL rises"> |

## 6T2R NVSRAM

<p align="center"><img src="figures/6t2r-schematic.webp" width="760" alt="Cadence schematic of the 6T2R cell with two RRAM instances between the plate line and the storage nodes"></p>

Following Bazzi et al., the two RRAMs replace the pull-up PMOS transistors: R1 sits on Q and R2 on QB. Each top electrode (TE) connects to its storage node, and both bottom electrodes (BE) share a plate line, PL, which supplies the cell in normal operation. Transmission gates driven by WL and WLB replace the access NMOS, so a strong 1 passes into the cell. Sizing at L = 180 nm: pull-down NMOS 1.4 µm, transmission-gate PMOS 2.5 µm and NMOS 1 µm.

| Mode | WL | BL | BLB | PL | Result |
|---|---|---|---|---|---|
| Hold | 0 | 0 | 0 | 1.8 V | Keeps the bit |
| Read | 1.8 V | 0.9 V | 0.9 V | 1.8 V | Read through BL/BLB |
| Write 1 | 1.8 V | 1.8 V | 0 | 0 | Q = 1, QB = 0 |
| Write 0 | 1.8 V | 0 | 1.8 V | 1.8 V | Q = 0, QB = 1 |
| Power off | 0 | 0 | 0 | 0 | Cell powered down |
| Restore | 0 | 0 | 0 | 1.8 V | Q and QB recovered from the RRAMs |

**Store.** Each RRAM sees V(node) − V(PL). With PL at 1.8 V, the device on the node at 0 V sees −1.8 V and RESETs to HRS. With PL at 0 V, the device on the node at 1.8 V sees +1.8 V and SETs to LRS.

**Restore.** With WL off, PL rises to 1.8 V. The node behind the LRS device charges faster, turns on the opposite pull-down, and the latch settles to the stored value.

The waveform at the top runs the whole cycle: store a 1 (RESET R2 with PL high, then SET R1 with PL low), precharge and read, power everything down at 240 ns, restore at 340 ns, then read again. Q comes back at 1.8 V and QB at 48.7 mV.

## Stability: static noise margin

<p align="center"><img src="figures/snm-comparison.webp" width="820" alt="Butterfly curves and SNM squares for the 6T, 6T2R, 8T1R and 10T1R cells"></p>

| Cell | Hold SNM |
|---|---:|
| 6T | 0.619 V |
| 6T2R | 0.420 V |
| 8T1R | 0.619 V |
| 10T1R | 0.619 V |

The 6T2R loses about a third of its noise margin. Its loads are fixed resistors rather than PMOS transistors, so its inverter curves are far less steep. The 8T1R and 10T1R cells keep the full cross-coupled CMOS core and switch their single RRAM out of the storage nodes during hold, so their hold SNM matches the 6T. 6T2R needs the fewest transistors; 8T1R and 10T1R are the more stable choice when area allows.

The deck's summary slide lists 0.4291 V for the 6T2R; the butterfly plot itself reads 0.4201 V, which is used here.

## Limitations and next steps

- **Ideal device model.** Switching is instant, with no compliance current, variability or temperature effects. The reference paper uses the physics-based Stanford model; swapping it in is the first next step.
- **Power was not measured.** In hold, PL drives a static current through the HRS device on the low node into its pull-down transistor. With the model's 13 kΩ that is about 135 µA per cell, so a realistic HRS and a hold and standby power comparison matter.
- **Area was not evaluated.** Post-layout area for the three NVSRAM cells is the remaining comparison.

## Files

| Path | What it is |
|---|---|
| `model/rram_cell.va` | Verilog-A RRAM model |
| `figures/` | Spectre waveforms, the 6T2R schematic and the SNM butterfly curves |

## Reference and credits

H. Bazzi, A. Harb, H. Aziza, M. Moreau and A. Kassem, "RRAM-based non-volatile SRAM cell architectures for ultra-low-power applications," *Analog Integrated Circuits and Signal Processing* 106, 351–361 (2021). <https://doi.org/10.1007/s10470-020-01587-z>

Team: Govindu Vignesh, Arjun AV and G Raviteja, EE 658, IIT Gandhinagar. The cell architectures come from the paper above; this repository documents our 180 nm implementation and analysis of them.
