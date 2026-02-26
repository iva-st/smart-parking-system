# Smart Parking System with Automatic Barrier

## Project Description
This project implements a **smart parking system** using Arduino, ultrasonic sensors, and a servo motor to automatically control a parking barrier.

The system detects vehicles entering and leaving the parking area and updates the number of available parking spaces in real time. Based on vehicle detection, the barrier automatically opens or closes while LED indicators display the parking status.

## System Features
- Automatic parking barrier control
- Vehicle detection using ultrasonic sensors
- Entry and exit monitoring
- Real-time parking space counting
- LED status indication
- Automatic ramp opening and closing

## Hardware Components
- Arduino board
- Servo motor (barrier/ramp control)
- 2× Ultrasonic sensors (HC-SR04)
- Red LED (parking closed)
- Green LED (parking open)
- Resistors and jumper wires
- Power supply

## How It Works
1. Ultrasonic sensors detect vehicle presence at the entrance and exit.
2. The system determines whether a vehicle is entering or leaving.
3. The number of available parking spaces is updated.
4. The servo motor raises the barrier when a vehicle is detected.
5. LED indicators show system status:
   -  Red LED – Barrier closed
   -  Green LED – Barrier open
6. When no vehicle is detected, the barrier automatically closes.

## Project Structure
├── parking-project.ino
└── README.md
