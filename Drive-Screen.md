# Drive Screen

**The Drive screen is what you glance at while driving: speed, range, charge, and a few cards that change with what you're doing.**

![The Drive screen](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/cockpit-drive.jpg)

## Layout

| Zone | Shows |
|---|---|
| **Left** | Speed, in the speedometer style you picked, with the gear strip (P R N D) under it and the speed limit when known |
| **Centre** | Battery and range: range in the current mode (city or highway) large, the other small, and the outside temperature |
| **Right** | A stack of small cards that change with context: now playing, trip since last charge, tilt, the current trip, and the payoff goal when parked |

The top strip shows the clock, the place you're at, the weather, the internet link and status dots for the brain, truck box and GPS.

## Speedometer styles

Picked per driver (Settings › Truck › Drive screen and the truck › Each driver), or set by a theme:

| Style | Looks like |
|---|---|
| **Power ring** (default) | Speed inside a ring whose arc shows power out and regen, with a small animated scene that matches the theme. Until the truck's data bus is read, power is an estimate and marked "≈". |
| **Digital** | A clean number |
| **Sweep** | A modern arc with a needle |
| **'57** | A 1950s-style horizontal fan speedometer (original art, not a copy of any maker's gauge) |
| **Ribbon** | A tape that scrolls behind a pointer |
| **Minimal** | Speed only, huge |

## City and highway range

- Efficiency (miles per kWh) is learned separately for **city** and **highway** driving. Highway means the rolling 2-minute average is 45 mph or more (settable).
- It starts from defaults (city 4.0, highway 3.2 mi/kWh) and is meant to learn from real trips. **Learning only happens once there's a real charge reading from the truck's data bus**, which isn't available yet, so for now the defaults hold.
- You can force **Auto / City / Highway** from the screen.

## Since last charge

Miles, kWh used, average mi/kWh, percent used and cost per mile since the last charge session ended. kWh is an estimate until the truck's own data can be read.

## Tilt

Live side (pitch) and rear (roll) drawings of **your** truck, from the colours and accessories you set under Settings › Truck › My Slate. Amber at 20°, red at 30° (both settable). Needs the truck box's tilt sensor. While parked on the level, the card can show a photo of your truck instead.

## Weather

- The top strip shows the place, temperature, condition, high/low and wind.
- Data comes from the US National Weather Service (free, no key), with Open-Meteo as the fallback. It refreshes every 15 minutes online, and the last reading is kept and shown with its age when offline.
- Weather alerts (heat, dust storm, flash flood…) appear as a banner.
- **Tap the weather** to open a full map with animated radar, alert areas, the hourly forecast, sunrise and sunset. Radar needs the internet.

## Speed limits

Speed limits come from OpenStreetMap's `maxspeed` tags near the truck, cached as you go. An optional over-limit warning can be turned on per driver. Roads with no tagged limit show nothing rather than a guess.

## Safety while moving

- Over the lockout speed (5 mph by default), video, the browser and long lists are replaced with a "paused while driving" notice. They unlock 5 seconds after you stop.
- At 25 mph and above, buttons get bigger.
- **Heat:** if the Pi gets too hot the screen stops animating, then warns, and at the shutdown temperature (85 °C held for 30 s by default) the Pi powers itself off.
- **Brightness:** automatic brightness and night dimming are designed around a light sensor on the truck box. That sensor isn't in the truck box firmware yet.

## Themes and layout

Each driver has their own theme (there are several built in, plus an editor that checks text contrast) and their own layout. Rail buttons can be rearranged by dragging. See [[Drivers, Trips and Stops|Drivers-Trips-and-Stops]].

## Planned

Trip energy from the truck itself, real charge level and gear from the CAN bus, and the ambient light sensor all wait on a delivered truck. See [[Roadmap|Roadmap]].

Design notes: [docs/drive-v2.md](https://github.com/jraben/truck-assistant/blob/main/docs/drive-v2.md).
