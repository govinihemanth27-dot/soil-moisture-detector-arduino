# Soil Moisture Detector Using Arduino

An Arduino-based soil moisture detector that monitors soil dampness and alerts when plants need watering.

## Components Required
- Arduino Uno (or Nano)
- Soil Moisture Sensor module (capacitive or resistive)
- Jumper wires
- Breadboard
- Buzzer / LED (optional, for alerts)

## Circuit Connections
- **Sensor VCC** → Arduino `5V`
- **Sensor GND** → Arduino `GND`
- **Sensor A0** → Arduino `A0`
- *(Optional)* **LED / Buzzer** → Digital Pin `8` & `GND`

## How to Use
1. Open the `.ino` file in the Arduino IDE.
2. Connect your Arduino board via USB and select the correct **Board** and **Port**.
3. Click **Upload**.
4. Open the **Serial Monitor** (9600 baud) to view live moisture readings.