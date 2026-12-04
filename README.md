# Raspberry Pi Zero 2 W – Batocera Linux Emulation Console

This project covers setting up an embedded Linux distribution (**Batocera Linux**) on an ARM-based single-board computer, the **Raspberry Pi Zero 2 W**, to build a compact emulation console running on an external monitor. The work includes boot configuration, HDMI video/audio output, wireless network file management, controller mapping, and performance optimization under low RAM (512 MB).

## Hardware Used
- **Raspberry Pi Zero 2 W** (Quad-core ARM Cortex-A53, 512 MB RAM)
- High-speed microSD card (operating system and storage)
- Mini HDMI to HDMI adapter/cable and external monitor
- 5V power supply (adapter / USB powerbank)
- USB / Bluetooth game controller and keyboard

## Technical Steps Performed

**1. Operating System Installation and Boot**
- Flashing the Batocera Linux image compatible with the Raspberry Pi Zero 2 W hardware architecture onto the microSD card.
- Verifying automatic filesystem partition expansion and stable boot during initial startup.

**2. Video, Audio, and Power Verification**
- Outputting video to an external monitor via Mini HDMI, and configuring resolution, scaling, and audio output.
- Monitoring undervoltage and thermal stability under load on a 5V power supply.

**3. Network and System File Access**
- Configuring the wireless network (Wi-Fi) connection.
- Accessing system directories over the local network to edit configurations and transfer files.

**4. Controller and Emulator Optimization**
- Configuring input mapping for the game controller and keyboard.
- Selecting emulator cores suited to the Raspberry Pi Zero 2 W's 512 MB RAM and CPU limits, and running FPS and responsiveness tests.

## Key Takeaways
- Embedded Linux image installation and boot management on ARM-based single-board computers
- Accessing and configuring Linux system directories over a local network
- Performance and power stability analysis under constrained hardware resources (512 MB RAM)

## Demo

https://github.com/user-attachments/assets/3bd7dbea-6a79-4520-ba28-096c212583da

https://github.com/user-attachments/assets/9c1cae8b-0afd-445d-8b92-37b7df95b557


