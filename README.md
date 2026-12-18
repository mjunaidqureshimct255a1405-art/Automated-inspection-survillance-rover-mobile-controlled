# Automated Industrial Inspection and Safety Surveillance Rover

A 4th-semester Mechatronics Engineering team project: a working four-wheel mobile prototype designed to support remote visual inspection and basic condition monitoring in difficult-to-access industrial environments.

> **Project record:** This repository documents the physical academic prototype and the work completed on it. The original firmware/source-code files are currently unavailable and are not represented as included here.

## Overview

The rover combines an Arduino Uno-based embedded control setup, an ESP32-CAM visual-surveillance module, environmental and vibration sensors, obstacle-sensing modules, GSM communication, and a motorised four-wheel chassis.

The project explored how a mobile platform could help an operator observe an area and collect basic environmental and vibration-related information without needing to stand directly beside the inspection location.

## Prototype photographs

Prototype photographs will be added to the `images/` directory. They show the component inventory, sensor testing and assembled rover. Until those image files are uploaded, the photographs shared during project documentation are not embedded in this README.

## Hardware used

| Component | Role in the prototype |
|---|---|
| Arduino Uno R3 (ATmega328P) | Main embedded controller |
| ESP32-CAM | Camera-based visual surveillance |
| SG90 servo motor | Horizontal camera movement (pan) |
| SIM900 GSM module | GSM-based communication |
| L298N motor driver | DC motor drive interface |
| HC-SR04 ultrasonic sensor | Distance measurement |
| IR obstacle sensor | Infrared obstacle detection |
| DHT11 | Ambient temperature and humidity sensing |
| Vibration sensor module | Vibration detection |
| Four-wheel chassis and DC motors | Rover mobility |
| Breadboard and jumper wires | Prototype wiring and interconnections |

## Main capabilities demonstrated

- Four-wheel mobile rover prototype.
- Camera-based visual surveillance using ESP32-CAM.
- Horizontal camera positioning using an SG90 servo.
- Distance sensing using an HC-SR04 module.
- IR-based obstacle sensing.
- Ambient temperature and humidity sensing with DHT11.
- Vibration sensing through a vibration sensor module.
- GSM communication using the SIM900 module.
- DC motor control through an L298N driver.

The DHT11 measures ambient temperature and humidity; it should not be interpreted as a direct motor-temperature sensor. The vibration module is documented generically because its exact model number has not yet been confirmed.

## System overview

The Arduino Uno is the main controller in the documented hardware inventory. The rover's sensing, movement, camera and communication modules form the prototype's functional subsystems. The ESP32-CAM provides the visual-surveillance capability, while the servo allows horizontal camera positioning. The sensor modules support basic environmental, vibration and obstacle-related observations.

A detailed pin-to-pin wiring diagram and verified firmware architecture are not included because the original code and complete connection records are not currently available.

## My contribution

This was a team-based academic project. I took a substantial hands-on role in the prototype's hardware development and software implementation, including:

- Hardware assembly and component integration.
- Embedded software implementation and integration.
- Sensor interfacing and prototype bring-up.
- Integration of the camera and horizontal servo mechanism.
- Assembly and testing of the rover prototype.

These points describe my own contribution within the team project; the project is not presented as a solo project.

## Development status and limitations

- **Prototype status:** Working physical college prototype; major intended functions were demonstrated.
- **Original source code:** Currently unavailable.
- **Connection documentation:** Full verified pin mapping is not available.
- **Test data:** Quantitative performance measurements are not currently available in this repository.
- **Industrial deployment:** This was an academic prototype, not a certified industrial inspection or safety system.

## Possible future work

- Reconstruct and independently verify the embedded firmware.
- Publish a complete wiring diagram and subsystem-level architecture.
- Record repeatable sensor tests and measured results.
- Improve vibration-data logging and analysis.
- Investigate a suitable method for direct machine-surface temperature measurement.
- Improve mechanical packaging, power management and reliability.

## Repository contents

- `README.md` — project overview and verified information.
- `hardware/COMPONENTS.md` — hardware inventory and component roles.
- `documentation/SYSTEM_OVERVIEW.md` — system-level description.
- `CONTRIBUTIONS.md` — team context and my contribution.
- `DEVELOPMENT_STATUS.md` — current evidence, limitations and next steps.

---

**Domain:** Mechatronics Engineering · Embedded Systems · Mobile Robotics · Industrial Monitoring  
**Project type:** 4th-semester academic team prototype  
**Status:** Physical prototype completed; documentation in progress
