<img src="https://github.com/user-attachments/assets/1c0da4c6-d8a5-462c-8e06-d7cc44931663" align="right" width="500" />

### Stock buoyancy
Here are few facts about stock buoyancy in Stormworks:
- Water is 0.1 mass/L if the vehicle is lighter than 2000 mass.
- Water is 0.05 mass/L if the vehicle is heavier than 23000 mass.
- For vehicles in between, water density scales gradually between 0.05 and 0.1 mass/L.

Fluids in enclosed volumes have double this effective density, which makes vehicles easier to sink (or able to sink in many cases).

### Buoyancy in this mod
Water density is now fixed at 0.5 mass/L, independent of vehicle mass, making buoyancy 5-10x higher and consistent. Fluids in enclosed volumes use 1 mass/L which is double as usual. As a result, ship sinking behavior and submarine ballast filling should remain similar to before.

You may ask why buoyancy is set to 0.5 mass/L instead of the realistic 1 mass/L. The reason is that fluids in enclosed volumes always have double the density of seawater in the game, and I could not find a way to make them equal.

Although 0.5 mass/L represents only half of real-world water density, most vehicles are still lighter than their real-life counterparts—even with the increased component mass. Additionally, having double fluid mass in enclosed volumes is essential for ship sinking behavior in Stormworks because of thick block volumes and lack of structural integrity.

<img src="https://github.com/user-attachments/assets/013e22c4-ddc2-4ae1-be21-d7b889ee25da"/>

### Water drag

<img src="https://github.com/user-attachments/assets/165bdbeb-7c64-4eca-a638-5a8c60f3639c" align="right" width="200" />

Increased buoyancy allows water vehicles to have a shorter draft, which also reduces drag. Additionally, filling the interiors of basic blocks (except 1×1s which are already filled) with buoyancy surfaces significantly lowers drag. Water propellers are nerfed by %35 in combination with significantly increased mass of vehicles.

<img alt="HydrodynamicsComparison" src="https://github.com/user-attachments/assets/d20feb8e-43eb-4f87-a68e-f97237e5f622" />

Overall water drag is now lower, and shape becomes more important to reduce water drag. Both the front and rear shapes are important, but the **rear** shape has a greater influence. Same vehicle can achieve similar or even higher speeds with less thrust. Tests were conducted while completely submerged. Vehicle mass and water density were equal in both the stock and modded tests above.