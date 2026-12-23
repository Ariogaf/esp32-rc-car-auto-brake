# ESP32 RC Car with Auto Brake

Bluetooth-controlled RC car that stops moving forward when an obstacle is close.

## Components
ESP32 DevKit, HC-SR04, L298N, 2WD chassis, 4x AA batteries, 1k & 2k ohm resistors

## Wiring
- HC-SR04: VCC → VIN, GND → GND, Trig → D13, Echo → 1k → D25 (2k from D25 to GND)
- L298N: IN1–IN4 → GPIO 26, 27, 32, 33

## Usage
Upload with Arduino IDE (ESP32 Dev Module), pair with "MobilRC",
then send F/B/L/R/S from Serial Bluetooth Terminal.