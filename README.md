# Smart Fire Extinguisher Using Cisco Packet Tracer

## Project Overview

An IoT-based fire safety simulation developed using Cisco Packet Tracer. The system uses simulated smoke to detect potential fire conditions and demonstrate automatic safety responses.

## Features

- Smoke detection
- Automatic fire sprinkler activation
- Siren alerts
- IoT device monitoring
- Door and window control
- Smart home integration

## Components Used

- Smoke Detector
- Fire Sprinkler
- Siren
- Home Gateway
- Door and Window
- Blower Fan
- Tablet PC

## Working Principle

1. Simulated smoke is detected by the smoke sensor.
2. The home gateway monitors the sensor condition.
3. The sprinkler activates when the configured smoke condition is met.
4. The siren provides an alert.
5. Device status can be monitored through the IoT interface.

## Simulation Screenshot

!https://github.com/theerthalapavan720-code/smart-fire-extinguisher-cisco-packet-tracer/commit/f8cedb8e99076154341346f2bf04aeade8f22fdf


## Project Files

- fire extinguisher.pkt — Cisco Packet Tracer project
- simulation.png — Simulation screenshot
- README.md — Project documentation

## Software Required

- Cisco Packet Tracer

## How to Run

1. Open Cisco Packet Tracer.
2. Open `fire extinguisher.pkt`.
3. Observe the smoke detector and IoT devices.
4. Simulate smoke to observe the configured response.

## Note

This is an educational simulation using smoke to represent potential fire conditions.

## Skills Demonstrated

- Internet of Things (IoT)
- Cisco Packet Tracer
- Smart Home Automation
- Sensor Monitoring
- Automated Safety Systems
- ## Smoke Detection and Device Control

| Device | Normal (S < 0.10) | Warning (0.10 ≤ S < 0.15) | Emergency (S ≥ 0.15) |
|--------|-------------------|--------------------------|-----------------------|
| Fan | OFF | LOW | HIGH |
| Garage Gate | CLOSED | CLOSED | OPEN |
| Window | CLOSED | CLOSED | OPEN |
| Siren | OFF | OFF | ON |
| Sprinkler | OFF | OFF | ON |

## Operating Modes

- **Normal:** All active devices remain OFF, and the gate and window stay closed.
- **Warning:** The fan runs at LOW speed.
- **Emergency:** The fan runs at HIGH speed, the gate and window open, the siren activates, and the sprinkler turns ON.

S represents the simulated smoke sensor level.
