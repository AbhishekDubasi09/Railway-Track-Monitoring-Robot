# Railway Track Monitoring and Live Streaming Robot

Bachelor thesis prototype at Guru Nanak Institutions Technical Campus (affiliated to JNTU Hyderabad).
A remote-controlled robot drives along a rail track, streams live video to a control station and
brushes dust and small debris off the track. A technician judges the track condition on the live image.

## Why

Inspecting railway track by hand is slow, and cracks and poor maintenance are a safety concern for
Indian Railways. The thesis explores a small, low-cost robot that brings a camera to the track
and sends the picture back to the control station.

## What it does

- Drives forward, backward, left and right, controlled from a smartphone over Bluetooth
- Pans the camera with a servo and sets a second servo to three angles: 20, 100 and 160 degrees
- Streams live video from a wireless IP camera to the control station
- Brushes dust and small debris off the track with a rotating brush
- Leaves the crack judgement to a technician, who reads it from the live image

## Hardware

- Arduino Uno (ATmega328P)
- Three DC motors: drive and cleaning brush
- Two servo motors for the camera
- HC-05 Bluetooth module with a smartphone as the controller
- Wireless IP camera with live view
- Lithium polymer battery
- Mechanical chassis with wheels and cleaning brush

Photos and the schematic are in `Hardware/`, the build in `working/` and the wiring diagrams in
`prototype_architecture/`.

## Software

The firmware is written in C++ for the Arduino (`code/robot_control.ino`). It does three things:

- Reads single-character commands from the HC-05 at 9600 baud
- Switches the motor driver pins for the four driving directions
- Moves the camera servos

Commands sent from the phone over Bluetooth:

| Key | Action |
|---|---|
| `F` / `B` | Drive forward / backward |
| `L` / `R` | Spin left / right |
| `S` | Stop the motors |
| `a` / `b` | Pan the camera 5 degrees one way / the other (0 to 180) |
| `c` / `d` / `e` | Set the second servo to 20 / 100 / 160 degrees |

The motors keep running until `S` is sent.

The smartphone interface is shown in `interfaces of Android APK & Pro/`.

## Results

- Live video from the robot reached the control station
- Driving and camera positioning worked remotely over Bluetooth
- Strong vibration during driving was traced to the mechanical design

## Limits

- The robot is remote controlled and does not drive autonomously
- It has no automatic crack detection and no obstacle sensing in the firmware
- It is one prototype, with no measured detection rate or field trial figures

## Future scope

- GPS and GSM modules for location alerts
- Solar power
- Additional sensors for track inspection
- Less manual control

## Report

The full thesis is in `docs/Major Bachelor Thesis Report.pdf`.

## License

Licensed under the [MIT License](LICENSE).
