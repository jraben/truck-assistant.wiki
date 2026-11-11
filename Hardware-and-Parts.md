# Hardware and Parts

**What to buy, grouped by part of the build, with rough prices.** The complete list, with maker links and notes on every row, is **[docs/bom.md](https://github.com/jraben/truck-assistant/blob/main/docs/bom.md)**.

> **Prices are estimates from November 2026, in US dollars, for one unit.** Street prices move, especially Raspberry Pi boards and AliExpress parts. No link in the project is an affiliate link.

## Totals at a glance

| Build | About |
|---|---|
| **Bench kit**: run the software on a desk with real hardware (bar-screen version) | $734 (about $624 on a Pi 4) |
| **Full build**: everything in the truck except a 360° kit and an amp | $1,470 |

The main screen is now an Android tablet (see below). Building with a tablet you already own drops the bar-screen parts, about $200, from those totals.

## 1. The brain (under the dash)

| Part | Why | About |
|---|---|---|
| Raspberry Pi 5, 4 or 8 GB (a Pi 4 also works) | Runs the brain | $85–175 |
| Pi 5 Active Cooler | Cab heat | $5 |
| **CarPiHAT PRO 5** | Turns 12 V into clean Pi power and shuts the Pi down safely when the truck turns off | $145 |
| High-endurance microSD, 64 GB | Boot | $20 |
| USB SSD, 256–500 GB (Samsung T7 size) | Trips, media, dashcam | $40 |
| Powered USB 3 hub | The Carlinkit and cameras need more current than the Pi gives | $20 |
| 12 V 5 A bench supply | Desk only | $20 |

Pi 4 or Pi 5 is still being settled on the bench. A Pi 4 has a hardware video encoder (useful for cameras) and is enough now that the Pi drives no screen.

## 2. Main screen and CarPlay

**The main screen is an Android tablet** (built and tested on a Samsung Galaxy Tab S7 FE, SM-T738U) in Slate's Tablet Mount.

| Part | Why | About |
|---|---|---|
| Android tablet | The cockpit screen | (owned) |
| USB-C hub with PD pass-through, 45 W or more | Charges the tablet and carries the CarPlay dongle at once | $20–30 |
| 45 W USB-C PD car charger | Powers the hub from an ignition-switched 12 V feed | $15–25 |
| Carlinkit CPC200-CCPA | Wireless CarPlay over USB. **Don't let it update its firmware.** | $40–65 |
| Tasker (Play Store) | Wakes the tablet with the truck | $3.50 |
| USB microphone (optional) | Siri/calls and the voice assistant | $15 |

> **Why not an iPad?** Chrome on Android can talk to the CarPlay dongle over USB. Safari on an iPad can't.

The alternative is a **12.3" 1920×720 bar touchscreen** set into a dash opening, driven by the Pi. That path is documented in the BOM but is no longer the main plan.

## 3. Location, network, radio

| Part | Why | About |
|---|---|---|
| USB GPS puck (u-blox 7/8/M10, "VK-162" type) | Position, speed, trips. Optional if the tablet's GPS is used while driving. | $20 |
| USB Wi-Fi adapter with a built-in Linux driver (MT7612U, MT7610U, MT7601U, RTL8821CU or RTL8811CU class) | Joins a phone hotspot or home Wi-Fi while the Pi's own radio runs `slate-truck` | $20 |
| RTL-SDR Blog V4 + antenna (optional) | AM/FM and HD Radio with no data | $40 |

## 4. Truck box (ESP32, 12 V side)

| Part | Why | About |
|---|---|---|
| "ESP32 Relay Board x8" (ESP32-WROOM-32E). **Not** the LCTech/Modbus look-alike | Relays, inputs, sensors | $20 |
| 8-channel PC817 opto module | Reads truck wires without feeding anything back | $8 |
| Pololu D36V28F5 5 V regulator, SMBJ24A TVS, SS54 diode | Clean, protected power | $18 |
| SHT31 (or BME280) | Cabin temperature and humidity | $6 |
| MPU-6050 | Pitch and roll | $4 |
| Resistors and a capacitor | 12 V battery voltage | $1 |
| 3.3 V USB-serial adapter | First flash only | $6 |
| BLE TPMS valve caps (optional) | Tire pressure. The decoder is unverified on real sensors. | $25–45 |
| INA226 current sensors (optional) | Measured watts per relay load and for the dash | $5–10 each |

## 5. Cameras (optional)

| Part | About |
|---|---|
| AHD 1080p cameras (sealed, 12 V), each | $20–30 |
| AHD-to-USB (UVC) capture module, one per camera | ~$25–30 |
| Second powered USB hub for the cameras | $25 |
| Budget stitched 360° kit (later; not the first buy) | $350–700 |

See [[Cameras|Cameras]] and [docs/cameras.md](https://github.com/jraben/truck-assistant/blob/main/docs/cameras.md).

## 6. Remote access over LTE (optional)

| Part | Why | About |
|---|---|---|
| LilyGO T-SIM7080G-S3 | The always-on "watch": location, alerts, wakes the Pi | $30 |
| Cat-M IoT SIM (1NCE prepaid, or Hologram) | Data for the watch | ~$15 once |
| USB LTE Cat-4 modem (Quectel EC25/EG25 class) + data plan | Live cameras and the full cockpit remotely | $60–90, plus $10–25/month |

See [[Home Assistant and Remote|Home-Assistant-and-Remote]].

## 7. Second screen (optional)

A 10.1" ESP32-P4 panel (Guition JC8012P4A1, about $45, or Waveshare's enclosed version) for gauges and switches. The firmware compiles; no board has been tested yet.

## 8. Wiring

Add-a-circuit fuse taps and fuses (1–30 A), a 6-circuit blade fuse block with a ground bus, 40 A automotive relays for big loads, 18 and 14 AWG TXL/GXL wire, Deutsch DT connectors, glands, loom. About $120 in all.

## 9. Printed parts

All cab and exterior parts are printed in **ASA** (about two 1 kg spools). Never PLA, and no PETG on the dash.

| Part | Folder |
|---|---|
| Brain enclosure | [`print/brain-enclosure`](https://github.com/jraben/truck-assistant/blob/main/print/brain-enclosure/README.md) |
| Service kit (slide-out rail, dock, connector bracket) | [`print/service-kit`](https://github.com/jraben/truck-assistant/blob/main/print/service-kit/README.md) |
| Camera bracket | [`print/cam-bracket`](https://github.com/jraben/truck-assistant/blob/main/print/cam-bracket/README.md) |
| Hitch camera mount | [`print/hitch-cam-mount`](https://github.com/jraben/truck-assistant/blob/main/print/hitch-cam-mount/README.md) |
| Dash bar insert (bar-screen path) | `print/dash-bar-insert` |

![The brain enclosure](https://github.com/jraben/truck-assistant/raw/main/print/brain-enclosure/stl/assembly.png)

## Waiting on a delivered truck

CAN bus access, dash depth, Five Switch wiring, how the speakers are fed (an amp is only needed if they're passive), the reverse and ignition wires, and whether the 12 V battery is topped up while parked.
