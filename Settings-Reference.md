# Settings Reference

**Everything about your truck is set up on the settings page**, at `http://<brain-address>:8080/settings` from the tablet, or from a phone on the truck's Wi-Fi or your Tailscale network.

![The settings page](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/settings-home.jpg)

> **API keys, tokens and passwords are entered on this page, never in a config file.** They're stored on the brain (in a file only it can read), shown masked, and never sent back in full. From other devices the page asks for the admin password set in the setup wizard.

Tap a tab, then a heading to open it. The top of the page shows the brain's version and whether MQTT, GPS and Home Assistant are connected.

## Charging & costs

| Section | What it's for |
|---|---|
| **Log a charge** | Enter what you paid at a public charger. Home charges are logged and priced by themselves. |
| **Home electricity** | Flat rate and/or time-of-use periods (with the months they apply), the demand charge, and which periods raise an on-peak alert |
| **Truck payoff goal** | Target, start date, whether home charging counts; adjustments, the ledger, CSV export and Recalculate |
| **Gas comparison** | The gas vehicle you'd otherwise drive (EPA list) and where the gas price comes from: typed, or GasBuddy through Home Assistant |
| **Charger API keys** | Free AFDC and Open Charge Map keys; optional, billed Google Places key for live free-stall counts |
| **Traffic cameras and incidents (511)** | A free 511 developer key per state; a free NASA FIRMS key for fires near the route; an optional, paid FlightAware key for airport pickup gate/bag details |
| **Contacts (address books)** | Sync from Outlook / Microsoft 365, Google, or CardDAV (iCloud with an app-specific password, Fastmail, Nextcloud) |

## Drivers & themes

| Section | What it's for |
|---|---|
| **Drivers** | Each person: name, initials, colour, photo; phone tracker in HA; phone hotspot and Bluetooth tethering; charging preferences; gas comparison vehicle; layout; their themes (with a contrast-checking theme editor) |

## Truck

| Section | What it's for |
|---|---|
| **Truck** | Truck id, usable pack kWh, efficiency, home location; **use the tablet's GPS when there's no GPS puck**; **Ask "Who's driving?" when the truck starts** (off by default); what the dash tablet does when the truck turns off (sleep after N minutes, or stay on until its battery is down to N %) |
| **Relay names & power** | Names for the six relays and how many watts each load draws |
| **Trip energy model** | The numbers the trip Energy view uses until the truck's own power can be read |
| **Drive screen and the truck** | **My Slate**: your build's colours and accessories (or a slate.auto share link) for the tilt drawing; city/highway range; tilt, heat and brightness limits; speed limits and the driving lockout speed; each driver's speedometer and over-limit warning |

![Settings › Truck: tablet GPS and tablet sleep](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/settings-tablet.jpg)

## Home Assistant & places

| Section | What it's for |
|---|---|
| **Getting online** | Home Wi-Fi name and password for the driveway. Phone hotspots are per driver. |
| **Home Assistant** | HA's address and a long-lived token (use a non-admin user), plus optional wall-charger power and energy entities |
| **Phone history** | Replay a driver's phone locations from HA into trips and stops |
| **Places** | Saved places, and an optional places feed (with Basic auth) for naming stops |

## Media & WOPR

| Section | What it's for |
|---|---|
| **Assistant** | Which assistant answers the voice button (WOPR, Claude, OpenAI-compatible, HA Assist), its key and model, and the speech-in and speech-out services |
| **Charging receipts** | Paste a receipt email to make a draft charge session; see what automatic mail import is doing |
| **WOPR** | WOPR's address and your login (for the calendar, gate codes and, if chosen, the assistant) |
| **Spotify** | Your own Spotify developer app's Client ID, to make the truck a Spotify Connect speaker (needs Premium) |
| **Plex** | Your Plex server and token |
| **Internet radio** | Station search and presets; favourites are per driver |
| **AM/FM radio** | The RTL-SDR tuner, presets, and an optional HD Radio server address |
| **Music files on the truck** | Music copied onto the Pi's SSD |

## Cameras & remote

| Section | What it's for |
|---|---|
| **Cameras** | Each camera's device, name and size; parking guides |
| **Dashcam** | Which cameras record, and the loop size |
| **Alerts** | Each alert on/off with its threshold, hold time and repeat time; which HA notify service (or ntfy) gets them; geofences; **Send a test alert** |
| **Remote** | The phone **Truck** page link (it carries a token, so treat it like a key; "New token" signs every phone out), and how long the Pi stays awake for remote viewers |

## Logs & system

| Section | What it's for |
|---|---|
| **Software updates** | Checks GitHub every 12 hours. Install builds the new version beside the old one and rolls back by itself if it doesn't come up. Tick **Install updates automatically** to update only while parked (or only parked on home Wi-Fi), never while driving. |
| **Backups** | Nightly, when parked on home Wi-Fi, to your NAS or another target (SMB, rsync/SSH or HTTP). Keys are left out unless you opt in. |
| **Security** | The admin password; log out everywhere; whether the dash screen itself needs a password (it doesn't by default) |
| **Mileage log** | Tag trips business/personal/commute/other; export CSV or a printable log |
| **Maintenance** | Service log with receipt photos, reminders, tire pressure history |
| **Setup** | Re-open the first-boot wizard steps |
| **About** | Version and project information |

## Setup wizard

On first boot the wizard walks through: admin password, the truck's Wi-Fi password, the truck, home, drivers, Home Assistant, phone hotspots, and the gas comparison vehicle. Any step can be skipped and done here later.

![The first-time setup wizard](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/setup-wizard.jpg)

## Forgot the admin password?

On the Pi, set `"passwordHash": null` in `/var/lib/slate-cockpit/ops.json` and restart the brain with `sudo systemctl restart slate-brain`. See [docs/security.md](https://github.com/jraben/truck-assistant/blob/main/docs/security.md).
