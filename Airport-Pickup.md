# Airport Pickup

**Type a flight number and the cockpit follows the plane live, works out when it will land, and tells you when to leave so you're out front when your passenger is.** It lives in the side column of the **Road trip** screen, with a banner on every screen while a pickup is set.

## How to use it

1. On the Road trip screen, enter the flight number in any common form: `AA 1234`, `AAL1234`, `Southwest 2510`.
2. If your next calendar appointment (from the WOPR assistant) contains a flight number, it's offered as a suggestion.
3. The card shows the flight's phase, altitude and speed, the estimated landing, and **when to leave**.

Setting a flight waits while you're driving; a pickup that's already set keeps its card and banner.

## What it works out

| Step | How |
|---|---|
| Where the plane is | Live position from adsb.fi open flight data (free, no key) |
| Its route | adsbdb |
| Landing time | Distance ÷ 85% of ground speed, plus an approach allowance |
| Out front | Touchdown + 10 min taxi + 15 min to get off (+25 with checked bags) |
| When to leave | Out front − drive time to the airport − 5 min |

Phases: waiting, en route, approach (under 40 miles out), taxiing, at the gate.

**Phone alerts, once each:** leave now, landed, at the gate. Tapping one opens Waze to the airport.

## Gate, terminal and bags (optional, paid)

Flight-position data can't tell you the gate, terminal, baggage carousel, delays or cancellations. With a **FlightAware AeroAPI** key (billed per query by FlightAware) on Settings › Charging & costs, the card adds them. It asks once when you start and then every 5 minutes while the pickup is on. These field names come from FlightAware's documentation and haven't been checked live yet.

## Try it at a desk

With a simulated truck, the test panel can start a simulated arrival that lands about 25 minutes later, so you can watch the card, the leave-by time and the alerts with no flight-tracking calls.

Full detail: "Airport pickup" in [docs/contract.md](https://github.com/jraben/truck-assistant/blob/main/docs/contract.md).
