## Programmable Spinners PCB

PCB files for the Programmable Spinners

Format is KiCAD schematic and board layout

### Description

This PCB is designed around an Arduino Nano ESP32 and provides two main functions: controlling a fan through PWM and reading angular velocity from an onboard IMU. The fan is driven through an L293D Motor Driver for reliable high-current switching.

The ESP32 module and IMU are mounted on their own breakout boards and connect to this PCB through female headers. A JST connector is included to route power, ground, and additional signals to a secondary board that contains an IR LED and receiver as well as a distance sensor.

### Parts List
Arduino Nano ESP32

Adafruit MPU 6050

Nano and MPU headers

SPDT Switch 

JST connectors 

Screw Terminal (For Fan)

Screw Terminal (For Battery)

0805 SMD Capacitor

Polarized Capacitor (For Battery)

L293D Motor Driver

### Manufacturing
These boards were manufactured by [JLCPCB](https://jlcpcb.com/). JLCPCB does not support shareable project links, so to order the same board you will need to upload the fabrication files yourself.

### License

MIT License

See license.txt for additional details.
