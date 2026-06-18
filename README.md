# Smart Car Parking System 🚗

## Project Overview

This project is a **Smart Car Parking System** developed using **8086 Assembly Language (EMU8086)** integrated with **Arduino Uno hardware components**.

The system simulates and controls a parking environment where cars can enter and leave automatically while monitoring parking slot availability in real time.

The project combines **low-level programming concepts**, **microprocessor communication**, and **hardware implementation** to create an automated parking management system.

---

## Project Idea

The goal of this project is to develop a smart parking system that:

* Detects parking slot occupancy using IR sensors
* Controls entrance and exit gates automatically using servo motors
* Displays available parking slots on an LCD screen
* Uses LEDs to indicate free or occupied parking spaces
* Activates a buzzer alert when parking is full
* Integrates Arduino hardware with Assembly code simulation on EMU8086

---

## Features

✅ Automatic entrance gate control
✅ Automatic exit gate control
✅ Parking slot detection using IR sensors
✅ LCD display showing available spaces
✅ LED indicators for parking slot availability
✅ Servo motor control for gate movement
✅ Buzzer alert when parking becomes full
✅ Arduino hardware integration
✅ Assembly language simulation using EMU8086
✅ Real-time parking monitoring system

---

## Technologies Used

### Software

* EMU8086
* Arduino IDE
* Tinkercad
* Visual Studio Code
* Git
* GitHub

### Programming Languages

* Assembly Language (8086)
* Arduino C/C++

---

## Hardware Components

* Arduino Uno
* IR Sensors
* Servo Motors
* LEDs
* LCD Display (16x2)
* Buzzer
* Bluetooth Module HC-05
* Voltage Regulator
* Resistors

---

## Project Structure

```bash
Smart-Car-Parking-System/

│
├── Arduino_Code/
│   └── smart_parking.ino
│
├── Assembly_Code/
│   └── parking.asm
│
├── Documentation/
│   └── CO Documentation.docx
│
├── Presentation/
│   └── Smart Parking.pptx
│
├── Images/
│   ├── hardware-setup.jpg
│   └── tinkercad-design.png
│
├── Videos/
│   └── smart-parking-demo.mp4
│
└── README.md
```

---

## System Workflow

The system works according to the following process:

1. Car approaches the entrance gate
2. Entrance IR sensor detects the vehicle
3. Servo motor opens the entrance gate
4. Driver selects a parking slot
5. IR sensors check whether the slot is free
6. If available, the slot becomes occupied
7. LED indicators update slot status
8. LCD displays remaining free parking spaces
9. If parking is full, buzzer alert activates
10. Exit gate opens automatically when vehicle leaves
11. Slot status updates again after exit

---

## Arduino Implementation

The Arduino code controls the physical hardware components.

Functions include:

* Reading IR sensors continuously
* Detecting occupied and empty parking slots
* Updating LED indicators
* Opening and closing servo-controlled gates
* Updating LCD display with free parking spaces
* Activating buzzer when parking is full

---

## Assembly Implementation

The Assembly code simulates the parking logic using **EMU8086**.

Functions include:

* Displaying a menu for user input
* Handling car entry and exit
* Opening and closing gates through I/O ports
* Updating parking slot status
* Displaying parking slot occupancy
* Running continuously until user exits the program

Commands:

* **E** → Enter Parking
* **L** → Leave Parking
* **Q** → Quit Program

---

## Hardware Setup

Project hardware configuration:

![Hardware Setup](Images/hardware-setup.jpg)

---

## Tinkercad Circuit Design

Circuit simulation design created using Tinkercad:

![Tinkercad Design](Images/tinkercad-design.png)

---

## Documentation

The complete project documentation is included in:

`Documentation/CO Documentation.docx`

It contains:

* Project overview
* System theory
* Arduino code explanation
* Assembly code explanation
* Hardware configuration
* Component details
* Tinkercad design

---

## Presentation

Project presentation slides are included in:

`Presentation/Smart Parking.pptx`

The presentation covers:

* Project idea
* Hardware implementation
* Arduino implementation
* Assembly implementation
* System comparison
* Final demonstration

---

## Demo Video

A complete demonstration of the project working in real time can be found here:

[Watch Project Demo](Videos/smart-parking-demo.mp4)

The demo shows:

* Car detection using sensors
* Gate opening and closing
* Parking slot occupancy detection
* LED status updates
* LCD display updates
* Full parking alert system

---

## How to Run the Project

### Assembly Part

1. Open EMU8086
2. Load `parking.asm`
3. Run the assembly program
4. Use keyboard input:

   * E → Enter
   * L → Leave
   * Q → Quit

### Arduino Part

1. Open Arduino IDE
2. Load `smart_parking.ino`
3. Connect Arduino Uno hardware components
4. Upload the code to Arduino
5. Start the hardware simulation

---

## Future Improvements

Possible future upgrades include:

* Mobile application integration
* Online parking reservation system
* Cloud monitoring system
* Camera-based vehicle detection
* Number plate recognition
* IoT remote monitoring dashboard

---

## Project Summary

This project demonstrates how low-level programming and hardware integration can be combined to solve real-world parking management problems.

It provides an automated and efficient parking solution using Assembly language and Arduino hardware communication.
