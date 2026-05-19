# ESP32-Based Sensor Monitoring and Fault Alert PCB using EasyEDA Pro

## Project Overview

This project is a custom PCB design for an ESP32-based sensor monitoring and fault alert system. The PCB was designed using EasyEDA Pro Online and is based on my previous embedded sensor monitoring simulation project.

The board is designed to read an analogue sensor signal through an ESP32 ADC pin and provide visual and audible status indication using LEDs and a buzzer.

This project demonstrates schematic design, PCB layout, 2-layer PCB routing, sensor interface design, buzzer driver circuit design, test point placement, mounting hole placement, BOM generation, DRC verification, and 3D PCB visualisation.

## Tools Used

- EasyEDA Pro Online
- ESP32 DevKit
- PCB schematic design
- PCB layout design
- 2-layer PCB routing
- BOM generation
- DRC verification
- 3D PCB viewer

## Key Features

- ESP32 DevKit-based PCB design
- 5V power input through screw terminal connector
- 3.3V sensor connector for safe ESP32 ADC input
- Sensor signal routed to ESP32 IO34 ADC pin
- Green LED for NORMAL status
- Yellow LED for WARNING status
- Red LED for FAULT status
- Buzzer driver circuit using 2N2222 NPN transistor
- Flyback diode protection for buzzer driver circuit
- Test points for 5V, 3.3V, GND, and sensor signal
- Four mounting holes for mechanical support
- DRC completed with zero errors
- 3D PCB view generated for documentation

## System Concept

```text
Sensor Input
     ↓
ESP32 ADC
     ↓
Threshold Detection Logic
     ↓
Status LEDs
     ↓
Buzzer Fault Alert
```

## PCB Design Blocks

| Block | Description |
|---|---|
| ESP32 DevKit | Main controller for reading sensor input and controlling outputs |
| Power Input | 5V input through 2-pin screw terminal |
| Sensor Connector | 3-pin connector for 3.3V, sensor signal, and GND |
| Status LEDs | Green, yellow, and red LEDs for system status indication |
| Buzzer Driver | 2N2222 transistor-based buzzer control circuit |
| Test Points | Measurement points for debugging and validation |
| Mounting Holes | Mechanical mounting support for PCB installation |

## Pin Mapping

| Function | ESP32 Pin |
|---|---|
| Sensor Signal | IO34 |
| Green LED / NORMAL | IO25 |
| Yellow LED / WARNING | IO26 |
| Red LED / FAULT | IO27 |
| Buzzer Control | IO14 |
| 5V Input | 5V Pin |
| 3.3V Sensor Supply | 3V3 Pin |
| Ground | GND |

## Main Components

| Component | Purpose |
|---|---|
| ESP32 DevKit | Main microcontroller module |
| 2-pin screw terminal | 5V power input |
| 3-pin screw terminal/header | Sensor connector |
| Green LED | NORMAL indicator |
| Yellow LED | WARNING indicator |
| Red LED | FAULT indicator |
| 330Ω resistors | LED current limiting |
| Buzzer | Audible fault alert |
| 2N2222 transistor | Buzzer driver |
| 1kΩ resistor | Transistor base resistor |
| 1N4148 diode | Buzzer driver protection |
| Test points | Hardware debugging and measurement |
| Mounting holes | Mechanical PCB support |

## Project Structure

```text
esp32_sensor_fault_alert_pcb
│
├── README.md
├── images
│   ├── schematic.png
│   ├── pcb_layout.png
│   ├── pcb_3d_top.png
│   ├── pcb_3d_bottom.png
│   └── drc_zero_errors.png
├── bom
│   └── esp32_sensor_fault_alert_bom.csv
├── easyeda_files
│   ├── esp32_sensor_fault_alert_schematic.esch
│   └── esp32_sensor_fault_alert_pcb_layout.epcb
└── docs
    └── esp32_sensor_fault_alert_pcb_project_report.pdf
```

## Schematic

The schematic includes the ESP32 DevKit, 5V power input, 3.3V sensor connector, LED indicator circuits, buzzer driver circuit, diode protection, and test points.

![Schematic](images/schematic.png)

## PCB Layout

The PCB layout was arranged with the ESP32 DevKit at the centre, power input connector on the edge, sensor connector near the top, status LEDs at the top, buzzer driver section at the bottom, and mounting holes in the corners.

![PCB Layout](images/pcb_layout.png)

## 3D PCB View

The 3D view shows the final PCB design with component placement, board outline, connectors, LEDs, buzzer, and mounting holes.

![3D PCB Top View](images/pcb_3d_top.png)

![3D PCB Bottom View](images/pcb_3d_bottom.png)

## DRC Verification

Design Rule Check was completed successfully with zero errors.

![DRC Zero Errors](images/drc_zero_errors.png)

## Bill of Materials

The Bill of Materials is available here:

- [ESP32 Sensor Fault Alert BOM](bom/esp32_sensor_fault_alert_bom.csv)

## EasyEDA Project Files

The EasyEDA source files are included here:

- [Schematic Source File](easyeda_files/esp32_sensor_fault_alert_schematic.esch)
- [PCB Layout Source File](easyeda_files/esp32_sensor_fault_alert_pcb_layout.epcb)

## Project Report

A detailed PCB design report is available here:

- [Project Report PDF](docs/esp32_sensor_fault_alert_pcb_project_report.pdf)

## Design Explanation

The board uses a 5V input connector to power the ESP32 DevKit through its 5V pin. The ESP32 provides a 3.3V rail for the sensor connector, which helps keep the sensor signal within a safe voltage range for the ESP32 ADC input.

The sensor signal is routed to ESP32 IO34, which is suitable for analogue input. Three GPIO pins are used to control status LEDs through current-limiting resistors:

```text
IO25 → Green LED
IO26 → Yellow LED
IO27 → Red LED
```

The buzzer is controlled using a 2N2222 NPN transistor driver instead of connecting the buzzer directly to the ESP32 GPIO pin. This is better hardware design practice because the ESP32 only provides a low-current control signal while the buzzer is powered from the 5V rail.

A diode is included for buzzer driver protection, and test points are added for 5V, 3.3V, GND, and sensor signal measurement during debugging.

## Design Verification

The PCB was checked using EasyEDA Pro DRC.

Verification completed:

```text
Fatal Errors: 0
Errors: 0
Connection Errors: 0
```

This confirms that the routed PCB layout has no remaining design rule or connection errors.

## What I Learned

- Creating a schematic in EasyEDA Pro
- Selecting components with symbols, footprints, and 3D models
- Designing an ESP32-based sensor interface PCB
- Routing 5V, 3.3V, GND, and signal traces
- Using a transistor driver for buzzer control
- Adding flyback diode protection
- Adding test points for hardware debugging
- Placing mounting holes for mechanical design
- Running DRC checks and fixing connection errors
- Generating PCB layout and 3D design screenshots
- Creating BOM documentation for a PCB project

## Future Improvements

- Replace the sensor connector with a real temperature sensor footprint
- Add onboard voltage regulation
- Add reverse polarity protection
- Add fuse or resettable polyfuse for input protection
- Add OLED display connector
- Add programming/debug header
- Manufacture and physically test the PCB
- Create firmware for the ESP32 hardware version