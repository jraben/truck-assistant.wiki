# Truck Control

**The Control screen switches the accessories you've added (lights, compressor, fridge, inverter) through the truck box, and shows what each one draws.**

![The Control screen](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/cockpit-control.jpg)

## The truck box

The truck box is an inexpensive ESP32 board with eight relays, running [ESPHome](https://esphome.io). It sits under a seat and joins the Pi's `slate-truck` Wi-Fi.

| It does | It never does |
|---|---|
| Switches circuits **you** added | Power or switch anything of Slate's |
| **Listens** to truck wires (ignition, reverse, Five Switch) through opto-isolators, so no current flows back into the truck | Write to the truck's own systems |
| Measures cabin temperature and humidity, 12 V battery voltage, pitch and roll | |
| Optionally reads BLE tire-pressure caps and INA226 current sensors | |

## The six relays

| Relay | Default name | Wire it as |
|---|---|---|
| 1 | Bed lights | Direct (5 A or less) |
| 2 | Light bar | Direct if 5 A or less, else through a 40 A relay |
| 3 | Rock lights | Direct |
| 4 | Air compressor | Through a 40 A relay |
| 5 | Bed fridge | Direct if 5 A or less |
| 6 | Inverter | Its remote-on wire, or through a 40 A relay. On board terminal **K8**, not K6. |

Board terminals **K6 and K7 are not used**: they misbehave when the board starts up. Rename relays and set each load's watts on Settings › Truck › **Relay names & power**.

**Watts shown are estimates** from the numbers you enter, labelled as such, unless you fit optional INA226 current sensors, which make them measured. The tablet's own charging power is counted too.

## Built-in safety (runs on the truck box, even with the Pi off)

| Rule | Default |
|---|---|
| **Relays always start OFF** after power-up. Nothing is restored. | Always |
| **Low-voltage cutoff:** every relay drops, and ON is refused, below a voltage for 30 s | 11.8 V; clears after 60 s above 12.4 V |
| **Parked shutoff:** every relay drops after the truck has been off for a while (turning one on restarts the clock) | 30 minutes; the fridge is exempt by default |
| **Compressor interlock:** runs only with the ignition on, stops after a maximum time, then rests | 10 min on, 5 min cooldown |
| Losing Wi-Fi never reboots the board (a reboot would drop the fridge) | Always |

The limits can be changed from Home Assistant or over MQTT and are kept on the board. Match the compressor times to your compressor's duty rating.

## Sense inputs

| Input | Truck signal |
|---|---|
| Ignition | Any 12 V that's live only with the truck on |
| Reverse | 12 V only in reverse (reverse light feed) |
| Five Switch 1–5 | Each switch's output, **only if** it's plain 12 V on / 0 V off |

**The Slate's Five Switch may be a panel on a data bus, not five plain wires.** Meter each one before tapping it; if it isn't a clean 12 V / 0 V, leave that input unconnected. The truck box works fine without it.

## Calibration

- **Battery voltage:** compare a multimeter reading with the Control screen's and set the truck box's **Battery V Trim** (from Home Assistant or an MQTT tool).
- **Tilt:** park on known-level ground and press **Zero Tilt**.

Both are in Step 8 of the [truck install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/truck.md#step-8-calibrate).

## Who can switch the relays

Anyone on the truck's Wi-Fi can reach the MQTT broker, and Mosquitto on the Pi has no password, so **the `slate-truck` Wi-Fi password is what keeps strangers off the relays**. Use a long one. The safety rules above still hold whoever sends the command.

## Building it

- Bench flash and test: Part 5 of the [desk install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/desk.md#part-5-the-truck-box-on-the-bench)
- In the truck: Step 5 of the [truck install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/truck.md#step-5-the-truck-box-under-the-seat)
- Pin table, parts and firmware: [firmware/truckbox/README.md](https://github.com/jraben/truck-assistant/blob/main/firmware/truckbox/README.md)

![Truck box wiring](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/truckbox-wiring.svg)
