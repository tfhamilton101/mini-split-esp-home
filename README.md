
# Converting a Sensibo Sky to ESPHome: 
Sensibo sky runs off an *ESP-WROOM-02D* this project will reflash the device using ESPHome allowing for local control of the device and removing the dependencies on remote servers.

## Pinout
| ESP-WROOM-02 Pin | Name | Connection on Sensibo Sky |
| :--- | :--- | :--- |
| IO2 | GPIO2 | I2C SDA (HDC1080 Temp/Humidity Sensor) |
| IO14 | GPIO14 | I2C SCL (HDC1080 Temp/Humidity Sensor) |
| IO13 | GPIO13 | Physical Push Button |
| IO15 | GPIO15 | IR Transmitter (Infrared LED) |
| IO4 | GPIO4 | IR Receiver (Infrared Photodiode) |
| IO12 | GPIO12 | Status LED |
| RXD | RXD0 | Serial Interface (UART Receive / Flashing) |
| TXD | TXD0 | Serial Interface (UART Transmit / Flashing) |
| GND | GND | Ground Reference |
| 3V3 | VCC | 3.3V Power Supply |

## Software Tools
Install ESPHome for building and flashing, and esptool for checking and backing up the original firmware:

```
pip install esphome esptool
```

## Flash Device
Boot device with GPIO_15 and GPIO_0 connected to GND to enter flash mode. If an esptool command resets the device, boot it into flash mode again before the next operation.

### Step A: Verify the Connection & Get Chip Info
Run this to make sure your computer sees the chip and that it is successfully in bootloader mode.
```
esptool flash-id
```
(Note: If you have multiple serial devices, specify the port before the command, e.g. `esptool --port /dev/ttyUSB0 flash-id`.)

### Step B: Erase the Flash Memory
Wipe the old firmware and flash layout clean to prevent any partition conflict issues:
```
esptool erase-flash
```

### Step C: Build and Flash the ESPHome Firmware
From the `sensibo` directory, run:
```
esphome run sensibo.yaml
```
ESPHome validates the configuration, builds and uploads the firmware, then displays logs. Select the USB serial port when prompted. To specify it directly, use `esphome run sensibo.yaml --device /dev/ttyUSB0`, replacing the port as needed. Ensure the device is in flash mode before uploading.



# Build and Flash ESPHome Daikin IR Firmware via CLI (No Home Assistant Add-on)

Follow these steps to compile, flash, and enroll an ESPHome Daikin IR controller using the local ESPHome CLI and Home Assistant's native ESPHome integration.

## 1. Create the Device Configuration
1. Create `secrets.yaml` in that directory:
2. Create the device YAML file (for example, `sensibo.yaml`) configured with `remote_transmitter`, optional `remote_receiver`, and the `daikin` climate platform:
- Verification: Run `esphome config sensibo.yaml` and confirm there are no configuration or validation errors.

## 2. Compile and Flash Over USB
1. Connect the microcontroller USB serial device. To enter bootloader mode, connect IO0 to ground while connecting USB or pressing RESET, then release.
2. Run:
   `esphome run sensibo.yaml`
3. Select the target serial port when prompted and wait for compilation, flashing, and log streaming to start.
- Verification: Confirm the serial logs show Wi-Fi connection, an IP address assignment, and the native API starting.

## 3. Enroll in Home Assistant
1. In Home Assistant, go to Settings > Devices & services.
2. Configure the discovered ESPHome device, or click Add Integration > ESPHome and enter the device hostname (.local) or IP address on port 6053.
3. Provide the `api.encryption.key` if prompted, then assign an area and finish.
- Verification: Confirm the ESPHome device shows as connected and the climate entity appears in Home Assistant.

## 4. Subsequent Over-the-Air (OTA) Updates
After initial flashing, push updates over Wi-Fi using:
esphome run sensibo.yaml --device daikin-ir.local
(Substitute the device's IP address if mDNS resolution is unavailable.)
- Verification: Confirm the CLI completes the OTA upload and reconnects to live logs over the network.

### Generating a 32-Byte Base64 Key on Linux

On Linux, open a terminal and generate a 32-byte random key encoded as Base64 using `openssl` (or `python3`):

`openssl rand -base64 32`

(Alternative with Python 3 if `openssl` is not installed:)

`python3 -c "import os, base64; print(base64.b64encode(os.urandom(32)).decode())"`

- Verification: Confirm the terminal prints a single line of text with no spaces or line breaks (typically 44 characters ending in `=`). Keep `secrets.yaml` out of public repositories or shared folders.