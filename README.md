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
