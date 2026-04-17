<img src="https://github.com/user-attachments/assets/1c0da4c6-d8a5-462c-8e06-d7cc44931663" align="right" width="500" />

### Stock buoyancy
- Water is 0.1 mass/L if the vehicle is lighter than 2000 mass.
- Water is 0.05 mass/L if the vehicle is heavier than 23000 mass.
- For vehicles in between, water density scales gradually between 0.05 and 0.1 mass/L.

Fluids in enclosed volumes have double this effective density, which makes vehicles easier to sink (or able to sink in many cases).

### Buoyancy in this mod
Water density is now fixed at 0.5 mass/L, independent of vehicle mass, making buoyancy 5-10x higher and consistent. Fluids in enclosed volumes use 1 mass/L which is double as usual. As a result, ship sinking behavior and submarine ballast filling should remain similar to before.

You may ask why buoyancy is set to 0.5 mass/L instead of the realistic 1 mass/L. The reason is that fluids in enclosed volumes always have double the density of seawater in the game, and I could not find a way to make them equal.

Although 0.5 mass/L represents only half of real-world water density, most vehicles are still significantly lighter than their real-life counterparts—even with the increased component mass. Additionally, having double fluid mass in enclosed volumes is essential for ship sinking behavior in Stormworks because of thick block volumes and lack of structural integrity.

<img src="https://github.com/user-attachments/assets/013e22c4-ddc2-4ae1-be21-d7b889ee25da" width="800" />

### Water drag

<img src="https://github.com/user-attachments/assets/165bdbeb-7c64-4eca-a638-5a8c60f3639c" align="right" width="300" />

Water drag is currently same as before. However increased buoyancy allows water vehicles to have a shorter draft, which reduces drag. Additionally, filling the interiors of basic blocks (except 1×1s which are already filled) with buoyancy surfaces significantly lowers drag. Water propellers are nerfed by %35 in combination with significantly increased mass of vehicles.

### Air drag with pressure/suction

Air drag that is affecting buoyancy surfaces is increased. This means vehicle shape is far more important for keeping air drag low. Sealed interiors benefit from this change.

This is the result of hundreds of test flights with various aerodynamic constants and aircrafts. The aircraft below can be downloaded from Steam workshop.

As you can see in the below image, with stock settings, speed is mostly same with all ten configurations. With the modded settings, aerodynamic nose cone makes big difference as well as landing gear position. The pointier nose however is slightly slower than the pointy nose. Even though it is made of 1x4 blocks, the actual buoyancy surfaces of 1x4 blocks are still made of 1x1 surfaces. Also considering bigger overall size, its slower speed can be understantable.
![alt](https://github.com/user-attachments/assets/cafe4974-2aa6-41ef-b34a-409f27483808)

### Air drag with high speed threshold
In stock settings, there is also another aerodynamic drag constant which activates at 50m/s and adds additive drag. This threshold in this mod has been increased to 150 m/s and its effect has been reduced by 50%. Its role is now to prevent jet aircraft from reaching too high speeds. Since propeller efficiency can be reduced but jet engine thrust cannot be nerfed (as far as I know), this approach is used instead. If you know a way to nerf it let me know.

### Gliding
In real world glide ratio of Cessna 172 is 9:1. This means that it can fly 9 meters while losing 1 meter of altitude without engine power. In Stormworks glide ratio of a 3:1 is good ratio if the aircraft is made with sealed interior and has sufficient wing components and without too many xml-edited blocks or sub-bodies. This mod is not able to improve gliding in any significant margin. But still there is a slight improvement over stock glide performance.