# Vaiotech KW 600 Rowi2

This project is the home of the [ESPHome][esphome] firmware for the [Vaiotech KW600][vaiotech].

<img src="./docs/rowi2.png" alt="Vaiotech KW600" width="400">

> **Note:**
> If you intend to integrate your device with Home Assistant, please ensure you order the **ESPHome firmware** version of Rowi2. The default firmware does **not** support Home Assistant integration.

Rowi2 is available in two different versions:
- **Default Rowi firmware:** Local REST API & MQTT integration
- **ESPHome firmware:** For Home Assistant and custom automation

There are two external sensors available:
- Temperature and Humidity
- Temperature, Humidity, and Air Quality

Details and technical specs: [Rowi2 Specifications][vaiotech-tech]
Where to buy: [Kiwi Warmer Online Shop][vaiotech-shop]

---

## ESPHome Firmware Features

- Onboard device to Home Assistant using [Improv-BLE][onboarding]
- **Bluetooth proxy:** Acts as a BLE proxy to relay Bluetooth Low Energy devices to Home Assistant, with a "Bluetooth Scanning" switch to enable/disable BLE scanning and advertisement forwarding
- Temperature and humidity offset
- Option to calibrate voltage, current, power, and energy
- Factory reset device by pressing button for over 10 seconds
- **Automatic firmware updates:** The ESPHome factory firmware supports auto-update for new releases

---

## LED Status & Light Modes

The RGB LED on the Rowi2 device indicates the current state:

| State                                  | Color / Effect           | Description                                      |
|----------------------------------------|--------------------------|--------------------------------------------------|
| **Improv BLE (Onboarding)**            | Aqua, Fast Pulse         | Device is in onboarding mode (see notes)         |
| **Initialization (WiFi connected)**    | Solid White              | Device is initializing, WiFi connected           |
| **Initialization (WiFi not connected)**| Magenta, Slow Pulse      | Device is initializing, WiFi not connected       |
| **No Home Assistant Connection**       | Red, Asymmetrical Pulse  | Lost connection to Home Assistant                |
| **Relay ON**                           | Solid Orange             | Output relay is ON                               |
| **Relay OFF**                          | Solid Green              | Output relay is OFF                              |
| **Factory Reset Requested**            | Solid Blue, Fast Pulse   | Hold button >10s, factory reset pending          |
| **Overcurrent Detected**               | Solid Red, Fast Pulse    | Current exceeded configured limit, power cut     |

**Notes:**
- The LED updates automatically based on device state.
- A short press of the button toggles the relay.
- Factory reset is triggered by holding the button for more than 10 seconds.
- Onboarding mode starts at boot when the device has no WiFi credentials (first power-up or after a factory reset), and stops once WiFi is connected. A device that already has WiFi credentials doesn't fall back to onboarding mode when WiFi is unavailable; to move it to another network, factory reset it. The device restarts after 15 minutes without a Home Assistant connection and goes straight back into onboarding mode if it has no credentials. If you compiled your own firmware with `ssid`/`password` set, a factory reset doesn't remove those credentials, so onboarding mode doesn't start.
- In onboarding mode, the first button press authorizes onboarding and doesn't toggle the relay. Further presses toggle the relay as usual. The authorization lasts 1 minute and is renewed by every press and by every failed connection attempt; during that time, any nearby Bluetooth device can send WiFi credentials. After it expires, the next press authorizes onboarding again.

---

## Getting Started

- [Onboarding Guide (Improv-BLE)][onboarding]
- [Calibration Guide][calibrating]
- [Developer Guide: Building & Installing ESPHome Firmware][building]

---

## Troubleshooting

- If your device is not discovered during onboarding, ensure Bluetooth is enabled and the device is in onboarding mode (after power-up or factory reset).
- For manual firmware installation or advanced usage, see the [Developer Guide][building].

---

## Links

- [Rowi2 Specifications][vaiotech-tech]
- [Buy Rowi2][vaiotech-shop]
- [Calibration Guide][calibrating]
- [Build it yourself: Developer Guide][building]

---

<!-- URL references -->
[esphome]: https://esphome.io

[vaiotech]: https://www.vaiotech.co.nz/kiwi-warmer-series/
[vaiotech-tech]: https://www.kiwi-warmer.co.nz/for-developers/
[vaiotech-shop]: https://www.kiwi-warmer.co.nz/shop/

[onboarding]: ./docs/ONBOARDING.md
[building]: ./docs/BUILDING.md
[calibrating]: ./docs/CALIBRATING.md