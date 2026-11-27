# Real-Time-Parking-Status-Tracker
# IoT-Based Car Parking Space Detection System

A smart parking solution that detects available parking spaces using ultrasonic sensors and displays real-time availability via LCD and Firebase.

## Features
- Real-time parking space monitoring
- Cloud integration with Firebase
- LCD display for local status
- Mobile accessibility
- Low-cost hardware components

## Hardware Components
- Arduino Nano
- HC-SR04 Ultrasonic Sensors
- NodeMCU (ESP8266)
- 16×2 LCD with I2C module
- Breadboard and jumper wires

## Software Requirements
- Arduino IDE
- Firebase account
- ESP8266 board support package

## Installation
1. Clone this repository
2. Open Arduino sketches in `/src/arduino/`
3. Configure Firebase credentials
4. Upload to hardware

## Circuit Diagram
![Circuit Diagram](docs/images/circuit_diagram.png)

## Contributors
- Sanjoy Kumar Nandi
- Taki Ahammed

## License
This project is licensed under the MIT License.

## Engineering context and validation

Validate ultrasonic sensor spacing, cloud credentials and offline behavior.

[Engineering portfolio](https://jewel3g.github.io). Production readiness is not independently verified.

## Proposed occupancy sensing validation

Define the occupancy state machine, sensor thresholds, hysteresis and debounce. Test adjacent-space interference, sensor occlusion, communication outages and stale status handling. Record detection latency and false occupancy rates using labeled reference events.
