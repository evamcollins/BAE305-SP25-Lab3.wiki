# Lab 3 – For Good Measure: Basic Circuits

**Course:** BAE 305  
**Group Members:** Bailey DiOrio, Logen Dykes, Eva Collins
**Date:** February 16th, 2026

---

# Introduction

Electrical circuit analysis involves determining voltages across and currents through circuit elements. This analysis is based on Kirchhoff’s Voltage Law (KVL), Kirchhoff’s Current Law (KCL), and Ohm’s Law. In addition, Thevenin’s theorem, Norton’s theorem, and the Superposition Theorem simplify circuit analysis.

The purpose of this lab was to:

- Construct and solder a series circuit
- Measure voltages and currents to verify KVL and KCL
- Apply Thevenin’s and Norton’s theorems
- Compare measured values with calculated theoretical values

---

# Equipment and Components

- Digital Multimeter (DMM)
- DC Power Supply
- Soldering Station
- Solder Protoboard
- Breadboard
- Resistors:
  - 1 kΩ
  - 2.2 kΩ (x2)
  - 5.1 kΩ
  - 4.7 kΩ
  - 6.8 kΩ
  - 15 kΩ
  - 220 kΩ

---

# Part 1 – Series Circuit (KVL Verification)

## Circuit Parameters

- \( V_{in} = 10V \)
- \( R_1 = 1kΩ \)
- \( R_2 = 2.2kΩ \)
- \( R_3 = 5.1kΩ \)

---

## Measured Resistor Values

| Resistor | Nominal Value | Measured Value |
|----------|---------------|----------------|
| R1 | 1 kΩ | ______ |
| R2 | 2.2 kΩ | ______ |
| R3 | 5.1 kΩ | ______ |

---

## Measured Voltages (KVL)

| Voltage | Measured (V) |
|----------|--------------|
| V1 | ______ |
| V2 | ______ |
| V3 | ______ |
| Supply Voltage | ______ |

### KVL Verification

\[
V_{in} = V_1 + V_2 + V_3
\]

Calculated Sum: ______ V  
Measured Supply: ______ V  

---

## Measured Current (Series Circuit)

| Quantity | Measured |
|----------|----------|
| Total Current (I) | ______ A |

---

# Part 2 – Parallel / Series-Parallel Circuit

## Circuit Parameters

- \( V_{in} = 12V \)
- \( R_1 = 4.7kΩ \)
- \( R_2 = 6.8kΩ \)
- \( R_3 = 15kΩ \)
- \( R_4 = 220kΩ \)
- \( R_5 = 2.2kΩ \)

---

# Part 2.1 – KCL Verification

## Measured Currents

| Current | Measured (A) |
|----------|--------------|
| I1 | ______ |
| I2/3 | ______ |
| I4 | ______ |
| I5 (IL) | ______ |

### KCL Verification

\[
\sum I_{in} = \sum I_{out}
\]

Show current balance here:

Left side: ______  
Right side: ______  

---

# Part 2.2 – KVL Verification

## Measured Voltages

| Voltage | Measured (V) | Calculated (V) |
|----------|--------------|----------------|
| V1 | ______ | ______ |
| V2 | ______ | ______ |
| V3 | ______ | ______ |
| V4 | ______ | ______ |

---

## Power Analysis

### Power Delivered by Source

\[
P_{source} = V_{in} \times I_{total}
\]

\[
P_{source} = ______ W
\]

---

### Power Dissipated by Resistors

\[
P = I^2R \quad \text{or} \quad P = VI
\]

| Resistor | Power (W) |
|----------|-----------|
| R1 | ______ |
| R2 | ______ |
| R3 | ______ |
| R4 | ______ |
| R5 | ______ |

Total Power Dissipated: ______ W  

---

# Part 2.3 – Thevenin and Norton Equivalent

After removing \( R_5 \):

---

## Measured Values

| Variable | Measured |
|----------|----------|
| \( V_{TH} \) | ______ V |
| \( I_N \) | ______ A |
| \( R_{TH} \) | ______ Ω |

---

## Calculated Values

| Variable | Calculated |
|----------|------------|
| \( V_{TH} \) | ______ |
| \( I_N \) | ______ |
| \( R_{TH} \) | ______ |

---

## Theoretical Relationships

\[
R_{TH} = \frac{V_{OC}}{I_{SC}}
\]

\[
I_N = \frac{V_{TH}}{R_{TH}}
\]

---

# Discussion

## KCL Verification

Discuss whether measured currents satisfied current balance at the node.

---

## KVL Verification

Compare measured and calculated voltage drops. Discuss percent error if applicable.

---

## Power Conservation

Discuss whether:

\[
P_{source} = \sum P_{resistors}
\]

---

## Thevenin/Norton Comparison

Compare measured and calculated values. Discuss agreement and possible sources of error.

---

# Conclusion

This experiment verified Kirchhoff’s Voltage Law, Kirchhoff’s Current Law, and the conservation of power in electrical circuits. Measured values were compared to calculated theoretical values, confirming expected circuit behavior. Thevenin’s and Norton’s theorems were experimentally validated by reducing a complex network to its equivalent form.

Understanding these fundamental laws and theorems is essential for analyzing and designing electrical systems.

---

# Figures

*(Upload your circuit images here in the GitHub Wiki and label them)*

Example:

![Series Circuit](upload_image_here.png)

*Figure 1. Series Circuit*

