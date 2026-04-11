# Automatic Public/Private Parking Management System

A digital logic-based Parking Management System designed to optimize parking space usage and enhance security using **7400 series ICs**, without any microcontrollers.

## Overview

With increasing vehicle density and limited parking spaces, efficient parking management has become essential. This project implements a **dual-mode parking system**:
- **Private Mode** – Secure, password-based access
- **Public Mode** – Automated parking slot management with real-time display
The system is fully hardware-based, built using **combinational and sequential digital circuits**.

![IMG_20250406_141330](https://github.com/user-attachments/assets/5c70d98c-5cbb-4b8c-8e54-d3d17069b38c)


## Features
- Password-protected entry system (Private Mode)
- Buzzer alert after multiple incorrect attempts
- Automatic vehicle detection using IR sensors
- Real-time parking slot display using 7-segment display
- Mode switching using multiplexer (Public ↔ Private)
- Fully automated operation

## Working Principle
### Private Mode
- User enters a 4-bit password
- Password is stored in a register
- XOR-based comparator checks correctness
- After 3 wrong attempts → buzzer is triggered
### Public Mode
- IR sensors detect vehicle entry/exit
- BCD Up/Down counter updates available slots
- 7-segment display shows real-time availability
- Entry is blocked when parking is full

## Circuit Diagram
![WhatsApp Image 2026-04-11 at 5 26 14 PM](https://github.com/user-attachments/assets/38afd4cd-7b28-4a12-a45d-e61d43b6fe29)

## Components Used

- IC7408 (AND Gate)
- IC7473 (JK Flip-Flop)
- IC7474 (D Flip-Flop)
- IC7425
- IC7486 (XOR Gate)
- IC7495 (Shift Register)
- IC7447 (7-Segment Decoder)
- IC7432 (OR Gate)
- IC74157 (Multiplexer)
- IC74193 (Up/Down Counter)
- IC7414 (Schmitt Trigger)
- IR Sensors (x2)
- 7-Segment Display
- Buzzer
- LEDs
- Push Buttons
- Resistors & Capacitors

## System Architecture

- Password Lock System (Register + Comparator + Counter)
- Parking Slot Counter (BCD Counter + Sensors)
- Control Unit (MUX for mode selection)

## Team Members

- Rashid Rahman T P  
- Richu Mathew Shaji  
- Rishal Mohammad  

## License

This project is developed for **educational and academic purposes only**.

## Documentation
Detailed information about the system design, circuit diagrams, working principles, and implementation can be found in the ParkingManagement_Report.pdf included in this repository.
