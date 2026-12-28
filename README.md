# Eurobot 2026: electronics

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/robot-dark.webp"><img src="docs/images/robot-light.webp" alt="The main robot, open at the front, with two arms ending in suction cups" width="100%"></picture>

The circuit boards of the IEEE RAS INSAT robots for Eurobot 2026, and the tool we used to test the arms by hand. The robots played the finals in La Roche-sur-Yon, France.

In Eurobot, two teams share a table for 100 seconds and their robots play without any remote control. In 2026 they had to collect crates of hazelnuts and store them before winter. Our main robot carries a lidar, a camera and two arms with suction cups. Five small robots, called PAMIs in French and SIMAs in English, help it.

<p align="center"><img src="docs/images/small-robots.webp" alt="The five small robots" width="80%"></p>

## The six boards I designed

| | | |
|:---:|:---:|:---:|
| <a href="boards/power"><img src="docs/images/board-power.webp" alt="Power board" width="250"></a> | <a href="boards/actuators"><img src="docs/images/board-actuators.webp" alt="Actuators board" width="250"></a> | <a href="boards/actuators-v1"><img src="docs/images/board-actuators-first-version.webp" alt="Actuators, first version board" width="250"></a> |
| **[Power](boards/power)**<br>5 V, 12 V, 24 V and two adjustable outputs for the servos, from five XL4015 converters. Four layers.<br>[Schematic](boards/power/power-schematic.pdf) | **[Actuators](boards/actuators)**<br>Up to 12 servos, a stepper motor, a pump and four valves, run by an ESP32. Four layers.<br>[Schematic](boards/actuators/actuators-schematic.pdf) | **[Actuators, first version](boards/actuators-v1)**<br>A stepper motor, a pump and four valves. Two layers.<br>[Schematic](boards/actuators-v1/actuators-v1-schematic.pdf) |
| <a href="boards/sima-stm32"><img src="docs/images/board-sima-stm32.webp" alt="SIMA STM32 board" width="250"></a> | <a href="boards/sima-n20"><img src="docs/images/board-sima-n20.webp" alt="SIMA N20 board" width="250"></a> | <a href="boards/sima-ninja"><img src="docs/images/board-sima-ninja.webp" alt="SIMA Ninja board" width="250"></a> |
| **[SIMA STM32](boards/sima-stm32)**<br>Two motors, and its own voltages from the battery. Two layers.<br>[Gerber files](boards/sima-stm32/gerber) | **[SIMA N20](boards/sima-n20)**<br>An ESP32, two N20 motors with encoders, a distance sensor and two servos. Two layers.<br>[Schematic](boards/sima-n20/sima-n20-schematic.pdf) | **[SIMA Ninja](boards/sima-ninja)**<br>An ESP32-S3, two motors, a stepper motor, a pump and a valve. Two layers.<br>[Schematic](boards/sima-ninja/sima-ninja-schematic.pdf) |

These are the final files of each board. You can also turn them in 3D and take them apart on [my portfolio](https://ramitroudi.me/#p-euro).

Each folder in `boards` holds a KiCad 9 project and its schematic as a PDF. The SIMA STM32 board is kept as the Gerber files sent to the factory.

## Where things are

| Folder | Content |
|---|---|
| `boards` | The six boards, final files |
| `tools/arm-remote` | Firmware and web page to move the arms by hand |
| `archive` | Earlier versions, tests, and boards from the year before that we started from |

<details>
<summary>What is in the archive</summary>

| Folder | Content |
|---|---|
| `mechanism-board` | ESP32 board for the mechanism: DRV8825 stepper driver, ULN2003A for seven valves, a pump, and a connector for the servo controller |
| `actuators-schematic` | Schematic of an actuator board, not routed |
| `valves` | Small board for seven valves and a pump |
| `battery-input` | Two LiPo connectors, master switch, emergency stop, voltage and current meters |
| `power-lm2596` | Converters from 24 V to 12 V, 5 V, 3.3 V and one adjustable output (LM2596), with Gerber files |
| `stm32-shield-2025` | Shield for an STM32F4 Discovery: four BTS7960B half bridges for two motors, two encoders, CAN. Its author is named on the board |
| `sima-n20-v2` | Small robot with two N20 motors, an ESP32 and a TB6612 driver. A second version reads four distance sensors |
| `sima-stepper` | Small robot with a stepper motor |
| `esp32-drv8825-test` | Test board with an ESP32 and two DRV8825 drivers |
| `robocup-ensi-2025` | Electrical schematic for Robocup ENSI 2025 |

</details>

## Moving the arms by hand

`tools/arm-remote` drives the servos, the pump and the saved positions of the arms from a browser, over Bluetooth.

1. Open `arm_remote/arm_remote.ino` in the Arduino IDE and upload it to an ESP32.
2. Connect the ESP32 to a Pololu Mini Maestro 12. Pin 17 goes to the Maestro's RX, pin 33 to its reset, and pin 25 to the pump relay.
3. Open `arm-remote.html` in Chrome or Edge and press Connect.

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
