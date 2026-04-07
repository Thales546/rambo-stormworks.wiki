### Buoyancy Surfaces
Basic blocks (other than 1x1s) with new buoyancy surfaces have better buoyancy and significantly less drag. This also means that if their top faces ared used in enclosed volumes, capacity of that volume is going to be shrinked.

![basicblocks](https://github.com/user-attachments/assets/2eea5048-772b-480a-b427-709573f0fc11)

### Mass
Basic blocks are the fundamental building elements for vehicles of all types and sizes. In the base game, they tend to be too light for large vehicles and too heavy for small ones. While 1 mass per cube can be a reasonable average, **this mod shifts the primary contributors of vehicle mass toward powerplants, fuel, payload**, and other equipment.

As a result, the mass of basic blocks has been reduced and standardized to 0.25 mass per voxel. For example:
- Cube, 1×1 Wedge, and 1×1 Pyramid blocks all have a mass of 0.25.
- 1×2 Wedge and 1×2 Pyramid blocks have a mass of 0.5, and so on.

This standardization prevents unoptimized building practices, such as constructing walls from multiple 1×1 wedges instead of cubes simply because they were lighter. It removes the trade-off between lighter builds and better-optimized shapes, encouraging more consistent and optimized building.

### Weight Block(s)
Weight (armor) block now has a mass of 50 mass, representing a similar relative increase to buoyancy changes and roughly corresponding to ~10 cm of steel armor in real-world terms.

<img src="https://github.com/user-attachments/assets/4b506c6d-50cc-4ca6-8f17-887b05814496" align="left" width="100" />


Also there is now a 500 mass weight block called **Static Block**. It is not a new component but reutilization of an old deprecated one. It can be useful for large ships and its default mass is 1. This is currently experimental, if it creates problems I may remove it.

### Pipes
Pipe T-Piece is made tileable.