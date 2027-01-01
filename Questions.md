# Open Questions and Decisions

🟢 — decision made; ⚪ — open question. An agreed requirement does not mean that the corresponding equipment has already been selected, purchased or tested.

## 1. Power Supply

Document: [Power Supply System](power/Power_Supply.md).

| Status | Question or decision |
|---|---|
| 🟢 | Power the Orange Pi with regulated 5 V; use USB-C and a supply rated for 5 A for the first startup. |
| 🟢 | Design the power system for future expansion. Keep the mains PSU external and allow onboard components to be mounted on the chassis. |
| 🟢 | Purchase the battery and charging module last, after testing with mains power. |
| 🟢 | Separate the main power switch from the emergency motor power cutoff. |
| 🟢 | Keep the Daygreen B10-1224-05 (11–30 V input) as a comparison example, not an approved purchase item. |
| ⚪ | Select an expandable mains PSU and onboard DC-DC converter with a power reserve and future battery compatibility. |
| ⚪ | Select the onboard Orange Pi power connection method: USB-C or 5V/GND pins. |
| ⚪ | Before testing, select cable gauge, length, connectors and protection; verify voltage at the load. Calculate voltage drop in detail only if needed, especially for a long tethered supply cable. |
| ⚪ | After selecting peripherals and motors, determine the operating, startup and peak current of each motor, the total current of two motors, and overall system power. Do not treat preliminary ranges as datasheet ratings. |
| ⚪ | Select motor voltage (6 or 12 V) and determine whether the motor rail needs a DC-DC converter. |
| ⚪ | Select the emergency drive cutoff implementation; verify power cutoff, residual motion and prevention of unintended restart. |
| ⚪ | Select battery chemistry (Li-ion 3S or LiFePO4 4S), capacity, permissible current and a compatible charging module. |
| ⚪ | Calculate the required battery runtime after testing and determining actual power consumption. |
| ⚪ | Decide whether manual or automatic power source switching without computer restart is needed. |
| ⚪ | Decide whether simultaneous charging and operation from mains power are needed; choose the charging and switching design. |

## 2. Mechanics and Motion

Document: [Mobile Robot](Mobile_Robot_Project.md).

| Status | Question or decision |
|---|---|
| 🟢 | First prototype: differential drive with two driven wheels and one support caster. |
| 🟢 | Test movement with tethered power first; move to an autonomous configuration later. |
| 🟢 | Determine level clearance from actual module, mounting and connector dimensions; allow separate space for the battery. |
| ⚪ | Determine chassis dimensions, mounting plate material and thickness, standoff height and battery mounting location. |
| ⚪ | Estimate robot mass and load distribution; select wheel diameter, required speed and torque. |
| ⚪ | Select geared motors with encoders, wheel hubs and brackets. |

## 3. Electronics and Peripherals

Document: [Mobile Robot](Mobile_Robot_Project.md).

| Status | Question or decision |
|---|---|
| 🟢 | Use the ESP32-S3 (Waveshare ESP32-S3-DEV-KIT-N32R16-M); program over USB without a separate programmer. |
| 🟢 | Exclude the camera and battery from the mandatory first prototype configuration. |
| ⚪ | Select drivers after selecting motors, taking operating and peak current, current limiting, cooling and logic levels into account. DRV8871 is a candidate for 12 V, not 6 V. |
| ⚪ | Before wiring sensors and drives, prepare a GPIO map. On the selected module, GPIO33–37 are occupied by memory / unavailable for ordinary use, and GPIO47–48 operate at 1.8 V. Do not use these pins for ordinary 3.3 V logic connections. |
| ⚪ | Verify compatibility and package contents of the LiDAR, encoders, IMU, microphone and speaker. |

## 4. OS, Navigation and AI

Documents: [Linux](os/Linux.md), [Mobile Robot](Mobile_Robot_Project.md).

| Status | Question or decision |
|---|---|
| 🟢 | Start with a 64 GB microSD; migrate to an SSD later if needed. |
| 🟢 | Preferred OS: Ubuntu 24.04 LTS Desktop and ROS 2 Jazzy subject to a stable image and peripheral support; Ubuntu 22.04 + Humble is the fallback option. |
| 🟢 | Use local LLMs and voice control at early stages; motion and emergency stopping must not depend on the LLM. |
| ⚪ | Confirm that the selected Ubuntu image and board, LiDAR and audio drivers work. |
| ⚪ | When integrating voice control, measure LLM response latency alongside running navigation; limit context and response length and disable reasoning mode if necessary. |
| ⚪ | Verify map saving and reception of navigation commands, then test available motion scenarios. |

## 5. Equipment and Budget

Documents: [Project Overview](AI_Engineering_Projects.md), [Mobile Robot](Mobile_Robot_Project.md).

| Status | Question or decision |
|---|---|
| 🟢 | Orange Pi 5 Pro 16 GB has been selected; account for its cost separately as reusable hardware. |
| 🟢 | Calculate hardware reuse estimates from shared required and optional categories. |
| 🟢 | Allow a preliminary $15–$25 budget reserve for cables and protection and up to $120 for LiDAR. These are not approved prices. |
| ⚪ | Verify actual prices, availability and package contents before each purchase; update the budget as components are selected. |
