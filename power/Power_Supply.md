# Mobile Robot Power Supply System

## 1. Objective

Develop a unified power supply system for a mobile robot based on the Orange Pi 5 Pro (16 GB) and ESP32-S3. Provide two operating modes:

- Stationary — powered by an external mains power supply during development and testing.
- Autonomous — powered by a battery installed on the robot.

Where possible, reuse the same converters, power distribution and protection components in both modes to avoid purchasing equipment twice.

**The main principle is to select power equipment with future requirements in mind.** Design the power system for future expansion and autonomous operation. Purchase the battery and charging module at the final stage. When selecting and purchasing the other components, consider their mutual compatibility, power reserve and operating voltage ranges in advance, including compatibility with the future battery system.

Select all onboard power components with consideration for their dimensions, weight and ability to be mounted on the robot chassis or frame. Keep the mains power supply as an external stationary device.

## 2. Power Consumers

| Equipment | Voltage | Estimated current | Power source |
|---|---:|---|---|
| Orange Pi 5 Pro, including connected peripherals | 5 V | Supply rated up to 5 A (25 W) | Onboard DC-DC, 5 V rail |
| ESP32-S3 development board | 5 V | 0.1–0.5 A | Orange Pi USB or separate 5 V rail |
| LiDAR | 5 V | 0.4–1 A | Orange Pi USB (if port current rating permits) or separate 5 V rail |
| Microphone | 3.3–5 V | Up to 0.1 A | Orange Pi or ESP32-S3, depending on module interface and voltage |
| Speaker with amplifier (optional) | 5 V | 0.2–1 A | Separate 5 V rail |
| USB camera (optional) | 5 V | 0.2–0.5 A | Orange Pi USB |
| Fan | 5 V | 0.1–0.3 A | Orange Pi connector or separate 5 V rail |
| Two geared motors | 6 or 12 V (TBD) | Preliminary total for both motors: operating 0.2–1.6 A; peak 0.8–3 A | Through the driver from a separate motor rail; DC-DC if required |
| Motor driver | Power stage: according to selected motor; logic levels: model dependent | Logic: approximately 0.005–0.03 A; power current depends on motors | Separate motor rail; logic supply, if needed, according to driver requirements |

Powering peripherals through the Orange Pi simplifies wiring but is limited by the port current ratings and overall power budget. A separate DC-DC rail reduces the load on the computer and allows separate protection. When externally powering peripherals, provide compatible signal connections, a common GND where required, and prevent USB backfeeding. The final connection method depends on the specific modules. Motor voltage is not yet selected: 6 V and 12 V are under consideration. For 12 V, a candidate is [DRV8871](https://www.ti.com/product/DRV8871), with a 6.5–45 V power supply range; it is unsuitable for 6 V. Direct motor rail supply is permissible only if the motor and driver support the entire source voltage range; otherwise a DC-DC converter is required.

> *An ESP32-S3 development board (DevKit) is a ready-made printed circuit board with an ESP32-S3 microcontroller module, memory, antenna, voltage regulator, USB connector, buttons and GPIO pins. It allows programming the microcontroller, connecting sensors and controlling motors through a driver without designing a custom PCB. Mount the board on the robot frame.*

> *A geared motor is an electric motor with a gearbox that reduces rotational speed and increases torque.*
>
> *A motor driver is an electronic board that controls motor speed and direction according to microcontroller commands.*
>
> *Stall current is the elevated current drawn by a motor when voltage is applied while its shaft is blocked. For example, a motor may draw 0.5 A during normal operation and 3 A when stalled. This current must be considered when selecting the driver and power supply.*
>
> *Motor current flows through the driver's power stage and is counted only once; the driver's own consumption and conversion losses are accounted for separately. These ranges apply to small geared motors and do not represent the limits of all motors.*

These values are preliminary estimates. Do not count peripherals powered through the Orange Pi twice. The 5 A figure is the recommended current rating of the computer's power supply, not its constant consumption.

> *A power supply maintains a specified voltage, while the current drawn is determined by the electrical characteristics and operating load of the device. According to Ohm's law (I = U / R), increasing the resistance of a resistive load at constant voltage reduces current. With parallel-connected loads, their currents are added.*
>
> *The consumption of peripherals powered through the computer is included in the total current at the computer's power input. Devices connected directly to the power supply are counted separately. Exceeding the supply's capacity may cause voltage sag, protection activation or computer restarts.*

For the first Orange Pi 5 Pro startup, use regulated **5 V / 5 A power through USB-C**, the manufacturer's recommended method. Power through the 5V and GND pins of the 40-pin header is also possible, provided the documentation requirements, polarity and pin current ratings are observed. Select the onboard connection method later.

> *USB Power Delivery (USB PD) is a protocol for negotiating voltage and allowable current between a source and a consumer through the USB-C CC pins. The Orange Pi 5 Pro accepts fixed 5 V and does not negotiate PD modes. Therefore, a universal charger's or power bank's advertised wattage alone does not establish that it can supply 5 A at 5 V.*

## 3. Options Considered

| Option | Estimated cost | Stationary operation | Autonomous operation | Limitations |
|---|---:|:---:|:---:|---|
| 5 V / 5 A USB-C mains power supply | $8.90–$15 | Yes | No | Intended primarily for the computer |
| Mains power supply and onboard DC-DC converter | See Section 5 | Yes | After adding a battery | Specifications selected for future loads |
| Waveshare UPS Module 3S with three 18650 cells | About $46 | Yes, subject to power limits | Yes | Regulated 5 V output limited to 5 A |

Prices are estimates from the discussion; availability and prices have not been rechecked. Prices are in US dollars.

### 3.1. Waveshare UPS Module 3S

- Regulated 5 V / 5 A output.
- Regulated 3.3 V / 0.3 A output.
- Additional unregulated battery pack output (approximately 9–12.6 V; manufacturer documentation specifies 2 A for the corresponding connector).
- Three identical compatible 18650 lithium-ion cells.
- Battery protection and balancing, simultaneous load powering and charging capability, I2C monitoring.
- Board dimensions: 60 × 93 mm.

The supplied 12.6 V / 2 A charger provides up to 25.2 W at the input. Under high load, accounting for conversion losses, the batteries may discharge even while the unit is connected to mains power.

The module is suitable for autonomous computer power within its specifications. Its suitability for powering the entire robot, including motors, has not yet been confirmed. Outputs cannot be treated as independent sources delivering their maximum power simultaneously.

Sources and products:

- [Waveshare UPS Module 3S — manufacturer](https://www.waveshare.com/ups-module-3s.htm).
- [Waveshare documentation](https://www.waveshare.com/wiki/UPS_Module_3S).
- [Waveshare UPS Module 3S, EU — Yandex Market](https://market.yandex.ru/card/waveshare-modul-bespereboynogo-pitaniya-ups-module-3s-eu-power-plug/4690974470).
- [5 V / 5 A USB-C mains power supply — Repka Pi](https://repka-pi.ru/product/70).

### 3.2. Alternative UPS Modules

| Model | Output | Batteries | Estimated module price | Limitations |
|---|---|---|---:|---|
| Waveshare UPS HAT (B) | 5 V / up to 5 A | 2 × 18650 | [$21.79](https://www.ozon.ru/product/4103522992/) | Recommended not to exceed 4 A under sustained high load; verify individual USB output current |
| Waveshare UPS Module 3S | 5 V / 5 A | 3 × 18650 | [$35.73](https://market.yandex.ru/card/waveshare-modul-bespereboynogo-pitaniya-ups-module-3s-eu-power-plug/4690974470) | Total power limitations; universal cable connection |
| Waveshare UPS HAT (E) | 5 V / up to 6 A | 4 × 21700 | [$42.40](https://amperkot.ru/msk/catalog/modul_rasshireniya_waveshare_ups_hat__e_dlya_raspberry_pi_421700_li_byistraya_zaryadka_5v_6a-41181053.html) | Designed for Raspberry Pi; verify current rating and compatibility of the specific output connector |
| Geekworm X1200 / X1202 | 5.1 V / 5 A | 2 or 4 × 18650 | $48–$52 | Automatic shutdown without a Raspberry Pi 5; exclude from this project |

Batteries are generally not included in the base package. Check availability, package contents and prices before purchasing.

### 3.3. Modular Power System

Prefer considering separate modules: a mains power supply, DC-DC converters, a protected battery, a charging module and a power source selector. This approach allows components to be purchased as needed, tested independently and expanded. Ready-made UPS modules remain an alternative if their current and power limitations prove acceptable.

## 4. Preliminary Power Architecture

### 4.1. Stationary Operation — First Stage

```mermaid
flowchart TD
    A["220 V AC outlet"] --> B["External mains power supply"]
    B --> S["Main load power switch"]
    S --> C["Onboard DC-DC: 5 V"]
    C --> D["Orange Pi 5 Pro"]
    C -. Later .-> E["ESP32-S3 and sensors"]
    S -. Later .-> ESTOP["Emergency drive power cutoff"]
    ESTOP --> F["Motor rail (6 or 12 V; DC-DC if required)"]
    F --> G["Driver and motors"]
```

The mains power supply remains outside the robot. Onboard converters, power distribution and protection are mounted on the chassis. Only the Orange Pi is connected at the first stage. Later, the mains supply enables testing peripherals, motors and the wheeled platform without a battery.

> *DC-DC (Direct Current to Direct Current) is a DC voltage converter. A regulated output maintains a specified voltage as the input voltage and load vary within the rated operating limits. For example, a converter can maintain 5 V while battery voltage falls from 12.6 to 9 V if its specifications cover that entire range. Step-down converters are called buck converters, step-up converters are called boost converters, and combined step-up/step-down converters are called buck-boost converters.*

### 4.2. Expansion to Autonomous Operation

```mermaid
flowchart TD
    A["External mains power supply"] --> C["Power source selection"]
    A --> Q["Charging module — under consideration"]
    Q --> B["Battery with BMS"]
    B --> C
    C --> S["Main load power switch"]
    S --> D["DC-DC: regulated 5 V"]
    S --> ESTOP["Emergency drive power cutoff"]
    ESTOP --> E["Motor rail: 6 or 12 V; DC-DC if required"]
    D --> F["Orange Pi 5 Pro"]
    D --> G["ESP32-S3 and sensors"]
    E --> H["Motor driver"]
    H --> I["Left motor"]
    H --> J["Right motor"]
```

This is a functional diagram, not a wiring diagram. A selector or power management system selects the mains source or battery and prevents reverse current. When manual switching is selected, shutting down the computer first is acceptable. Automatic switching and operation during charging remain open questions.

Allow for the possibility of using one external mains power supply to power the robot and charge the battery. Two mutually exclusive options are under consideration: Li-ion 3S (11.1 V nominal, charging up to 12.6 V) and LiFePO4 4S (12.8 V nominal, charging up to 14.6 V). Each requires a compatible charger with the appropriate charging profile; with a 12 V input, it must be able to boost voltage. Never use a 14.6 V charger for Li-ion 3S. An ordinary DC-DC converter and BMS cannot replace a charging controller. Determine the need for this function and the charging module specifications at the final stage.

> *BMS (Battery Management System) manages the battery and protects against overcharging, overdischarging, overload and short circuits. Depending on the model, it also supports cell balancing and temperature monitoring.*
>
> *3S2P is a battery configuration with three series-connected groups of two parallel cells each. Series connection increases voltage; parallel connection increases capacity and permissible total current when supported by the cells and BMS.*
>
> *A power source selector is a device that selects a power source from several available sources. Switching may be manual or automatic.*
>
> *A charging module is a specialized electronic board that controls battery charging voltage and current from an external source. Select it according to battery chemistry and the number of cells in series; the BMS performs protection functions.*
>
> *CC/CV (Constant Current / Constant Voltage) is a lithium-ion charging method that first maintains constant current and then constant voltage while gradually decreasing the current.*

Provide a separate motor power rail to prevent motor startup currents from restarting the computer. The main load switch and emergency drive cutoff are separate devices. The emergency cutoff disconnects motor power while keeping the Orange Pi and ESP32 powered. Select switching hardware for the DC voltage and peak current, verify safe stopping and prevent unintended restart of motion. Select cables, connectors and fuses according to actual loads.

## 5. Work and Procurement Stages

### 5.1. Stage 1 — Powering and Testing the Orange Pi (Current Task)

**Select power equipment with the future robot system in mind.** First check existing power supplies. If none are suitable, select an external mains power supply and a separate onboard DC-DC converter compatible with the selected supply and anticipated future battery voltage range.

- Select an expandable mains power supply and converter before purchasing, considering more than the computer's initial consumption.
- Verify power ratings, output voltage, polarity and connection quality before the first startup.
- Power the Orange Pi with regulated 5 V through USB-C, with the recommended 5 A current rating.
- Verify operating system boot and power stability under computational load.

### 5.2. Subsequent Stages — Preliminary Plan

Refine the order and scope of work after the first stage based on test results.

| Stage | Equipment to purchase | Tests |
|---|---|---|
| 2. Peripherals | As required: ESP32-S3, microphone, LiDAR and other devices | Peripheral operation, total 5 V rail consumption, power supply load |
| 3. Mobile platform | Geared motors, driver, separate DC-DC converter if required, chassis and wheels | Motion, startup currents, absence of computer power sags. Test from mains supply through a low-voltage cable |
| 4. Autonomous power (final stage) | Battery with BMS, compatible charger, selector if required | Battery operation, runtime, charging and switching between sources |

The battery and charging module are not needed to begin development. Initially test the wheeled platform with the wheels lifted or in a restricted area, ensuring sufficient low-voltage cable length and preventing it from getting under the wheels. The mains adapter remains outside the moving assembly.

### 5.3. Preliminary Power Budget

The models are listed for comparison and budget estimation, not as an approved purchase list.

| Stage | Component | Price |
|---|---|---:|
| 1 | [Mean Well GST120A12-R7B](https://dip8.ru/shop/product/gst120a12_r7b_mean/) — 12 V / 8.5 A, 102 W (check mating DIN-4P connector) | $32.65 |
| 1 | Onboard DC-DC 5 V / up to 10 A — budget allowance ([Daygreen B10-1224-05](https://daygreen.com/products/12v-24v-to-5v-10a-50w-dc-dc-step-down-converter-voltage-regulator-smaller-type) is a price example only, not approved for purchase) | $7.50 |
| 1 | Multimeter | $5–$10 |
| 1–3 | Cables, connectors, fuses and switches (shared allowance) | $15–$25 |
| 3 | [Adjustable DC-DC 6–40 V / up to 10 A](https://amperkot.ru/products/ponizhayuschiy_dcdc_preobrazovatel_10a_640_1235v_0210a/40219843.html) — step-down converter, example for 6 V motors if required | $5.15 |
| 4 | [Li-Ion 3S2P, 11.1 V / 5.2 Ah / 8 A with BMS](https://zapas-m.ru/shop/UID_li_ion_akkumulyatornaya_batareya_11_1v_3s2p_6x1x1_8a.html) — Li-ion battery example (alternative to LiFePO4) | $37.84 |
| 4 | Charging module powered by the mains supply, matched to battery chemistry | TBD |
| 4 | Power source selector (if needed) | TBD |
| | **Subtotal for Li-ion** (including motor DC-DC allowance, excluding charging module and selector) | **$103.14–$118.14** |

A buck-boost DC-DC converter is required for a regulated 12 V motor supply from Li-ion 3S (9–12.6 V). The step-down module price in the table is a preliminary allowance; finalize the converter type, ratings and cost after selecting the motors and battery.

Alternative battery pack: [LiFePO4 NPP 12.8 V / 12 Ah, 154 Wh](https://www.wildberries.ru/catalog/238409476/detail.aspx) — $50.25; compatible 14.6 V / 2 A charger — $10 (separate mains charger, not a charging module powered by the common PSU). This option is excluded from the table subtotal; do not purchase both batteries. Finalize the selection and autonomous power budget at the final stage.

Alternative mains power supply for comparison: [Mean Well GST60A12-P1J](https://dip8.ru/shop/product/gst60a12_p1j_mean/), 12 V / 5 A (60 W), $17.80. Its power is sufficient for initial computer operation with a suitable converter, but the ability to power all future loads and charge the battery must be calculated.

Approximately 40–50 W was considered for robot operation without charging; simultaneous Li-ion 3S charging at 12.6 V / 2 A adds up to 25.2 W, while LiFePO4 4S charging at 14.6 V / 2 A adds up to 29.2 W, plus losses and a reserve for startup currents. Therefore, 100–120 W is a preliminary target for an expandable mains power supply, not an approved requirement. Calculate from actual loads.

Daygreen has an 11–30 V input range according to the [manufacturer specification](https://daygreen.com/products/12v-24v-to-5v-10a-50w-dc-dc-step-down-converter-voltage-regulator-smaller-type), so it does not cover the entire anticipated Li-ion 3S range (9–12.6 V). Compatibility with LiFePO4 4S also requires checking BMS cutoff, voltage sag and the selected battery’s permissible range. Before buying, select a converter with a suitable input range for both battery options and a confirmed continuous current rating, or first settle the battery chemistry. The adjustable module's maximum current also requires verification under actual cooling conditions. The battery listed in the table is an example; select final discharge current and capacity after drive testing.

Prices are indicative, based on previously considered offers. The cable and protection allowance is shared across the project; do not add it again to the corresponding mobile robot budget item. A single estimate from the DIP8 listing is used for GST120A12-R7B; verify availability and final cost before purchase. Peripheral, motor, driver and mechanical costs are excluded.

## 6. Open Questions

The current list of power-related questions and decisions is maintained in the [central document](../Questions.md).

## ⚠️ 7. Power Connection Safety Rules

> [!CAUTION]
> **Before connecting equipment, verify voltage, permissible current and polarity.**
>
> - With **parallel connections**, all loads receive the same voltage and their currents are added. The power supply must provide the total current with a reserve.
> - With **series connections**, the same current flows through all loads and the supply voltage is distributed among them. The voltage across each load must not exceed its rating. Connect the robot's computer and peripherals in parallel to their respective power rails.
> - Use regulated **5 V / 5 A** power for the Orange Pi 5 Pro; use USB-C for the first startup. Exceeding the allowed voltage may damage the board.
> - A higher maximum supply current does not itself increase the current drawn by a functioning device. However, a powerful source can overheat wires during a short circuit. Select cables, connectors and protection for each rail according to its permissible current.
> - Before connecting the computer, check DC-DC output voltage and polarity with a multimeter; separately verify the current ratings of the cable and connector.
> - Do not directly connect the mains supply and battery outputs. Use a suitable switching circuit with reverse-current protection.
> - Charge the battery only with a compatible charger or dedicated charging controller. A BMS does not replace a charger.
