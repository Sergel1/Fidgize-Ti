# FIDGIEZ Ti

A programmable fidget timer built around a Raspberry Pi Pico, an SSD1306 OLED display, a DRV8833 motor driver, a Hall effect sensor, and a custom PCB.

## Overview

FIDGIEZ Ti combines a mechanical fidget wheel with basic desk productivity tools. It works as a countdown timer, a Pomodoro/focus timer, and a rotation tracker. A Hall effect sensor picks up wheel spins, while the 128×64 OLED handles menus, timer readouts, and live RPM stats.

## Features

- Countdown and focus (Pomodoro) timer modes
- Live RPM measurement and wheel rotation tracking via Hall effect sensor
- 128×64 SSD1306 OLED interface
- Visual, audio, and tactile alerts (status LED, passive buzzer, and vibration motor)
- Custom 2-layer PCB designed in KiCad around the Raspberry Pi Pico

## Hardware

- **Microcontroller:** Raspberry Pi Pico
- **Display:** SSD1306 0.96" 128×64 OLED
- **Motor Driver:** DRV8833 dual H-bridge driver
- **Sensor:** A3144 Hall effect sensor
- **Actuators:** Main DC motor, haptic coin vibration motor, passive buzzer
- **UI & Feedback:** Status LED, 2 tactile push buttons


## Schematic| PCB Layout | 3D PCB Render 
| Schematics | PCB Editor | 3D Render |
|:----------:|:----------:|:---------:|
| ![Schematic](assets/FIDGIZE_TI_schemantics.png) | ![PCB Layout](assets/Figize_Ti_Editor.png) | ![PCB Render](assets/Fidgize_Ti_pcb_render.png) |

| PIC ONE | PIC TWO |
| :--------:|:------------:|
| ![Assembly](assets/Fidgize_Ti_Assembly_pic2.png) | ![Assembly pic 2](assets/Fidhizie_assembly_pic1.png)|



## Project Status

- [x] Requirements defined
- [x] Schematic completed
- [x] PCB layout designed
- [x] Custom DRV8833 footprint created
- [x] Gerbers and build files exported
- [x] Initial firmware sketch written
- [ ] PCB ordered
- [ ] Soldering and hardware assembly
- [ ] Firmware testing on physical hardware
- [ ] 3D enclosure CAD files (in progress)

## Repository Contents

- [`Kicad/`](Kicad/) — KiCad project files ([`.kicad_pro`](Kicad/FIDGIEZ_Ti.kicad_pro)), schematic ([`.kicad_sch`](Kicad/FIDGIEZ_Tisch.kicad_sch)), PCB build files ([`pcb_build`](Kicad/pcb_build)), and Gerber/fabrication archive ([`FIDGIEZ_Ti-pcb.zip`](Kicad/FIDGIEZ_Ti-pcb.zip))
- [`assets/`](assets/) — Schematic screenshots, PCB layout renders, and the initial Arduino/Pico sketch ([`fidget_timer.ino`](assets/fidget_timer.ino))
- [`docs/`](docs/) — Bill of Materials screenshots and project documentation
