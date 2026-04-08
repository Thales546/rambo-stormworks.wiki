### Prefab Engines
The mass of prefab engines has been increased by 20× to achieve a more realistic level. They now have buoyancy surfaces which creates drag and buoyancy.
- **Small Engine**: 30 to 600
- **Medium Engine**: 80 to 1600
- **Large Engine**: 400 to 8000

### Propellers
Because air and water drag are reduced, efficiency of propellers are lowered. Old and new efficiency values are:
- **All water propellers**: 1 to 0.65
- **Aircraft propeller**: 1 to 0.65
- **Tail rotor**: 1 to 0.64
- **Ducted fans**: 1 to 0.68
- **Rotor (light)**: 1.25 to 0.66 (sound changed to aircraft propeller)
- **Rotor (Small)**: 1.25 to 0.73
- **Rotor (Large)**: 1.25 to 0.75
- **Rotor Propeller (Small)**: 1.25 to 0.72
- **Rotor Propeller (Large)**: 1.25 to 0.74

Their mass are increased as well and air propellers' sound range is increased by 10 times.

### Liquid Fuel Rockets
The Small LF Rocket originally had a mass of 40 and produced 6300 units of thrust (approximately 100 thrust per voxel). This resulted in an excessively high thrust-to-weight ratio (TWR). To address this, the mass of LF rockets should be increased to approximately 300, 1000, and 2500 for the small, medium, and large variants, respectively.

However, there is an additional issue with LF rocket fuel mass. These rockets use oxygen and hydrogen gas, but in custom tanks, these gases have no mass. In reality, rocket fuel typically accounts for more than half of a rocket’s total mass.

As a workaround for the missing fuel mass, the mass of the rocket engines has been further increased to better approximate realistic performance.

Thrust (mass) to Weight (mass) ratios:
- **Liquid Fuel Rocket (Small)**: 6300 / 2100 = 3
- **Liquid Fuel Rocket (Medium)**: 22500 / 7500 = 3
- **Liquid Fuel Rocket (Large)**: 58500 / 19500 = 3

### Solid Rocket Boosters
Mass of SRBs and their fuel components including the fin variants are increased. TWR of SRBs are greater than the TWR of LF Rockets. Thrust (mass) to Weight (mass) ratios:
- **Solid Rocket Booster (Small)**: 2500 / 12 = 208
- **Solid Rocket Booster (Medium)**: 22500 / 400 = 56
- **Solid Rocket Booster (Large)**: 60000 / 1000 = 60
- **Solid Rocket Booster (Huge)**: 120000 / 1800 = 67

Take note that Solid Rocket fuel have also hidden 1 mass per 15000 fuel.

### Electric Motors
Their mass are quadrupled and sound gain increased.

### Train Wheels
There are no changes to train wheels yet. They have a hidden 1000 mass.