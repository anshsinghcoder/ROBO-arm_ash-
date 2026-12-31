# ROBO-arm_ash

A robotic soldering arm that does not cost you a liver and a kidney.

## Overview
A desktop robot arm that moves a soldering tip using four stepper motors, controlled by an ESP32. The aim is affordable automated soldering for makers and small workshops.

**Status:** in design. It has not been built yet.

## Why I made this
TODO: two or three sentences in your own words.

## 3D model
![3D model of the robot arm](images/robot-arm-3d.png)

## Electronics
![Schematic](images/schematic.png)

| Part | Qty | Role |
|---|---|---|
| ESP32-WROOM-32 | 1 | Main controller |
| A4988 stepper driver board | 4 | One per motor |
| Stepper motor | 4 | Moves the arm (TODO: model) |
| AMS1117-3.3 | 1 | 3.3 V logic supply |
| 100 uF capacitor | 4 | One on each driver's motor supply |
| 10 uF capacitor | 2 | Regulator input and output |
| 10 k resistor | 1 | Used with the push button circuit |
| Push button | 2 | BOOT and a second button (likely reset) |
| I2C OLED | 1 | Status display |
| Barrel jack | 1 | Power input |
| 4-pin headers | 6 | Motors (4), OLED (1), and J1 (1) |

## Still to come
- [ ] PCB layout and Gerbers
- [ ] Wiring diagram
- [ ] CAD source files, STEP and STL
- [ ] Firmware
- [ ] Assembly and flashing steps
- [ ] Bill of materials with prices and links
