### Wings
Mass and the lift parameter (rudder_surface_area) have been updated for all wing sections to make them proportional to their size. Lift parameters for wings are set to 0.5 per voxel:
- **Wing Front Section (Small)**: 4 to 10.5
- **Wing Section (Small)**: 8 to 9
- **Wing Section (Medium)**: 20 to 24
- **Wing Section (Large)**: 40 to 100
- **Wing Section (XLarge)**: 70 to 136
- **Wing Section (XXLarge)**: 120 to 171

First three of the Wing sections have minor buoyancy surface improvements. Also there are more paintable surfaces for them.

<img src="https://github.com/user-attachments/assets/aee3e693-4b1b-4e5d-9959-80ff12811904" height="240" />
<img src="https://github.com/user-attachments/assets/e1419577-cd5a-4b71-9330-f94fc2166be6" height="240" />
<img src="https://github.com/user-attachments/assets/49f587e2-d881-4aad-bde8-d03f8f53b223" height="240" />

### Control surfaces & fins and rudders
Similar to Wing section, control surfaces have higher mass and lift parameters proportional to their size, and have more paintable surfaces. Lift parameters:
- **Control Fin Small**: 2 (no change)
- **Control Fin Medium**: 8 (no change)
- **Control Fin Large**: 12 (no change)
- **Control Surface (Small)**: 10 to 16
- **Control Surface (Medium)**: 28 to 33
- **Control Surface (Large)**: 70 to 64
- **Fin Rudder**: 3.2 to 5
- **Rudder**: 13 (no change)

Control fins have higher lift parameters per voxel, but a much lower deflection angle.

### Keels
- **Keel (Large)**: 2000 to 10000
- **Keel (Medium)**: 1000 to 5000
- **Keel (Small)**: 500 to 1000

### Wheels, tank wheels and skis
<img src="https://github.com/user-attachments/assets/ac962d12-b529-45c4-b0d3-741390977e3d" align="right" width="500" />

Wheels now have buoyancy surfaces and they produce drag and provide buoyancy. Their mass are also increased but not as much as I wanted to. Because increasing their mass also makes them harder to accelerate with propulsive power. Also take note that wheels and skis have [hidden mass](https://steamcommunity.com/sharedfiles/filedetails/?id=3151175220) and it changes by tyre radius. Buoyancy surfaces were added to skis as well.
- **Ski**: 12 to 44 (hidden mass: 10)
- **Ski (Small)**: 8 to 12 (hidden mass: 10)
- **Wheel 3x3**: 10 to 14 (hidden mass: 7)
- **Wheel 3x3 (Suspension)**: 15 to 24 (hidden mass: 7)
- **Wheel 5x5**: 20 to 40 (hidden mass: 11.5)
- **Wheel 5x5 (Suspension)**: 30 to 60 (hidden mass: 11.5)
- **Wheel 7x7**: 40 to 100 (hidden mass: 17)
- **Wheel 7x7 (Suspension)**: 60 to 150 (hidden mass: 17)
- **Wheel 9x9**: 80 tp 240 (hidden mass: 21.5)
- **Wheel 9x9 (Suspension)**: 120 to 360 (hidden mass: 21.5)
- **Wheel Coaster**: 4 (no change) (hidden mass: 4) (bracket is paintable)
- **Large Landing Wheel**: 8 to 32 (hidden mass: 32) (bracket is paintable)
- **Medium Wheel**: 10 to 60 (hidden mass: 60)
- **Small Wheel**: 5 to 16 (hidden mass: 16)

Mass of **Tank Wheels** are increased to realistic levels since they do not affect the propulsive power. But mass of **Tank Drive Wheels** are not changed because increasing their mass affects the acceleration too much.

- **Tank Wheel (Small)**: 20 to 100 (hidden mass: 8)
- **Tank Wheel (Small/Wide)**: 25 to 200 (hidden mass: 8)
- **Tank Wheel (Medium)**: 30 to 360 (hidden mass: 12.5)
- **Tank Wheel (Large)**: 40 to 640 (hidden mass: 12.5)
- **Tank Wheel (Huge)**: 80 to 2500 (hidden mass: 20)

Base part of wheels and tank wheels are now paintable.

### Seats and other components

<img src="https://github.com/user-attachments/assets/b4098b5a-146f-496b-8f06-5fb96a2d522f" align="right" width="500" />

The mass of vehicle control seats has been increased to reflect the weight of the crew, since characters weigh only 3 mass when seated by default.

Passenger seats and beds receive a smaller mass increase, as they are considered to be occupied at 2/3 and 1/2 capacity respectively, while control seats are assumed to be always occupied. Some of the mass changes of seats to give an example:
- **Compact Pilot Seat**: 7 to 100 (10 for seat itself, 70 for the crew, 20 for the crew equipment, full occupation ratio)
- **Passenger Seat**: 6 to 66 (6 for the seat itself, 47 for the passenger, 13 for the luggage, with 2/3 occupation ratio)
- **Bed**: 20 to 75 (30 for the bed itself, 35 for the passenger, 10 for the luggage, with 1/2 occupation ratio)
- **Pilot Seat**: 20 to 105
- **Control Handle**: 1 to 72
- **Helm**: 15 to 96
- **Pilot Seat (HOTAS)**: 50 to 145
- **Driver Seat**: 10 to 110
- **Saddle Seat**: 5 to 84
- **Space Seat**: 3 to 155

This change makes seats significant contributor to the total vehicle mass.

Bottom of compact pilot seat, driver seat and passenger seat have new paintable surfaces. All seat backs are now passable like the passenger seat allowing free movement to rear. The physical shape of the voxel on flight stick of compact pilot seat is reduced to allow character to move with more freedom.

Decorative static NPCs can be selected by hat selection on passenger seats and beds.
![alt](https://github.com/user-attachments/assets/993c12cd-7cc2-477f-81bc-d88977afe588)

Additionally in this category, radios and gyro become lighter. Friction pad becomes paintable.
- **Gyro**: 10 to 4
- **RX Directional**: 20 to 15
- **RX Directional (Large)**: 35 to 75
- **Radio RX Huge**: 20 to 3 (hidden mass: 1)
- **Radio RX Large**: 12 to 2 (hidden mass: 1)
- **Radio RX Medium**: 8 to 1 (hidden mass: 1)
- **Radio RX Small**: 5 to 1
- **Radio Video Recv and Xmit**: 10 to 3
