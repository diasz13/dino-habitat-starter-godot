================================================================================
  PREHISTORIC HABITAT STARTER — 5 FREE CC0 LOW-POLY PROPS
  Publisher: diasz13 (https://diasz13.itch.io)
  License: CC0 1.0 Universal (Public Domain — Free for Commercial & Personal Use)
================================================================================

WHAT IS INCLUDED (5 FREE CC0 PROPS)
-----------------------------------
1. SK_Dino_Nest_Ground        (Rigged/Anim: AN_Idle, AN_Hatch_Shake | 0.70m Egg Cradle)
2. SK_Giant_Tree_Fern         (Rigged/Anim: AN_Sway_Loop            | 2.80m Tall)
3. SM_Fence_Wood_Straight_2m  (Static Modular 2.00m Snap Fence      | UV1 Lightmap)
4. SM_Fence_Wood_Corner_Post  (Static 0.28x0.28x1.55m Snap Post     | UV1 Lightmap)
5. SM_Meat_Haunch_Raw         (Static Carnivore Meat Pickup         | UV1 Lightmap)
+ Textures/T_World_Natural.png (256x256 8x4 Color Palette Atlas)

WANT ALL 55 PROPS + 8 ANIMATED HEROES + 5 BIOME SKINS?
Check out the Full Pack ("Prehistoric World: 55 Dino Habitat & Survival Props")
and the Complete Dino World Bundle (Pack 1 + Pack 2 = 111 Prehistoric Assets)
at https://diasz13.itch.io !

FOLDER STRUCTURE
----------------
- GLB/              Clean VISUAL meshes + embedded NLA clips (Godot 4, WebGL, Three.js)
- FBX/              Clean VISUAL meshes + baked NLA clips (Unity — zero UCX clutter!)
- FBX_Unreal_UCX/   5 starter meshes paired with convex UCX_* hulls (see UE5 notes below)
- OBJ/              Rest-pose static meshes + sanitized relative ../Textures/ .mtl
- BLEND/            Self-contained Blender 5.3 files (includes COL_Collision collection)
- Textures/         256x256 8x4 Color Palette Atlas PNG(s)
- props_metadata.json  Bounds, snap grid, polycount, materials, colliders & clip table

SCALE, AXES & MODULAR SNAP STANDARD (1:1 SYNC WITH PACK 1)
----------------------------------------------------------
- Units: 1 unit = 1 meter | Forward: -Y (Blender) | Up: +Z
- Standard Props Pivot: (0, 0, 0) at center-bottom ground contact (min_z = 0.000)
- 4x4m Ground Tiles (SM_Tile_*): Walkable top at Z = 0.000, solid skirt to Z = -0.250
  (SM_Tile_Water_Shallow_4m recesses water plane to Z = -0.020 inside Z = 0.000 rim)
- Waterline Buoy (SM_Buoy_Marine_Feeder): Pivot Z = 0.000 locked at waterline [-0.85, +1.25]
- Modular Snap Grid:
  * 2.0m Wood Kit: SM_Fence_Wood_Straight_2m & SK_Gate_Wood_2m span exact X in [-1, +1];
    place SM_Fence_Wood_Corner_Post at 2.0m junctions for zero Z-fighting.
  * 4.0m Electric & Cliff Kits: SM_Fence_Electric_4m, SK_Gate_Electric_4m,
    SM_Dino_Gate_Archway_4m, SM_Cliff_Rock_Wall_4m & SM_Cliff_Corner_Rock_4m snap on 4.0m grid.

ENGINE IMPORT TIPS (ZERO-WARNING SETUP)
---------------------------------------
1. Texture Filtering (IMPORTANT for Crisp Palette Swatches):
   - Unity:  Set Texture Filter Mode = Point (no filter), Compression = None (or High Quality),
             and optionally disable Generate Mip Maps. (All UV0 faces include an 8px safe border.)
   - Godot:  Use Nearest texture filter on StandardMaterial3D (Sampling -> Nearest).
   - UE5:    Texture Group = World, Filter = Nearest (optional — 8px margin prevents BC1 bleed).
2. Glass Dome (Full Pack — SK_Incubator_Pod / M_World_Glass):
   - Unity:  Select M_World_Glass -> Rendering Mode = Transparent (URP: Surface Type = Transparent).
   - Godot:  Select M_World_Glass -> Transparency = Alpha (Alpha ~0.28).
   - UE5:    Set Blend Mode = Translucent, Opacity = 0.28.
3. Emissive Props (Full Pack — M_World_Emissive on 12 Tech/Hazard/Amber Props):
   - Uses the EXACT same T_World_<Skin>.png plugged into Base Color & Emission Color.
     Swapping to Volcanic or Albino automatically shifts beacons, amber & magma colors!
4. Collision Setup:
   - Unreal Engine 5:
     * Static SM_* Props (3 starter files): Import from FBX_Unreal_UCX/ with
       "Auto Generate Collision" UNCHECKED so UE5 automatically binds our convex
       UCX_* hulls as Static Mesh simple collision.
     * Rigged SK_* Skeletal Meshes (2 starter files: SK_Dino_Nest_Ground and
       SK_Giant_Tree_Fern): UE5 Skeletal Mesh import uses Physics Assets rather than
       auto-converting UCX_* meshes, so the bone-parented UCX_* meshes serve as
       static-mode colliders or exact bounds reference for UE5 Physics Assets.
     * Note on the Full 55-Prop Pack: FBX_Unreal_UCX/ contains 52 files because
       SM_Horsetail_Reed_Cluster, SM_Prehistoric_Ground_Fern, and SK_Giant_Kelp_Cluster
       are intentionally walk-through/swim-through foliage with zero blocking collider
       (import them from FBX/ or GLB/), while the 7 rigged SK_* files follow this
       same Physics Asset / Blueprint door collider workflow.
   - Godot 4: Import visual GLB/ files cleanly, or open BLEND/ and rename COL_Collision
     meshes with the "-colonly" suffix for automatic StaticBody3D collision generation.
   - Unity: Import visual FBX/ files (static SM_* have zero Animator bloat!) and add
     BoxColliders or MeshColliders cleanly without grey collider box clutter.

SUPPORT & CONTACT
-----------------
Storefront: https://diasz13.itch.io
100% Original Hand-Coded Low-Poly Assets (Zero AI-Generated Meshes or Textures).
