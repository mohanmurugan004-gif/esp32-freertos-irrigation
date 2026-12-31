# ESP32 FreeRTOS Smart Irrigation System

## Project Overview

This project demonstrates an automated smart irrigation system using an ESP32 microcontroller and FreeRTOS (Real-Time Operating System).

The system monitors soil moisture levels using an analog input (potentiometer simulation) and automatically controls a water pump output (represented by an LED). It also supports manual pump control using a push button.

The project demonstrates multitasking and real-time synchronization concepts using FreeRTOS.

## Technologies Used

- ESP32 Microcontroller
- Embedded C / C++
- FreeRTOS
- Arduino Framework
- Wokwi Simulator

## Hardware Components

| Component | ESP32 GPIO |
|---|---|
| Soil Moisture Sensor (Potentiometer) | GPIO 34 |
| Water Pump (LED Simulation) | GPIO 2 |
| Push Button | GPIO 4 |
| 220Ω Resistor | LED connection |

## System Features

- Automatic irrigation based on soil moisture readings.
- Manual pump control using a push button.
- Two FreeRTOS tasks with different priorities.
- Queue communication between sensor and pump tasks.
- Binary semaphore for button interrupt handling.
- Mutex for protecting serial communication.
- Hysteresis-based pump control to avoid frequent switching.

## Working Principle

1. The sensor task reads the analog moisture value every second.
2. The analog reading is converted into a percentage.
3. The sensor task sends the moisture value to the pump task through a FreeRTOS queue.
4. The pump task checks the moisture level and controls the pump output.
5. A push button toggles manual mode through an interrupt and binary semaphore.

### Pump Control Logic

| Soil Moisture | Pump Status |
|---|---|
| Below 35% | ON |
| Between 35% and 55% | Maintains previous automatic state |
| Above 55% | OFF |

Manual mode forces the pump output ON.

## FreeRTOS Concepts Implemented

- **Task Management:** Separate sensor monitoring and pump control tasks.
- **Queue:** Transfers sensor readings between tasks.
- **Binary Semaphore:** Signals button interrupts to the pump task.
- **Mutex:** Prevents simultaneous access to serial communication.
- **Task Priority:** Pump control task has a higher priority than the sensor task.

## Project Structure

```text
ESP32-FreeRTOS-Smart-Irrigation/
│
├── sketch.ino
├── diagram.json
└── README.md
```

## Simulation

This project can be simulated using the Wokwi online simulator.

1. Visit https://wokwi.com/
2. Create a new ESP32 Arduino project.
3. Copy the source code from `sketch.ino`.
4. Configure the circuit using `diagram.json`.
5. Start the simulation.
6. Adjust the potentiometer to simulate different soil moisture levels.
7. Press the button to toggle manual mode.

## Learning Outcomes

- Understanding ESP32 microcontroller programming.
- Practical implementation of FreeRTOS multitasking.
- Inter-task communication and synchronization.
- GPIO configuration and interrupt handling.
- Sensor interfacing and automated control logic.

## Author

**Mohanraj M**

B.E. Electronics and Communication Engineering | 2026 Graduate

Interested in Embedded Systems, Firmware Development and IoT.

- GitHub: [Add your GitHub profile link]
- LinkedIn: https://linkedin.com/in/Mohanraj-m-embedded
- Email: mohanmurugan004@gmail.com
