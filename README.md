# Smart Campus Asset Access and Usage Logging System
### Raspberry Pi Pico Group Project (ITCAA2)

## 📖 Project Overview

This project aims to design and develop a **Wi-Fi Enabled Smart Campus Asset Access and Usage Logging System** using the **Raspberry Pi Pico**.

The system simulates an RFID-based access control mechanism using **three binary push-buttons**. Authorized users are granted access while unauthorized users are denied. The system provides real-time feedback through LEDs, an LCD display, a buzzer, and a servo motor that simulates an equipment cabinet lock.

Additionally, the system records every access attempt, monitors maintenance thresholds, and transmits access information over Wi-Fi for remote monitoring.

The project is developed as part of the **ITCAA2 Raspberry Pi Computer Architecture Essentials** module.

---

# 🎯 Project Objectives

- Design a binary authentication system
- Build a complete Raspberry Pi Pico hardware prototype
- Develop embedded software for authentication and control
- Record and monitor equipment access
- Implement Wi-Fi communication
- Test and evaluate the complete prototype
- Produce professional engineering documentation

---

# 🛠 Technologies

- Raspberry Pi Pico / Pico W
- MicroPython (or C/C++)
- GPIO Programming
- LCD Display
- Servo Motor
- LEDs
- Push Buttons
- Buzzer
- Breadboard
- Wi-Fi (HTTP / MQTT / Web Server)

---

# 👥 Team Responsibilities

## Member 1 — System Analysis & Documentation Lead

### Main Responsibility
Question 1 – System Requirements & Architecture Design

### Tasks
- 1.1 Problem Analysis
- 1.2 Functional Requirements
- 1.3 System Architecture Diagram
- 1.4 Binary Access Method Justification

### Deliverables
- Problem Analysis
- Functional Requirements
- System Block Diagram
- Binary Authentication Explanation

### Presentation
- Explain the project background
- Explain the system architecture

---

## Member 2 — Hardware & Circuit Engineer

### Main Responsibility
Hardware Prototype Development

### Tasks
- 2.1 Binary Access Input Design
- 2.2 Hardware Construction

### Hardware Components
- Raspberry Pi Pico
- Push Buttons
- LEDs
- LCD Display
- Servo Motor
- Buzzer
- Breadboard & Jumper Wires

### Deliverables
- Wiring Diagram
- Complete Working Circuit
- Hardware Evidence
- Prototype Photographs

### Presentation
- Demonstrate the hardware prototype
- Explain wiring and GPIO connections

---

## Member 3 — Embedded Software Developer

### Main Responsibility
Core Embedded Programming

### Tasks
- 2.3 Servo Lock Implementation
- 2.4 User Feedback System
- 3.1 Authentication Program

### Responsibilities
Develop software for:
- Reading push buttons
- Binary code conversion
- User authentication
- Servo control
- LCD messages
- LED indicators
- Buzzer alerts

### Deliverables
- Main Program
- Well-commented Source Code

### Presentation
- Explain software architecture
- Demonstrate authentication process

---

## Member 4 — Logging & Wi-Fi Developer

### Main Responsibility
Advanced Software Features

### Tasks
- 3.2 Access Logging
- 3.3 Maintenance Warning
- 3.4 Wi-Fi Communication
- 3.5 Task Separation

### Responsibilities
Develop:
- Access logging
- User database
- Maintenance counter
- Wi-Fi dashboard / Web server
- Multithreading or State Machine

### Deliverables
- Access Logs
- Wi-Fi Demonstration
- Maintenance Warning System

### Presentation
- Demonstrate remote monitoring
- Explain logging and Wi-Fi communication

---

## Member 5 — Testing, Evaluation & Project Manager

### Main Responsibility
Final Validation & Project Coordination

### Tasks
- 4.1 Prototype Testing
- 4.2 Evidence Portfolio
- 4.3 Engineering Evaluation
- 4.4 Engineering Logbook
- 4.5 Presentation Slides

### Responsibilities
Prepare:
- Test Cases
- Test Results
- Engineering Evaluation
- Development Logbook
- PowerPoint Presentation
- Final Submission
- Team Rehearsals

### Deliverables
- Test Report
- Engineering Logbook
- Presentation Slides
- Evidence Portfolio

### Presentation
- Present testing results
- Discuss system evaluation
- Deliver project conclusion

---

# 🔄 Development Workflow

The project should be completed **in parallel**, allowing all team members to work simultaneously after agreeing on the system architecture.

### Phase 1 — Planning
All members collaborate to:
- Define GPIO pin assignments
- Assign binary user codes
- Agree on system architecture
- Set up the shared repository

---

### Phase 2 — Parallel Development

| Member | Responsibility |
|---------|----------------|
| Member 1 | Documentation & System Design |
| Member 2 | Hardware Construction |
| Member 3 | Core Programming |
| Member 4 | Logging & Wi-Fi |
| Member 5 | Testing Documentation |

---

### Phase 3 — System Integration

Combine:
- Hardware
- Authentication
- Logging
- Wi-Fi
- Testing

Perform debugging until the prototype is fully operational.

---

### Phase 4 — Testing & Evaluation

Conduct:
- Functional Testing
- Authentication Testing
- Hardware Validation
- Wi-Fi Testing
- Maintenance Warning Testing

Collect all required evidence.

---

### Phase 5 — Final Presentation

Each member presents **their assigned subsystem** while demonstrating a clear understanding of:
- Hardware
- Software
- Testing
- Engineering decisions

---

# 📂 Suggested Repository Structure

```
Smart-Campus-Access-System/
│
├── README.md
├── docs/
│   ├── Problem_Analysis.pdf
│   ├── Functional_Requirements.pdf
│   ├── Architecture_Diagram.png
│   └── Engineering_Report.pdf
│
├── hardware/
│   ├── Wiring_Diagram.png
│   ├── Prototype_Photos/
│   └── GPIO_Assignments.md
│
├── software/
│   ├── authentication.py
│   ├── servo.py
│   ├── logging.py
│   ├── wifi.py
│   └── main.py
│
├── testing/
│   ├── Test_Cases.xlsx
│   ├── Test_Report.pdf
│   └── Evidence/
│
├── presentation/
│   └── Final_Presentation.pptx
│
└── logbook/
    └── Engineering_Logbook.pdf
```

---

# 📅 Suggested Timeline

| Week | Activity |
|------|----------|
| Week 1 | Planning & System Design |
| Week 2 | Hardware Development |
| Week 3 | Core Software Development |
| Week 4 | Logging & Wi-Fi Integration |
| Week 5 | Testing & Debugging |
| Week 6 | Documentation & Evidence Collection |
| Week 7 | Final Presentation & Submission |

---

# 🤝 Collaboration Guidelines

- Hold regular team meetings to discuss progress.
- Commit code and documentation frequently to the shared repository.
- Review each other's work to ensure quality and consistency.
- Keep the engineering logbook updated throughout development.
- Assist teammates during integration and debugging.
- Ensure every member understands their assigned subsystem before the final presentation.

---

# ✅ Project Goal

Deliver a fully functional **Smart Campus Asset Access and Usage Logging System** that demonstrates:

- Secure binary authentication
- Hardware integration
- Embedded programming
- Access logging
- Wi-Fi communication
- Professional engineering documentation
- Successful prototype testing and presentation
