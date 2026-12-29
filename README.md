Smart Light Control System

Project Description

This project is an Automatic Night Lamp using an Arduino UNO and an LDR (Light Dependent Resistor) sensor. The system automatically turns an LED ON in darkness and OFF in sufficient light.

Components Required

- Arduino UNO
- LDR Sensor Module
- LED
- 220Ω Resistor
- Connecting wires

Circuit Connections

Component| Arduino Connection
LDR VCC| 5V
LDR GND| GND
LDR AO| A0
LED positive (+)| Digital Pin 9 through 220Ω resistor
LED negative (-)| GND

Working Principle

1. The LDR sensor detects the surrounding light intensity.
2. Arduino reads the sensor value through analog pin A0.
3. If the sensor value is below 500, the LED turns ON.
4. Otherwise, the LED turns OFF.
5. The sensor reading is updated every 1 second.

Code

The Arduino program is available in "sketch.ion".

Simulation

The project was developed and tested using the Wokwi Arduino simulator.

Expected Output

- Darkness: LED ON.
- Sufficient light: LED OFF.

Project Status

Completed as a beginner-level Sensor and Actuator project.
