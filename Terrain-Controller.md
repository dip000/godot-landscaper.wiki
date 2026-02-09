# Build Brush
> Creates or erases mesh over a grid in the XZ axis when you brush over it.
</br>
<p align="center">
	<img height="200px" src="https://github.com/user-attachments/assets/c4ac97d5-9045-402c-a303-3087c08bb6c7" />
</p><br />

- **sew_seams_on_build**. Joins hard edges with the closest cells.
- **terrain**. The MeshInstance3D terrain node reference.
</br>

# Height Brush
> Heightens or lowers mesh over a grid in the XZ axis when you brush over it.
</br>
<p align="center">
	<img height="200px" src="https://github.com/user-attachments/assets/b08d2eb7-654c-430f-9adb-f12116012508" />
</p><br />

- **strenght**. Controls how much the terrain is raised or lowered per stroke. Higher values produce steeper hills and deeper depressions. Lower values allow for subtle shaping and fine adjustments.
- **ease_curve**. Controls how the brush strength fades from the center toward the edges. Lower values create a softer, wider influence. Higher values concentrate the effect near the center for sharper shapes.
- **level**. Flattens the affected terrain towards the minimum height if using the primary key. Flattens to the max height if using secondary.
</br>

# Color Brush
> Colors the terrain texture when you brush over it.
</br>
<p align="center">
	<img height="200px" src="https://github.com/user-attachments/assets/62c2947a-5a67-4648-bea6-efd34f1287ba" />
</p><br />

. **primary_color**. Terrain color with the left mouse button. Use transparency for smooth blending.
. **secondary_color**. Terrain color with the right mouse button. Use transparency for smooth blending.
- **brush_shape**. The splat texture to brush with. Use alpha gradients for a smooth falloff.
</br>

# Mesh LoD
Uses ImporterMesh to create mesh LoD.

This is a feature that runs by default in the builder itself. This means that it does not require an effect to be applied.
</br>

# Vertex Indexing
Sometimes called vertex welding. Uses Mesh.ARRAY_INDEX capabilities to share vertex data. For example, if a square is made out of two triangles, that's 6 vertices, and two squares are 12, but by indexing the shared vertices, you're saving all of the extra vertex data. This scales incredibly well for thousands upon thousands of vertices.

This is a feature that runs by default in the builder itself. This means that it does not require an effect to be applied.
</br>

# Effects
## Chunkify
A straightforward split, UV maps are renormalized to cover the entire mesh bounds, and each chunk gets to keep its part of the texture. This means that the texture is not split, and the material uses the same texture for every chunk.
</br>

## Visibility Range LoD
Modifies the GeometryInstance3D.visibility_range_end of the terrain MeshInstance3D. This property is passed to the chunks as well.
</br>

## Texture Exporter
Different from the grass texture, which is very restrictive, this texture exporter has unnecessarily many options to format the output terrain texture.
</br>

## Round Corners
My personal favorite, it just changes the square shape for a triangle if there are no cell neighbors. Looks better and saves a few vertices.
</br>

## Heightmap Collider
Changes the original Collision Trimesh Shape, which may be very costly, to a lightweight HeightmapCollisionShape. Holes and gaps in the terrain will be covered since the heightmap is a continuous plane.
</br>
