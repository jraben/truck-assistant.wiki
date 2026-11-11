# Architecture

**How the brain, the cockpit and the truck box fit together, and how the simulated truck slots in.** The authoritative reference, which every part of the code is built against, is **[docs/contract.md](https://github.com/jraben/truck-assistant/blob/main/docs/contract.md)**.

```
 ESP32 truck box ──MQTT──▶ Mosquitto on the Pi ◀──MQTT── brain (Node.js)
   (ESPHome)                    │  bridged to your home broker        │
                                ▼  when the truck is on home Wi-Fi    │ HTTP + WebSocket
                        Home Assistant                                ▼
                                                     cockpit UI (Chrome on the dash tablet)
```

## The pieces

| Piece | Built with | Runs on | Job |
|---|---|---|---|
| **Brain** | Node.js 24, Fastify, SQLite | Raspberry Pi under the dash (or any computer, for testing) | Keeps state, trips, charges and settings; talks to MQTT, GPS, Home Assistant and outside services; serves the cockpit, the settings page and an HTTP + WebSocket API on port **8080** |
| **Cockpit** | Preact, built with Vite | Chrome on the Android dash tablet (or a Chromium kiosk on the Pi with a bar screen) | Every screen you see. Gets live state over a WebSocket. Drives the CarPlay dongle over WebUSB. |
| **Settings portal** | Same UI, at `/settings` | Any browser | All configuration and keys |
| **Truck box** | ESPHome on an ESP32 relay board | Under a seat | Relays and sensors, publishing on MQTT topics under `slate/truckbox/…` |
| **Mosquitto** | MQTT broker | The Pi, `localhost:1883` | The truck box and brain meet here |
| **Watch** (optional) | PlatformIO/Arduino on a LilyGO T-SIM7080G-S3 | Beside the truck box | Always-on LTE-M link while the Pi sleeps |
| **go2rtc** (optional) | — | The Pi | Camera streams |

The Pi also runs the truck's own Wi-Fi access point, **`slate-truck`**, at `10.42.0.1`. The tablet and truck box join it. A second, USB Wi-Fi adapter joins home Wi-Fi or a driver's phone hotspot for the internet, so the access point never has to change channel. **Nothing in the truck needs the internet to work.**

## Ground rules from the contract

- **Read-only on the truck.** Nothing writes to the Slate's own systems. Relays only switch circuits you added.
- **Unknown is `null`, never 0 or a guess.** The screen shows "—" and says why.
- **Keys go in the settings page**, stored in the brain's data folder, never in the repo or an `.env` file.

## MQTT

| Topics | Who publishes | What |
|---|---|---|
| `slate/truckbox/…` | Truck box | Relay states and commands, ignition, reverse, Five Switch inputs, cabin temperature and humidity, 12 V, pitch and roll, TPMS, measured watts. ESPHome's own layout, so HA discovery works unchanged. |
| `slate/brain/state` | Brain | The whole live state as JSON, retained, at most once a second |
| `slate/brain/trip/ended`, `slate/brain/goal` | Brain | Trip summaries, payoff goal |
| `homeassistant/…/config` | Brain | HA discovery for the "Slate Truck" device |

When the truck is on home Wi-Fi, Mosquitto bridges `slate/#` to your home broker. Offline, messages wait.

The truck id (default `slate`) is the MQTT prefix and can be changed in Settings › Truck.

## Where data lives

On the Pi, in `/var/lib/slate-cockpit/` (or `DATA_DIR` elsewhere): `settings.json` (settings and keys, readable only by the brain), `cockpit.db` (SQLite: trips, GPS points, stops, places, charge sessions, logs), plus receipts, backups and dashcam files. Nothing goes to a project server; there isn't one. See [docs/security.md](https://github.com/jraben/truck-assistant/blob/main/docs/security.md) for exactly what leaves the truck.

## How SIM mode works

Start the brain with `SIM=1` and it invents GPS fixes, speed and truck box data:

- By itself it drives a loop of **real streets** (routes baked from OpenStreetMap), at each road's speed, braking for corners and stopping at lights.
- The **test panel** (on the rail, only in SIM, only while parked) takes the wheel: gear, ignition, speed, cabin heat, a weak 12 V battery, a low tire, the Five Switch, plugging in at home or at a fast charger, a bump, a tow-away, the desk cameras, CarPlay simulation and a simulated flight.
- The simulator only produces the same truck box MQTT messages and GPS fixes the real hardware would, so **the real code paths run**.
- Every `/api/sim…` route answers 404 on a real truck.
- Trips and charges from a simulated truck are marked `simulated` and never count toward the payoff goal.

A separate **demo mode** (`DEMO=1`) goes further for screen recordings: it blocks every real integration at start-up and answers with an invented house, calendar, mailbox and chargers. See the [README](https://github.com/jraben/truck-assistant/blob/main/README.md).

## Code map

| Folder | What |
|---|---|
| [`brain/`](https://github.com/jraben/truck-assistant/tree/main/brain) | The brain service |
| [`ui/`](https://github.com/jraben/truck-assistant/tree/main/ui) | The cockpit and settings portal |
| [`firmware/truckbox/`](https://github.com/jraben/truck-assistant/tree/main/firmware/truckbox) | ESPHome truck box |
| [`firmware/watch/`](https://github.com/jraben/truck-assistant/tree/main/firmware/watch) | LTE-M watch |
| [`firmware/p4-screen/`](https://github.com/jraben/truck-assistant/tree/main/firmware/p4-screen) | Optional ESP32-P4 second screen |
| [`deploy/`](https://github.com/jraben/truck-assistant/tree/main/deploy) | Pi installer, Android tablet notes, NAS compose file, Pi image build |
| [`print/`](https://github.com/jraben/truck-assistant/tree/main/print) | 3D-printed parts |
| [`docs/`](https://github.com/jraben/truck-assistant/tree/main/docs) | Plans, research, install guides, the contract |

## Contributing

See [CONTRIBUTING.md](https://github.com/jraben/truck-assistant/blob/main/CONTRIBUTING.md). Change [docs/contract.md](https://github.com/jraben/truck-assistant/blob/main/docs/contract.md) first when you change how pieces talk.
