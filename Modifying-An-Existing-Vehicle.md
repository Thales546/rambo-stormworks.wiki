This basic guide helps you to modify existing vehicles to use with this mod.

### Remove exploits
This mod aims to create physics in order to remove the **need** for these exploits;
- **Swarm of pivots filling enclosed volume to improve buoyancy**: Bad for CPU performance and the buoyancy gain is not that significant.
- **Pivot pushing wheel up to float over water**: Adds complexity to vehicle and does not function as good as natural buoyancy.
- **Negative fin factor**: This exploit is used to reduce drag, but while it reduces drag at certain direction, it increases drag at another direction which often causes issues. Also fine tuning it is not easy that may cause your aircraft to accelerate without any propulsion at higher altitudes where air drag is reduced.
- **Negative fuel factor**: This exploit is often used to lighten up water vehicles. While large and slow ships may not be impacted too much, it causes loss of inertia for seaplanes.
- **Non-continuous buoyancy surface (gap) on the same body**: This is often caused by stretching blocks via xml-editing or it can occur even without xml-editing. For example Electric Relay block lacks buoyancy surface on its middle voxel. When a vehicle body has a gap, it produces many problems such as not-working engines, enclosed volumes behaving like not enclosed, no buoyancy, less amount of lift produced by wings or control surfaces...etc. To make sure there is no gap in the body, you can place a liquid meter block on that section of the body and spawn your vehicle on the ground; if you read positive value from the liquid meter, then there is a gap.

### Reduce mass
Engine components, seats (because they represent the character/passenger mass) and fuel are much heavier than before. Forget about having an engine with too many cylinders only to run it at very low RPS. Also forget about carrying huge amounts of fuel or too many seats. Electric motors, generators, batteries are heavier, weight block is 50 mass, check component mass before placing.

Adding extra weight on aircraft for speed or stability is common practice in Stormworks, but now with Physics Overhaul mod, there is usually no need. Thus, remove unnecessary weight blocks (or battle cannon barrels..etc) if your vehicle is heavier than it should be. Large ships may be less affected since they are built mostly from basic blocks.

### Or increase mass
Even though components are heavier overall, large ships may require more mass because of 5 to 10 times higher buoyancy. The old un-deprecated Static Block is now 500 mass weight block that can be handy for ships.

### Upgrade powerplant
Because water and air propeller efficiencies are nerfed and vehicles are heavier, they usually require more power. Running the engine at higher RPS, adding supercharger to a modular engine or increasing the size of engine are the options.

### Reduce fuel amount
Fuel in custom tanks is now 1 mass per liter (0.2 mass with stock physics), and the mass of prefab tanks has been increased accordingly. Seriously consider reducing the amount of fuel carried to save weight. The same applies to other fluids that must be carried, such as water in water bomber aircraft.

### Tanker truck
Fluid mass in tanker trucks may cause more severe impact than before on wheel suspensions. Increase weight of the truck to fix this problem.

### Wings and control surfaces
The effective surface area of wings, control surfaces, and fins has been increased overall and made proportional to their sizes. Check the [Wings](https://github.com/Thales546/StormworksPhysicsOverhaul/wiki/Vehicle-Control:-Wings,-Wheels,-Seats#wings) page, especially the increase on Wing Front Section (Small) is greater than others that may impact your aircraft's center of lift.

### Check dry and wet center of mass
The center of mass may shift as a result of the component mass rebalance (heavy engine components). Also, because of five times heavier fuel in custom tanks, wet center of mass may be significantly far away from dry center of mass. Ideally, the wet and dry centers of mass should be close to each other.

### Vehicle shape and sealing
Because vehicle shape now plays a bigger role in drag reduction, vehicles with sealed interiors and few or no XML-edited shapes benefit the most. Aerodynamic nose cone makes no difference with stock aerodynamics but makes big difference with Physics Overhaul mod.

### Buoyancy surface changes
Buoyancy surface changes may affect the enclosed volumes in these cases:
- If the walls are made of 1x2, 1x4 wedges, the internal volume of that enclosed space will shrink. See [Blocks](https://github.com/Thales546/StormworksPhysicsOverhaul/wiki/Blocks) page for details.
- Minor changes on some Wing sections, see [Wings](https://github.com/Thales546/StormworksPhysicsOverhaul/wiki/Vehicle-Control:-Wings,-Wheels,-Seats) page for details.
- Wheels, except tank and train wheels, now have buoyancy surfaces, see [Wheels](https://github.com/Thales546/StormworksPhysicsOverhaul/wiki/Vehicle-Control:-Wings,-Wheels,-Seats#wheels-tank-wheels-and-skis) page for details.
- Skis
- Tyres
- Compact Pilot, Driver and Passenger seats' bottom surfaces

### Paint
There are new paint options for a lot of components. As a result some surfaces of those components may appear white or other color. Thus, you may need to paint those.
