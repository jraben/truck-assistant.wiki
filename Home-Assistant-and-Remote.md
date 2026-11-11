# Home Assistant and Remote

**Truck Assistant works without Home Assistant, but with it the truck shows up in your smart home, your house shows up on the dash, and you can check on the truck while you're away.**

## Two links to Home Assistant

| Link | Gives you | Set up |
|---|---|---|
| **MQTT** (truck → HA) | A **Slate Truck** device in HA, created automatically: charge level, range, location, speed, charging, trip, now playing, current place, driver, charging on-peak, payoff progress. The truck box's relays and sensors appear too. | Bridge the Pi's Mosquitto broker to your home broker. The truck sends when it's on home Wi-Fi; offline, messages wait. A template is in `deploy/pi/mosquitto.conf`. |
| **URL + token** (brain → HA) | Phone presence (to pick the driver and for theft alerts), zones (to name stops), phone location history, GasBuddy prices, your home charger's power, phone notifications, and the **Home** screen | Settings › Home Assistant & places › Home Assistant: HA's address and a long-lived access token |

### Use a limited HA user

The token can read every entity in HA, so give it as little as possible:

1. In HA, add a user for the truck that is **not** an administrator.
2. Log in as that user, create a long-lived token, and paste it on the truck's settings page.
3. **Never paste an administrator's token.**

Full guidance, including a broker user that can only write the truck's topics: [docs/security.md](https://github.com/jraben/truck-assistant/blob/main/docs/security.md).

## The Home screen

Your house on the dash:

- The **garage door** as a picture you tap, and a prompt that offers **Open** on the way home and **Close** when you drive off with it open
- **House cameras** from HA
- Pages of **HA tiles** copied from one of your HA dashboards

The brain only lets the Home screen control the entities you picked for it.

## The truck while you're away

The Pi can't stay on while parked (it would drain the 12 V battery), so remote access comes in two optional tiers:

| Tier | Hardware | Power | Does |
|---|---|---|---|
| **1. Always-on watch** | A small LilyGO T-SIM7080G-S3 board (LTE-M + GPS) beside the truck box, with a cheap IoT SIM | About 30 mW on average | Location, cabin temperature, 12 V, vibration, "truck moved", relay commands, and **waking the Pi** |
| **2. On demand** | A USB LTE modem on the Pi, with a data plan | 5–8 W while awake | Live cameras, dashcam clips, the full cockpit, updates |

The Pi goes back to sleep 10 minutes after the last viewer leaves (settable, with a 60-minute ceiling), and never while the truck is on.

**How you reach it:**

- **Alerts** go to your phone through Home Assistant's companion app, or through [ntfy](https://ntfy.sh) if you don't run HA.
- **The watch** connects out to an MQTT broker you can reach from the internet. The recommended way is a free cloud broker that your home broker bridges to, so nothing at home is exposed.
- **The Pi** joins your **Tailscale** network, so the cockpit, settings and cameras open on your phone with no ports opened anywhere.
- **The Truck page** (`/truck`) on your phone: a map with the truck's last position, charge, 12 V, cabin temperature, last seen, alerts, relay buttons, **Wake & view cameras**, and dashcam clips. Open its link from Settings › Cameras & remote › Remote once per phone.

While the Pi sleeps, HA's **Slate Watch** device shows the last position and readings and has a **Wake Pi** button. The watch picks up the wake at its next check-in (every 10 minutes by default).

## Alerts

Each can be turned off, and its threshold, hold time and repeat time changed, on Settings › Cameras & remote › Alerts.

| Alert | Default |
|---|---|
| Cabin too hot (pet/kid check) | Above 95 °F for 60 s |
| 12 V battery low (parked) | Below 12.0 V for 2 min |
| Motion or bump while parked | Every 15 min at most, with a clip if the Pi is awake |
| **Moved with no driver's phone nearby** (theft) | 200 m |
| Left a geofence at an unusual hour | Off |
| Charging stopped early or finished | Target 80% |
| Unplugged | On (needs an HA "plugged in" entity) |
| Tire pressure low | Below 30 psi for 60 s |
| Truck box offline | 120 min |
| Charging at home during on-peak | See [[Charging, Energy and Costs|Charging-Energy-and-Costs]] |

**Send a test alert** is on the same settings page.

### If the truck is stolen

Hide an AirTag or SmartTag as a backup tracker (it keeps working if the watch is found). Then follow the **stolen-truck checklist** in [docs/security.md](https://github.com/jraben/truck-assistant/blob/main/docs/security.md): revoke the HA token, remove the truck from Tailscale, rotate hotspot and Wi-Fi passwords, and so on. Everything on the Pi's disk, including tokens and location history, should be treated as readable by the thief.

> **Status:** the watch firmware builds but hasn't been tested on a real board, and every modem command in it is unverified until it's on the bench.

Full design: [docs/remote.md](https://github.com/jraben/truck-assistant/blob/main/docs/remote.md).
