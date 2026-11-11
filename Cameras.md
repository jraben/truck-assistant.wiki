# Cameras

**Live cameras on the dash, an automatic rear view in reverse, a dashcam loop with a Save button, and motion clips while parked.** Cameras are optional.

![The Cams screen with five desk test patterns](https://github.com/jraben/truck-assistant/raw/main/docs/install/img/cockpit-cams.jpg)

## What you get

- **Cams screen:** a grid of every camera, or one camera full size (tap a tile). Each tile shows its delay (latency).
- **Reverse:** the rear camera comes up alone, with **parking guides**, and goes back to where you were 3 seconds after you leave reverse. Guides are adjustable per camera. Needs the reverse wire on the truck box.
- **Dashcam:** loop recording of the cameras you tick (front and rear by default) to the Pi's SSD in one-minute pieces, so a power cut never ruins a recording. The oldest are dropped past a size cap (64 GB by default).
- **Save clip:** keeps the last 60 seconds and the next 30 seconds from each recorded camera. Saved clips are never deleted automatically. Play or download them on the Cams screen or the phone **Truck** page.
- **Parked motion:** with the Pi awake and the truck off, a bump (the truck box's tilt sensor), the LTE watch's vibration sensor, or a scene change on a camera saves a 30 + 30 second clip and raises an alert. See [[Home Assistant and Remote|Home-Assistant-and-Remote]].

On a desk, a simulated truck shows five moving test patterns.

## Which cameras

| Where | Camera | Notes |
|---|---|---|
| **Outside the truck** | **AHD** cameras: sealed, 12 V, long cables, $20–30 each | Each becomes a USB camera through a small AHD-to-USB (UVC) module. Check the module offers **MJPEG**, or 1080p runs at about 6 fps. |
| **Inside the cab or bed** | A USB (UVC) webcam | Skips the capture module |
| **Factory backup camera** | **Leave it alone** | It's the legally required reverse view on the instrument cluster. A copy *could* be tapped through a video distribution amp, but that hasn't been checked on a real Slate. |
| **360° bird's-eye** | A stitched kit with its own control box | $350–700, needs calibration, and there's no obvious spot yet for the side cameras on a Slate. Not a first buy. |

Suggested positions: **front** at the centre of the lower front fascia, tilted 20–30° down; **hitch** on the 2" receiver on the printed [hitch-cam-mount](https://github.com/jraben/truck-assistant/blob/main/print/hitch-cam-mount/README.md), looking at the ball; **bed** at the top centre of the bed's front wall (it needs IR or the bed lights under a closed tonneau).

## Power and wiring tips

- **Cameras go on a powered USB hub**, never straight on the Pi. The SSD and the CarPlay dongle already use most of what the Pi's USB ports can give.
- Run camera cables along the frame rail and into the cab through an **existing** rubber floor plug swapped for a cable gland. Leave a drip loop before every grommet, seal outside joints with adhesive-lined heat-shrink.
- **Heat:** most cheap cameras are rated to about 70 °C and the capture modules to about 60 °C. Mount cameras in shade, print hoods in light-coloured ASA, and keep the modules and hub under the dash, not on top of it.
- Don't stream or record continuously while parked: four cameras plus the Pi can flatten a small 12 V battery overnight.

Camera install steps: Step 6 of the [truck install guide](https://github.com/jraben/truck-assistant/blob/main/docs/install/truck.md#step-6-cameras-optional).

## How it works

go2rtc on the Pi reads each camera once and serves it to every viewer as low-delay WebRTC; the brain records from it. Browsers never talk to go2rtc directly: the brain passes the stream through, so the remote login covers it. Without go2rtc (for example on a Windows desk) the brain falls back to plain MJPEG, which still records but has no WebRTC and no parked motion detection.

Set cameras up on Settings › **Cameras & remote**: pick each device from the list, name it, and choose its size and whether it records.

## Unknowns

- Whether a Pi 5 (no hardware video encoder) keeps up with four 720p cameras plus recording. A Pi 4 has the encoder; lower resolution or fewer recorded cameras are the levers.
- The factory backup camera's signal and whether tapping it leaves the cluster's picture intact.

Full research, prices and the three camera setups ($100 / $250 / stitched 360°): [docs/cameras.md](https://github.com/jraben/truck-assistant/blob/main/docs/cameras.md). Pipeline and alerts: [docs/remote.md](https://github.com/jraben/truck-assistant/blob/main/docs/remote.md).
