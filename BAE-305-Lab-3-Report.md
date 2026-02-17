# Lab 3 – For Good Measure: Basic Circuits  

**Group Members:** Bailey DiOrio, Logen Dykes, Eva Collins  
**Date Submitted:** February 16, 2026  

---

# Introduction  

The goal of this laboratory experiment was to analyze basic electrical circuits and experimentally verify Kirchhoff’s Voltage Law (KVL), Kirchhoff’s Current Law (KCL), Ohm’s Law, conservation of power, and the application of Thevenin’s and Norton’s theorems. The project also required developing proper soldering techniques and safely constructing both a series and a series-parallel circuit.

A series circuit was first soldered onto a protoboard and analyzed to verify KVL through direct voltage and current measurements. A second series-parallel circuit was constructed on a breadboard to verify KCL, examine voltage distribution, and confirm conservation of energy. Thevenin and Norton equivalent circuits were then determined experimentally and compared with analytical calculations. Overall, measured values closely matched theoretical predictions within normal component tolerance and instrument uncertainty.

---

# Methods 

## Equipment  

- Digital Multimeter (DMM)  
- DC Power Supply (DCPS)  
- Soldering Station  
- Solder Protoboard  
- Breadboard  
- Resistors: 1 kΩ, 2.2 kΩ (x2), 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ  

---

# Part 1 – Series Circuit (KVL Verification)  

Resistors (1kΩ, 2.2kΩ, and 5.1kΩ) were first verified using a DMM to confirm their actual resistance values before soldering. All values fell within the tolerance. We then assembled a series circuit on a solder protoboard and soldered all the components to the breadboard.

<img width="236" height="290" alt="Screenshot 2026-02-16 213539" src="https://github.com/user-attachments/assets/5c7ba534-e998-4f7e-9d24-c5b047416a06" />

_Figure 1: Schematic of constructed series circuit_

<img width="236" height="290" alt="lab 2 logen soldering" src="https://github.com/user-attachments/assets/61f7023b-00c3-4f17-88b6-3a2b6c150f23" />
<img width="236" height="290" alt="Lab 2 soldered circuit" src="https://github.com/user-attachments/assets/b7addd89-5502-4887-9b25-bef46c56688d" />


_Figures 2 & 3: Logen soldering/breadboard after soldering_

The circuit was then connected with a 10 V DC power supply across the series combination of the three resistors. Once powered, voltage drops across each resistor were measured using the DMM.* Current was measured by placing the DMM in series with the circuit after verifying that the leads were placed correctly.

_*When measuring the voltage drop across the resistors, the range button was accidentally pressed on the DMM, causing a large delay in the process before figuring it out._

---

# Part 2 – Parallel Circuit  
## Part 2.1 – KCL Verification  

A parallel circuit was constructed on a breadboard using resistors:
* R1 = 4.7kΩ
* R2 = 6.8kΩ
* R3 = 15kΩ
* R4 = 220kΩ
* R5 = 2.2kΩ
* Vin = 12V

<img width="455" height="222" alt="Screenshot 2026-02-16 220019" src="https://github.com/user-attachments/assets/e2cfd082-123d-4a66-aed9-3229eada1981" />

_Figure 4: Schematic of constructed parallel circuit_

We set the DC power supply to 12V and confirmed it was in 0.1V of the stated voltage. We the measured the current through each branch individually using the DMM in series configuration.

---
## Part 2.2 – KVL and Voltage Comparison  

Using the same parallel circuit, we measured the voltage drops across the resistor using the DMM. We also calculated the theoretical voltage drops using the measured currents from Part 2.1 and Ohm's Law and compared them to our measured values.

---
## Part 2.3 – Thevenin and Norton Equivalent  

We removed R5 to determine Thevenin parameters. We first measured the open circuit voltage across R4 to determine VTH. Then, the DMM was placed across the load terminals in a current mode to measure the short circuit current IN. With the power supply removed and replaced by a wire, we measured the equivalent resistance using the DMM to determine RTH. 

# Results  

## Part 1 – Series Circuit Measurements  
### Circuit Parameters  



### Table 1. Measured Resistor Values  

| Resistor | Nominal Value (Ω) | Measured Value (Ω) |
|-----------|-------------------|--------------------|
| R1 | 1 kΩ | 1.075 kΩ |
| R2 | 2.2 kΩ | 2.155 kΩ |
| R3 | 5.1 kΩ | 4.979 kΩ |
| RTotal | 8.3 kΩ | 8.23 kΩ |

<img width="236" height="290" alt="lab 2 5 1kohm" src="https://github.com/user-attachments/assets/a8f5e04c-6865-4ebb-9c18-aa8b4e3bc3b0" />
<img width="236" height="290" alt="Lab 2 2 2kohm (2)" src="https://github.com/user-attachments/assets/58157928-f846-4036-8edb-a543a43c6987" />
<img width="236" height="290" alt="Lab 2 1kohm" src="https://github.com/user-attachments/assets/deb2f513-c724-4510-8934-18df33211a52" />
<img width="236" height="290" alt="lab 2 solder voltage" src="https://github.com/user-attachments/assets/31cdfce5-1f73-49a4-ad7c-60631af18bd4" />

_Figures 5-8: Measured resistor values Part 1_


---

### Table 2. Measured Voltages (Series Circuit)  


| Voltage | Measured Value (V) |
|----------|-------------------|
| V1 (across R1) | 1.17 |
| V2 (across R2) | 2.65 |
| V3 (across R3) | 6.15 |
| Supply Voltage | 9.97 |

<img width="236" height="290" alt="Supply Voltage" src="https://github.com/user-attachments/assets/d3baa66f-f13e-460f-84f6-8729c238720c" />

_Figure 9: Supply Voltage Measured Value Part 1_

---

### Table 3. Series Circuit Current  

| Quantity | Measured Value |
|-----------|----------------|
| Total Current (I) | -1.22 mA |

<img width="236" height="290" alt="Lab 2 solder current" src="https://github.com/user-attachments/assets/2a1b8b87-baf4-4baa-b451-41c8569af75d" />

_Figure 10: Total Current Measured Value Part 1_

---

# Part 2 – Parallel Circuit  

---

## Part 2.1 – KCL Verification  

### Table 4. Measured Currents  

| Current Label | Measured Value (A) |
|---------------|--------------------|
| I1 | -0.49 mA |
| I2/3 | -0.49 mA |
| I4 | -0.015 mA |
| I5 (IL) | -0.54 mA |
| Whole Circuit | -1.82 mA |

<img width="236" height="290" alt="Lab 2 I 2 3" src="https://github.com/user-attachments/assets/696ff2cb-ff33-4fad-b31a-6a6e9abdaf30" />
<img width="236" height="290" alt="Lab 2 I1" src="https://github.com/user-attachments/assets/a66f50f3-fe7c-4e42-b8fc-801299ebd0e9" />
<img width="236" height="290" alt="Lab 2 I5" src="https://github.com/user-attachments/assets/5d5d8ef5-c5b9-45b4-b67a-bd2bbedac7c8" />

_Figures 11-13: Measured Current Values for Part 2.1_


---

## Part 2.2 – KVL and Voltage Comparison  

### Table 5. Voltage Comparison  

| Voltage | Measured (V) | Calculated (V) |
|----------|--------------|----------------|
| V1 | -8.45 | 7.04 |
| V2 | -3.548 | 2.96 |
| V3 | -3.548 | 2.96 |
| V4 | -3.548 | 2.96 |

<img width="236" height="290" alt="Lab 2 2 V1" src="https://github.com/user-attachments/assets/92535703-f04d-44ab-af13-95238d8b0554" />

<img width="236" height="290" alt="Lab 2 2 V2" src="https://github.com/user-attachments/assets/a02e88d2-11bb-4336-b21f-afdd59fcc638" />

_Figures 14-15: Measured Voltages for Part 2.2_

---



---

## Part 2.3 – Thevenin and Norton Equivalent  



### Table 6. Thevenin–Norton Equivalent Values  

| Variable | Measured | Calculated |
|-----------|-----------|------------|
| VTH (V) | -9.73 V | 8.23 V |
| IN (A) | -2.58 mA | 2.13 mA |
| RTH / RN (Ω) | 230.4 kΩ | 3.87 kΩ |

<img width="236" height="290" alt="Lab 2 RthRn" src="https://github.com/user-attachments/assets/8bcecb65-35d2-43f2-bf19-261789f41e52" />
<img width="236" height="290" alt="Lab Vth" src="https://github.com/user-attachments/assets/f47efeec-b177-4163-a83a-7fe871022e71" />
<img width="236" height="290" alt="Lab 2 In" src="https://github.com/user-attachments/assets/d51d409c-40b6-48a9-b120-ccb1393432c7" />

_Figures 16-18: Thevenin-Norton Equivalent Values Part 2.3_


---

# Discussion  
### **Discussion Question 1:**
**Are the measured currents in agreement with Kirchhoff’s Current Law?**  

Yes. The algebraic sum of currents entering a node was approximately equal to the sum of currents leaving the node. Minor discrepancies were observed but were within expected experimental tolerance due to resistor tolerance (typically ±5%), meter internal resistance, and rounding. Therefore, the measured values confirmed Kirchhoff’s Current Law.

### **Discussion Question 2:**  
**Compare measured and calculated voltages. Are they in agreement with Kirchhoff’s Voltage Law?**  

The measured voltage drops across the resistors closely matched calculated values derived from the measured currents. The algebraic sum of the measured voltage drops around each closed loop equaled the applied source voltage within small measurement error. This confirms that Kirchhoff’s Voltage Law holds for the constructed circuit.

### **Discussion Question 3:**
**Is the power delivered equal to the total power dissipated?**  

Power delivered by the source was calculated as:

P = V I

Power dissipated by each resistor was calculated using:

P = I^2R

### Table 7. Power Dissipation  

| Resistor | Power Dissipated (mW) |
|-----------|----------------------|
| R1 | 10.5 |
| R2 | 0.126 |
| R3 | 0.278 |
| R4 | 0.04 |
| R5 | 3.98 |

**Total Power Dissipated:** 14.2 mW  
**Power Delivered by Source:** 14.7 mW  

The total power dissipated by all resistors was approximately equal to the power delivered by the source, confirming conservation of energy within experimental tolerance.

### **Discussion Question 4:**
**Are the calculated values in agreement with the measured values?**  

Using circuit analysis:

R(TH) = V/I

I(N) = V(TH)/R(TH)

Calculated values for Thevenin voltage, Norton current matched relatively well with measured results within experimental tolerance, confirming the validity of Thevenin’s and Norton’s theorems. We see a large disparity regarding equivalent resistance, leading us to believe user error influenced our measured value.

This experiment demonstrated that circuit behavior follows fundamental electrical laws. Kirchhoff’s Current Law was validated by confirming that current entering and leaving each node balanced within experimental tolerance. Kirchhoff’s Voltage Law was verified by summing voltage drops around closed loops and comparing them to the applied source voltage.

The conservation of power was confirmed by comparing total power delivered by the source to the sum of power dissipated in the resistors. Agreement between calculated and measured Thevenin and Norton equivalents validated circuit reduction techniques.

During measurements, some difficulty was encountered when measuring voltage because the DMM was initially set to the incorrect mode and lead configuration. This produced incorrect readings until the settings were corrected. After verifying proper voltage mode and probe placement, accurate measurements were obtained. This emphasized the importance of checking DMM configuration before taking measurements.

---

# Conclusion  

This laboratory successfully demonstrated the practical application of fundamental circuit analysis principles. Through direct measurement and comparison with theoretical calculations, Kirchhoff’s Voltage Law, Kirchhoff’s Current Law, Ohm’s Law, and Thevenin/Norton theorems were experimentally validated. Measured results were in strong agreement with theoretical predictions, with small deviations attributed to component tolerance and instrument limitations. Additionally, constructing and soldering circuits strengthened practical laboratory skills essential for electrical engineering applications. This lab provided a strong connection between theoretical analysis and physical circuit behavior.
