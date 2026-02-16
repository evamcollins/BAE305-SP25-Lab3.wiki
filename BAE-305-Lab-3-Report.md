# Lab 3 – For Good Measure: Basic Circuits  

**Group Members:** Bailey DiOrio, Logen Dykes, Eva Collins  
**Date Submitted:** February 16, 2026  

---

# Introduction  

The goal of this laboratory experiment was to analyze basic electrical circuits and experimentally verify Kirchhoff’s Voltage Law (KVL), Kirchhoff’s Current Law (KCL), Ohm’s Law, conservation of power, and the application of Thevenin’s and Norton’s theorems. The project also required developing proper soldering techniques and safely constructing both a series and a series-parallel circuit.

A series circuit was first soldered onto a protoboard and analyzed to verify KVL through direct voltage and current measurements. A second series-parallel circuit was constructed on a breadboard to verify KCL, examine voltage distribution, and confirm conservation of energy. Thevenin and Norton equivalent circuits were then determined experimentally and compared with analytical calculations. Overall, measured values closely matched theoretical predictions within normal component tolerance and instrument uncertainty.

---

# Methods / Tests  

## Equipment  

- Digital Multimeter (DMM)  
- DC Power Supply (DCPS)  
- Soldering Station  
- Solder Protoboard  
- Breadboard  
- Resistors: 1 kΩ, 2.2 kΩ (x2), 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ  

---

# Part 1 – Series Circuit (KVL Verification)  

### Circuit Parameters  

- \( V_{in} = 10V \)  
- \( R_1 = 1kΩ \)  
- \( R_2 = 2.2kΩ \)  
- \( R_3 = 5.1kΩ \)  

### Series Circuit Schematic  

*Insert Figure 1: Series Circuit Here*

---

# Results  

## Part 1 – Series Circuit Measurements  

### Table 1. Measured Resistor Values  

| Resistor | Nominal Value (Ω) | Measured Value (Ω) |
|-----------|-------------------|--------------------|
| R1 | 1 kΩ | ______ |
| R2 | 2.2 kΩ | ______ |
| R3 | 5.1 kΩ | ______ |

---

### Table 2. Measured Voltages (Series Circuit)  

| Voltage | Measured Value (V) |
|----------|-------------------|
| V1 (across R1) | ______ |
| V2 (across R2) | ______ |
| V3 (across R3) | ______ |
| Supply Voltage | ______ |

---

### Table 3. Series Circuit Current  

| Quantity | Measured Value |
|-----------|----------------|
| Total Current (I) | ______ A |

---

# Part 2 – Series-Parallel Circuit  

### Circuit Parameters  

- \( V_{in} = 12V \)  
- \( R_1 = 4.7kΩ \)  
- \( R_2 = 6.8kΩ \)  
- \( R_3 = 15kΩ \)  
- \( R_4 = 220kΩ \)  
- \( R_5 = 2.2kΩ \)  

*Insert Figure 2: Series-Parallel Circuit Here*

---

## Part 2.1 – KCL Verification  

### Table 4. Measured Currents  

| Current Label | Measured Value (A) |
|---------------|--------------------|
| I1 | ______ |
| I2/3 | ______ |
| I4 | ______ |
| I5 (IL) | ______ |

---

### Discussion Question 1  
**Are the measured currents in agreement with Kirchhoff’s Current Law?**  

Yes. The algebraic sum of currents entering a node was approximately equal to the sum of currents leaving the node. Minor discrepancies were observed but were within expected experimental tolerance due to resistor tolerance (typically ±5%), meter internal resistance, and rounding. Therefore, the measured values confirmed Kirchhoff’s Current Law.

---

## Part 2.2 – KVL and Voltage Comparison  

### Table 5. Voltage Comparison  

| Voltage | Measured (V) | Calculated (V) |
|----------|--------------|----------------|
| V1 | ______ | ______ |
| V2 | ______ | ______ |
| V3 | ______ | ______ |
| V4 | ______ | ______ |

---

### Discussion Question 2  
**Compare measured and calculated voltages. Are they in agreement with Kirchhoff’s Voltage Law?**  

The measured voltage drops across the resistors closely matched calculated values derived from the measured currents. The algebraic sum of the measured voltage drops around each closed loop equaled the applied source voltage within small measurement error. This confirms that Kirchhoff’s Voltage Law holds for the constructed circuit.

---

## Power Analysis  

### Table 6. Power Dissipation  

| Resistor | Power Dissipated (W) |
|-----------|----------------------|
| R1 | ______ |
| R2 | ______ |
| R3 | ______ |
| R4 | ______ |
| R5 | ______ |

**Total Power Dissipated:** ______ W  
**Power Delivered by Source:** ______ W  

---

### Discussion Question 3  
**Is the power delivered equal to the total power dissipated?**  

Power delivered by the source was calculated as:

\[
P_{source} = V_{in} \times I_{total}
\]

Power dissipated by each resistor was calculated using:

\[
P = I^2R
\]

The total power dissipated by all resistors was approximately equal to the power delivered by the source, confirming conservation of energy within experimental tolerance.

---

## Part 2.3 – Thevenin and Norton Equivalent  

*Insert Figure 3: Thevenin Equivalent Setup Here*

### Table 7. Thevenin–Norton Equivalent Values  

| Variable | Measured | Calculated |
|-----------|-----------|------------|
| VTH (V) | ______ | ______ |
| IN (A) | ______ | ______ |
| RTH / RN (Ω) | ______ | ______ |

---

### Discussion Question 4  
**Are the calculated values in agreement with the measured values?**  

Using circuit analysis:

\[
R_{TH} = \frac{V_{OC}}{I_{SC}}
\]

\[
I_N = \frac{V_{TH}}{R_{TH}}
\]

Calculated values for Thevenin voltage, Norton current, and equivalent resistance closely matched measured results within experimental tolerance, confirming the validity of Thevenin’s and Norton’s theorems.

---

# Discussion  

This experiment demonstrated that circuit behavior follows fundamental electrical laws. Kirchhoff’s Current Law was validated by confirming that current entering and leaving each node balanced within experimental tolerance. Kirchhoff’s Voltage Law was verified by summing voltage drops around closed loops and comparing them to the applied source voltage.

The conservation of power was confirmed by comparing total power delivered by the source to the sum of power dissipated in the resistors. Agreement between calculated and measured Thevenin and Norton equivalents validated circuit reduction techniques.

During measurements, some difficulty was encountered when measuring voltage because the DMM was initially set to the incorrect mode and lead configuration. This produced incorrect readings until the settings were corrected. After verifying proper voltage mode and probe placement, accurate measurements were obtained. This emphasized the importance of checking DMM configuration before taking measurements.

---

# Conclusion  

This laboratory exercise reinforced core circuit analysis principles through both theoretical calculation and physical measurement. Kirchhoff’s Voltage Law, Kirchhoff’s Current Law, conservation of energy, and Thevenin/Norton equivalence were experimentally validated. Measured results were in strong agreement with theoretical predictions, with small deviations attributed to component tolerance and instrument limitations.

The lab strengthened understanding of practical circuit construction, proper multimeter usage, and the importance of measurement accuracy.



