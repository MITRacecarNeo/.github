<div align="center">

<img src="../assets/banner.webp" alt="RACECAR Neo logo next to a black Neo V2 car with its LED band lit red" width="100%"/>

**Modern. Affordable. Standardized.**<br>
Open Source Autonomous Robotics.

[![racecar-neo.org](https://img.shields.io/badge/racecar--neo.org-A01936?style=for-the-badge)](https://racecar-neo.org/)
[![racecar.mit.edu](https://img.shields.io/badge/racecar.mit.edu-A01936?style=for-the-badge)](https://racecar.mit.edu/)
[![Library Docs](https://img.shields.io/badge/Library_Docs-2F2D38?style=for-the-badge)](https://mitracecarneo.github.io/racecar-neo-library/)
[![Beaver Works Summer Institute](https://img.shields.io/badge/Beaver_Works_Summer_Institute-2F2D38?style=for-the-badge)](https://bwsi.mit.edu/)

[Getting Started](#getting-started) &nbsp;|&nbsp;
[Neo V2](#racecar-neo-v2) &nbsp;|&nbsp;
[Ecosystem](#ecosystem) &nbsp;|&nbsp;
[Car Build](#car-build) &nbsp;|&nbsp;
[Help and Contributions](#help-and-contributions) &nbsp;|&nbsp;
[Licenses](#licenses)

</div>

RACECAR Neo is the simulation, software, hardware and curriculum used to teach
Autonomous RACECAR, a hands-on robotics course from MIT. Students learn to program
a self-driving car in a simulator, then run the same Python programs on a real one.

| Simulator | Car | Circuit Board |
| :---: | :---: | :---: |
| <img src="../assets/simulator.webp" alt="Red car at a start line in the simulator" width="280"/> | <img src="../assets/car.webp" alt="Neo V2 car seen from the front right with its LED band lit in rainbow colors" width="280"/> | <img src="../assets/board.webp" alt="Green NEO-PIT circuit board with white connectors" width="280"/> |
| [Drive a virtual twin of the car](https://github.com/MITRacecarNeo/RacecarNeo-Simulator) | [Run the ROS 2 driver](https://github.com/MITRacecarNeo/racecar_neo_ros2_driver) | [Order the NEO-PIT](https://github.com/MITRacecarNeo/neo-pit-pcb) |

## Getting Started

You do not need a car. The installer sets up the simulator, the Python library and
the labs on Windows 10 or 11, macOS, or Ubuntu 22.04 or newer. It takes about
15 minutes.

1. On Windows, open PowerShell, run `wsl --install` and restart the computer. Use the
   Ubuntu terminal for the next steps.
2. Run the installer:

   ```bash
   git clone https://github.com/MITRacecarNeo/racecar-neo-installer.git
   bash racecar-neo-installer/racecar-student/scripts/setup.sh
   ```

3. Choose your operating system and your course. If you are not in a course, choose
   `outreach`.
4. Close the terminal and open a new one. Then open the simulator:

   ```bash
   racecar open_sim
   ```

The [installer repository](https://github.com/MITRacecarNeo/racecar-neo-installer) has
the full instructions. The
[library docs](https://mitracecarneo.github.io/racecar-neo-library/) describe every
function you can use in your programs.

## RACECAR Neo V2

The Neo V2 is a 1:14 scale autonomous car. The parts cost about $2,000.

| Part | Neo V2 |
| --- | --- |
| Computer | Raspberry Pi 5, 8 GB |
| LIDAR | Slamtec RPLIDAR A1M8 |
| Color camera, depth camera, IMU | Intel RealSense D435i |
| Onboard IMU | Adafruit LSM9DS1 |
| Voltage and current sensors | INA226 |
| Motor encoder | Built into the motor |
| Drive controller | NEO-PIT circuit board with a Teensy 4.1 |
| Display | 8 x 24 LED dot matrix |
| Software | ROS 2, Python library |

## Ecosystem

### Software

| Repository | Purpose | Version | Last Commit |
| --- | --- | :---: | :---: |
| [**racecar-neo-installer**](https://github.com/MITRacecarNeo/racecar-neo-installer) | Setup of everything on your own computer. Start here. | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/racecar-neo-installer?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-installer?style=flat-square&label=&color=505166) |
| [**RacecarNeo-Simulator**](https://github.com/MITRacecarNeo/RacecarNeo-Simulator) | Virtual twin of the car, with labs and race courses | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/RacecarNeo-Simulator?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/RacecarNeo-Simulator?style=flat-square&label=&color=505166) |
| [**racecar-neo-library**](https://github.com/MITRacecarNeo/racecar-neo-library) | Python library for the simulator and the car | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/racecar-neo-library?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-library?style=flat-square&label=&color=505166) |
| [**racecar-neo-modblocks**](https://github.com/MITRacecarNeo/racecar-neo-modblocks) | Block programming that becomes Python | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/racecar-neo-modblocks?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-modblocks?style=flat-square&label=&color=505166) |
| [**racecar_neo_ros2_driver**](https://github.com/MITRacecarNeo/racecar_neo_ros2_driver) | ROS 2 software that runs on the car | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/racecar_neo_ros2_driver?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar_neo_ros2_driver?style=flat-square&label=&color=505166) |
| [**racecar-pit-firmware**](https://github.com/MITRacecarNeo/racecar-pit-firmware) | Firmware for the NEO-PIT circuit board | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/racecar-pit-firmware?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-pit-firmware?style=flat-square&label=&color=505166) |

### Hardware

| Repository | Purpose | Version | Last Commit |
| --- | --- | :---: | :---: |
| [**racecar-neo-hardware**](https://github.com/MITRacecarNeo/racecar-neo-hardware) | Printed parts of the Neo V2 | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/racecar-neo-hardware?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-hardware?style=flat-square&label=&color=505166) |
| [**neo-pit-pcb**](https://github.com/MITRacecarNeo/neo-pit-pcb) | NEO-PIT circuit board: motor, steering, sensors and displays | ![Version](https://img.shields.io/github/v/tag/MITRacecarNeo/neo-pit-pcb?sort=date&style=flat-square&label=&color=A01936) | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/neo-pit-pcb?style=flat-square&label=&color=505166) |

### Labs

The installer downloads the Outreach, Oneshot, Prereq or MITES labs for you.

| Repository | Purpose | Last Commit |
| --- | --- | :---: |
| [**racecar-neo-outreach-labs**](https://github.com/MITRacecarNeo/racecar-neo-outreach-labs) | Introductory course | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-outreach-labs?style=flat-square&label=&color=505166) |
| [**racecar-neo-oneshot-labs**](https://github.com/MITRacecarNeo/racecar-neo-oneshot-labs) | Accelerated course | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-oneshot-labs?style=flat-square&label=&color=505166) |
| [**racecar-neo-prereq-labs**](https://github.com/MITRacecarNeo/racecar-neo-prereq-labs) | Preparation for the summer course | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-prereq-labs?style=flat-square&label=&color=505166) |
| [**racecar-neo-mites-labs**](https://github.com/MITRacecarNeo/racecar-neo-mites-labs) | MITES Saturday course | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-mites-labs?style=flat-square&label=&color=505166) |
| [**racecar-neo-summer-labs**](https://github.com/MITRacecarNeo/racecar-neo-summer-labs) | Camera and object detection examples for the BWSI summer course | ![Last commit](https://img.shields.io/github/last-commit/MITRacecarNeo/racecar-neo-summer-labs?style=flat-square&label=&color=505166) |

## Car Build

1. Download the [printed parts](https://github.com/MITRacecarNeo/racecar-neo-hardware/releases/latest)
   and print them.
2. Order the [NEO-PIT circuit board](https://github.com/MITRacecarNeo/neo-pit-pcb/blob/main/docs/ORDERING_JLCPCB.md).
3. Flash the [firmware](https://github.com/MITRacecarNeo/racecar-pit-firmware/releases/latest)
   on the Teensy 4.1.
4. Install the [car software](https://github.com/MITRacecarNeo/racecar_neo_ros2_driver/blob/main/docs/handbook/installation.md)
   on the Raspberry Pi 5.

<details>
<summary><b>Neo V1, the Previous Car</b></summary>

<br>

These documents do not apply to the Neo V2.

- [Build guide](https://docs.google.com/document/d/1J_V5tTPnNYof71LZ0v6as9dnGRZlVsqpztZ3sM2P0_g/edit?usp=sharing)
- [Bill of materials](https://docs.google.com/spreadsheets/d/1y-hgZyMMYNCkDnYXYNJg3X0pUtb3_QkP3E0WLL6mMjQ/edit?usp=sharing)
- [ROS 2 driver](https://github.com/MITRacecarNeo/racecar-neo-ros2-backend), no longer updated

</details>

## Help and Contributions

- **Course questions:** ask your instructor, or read the
  [BWSI questions and answers](https://bwsi.mit.edu/faq/).
- **Problems and ideas:** open an issue in the matching repository. Say what you did,
  what happened, and which versions you use.
- **Changes:** fork the repository and make a small, focused change on its own branch.
  Open a pull request that says what you changed and why.
- **Anything else:** email [cclai@mit.edu](mailto:cclai@mit.edu).

Be kind and patient. Many people here are writing their first program.

## Licenses

Each repository has its own `LICENSE` file, which takes precedence over this summary.

- **Software:** [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html). The Prereq labs use
  the [MIT License](https://github.com/MITRacecarNeo/racecar-neo-prereq-labs/blob/HEAD/LICENSE).
- **Hardware:** [CERN-OHL-S-2.0](https://cern-ohl.web.cern.ch/)
