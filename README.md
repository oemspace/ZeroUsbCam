# ZeroUSBCam

Live view, recording, photos and playback for USB webcams on the M5Stack Cardputer Zero.

> **Status:** version 0.1.0, not yet tested on a Cardputer Zero.

## What you need

- M5Stack Cardputer Zero
- A UVC (standard USB) webcam
- An internet connection during install, if `ffmpeg` or `v4l-utils` is missing

## Install

Copy `zerousbcam_0.1.0_all.deb` to the device, then run these from that folder:

```sh
sudo apt install ./zerousbcam_0.1.0_all.deb
systemctl --user restart APPLaunch
```

## Use

1. Set USB to **Host** mode and plug the webcam into the USB-A port.
2. Open **ZeroUSBCam** from the launcher. Live view starts automatically.

| Key | Action |
|---|---|
| R | Start or stop recording |
| S | Take a photo (not while recording) |
| P | Play the latest recording (not while recording) |
| L | Return to live view, or retry the camera |
| Q or Esc | Quit |

A red square on the preview means recording is in progress. It is not saved into the video.

## Your files

Photos (`.jpg`) and videos (`.mkv`) are saved in `~/ZeroUSBCam`, named by date and time.

To copy them to a computer:

```sh
scp -r <user>@<device-ip>:ZeroUSBCam .
```

## Troubleshooting

| Problem | What to try |
|---|---|
| No icon | Run `systemctl --user restart APPLaunch` |
| "No USB camera" | Check Host mode, reconnect the camera, press **L**. Run `lsusb` to confirm it's detected |
| Video stopped | Read `~/ZeroUSBCam/ffmpeg.log` |
| App closes or keys do nothing | Run `/usr/share/APPLaunch/bin/zerousbcam` over SSH and note the error |

## Limitations

- No sound
- Capture is requested at 640×480
- The preview pauses briefly when you take a photo or start recording
- Playback covers only the latest recording
- Cameras without MJPEG may record choppily
- Not listed in the M5Stack AppStore

## Uninstall

```sh
sudo apt remove zerousbcam
systemctl --user restart APPLaunch
```

Your photos and videos are kept.
