# Charging, Energy and Costs

**The Charge screen finds chargers ranked for you, keeps every charge session with what it cost, and compares that with what a gas vehicle would have cost.**

> **About the charge level:** until a delivered Slate's data bus (CAN) can be read, the battery percentage and kWh figures are **estimates** worked out from miles driven. The screens say so. Anything unknown shows "—" rather than a guess.

## Where to charge

The **Where to charge** card lists nearby chargers, each with a score from 0 to 100 based on the active driver's preferences:

| Preference (per driver) | Effect |
|---|---|
| Preferred networks, best first | Score higher |
| Networks to avoid | Score lower |
| Minimum kW | Slower chargers drop |
| Connector (NACS, CCS, J1772, any) | Ones that need an adapter are flagged |
| Maximum detour | Farther ones drop |
| Arrive with at least % | Used for range checks |
| Wanted amenities | Score higher |

Each charger can be sent to **Waze** with one tap. A charger that was slow last time (it delivered under 70% of what the truck should have taken) is marked **"Slow last time"** and scored lower.

**Data sources** (keys go on Settings › Charging & costs › Charger API keys):

| Source | Cost | Gives |
|---|---|---|
| AFDC (US Department of Energy station data) | Free key | Station list |
| Open Charge Map | Free key | Station list |
| Google Places (optional) | **Billed by Google** | Live free-stall counts, asked at most every 5 minutes per site |

## Charge sessions and costs

- **Home charging** (within 150 m of home) is logged and priced by itself from your **home electricity** rate: a flat rate and/or time-of-use periods, with months they apply.
- **Public charging:** after unplugging, enter what you paid under **Log a charge**, or let a **receipt** fill it in.
- **Receipts:** a public charging receipt email (Electrify America, ChargePoint, EVgo, Tesla Supercharger) becomes a draft session you confirm with one tap. Paste the email (text or HTML) on Settings › Media & WOPR › Charging receipts. Automatic import from your mailbox currently depends on a mail-search route in the WOPR assistant that doesn't exist yet; see [[Voice Assistant|Voice-Assistant]].

## Charging during on-peak hours

Some home electricity plans bill a **demand charge** based on your single highest on-peak hour of the month, so one hour of home charging at the wrong time can cost a lot.

- Mark a time-of-use period **alert** on the settings page. Charging at home inside it sends a phone alert (repeated every 15 minutes while it lasts), shows a **red banner** on every screen, and sets a Home Assistant sensor.
- Plugged in during the 30 minutes before an alert period, you get an amber heads-up.
- With your plan's demand charge ($/kW) entered, the alert says roughly what one hour adds.
- Detection uses your home charger's power sensor in Home Assistant if you name one, else recent home charging sessions.

## Gas comparison

Every trip and charge is compared with the same miles in a gas vehicle you pick (per driver, from the EPA's fueleconomy.gov list), split into city and highway miles. The gas price comes from your typed price or from GasBuddy prices through Home Assistant (cheapest or average of several stations).

## Truck payoff goal

"Pay off the truck with what it saves on gas." The brain keeps a day-by-day ledger of savings (gas cost minus electricity cost), with closed months frozen.

- Shown on the Charge screen, as a Drive card while parked, and as Home Assistant sensors (saved, percent, projected payoff date).
- Set the target, start date and whether home charging counts on Settings › Charging & costs › Truck payoff goal. Adjustments, the ledger, CSV export and **Recalculate** are there too.
- Only **real** truck trips count. Trips and sessions from a simulated truck are marked and never do, so a SIM brain shows $0.

## Trip energy

Trips › a trip › **Energy** shows power used and regenerated along the route on a map, with height, speed and power on a chart you can scrub, and how energy split between driving, the dash electronics and your switched accessories. It's for looking back, never live.

Until the truck box can read the pack's power, this is a **physics model** (speed, hills, weight), and it says so. The model's numbers are on Settings › Truck › Trip energy model. Optional INA226 current sensors on the truck box make the accessory and dash loads measured rather than estimated.

## Charging curve

Slate hasn't published a charging curve. The brain starts from a generic one and learns the truck's real curve from its own DC fast charging, in 5% steps. The [[Road Trips, Traffic and Weather|Road-Trips-Traffic-and-Weather]] planner uses it.

Full detail: [docs/contract.md](https://github.com/jraben/truck-assistant/blob/main/docs/contract.md) ("Payoff goal", "Charging on-peak", "Charging receipts", "Road trips").
