# Parked Mode

**The Parked screen holds the things you do while the truck is stopped or charging.** It has seven tabs. Anything with video, apps or lights stops the moment the truck moves, and the brain enforces that too, not just the screen.

| Tab | What it does | Works while moving? |
|---|---|---|
| **Watch** | Plex video from your library (with resume), and tiles that open the real Android streaming apps (Netflix, YouTube TV, Disney+, Max, Hulu, Prime Video and others you install) | No |
| **Games** | Opens game apps: Moonlight (stream PC games from a gaming PC at home) and RetroArch. Pair a Bluetooth controller once. | No |
| **Karaoke** | Karaoke videos with on-screen lyrics from YouTube. A USB mic on the Pi (~$20) lets you hear yourself. | No |
| **Camp** | One tap dims the screen to a clock, mutes chimes, turns on the relays you pick (bed lights, fan, fridge) and protects the 12 V battery with a cutoff voltage. Ends when you drive. Also shows tonight's **ISS passes** and **"What's that plane?"** for the nearest aircraft overhead. | Ends on driving |
| **Pet** | A message on the screen (for example "The dog is fine"), a phone push above a cabin temperature you set, and a fan relay above another. | — |
| **Tow** | Trailer profiles (length, weight, brake gain, notes, service reminders) and a hookup checklist. | — |
| **Lights** | A light show on an LED strip run by a WLED controller (~$50) on the truck's Wi-Fi. | No |

> **Pet mode is a warning and a fan, not air conditioning.** The truck's own A/C can't be kept running from here. In hot weather, don't rely on it to keep an animal cool.

> **Camp mode can't run the truck's heat or A/C either.** It only switches circuits you added through the truck box.

## How the streaming apps open

On the Android tablet, Parked tiles open the real app. A Tasker profile on the tablet brings the cockpit back to the front as soon as the truck moves. Setup: [deploy/android/README.md](https://github.com/jraben/truck-assistant/blob/main/deploy/android/README.md) and Part 3 of the [desk install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/desk.md#part-3-the-dash-tablet).

## Where the sky data comes from

ISS passes use CelesTrak's published orbit. Aircraft come from adsb.fi open data, with routes from adsbdb, which can be out of date.

Related: [[Truck Control|Truck-Control]] (the relays these modes switch), [[Media and CarPlay|Media-and-CarPlay]].
