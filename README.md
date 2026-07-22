<div align="center">

# Photon

*A networked laser tag management and gameplay system.*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-GUI-FFB000?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Psycopg2](https://img.shields.io/badge/Psycopg2-Driver-336791?style=for-the-badge)
![UDP Sockets](https://img.shields.io/badge/UDP-Networking-00599C?style=for-the-badge)
![Playsound](https://img.shields.io/badge/Playsound-Audio-8A2BE2?style=for-the-badge)

</div>

---

## Overview

Photon is a desktop application developed to manage and operate a multiplayer laser tag game. It provides an interface for player registration, real-time score tracking, gameplay management, and network communication between laser tag equipment.

The project emphasizes modular software design, networking, database integration, and real-time event processing.

Originally developed as a semester-long software engineering project at the University of Arkansas, Photon continues to serve as a demonstration of collaborative software development and systems integration.

---

## Features

- Player registration interface
- Splash screen and game setup
- Real-time gameplay screen
- UDP networking for equipment communication
- PostgreSQL database integration
- Live score updates
- Countdown gameplay timer
- Random music playback
- Friendly-fire and base-hit detection
- Multiple network configuration support
- Modular screen-based architecture

---

## Technologies

- Python
- Tkinter
- PostgreSQL
- Psycopg2
- UDP Sockets
- Playsound

---

## Architecture

Photon follows a modular architecture where each major application screen is separated into its own module while the main application remains lightweight. This organization improves maintainability, debugging, and future feature development. :contentReference[oaicite:1]{index=1}

Major components include:

- Splash Screen
- Player Entry
- Action Screen
- Database Layer
- Networking Layer
- Audio System
- Game Logic

---

## Gameplay Features

The application supports:

- Player registration
- Automatic equipment communication
- Six-minute timed matches
- Real-time score updates
- Friendly fire handling
- Base hit detection
- Music synchronized with gameplay
- Automatic game start and end events

These capabilities were developed incrementally across multiple development sprints. :contentReference[oaicite:2]{index=2}

---

## Building

```bash
git clone https://github.com/msenetho/photon-project.git
cd photon-project
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python main.py
```

---

## Project Timeline

### Sprint 1
- Project architecture
- Team workflow
- Screen organization

### Sprint 2
- Player registration
- Database integration
- UDP communication
- Equipment networking

### Sprint 3
- Gameplay screen
- Countdown timer
- Game controls

### Sprint 4
- Music system
- Live scoring
- Hit detection
- Base scoring
- Traffic generator integration

---

## Contributors

Developed by Team 6

- Sebastian Cabrera
- Evan Gassaway
- Adam Wilson
- Matthew Senetho

---

## Background

Photon was created as part of a University of Arkansas software engineering course. The project challenged our team to design and implement a complete laser tag management system while practicing agile development, sprint planning, networking, database integration, and collaborative software engineering. :contentReference[oaicite:3]{index=3}

---

## License

MIT License
