# Roadmap

**What's built, what's in progress and what waits on a delivered truck.** Source: [docs/roadmap.md](https://github.com/jraben/truck-assistant/blob/main/docs/roadmap.md) and the status notes in the [README](https://github.com/jraben/truck-assistant/blob/main/README.md). ✓ means built.

> "Built" means it runs on a desk with the simulated truck. Several pieces haven't met real hardware or a real Slate yet; those are noted.

## Done

- ✓ Brain and cockpit, charger finder, charge-cost tracking, 8 themes and a theme editor
- ✓ Truck box firmware (compiles) and printable parts
- ✓ CarPlay inside the cockpit (verified with the simulator; a real dongle is untested)
- ✓ Road trip planner with charging stops, backups, live stall checks and a charging coach
- ✓ Traffic screen (511 cameras and incidents, enforcement cameras); weather and fires along the route
- ✓ Airport pickup, contacts sync, ISS passes and "what's that plane?"
- ✓ Choice of voice assistant (WOPR, Claude, OpenAI-compatible, Home Assistant Assist)
- ✓ Truck payoff goal and on-peak charging alerts
- ✓ Trip energy review (a physics model until the truck's power can be read)
- ✓ HD Radio, the tablet as GPS, tablet sleep settings, driver photos, automatic updates

## Track A: Drive and the road

Design: [docs/drive-v2.md](https://github.com/jraben/truck-assistant/blob/main/docs/drive-v2.md)

- Drive screen redesign with Power ring, '57, sweep, ribbon, minimal and digital speedometers
- Tilt drawn as your truck is configured
- Trip since last charge
- Weather strip, outside temperature, radar map
- City and highway range, learned and tracked
- Speed limits from OpenStreetMap, optional warning
- Driving lockouts and bigger targets at speed
- Auto brightness and night dim (the light sensor isn't in the truck box firmware yet)
- Screen and Pi heat protection

## Track B: Media and voice

- ✓ Media screen: CarPlay, Spotify Connect, internet radio, AM/FM, Plex, local files (Spotify, Plex and the tuner untested on real hardware and accounts)
- ✓ Voice button, tested against a mock assistant server
- ✓ Next calendar appointment to Waze; gate codes on arrival (both through WOPR)
- ✓ Charging receipts: parser, drafts, one-tap confirm. Automatic import waits on a mail-search route in WOPR.

## Track C: Cameras and remote

Design: [docs/remote.md](https://github.com/jraben/truck-assistant/blob/main/docs/remote.md)

- Camera pipeline (go2rtc), Cams screen, automatic rear view in reverse, 360° kit later
- Dashcam loop, Save clip, parked motion clips
- Always-on LTE-M watch, on-demand Pi over LTE
- Phone alerts and the Truck page
- Theft alert ("moved without a driver"); AirTag as a cheap backup

## Track D: Logs, ops, publishing (built)

- ✓ Business mileage log with IRS-style export
- ✓ Maintenance log and reminders; tire pressure history
- ✓ Software updates from GitHub with automatic rollback; nightly backups to a NAS
- ✓ Settings password, truck Wi-Fi password at first boot, security guide
- ✓ First-boot setup wizard; a flashable Pi image (the build script exists, the image hasn't been built yet)
- ✓ MIT license, "not affiliated" notice, contributing guide. **The public project name is still undecided.**
- ✓ Hardware parts list
- ✓ ESP32-P4 second screen firmware (compiles; no board yet)

## Main screen: the Android tablet

- ✓ Cockpit layout fits the tablet; installs as a full-screen Chrome app
- ✓ Parked apps open the real Android apps; Tasker brings the cockpit back when the truck moves
- Desk test of the CarPlay dongle through a PD hub, the mic, streaming hand-off and wake/sleep on power
- Check the tablet fits Slate's Tablet Mount

## In progress

- Driver profiles, stops, phone-history import, gas prices and comparison vehicle, per-driver hotspots ([docs/drivers-and-stops.md](https://github.com/jraben/truck-assistant/blob/main/docs/drivers-and-stops.md), [docs/connectivity.md](https://github.com/jraben/truck-assistant/blob/main/docs/connectivity.md))

## Waiting on the truck (delivery window around Q2 2027)

- CAN/OBD data: real charge level, gear and energy
- Five Switch wiring
- Speaker input (and whether an amp is needed)
- Room behind the dash; the Tablet Mount fit
- How the 12 V battery behaves while parked
- The reverse and ignition wires

## Ideas from other EVs

A wish list of features from other EVs, rated by how feasible they are on a DIY Slate dash, is in [docs/ev-features.md](https://github.com/jraben/truck-assistant/blob/main/docs/ev-features.md). Being on that list doesn't mean a feature is planned.
