# Connecting CC1101 to CYD (Bruce Firmware)

This guide explains how to wire the **CC1101** radio module to the **ESP32-2432S028R (CYD)** specifically for use with the **Bruce** firmware.

## Wiring Map (Optimized for Bruce)

The Bruce firmware expects the CC1101 on the standard SPI bus. Use the **CN1** or **P3** expansion ports on the back of your CYD.


| CC1101 Pin | CYD GPIO | Connector | Notes |
|:---:|:---:|:---:|:---|
| **VCC** | **3V3** | P3 / CN1 | |
| **GND** | **GND** | P3 / CN1 | |
| **SCK** | **GPIO 18** | P3 / CN1 | Shared SPI Clock |
| **MISO** | **GPIO 19** | P3 / CN1 | Shared SPI MISO |
| **MOSI** | **GPIO 23** | P3 / CN1 | Shared SPI MOSI |
| **CSN** | **GPIO 5** | P3 / CN1 | **Chip Select** |
| **GDO0** | **GPIO 2** | CN1 | **Data Pin** (Required for Sub-GHz) |
| **GDO2** | **GPIO 27** | CN1 | Optional |

---

## Bruce Firmware Configuration

Once wired, you must enable the module in the software:

1. Power on your CYD and boot into **Bruce**.
2. Go to **RF** -> **Settings**.
3. Select **Radio Config**.
4. Set **Module Type** to `CC1101`.
5. Ensure the pins match:
   - **CS:** 5
   - **GDO0:** 2
6. **Save and Reboot.**

If successfully connected, the "No CC1101 found" error will disappear, and you can start scanning/sending frequencies.

---

## Pro-Tips for Bruce Users

*   **JST Connectors:** Most CYD boards use **JST 1.25mm** connectors for CN1. It is easier to buy pre-crimped JST cables than to solder directly to the tiny pads.
*   **Voltage Drops:** If Bruce crashes or the CC1101 fails to init during "Transmit", add a **10uF capacitor** between VCC and GND of the CC1101.
*   **Case Mod:** If you are 3D printing a case, the CC1101 usually fits behind the screen if you use the small "green" version of the module.

---
*Verified for Bruce Firmware on ESP32-2432S028R.*
