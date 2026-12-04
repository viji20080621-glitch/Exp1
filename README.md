## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |VIJIYALAKSHMI A  | **Reg. No.:** | 212225240185 |
|---|---|---|---|
| **Date:** | | **Batch / Section:** |B.TECH AIML |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1153" height="1061" alt="1" src="https://github.com/user-attachments/assets/037e1870-23f1-478f-9953-0ec383d33b91" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1064" height="1065" alt="2" src="https://github.com/user-attachments/assets/0c7366f1-5eae-40cc-8ea8-42e8ca19358c" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="927" height="423" alt="image" src="https://github.com/user-attachments/assets/d689266d-e501-4b7e-ab9b-9ea805161c92" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="922" height="463" alt="image" src="https://github.com/user-attachments/assets/8cba5e5e-36f6-4263-83e5-cd4c4a471fa7" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1403" height="519" alt="3" src="https://github.com/user-attachments/assets/23e344f5-dd00-4bb4-93eb-a5ee7b9b2258" />


### B. KCL – Current measurements

<img width="1531" height="597" alt="4" src="https://github.com/user-attachments/assets/74b81d46-e9dc-416d-88a3-962201a7eb6a" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1051" height="805" alt="5" src="https://github.com/user-attachments/assets/a4ff3d34-8c87-4f92-a52b-61984b4cbd7a" />

<img width="1128" height="355" alt="6" src="https://github.com/user-attachments/assets/17634697-dacd-48ab-ac46-d37e47781c53" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1016" height="1025" alt="7" src="https://github.com/user-attachments/assets/68dad996-f9c9-4b7c-951b-4cfea6e66cb8" />

<img width="1087" height="727" alt="8" src="https://github.com/user-attachments/assets/99e55c07-01fa-45c1-82cb-0d4fc1645485" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
