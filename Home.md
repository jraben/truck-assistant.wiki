<img src="https://github.com/jraben/truck-assistant/raw/main/ui/public/logo-lockup.svg" alt="Truck Assistant" width="420">

# Truck Assistant

**A do-it-yourself touchscreen dash for the Slate electric pickup.** The Slate ships with no screen, no radio and no modem. Truck Assistant adds one clean screen for CarPlay, charging, trips, cameras, Home Assistant and your add-on switches.

[![A 30-second demo of the cockpit](https://github.com/jraben/truck-assistant/raw/main/docs/media/demo-poster.jpg)](https://youtu.be/WZFJHZxagOI)

*30-second demo ([watch on YouTube](https://youtu.be/WZFJHZxagOI)). It shows a simulated truck with invented data.*

> **Not affiliated with Slate Auto.** Truck Assistant is an independent, MIT-licensed DIY project. Slate Auto does not make, endorse or support it.
>
> **No delivered Slate has been measured yet.** Slate deliveries are expected around Q2 2027. Everything runs today on a desk with a simulated truck. Anything that needs the real truck (its data bus, the Five Switch wiring, fuse box layout) is marked as unknown on these pages.

## The three parts

| Part | What it is | Where it lives |
|---|---|---|
| **The brain** | A Node.js program on a Raspberry Pi. It keeps the trips, charging history and settings, talks to everything else, and serves the screens as web pages. | Under the dash |
| **The cockpit** | The screen you look at: a web app shown full screen on an Android tablet (built on a Samsung Galaxy Tab S7 FE) in Slate's Tablet Mount. CarPlay comes through a Carlinkit dongle plugged into the tablet. | On the dash |
| **The truck box** | A small ESP32 relay board running ESPHome. It switches the lights and accessories *you* add, and reads ignition, reverse, cabin temperature, 12 V battery voltage and tilt. | Under a seat |

The Pi also makes the truck's own Wi-Fi network, `slate-truck`, which the tablet and the truck box join. See [[Architecture|Architecture]] for how they talk.

## What's on the screen

A rail down the left side has one button per screen:

| Screen | What it's for | Page |
|---|---|---|
| **Drive** | Speed, range, charge, trip, tilt, weather | [[Drive Screen|Drive-Screen]] |
| **CarPlay** | Your iPhone's CarPlay (Waze, music, calls) | [[Media and CarPlay|Media-and-CarPlay]] |
| **Media** | Spotify, internet radio, AM/FM/HD Radio, Plex, music files | [[Media and CarPlay|Media-and-CarPlay]] |
| **Home** | Your house through Home Assistant | [[Home Assistant and Remote|Home-Assistant-and-Remote]] |
| **Parked** | Streaming apps, games, camp, pet and tow modes, only while stopped | [[Parked Mode|Parked-Mode]] |
| **Control** | The truck box's relays: lights, compressor, fridge, inverter | [[Truck Control|Truck-Control]] |
| **Charge** | Chargers nearby, ranked for you; charging history and costs | [[Charging, Energy and Costs|Charging-Energy-and-Costs]] |
| **Road trip** | Charging stops planned for a long drive | [[Road Trips, Traffic and Weather|Road-Trips-Traffic-and-Weather]] |
| **Traffic** | 511 cameras, crashes and closures ahead | [[Road Trips, Traffic and Weather|Road-Trips-Traffic-and-Weather]] |
| **Trips** | Past drives, stop to stop | [[Drivers, Trips and Stops|Drivers-Trips-and-Stops]] |
| **Cams** | The truck's cameras and dashcam | [[Cameras|Cameras]] |

Everything is set up on a **settings page** at `http://<brain-address>:8080/settings`, from the tablet or a phone. API keys and passwords go there, never in a config file. See [[Settings Reference|Settings-Reference]].

![The Drive screen](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/cockpit-drive.jpg)

## Quick links

- **Try it on your computer in 30 minutes:** [[Getting Started|Getting-Started]]
- **Put it in a truck:** [[Installing in the Truck|Installing-in-the-Truck]]
- **What to buy:** [[Hardware and Parts|Hardware-and-Parts]]
- **Something not working:** [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]]
- **What's done and what's next:** [[Roadmap|Roadmap]]
- **Source code and full docs:** [github.com/jraben/truck-assistant](https://github.com/jraben/truck-assistant)
