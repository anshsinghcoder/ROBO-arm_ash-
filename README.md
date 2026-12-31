# ROBO-arm_ash
### A robotic soldering arm that does not cost you a liver and a kidney.

![Base exploded view](image/render.PNG)


## Overview 
A desktop robot arm that moves a soldering tip using four stepper motors, controlled by an ESP32. The aim is affordable automated soldering for makers and small workshops. it also looks kinda cool ngl.. 

## Why I made this?
- i noticed in fab companies and big electronics manufacturers in india typically tendd to have manual soldering lines of 20-40 people which is insane . they have so much exhaustion as soldering is a very precise job ! . they also have good number of lost material / damages basically errors..
- that is where i thought why not make this ! cost less than engineer and does significantly more ! 

## 3D model
[View in 3D](cad%20files/base.stl)


### There is a complete  BOM as csv in the files section , however i can't give any price to the arms and body themselves . u can 3d print them , cnc them USE THE CAD FILES TO FIND OUT HOW MUCH IT COSTS IN YOUR LOCALITY LOVEEE YA ! 

### HERE ARE ALL THE PARTS TO MAKE THIS LEGEND (SUGGEST SOME COOL NAMES FOR IT , I LIKED POPEYE NGL)
- **ESP32-WROOM-32 (`U2`):** The brain—runs 4-axis motion, kinematics, and UI comms.
  
- **4× NEMA 17 + 4× A4988 (`A1`–`A4`):** Moves base, shoulder, elbow, and wrist. Keep the heatsinks stuck on.

- **Power (`J2`, `J1`, `U1`):** `24 V` in at `J2` → off-board buck on `J1` → `AMS1117-3.3` for `3.3 V` logic.

- **Caps & headers:** `100 µF` (`C3`, `C5`–`C7`) eats motor spikes, `10 µF` (`C2`, `C4`) smooths `U1`, and 4-pin headers (`J3`–`J5`, `J7`) keep motor cables pluggable.

- **Controls:** `BOOT` (`SW1`), `RESET` (`SW2` + `R1` `10 kΩ`), and a `0.96"` I²C OLED (`J6`).

- **Body (`cad files/`):** Rotating base, bicep ("arnold"), forearm, motor clamp, and soldering iron clamp.

## Quick assembly gyide and cautions so that u dont become KFC ! 
1. **Print parts:** Use **PETG or ABS** for the iron clamp and forearm so heat doesn't soften them (PLA is fine for the base).
2. **Solder the PCB:** Small parts first (`U1`, `R1`, caps—watch `-` polarity), then headers/jack, then `U2` and driver sockets.
3. **Power check:** Verify `3.3 V` at `U1` and set `A4988` `Vref` with motors **disconnected**. Never unplug a motor while powered.
4. **Build the arm:** Seat the bearings and motors, tighten the clamps so the motor and forearm stay parallel, and leave wire slack at each joint.
5. **Test cold first:** Hold `BOOT`, tap `RESET`, flash the firmware, test motion with the iron unplugged, then heat it up.

