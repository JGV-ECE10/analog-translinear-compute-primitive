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

## Hardware

Perfboard build with TO-92 transistors, two potentiometers, a 9 V supply and a DT830D multimeter.

## Results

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

Open [`PROJECT-SQUARING.asc`](PROJECT-SQUARING.
