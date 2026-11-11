# Getting Started

**After this page you'll have Truck Assistant running on your own computer with a pretend truck driving around, and you'll know your way around every screen.** No truck hardware is needed. It takes about 30 minutes.

This is a summary. The full step-by-step guide, with pictures and the tablet, Raspberry Pi and truck box bench builds, is the **[desk install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/desk.md)**.

![On the desk: what plugs into what](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/desk-overview.svg)

## What you need

- A Windows, Mac or Linux computer
- [Node.js](https://nodejs.org) **version 24 or newer** (the "LTS" installer)
- [Git](https://git-scm.com/downloads)
- Chrome or Edge

## 1. Download and build

Open a terminal (PowerShell on Windows, Terminal on a Mac) and run:

```sh
git clone https://github.com/jraben/truck-assistant.git
cd truck-assistant
npm install
npm run build
```

`npm install` takes a few minutes and prints a lot. Warnings are fine.

## 2. Start it with a simulated truck

"SIM mode" makes the brain invent GPS, speed and truck box data, so every screen has something to show.

| System | Type this |
|---|---|
| Windows (PowerShell) | `$env:SIM=1; npm start` |
| Mac or Linux | `SIM=1 npm start` |

Wait for a line ending in `listening on http://localhost:8080`. **Leave that window open**: closing it stops the brain. Press **Ctrl + C** in it to stop on purpose.

> **Windows firewall:** if Windows asks whether Node.js may use the network, tick **Private networks** and allow it. Otherwise a tablet can't reach your computer later.

You don't need an MQTT broker, a GPS or Home Assistant on a desk. The brain notices they're missing, reports it at `/api/health`, and keeps working.

## 3. First look

Open **http://localhost:8080** in Chrome.

1. A **setup wizard** appears. On a desk, click **Finish later**. You can come back to it from the settings page.
2. The **Drive** screen shows a truck, speed, range and battery. The numbers move: the simulated truck is driving a loop of real streets.
3. The top bar's dots read **Brain**, **Truck box online** and **GPS** in green. **OFFLINE** in amber is normal on a desk (it's the truck's own internet link).

![The first-time setup wizard](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/setup-wizard.jpg)

## 4. Things to try

| Try | How | What you'll see |
|---|---|---|
| CarPlay without a dongle | Open `http://localhost:8080/?carplaySim=1#carplay` | A test clip plays through the real CarPlay video path |
| Cameras without cameras | Tap **Cams** | Five moving test patterns |
| Drive the truck yourself | Tap **Test** at the bottom of the rail (only with a simulated truck, only while parked) | A test panel: gear, speed, plugging in to charge, a bump that fires a motion alert, a low tire, a tow-away |
| The settings page | Open `http://localhost:8080/settings` | Every setting, grouped in tabs |

![The test panel](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/test-panel.jpg)

A good first run with the test panel: **Gear R** (rear camera with parking lines comes up), **Gear D** and speed **45** (the Parked screen locks), **Charge › Plug in at home** (the battery climbs), **Truck › Bump the truck** (a parked motion alert), then **Park and switch off**.

## For developers

```sh
npm run dev      # brain with SIM=1 on :8080 + Vite on http://localhost:5173
npm test         # brain + UI unit tests
```

Other environment variables (`PORT`, `DATA_DIR`, `SIM_SPEEDUP`, `MQTT_URL`, `MQTT_DISABLED`, `GPSD_HOST`) are plumbing only and are listed in the [README](https://github.com/jraben/truck-assistant/blob/main/README.md). There is also a **demo mode** for screen recordings that blocks every real integration and fills in invented data; see "Demo mode" in the README.

> **Trips and charges logged in SIM mode are marked "simulated"** and never count toward the payoff goal or mileage log.

## Running it on a home server instead

If you have an always-on computer or NAS with Docker, the brain can live there with `SIM=1`, so you don't have to keep a laptop running. A Docker image is built on every push to main (`ghcr.io/jraben/truck-assistant`) and there's a compose file at [`deploy/nas/docker-compose.yml`](https://github.com/jraben/truck-assistant/blob/main/deploy/nas/docker-compose.yml). Keep it on your home network only; don't forward its port to the internet.

## Next steps

- Set up the tablet, Raspberry Pi and truck box on a bench: Parts 3–6 of the [desk install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/desk.md)
- Then: [[Installing in the Truck|Installing-in-the-Truck]]
- What to buy: [[Hardware and Parts|Hardware-and-Parts]]
