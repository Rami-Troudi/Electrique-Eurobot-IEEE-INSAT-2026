# Eurobot 2026: electronics

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/robot-dark.webp"><img src="docs/images/robot-light.webp" alt="The main robot, open at the front, with two arms ending in suction cups" width="100%"></picture>

KiCad files of the IEEE RAS INSAT team for Eurobot 2026, and the tool we used to test the arms by hand. The robots played the finals in La Roche-sur-Yon, France.

In Eurobot, two teams share a table for 100 seconds and their robots play without any remote control. In 2026 they had to collect crates of hazelnuts and store them before winter. Our main robot carries a lidar, a camera and two arms with suction cups. Five small robots, called PAMIs in French and SIMAs in English, help it.

<p align="center"><img src="docs/images/small-robots.webp" alt="The five small robots" width="80%"></p>

## The six boards I designed

| | | |
|:---:|:---:|:---:|
| <img src="docs/images/board-power.webp" alt="Power board" width="250"> | <img src="docs/images/board-actuators.webp" alt="Actuator board" width="250"> | <img src="docs/images/board-actuators-first-version.webp" alt="First version of the actuator board" width="250"> |
| **Power**<br>5 V, 12 V, 24 V and two adjustable outputs for the servos, from five XL4015 converters. Four layers. | **Actuators**<br>Up to 12 servos, a stepper motor, a pump and four valves, run by an ESP32. Four layers. | **Actuators, first version**<br>A stepper motor, a pump and four valves. |
| <img src="docs/images/board-sima-stm32.webp" alt="SIMA STM32 board" width="250"> | <img src="docs/images/board-sima-n20.webp" alt="SIMA N20 board" width="250"> | <img src="docs/images/board-sima-ninja.webp" alt="SIMA Ninja board" width="250"> |
| **SIMA STM32**<br>Two motors, and its own voltages from the battery. | **SIMA N20**<br>An ESP32, two N20 motors with encoders, a distance sensor and two servos. | **SIMA Ninja**<br>An ESP32-S3, two motors, a stepper motor, a pump and a valve. |

You can turn them in 3D and take them apart on [my portfolio](https://ramitroudi.me/#p-euro). Their source files are not in this repository, which stops in January 2026.

## What is in this repository

The team's working files up to January 2026: earlier versions, tests, and boards from the year before that we started from.

| Folder | Content |
|---|---|
| `Actionneur PCB` | ESP32 board for the mechanism: DRV8825 stepper driver, ULN2003A for seven valves, a pump, and a connector for the servo controller |
| `Carte Actionneurs` | Schematic of an actuator board, not routed |
| `Controlleur electrovanne` | Small board for seven valves and a pump |
| `Carte Alimentation` | Battery input: two LiPo connectors, master switch, emergency stop, voltage and current meters |
| `Carte Puissance PCB` | Converters from 24 V to 12 V, 5 V, 3.3 V and one adjustable output (LM2596), with Gerber files |
| `Shield STM32 PCB` | Shield for an STM32F4 Discovery: four BTS7960B half bridges for two motors, two encoders, CAN. Its author is named on the board |
| `PAMIS/Pami n20 V2` | Small robot with two N20 motors, an ESP32 and a TB6612 driver. A second version reads four distance sensors |
| `PAMIS/PAMI Stepper` | Small robot with a stepper motor |
| `PAMIS/Carte Tayssir Temp` | Test board with an ESP32 and two DRV8825 drivers |
| `Dossier Electrique Ensi` | Electrical schematic for Robocup ENSI 2025 |
| `Mecanisme Manual Debug tool` | Firmware and web page to move the arms by hand |

The boards open in KiCad. The `-backups` folders are KiCad's automatic copies.

## Moving the arms by hand

`Mecanisme Manual Debug tool` drives the servos, the pump and the saved positions of the arms from a browser, over Bluetooth.

1. Open `Codeesp32_improved.ino` in the Arduino IDE and upload it to an ESP32.
2. Connect the ESP32 to a Pololu Mini Maestro 12. Pin 17 goes to the Maestro's RX, pin 33 to its reset, and pin 25 to the pump relay.
3. Open `Mecanisme Remote Control.html` in Chrome or Edge and press Connect.

The page has one slider per servo. It can also save positions, play them as a sequence, and export them. The same commands work from any Bluetooth terminal:

```text
pump on|off|toggle      the pump
pose lift|rot|ext       one saved position of the arms
seq ext                 the three positions one after the other
seq stop                stop the sequence
<channel>,<us>          one servo, for example 3,1500
sp <channel> <value>    speed limit
ac <channel> <value>    acceleration limit
```

The positions in the firmware were tuned on our robot. Check them before you connect your own servos.
