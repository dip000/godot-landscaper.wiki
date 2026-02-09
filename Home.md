# What Is Godot Landscaper?
Godot Landscaper is a plug-and-play editor add-on for several terrain, foliage, and instancer tools based on brush strokes, non-destructive effects, and runtime performance-centric.

Some key features that you may be insterested beforehand:
`Web exports, Chunkifyers, optimized meshes, MultiMeshInstance foliage, save-load, undo-redo, level of detail, and many, many more.`

Only available for Godot 4.6


# Quick Use Guide
## 1. Download And Install This Plugin.
See how in Godot's [installing_plugins](https://docs.godotengine.org/en/stable/tutorials/plugins/editor/installing_plugins.html) page. Coming soon for the assets store, but for now, [here's the repository](https://github.com/dip000/godot-landscaper)

## 2. Add A Controller To The Scene.
A controller is an editor node that acts as a control panel for landscaping. **ControllerTerrain** for terrains, **ControllerGrass** for foliage, and **ControllerPackedScene** for custom PackedScenes.

![add_node_in_scene](https://github.com/user-attachments/assets/7d55cb84-84db-43d1-aee3-e1fb6d13bb87)

## 3. Select A Brush.
Different controllers have different brushes. Try with **ControllerTerrain**, which has *Build*, *Height*, and *Paint* brushes.

![Controllers](https://github.com/user-attachments/assets/38dc442c-f26c-447c-bac0-3d2500fe7e1d)

## 4. Start Landscaping!
Drag the brush over a surface. **ControllerTerrain** with the *Build* brush can create a terrain mesh when brushing over it.

![building_stuff](https://github.com/user-attachments/assets/32dd080a-e94e-4b68-9783-b940317e4a47)

Note that every controller comes with templates. Just brush over something in the scene to see it for yourself
