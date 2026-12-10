# ESP32 Emergency Rescue Beacon

## Overview
This student prototype explores a compact emergency-alert transmitter using an ESP32 and LoRa communication. The intended concept is to send an identifier and selected sensor readings to a separate receiver for display.

## Problem Statement
In some emergency-response scenarios, a person may need a simple way to send an alert and basic status information to a nearby receiving station.

## Project Objectives
- Build an ESP32-based transmitter prototype.
- Read data from an attached sensor module.
- Provide a manual emergency-alert input.
- Explore LoRa communication with a separate receiver.
- Display received test messages on a dashboard or serial monitor.

## Hardware
| Component | Role |
|---|---|
| ESP32 DevKit V1 | Main controller |
| MAX30102 module | Experimental pulse / SpO₂ sensor interface |
| Ai-Thinker Ra-02 SX1278 | LoRa radio module |
| Push button | Manual alert input |
| Buzzer | Local indication |
| Battery and charging module | Portable power prototype |

## System Flow
1. The ESP32 starts and checks connected modules.
2. The sensor interface is read when available.
3. A button press can request an alert.
4. A message is prepared for wireless transmission.
5. A compatible receiver can display the test message.

## Current Status
**Status: Prototype / development.** Update this section after testing. Do not describe the sensor readings as medically accurate or the prototype as a certified emergency or medical device.

## Add Your Evidence
- `../../assets/photos/` – add your own build photographs.
- `../../assets/circuit-diagrams/` – add your own wiring or block diagrams.
- Add source code in a folder named `src/` when it is ready to share.

## Testing Checklist
- [ ] ESP32 uploads and starts reliably.
- [ ] Sensor is detected on the I²C bus.
- [ ] Button input is detected.
- [ ] LoRa transmitter and receiver exchange a test message.
- [ ] Receiver handles missing or invalid sensor values.
- [ ] Power system is tested safely.
- [ ] Circuit diagram matches the final physical wiring.

## Limitations and Safety
This is an educational prototype only. Do not rely on it for real emergency response, medical diagnosis or treatment. Test radio modules only in accordance with local radio regulations and module requirements.

## Future Improvements
- Improve message validation and error handling.
- Add a clear receiver-side status display.
- Improve enclosure and power management.
- Document range tests under lawful, controlled conditions.
