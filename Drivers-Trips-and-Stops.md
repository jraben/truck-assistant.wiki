# Drivers, Trips and Stops

**Each person who drives gets their own profile, and every drive is logged as a trip from one named stop to the next.**

## Driver profiles

Settings are split into **truck** settings (one set, whoever drives) and **driver** settings (one set per person).

| Truck (shared) | Driver (per person) |
|---|---|
| Battery size, efficiency defaults | Name, initials, colour, **photo** |
| Relay names, truck box | Theme (including a day/night pair) and screen layout |
| Home electricity rate, gas price source | Charging preferences (networks, minimum kW, connector, detour, arrival %, amenities) |
| API keys, Home Assistant connection | Gas comparison vehicle |
| Saved places | Phone tracker in Home Assistant |
| | Phone hotspot (for getting online) |

A **Guest** profile always exists and keeps no history beyond the trip itself. Edit drivers on Settings › **Drivers & themes**. A driver's photo is cropped and shrunk on the phone before upload and stays on the truck; it replaces their initials on the rail.

## Who's driving?

The current driver is shown as a **badge at the bottom of the rail**. **Tap it to change driver at any time.**

When the truck starts, the cockpit picks the driver quietly:

1. If Home Assistant is connected and **exactly one** driver's phone is within about 150 m of the truck (heard in the last 10 minutes), that driver is picked.
2. Otherwise the **last driver stays**.

It never switches driver partway through a trip.

**The "Who's driving?" pop-up is off by default.** To have the cockpit ask every time the truck starts, turn on **Ask "Who's driving?" when the truck starts** (Settings › Truck). The pop-up has a **Don't ask again** box that turns the setting back off.

## Trips

A trip is drawn stop to stop: "Home → Hardware store · 12.4 mi · 24 min". The **Trips** screen has three tabs:

| Tab | Shows |
|---|---|
| **Day** | A day's timeline of trips and stops |
| **Trips** | Every trip, filterable by driver, with a map, the city/highway split and, for each trip, the **Energy** view (see [[Charging, Energy and Costs|Charging-Energy-and-Costs]]) |
| **Places** | Your saved places, and suggestions for spots you've stopped at several times without naming |

Long lists are paused while driving.

## Stops

A **stop** is anywhere the truck stays put: the ignition goes off, or it stays under 2 mph within 75 m for at least 3 minutes. Shorter pauses (traffic, a drive-thru) are folded into the trip.

Stops are named automatically, first match wins:

1. Your **saved places**
2. **Home Assistant zones** (home, work…)
3. An optional **places feed**: any web address that returns a list of `{name, lat, lon}` (for example a client list), with optional Basic auth
4. **OpenStreetMap** reverse lookup (online only, cached)
5. Otherwise "Unnamed stop". Tap to name it; the next visit gets the name.

Saved places can say what kind of place they are (home, restaurant, friend, hotel, work, other) and whether you can charge there, which the [[Road Trips, Traffic and Weather|Road-Trips-Traffic-and-Weather]] planner uses.

## Contacts

Address books can be synced from **Outlook / Microsoft 365**, **Google**, or any **CardDAV** server (iCloud, Fastmail, Nextcloud) every 30 minutes. Contacts with an address become road-trip destinations, with **Call here** (on the tablet) and **Ring my phone** (sends a phone notification that opens the dialer). Each service uses your own app registration or app password, entered on Settings › Charging & costs › Contacts.

## Phone history: real trips before the truck arrives

If a driver's phone reports its location to Home Assistant, Settings › Home Assistant & places › **Phone history** replays it into trips and stops (last 30 days by default). Phone trips are labelled "from phone, approximate": iPhone locations are sparse, so they're good for stops and trip counts, rough for route shape and distance. They never mix with truck GPS trips and never count toward the payoff goal.

## Mileage log

Trips can be tagged **business, personal, commute or other**, automatically (from client stops, tagged places or a driver's default) or several at once. Export an IRS-style log as CSV or a printable page, with the IRS rate per year. Settings › Logs & system › Mileage log.

## Maintenance and tires

A maintenance log with receipt photos, reminders (intervals from the owner's manual, entered by you, not guessed), a "due" card on the Drive screen, and tire-pressure history if BLE TPMS caps are fitted. Settings › Logs & system › Maintenance.

## Getting online

The Slate has no modem. The cockpit joins, in order: **home Wi-Fi** in the driveway, the **active driver's phone hotspot**, any other driver's hotspot in range, then **Bluetooth tethering** to the driver's phone. Otherwise it works offline and queues uploads. The top strip shows the link (for example `HOME WI-FI`, a driver's hotspot, or `OFFLINE`) and the data used. Hotspot names and passwords go in each driver's profile.

> iPhone hotspots can switch themselves off when idle, and it isn't confirmed whether an iPhone keeps its hotspot up during wireless CarPlay. Bluetooth tethering is the fallback. Details: [docs/connectivity.md](https://github.com/jraben/truck-assistant/blob/main/docs/connectivity.md).

Design notes: [docs/drivers-and-stops.md](https://github.com/jraben/truck-assistant/blob/main/docs/drivers-and-stops.md).
