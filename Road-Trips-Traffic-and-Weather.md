# Road Trips, Traffic and Weather

**Plan the fastest charging stops for a long drive, then let the cockpit watch the road ahead: chargers filling up, traffic, weather and fires.**

## Planning a road trip

On the **Road trip** screen, pick a destination (a saved place, a contact, or a searched address) and any stops along the way. The planner works out:

- **Where to charge** and **how much** at each stop, and when to leave
- **A backup** for each charging stop, with the extra minutes it costs
- **Drive time vs charge time**
- **Estimated charging cost**, and the same trip in your gas comparison vehicle

How it estimates energy: the truck's learned highway efficiency, adjusted for speed, heat or cold, climbs and regen on the way down. The charging time comes from the truck's charging curve, learned from its own DC charging (see [[Charging, Energy and Costs|Charging-Energy-and-Costs]]). Every arrival stays above the driver's "arrive with at least %".

| Needs | Used for |
|---|---|
| A route service (OSRM's public demo server by default) | The route. Without it, a straight line plus 25%, with a warning. |
| Open-Meteo (free) | Elevation, so climbs count |
| Charger data (AFDC / Open Charge Map keys) | Chargers along the route |

If no plan works, it says where the gap is ("No charger in reach between mile X and mile Y").

### Stops along the way

Up to 8 stops in order: a restaurant, a friend's house, a hotel. Saved places say what kind they are and whether you can charge there, so a night on Level 2 at a friend's house counts toward the plan.

### On the trip

- A banner on every screen shows the next stop.
- About 25 minutes before a charging stop, the cockpit checks for **free stalls** (needs the optional, billed Google Places key). If it's full, it switches to the backup and tells you how many minutes that adds.
- If you use more energy than planned, it **replans**.
- While charging, a **coach** counts down to the planned level, says **GO** when you have enough, and warns about a **slow stall**.

A trip can be exported as a scene for the [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) globe app.

## Traffic

The **Traffic** screen shows what's ahead: along the trip route if there is one, otherwise the way you're heading, or around you when parked.

| What | Source |
|---|---|
| Traffic camera pictures | Your state's 511 service |
| Crashes, closures, roadwork | Your state's 511 service |
| Speed and red-light camera locations | OpenStreetMap |

- Each state needs its **own free 511 developer key**, entered on Settings › Charging & costs › Traffic cameras and incidents (511). **Arizona and Wisconsin are confirmed.** Utah, Nevada, Idaho, Georgia, Louisiana, Alaska and Ontario use the same platform but haven't been confirmed.
- A banner warns of a crash or closure close ahead, or an enforcement camera coming up.
- While driving, camera pictures pause and show only their place and distance; incidents and the banner stay.

## Weather and fires ahead

On a trip, the cockpit checks points every 40 miles along the rest of the route **for the time you'll be there**:

- National Weather Service alerts that matter for driving (dust storm, severe thunderstorm, tornado, flash flood, winter storm, high wind, dense fog, red flag, extreme heat)
- The hourly forecast at each point (thunderstorms, heavy rain or snow, gusts of 45 mph or more, visibility under a mile)
- **Fires** from NASA FIRMS satellite hotspots within 10 miles of the route (needs a free NASA FIRMS map key)

These show on the Traffic screen's "Weather and fires ahead" card and as a banner. Off a trip, it checks the truck's own position.

For the everyday weather strip and radar map, see [[Drive Screen|Drive-Screen]].

## Airport pickups

The Road trip screen also follows an incoming flight and tells you when to leave. See [[Airport Pickup|Airport-Pickup]].

Full detail: [docs/contract.md](https://github.com/jraben/truck-assistant/blob/main/docs/contract.md) ("Road trips", "Traffic", "Hazards ahead").
