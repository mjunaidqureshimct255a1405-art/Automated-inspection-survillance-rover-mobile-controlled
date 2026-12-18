# System Overview

## Purpose

The prototype was developed to explore a mobile platform for remote observation and basic sensing in difficult-to-access industrial environments.

## Functional subsystems

### 1. Embedded control
The Arduino Uno R3, based on the ATmega328P, is identified as the main controller in the project hardware inventory.

### 2. Mobility
A four-wheel chassis provides movement. The L298N motor driver is part of the confirmed hardware inventory and interfaces with the rover's DC motors.

### 3. Visual surveillance
The ESP32-CAM provides camera-based visual monitoring. An SG90 servo is used to move the camera horizontally (left and right).

### 4. Sensing
- HC-SR04: distance measurement.
- IR module: obstacle sensing.
- DHT11: ambient temperature and humidity.
- Vibration sensor module: vibration detection.

### 5. Communication
The SIM900 GSM module provides the prototype's GSM communication capability.

## Information not yet available

The original firmware, verified pin assignments, complete wiring diagram, communication protocol details and quantitative test logs are not currently available. Therefore, this document describes the system at a functional level and does not invent low-level implementation details.

## Prototype status

The project reached a working physical college prototype, and its major intended functions were demonstrated. It was an academic prototype and should not be described as a certified or production-ready industrial safety system.
