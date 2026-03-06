# Connecting CC1101 to CYD with Bruce Firmware

## 1. Hardware Connection

Use the following pins exactly as shown:

| CC1101 Pin | GPIO ESP32 | CYD Label | CYD Connector |
|------------|------------|-----------|---------------|
| SCK        | GPIO 18    | CLK       | P4            |
| MOSI       | GPIO 23    | CMD       | P4            |
| MISO       | GPIO 19    | DAT0      | P4            |
| CSN (CS)   | GPIO 27    | IO27      | CN1           |
| GDO0       | GPIO 22    | IO22      | CN1           |
| VCC        | 3.3V       | 3.3V      | Power rail    |
| GND        | GND        | GND       | Power rail    |

**⚠️ Important:** CC1101 runs on **3.3V only**. Connecting to 5V will destroy the module.

## 2. Bruce Firmware Configuration

1. **Flash the firmware** (if not already done):
   [bruce.computer/flasher](https://bruce.computer/flasher) – select your CYD model.

2. **Connect to Bruce's AP**
   After boot, ESP32 creates a WiFi network named "Bruce-AP". Connect to it.

3. **Open web interface**
   In a browser, go to `192.168.4.1`.

4. **Set up radio pins**
   Navigate to **RF** → **Settings** → **Radio Config** and set:
   - **Module Type:** CC1101
   - **CS pin:** 27
   - **GDO0 pin:** 22
   - SPI pins are fixed (SCK=18, MOSI=23, MISO=19) – no changes needed

5. **Save and Reboot**

If successfully connected, the "No CC1101 found" error will disappear.

## 3. Troubleshooting

### Module not detected
- **Power:** Verify 3.3V at module VCC and GND
- **Check connections:** Verify all wires match the pin table
