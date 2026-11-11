# Installing in the Truck

**This page summarises how the bench-tested system moves into a Slate.** The full guide, with every step, diagram and test, is **[docs/install/truck.md](https://github.com/jraben/truck-assistant/blob/main/docs/install/truck.md)**. Read all of it once before you start.

> **Do the desk install first.** Finding a bad hub or a wrong password takes five minutes on a bench and an afternoon in a truck. See [[Getting Started|Getting-Started]] and the [desk install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/desk.md).

> **Nothing about a delivered Slate has been measured yet.** The fuse box layout, which wires are switched, where the ignition and reverse signals are, how much room is under the dash and how the Five Switch is wired are all unknown. The guide shows you how to **find out** each of these with a meter, and never asks you to cut or splice a factory wire.

![Where everything goes in the cab](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/truck-layout.svg)

## Safety first

- **The Slate is an EV. Its high-voltage battery can kill you.** High-voltage cables are **orange**. Never touch, cut, tap, pierce or zip-tie anything orange, and never open a cover with a high-voltage label. This project only uses the truck's **12 V** system.
- **Disconnect the 12 V battery** (negative terminal first) before working in the fuse box or running power wires. Follow Slate's owner's manual for the order on this truck.
- **Every new wire gets a fuse where its power comes from.** Never fit a bigger fuse than the guide says. A fuse that keeps blowing means a fault to find.
- **Stay clear of airbags.** Never mount anything on or in front of a panel marked "SRS" or "AIRBAG". Never tap an airbag, brake or steering fuse.
- **Heat:** a parked cab in desert summer passes 70 °C. Printed parts on the dash must be **ASA**, never PLA or PETG.
- **Warranty:** fuse taps and existing grommets are the least invasive method there is, but adding anything to a new vehicle is your decision.

## The steps

| Step | What you do |
|---|---|
| 1. Plan | Sit in the truck with masking tape and mark where each part goes: tablet in the Tablet Mount, brain under the passenger-side dash, GPS puck against the windshield, truck box under a seat, fuse block near the fuse box. |
| 2. Find power | With a multimeter, find one **constant** and one **ignition (switched)** fuse slot. Check whether the dash 12 V socket is switched. Fit add-a-circuit fuse taps and a 6-way fuse block. |
| 3. Brain | Print and assemble the [brain enclosure](https://github.com/jraben/truck-assistant/blob/main/print/brain-enclosure/README.md), mount it on the slide-out [service kit](https://github.com/jraben/truck-assistant/blob/main/print/service-kit/README.md) rail, and connect 12 V constant, ignition sense and ground to the CarPiHAT. |
| 4. Tablet | Mount it, power it through a 45 W USB-C charger and a pass-through hub (the Carlinkit plugs into the hub), join `slate-truck` Wi-Fi, and point the cockpit icon and Tasker at `http://10.42.0.1:8080`. |
| 5. Truck box | Mount it under a seat, power it from the fuse block, wire the sense inputs through opto-isolators one at a time, and wire the relay outputs. See [[Truck Control|Truck-Control]]. |
| 6. Cameras (optional) | AHD cameras outside, each through an AHD-to-USB module into a powered hub. The factory backup camera is left alone. See [[Cameras|Cameras]]. |
| 7. First power-up | Reconnect the battery and add fuses **one at a time**, checking the top bar after each. |
| 8. Calibrate | Battery voltage trim, zero tilt on level ground, and test every relay. |
| 9. Test drive | With a passenger working the tablet. Then check the 12 V battery voltage the next morning. |

![Truck power: one fused feed per thing](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/truck-power.svg)

## Fuse sizes used in the guide

| Circuit | Fuse |
|---|---|
| Fuse block feed | 30 A inline, within 20 cm of the source |
| Brain (CarPiHAT) | 5 A |
| Truck box | 3 A |
| Ignition and reverse sense wires | 1 A |
| Each camera circuit / camera USB hub | 5 A |
| Board relay driving a big 40 A relay's coil | 2 A |

## The Five Switch is a question mark

It may not be five plain 12 V wires; it may be a panel on a data bus. Meter each accessory's wire first: **12 V when on and 0 V when off** means the truck box can read it. Anything else, leave it unconnected. The truck box works fine without those inputs.

## After power-up: what the top bar should say

| Top bar shows | Means |
|---|---|
| **Brain** green | The tablet reaches the Pi |
| **Truck box online** green | The ESP32 is talking to the Pi |
| **GPS** green | A position, from the puck or the tablet (give it a few minutes outdoors the first time) |
| **OFFLINE** amber | No internet yet. Normal until the truck is on home Wi-Fi or a driver's hotspot. |

For details, open `http://10.42.0.1:8080/api/health` on the tablet.

## The overnight check matters most

Nobody knows yet whether the Slate tops up its 12 V battery while parked. The truck box draws about 1 W all the time (about 0.3 W once its Wi-Fi turns off 15 minutes after parking). If the battery is noticeably lower each morning, pull the truck box's fuse and ask on the project's [issues page](https://github.com/jraben/truck-assistant/issues) before going further.

## Help wanted

If you measure a delivered Slate, please share: the fuse box location and type, which slots are constant or switched, whether the dash socket is switched, the ignition and reverse wires, how the Five Switch is wired, the room under the dash, whether the 12 V battery is topped up while parked, and how the speakers are fed.

Related: [[Hardware and Parts|Hardware-and-Parts]], [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]], [security notes](https://github.com/jraben/truck-assistant/blob/main/docs/security.md).
