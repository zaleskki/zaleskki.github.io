# Ship Bridge Access Control System (Raspberry Pi + Facial Recognition)

Engineering thesis project — a biometric access control system designed for the bridge entrance of a seagoing vessel, built on **Raspberry Pi**, **Python**, **OpenCV / face_recognition**, **Flask** and **MySQL**.

> Bachelor of Engineering thesis, Faculty of Navigation, Gdynia Maritime University
> Author: Jakub Załęski · Supervisor: dr hab. inż. Tomasz Neumann, prof. UMG · 2026

## Overview

Traditional access control on ships (mechanical keys, magnetic cards, PIN codes) offers limited security and no remote oversight. This project explores a contactless, biometric alternative: a **face-recognition access control system for the ship's bridge**, designed to run reliably on low-power, resource-constrained hardware suitable for a maritime environment.

The system verifies a crew member's identity from a live camera feed, grants or denies access to the bridge in real time, logs every event, and gives the ship's captain a desktop application to manage the crew database and review activity — including the ability to open the bridge door remotely.

## System Architecture

The system is split into three independent applications that communicate over HTTP:

| Component | Runs on | Responsibility |
|---|---|---|
| **Client** (`client_rpi/`) | Raspberry Pi at the bridge entrance | Captures video, detects faces, sends frames to the server, displays the result on a touchscreen, triggers the door relay |
| **Server** (`server/`) | Central server (Flask) | Runs face recognition against known encodings, queries/updates the database, exposes a REST API |
| **Admin App** (`admin_app/`) | Captain's / administrator's PC (Tkinter) | Add/remove crew members, view and export access logs, remote door control |

```mermaid
sequenceDiagram
    participant RPi as Raspberry Pi (Bridge Entrance)
    participant Server as Flask Server
    participant DB as MySQL Database
    participant Admin as Admin App

    RPi->>RPi: Detect face in camera frame
    RPi->>Server: POST /recognize (base64 image)
    Server->>Server: Extract face encoding
    Server->>DB: Compare against known crew encodings
    DB-->>Server: Match / no match
    Server-->>RPi: JSON result (recognized / unrecognized)
    RPi->>RPi: Show result on touchscreen, unlock door if authorized
    RPi->>Server: POST /log_entry
    Server->>DB: Insert access log

    Admin->>DB: Manage crew, view logs, remote door open
```

## Key Features

- **Real-time face recognition** using `face_recognition` (dlib) against a database of enrolled crew members
- **Client–server architecture** allowing the recognition workload to run centrally rather than on the Raspberry Pi itself
- **Access logging** — every entry attempt (authorized, unauthorized, or guest) is written to the database with a UTC timestamp
- **Admin desktop app** for enrolling crew (capturing a reference photo directly from the app), browsing crew members, reviewing/exporting logs, and opening the door remotely
- **Guest fallback** — unrecognized faces are still saved and logged for later review instead of being silently rejected
- **Fault tolerance** — network loss and device restarts were part of the test plan (see below)

## Screenshots

<table>
<tr>
<td width="33%"><img src="docs/admin_panel_ui.png" alt="Admin panel"/><br/><sub>Administrator panel</sub></td>
<td width="33%"><img src="docs/server_terminal.png" alt="Server running"/><br/><sub>Flask recognition server</sub></td>
<td width="33%"><img src="docs/face_recognition_test.png" alt="Live recognition test"/><br/><sub>Live recognition test on the Raspberry Pi touchscreen</sub></td>
</tr>
</table>

## Tech Stack

`Python` · `OpenCV` · `face_recognition` (dlib) · `Flask` · `MySQL` · `Tkinter` · `Raspberry Pi 5` · `GPIO` (door relay)

## Repository Structure

```
.
├── admin_app/          # Desktop app for the captain / administrator (Tkinter)
│   ├── main_admin.py       # Login window, entry point
│   ├── adminPanel.py       # Main menu (view log / add crew / view crew / open door)
│   ├── addCrewWindow.py    # Enroll a new crew member + capture reference photo
│   ├── viewCrewWindow.py   # Browse crew database
│   ├── viewLogWindow.py    # Browse / export access log
│   └── createDatabase.py   # MySQL schema setup
├── client_rpi/          # Raspberry Pi client at the bridge entrance
│   └── client_rpi.py       # Camera capture, touchscreen UI, server communication
├── server/               # Central recognition & API server
│   └── server.py            # Flask REST API, face matching, database access
├── docs/                 # Screenshots used in this README
└── requirements.txt
```

## Testing & Validation

Since real sea-trial conditions weren't available, the system was validated on a laboratory rig: a Raspberry Pi 5 with a touchscreen as the client, and a PC acting as both server and admin station. Testing covered:

- **Functional testing** — client/server communication, database read/write, UI responsiveness on both apps
- **Recognition accuracy** under varying lighting conditions and with accessories (glasses, hats) — accuracy dropped somewhat under side-lighting but remained reliable in most cases
- **Resilience** to network interruptions and device restarts
- **Cybersecurity risk analysis** of the client–server–database communication

Full methodology and detailed results are in the thesis document linked below.

## Limitations & Future Work

- Recognition currently runs against a single encoding per crew member — multi-angle enrollment would improve robustness
- Communication is not yet secured with TLS in this prototype
- Not yet tested in real maritime conditions (vibration, humidity, variable lighting at sea)

## Full Thesis

The complete engineering thesis (in Polish), including the literature review, full architecture diagrams, and detailed test results, is available here: [`docs/thesis.pdf`](docs/thesis.pdf).

## Author

**Jakub Załęski** — Transport Morski, Faculty of Navigation, Gdynia Maritime University
