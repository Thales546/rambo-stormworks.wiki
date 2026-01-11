<img src="https://github.com/user-attachments/assets/1c0da4c6-d8a5-462c-8e06-d7cc44931663" align="right" width="500" />

### Default buoyancy in Stormworks
- Water is 0.1 mass/L if the vehicle is lighter than 2000 mass.
- Water is 0.05 mass/L if the vehicle is heavier than 23000 mass.
- For vehicles in between, water density scales gradually between 0.05 and 0.1 mass/L.

Fluids in enclosed volumes have double this effective density, which makes vehicles easier to sink.

### Buoyancy in the mod
Water density is now fixed at 0.5 mass/L, independent of vehicle mass, making buoyancy 5-10x higher and consistent. Fluids in enclosed volumes use 1 mass/L which is double as usual. As a result, ship sinking behavior and submarine ballast filling should remain similar to before.

You may ask why buoyancy is set to 0.5 mass/L instead of the realistic 1 mass/L. The reason is that fluids in enclosed volumes always have double the density of seawater in the game, and I could not find a way to make them equal.

Although 0.5 mass/L represents only half of real-world water density, most vehicles are still significantly lighter than their real-life counterparts—even with the increased component mass. Additionally, having double fluid mass in enclosed volumes is essential for ship sinking behavior.

<img src="https://github.com/user-attachments/assets/165bdbeb-7c64-4eca-a638-5a8c60f3639c" align="left" width="300" />

### Water drag
Water drag is reduced by roughly 50%. More importantly, increased buoyancy allows water vehicles to have a shorter draft, which further reduces drag. Additionally, filling the interiors of basic blocks (except 1×1s) with buoyancy surfaces significantly lowers drag. After reducing drag with various ways, water propellers are nerfed by %34 in combination with significantly increased mass of vehicles.