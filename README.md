## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Fayiza M | **Reg. No.:** | 212225040088 |
|---|---|---|---|
| **Date:** |04/12/2026 | **Batch / Section:** |26OD2200 |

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

<img width="1482" height="998" alt="image" src="https://github.com/user-attachments/assets/6184015e-3f1b-4bdc-aab1-086d034e32fe" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1448" height="1088" alt="image" src="https://github.com/user-attachments/assets/ed57abb0-1f7c-45b6-813f-c6c0abdb52f8" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1346" height="632" alt="image" src="https://github.com/user-attachments/assets/b3f09156-105c-4e95-b452-248f562fdd82" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1279" height="654" alt="image" src="https://github.com/user-attachments/assets/0e77d1c0-e7fe-4ad2-a98d-51aca68e6e2e" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
<img width="1466" height="728" alt="image" src="https://github.com/user-attachments/assets/1165aba2-4e55-4559-83cf-ea2e13a956b5" />


### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
<img width="1414" height="728" alt="WhatsApp Image 2026-12-02 at 9 07 16 PM" src="https://github.com/user-attachments/assets/7db703f1-ef38-44cb-a15d-1d8251b3e2c0" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1482" height="1002" alt="WhatsApp Image 2026-12-02 at 9 07 14 PM" src="https://github.com/user-attachments/assets/83edbbca-f305-49fd-aba5-c2b2f3cd668a" />
<img width="1526" height="814" alt="WhatsApp Image 2026-12-02 at 9 07 15 PM" src="https://github.com/user-attachments/assets/209943d4-6a34-4e9f-a7b7-e90233c8ecdf" />



### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="1528" height="1264" alt="WhatsApp Image 2026-12-02 at 9 07 15 PM (1)" src="https://github.com/user-attachments/assets/278ac548-635f-48fe-b541-00d5dace2a7b" />
<img width="1484" height="1014" alt="WhatsApp Image 2026-12-02 at 9 10 19 PM" src="https://github.com/user-attachments/assets/56747fc9-7679-499a-b615-9e16bd77c682" />



## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
