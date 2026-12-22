<div align="center">

# Analog Translinear Squaring Circuit

**Computing y = kx² in hardware with six NPN transistors**

`Iout = Iin² / Iref`

![Analog](https://img.shields.io/badge/Analog-Current--Mode-blue) ![LTspice](https://img.shields.io/badge/Simulation-LTspice-red) ![Hardware](https://img.shields.io/badge/Hardware-6%20BJTs-green)

<img src="prototype-side.jpg" alt="Hand-built prototype" width="800">

</div>

## Gallery

| Side view | Test setup |
|:---:|:---:|
| <img src="prototype-side.jpg" width="400"> | <img src="prototype-top.jpg" width="400"> |
| **Handwritten schematic** | **Theory vs. measurement** |
| <img src="schematic-handwritten.png" width="300"> | <img src="transfer-curve.png" width="400"> |

## Overview

A discrete BJT circuit that squares a current in the analog domain, with no microcontroller or digital multiplier. It uses the exponential V<sub>BE</sub>–I<sub>C</sub> relationship of transistors: around a translinear loop, I1 · I2 = I3 · I4. With I1 = I2 = Iin and I3 = Iref, the output is Iin² / Iref.

## Circuit

| Block | Report | LTspice | Role |
|---|---|---|---|
| Input diode pair | Q1, Q2 | Q1, Q2 | Diode-connected, carry Iin |
| Loop transistors | Q3, Q4 | Q3, Q6 | Complete the loop; the second one gives Iout |
| Current mirror | QM1, QM2 | Q5, Q4 | Sets Iref |

<p align="center"><img src="schematic-handwritten.png" alt="Handwritten schematic" width="420"></p>

## Hardware

Perfboard build with TO-92 transistors, two potentiometers, a 9 V supply and a DT830D multimeter.

<p align="center"><img src="prototype-top.jpg" alt="Test setup" width="800"></p>

## Results

<p align="center"><img src="transfer-curve.png" alt="Theory and measurements" width="700"></p>

### Iref = 1500 µA

| Iin (µA) | Predicted Iout (µA) | Measured Iout (µA) | Error |
|---:|---:|---:|---:|
| 100 | 6.67 | **7** | +5.00% |
| 150 | 15.00 | **16** | +6.67% |
| 200 | 26.67 | **28** | +5.00% |
| 250 | 41.67 | **44** | +5.60% |

### Iref = 500 µA

| Iin (µA) | Predicted Iout (µA) | Measured Iout (µA) | Error |
|---:|---:|---:|---:|
| 100 | 20.00 | **19** | -5.00% |
| 150 | 45.00 | **45** | +0.00% |
| 200 | 80.00 | **81** | +1.25% |
| 250 | 125.00 | **130** | +4.00% |

Error ranges from −5.00% to +6.67%. Raw values: [`measurements.csv`](measurements.csv).

## Simulation

Open [`PROJECT-SQUARING.asc`](PROJECT-SQUARING.asc) in LTspice and click **Run**. It uses a 9 V supply, a 4 kΩ input resistor and an 8.06 kΩ reference resistor, with the default NPN model.

A separate DC check of the same netlist (Python, simplified transistor model, not LTspice output) gives:

| Iin | Iref | Iout | Ideal Iin²/Iref |
|---:|---:|---:|---:|
| 1.86 mA | 1.00 mA | 3.26 mA | 3.44 mA |

## Note on operating points

The simulation runs in the mA range, while the hardware table is recorded in µA. The simulation therefore demonstrates the circuit principle and does not reproduce the measured points.

## Documentation

📄 [Full project report (PDF)](Project_Report.pdf): theory, handwritten derivation and error analysis.
