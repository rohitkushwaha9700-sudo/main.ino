# Task 04: Capstone — Complete IoT System

## Overview
This capstone project integrates all previous milestones into a complete end-to-end IoT system:
- **Sensible Sensor Sampling:** Reads input at a controlled interval without flooding resources.
- **Non-Blocking Execution:** Uses `millis()` timers instead of blocking `delay()` loops so status indication, sensing, actuator control, and network updates run concurrently.
- **Actuator Response:** Drives an output (`actuator`) with a timed hold window when the sensor crosses the configured threshold.
- **Network Connectivity:** Connects over Wi-Fi and publishes JSON telemetry with sensor readings, actuator state, uptime, and signal strength (`RSSI`).

## System Architecture
```text
[Sensor (GPIO 34)] ---> [ESP32 Non-Blocking Loop] ---> [Actuator / Alert (GPIO 25)]
                                |
                                +---> [Heartbeat / Status LED (GPIO 2)]
                                |
                                +---> [Wi-Fi + HTTP JSON Telemetry]
