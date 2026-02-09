# Save and Load
The save and load system is straightforward:
1. Place a BuildData resource under **"GLController > Source"**. A BuildData resource can be obtained from:
   - Previously saved from your filesystem
   - Created with Godot's context menu **"New GLBuildDataGrass"**, for example. And filled with your own resources.
   - Auto-created when used without configuring anything. GrassController will load templates, and TerrainController will load all default resources needed
2. Optionally, select your target node. GrassController as MultiMeshInstance3D and TerrainController has MeshInstance3D. If no node was selected, it will create one under the controller.
3. Press **Build From Source**. This will use the source build data to construct the target controller.

![save_demo](https://github.com/user-attachments/assets/310641ae-c740-4687-87f1-e20d23e3a048)

# Effects Stack
1. Select a controller like GLTerrainController.
2. Having built a terrain mesh, go to the effects stack under **"GLController > Effects"**
3. Add an effect from Godot's context menu **"New GLRoundCorners"**, for example.
4. Press "**Apply All Effects**". And watch how it cuts the outer sharp corners
5. Remember to clear effects before continuing to edit your terrain, or the results might not be as expected.
6. You can stack all effects you want for that controller, or even make your own
</br>

![apply_effects](https://github.com/user-attachments/assets/c97f2642-16c5-43c5-b85b-100c3f511b4b)

# Unlimited Instances
You can add any number of controllers to the scene, as simple as that. 
</br>

# Rendering Targets
The reason I'm even making this is that I needed tools with full compatibility, so here we are. Some random notes about compatibility:
- In Compatibility mode, the grass shader needs to convert sRGB to linear manually since the colors are sourced from CUSTOM and COLOR variables, and they do not get converted as they were samplers.
- Web exports do not allow indexing arrays of textures, nor do they allow the shader change the preallocated array size. So anyway, Texture2DArray is more flexible.
</br>

# Surface Scanner
The Scanner adds functionality to the native physics raycaster. Using PhysicsDirectSpaceState3D.intersect_ray(), you get pretty useful data from the intersection, most often than not hoever, this is not enough. The scanner can also..
- Scan Mesh Instance. Finds the mehs instance the CollisionObject3D belongs to.
- Scan Color Sources. Finds materials, textures, and colors and wraps them in a MeshDataTool.
- Create Surfaces. Instantiates new colliders over the physics body that match their material shapes. One collider for each material detected.
- Scan Color. From the collider face and shape index hit, and using the found color sources, matches the exact pixel texture hit.
</br>

### Scanner Caveats
- There's a limit of one mesh per PhysicsBody3D configured in Ground Coloring > Scan Meshes. Though the scanner does find any materials, textures, or colors.
- Scanning for shader shenanigans like detail textures, UV transforms, etc, is not a viable thing to simulate to paint the bottom of the grass instances. Best I can do is find the main texture with Ground Coloring > Scan Color Sources, or manual paint with "paint_with_sencondary_color."
</br>

# Undo-Redo
Not implemented yet because I've had problems with clearing the history correctly, throwing errors, and blocking the entire scene from being edited. The way to implement this is easy enough since the command pattern is already there.
</br>
</br>
