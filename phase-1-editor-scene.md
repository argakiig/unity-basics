# Phase 1 — The Editor & Your First Scene

**Duration:** 3–5 hours  
**Goal:** Navigate the Editor confidently and build a complete scene from imported Blender assets.

---

## 1.1 Why This Phase Matters

In Blender, you spend time modeling, UV unwrapping, and texturing. In Unity, you do the same thing with your Blender assets — but then you arrange them into a world the player can explore. This phase bridges that gap. You'll learn how to get art from Blender into Unity, light it, and compose a scene.

---

## 1.2 Importing Blender Models

### Exporting from Blender

1. Open your Blender project.
2. Select the object(s) you want to export.
3. Go to **File → Export → FBX (.fbx)**.
4. In the export settings:

   | Setting | Value |
   |---------|-------|
   | Apply Scalings | FBX All |
   | Forward | -F Forward |
   | Up | Y Up |
   | Include → Armatures | Unchecked (unless exporting animated characters) |
   | Include → Animations | Unchecked for now |
   | Include → Shapes | Unchecked for now |
   | Apply Unit | Checked |
   | Selection Only | Checked |

5. Save the `.fbx` file.

> **Note:** FBX is Unity's preferred format for 3D models. It preserves geometry, materials, and (optionally) animation data.

### Importing into Unity

1. In Unity, go to your `Assets/Models/` folder (or create it: right-click in Project window → Create → Folder → name it "Models").
2. **Drag and drop** your `.fbx` file from your file explorer into the `Models` folder in Unity's Project window.
3. Unit conversion is automatic (1 Blender unit = 1 Unity meter). If your model looks huge or tiny, check the scale in Blender before exporting.

### Configuring Import Settings

After importing, select the FBX file in the Project window and check the Inspector:

| Setting | Recommended |
|---------|-------------|
| Rigid Body | Unchecked (most objects don't need physics by default) |
| Animate | Unchecked (unless the model has animation) |
| Import BlendShapes | Optional (useful for facial morph targets) |
| Import Cameras | No |
| Import Lights | No |

---

## 1.3 Materials & Shaders

### Creating a Material

1. Right-click in the Project window → **Create → Material**.
2. Name it (e.g., "FloorMat").
3. Select the material and in the Inspector:
   - **Albedo:** Click the color circle to choose a color.
   - **Metallic:** 0 = non-metallic, 1 = metallic.
   - **Smoothness:** 0 = rough, 1 = shiny.
4. Drag the material onto a GameObject in the scene to apply it.

### Understanding Shaders

A **shader** is a program that determines how a surface looks. Unity's **URP (Universal Render Pipeline)** comes with built-in shaders. The standard URP Shader handles:
- **Albedo:** Base color
- **Metallic:** How metal-like the surface is
- **Smoothness:** How reflective the surface is
- **Normal Map:** Bumps and dents without extra geometry

> **For beginners:** You don't need to write shaders. Use Unity's built-in URP Shader and tweak the properties in the Inspector.

---

## 1.4 Lighting

Lighting in Unity determines how your scene looks and feels. Here are the three main light types:

### Directional Light (The Sun)

A directional light simulates a distant light source (like the Sun). It affects everything in the scene equally.

1. Right-click in the Hierarchy → **Light → Directional Light**.
2. In the Inspector:
   - **Intensity:** Controls brightness (default is 1.0; increase for brighter scenes).
   - **Color:** Set the light's color (warm yellow for sunlight, cool blue for moonlight).
   - **Shadow Type:** Hard shadows (sharp edges) or Soft shadows (blurred edges, more realistic but more expensive).

> **Tip:** By default, Unity creates a Directional Light when you create a new scene. You can rotate it to change the direction of sunlight.

### Point Light (A Light Bulb)

A point light emits light in all directions from a single point.

1. Right-click in the Hierarchy → **Light → Point Light**.
2. Adjust the **Range** property to control how far the light reaches.
3. Use for: indoor scenes, lamps, glowing objects.

### Spot Light (A Flashlight or Stage Light)

A spot light emits light in a cone shape.

1. Right-click in the Hierarchy → **Light → Spot Light**.
2. Adjust the **Spot Angle** to change the cone width.
3. Adjust the **Inner Angle** to create a softer edge.
4. Use for: flashlights, stage lighting, headlights.

### Lighting Settings

To configure lighting globally:

1. Go to **Window → Rendering → Lighting → Environment** tab.
2. **Skybox Material:** Choose or create a skybox (the background of your scene).
3. **Ambient Color:** The color of light that fills the scene from all directions (like light bouncing off walls).

---

## 1.5 Cameras

### The Main Camera

Every scene starts with a Main Camera. This is what the player sees.

1. Select the **Main Camera** in the Hierarchy.
2. In the Inspector, you can adjust:
   - **Field of View (FOV):** How wide the camera's view is. Lower = zoomed in (good for first-person). Higher = wider view (good for third-person or landscapes).
   - **Clear Flags:** How the camera renders the background (Skybox, Solid Color, Depth Only).
   - **Projection:** Perspective (3D, objects get smaller with distance) or Orthographic (2D, objects stay the same size).

### Positioning the Camera

1. Select the Main Camera.
2. Use the Move tool (W) to position it.
3. Use the Orbit tool (Q) to look at your scene from different angles.
4. Press **F** on a GameObject to frame it in the camera.

### Multiple Cameras

You can have multiple cameras for different effects:
- A camera for the main game view.
- A camera for the minimap.
- A camera for a cutscene.

> **For this course:** One camera is enough. You'll learn about multiple cameras if you explore advanced topics later.

---

## 1.6 Prefabs — Reusable Objects

A **Prefab** is a saved GameObject template. You can create one from a scene object, then instantiate (clone) it as many times as you want. When you edit the Prefab, every instance updates.

### Creating a Prefab

1. In the Hierarchy, select a GameObject (e.g., a tree, a lamp, a crate).
2. **Drag and drop** the GameObject from the Hierarchy into a folder in the Project window (e.g., `Assets/Prefabs/`).
3. A blue icon appears in the Hierarchy, indicating the object is now a Prefab instance.

### Editing a Prefab

1. In the Project window, double-click the Prefab.
2. The scene view now shows only the Prefab (in "Prefab Mode").
3. Make changes (change the color, add components, resize).
4. All instances of this Prefab in every scene update automatically.
5. Click **Apply** in the top of the Inspector to save changes. Click **Revert** to discard them.

### Instantiating Prefabs at Runtime

You can also create Prefabs from code — for example, spawning enemies or bullets:

```csharp
using UnityEngine;

public class Spawner : MonoBehaviour
{
    [SerializeField] private GameObject cratePrefab; // Drag your crate Prefab here

    void Start()
    {
        // Create a new instance of the crate at position (5, 1, 0).
        GameObject newCrate = Instantiate(cratePrefab, new Vector3(5, 1, 0), Quaternion.identity);

        // You can also access the new instance's components:
        newCrate.name = "Crate_1";
    }
}
```

> **Note:** `Quaternion.identity` means "no rotation." It's the identity rotation — the object spawns facing the default direction.

---

## 1.7 Scene Organization

Good organization is critical when your scene grows. Here's how to keep things clean:

### Naming Conventions

| Object | Naming |
|--------|--------|
| Player | `Player` or `PlayerController` |
| Main Camera | `Main Camera` (default) |
| Light | `SunLight`, `Lamp_1` |
| Ground | `Ground` or `Terrain` |
| Collectibles | `Crate_1`, `Crate_2`, etc. (or a group named `Crates`) |
| Walls | `Wall_North`, `Wall_South`, etc. |
| UI | `Canvas`, `HUD`, `MainMenu` |

### Grouping in the Hierarchy

Create empty GameObjects to group related objects:

1. Right-click in the Hierarchy → **Create Empty**.
2. Name it (e.g., "Lighting", "Environment", "Collectibles").
3. Drag objects into the group (make them children of the empty GameObject).
4. You can collapse groups by clicking the arrow next to the name.

### Color-Coding in the Hierarchy

You can color-tag GameObjects for quick visual identification:

1. Right-click a GameObject's name in the Hierarchy.
2. Select **Tag** → create or assign a tag (e.g., "Collectible", "Enemy", "Trigger").
3. Use the **Layer** system (Edit → Project Settings → Tags and Layers) to organize objects by type.

---

## 1.8 Post-Processing — Making It Look Good

Post-processing effects are applied after the scene renders, adding polish like bloom, color grading, and depth of field.

### Setting Up Post-Processing

1. Go to **Window → Package Manager**.
2. Search for "Post-Processing" and click **Install**.
3. In your scene, select the **Main Camera**.
4. Click **Add Component** → search for **Volume** → add it.
5. In the Volume component's Inspector:
   - Set **Profile** to a new or existing post-processing profile.
   - Create a new profile by clicking the **+** next to Profile.

### Common Post-Processing Effects

| Effect | What it does | When to use |
|--------|-------------|-------------|
| **Bloom** | Makes bright areas glow | Night scenes, glowing objects |
| **Color Grading** | Adjusts colors (saturation, contrast, temperature) | Mood setting, cinematic feel |
| **Ambient Occlusion** | Adds shadows in corners and crevices | Depth and realism |
| **Depth of Field** | Blurs distant or nearby objects | Cinematic focus |
| **Vignette** | Darkens the edges of the screen | Dramatic effect |

> **For beginners:** Start with subtle effects. Heavy bloom or color grading can make a scene look muddy quickly.

---

## 1.9 Mini-Project: Build a Small Scene

This is a guided exercise. Don't skip it — it's where everything comes together.

### Scene: A Small Courtyard

**Requirements:**
- Ground (a plane or terrain)
- At least 3 imported Blender models (e.g., a bench, a tree, a fountain)
- At least 2 materials you created
- At least 1 directional light and 1 point light
- At least 1 Prefab (created from one of the imported objects)
- A camera positioned to frame the scene nicely

### Step-by-Step

1. **Set up the ground:**
   - Create a plane (GameObject → 3D Object → Plane).
   - Scale it to 10 × 1 × 10.
   - Create a material (gray stone or green grass) and apply it.

2. **Import your models:**
   - Drag 3+ FBX files from your file explorer into the `Assets/Models/` folder.
   - Place them in the scene using the Move tool.

3. **Light the scene:**
   - Adjust the Directional Light to a warm angle (rotate it so shadows fall nicely).
   - Add a Point Light near the fountain (or another focal point) with a warm color.

4. **Create a Prefab:**
   - Pick one of your imported objects (e.g., a tree).
   - Drag it into `Assets/Prefabs/` to create a Prefab.
   - Instantiate 2–3 copies of the Prefab in the scene.

5. **Position the camera:**
   - Move the Main Camera to a good vantage point.
   - Adjust the FOV to frame the scene well.

6. **Apply post-processing (optional):**
   - Add a Volume with Bloom or Color Grading.

7. **Press Play and walk around:**
   - Use the Game view to see the scene from the camera's perspective.
   - Adjust until it looks good.

8. **Save your scene:**
   - Press Ctrl+S / Cmd+S.
   - Save as `Courtyard` in `Assets/Scenes/`.

> **This is your first complete scene.** Take a screenshot of it — you'll use it as a reference later when building your capstone game.

---

## 1.10 Common Beginner Mistakes

1. **Forgetting to add colliders to imported models.** Imported models do not have colliders by default. If you want physics interactions, add a Collider manually or check "Generate Colliders" in the import settings.
2. **Importing models at the wrong scale.** If a model looks enormous, check its scale in Blender. A common fix is to set the FBX import scale to 0.01 (if the model is in centimeters).
3. **Not assigning materials to imported models.** Imported FBX files often come without materials. Create materials and assign them manually.
4. **Using too many real-time lights.** Real-time lights are expensive. Use baked lighting (see below) for static scenes.
5. **Not using Prefabs for repeated objects.** If you have 5 identical trees, create a Prefab and instantiate it 5 times — this is easier to manage than 5 separate objects.

### Baked Lighting (Bonus)

For static scenes, you can **bake** lighting — calculate all the light and shadow information once, then store it in lightmaps. This is much faster than real-time lighting but doesn't support moving light sources.

1. Go to **Window → Rendering → Lighting → Lighting** tab.
2. Check **Generate Lighting**.
3. Unity will calculate the lightmaps (this can take a few seconds to minutes depending on complexity).

---

## 1.11 Phase 1 Checklist

- [ ] You exported a model from Blender and imported it into Unity
- [ ] You created a Material and assigned it to an object
- [ ] You added and configured a Directional Light
- [ ] You baked the lighting in the Lighting window
- [ ] You positioned the Main Camera to frame your scene
- [ ] You created a Prefab from a scene object
- [ ] You edited the Prefab and saw changes propagate to all instances
- [ ] You built a small scene with imported models, lighting, and materials
- [ ] You organized the Hierarchy with groups and clear naming
- [ ] You pressed Play and saw your scene rendered

---

## What's Next: Phase 2

Now that you can build static scenes, you'll learn to make things *move*, *react*, and *respond*. In Phase 2, you'll write your first C# scripts — with full line-by-line explanations — to make objects rotate, change color, respond to input, and communicate with each other.

You'll go from "I built an environment" to "I built a world that responds to the player."
