### Is this mod right for you?
With this mod, some aspects of vehicle design become more challenging, while others become easier. Aircrafts will be able to carry less fuel and payload and will require more powerful engines. There is now a real incentive to build airplanes, which are far more capable for cargo hauling than helicopters thanks to the lift provided by their wings.

Ships will have a shorter draft, making it easier to achieve natural stability by using ballast or weight blocks. Streamlined basic blocks generate less drag and sealed interiors are more important for reducing drag. Offset thrust is also less problematic especially for seaplanes.

### How is vehicle compatibility?
Although it is not impossible, due to differences in almost all physics-related aspects—mass, propulsion, buoyancy, drag, etc.—**it is not advised to make a vehicle compatible with both modded and stock setups**.

Since the mod only modifies stock components and does not add new ones, the same vehicle can function with or without the mod. No new voxels were added or removed, logic nodes are same, which ensures two-way compatibility. This means if you build a vehicle with the mod enabled and later load it without the mod, it will not lose any components or logic connections.

There are changes on paintable & buoyancy surfaces and few voxel physics shapes and they will be listed on a later pages. For example, if 1x2 wedge’s diagonal face is used as part of fluid tank interior, the tank’s capacity will shrink by using this mod. Because basic blocks (except 1x1s) are now filled to improve buoyancy and reduce drag.

### Is it possible to upload a vehicle made with this mod to Steam workshop?
Yes, it is possible, and it will not lose the additional paint options provided by the mod. After building and saving your vehicle with the mod enabled, load a non-modded save (no need to relaunch the game), then upload the vehicle to the Steam Workshop.

### Why aren’t the new paintable surfaces a separate mod?
Some components with the new paintable surfaces also include regular surfaces (such as basic blocks), which required modifications to their definition files. Features like hat (NPC) selection for passenger seats and beds also required definition file changes. Similarly, this mod involves mass adjustments in these same definition files. As a result, separating these into different mods would make them incompatible with each other.

### Are there modding limitations that restrict how certain aspects can be modified?
Yes, there are certain limitations and I tried to workaround them:
- Jet engines can't be nerfed unlike propellers. So, [high-speed drag](https://github.com/Thales546/rambo-stormworks/wiki/Aerodynamics) is kept although at less severity.
- Water jet can't be nerfed, making it advantageous than water propellers which are nerfed by 35 percent.
- Increasing the mass of Wheels and Tank Drive Wheels directly affects their acceleration, so their mass could not be increased as much as desired.
- The mass of fluid in custom tanks is always double the mass of the same fluid in the sea. Although this is a limitation, it is most likely the requirement for sinking mechanic due to thick block size. I have no complaints here.
- The mass of fluid in prefab tanks (both fluid and gas tanks) is 0.1 mass per liter and it can't be changed. So, I increased the mass of these prefab tanks.
- Gas mass in custom gas tanks is zero. This is a bug but probably won't be fixed. As a workaround, I increased the mass of Liquid Fuel Rockets further.
- Many components have hidden mass; they are mostly the moving ones (not the multibody components) such as doors, wheels or the ones with inventory such as ammo drum and duct. Check my [**Guide**](https://steamcommunity.com/sharedfiles/filedetails/?id=3151175220) for details.
- I wanted to modify the lift and thrust forces of wings, control surfaces, and propellers using **LUA Components**. Features such as realistic gliding, stalls, and propeller efficiency decreasing with increasing speed could have been some of the best aspects of the mod. Unfortunately, the physics function (`component.physicsImpulse`) does not apply force at the component’s position; instead, it applies the force at the center of mass of the body. Because of this limitation, it is currently not possible.

### Why does it change component mass and propulsion instead of being only a game_constants (buoyancy, air/water drag..etc) mod?
Stock vehicles are usually overpowered unless they deliberately built with modest powerplants and weight blocks, which runs counter to challenging design. **Overpowered vehicles can reach extreme speeds if there was not extreme drag as well**. Therefore, in my opinion, a physics mod for Stormworks needs component mass and propulsion rebalancing to make a meaningful shift toward realism.

### Is my old mod (Aviation Parts and Block Overhaul) compatible with this one, and why hasn’t it been updated?
Even though it is technically compatible, it does not share the same philosophy, as it was not possible to modify the game’s physics at the time it was made. In the future, I may take pieces from it, update and re-upload them separately as windows, square pyramids, wings & control surfaces, and so on.

### Is there any other change which is not documented anywhere else?
Wind sound volume at high altitudes has been reduced.

### Recommended mods
- [Frustum aka Square Pyramids](https://steamcommunity.com/sharedfiles/filedetails/?id=3657682402)

### Incompatible mods
- Mods changing game_constants
- Mods changing stock component definitions or meshes in some cases (new paintable surfaces)