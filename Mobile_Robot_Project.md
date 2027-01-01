# Mobile Robot with Local AI — Practical Project

Related document: [AI_Engineering_Projects.md](AI_Engineering_Projects.md) — initial overview of five projects and hardware research.

## 1. Objectives and Scope of the First Prototype

- Run Linux and a local LLM on the Orange Pi 5 Pro with 16 GB of RAM.
- Implement Russian-language voice control and optional spoken responses.
- Assemble a two-wheel drive (2WD) chassis with encoders and a support caster.
- Build a 2D indoor map using RPLIDAR, save it, and use it for navigation.
- Test movement in a small enclosed area (approximately 2 × 2 m): walls must intersect the LiDAR scanning plane. Initial tests use tethered power, low speed, and cable supervision.
- Add a battery, camera, computer vision, and further mechanical extensions after completing the basic prototype.

The computing board is excluded from the additional budget. Prices are indicative, in Russian rubles; ~ indicates an estimate. Check availability and final package contents before ordering.

## 2. Selected Hardware Platform

| Parameter | Orange Pi 5 Pro |
|---|---|
| Processor | Rockchip RK3588S: 4 Cortex-A76 + 4 Cortex-A55, ARM64 |
| RAM | 16 GB LPDDR5 |
| Graphics | Mali-G610 |
| NPU | Up to 6 TOPS, separate software stack (RKNN/RKLLM); Ollama does not automatically use it |
| Storage | microSD, eMMC, M.2 M-Key 2280 NVMe (PCIe 2.0 x1), SATA support according to board specifications |
| Connectivity | Wi-Fi 5, Bluetooth 5.0/BLE, Gigabit Ethernet |
| Interfaces | 1 × USB 3.1 Gen 1, 3 × USB 2.0 Type-A, 2 additional USB 2.0 ports via internal header, HDMI, MIPI CSI/DSI, 40-pin GPIO (I2C/SPI/UART/PWM and other functions), 3.5 mm audio input/output, onboard microphone |
| Power | USB-C, stable 5 V / 5 A; do not apply 12 V or rely on higher USB PD voltages |
| Cooling | Heatsink and 5 V fan, verify the 2-pin 1.25 mm connector and polarity |

One microcontroller has been selected: **Waveshare ESP32-S3-DEV-KIT-N32R16-M**, with 32 MB Flash, 16 MB PSRAM, a dual-core processor up to 240 MHz, GPIO, UART, SPI, I2C, PWM, Wi-Fi/BLE, and 3.3 V logic. Firmware is flashed over USB; no separate programmer is required. The comparison of ESP32 and STM32 (F1/F4/G4/H7) remains in the overview document. STM32 and ST-Link are not part of the baseline configuration.

## 3. Mechanical Design and Connection Diagram

### 3.1. Preliminary Chassis Layout

The baseline configuration has three levels, with two levels sufficient for initial operation. Approximate plate dimensions are **250 × 200 mm**. The final layout depends on component dimensions and mounting holes. Allow access to connectors, storage, and cooling.

**Side view — arrangement of the levels**

```text
                  [ RPLIDAR A1 ]
          ┌─────────────────────────────┐
          └─────────────────────────────┘  3. Top: sensors
          │                             │  Standoffs
          │ [Orange Pi] [ESP32] [IMU]   │
          ├─────────────────────────────┤  2. Middle: electronics
          │                             │  Standoffs
          │ [Drivers] [DC-DC] [Protection]│
          ├─────────────────────────────┤  1. Bottom: chassis and power
          │  Motors and mounts          │
        (Wheels)                    (Caster)
```

**Top views by level.** Each drawing shows only the components on the corresponding level. The direction of travel is consistent across the diagrams, with the front at the top.

**TOP LEVEL — sensors — top view**

```text
                         FRONT
      ┌──────────────────────────────────────────────┐
      │                 ┌───────────┐                │
      │                 │ RPLIDAR A1│                │
      │                 └───────────┘                │
      │                                              │
      │    Reserved: camera and external audio       │
      └──────────────────────────────────────────────┘
                          REAR
```

**MIDDLE LEVEL — computing electronics — top view**

```text
                         FRONT
      ┌──────────────────────────────────────────────┐
      │   ┌─────────────────┐   ┌───────────┐        │
      │   │ Orange Pi 5 Pro │   │ ESP32-S3  │        │
      │   │ + cooling       │   └───────────┘        │
      │   └─────────────────┘                        │
      │       IMU MPU6050          Audio*            │
      └──────────────────────────────────────────────┘
                          REAR
```

**BOTTOM LEVEL — chassis and power — top view**

```text
                         FRONT
      ┌──────────────────────────────────────────────┐
      │   ┌─────────────┐        ┌─────────────┐     │
      │   │ Driver L    │        │ Driver R    │     │
      │   └─────────────┘        └─────────────┘     │
 [L]══╡  [Motor L]                    [Motor R]      ╞══[R]
      │                 ┌───────────┐                │
      │                 │ DC-DC 5 V │                │
      │                 └───────────┘                │
      │      Terminals, fuses, switch                │
      │        Reserved space for battery            │
      │                 ○ Support caster             │
      └──────────────────────────────────────────────┘
                          REAR
```

L and R are the left and right drive wheels on a common transverse axis; the rear support caster is mounted underneath the lower plate. Two drive gearmotors form a differential drive. Equal wheel speeds produce straight motion, different speeds turn the platform, and opposite rotation turns it in place.

*Audio on the middle level consists of the Orange Pi onboard microphone and optional powered speaker. If needed, an external microphone can be moved to the top level.*

These are layout sketches, not manufacturing drawings. Determine the final holes, heights, and mounts after selecting and measuring the actual plates, motors, wheels, and other parts. Keep the center of gravity low, mount the LiDAR horizontally with a clear 360° field of view, and electrically isolate electronics from metal components. Provide cable routing and retention.

### 3.2. Mounting Plate Materials

| Material | Characteristics |
|---|---|
| Acrylic (plexiglass) | Transparent or colored, attractive; brittle near holes |
| ABS plastic | Lightweight and less brittle than acrylic |
| Aluminum | Strong, durable; PCB insulation required |
| Glass-fiber laminate | Strong, electrically insulating |
| PETG | Suitable for 3D printing, including custom mounts |

Universal perforated acrylic or plastic plates are the preliminary choice. Thickness, material, and fasteners are subject to refinement after layout. Use approximately 30–60 mm M3/M4 standoffs between levels and separate short PCB standoffs (choose threads according to actual holes).

### 3.3. Power and Communication

```mermaid
flowchart TD
    PSU["Stationary PSU 12 V / 8.5 A"] --> F["Fuse, cable, switch"]
    F --> DCDC["DC-DC 12 → 5 V / up to 10 A"]
    F --> DR["Motor drivers"]
    DCDC --> PI["Orange Pi 5 Pro / 5 V"]
    PI <-->|"USB / serial"| ESP["ESP32-S3"]
    PI <-->|"USB / serial"| LIDAR["RPLIDAR A1 + adapter"]
    MIC["Orange Pi onboard microphone"] -->|"Internal audio codec"| PI
    EXT["External analog microphone (optional)"] -.->|"3.5 mm microphone input"| PI
    PI -->|"3.5 mm audio"| SP["Powered speaker"]
    DCDC -.->|"5 V, speaker power"| SP
    ESP -->|"PWM, GPIO"| DR
    DR --> ML["Left 12 V motor"]
    DR --> MR["Right 12 V motor"]
    ML -->|"Encoder"| ESP
    MR -->|"Encoder"| ESP
    ESP <-->|"I2C"| IMU["MPU6050"]
```

Initially, the Orange Pi is powered by a separate stable 5 V / 5 A USB-C adapter. At the movement stage, the common 12 V mains power supply remains outside the robot; a low-voltage cable runs to the robot and a 5 V converter is mounted on it. Do not connect the two sources in parallel or pass motor power through a breadboard/GPIO. Provide a common ground for signal connections and power branches as appropriate for the driver topology. Confirm startup/stall currents, PSU headroom, and protection against transients and regenerative overvoltage before powering the motors. A physical drive power cutoff and an ESP32 software timeout are required; the LLM does not directly control motors.

## 4. Bill of Materials and Budget

### 4.1. Phase 1 — Orange Pi and LLM Setup

| Item | Qty | Cost | Notes |
|---|---:|---:|---|
| USB-C 5 V / 5 A PSU for Orange Pi | 1 | 1 300 ₽ | [DXiT](https://dxit.shop/usb-type-c-5v5a-27w-power-supply) |
| microSD 64 GB, Class 10 / UHS-I, A1 or A2 | 1 | ~2 600 ₽ | [SanDisk Extreme](https://www.wildberries.ru/catalog/1612216516/detail.aspx) — example; capacity selected |
| Heatsink with 5 V fan for Orange Pi 5 Pro | 1 | ~800 ₽ | Check mounting hardware and thermal pads |
| **Total** | | **~4 700 ₽** | |
| USB microSD card reader | 1 | ~400 ₽ | If not already available |
| HDMI cable, monitor, keyboard, mouse, Ethernet cable | As needed | Not included | Use available equipment; switch to SSH afterwards |
| Enclosure | — | — | Not required initially |

### 4.2. Phase 2 — Speech and Local LLM

| Item | Qty | Cost | Status |
|---|---:|---:|---|
| Orange Pi onboard microphone | 1 | 0 ₽ | Test first |
| Powered mini speaker with 3.5 mm input, 5 V power | 1 | ~500–1 000 ₽ | Optional; power from a suitable 5 V source (common DC-DC converter during assembly), without necessarily occupying an Orange Pi USB port |
| **Total** | | **0–1 000 ₽** | Onboard microphone without speaker — 0 ₽ |

The Orange Pi 5 Pro onboard microphone is used for the first prototype. If recording quality is insufficient, test a compatible analog microphone/headset via the combined 3.5 mm audio jack (pinout, microphone input, and driver compatibility must be checked). Connecting an external microphone and speaker simultaneously requires a suitable headset splitter. A USB microphone and I2S module are not part of the starter kit.

The manufacturer's documentation describes tests for recording with the onboard microphone and headset: [Orange Pi 5 Pro User Manual](https://www.rcscomponents.kiev.ua/datasheets/OrangePi_5_Pro_RK3588S_User%20Manual.pdf), audio testing section. A suitable factory Linux image provides the commands `test_record.sh main` (onboard microphone) and `test_record.sh headset` (headset); on other images check capture device availability through ALSA (`arecord -l`).

A passive speaker requires a separate amplifier; the baseline optional solution is a powered speaker with analog audio input and separate 5 V power.

### 4.3. Phase 3 — Movement and Mapping

#### 4.3.1. Electronics

| Item | Qty | Cost | Notes |
|---|---:|---:|---|
| Waveshare ESP32-S3-DEV-KIT-N32R16-M | 1 | 1 900 ₽ | [AmperKot](https://amperkot.ru/msk/catalog/plata_razrabotchika_waveshare_esp32s3__raspayana_wifi_bluetooth_le_32_mb_flash_16_mb_psram-43513970.html) |
| USB Type-C data cable | 1 | 300 ₽ | Must support data, not charging only; choose connector on Orange Pi side |
| MB-102 breadboard | 2 | 400 ₽ | |
| Dupont jumpers: male-male, male-female, female-female | 1 set | 300 ₽ | |
| Resistors, capacitors, LEDs, push buttons | 1 set | 500 ₽ | |
| Multimeter | 1 | 1 000 ₽ | |
| **Total** | | **4 400 ₽** | |
| ESP32 PSU 5 V / 2 A | 1 | ~500 ₽ | Optional if not powered over USB |
| Logic analyzer | 1 | ~700 ₽ | Optional |
| Soldering iron, solder, flux, heat shrink, cutters/stripper, screwdrivers | As needed | Not included | Check existing tools and procure separately if necessary |

#### 4.3.2. Wheeled Base and Fasteners

| Item | Qty | Budgeted cost | Notes |
|---|---:|---:|---|
| JGA25-370B, 12 V, gearmotor with encoder | 2 | 2 340 ₽ | 1 170 ₽ each, [37 rpm, 4 mm shaft (example)](https://compacttool.ru/motor-s-reduktorom-i-enkoderom-jga25-370b-12v-sootnoshenie-1226-37-obmin), [Dessy](https://www.dessy.ru/catalog-pdc450877.html). Check torque, mass, speed, and stall current before purchasing; gearbox is integrated |
| DC motor drivers | 1 dual-channel or 2 single-channel | ~1 500 ₽ | Candidate 2 × DRV8871; finalize selection based on current/thermal conditions, 12 V and 3.3 V logic |
| Drive wheels, shaft bushings/hubs, support caster | 2 wheels + 1 caster | ~1 300 ₽ | Check 4 mm shaft and fixing geometry, wheel diameter and caster height |
| Mounting plates (bottom, middle, top) | 2–3 | ~1 400 ₽ | Estimated range 600–1 500 ₽ |
| M3/M4 standoffs between plates | 8–12 | ~400 ₽ | Estimated range 200–500 ₽, length ~30–60 mm |
| PCB mounting standoffs (Orange Pi, ESP32, drivers) | 1 set | ~400 ₽ | Estimated range 200–500 ₽; size according to holes, insulating if needed |
| Screws, nuts, washers, and fasteners | 1 set | ~300 ₽ | Estimated range 200–400 ₽ |
| Mounting brackets for JGA25-370B motors | 2 | ~400 ₽ | Estimated range 300–600 ₽; verify geometry |
| IMU MPU6050 | 1 | 270 ₽ | [Epicenter](https://epicentr-shop.ru/catalog/radioelektronika/elektronnye_moduli_korpusa_1/moduli_izmereniya_fizicheski_velichin/123047/) |
| **Total** | | **~8 310 ₽** | |

Subtotal for mounting plates, both types of standoffs, fasteners, and brackets: **~2 900 ₽** (range 1 500–3 500 ₽). Already included in the table; do not add twice. Drive wheels and caster are listed separately. Inexpensive ready-made acrylic 2WD kits often use different motors and may be unsuitable in size or load capacity.

#### 4.3.3. Stationary Power for the Entire Platform

| Item | Qty | Cost | Notes |
|---|---:|---:|---|
| Mean Well GST120A12-R7B (12 V / 8.5 A, 102 W) | 1 | 3 155 ₽ | [DIP8](https://dip8.ru/shop/product/gst120a12_r7b_mean/) — check total load |
| Daygreen B10-1224-05 (5 V / up to 10 A) | 1 | 750 ₽ | [AmperKot](https://amperkot.ru/products/ponizhayuschiy_dcdc_preobrazovatel_daygreen_b10122405_12_24v__5v_10a_50w/40552238.html) |
| Power wires, low-voltage cable, mating PSU connector, 5 V USB-C output for Orange Pi, terminals, fuses and holders, switch/emergency cutoff, cable ties/retention | 1 set | ~700 ₽ | Preliminary allowance; select gauge, length, connectors, and ratings according to the load; add mains cord if absent |
| **Total** | | **~4 605 ₽** | |

If the common power system is selected from the outset instead of the separate Phase 1 adapter, deduct 1 300 ₽ for the 5 V / 5 A PSU. Check custom connections under load with a multimeter; do not apply 12 V to the board. Keep the cable away from the wheels.

#### 4.3.4. LiDAR and Mapping

| Item | Qty | Cost | Notes |
|---|---:|---:|---|
| Slamtec RPLIDAR A1, 2D, 360° | 1 | 7 106 ₽ | [Wildberries](https://www.wildberries.ru/catalog/1115525643/detail.aspx); complete kit with USB-to-serial adapter and cables |
| LiDAR mount, screws, cable if needed | 1 set | ~500 ₽ | Separate from chassis fasteners; choose according to actual holes |
| **Total** | | **~7 606 ₽** | |

Alternative: LD06, estimated cost 2 772 ₽ ([offer](https://www.childresidence.ru/products/227072)), only after checking ROS 2 driver and connection support. Do not purchase both. The A1 has an [official Slamtec ROS 2 driver](https://github.com/Slamtec/sllidar_ros2); verify build and operation on ARM64.

### 4.4. Deferred Purchases

| Item | Qty | Cost | Status |
|---|---:|---:|---|
| LiFePO4 NPP 12.8 V / 12 Ah, 154 Wh | 1 | 5 025 ₽ | [Wildberries](https://www.wildberries.ru/catalog/238409476/detail.aspx) — preliminary option |
| LiFePO4 charger 14.6 V / 2 A | 1 | 1 000 ₽ | [Litjet](https://litjet.ru/shop/zaryadnoe-ustrojstvo-odnofaznoe-12v-02a/) |
| Battery mount, additional power wiring, switch, fuses | 1 set | ~700 ₽ | Deduct reusable items |
| **Autonomous power allowance** | | **~6 725 ₽** | Deferred |
| NVMe M.2 2280 SSD 256 GB, e.g. Apacer AS2280P4X | 1 | ~4 300–5 300 ₽ | [DNS](https://www.dns-shop.ru/product/76a875e1f89ed582/256-gb-m2-nvme-nakopitel-apacer-as2280p4x-ap256gas2280p4x-1/) |
| Kingston NV3 NVMe SSD 500 GB | 1 | ~10 500 ₽ | [DNS](https://www.dns-shop.ru/product/78c60575a7e3d582/500-gb-m2-nvme-nakopitel-kingston-nv3-snv3s500g/), alternative; do not purchase both |
| External analog 3.5 mm microphone/headset | 1 | Not estimated | If onboard microphone is insufficient; verify compatibility |
| Compact USB UAC microphone | 1 | ~300–800 ₽ | Backup option if analog audio is unsatisfactory |
| INMP441 (I2S) | 1 | ~200–400 ₽ | Alternative experiment; requires I2S setup or streaming audio from ESP32 |
| Camera, depth camera, microphone array, additional obstacle sensors | As needed | Not included | Future extension |

When selecting the battery, verify BMS, currents, mass, and charger/driver compatibility with the maximum fully charged voltage. The Daygreen B10-1224-05 has an 11 V minimum input according to its [specification](https://daygreen.com/products/12v-24v-to-5v-10a-50w-dc-dc-step-down-converter-voltage-regulator-smaller-type-1); a suitable low-voltage cutoff or a converter with a wider range is required. Final ratings are determined from measured results.

Additional sensors for later experiments (not included in the baseline budget):

| Item | Cost |
|---|---:|
| 0.96″ OLED | 110 ₽ |
| Light sensor | 90 ₽ |
| DHT11 | 74 ₽ |
| DS18B20 | 51 ₽ |
| INA219 | ~300 ₽ |
| Logic level converter | ~150 ₽ |

Use INA219 within its module limits, not in the entire high-current power line. DS18B20 may require a 4.7 kΩ pull-up resistor. Do not duplicate components already included in the basic kit.

### 4.5. Budget Summary

| Phase | Cost |
|---|---:|
| 1 — Orange Pi, OS, LLM | 4 700 ₽ |
| 2 — Voice (onboard microphone, optional speaker) | 0–1 000 ₽ |
| 3.1 — Electronics | 4 400 ₽ |
| 3.2 — Wheeled base and fasteners | 8 310 ₽ |
| 3.3 — Stationary power | 4 605 ₽ |
| 3.4 — LiDAR | 7 606 ₽ |
| **Phase 3 total** | **24 921 ₽** |
| **First prototype total budget** | **29 621–30 621 ₽** |
| Later — autonomous power | ~6 725 ₽ |
| Later — 256 GB SSD | ~4 300–5 300 ₽ |

The budget excludes the Orange Pi board, delivery, additional tools, and deferred items. It is an estimate, not finalized prices for all components. Deduct 1 300 ₽ if the common power system replaces the separate adapter from day one. Card reader if needed: +400 ₽; verify fastener and miscellaneous costs against the actual bill of materials. The battery is excluded from the current total.

## 5. OS, Storage, and Local Neural Networks

A **64 GB microSD** card has been selected, with direct boot from the card. The primary candidate is an Ubuntu 22.04 LTS (or later) ARM64 image specifically for Orange Pi 5 Pro (with ROS 2 Humble); a more modern alternative is Ubuntu 24.04 LTS + ROS 2 Jazzy after checking board, audio, and LiDAR drivers. Select an image with working peripherals before installation; development can use a graphical desktop and then SSH.

| Software and data | Estimated size |
|---|---:|
| Ubuntu with graphical interface | 8–12 GB |
| Python and development tools | 2–5 GB |
| Ollama / llama.cpp | 1–3 GB |
| One 7–8B LLM, Q4 | 4–6 GB |
| Whisper STT | 0.2–1.5 GB |
| Piper / Silero TTS | 0.1–0.5 GB |
| ROS 2, SLAM, navigation | 3–6 GB |
| Maps and configuration | Up to 1 GB |
| Reserve for updates and experiments | 10 GB |
| **Total** | **~30–45 GB** |

Sizes are approximate and depend on the image and packages. Nominal 64 GB is approximately 59.6 GiB before formatting; avoid filling the storage completely.

### 5.1. LLM Sizes and Execution

Example model files from [Qwen3 in Ollama](https://ollama.com/library/qwen3/tags):

| Q4 Model | File size | On 16 GB RAM |
|---|---:|---|
| Qwen3 1.7B | 1.4 GB | Feasible |
| Qwen3 4B | 2.5 GB | Start with this model |
| Qwen3 8B | 5.2 GB | Try after 4B |
| Qwen3 14B | 9.3 GB | Limited context and other processes; test in practice |
| Qwen3 32B | 20 GB | Unsuitable for regular operation |

The weights are stored on disk; execution requires additional RAM for context and computation. The 4B and 8B models together occupy ~7.7 GB on disk (adding ~2.5 GB to the Section 5 estimate compared with only the 8B file). Run them one at a time; measure actual performance on Orange Pi. Start with Ollama/llama.cpp on the ARM64 CPU, then experiment with RKLLM/NPU. Models can be downloaded once and run locally without internet.

### 5.2. Voice

```mermaid
flowchart LR
    A["Microphone"] --> B["STT: Whisper / GigaAM"]
    B --> C["Local LLM"]
    C --> D["Validated command / target"]
    D --> E["ROS 2 / Nav2"]
    C --> F["TTS: Piper / Silero"]
    F --> G["Powered speaker"]
```

Example: "Go to the kitchen" → recognized text → valid command with the name of a saved waypoint → ROS 2 Nav2 accepts the target → spoken response "Command accepted." Report successful arrival only according to actual navigation status. Test commands without physical motion first. Emergency stop logic must be independent of speech recognition and the LLM.

### 5.3. microSD Write Endurance and Maps

- LiDAR streams measurements continuously, but SLAM does not require continuous disk logging of the stream. The working map resides in memory; save it on command or at infrequent checkpoints.
- Example: a 10 × 10 m grid at 5 cm resolution contains 200 × 200 cells (~40 KB for 8-bit PGM excluding header). Saved maps usually occupy tens of KB to a few MB; the pose graph may be larger.
- Keep `apartment.pgm` and `apartment.yaml` together; save the pose graph separately if needed. Record raw measurements and odometry using rosbag2 only during limited diagnostic sessions.
- Linux writes logs, caches, updates, and temporary files. Limit log volume and avoid continuous video/audio/raw-measurement recording unless necessary. Do not rely on intensive swap on microSD.
- Use a genuine, quality card; consider High Endurance if its performance is adequate. Service life cannot be guaranteed in advance: it depends on the card, write volume, and power interruptions. Shut down the OS correctly and keep external backups of maps and configuration.
- Add a 256 GB SSD when less than 10–15 GB remains free, continuous telemetry/video recording is required, many models are stored, or faster loading and greater storage endurance are desirable. A 500 GB SSD is unnecessary initially. An SSD does not increase RAM or automatically speed up token generation itself.

## 6. Pre-Purchase Compatibility Checklist

| Connection | Interface | Verification |
|---|---|---|
| Orange Pi — ESP32 | USB serial | Data cable, Linux ARM64, USB port, controller power |
| Orange Pi — RPLIDAR A1 | USB via standard adapter | Complete kit, 5 V power, ROS 2 driver and serial access |
| Orange Pi — microphone | Onboard; analog 3.5 mm if needed | Audio capture in selected OS, pinout and external microphone compatibility |
| Orange Pi — speaker | 3.5 mm audio + 5 V power | Powered speaker, audio support, 5 V supply headroom |
| Orange Pi — microSD | microSD | Genuine 64 GB card, boot image specifically for 5 Pro |
| Orange Pi — SSD (later) | M.2 M-Key NVMe 2280 | Size, PCIe 2.0 x1 compatibility; bootloader/image when migrating OS |
| ESP32 — MPU6050 | I2C | 3.3 V logic and power, pull-ups, address |
| ESP32 — drivers | GPIO/PWM | 3.3 V compatibility, common ground, behavior on communication loss |
| ESP32 — encoders | GPIO/pulses | Signal levels, 3.3 V supply if module supports it, pulse frequency; appropriate level shifting if 5 V |
| Drivers — motors | 12 V DC | Startup/stall current, continuous current rating and cooling, overvoltage protection |
| PSU — DC-DC — Orange Pi | 12 → 5 V | Polarity, stable 5 V under load, connectors, wire gauge, fuses |
| Motors — wheels — brackets — plate | Mechanical | Shaft shape/diameter, mounting geometry, wheel diameter, mass and torque, screw placement |
| LiDAR — top plate | Mechanical | Scanning height, level mounting, clear 360° view |

Matching interface names do not guarantee compatibility; verify electrical specifications, protocol, drivers, and mechanics. TB6612FNG (approximately 430 ₽) is suitable only if current compatibility is demonstrated; DRV8871 is also a candidate, not a confirmed solution. Do not use GPIO for motor power.

### 6.1. Orange Pi 5 Pro USB Port Allocation

| External port | Purpose |
|---|---|
| USB 2.0 Type-A (1) | ESP32-S3, USB serial |
| USB 2.0 Type-A (2) | RPLIDAR A1, standard USB adapter |
| USB 2.0 Type-A (3) | Reserve / temporary peripherals |
| USB 3.1 Gen 1 Type-A | Reserve for future USB camera |

Two additional USB 2.0 ports are routed to an internal pin header; using them requires a suitable cable/adapter with verified pinout. USB-C is for power and is not counted as a free data port. The onboard microphone does not occupy a USB port. During configuration, a temporary keyboard and mouse may use spare ports; SSH is used after setup. If more ports are needed, consider an appropriate USB hub with attention to peripheral power requirements.

## 7. Development Sequence

1. Install ARM64 Linux from microSD, configure SSH/Wi-Fi, and test cooling, power, storage, USB, and audio.
2. Run a local 4B LLM, test 8B, and integrate STT and optional TTS. Implement voice commands using test actions without motors.
3. Connect ESP32 over USB, flash motor/encoder control firmware, and configure timeout and emergency stop.
4. Assemble the wheeled base and debug low-speed manual control in an enclosed area.
5. Connect RPLIDAR A1: obtain LaserScan data and display it in RViz2. Initial LiDAR tests may use a temporary platform before chassis assembly; correct SLAM requires motion estimation and coordinate configuration.
6. Set up wheel odometry and IMU, publish TF, and run SLAM Toolbox. Build the 2D map and save it as PGM/YAML files, and the pose graph if needed.
7. Reload the map after reboot and configure AMCL and Nav2: navigation to a designated point, route planning, obstacle avoidance, and stopping. A 2D LiDAR cannot see obstacles above or below the beam; additional obstacle detection is needed for unrestricted operation.
8. Integrate voice control with allowed Nav2 targets (e.g. "kitchen"). Validate commands and execution status; motors remain under ESP32/ROS 2 control.
9. After bench testing, calculate power consumption and add autonomous power. Later: camera, computer vision, and voice assistant extensions.

Example of saving a map with SLAM running and Nav2 Map Server installed:

```bash
mkdir -p ~/maps
ros2 run nav2_map_server map_saver_cli -f ~/maps/apartment
```

Keep both files together. [ROS 2 mapping and map-saving example](https://linorobot.github.io/linorobot2/mapping/).

**First milestone:** a working Orange Pi with a local voice assistant. **Second milestone:** a self-propelled platform with a saved 2D map and navigation, initially powered by a tether.
