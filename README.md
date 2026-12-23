# 8086 Microprocessor System

## Project Overview

This project consists of designing a microprocessor-based system using the Intel 8086 microprocessor. The project was developed in EasyEDA as part of the Microprocessors course (2025–2026).

The system includes memory modules, serial and parallel communication interfaces, and several input/output devices.

## Project Requirements

The designed microsystem includes the following components:

- Intel 8086 microprocessor as the central processing unit.
- 64 KB EPROM memory using 27C2048 circuits.
- 32 KB SRAM memory using 62512 circuits.
- 8251 serial interface.
- 8255 parallel interface.
- A mini-keyboard with 9 contacts.
- 10 LEDs.
- A 4-digit 7-segment display module.

## I/O Address Configuration

The peripheral interfaces use the following address ranges:

| Interface | Address range | Selection |
|---|---|---|
| 8251 (Serial) | 0CF0H–0CF2H | S1 |
| 8251 (Serial) | 0DF0H–0DF2H | S1 |
| 8255 (Parallel) | 0D50H–0D56H | S2 |
| 8255 (Parallel) | 0B50H–0B56H | S2 |

The active address range for each interface depends on the position of its corresponding switch.

## Project Structure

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
│   └── Original EasyEDA project files
│
└── README.md
```

## Tools Used

- **EasyEDA** – Schematic design and electronic circuit development.
- **Intel 8086** – Main microprocessor.

## Project Files

This repository contains:

- PDF file with the electrical schematics.
- PDF file with the project documentation.
- Original EasyEDA project files.

## Project Status

Developed as an academic project for the Microprocessors course, 2026–2027.
