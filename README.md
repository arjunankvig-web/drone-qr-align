# Drone QR Align

A C++ and OpenCV scanner that finds QR codes in a drone's camera feed, reads them, and works out which way the drone should move when the code is off-centre or cut off by the edge of the frame. It targets the Raspberry Pi 4.

The scanner does not fly the drone. It passes each movement suggestion to a script, which you connect to your flight controller.

## How it works

1. A background thread keeps the newest camera frame ready.
2. The scanner takes a short burst and keeps the sharpest frame.
3. It looks for a QR code on a smaller copy of that frame, for speed.
4. If the code is readable, it saves a cropped photo and runs `hooks/send_capture.sh`.
5. If the code is partial or off-centre, it runs `hooks/move_command.sh` with a direction, a strength and a reason.

## Build and run on Linux or Raspberry Pi

```bash
cd pi4
./build.sh
./build/qr_scanner_pi4 config.cfg
```

`build.sh` installs OpenCV with `apt` if it is missing. Press `q`, Esc or Ctrl+C to stop. Without a screen, the scanner carries on without a preview window.

Check a build without a camera:

```bash
./build/qr_scanner_pi4 --test
```

Settings are explained in [pi4/README_PI4.md](pi4/README_PI4.md). Set `focal_length_px` from a calibration of your own camera, because the expected QR size depends on it.

## Files

| Path | Purpose |
|---|---|
| `pi4/` | Raspberry Pi version: source, build script, settings and service file |
| `qr_scanner_all_in_one.cpp` | Same scanner with two extra self-tests |
| `V1.cpp`, `V2.cpp` | Earlier prototypes that simulate a descent |
| `hooks/` | Scripts the scanner calls |
| `captures/` | Example photos |
| `*.dll`, `*.exe` | Windows libraries and builds. The `.exe` files may be older than the source |

## Limitations

- The altitude in `V1.cpp` and `V2.cpp` is a placeholder, not a sensor reading.
- Movement directions assume the top of the camera image faces the front of the drone.
