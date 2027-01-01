# Linux for Orange Pi 5 Pro

## 1. Choosing an Operating System

Computing platform: Orange Pi 5 Pro with 16 GB of RAM.

| OS | Characteristics |
|---|---|
| Ubuntu 22.04 LTS | Proven system with extensive documentation |
| Ubuntu 24.04 LTS | Modern packages, ROS 2 Jazzy. Preferred option |
| Debian | Stable, relatively lightweight system |
| Armbian | Linux adapted for single-board computers, based on Ubuntu or Debian |
| Android | Focused on multimedia applications; less convenient for our tasks |

**Ubuntu 24.04 LTS Desktop** is recommended as the common platform for all five engineering projects, provided that a suitable image for the Orange Pi 5 Pro is available.

Use an ARM64 image prepared specifically for this board. The regular Ubuntu installation image for a PC is not suitable. Check support for the NPU, GPU, GPIO, cameras, audio, and other peripherals for the specific image and kernel version.

## 2. Installing Ubuntu on microSD

### 2.1. Required Hardware and Software

| Component | Purpose |
|---|---|
| 64 GB microSD | Storage for the OS, applications, and the first AI models |
| Windows computer | Downloading and writing the OS image |
| Card reader | Connecting the microSD to the computer if it has no built-in reader |
| balenaEtcher | Writing the OS image to the memory card |

No hardware programmer is required.

### 2.2. Installation Procedure

1. Download the Ubuntu image for the Orange Pi 5 Pro.
2. Verify the checksum of the downloaded file (for example, SHA-256) if the manufacturer publishes one.
3. Extract the image from the archive if necessary.
4. Install [balenaEtcher](https://etcher.balena.io/) on the computer.
5. Connect the microSD through a card reader or built-in slot (use an adapter if necessary).
6. Select the OS image and the correct memory card in balenaEtcher.
7. Write the image. **All data on the selected card will be erased.**
8. Remove the microSD from the computer and insert it into the powered-off Orange Pi.
9. Connect a monitor, keyboard, and power for the initial setup.
10. Wait for Ubuntu to boot.
11. Change the default password if the image provides one.

Diagram:

```text
 Windows computer
        │
        ▼
   balenaEtcher
        │
        ▼
   Card reader
        │
        ▼
     microSD ─────► Orange Pi 5 Pro ─────► Ubuntu
```

## 3. Ubuntu Desktop and Server

| Capability | Desktop | Server |
|---|:---:|:---:|
| Graphical interface | + | − |
| Management over SSH | + | + |
| Local LLMs | + | + |
| Python and Docker | + | + |
| ROS 2 | + | + |
| RAM savings | − | + |
| Ease of getting started | High | Medium |

Starting with Desktop is recommended. Once the device is set up, the graphical interface can be disabled without reinstalling the OS.

### 3.1. Why Disable the Graphical Interface

| Resource | Effect of disabling |
|---|---|
| RAM | Approximately 0.7–2 GB is freed |
| CPU | Background load is reduced |
| GPU | Load from the desktop environment is reduced |
| Power consumption | May decrease, which is useful for a mobile robot |
| Storage space | Practically unchanged |

Disabling the graphical interface does not delete its files. To free up storage space, remove the desktop environment and unneeded packages.

### 3.2. Switching Modes

Before disabling the graphical interface, save open documents and verify SSH access if remote management is planned.

Switch to console mode (the graphical session will be terminated):

```bash
sudo systemctl isolate multi-user.target
```

Return to the graphical interface:

```bash
sudo systemctl isolate graphical.target
```

To always boot into console mode:

```bash
sudo systemctl set-default multi-user.target
```

To restore automatic booting into the graphical interface:

```bash
sudo systemctl set-default graphical.target
```

These commands are intended for a system with systemd and an installed desktop environment.

## 4. Storage Capacity Requirements

| Component | Approximate size |
|---|---:|
| Ubuntu Server | 3–6 GB |
| Ubuntu Desktop | 8–15 GB |
| Python, Docker, ROS 2 | 3–8 GB |
| 3B LLM (4-bit) | 2–3 GB |
| 7B LLM (4-bit) | 4–5 GB |
| 14B LLM (4-bit) | 8–10 GB |
| Speech recognition and vision models | 1–5 GB |

These sizes are approximate and depend on the OS build, models, and installed packages. Leave free space for updates, logs, containers, and temporary files.

A 64 GB microSD is sufficient for initially learning the technologies and experimenting with several small local models. The main limitation when running large LLMs will be RAM (16 GB), including memory for the model context and other processes.

Moving to an NVMe SSD is recommended later.

## 5. NVMe SSD

An NVMe SSD is a solid-state drive with no moving parts. On the Orange Pi 5 Pro, a compatible drive is installed directly in the M.2 slot on the board.

- **M.2** — a form factor and physical connector type.
- **PCIe (PCI Express)** — a data transfer interface.
- **NVMe** — a protocol for exchanging data with the drive over PCIe.

When choosing an SSD, check the drive type and dimensions supported by the board and whether the drive can be secured. Not every M.2 drive supports NVMe: M.2 SATA drives also exist.

### 5.1. Comparison of microSD and NVMe SSD

| Characteristic | microSD | NVMe SSD |
|---|---|---|
| Read speed | Approximately 30–100 MB/s | Up to 500 MB/s on the Orange Pi 5 Pro (theoretical PCIe 2.0 x1 limit) |
| Write endurance | Usually lower | Usually higher |
| Typical capacity | 32–256 GB | 256–2000 GB |
| Interface | SD | PCIe |
| OS installation | Yes | Yes, if booting from NVMe is supported |
| AI model storage | Yes | Yes |

Actual speed depends on the drive and the bandwidth of the board's interface.

An SSD speeds up loading of the OS, applications, and AI models. Once a model is loaded into RAM, response generation speed is determined mainly by computing resources and RAM bandwidth, not by SSD speed.

### 5.2. Mounting the SSD on the Board

The drive sits parallel to the main board:

1. Insert the SSD into the M.2 slot at a slight angle.
2. Lower the free end of the drive onto the standoff.
3. Secure it with a screw.

Simplified diagram (side view):

```text
      M.2 slot        NVMe SSD            Screw
         ┌───┐══════════════════════════════╤
         │   │                              │
═════════╧═══╧══════════════════════════════╧══
                 Orange Pi board        Standoff
```

A properly secured drive does not wobble and should not come loose under the normal vibrations of a mobile robot.

### 5.3. Use in a Mobile Robot

Advantages of an NVMe SSD:

- No moving parts.
- Small size and weight.
- Resistance to normal vibrations.
- No connecting cables.
- Compact placement directly on the board.

When designing the enclosure, allow space under the Orange Pi for the SSD, standoffs, and cooling. Avoid bending the drive or letting it touch metal parts of the enclosure.

### 5.4. Installing the System on an NVMe SSD

> **These steps are needed only if you decide to use an NVMe SSD.** They are not required for running from microSD: section 2 is sufficient.

Drive requirements: M.2 M-Key, 2280, NVMe. The board's slot operates in PCIe 2.0 x1 mode, with a theoretical maximum of 500 MB/s. PCIe 3.0 and 4.0 drives are compatible but will not run faster than this limit.

Two boot methods are available:

| Method | Requirements | Details |
|---|---|---|
| microSD + NVMe (recommended) | The microSD stays in the board | No soldering needed. The microSD holds only the bootloader; the system runs from NVMe |
| SPI Flash + NVMe | Solder an SPI Flash chip (XM25QU128CWIQT08Q) | No microSD needed. The chip is not installed at the factory; eMMC does not work when it is used |

Installation procedure for the microSD + NVMe method:

1. Save the files you need from the microSD to another computer. This is a fresh system installation, not a migration: settings and programs are not copied, and **the contents of both the microSD and the NVMe drive will be destroyed**.
2. Shut down the board, disconnect the power, then install and secure the SSD (section 5.2).
3. Boot from the microSD and check that the drive has been detected:

   ```bash
   sudo fdisk -l | grep nvme0n1
   ```

   If the output is empty, do not continue: check the SSD's installation and compatibility.

4. From the Orange Pi downloads page, download the system image for the Orange Pi 5 Pro and the bootloader file `rkspi_loader.img`. Copy both files to the board. If the image is a `.7z`, `.xz`, or `.gz` archive, extract it to an `.img` file first.
5. Write the image to the NVMe drive, substituting your file name:

   ```bash
   sudo dd bs=1M if=IMAGE_NAME.img of=/dev/nvme0n1 status=progress
   sudo sync
   ```

6. Make sure the system is currently booted from the microSD, and identify the card's device name:

   ```bash
   findmnt -n -o SOURCE /
   ```

   Output such as `/dev/mmcblk1p2` means that the card is `/dev/mmcblk1` (without `p2`). If the output contains `nvme`, stop.

7. Write the bootloader to the microSD, substituting the card name from the previous step. After this, the card will no longer boot on its own without the NVMe drive:

   ```bash
   sudo dd if=rkspi_loader.img of=/dev/mmcblk1
   sudo sync
   ```

8. Shut down the board with `sudo poweroff`, **leave the microSD in its slot**, and turn the board on again.
9. Check that the system is running from NVMe:

   ```bash
   findmnt -n -o SOURCE /
   ```

   The output should start with `/dev/nvme0n1`.

10. Change the default password with `passwd`, restore the saved files, and reinstall programs and AI models.

Source: [Orange Pi 5 Pro User Manual](../hardware/OrangePi_5_Pro_RK3588S_User_Manual.pdf), sections 2.6 (microSD + NVMe) and 2.7 (SPI Flash + NVMe).

## 6. Final Decision

1. Start with a 64 GB microSD and a suitable Ubuntu 24.04 LTS Desktop image.
2. Install the OS using a computer and a card reader.
3. Learn to run local LLMs, speech recognition, and computer vision.
4. Disable the graphical interface when necessary to save resources.
5. If necessary (for example, if space runs out), install a compatible NVMe SSD and install the system on it as described in section 5.4.
