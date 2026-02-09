# Instance Brush
> Instances or erases PackedScenes over a grid in the XZ plane when you brush over it.

<p align="center">
	<img height="200px" src="https://github.com/user-attachments/assets/43ae73b5-b0fc-45dd-af75-659c6ba0b024" />
</p>

- **spawn_ratio**. How many instances coincide to hit over the surface per editor frame.
- **align_with_normal**. Controls how strongly instances rotate to match the surface they are placed on. `0%` for standing up as the scene defaults. For "stable" scenes like houses. `100%` for fully aligned. For small props like stones.
- **holder**. Node to place the instances under.

# Effects
## Chunkify
Reorganizes the instances in node folders depending on their chunk.

## Rescan Level
Since the terrain mesh may be updated, the instances will no longer match. In this case, apply the Scene Re-Scanner effect to update the ground level to match the terrain's surface.



