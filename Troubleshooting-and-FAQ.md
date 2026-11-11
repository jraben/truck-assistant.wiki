# Troubleshooting and FAQ

Start with the brain's health check: open **`http://<brain-address>:8080/api/health`** in any browser on the same network (in the truck: `http://10.42.0.1:8080/api/health`).

![The brain's health check](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/health.jpg)

| Field | Good value |
|---|---|
| `ok` | `true` |
| `mqtt` | `connected` (`disabled` only on a desk computer) |
| `gps` | `fix` (puck), `tablet` (tablet GPS) or `sim` (simulated). `no fix` until the puck sees the sky. `no gpsd` means the GPS service isn't running: re-run the Pi installer. |
| `ha` | `connected`, or `not configured` if you don't use Home Assistant |

## The microphone, CarPlay or tablet GPS don't work on the tablet

**Cause:** browsers only allow the microphone, location and USB devices on a **secure** page. The brain serves plain `http://` on your own network, which Chrome doesn't count as secure.

**Fix, either:**

- **Chrome flag (simplest):** on the tablet, open `chrome://flags`, search **Insecure origins treated as secure**, enter the brain's address(es) comma-separated with no spaces (for example `http://<brain-address>:8080,http://10.42.0.1:8080`), set it to **Enabled**, and tap **Relaunch**. Then allow location (and the mic) when Chrome asks.
- **HTTPS:** serve the cockpit over HTTPS, for example through a reverse proxy you run in front of the brain. The brain itself serves plain HTTP.

**Use Chrome, not Fully Kiosk.** Fully Kiosk runs on Android's System WebView, which has no WebUSB, so CarPlay can't reach the dongle, and on a plain `http` address the WebView gives the page no microphone either. Install the cockpit from Chrome (⋮ › **Add to Home screen**) and open it from that icon.

## Desk and tablet

| What you see | Most likely | Try |
|---|---|---|
| "This site can't be reached" on the computer | The brain isn't running | Start it again; leave its terminal window open |
| The tablet can't reach the computer | Firewall, or the two are on different networks | Allow Node.js on private networks; check both are on the same Wi-Fi |
| CarPlay: Chrome's USB list is empty | The hub doesn't pass data, or the Chrome flag is missing | Another hub; check the flag above and relaunch Chrome |
| CarPlay keeps dropping | The dongle isn't getting enough power | A better charger or a powered hub |
| The tablet stops charging with the hub | The hub's pass-through is too weak | A 45 W+ pass-through hub and a 45 W+ charger |
| Tasker never locks the screen | Tasker isn't a device admin | Android Settings › Device admin apps › Tasker › Activate |
| Tasker locks too soon or too late | It can't reach the brain's sleep address | Open `http://<brain-address>:8080/api/tablet/sleep` in Chrome on the tablet; fix the URL in the "Truck off" task |
| The voice button says the microphone is blocked | Not a secure page, or permission denied | See the section above; on a Pi kiosk, plug in a USB mic |

## Raspberry Pi and truck box

| What you see | Most likely | Try |
|---|---|---|
| The Pi won't boot on the bench | The ignition toggle is off, or the HAT isn't seated | Flip the toggle; reseat the HAT; check the ground wire |
| `install.sh` stops with an error | No internet on the Pi, or a typo | Check the Pi's Wi-Fi and run it again (it's safe to repeat) |
| Switching "ignition" off cuts the Pi instantly | The CarPiHAT's safe shutdown isn't set up yet (the installer doesn't do it) | Follow the CarPiHAT maker's setup guide; a 20–30 minute delay is a good start |
| **Truck box online** stays grey | Wrong Wi-Fi password in `secrets.yaml`, the Pi is off, or no power at the box | `esphome logs truckbox.yaml` from a laptop on `slate-truck`; check 12 V at its input |
| Relays click when the board starts | Wrong board (the LCTech/Modbus look-alike), or wired to K6/K7 | Use the ESP32-WROOM-32E "Relay Board x8"; use K1–K5 and K8 |
| A sense input never changes | The truck wire isn't plain 12 V on / 0 V off | Meter it; leave it unconnected if it isn't |

## In the truck

| What you see | Most likely | Try |
|---|---|---|
| A fuse blows as soon as it goes in | A short: bare wire on metal, or + and − swapped | Battery off; check that run with the meter on continuity |
| The tablet doesn't wake when the truck starts | The 12 V socket is always live, or the charger is too weak | Check the socket with the meter; use an ignition feed; a 45 W PD charger |
| The cockpit says it can't connect | The tablet isn't on `slate-truck`, or the Pi is still booting | Wait a minute; check the Wi-Fi |
| CarPlay works on the desk but not in the truck | The Chrome flag doesn't include `http://10.42.0.1:8080` | Add it and relaunch Chrome |
| GPS never gets a fix | The puck can't see the sky | Move it against the windshield, or use the tablet's GPS |
| The Pi reboots while driving | Weak power or a bad ground | Re-make the ground on bare metal; check the 5 A fuse |
| The 12 V battery is low in the morning | Something stays on | Pull fuses one at a time with the meter on the battery; ask on the issues page |

## FAQ

**Is this made by Slate?**
No. It's an independent, MIT-licensed DIY project, not affiliated with, endorsed or supported by Slate Auto.

**Does it work before I have my truck?**
Yes. It runs on a computer with a simulated truck, and you can replay real trips from a phone's location history through Home Assistant. See [[Getting Started|Getting-Started]] and [[Drivers, Trips and Stops|Drivers-Trips-and-Stops]].

**Does it read the battery level from the truck?**
Not yet. Reading the truck's data bus (CAN) waits on a delivered Slate. Until then charge level and energy are estimates and labelled as such.

**Does it change anything in the truck's own systems?**
No. It only reads truck wires through opto-isolators and switches circuits you added.

**Why does it keep asking who's driving?**
It shouldn't: the "Who's driving?" pop-up is off by default. If it appears, the setting **Ask "Who's driving?" when the truck starts** (Settings › Truck) is on. Tick **Don't ask again** on the pop-up to turn it off. Change driver any time from the driver badge on the rail.

**Where do API keys go?**
On the settings page, always. Never in a config or `.env` file.

**Can I use an iPad?**
Not for CarPlay: Safari can't talk to the CarPlay dongle over USB. Use an Android tablet with Chrome.

**Does it need the internet?**
No. Everything in the truck works offline. Weather, radar, traffic, charger searches, internet radio, cloud assistants and updates need a connection (home Wi-Fi or a driver's hotspot).

**Will it drain my 12 V battery?**
It's designed not to: the Pi shuts down after the truck turns off, relays drop after 30 minutes parked and below 11.8 V, and the truck box drops to about 0.3 W. Whether the Slate tops up its 12 V battery while parked isn't known yet, so check the voltage the morning after your first drive.

Still stuck? Open an issue on [GitHub](https://github.com/jraben/truck-assistant/issues). For security problems, open a private security advisory instead.
