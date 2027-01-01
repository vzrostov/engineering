# AI Engineering Projects

The goal is to implement an engineering project while learning modern technologies and practical applications of artificial intelligence in physical devices.

## 1. Selected Projects

The original numbering is retained.

| No. | Project | Difficulty | Cost |
|---:|---|:---:|---:|
| 1 | Autonomous mobile robot | 4/5 | $250–$700 |
| 2 | Robotic manipulator | 4/5 | $200–$800 |
| 13 | Intelligent radio spectrum analyzer | 4/5 | $50–$400 |
| 15 | Acoustic direction finder | 4/5 | $50–$300 |
| 18 | Physical autonomous AI assistant | 3–4/5 | $100–$800 |

**Orange Pi 5 Pro, 16 GB — $440.** The computer is shared across projects and is not included in the equipment costs in the table. Prices are indicative and exclude tools.

### Brief Descriptions of the Selected Projects

#### No. 1. Autonomous Mobile Robot

![Autonomous mobile robot](https://repository-images.githubusercontent.com/712775291/b20b715e-7e61-40b4-b3e8-c0b56512b515)

Moves independently around an apartment, builds a map, recognizes objects, and avoids obstacles.

*Technologies:* ROS 2, SLAM, LiDAR, computer vision.

[Image source](https://github.com/topics/moveit2)

#### No. 2. Intelligent Robotic Manipulator

![Intelligent robotic manipulator](https://thinkrobotics.com/cdn/shop/files/2_57b6e93e-8648-4fe5-9d5d-0c7fa6610270.webp?v=1749634334)

Recognizes objects on a table, grasps them, and sorts them according to their purpose.

*Technologies:* Neural networks, kinematics, servo motors, image processing.

[Image source](https://thinkrobotics.com/products/aiarm-robot-arm-sorting-kit)

#### No. 13. Intelligent Radio Spectrum Analyzer

![Intelligent radio spectrum analyzer](https://www.sdrstore.eu/images/detailed/9/image_2023-12-28_012147948.png)

Receives radio signals, analyzes the spectrum, and classifies signal types.

*Technologies:* SDR, GNU Radio, DSP, neural networks.

[Image source](https://www.sdrstore.eu/software-defined-radio/instruments/rtl-sdr/)

#### No. 15. Acoustic Direction Finder

![Acoustic direction finder](https://www.mdpi.com/sensors/sensors-23-05061/article_deploy/html/images/sensors-23-05061-g001.png)

Determines the direction of sound sources and recognizes the types of sounds.

*Technologies:* Microphone arrays, beamforming, Audio AI, DSP.

[Image source](https://www.mdpi.com/1424-8220/23/11/5061)

#### No. 18. Physical Autonomous AI Assistant

![Physical autonomous AI assistant](https://cdn.hackaday.io/images/resize/600x600/5354331749275169864.jpg)

Sees, hears, speaks, remembers events, and controls connected devices using local models.

*Technologies:* LLM, VLM, RAG, speech-to-text, AI agents.

[Image source](https://hackaday.io/project/203263-matouch-ai-esp32s3-28-inch-tft-st7789v)

*The illustration shows the device concept, not an implementation of local AI.*

## 2. Hardware Reuse

Legend: **+** — required, **±** — optional, **−** — not required.

| Hardware | 1. Robot | 2. Manipulator | 13. Radio | 15. Acoustics | 18. Assistant |
|---|:---:|:---:|:---:|:---:|:---:|
| Raspberry Pi / Jetson / mini-PC | + | + | + | + | + |
| ESP32 microcontroller | + | + | − | ± | ± |
| Camera | ± | + | − | ± | + |
| Depth camera | ± | ± | − | − | ± |
| Microphone array | ± | − | − | + | + |
| Speaker | ± | − | − | − | + |
| LiDAR | + | − | − | − | − |
| IMU (gyroscope, accelerometer) | + | ± | − | − | − |
| Servo motors | ± | + | − | − | ± |
| Motors and wheeled base | + | − | − | − | − |
| SDR receiver | − | − | + | − | − |
| Radio antennas | − | − | + | − | − |
| Battery | ± | ± | ± | ± | ± |
| Power supply | + | + | + | + | + |
| Display | ± | − | ± | ± | ± |

Hardware of the same type is not always interchangeable: power supplies and servos may have different specifications. The table reflects the selected prototype concepts, not mandatory hardware for every possible implementation.

## 3. Project Compatibility

The first number is the count of hardware categories required by both projects; the second is the count shared but optional for at least one project. Counts are based on the table in Section 2.

| Project | No. 1 | No. 2 | No. 13 | No. 15 | No. 18 |
|---|:---:|:---:|:---:|:---:|:---:|
| No. 1 | — | 3+5 | 2+2 | 2+5 | 2+8 |
| No. 2 | 3+5 | — | 2+1 | 2+3 | 3+4 |
| No. 13 | 2+2 | 2+1 | — | 2+2 | 2+2 |
| No. 15 | 2+5 | 2+3 | 2+2 | — | 3+4 |
| No. 18 | 2+8 | 3+4 | 2+2 | 3+4 | — |

The count reflects shared categories, not guaranteed compatibility of specific models. Verify electrical and mechanical characteristics before reuse.

### Projects Worth Combining

| Combination | Shared hardware |
|---|---|
| 1 + 2 | Computer, camera, controller, some actuators |
| 1 + 18 | Computer, camera, microphones, speaker |
| 15 + 18 | Computer, microphone array, camera |
| 13 + others | Mainly the computer |

## 4. General-Purpose Hardware

### 4.1. Computing Module

![NVIDIA Jetson Orin Nano Developer Kit](https://makersupplies.sg/cdn/shop/files/1_72fda01c-7897-42da-8642-4aaeec621c86.png?v=1734505059)

*Example: NVIDIA Jetson Orin Nano. [Image source](https://makersupplies.sg/products/nvidia-jetson-orin-nano-super-developer-kit).*

A common computing platform for all five projects.

**The selected computing platform is the Orange Pi 5 Pro with 16 GB of RAM.** Jetson Orin Nano is shown as an alternative platform. Jetson Orin Nano Super — approximately $770 based on a previously considered offer; excluded from the selected platform budget.

![Orange Pi 5 Pro — top view with labeled interfaces and components](https://www.rcscomponents.kiev.ua/img/OrangePi5_Pro2.png)

*Orange Pi 5 Pro: location of USB, HDMI, GPIO, USB-C power, combination audio jack, and onboard microphone. [Image source](https://www.rcscomponents.kiev.ua/product/mikrokompiuter-orange-pi-5-pro-8gb_215741.html); the diagram applies to Orange Pi 5 Pro boards with different RAM capacities. [Manufacturer's manual](https://www.rcscomponents.kiev.ua/datasheets/OrangePi_5_Pro_RK3588S_User%20Manual.pdf).*

- Rockchip RK3588S, 16 GB LPDDR5, NPU up to 6 TOPS.
- 4 external USB Type-A ports: 1 × USB 3.1 Gen 1 and 3 × USB 2.0; two additional USB 2.0 ports on an internal header.
- Onboard microphone and combined 3.5 mm analog audio input/output.

### 4.2. Depth Camera

![Intel RealSense D435](https://content.etilize.com/650/1045331948.jpg?noimage=logo)

*Example: Intel RealSense D435. [Image source](https://www.pcnation.com/intel-82635awgdvkprq-2gw462).*

Robot, manipulator, AI assistant. Estimated RealSense D435 cost — $400–$500 based on previously considered offers; not required for the first robot prototype.

### 4.3. Microphone Array

![ReSpeaker USB Mic Array](https://shop.pimoroni.com/cdn/shop/products/respeaker-usb-mics-box-preview_1500x1500_crop_center.jpg?v=1603809328)

*Example: ReSpeaker USB Mic Array. [Image source](https://shop.pimoroni.com/products/respeaker-usb-mic-array?variant=32289255358547).*

Acoustic direction finder, AI assistant, mobile robot.

### 4.4. Microcontroller and Basic Hardware Selection

Two microcontroller families were considered as companions to the Orange Pi 5 Pro with 16 GB of RAM: **ESP32** and **STM32** (F1, F4, G4, and H7 series).

The STM32G4 has advantages in high-precision motor control, analog signal processing, and sophisticated electric drive development. However, none of the five projects under consideration strictly requires it.

The **Waveshare ESP32-S3-DEV-KIT-N32R16-M** has been selected as the general-purpose microcontroller:

- Dual-core processor up to 240 MHz.
- 32 MB Flash and 16 MB PSRAM.
- Wi-Fi and Bluetooth 5 LE.
- GPIO, UART, SPI, I2C, PWM support.
- Ability to control multiple motors and sensors.
- USB flashing and debugging without a separate programmer.

### 4.5. Practical Implementation of the Selected Project

Project No. 1 is the first implementation: a mobile robot with 2D indoor mapping and local voice control. Detailed components, costs, layout, power, storage, and development stages are covered in the separate document [Mobile_Robot_Project.md](Mobile_Robot_Project.md). The other directions remain in this overview.

### 4.6. Additional Components for Other Directions

| Hardware | Cost | Purpose |
|---|---:|---|
| PCA9685 | $5.49 | [Ampero](https://ampero.ru/product/pca9685-drayver-servoprivodov-16-kanalov); future manipulator with standard servos |
| LM358AP | $0.35 | Analog amplifier, audio experiments |
| TL431 and LM317T | $0.05 and $0.35 | Experiments with custom voltage regulation circuits; LM317T is unsuitable for powering the Orange Pi |

Indicative retail prices; not part of the current robot budget.

[Questions and decisions](Questions.md).

## 5. Conclusion

Projects 1, 2, 15, and 18 complement one another well. They can be treated as stages in developing a unified robotic system. Project 13 is largely independent and requires specialized radio equipment.

---

## 6. Other Projects Considered but Not Shortlisted

Five of the original 18 options were selected, as listed in Section 1. The remaining 13 are retained below for reference. The original numbering is preserved. The illustrations are examples of similar devices, not finalized designs.

#### No. 3. Quadruped Robot

![Quadruped robot](https://cdn.thingiverse.com/assets/a6/f1/88/ae/fe/large_display_badd7406-aa81-43bf-8059-d6f9a1117032.jpg)

Learns locomotion, spatial orientation, and obstacle traversal.

*Technologies:* Reinforcement learning, IMU, control systems.

[Image source](https://www.thingiverse.com/thing%3A5756566)

#### No. 4. Autonomous Surface Robot

![Autonomous surface robot](https://hackster.imgix.net/uploads/attachments/1748483/_d49r2u1Isr.blob?auto=&format=jpg)

Navigates to designated coordinates, surveys bodies of water, and collects environmental data.

*Technologies:* GPS, telemetry, autonomous navigation, sensor fusion.

[Image source](https://www.hackster.io/news/mapping-lakebeds-with-an-autonomous-solar-powered-boat-3f890ec69d1e)

#### No. 5. Industrial Quality Inspection System

![Industrial quality inspection system](https://www.edmundopticsus.com/static/images/solutions/22474ae9d.webp)

Detects defects in parts, circuit boards, and products using a camera.

*Technologies:* YOLO, OpenCV, neural network training, Edge AI.

[Image source](https://www.edmundopticsus.com/solutions.html)

#### No. 6. Intelligent Wildlife Monitoring Station

![Intelligent wildlife monitoring station](https://hibird.com/cdn/shop/files/K6_1.jpg?v=1766115695&width=1600)

Recognizes birds and animals, identifies their species, and records appearance statistics.

*Technologies:* Computer vision, classification, IoT, video stream processing.

[Image source](https://hibird.com/products/4k-solar-smart-bird-feeder-camera)

#### No. 7. Home 3D Scanner

![Home 3D scanner](https://habrastorage.org/r/w1560/getpro/habr/upload_files/348/1b4/8c9/3481b48c9fc4536b739452d8848db793.png)

Creates three-dimensional digital models of real objects using a camera.

*Technologies:* Photogrammetry, Gaussian splatting, 3D reconstruction.

[Image source](https://habr.com/ru/companies/top3dshop/articles/858676/)

#### No. 8. Touchless Control System

![Touchless control system](https://miro.medium.com/1%2AclagIwqV2gdz-UoAcpOKAg.png)

Controls a computer or physical devices with hand gestures.

*Technologies:* MediaPipe, pose recognition, HCI.

[Image source](https://medium.com/%40amineouahidialaoui/build-your-own-hand-detector-with-python-in-seconds-6c8ddb486d7d)

#### No. 9. Autonomous Smart Greenhouse

![Autonomous smart greenhouse](https://www.clex.kz/_next/image?q=75&url=https%3A%2F%2Fwww.clex.kz%2Fapi%2Fimages%2Farticles%2Fumnaya-teplica-na-esp32-avtopoliv-ventilyaciya-i-kontrol-klimata.jpg&w=3840)

Analyzes plant conditions and regulates irrigation, lighting, temperature, and humidity.

*Technologies:* ESP32, MQTT, IoT, forecasting, computer vision.

[Image source](https://www.clex.kz/articles/umnaya-teplica-na-esp32-avtopoliv-ventilyaciya-i-kontrol-klimata)

#### No. 10. Intelligent Weather Station

![Intelligent weather station](https://resources.ampheo.com/static/20260508/64a66ad1-eac9-4de3-a784-7156f46f87bf.png)

Collects local weather data and learns to predict weather changes.

*Technologies:* LoRa, time series, machine learning, stream analytics.

[Image source](https://www.ampheo.com/blog/how-to-build-a-smart-weather-station-with-sensors)

#### No. 11. Intelligent Energy Monitoring

![Intelligent energy monitoring](https://voltaware.com/img/blog/energy-bill-breakdown/customer-engagement-energy-utilities-cover.png)

Analyzes electricity consumption, identifies operating appliances from load patterns, and detects anomalies.

*Technologies:* Signal processing, NILM, time series, ML.

[Image source](https://voltaware.com/)

#### No. 12. Equipment Failure Prediction System

![Equipment failure prediction system](https://tecnologiaminera.com/imgPosts/1775836682PC6LAYNB.jpg)

Analyzes motor vibration, sound, and temperature to identify signs of faults.

*Technologies:* Predictive maintenance, FFT, TinyML, digital signal processing.

[Image source](https://tecnologiaminera.com/noticia/sensores-industriales-para-monitoreo-de-vibraciones-en-equipos-rotativos-tecnologias-clave-para-mantenimiento-predictivo-1775836682)

#### No. 14. Autonomous Communication Network

![Autonomous communication network](https://meshnology.com/cdn/shop/files/Heltec-V3-Case-for-ESP32-LoRa-_-Custom-Meshtastic-Shell-with-Antenna-_-USB-Ports_9.jpg?v=1765009867&width=1920)

Multiple physical devices exchange messages without internet access and adapt data transmission routes.

*Technologies:* LoRa, mesh networking, distributed systems, routing optimization.

[Image source](https://meshnology.com/it/products/heltec-v3-case-for-esp32-lora-custom-meshtastic-shell-with-antenna-usb-ports)

#### No. 16. Digital Twin of a Physical Device

![Digital twin of a physical device](https://media.licdn.com/dms/image/sync/v2/D4D27AQFvsaTYwwdQhQ/articleshare-shrink_800/B4DZmeZgXCJcAM-/0/1759299113769?e=2147483647&t=7mZdy1ZDa-WgkBxVCufETWihoR1Qtcpq2Th9Hxha_60&v=beta)

A physical mechanism and its virtual model operate in sync. AI predicts the behavior of the mechanism.

*Technologies:* Digital twin, simulation, telemetry, machine learning.

[Image source](https://www.linkedin.com/posts/zieglerr_digital-twins-just-got-an-upgrade-activity-7316066148997853184-jqga)

#### No. 17. Distributed Network of AI Devices

![Distributed network of AI devices](https://www.picocluster.com/cdn/shop/files/IMG_0281_Product.jpg?v=1720484239)

Multiple small computers jointly analyze data and distribute the computational workload.

*Technologies:* Edge computing, ONNX, distributed computing, federated learning.

[Image source](https://www.picocluster.com/products/pico-20-raspberry-pi5-cluster-8gb)
