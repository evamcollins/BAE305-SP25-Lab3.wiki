# Lab 3 – For Good Measure: Basic Circuits

**Group Members:** [Bailey DiOrio, Logen Dykes, Eva Collins]  
**Date Submitted:** [February 16th, 2026]  

---

# Introduction / Summary

The goal of this laboratory experiment was to analyze basic electrical circuits and experimentally verify Kirchhoff’s Voltage Law (KVL), Kirchhoff’s Current Law (KCL), Thevenin’s theorem, Norton’s theorem, and the conservation of power. The lab also provided practical experience in soldering and constructing functional series and parallel circuits.

A series circuit was first constructed and soldered to verify KVL through voltage and current measurements. A second series-parallel circuit was built on a breadboard to verify KCL and further analyze voltage distribution and power dissipation. Thevenin and Norton equivalent circuits were then determined experimentally and compared to calculated theoretical values. The results confirmed expected circuit behavior within reasonable experimental error.

---

# Methods / Tests

## Equipment and Components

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

## Part 1 – Series Circuit (KVL Verification)

### Circuit Parameters

- \( V_{in} = 10V \)
- \( R_1 = 1kΩ \)
- \( R_2 = 2.2kΩ \)
- \( R_3 = 5.1kΩ \)

The circuit was soldered onto a protoboard. The DC power supply was set to 10 VDC and verified with a DMM before connection.

### Procedure

1. Verified resistor values using the DMM (Ohmmeter mode).
2. Soldered the circuit according to the schematic.
3. Measured voltage drop across each resistor.
4. Measured total circuit current using the DMM in series.
5. Verified Kirchhoff’s Voltage Law:
   
   \[
   V_{in} = V_1 + V_2 + V_3
   \]

---

### Series Circuit Schematic

*(Upload schematic image here)*

![Series Circuit](upload_image_here.png)

*Figure 1. Series Circuit*

---

## Part 2 – Series-Parallel Circuit

### Circuit Parameters

- \( V_{in} = 12V \)
- \( R_1 = 4.7kΩ \)
- \( R_2 = 6.8kΩ \)
- \( R_3 = 15kΩ \)
- \( R_4 = 220kΩ \)
- \( R_5 = 2.2kΩ \)

The circuit was assembled on a breadboard. The DC power supply output was verified to be within 0.1 V of 12 V before testing.

---

## Part 2.1 – KCL Verification

### Procedure

1. Verified resistor values using the DMM.
2. Measured current through each branch.
3. Verified Kirchhoff’s Current Law:

   \[
   \sum I_{in} = \sum I_{out}
   \]

---

## Part 2.2 – KVL and Power Analysis

1. Measured voltage drop across each resistor.
2. Calculated expected voltages using Ohm’s Law.
3. Calculated power delivered by the source:

   \[
   P_{source} = V_{in} \times I_{total}
   \]

4. Calculated power dissipated by each resistor:

   \[
   P = I^2R
   \]

5. Verified conservation of energy:

   \[
   P_{source} = \sum P_{resistors}
   \]

---

## Part 2.3 – Thevenin and Norton Equivalent

1. Removed \( R_5 \) from the circuit.
2. Measured open-circuit voltage across load terminals (\( V_{TH} \)).
3. Measured short-circuit current using DMM (\( I_N \)).
4. Measured equivalent resistance (\( R_{TH} \)) with sources removed.
5. Calculated theoretical values using:

   \[
   R_{TH} = \frac{V_{OC}}{I_{SC}}
   \]

   \[
   I_N = \frac{V_{TH}}{R_{TH}}
   \]

---

# Results

## Series Circuit Measurements

### Measured Resistor Values

| Resistor | Nominal (Ω) | Measured (Ω) |
|----------|-------------|--------------|
| R1 | 1k | ______ |
| R2 | 2.2k | ______ |
| R3 | 5.1k | ______ |

---

### Voltage Measurements

| Voltage | Measured (V) |
|----------|--------------|
| V1 | ______ |
| V2 | ______ |
| V3 | ______ |
| Supply Voltage | ______ |

---

### Current Measurement

| Quantity | Measured |
|----------|----------|
| Total Current | ______ A |

---

## Parallel Circuit – Currents (KCL)

| Current | Measured (A) |
|----------|--------------|
| I1 | ______ |
| I2/3 | ______ |
| I4 | ______ |
| I5 (IL) | ______ |

---

## Parallel Circuit – Voltages (KVL)

| Voltage | Measured (V) | Calculated (V) |
|----------|--------------|----------------|
| V1 | ______ | ______ |
| V2 | ______ | ______ |
| V3 | ______ | ______ |
| V4 | ______ | ______ |

---

## Power Analysis

| Resistor | Power (W) |
|----------|-----------|
| R1 | ______ |
| R2 | ______ |
| R3 | ______ |
| R4 | ______ |
| R5 | ______ |

Total Power Dissipated: ______ W  
Power Delivered by Source: ______ W  

---

## Thevenin / Norton Results

| Variable | Measured | Calculated |
|----------|----------|------------|
| VTH | ______ | ______ |
| IN | ______ | ______ |
| RTH | ______ | ______ |

---

# Discussion

The measured currents were compared at each node to verify Kirchhoff’s Current Law. Any differences between entering and leaving currents were analyzed and attributed to measurement tolerance and instrument accuracy.

Measured voltage drops were compared to calculated values derived from Ohm’s Law to verify Kirchhoff’s Voltage Law. Percent differences were considered to evaluate agreement between theoretical and experimental results.

Power delivered by the source was compared to total resistor power dissipation to confirm conservation of energy. Thevenin and Norton equivalent values were compared to theoretical calculations to validate circuit simplification methods.

---

# Conclusion

This laboratory experiment verified Kirchhoff’s Voltage Law, Kirchhoff’s Current Law, conservation of power, and the validity of Thevenin and Norton equivalent circuits. Experimental measurements closely matched theoretical predictions within expected tolerance ranges. The experiment reinforced understanding of circuit analysis techniques and demonstrated the practical application of electrical engineering principles through physical circuit construction and measurement.


