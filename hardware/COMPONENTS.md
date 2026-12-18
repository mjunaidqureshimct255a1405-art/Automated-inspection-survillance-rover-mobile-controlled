# Hardware Inventory

This inventory reflects the components visible in the project photographs and the additional component details confirmed by the project author.

| Component | Role | Verification note |
|---|---|---|
| Arduino Uno R3 (ATmega328P) | Main embedded controller | Identified in component photograph |
| ESP32-CAM | Visual surveillance | Identified in component photograph |
| SG90 servo motor | Horizontal camera positioning | Confirmed by project author |
| SIM900 GSM module | GSM communication | SIM900 label confirmed by project author and photograph |
| L298N motor driver | DC motor drive interface | Confirmed by project author |
| HC-SR04 ultrasonic sensor | Distance measurement | Identified in component photograph |
| IR obstacle sensor module | Infrared obstacle sensing | Identified in component photograph |
| DHT11 | Ambient temperature and humidity | Identified in component photograph |
| Vibration sensor module | Vibration detection | Exact module model not confirmed |
| Four-wheel chassis and DC motors | Rover mobility | Visible in assembled prototype photographs |
| Breadboard, jumper wires and power components | Prototype interconnection and power | Visible in photographs |

## Important technical notes

- The DHT11 reports ambient temperature and humidity. It is not a direct motor-temperature sensor.
- The ESP32-CAM is documented as a visual-surveillance module. Night-vision capability has not been independently verified.
- The servo mechanism is documented as horizontal (left-right) camera movement only; vertical tilt is not claimed.
- No exact vibration-sensor model or calibrated measurement range is claimed.
- A complete wiring/pin map is not published because the original connection notes are unavailable.
