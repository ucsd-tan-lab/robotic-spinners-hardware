## Programmable Spinners PCB

PCB files for the Programmable Spinners

Format is KiCAD schematic and board layout

### Description

This PCB is designed around an Arduino Nano ESP32 and provides two main functions: controlling a fan through PWM and reading angular velocity from an onboard IMU. The fan is driven through an NMOS transistor for reliable high-current switching.

The ESP32 module and IMU are mounted on their own breakout boards and connect to this PCB through female headers. A JST connector is included to route power, ground, and additional signals to a secondary board that contains an IR LED and receiver as well as a distance sensor.

### Parts List
Arduino Nano ESP32

Adafruit MPU 6050

SOT-23 NMOS

10k and 100 Ω resistors

SS14 diode

Nano and MPU headers

SPDT Switch 

JST connectors 

Screw Terminal (For Fan)

Screw Terminal (For Battery)

0805 SMD Capacitor

Polarized Capacitor (For Battery)

### Manufacturing
<a href="https://oshpark.com/shared_projects/uEWjXHEG"><img src="https://oshpark.com/assets/badge-5b7ec47045b78aef6eb9d83b3bac6b1920de805e9a0c227658eac6e19a045b9c.png" alt="Order from OSH Park"></img><br/>
Click here to purchase the PCB Directly</a>

If you made modifications to the board, you can visit the <a href="https://oshpark.com"> OSH Park</a> website directly and just select your .kicad_pcb.

### License

MIT License

See license.txt for additional details.
