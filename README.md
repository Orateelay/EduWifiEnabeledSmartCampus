# Smart Campus Asset Access and Usage Logging System

An embedded access-control and asset-monitoring system designed for the Eduvos Facilities Department, addressing gaps in laboratory equipment security, audit logging, user identification, maintenance scheduling, and centralised monitoring.

## Overview

The system simulates RFID-style authentication using binary push-button input processed by a Raspberry Pi Pico. It controls physical access to equipment cabinets within predefined laboratory hours, logs every access attempt to a remote dashboard, and pushes wireless maintenance notifications based on equipment performance metrics.

## Background: Operational Problems Addressed

The system was developed in response to five operational problems identified in the Facilities Department:

1. **Inadequate time-based physical access control** — no restricted-access mechanism or keycard/card-based access point exists along the laboratory perimeter, leaving equipment vulnerable to theft, vandalism, and misuse.
2. **Absent automated audit access record system** — no digital record of who accessed equipment, when, or how often, weakening accountability and post-incident investigation.
3. **Poor categorical user identification** — no automated way to distinguish authorised from unauthorised personnel; reliance on human judgement and lack of RBAC/RUBAC mechanisms.
4. **Reactive maintenance procedures** — equipment is only serviced after major faults occur, with no predictive/preventive maintenance scheduling.
5. **Inefficient centralised monitoring and feedback** — lab managers lack a simple automated system for monitoring access and receiving real-time alerts.

## Functional Requirements

### 1. Simulated RFID Authentication
- Each user is assigned a unique binary access code entered via push buttons.
- The Raspberry Pi Pico verifies the code against a stored database of authorised binary codes and user details (e.g. student number).
- Authorised codes grant access; invalid or unregistered codes are detected and blocked.

### 2. Real-Time Visual and Audio Feedback
- **LEDs:** green = access approved, red = access denied.
- **Buzzer:** long tone = access approved, intermittent tone = access denied.

### 3. Access Event Logging
Every access attempt is recorded to a remote dashboard, capturing:
- Log number
- Unique binary user access code
- User type (Student, Lecturer, Unknown)
- Result (Access Granted / Access Denied)
- Time of access attempt
- Number of access attempts

### 4. Wireless Equipment Monitoring and Maintenance Notifications
- Usage and performance metrics are uploaded wirelessly to a remote dashboard after each practical session.
- Rule-based notifications trigger when metrics fall outside optimal thresholds (e.g. uptime below 99.9%, latency above 100 ms, abnormal power draw), alerting lab managers to a specific cabinet.
- This approach targets measurable improvements: 20–35% reduction in downtime, 10–28% reduction in maintenance costs, and 8–15% reduction in fault rate.

### 5. Time-Restricted Cabinet Access Control
- Successful authentication triggers the Raspberry Pi Pico to activate a servo lock, unlocking the cabinet only within authorised laboratory hours.
- Authentication attempts outside authorised hours trigger a dashboard alert; the servo lock remains engaged until the timeframe is valid or a root user (lab manager) acknowledges and disables the alert.

## System Architecture

The system architecture is documented as a labelled block diagram (produced in draw.io) showing the major components: the binary input interface, Raspberry Pi Pico controller, servo lock, LED/buzzer feedback, and the remote monitoring dashboard.

## Binary Access Method

### Binary Representation
Push buttons produce digital high/low states represented as binary 1s and 0s. This binary pattern acts as a simulated RFID identifier, read by the Raspberry Pi Pico through its GPIO pins.

### User Identification
The entered binary input is checked against a fixed binary access value stored in the Pico's memory. A match identifies the user against the authorised list.

### Access Validation
Access is granted only if the binary code:
1. Exists in the authorised user list, **AND**
2. Falls within the predetermined laboratory open timeframe.

**On valid access:**
- Servo motor unlocks the cabinet
- Green LED illuminates
- LCD displays "Access Granted: Welcome User [code]"
- Buzzer sounds a long (3-second) tone
- Event logged as "Access Authorised" with user ID and timestamp

**On invalid access:**
- Cabinet remains locked
- Red LED illuminates
- Buzzer alerts intermittently (1s on / 1s off)
- LCD displays "Access Unauthorised"
- Failed attempt is logged

### Advantages of the Binary Approach
- Low implementation cost and energy-efficient due to widely available, low-power hardware.
- Modular design allows for scalability.
- With 3 buttons, there are 2³ = 8 possible combinations — a limited keyspace, meaning codes can collide or be shared across users.

## Hardware Components

| Component | Role |
|---|---|
| Raspberry Pi Pico | Core controller — reads binary input, validates access, drives outputs |
| Push buttons (x3) | Binary code entry (simulated RFID) |
| Servo motor/lock | Physical cabinet locking mechanism |
| LEDs (green/red) | Visual access status feedback |
| Buzzer | Audio access status feedback |
| LCD display | Status/message output |
| Remote dashboard | Centralised logging, monitoring, and maintenance alerts |

## References

Key sources informing the design (full list in project documentation): Eskom Cybersecurity Standard for Operational Technology (2016); Ahmad, Saad & Mohaisen (2019) on secure audit logs; Bhandare & Kheman (2021) on RFID/Raspberry Pi access control; Popa et al. (2026) on RFID access control with data-integrity verification; Abdulrazzq, Sajid & Hasan (2024) on AI-driven predictive maintenance; Gurnita et al. (2026) on RFID-based preventive maintenance in university labs.

---
*Diagram produced using draw.io.*
