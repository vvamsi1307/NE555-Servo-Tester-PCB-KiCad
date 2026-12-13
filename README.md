# NE555 Servo Tester PCB (KiCad)

A small **hobby servo tester** built around the NE555 timer. A potentiometer sweeps the pulse width so you can check a servo's travel and centring without a microcontroller.

![KiCad](https://img.shields.io/badge/KiCad-9.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white) ![NE555P](https://img.shields.io/badge/NE555P-timer-e8590c?style=for-the-badge) ![PCB](https://img.shields.io/badge/PCB-2_layer-2ea043?style=for-the-badge)

<p align="center"><img src="servo%20tester/pics/Screenshot%202026-02-27%20115608.png" width="75%" alt="3D render of the servo tester"></p>

## Design

- **NE555P in astable mode.** R2 (56 kΩ), R3 (1 kΩ) and C1 (22 nF) set the timing; RV1 (100 kΩ) adjusts the pulse width.
- **1N4148 steering diode** lets the charge and discharge paths set the high and low times separately.
- **I/O:** a 2-pin power input (J1), a 3-pin servo header (J2) and an LED activity indicator (D2).
- **2-layer layout** with ground pour, a 3D render and Gerber output.

## Gallery

| Schematic | Layout | Copper |
|---|---|---|
| <img src="servo%20tester/pics/Screenshot%202026-02-27%20105358.png"> | <img src="servo%20tester/pics/Screenshot%202026-02-27%20115554.png"> | <img src="servo%20tester/pics/Screenshot%202026-02-27%20115704.png"> |

The full schematic is in `servo tester/servo motor tester.pdf`.

---

<sub>Designed and built by <b>Veerapalli Vamsi</b> · Embedded Systems &amp; PCB Design · <a href="https://www.linkedin.com/in/veerapallivamsi">LinkedIn</a> · <a href="https://github.com/vvamsi1307">GitHub</a> · <a href="mailto:v.vamsi1307@gmail.com">Email</a></sub>
