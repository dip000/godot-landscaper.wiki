# Spawn Brush 
> Instances or erases grass over any surface when you brush over it, auto-coloring the bottom with the scanned terrain color.
</br>
<p align="center">
	<img height="200px" src="https://github.com/user-attachments/assets/9f8055fa-cb6e-4821-b752-a9767b2a4d29" />
</p><br />

- **Multimesh Instance:** The MultiMeshInstance3D node reference in scene. A MultiMeshInstance3D will be auto-created if none is selected, it will also be built with BuildData if provided.<br />
- **Spawn Ratio:** The amount of grass that might hit the scanned terrain per frame<br />
- **Erase Ratio:** The chances of erasing grass per frame. Good for decreasing the density instead of hard-cutting all instances<br />
</br>

# Paint Brush
> Paints grass instances when you brush over them.
</br>
<p align="center">
	<img height="200px" src="https://github.com/user-attachments/assets/afdc4cb2-102d-442c-81a1-deba99bd554e" />
</p><br />

* **Splash Height:** The splash color gradient from the ground to the top of the grass<br />
* **Primary Color:** To paint the top of the grass. Use with left click<br />
* **Secondary Color:** To paint the top of the grass, optionally the bottom (see below). Use with right click<br />
* **Paint Bottom With Secondary** If enabled, paints th the bottom of the grass with secondary color instead of scanning the ground color automatically.
</br>

## Rambling About MultiMesh Colors, Please Skip.
Painting colors uses MultiMesh.use_colors (COLOR) and MultiMesh.use_custom (CUSTOM) to store the top and bottom colors of each grass instance, respectively.

Pros of using COLOR and CUSTOM as storage instead of a texture sampler:
- The colors will be "baked" into the instances, there is no need to sample any texture.
- No struggle to sync the bottom color texture with the terrain because it is not a spatially placed texture, no texture offset calculations. The color "sticks" to the instance.
- Since the instances are not tied to a texture, that means that they can be freely placed anywhere, regardless of instance. With textures that'd mean a potentially giant texture with empty gaps.

Cons of using COLOR and CUSTOM as storage instead of a texture sampler:
- It needs to store 2 extra vec4 per instance on the GPU memory, and that might not scale well with hundreds of thousands of instances. However, this can be mitigated by chunking the multimesh instances so the GPU loads in batches. Well is not like using textures is free either.
- As mentioned before, Compatibility needs to convert these colors from sRGB to linear. Textures can do that automatically.
<br />


# Effects
## Chunkify
Using individual MeshInstance3D nodes is almost as bad as not chunkifying a giant MultiMeshInstance3D. So this is a mandatory step for any real tool.
This effect separates the MultiMeshInstance instances in batches so the GPU has some respite. A chunk size of 32x32 is a good start.

Note: Different hardware has different amounts of memory to spare for shaders for each mesh, so smaller chunks may be needed for potato machines.
</br>

## LoD - Visibility Range
It only modifies the GeometryInstance3D.visibility_range_end and MultiMesh.visible _instances of the MultiMeshInstence3D, these properties are passed to the chunks as well.
</br>

## Texture Exporter
By default, the landscaper will use a Texture2DArray to process images, but only Godot's native importer has the ability to compress textures into CompressedTexture2DArray. To make this work, this effect saves the texture into the filesystem using a custom ConfigFile *.import file with the following parameters:
- `importer=2d_array_texture`. Saves as a CompressedTexture3DArray, the default is CompressedTexture2D, so this is a must.
- `compress/channel_pack=2`. Uses only the RB color channels for the detail mask and alpha. The actual colors are given by the grass coloring brush.
- `mipmaps/generate=true`. A must for 3D texture assets. As a side effect, the mipmaps bleed into the neighboring textures. Use a margin to mitigate this (I tried to do it by code, but it doesn't work for some reason)
- `slices/horizontal` as the number of layers (textured grass instances) used.
- `slices/vertical=1`. The result is a lineal array, not a box, for simplicity.
- `compress/mode` as `VRAM Compressed` or `Basis Universal`. According to the docs, "Size on disk is reduced, and video memory usage is also decreased considerably."
</br>

## Color Re-Escanner
Since the terrain texture will most likely be updated, the baked grass colors will no longer match. In this case, apply the Color Re-Escanner effect to update the ground colors to match the bottom texture or color.
</br>

## Level Re-Escanner
The same as the Color Re-Scanner, but with terrain height updates. Use this when the terrain height changes to level the grass to the correct positions.
</br>

## Texture Overlay
Shading with grass is a big performance eater. The recommended route to shade grass is to:
- Shade manually with darker colors at the bottom (possible by using paint_bottom_with_secondary_color=true)
- Use a texture mix over the result for dynamic shade, like clouds

This feature is not implemented, but you're free to modify the grass shader provided to add it.
</br>

## LUT Maps
Same with Texture overlays, shading is too expensive, so Look Up Table Maps exist. LUT mapping is a technique for remapping colors. A simple implementation is:
- Create a GradientTexture1D with a pretty color palette, this will be the LUT Map.
- In the shader, calculate the luminance per pixel.
- Index the map with the luminance value. This will return a different color than the original

This feature is not implemented, but you're free to modify the grass shader provided to add it.
</br>

## Impostor Swapping
For rendering millions of grass in larger maps, culling, LoD, chunks, and Mipmaps won't cut it anymore, you need to consider changing the entire MultimeshInstance for a Sprite3D over very long distances. This effect will do just that using Godot's HLOD system.

This feature is not implemented.
</br>
</br>
