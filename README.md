# Esp32_Setup
# ESP32 Setup in Arduino IDE

This guide explains how to install and configure **ESP32 boards** in the **Arduino IDE** so you can upload sketches to an ESP32 development board.

---

## Requirements

- Computer (Windows / macOS / Linux)
- Internet connection
- Arduino IDE (version 1.8.x or 2.x)
- ESP32 development board
- USB cable (data cable)

---

## Step 1: Install Arduino IDE

1. Download Arduino IDE from the official website:  
   https://www.arduino.cc/en/software
2. Install and launch the Arduino IDE.

---
## Step 2: Install Driver-CP210x

1. Go to:https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads
2. Download driver for your OS.
3. Windows users:CP210x Windows Driver ; MAC users: T--T
4. Locate and Extract All.
5. right click on x64.exe , select run as adminstrator.
6. complete the setup


---
## Step 3: Add ESP32 Board Manager URL

1. Open Arduino IDE.
2. Go to **File → Preferences**.
3. In the **Additional Boards Manager URLs** field, add the following URL:
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
4. Click **OK**.

> If you already have other URLs, separate them with a comma.

---

## Step 4: Install ESP32 Board Package

1. Go to **Tools → Board → Boards Manager**.
2. Search for **ESP32**.
3. Select **“esp32 by Espressif Systems”**.
4. Click **Install**.
5. Wait for the installation to complete.

---

## Step 5: Select ESP32 Board

1. Go to **Tools → Board**.
2. Select your ESP32 board
- **ESP32 Dev Module**

---

## Step 6: Select Port

1. Connect the ESP32 to your computer using a USB cable.
2. Go to **Tools → Port**.
3. Select the port where the ESP32 is connected:
- Windows: `COMx`
- macOS/Linux: `/dev/ttyUSBx` or `/dev/tty.SLAB_USBtoUART`

---



