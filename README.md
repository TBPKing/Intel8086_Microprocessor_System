# 8086 Microprocessor System

## Overview

This project involves the design and implementation of a microprocessor-based system using the Intel 8086 processor. The circuit was designed in EasyEDA as part of the Microprocessors course.

The system includes memory modules, programmable interface circuits and input/output devices.

## System Architecture

The project is organized into four main schematic sections:

- **CPU and Bus** – Intel 8086 microprocessor and system bus connections.
- **Memory** – EPROM and SRAM memory circuits.
- **Peripheral Interfaces** – 8251 USART and 8255 Programmable Peripheral Interface.
- **Input/Output** – Keypad, LEDs and 7-segment displays.

## Main Components

| Component | Description |
|---|---|
| Intel 8086 | 16-bit microprocessor |
| 27C2048 | EPROM memory |
| 62512 | SRAM memory |
| 8251 | Programmable communication interface (USART) |
| 8255 | Programmable peripheral interface (PPI) |
| Keypad | User input |
| LEDs | Visual output |
| 7-segment displays | Numeric output |

## Address Configuration

The project includes the following I/O address configurations:

- **8251:** 0CF0H–0CF2H or 0DF0H–0DF2H, selected using switch S1.
- **8255:** 0D50H or 0B50H.

The address lines A0–A13 are connected, while A14 and A15 are tied to GND, according to the project requirements.

## Repository Structure

```text
8086-Microprocessor-System/
│
├── schematics/
│   └── 8086_System_Schematics.pdf
│
├── documentation/
│   └── 8086_System_Documentation.pdf
│
├── easyeda-files/
│   └── Original project files
│
└── README.md
```

## Tools Used

- EasyEDA – Electronic circuit design and schematic capture.
- Intel 8086 – Microprocessor architecture.

## Project Documentation

The repository includes:
- Complete electrical schematics in PDF format.
- Project documentation describing the design.
- Original EasyEDA project files.

## Project Status

The project was developed as part of the Microprocessors course (2026–2027).
