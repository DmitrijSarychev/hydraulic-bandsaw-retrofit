
# Modular Industrial Controller – Hydraulic Bandsaw Retrofit

![STM32](https://img.shields.io/badge/MCU-STM32F4-blue)
![Language](https://img.shields.io/badge/Language-C-blue)
![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-green)
![Hardware](https://img.shields.io/badge/Hardware-KiCad-orange)
![Year](https://img.shields.io/badge/Developed-2022-lightgrey)
![Status](https://img.shields.io/badge/Status-Operational-brightgreen)

## Project Overview

Design and implementation of a custom modular embedded control system for the restoration of an automatic hydraulic bandsaw following the failure of its original B&R PLC.

The original PLC application was unavailable, making a conventional controller replacement impractical within the project's time and budget constraints.

Instead, I developed a dedicated STM32-based industrial controller, covering the complete engineering process from system architecture and electronic design to firmware development, manufacturing, machine integration and functional testing.

## Key Achievements

- Independently designed and implemented a complete replacement industrial control system.
- Developed three custom PCB designs and a modular architecture with five addressable I/O expansion modules.
- Implemented a multitasking FreeRTOS application with six dedicated tasks.
- Restored automatic and manual hydraulic machine operation.
- Resolved industrial EMI-related communication problems.
- Commissioned in 2022 and still operational as of 2026, based on operator feedback.

<img width="4032" height="3024" alt="PXL_20220420_201826934 MP" src="https://github.com/user-attachments/assets/ffe6dcd8-d5f9-4625-877d-9cdd1b885f6a" />
<img width="4032" height="3024" alt="PXL_20220420_201807002 MP" src="https://github.com/user-attachments/assets/63f8b245-4c31-4ffc-b7cc-0727fbaf324f" />


## Project at a Glance

| Parameter | Description |
|---|---|
| Development year | 2022 |
| Application | Industrial automation |
| Microcontroller | STM32F4 |
| Programming language | C |
| Operating system | FreeRTOS |
| Hardware design | KiCad |
| Custom PCB designs | 3 |
| Installed expansion modules | 5 |
| Communication interfaces | I2C, UART, GPIO |
| Operating modes | Automatic and manual |
| Actuator control | Relay-controlled hydraulic solenoid valves |
| User interface | Alphanumeric LCD and three-button interface |

## Engineering Objectives

- Restore the functionality of the existing industrial machine.
- Replace the failed PLC with a custom embedded control system.
- Retain the existing hydraulic and mechanical infrastructure.
- Implement automatic and manual operating modes.
- Develop a modular and expandable hardware architecture.
- Provide configurable production quantities and machine status monitoring.
- Address fault conditions and machine protection requirements.
- Complete development within limited time and budget constraints.

## System Architecture

The control system consists of a central STM32-based controller and five addressable digital I/O expansion modules.

Communication between the main controller and expansion modules is implemented over an I2C bus. Each module features a three-bit hardware address selector, allowing multiple modules to operate on a shared communication interface.

```mermaid
flowchart TD
    HMI["Operator Interface<br/>Alphanumeric LCD + Buttons"]
    MCU["Main Controller PCB<br/>STM32F4 + FreeRTOS"]
    BUS["I2C Expansion Bus"]
    IN["3 × Digital Input Modules"]
    OUT["2 × Digital Output Modules"]
    SENSORS["Limit Switches<br/>Sensors and Machine Inputs"]
    RELAYS["Relay Interfaces"]
    ACT["Hydraulic Solenoid Valves<br/>Machine Actuators"]

    HMI <-->|UART / GPIO| MCU
    MCU <--> BUS
    BUS <--> IN
    BUS <--> OUT
    SENSORS --> IN
    OUT --> RELAYS
    RELAYS --> ACT
```

*Simplified functional architecture. Independent machine protection circuitry is not represented.*

## Hardware Development

Three dedicated PCB types were designed using KiCad.

### Main Controller Board

The main controller is responsible for:

- Machine control and operating mode management.
- Automatic hydraulic sequencing.
- Communication with expansion modules.
- Operator interface management.
- Machine status and fault monitoring.

### Digital Input Modules

The digital input modules provide interfaces for machine feedback signals, including:

- Mechanical limit switches.
- Hydraulic mechanism position feedback.
- Operator controls.
- Machine status signals.
- Protective interlock monitoring.

Three input modules are installed in the final system.

### Digital Output Modules

The digital output modules provide control signals for relay interfaces operating the machine's hydraulic and electrical actuators.

Two output modules are installed in the final system.

### Modular Expansion Architecture

Both expansion board types use I2C-based digital I/O expanders and configurable hardware addressing.

This architecture reduces the number of microcontroller GPIO connections required and allows the controller to accommodate different I/O configurations without redesigning the main board.

<img width="4032" height="3024" alt="PXL_20220414_065145904 MP" src="https://github.com/user-attachments/assets/0773b737-53c8-475a-a362-a59579f20258" />


## Firmware Architecture

The firmware was developed in C using STM32 HAL and FreeRTOS within STM32CubeIDE.

The application is divided into dedicated tasks responsible for input acquisition, output control, operating mode management, automatic sequencing, manual operation and operator interface updates.

| Task | Responsibility |
|---|---|
| Input | Acquisition of machine input signals |
| Output | Updating actuator control outputs |
| Compute | Operating mode and machine state management |
| Auto | Automatic cutting and feeding sequence |
| Manual | Manual machine operation |
| LCDUpdate | Operator interface and status updates |

The firmware utilizes:

- FreeRTOS task scheduling.
- Semaphore-based synchronization.
- Software timers.
- State-based control logic.
- Sensor-dependent sequence transitions.
- I2C communication with expansion modules.
- UART communication with the operator display.
- Machine fault and status monitoring.

This project was my first practical implementation of FreeRTOS in an industrial embedded system.

## Machine Functionality

The controller restores both automatic and manual operation of the hydraulic bandsaw.

### Automatic Operation

The automatic operating mode coordinates:

- Bandsaw positioning.
- Material clamping and release.
- Hydraulic material feeding.
- Cutting operations.
- Production quantity tracking.
- Machine status and fault monitoring.

The cutting length is determined by the machine's existing mechanically adjustable positioning mechanism.

The operator configures the required production quantity through the LCD and button interface. The controller executes and supervises successive cutting cycles.

### Manual Operation

Manual operation provides individual control of machine functions for setup, positioning and maintenance.

### Operator Interface

The user interface consists of an alphanumeric LCD and three buttons, providing:

- Production quantity configuration.
- Operating parameter adjustment.
- Machine status information.
- Production progress monitoring.
- Fault and diagnostic messages.

## Engineering Challenges

### Electromagnetic Interference

Electromagnetic interference within the industrial environment caused communication reliability problems, particularly affecting the original LCD interface.

The issue was addressed through:

- Replacement of the original I2C display interface with UART.
- Introduction of shielded communication cabling.
- Improvements to equipment grounding.

These modifications improved communication stability and operational reliability.

### Industrial I/O Integration

The project required interfacing low-voltage embedded electronics with existing industrial sensors, relay interfaces and hydraulic actuators.

The modular I/O architecture simplified signal distribution and allowed the controller to accommodate the machine's existing electrical infrastructure.

### Hydraulic Sequence Coordination

Automatic operation required coordination of multiple hydraulic mechanisms using position feedback, timed transitions and machine state information.

The control application was implemented using state-based logic to coordinate the cutting and material feeding process.

### Fault Handling and Functional Testing

A significant portion of development was dedicated to testing machine behavior under different operating conditions.

Testing included normal operation, interrupted sequences, stop conditions, sensor feedback and machine fault scenarios.

## Project Demonstration

The following videos document the implemented controller and restored machine operation.

### Demonstration 1

[![Watch demonstration 1](https://img.youtube.com/vi/XL4qsPYD3E4/hqdefault.jpg)](https://youtu.be/XL4qsPYD3E4)

### Demonstration 2

[![Watch demonstration 2](https://img.youtube.com/vi/e4XWZ0fWs_M/hqdefault.jpg)](https://youtu.be/e4XWZ0fWs_M)

## Results

The project successfully restored the automatic and manual operating capabilities of the existing hydraulic bandsaw.

The completed system demonstrates the practical integration of custom electronic hardware, embedded firmware, industrial I/O, hydraulic control and operator interfaces.

The controller was commissioned in 2022 and remains operational as of 2026, based on subsequent visits and operator feedback.

## My Contribution

I was responsible for the complete development and integration of the replacement control system, including:

- System architecture and requirements definition.
- Electronic circuit design.
- Schematic capture and PCB layout.
- Component selection and procurement.
- PCB manufacturing coordination and assembly.
- Embedded firmware development.
- FreeRTOS application architecture.
- Operator interface implementation.
- Electrical and hydraulic system integration.
- EMI troubleshooting.
- Functional testing and commissioning.

## Retrospective and Future Improvements

This project represents an early milestone in my development as an embedded systems engineer.

With my current engineering experience, I would introduce several improvements to the original design:

### Hardware

- Improved grounding and return-current routing.
- Additional transient voltage and ESD protection.
- Improved connector identification and PCB silkscreen placement.
- More comprehensive electromagnetic compatibility verification.

### Firmware

- More comprehensive communication error handling.
- Watchdog supervision.
- Explicit fault recovery mechanisms.
- Improved separation of hardware abstraction and application logic.
- More structured state-machine implementation.
- Automated software verification where applicable.

### Functional Safety and Compliance

A modern revision would include a formal machinery risk assessment, documented safety requirements, appropriate independent safety functions, systematic verification and applicable compliance testing.

The original project underwent practical functional testing but was not formally certified. Its operational history should not be interpreted as evidence of certified functional safety.

## Technologies and Skills

| Category | Technologies |
|---|---|
| Embedded software | C, STM32 HAL, FreeRTOS, CMSIS-RTOS |
| Microcontrollers | STM32F4, ARM Cortex-M4 |
| Communication | I2C, UART, GPIO |
| Hardware development | KiCad, schematic design, PCB layout |
| Manufacturing | PCB assembly, prototyping |
| Industrial automation | Hydraulic control, digital I/O, relay interfaces |
| Software architecture | Multitasking, state machines, synchronization |
| System integration | Sensor interfacing, actuator control, commissioning |
| Troubleshooting | EMI mitigation, hardware and firmware debugging |
| Development tools | STM32CubeIDE, Git |

---

## Repository Scope

This repository is intended exclusively as an engineering portfolio case study.

Firmware source code, hardware design files and manufacturing documentation are not publicly distributed.

The controller is presented as a historical engineering project, not as a commercially available or certified industrial control product.

All rights reserved.
