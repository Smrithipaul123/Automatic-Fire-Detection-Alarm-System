# Automatic Fire Detection and Alarm System

Cornerstone project for **Integrated Circuit Applications (ICA)** in Electronics and Communication Engineering. The system detects abnormal temperature rise or flame radiation and triggers both an audible buzzer and a visual LED warning using analog ICs without a microcontroller.

## Key Components & ICs
- **Temperature Sensor:** LM35 ($10\text{ mV}/^\circ\text{C}$ linear analog output)
- **Flame Detection:** Flame Sensor Module (infrared flame radiation sensing)
- **Comparator:** LM741P Operational Amplifier (compares LM35 voltage against potentiometer reference `R6`)
- **Alarm Pulse Generator:** NE555 Timer IC in Astable Mode (`R2`, `R3`, `C1`)
- **Indicators & Hardware:** LED (`LED1` with current-limiting resistor `R4`), Buzzer (`SG1`), Potentiometer (`R6`), Custom PCB

## Working Principle
1. **Temperature & Flame Sensing:** LM35 outputs voltage proportional to temperature ($V_{\text{out}} = 0.01 \times T$ in volts), while the flame sensor module monitors flame IR radiation.
2. **Threshold Comparison:** LM741P compares the LM35 voltage against the reference voltage set by `R6`.
3. **Alarm Generation:** When temperature exceeds the threshold or a flame is detected, the NE555 astable circuit is enabled to drive the LED and buzzer.

## Repository Structure
- `docs/` — Project report (`ICA-Final-Report.pdf`) and review presentation (`Batch-15-Presentation.pptx`)
- `hardware/` — Circuit schematic, functional verification diagram, PCB layout, and assembled PCB photos
- `components/` — Bill of materials and circuit notes

-[ICA ppt.pptx](https://github.com/user-attachments/files/35689399/ICA.ppt.pptx)

[ICA Final report_merged.pdf](https://github.com/user-attachments/files/35689336/ICA.Final.report_merged.pdf)

<img width="927" height="470" alt="Screenshot 2026-12-01 202407" src="https://github.com/user-attachments/assets/bc6bd4f6-78d0-493a-b466-7dfdfb7fde0a" />

<img width="937" height="470" alt="Screenshot 2026-12-01 202428" src="https://github.com/user-attachments/assets/a8746639-5372-4915-be18-d639fc3a4a91" />

<img width="936" height="447" alt="Screenshot 2026-12-01 202449" src="https://github.com/user-attachments/assets/ebddce90-1b52-43d2-b5c6-5da3e9e5a8a4" />

<img width="940" height="496" alt="Screenshot 2026-12-01 202513" src="https://github.com/user-attachments/assets/54522967-1716-4af8-a7c0-513b02f12281" />


