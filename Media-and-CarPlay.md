# Media and CarPlay

**Your iPhone's CarPlay runs inside the cockpit, and a separate Media screen plays Spotify, radio, Plex and music files without the phone.**

## CarPlay

CarPlay comes from a **Carlinkit CPC200-CCPA** wireless CarPlay dongle plugged into the tablet's USB-C hub. The cockpit drives the dongle directly from Chrome (over WebUSB) and shows CarPlay in its own **CarPlay** screen: Waze, Apple Maps, Apple Music, podcasts, calls and Siri all work as they do in any CarPlay car.

![The CarPlay screen playing the built-in test clip](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/cockpit-carplay-sim.jpg)

**Setting it up** (details in Part 3.5 of the [desk install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/desk.md#35-carplay)):

1. Wall or car charger → the hub's power-in port; the hub → the tablet; the Carlinkit → a USB-A port on the hub. Check the tablet still shows **charging**.
2. In Chrome's `chrome://flags`, add the brain's address to **Insecure origins treated as secure** (CarPlay over USB only works on a "secure" page).
3. Open the cockpit from its home-screen icon, tap **CarPlay › Connect**, and pick the Carlinkit / "Auto Box" device.
4. On the iPhone, pair with the **Carlinkit…** Bluetooth device and accept the CarPlay prompt.

**Test without a dongle:** open the cockpit with `?carplaySim=1` (or flip the CarPlay switch on the test panel). A test clip plays through the same video path.

> **Don't let the dongle update itself.** Some Carlinkit firmware updates break third-party screens. Turn off automatic updates if the dongle offers it, and never run "upgrade" in the Autokit app.

> **Status:** CarPlay is verified with the simulator. A real dongle in a real truck is still to be tested.

## The Media screen

A home screen of big source tiles, with your saved favourites ("shortcuts") underneath so one tap plays them.

| Source | How it works | Needs |
|---|---|---|
| **Spotify** | The truck becomes a Spotify Connect speaker (librespot on the Pi). The Media screen shows what's playing, skips, and plays your playlists on it. | Your own free Spotify developer app (Client ID on the settings page) and **Spotify Premium**. Without a Client ID, Spotify is handed off to the phone. |
| **Internet radio** | Stations from radio-browser.info (free, no key). Each driver stars their own favourites. | Data |
| **AM/FM** | Real over-the-air radio with no data, from an optional RTL-SDR USB tuner on the Pi. FM works best; AM is experimental. | RTL-SDR Blog V4 + antenna (~$30–40) |
| **HD Radio** | HD1–HD4 sub-channels with song titles, decoded on the truck's tuner (nrsc5) or by an [nrsc5-webplayer](https://github.com/wryandginger/nrsc5-webplayer) running elsewhere (which also sends album art). On the truck's tuner, HD1 falls back to the analog signal when the digital one drops. **Check presets** and **Scan the band** find which stations carry HD. | The RTL-SDR, or an HD Radio server address on the settings page |
| **Plex** | Your own music library. Away from home the truck reaches it over Tailscale or Plex remote access. | Plex address and token |
| **Music files** | Plays offline from the Pi's SSD, in Artist/Album folders (mp3, m4a, flac, ogg, opus, wav). | Copy files onto the SSD |
| **Apple Music** | Through CarPlay only | — |
| **Pandora, YouTube Music, Amazon Music** | Handed off to their own apps | The app on the phone or tablet |

**Now playing** from whichever source is active shows on the Drive screen card, and is sent to Home Assistant.

**On a phone hotspot:** if the driver's hotspot is marked "save data", the cockpit asks before starting a stream that uses data (radio, Plex, Spotify).

> **Status:** desk-tested with the simulated truck. Spotify, Plex and the radio tuner have not yet been tested on real hardware and accounts.

## Streaming video and games

Netflix, YouTube TV and other apps, games and karaoke live on the **Parked** screen and stop the moment the truck moves. See [[Parked Mode|Parked-Mode]].

## Settings

Settings › **Media & WOPR**: Assistant, Charging receipts, WOPR, Spotify, Plex, Internet radio, AM/FM radio, Music files on the truck. See [[Settings Reference|Settings-Reference]] and, for the voice button, [[Voice Assistant|Voice-Assistant]].

Pi setup for media (librespot, the tuner, nrsc5) and dongle notes: [deploy/pi/README.md](https://github.com/jraben/truck-assistant/blob/main/deploy/pi/README.md).
