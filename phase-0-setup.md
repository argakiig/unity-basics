# Phase 0 — Setup & Orientation

**Duration:** 1–2 hours  
**Goal:** Launch Unity, create your first project, and see something on screen.

---

## 0.1 What You're About to Learn

Unity is a **game engine**. It takes your art (3D models, textures, sounds) and lets you arrange them into an interactive experience. Think of it like Blender, but instead of rendering a video, you're building something the player can *play*.

### Key Philosophy Shifts from Blender

| Blender | Unity |
|---------|-------|
| You tell objects what they look like | You tell GameObjects what they **do** |
| A .blend file holds everything | A Unity *Project* holds folders; a *Scene* holds the current level |
| Press F12 to render | Press ▶ Play to simulate |
| Objects are either in edit or object mode | Everything is always "active" — scripts run every frame |
| A scene file is one big file | Each level is a separate `.unity` file that you load dynamically |

### Core Concepts You'll Encounter Repeatedly

- **GameObject:** The fundamental unit in Unity. A container that can hold any number of *components* (think of components as skills or attributes).
- **Component:** A piece of functionality attached to a GameObject (e.g., Transform, MeshRenderer, Rigidbody, a custom script).
- **Scene:** A level or screen. The game is made of multiple scenes you load and unload.
- **Asset:** Any file you import or create — models, textures, scripts, prefabs, animations.
- **Prefab:** A reusable template of a GameObject with all its components, saved as a file. Change the prefab and every instance updates.

---

## 0.2 System Requirements

Unity runs on Windows, macOS, and Linux. Here's what you need:

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | Windows 10, macOS 10.15, or Ubuntu 20.04 | Windows 11, macOS 13+, or Ubuntu 22.04+ |
| **RAM** | 8 GB | 16 GB or more |
| **Disk Space** | 20 GB free | 40 GB+ SSD |
| **GPU** | DirectX 11-compatible | DirectX 12 / Metal-compatible, 4 GB+ VRAM |
| **Internet** | For Unity Hub download | For asset downloads and updates |

---

## 0.3 Installing Unity Hub

**Unity Hub** is the launcher that manages Unity installations and projects.

### Windows

1. Download Unity Hub from: https://unity.com/download
2. Run the installer (`UnityHubSetup.exe`).
3. Follow the installation prompts.
4. Launch Unity Hub.

### macOS

1. Download Unity Hub from: https://unity.com/download
2. Open the `.dmg` file and drag Unity Hub to your Applications folder.
3. Launch Unity Hub.

### Linux

1. Download the `.deb` or `.rpm` package from https://unity.com/download.
2. Install using your package manager:
   - Debian/Ubuntu: `sudo dpkg -i unityhub_*.deb`
   - Fedora/RHEL: `sudo rpm -i unityhub_*.rpm`
3. Launch Unity Hub from your application menu.

### First Launch

1. Sign in with your Unity account (create one for free at https://account.unity.com if needed).
2. Accept the terms of service.
3. You're ready to install an editor.

---

## 0.4 Installing an Editor

Unity Hub manages multiple versions of the editor. We recommend installing an **LTS (Long Term Support)** version — these are the most stable and widely used.

### Installing Unity 2022.3 LTS or 2023.3 LTS

1. In Unity Hub, go to the **Installs** tab.
2. Click **Install Editor**.
3. Select **2022.3 LTS** or **2023.3 LTS** (the latest LTS version available).
4. Click **Install**.

### Selecting Modules

During installation, you'll be asked to select modules. Check the following:

| Module | Why You Need It |
|--------|----------------|
| **Windows Build Support (Build Pipeline)** | To build Windows standalone games |
| **macOS Build Support (Build Pipeline)** | To build macOS games (optional if only targeting Windows) |
| **Linux Build Support (Build Pipeline)** | To build Linux games (optional) |
| **WebGL Build Support** | To build browser-based games |
| **Visual Studio / VS Code Editor Support** | To write C# scripts with proper code highlighting and IntelliSense |

> **Note:** If you're on macOS, you'll also need **macOS Build Support** to build for Apple devices. If you're on Linux, you'll need **Linux Build Support**.

### How Long Does Installation Take?

The Unity Editor itself is ~2–4 GB. With all modules, the total download is ~6–10 GB. Depending on your internet speed, this can take 10–30 minutes.

---

## 0.5 Setting Up a Code Editor

Unity needs a code editor to write C# scripts. Here are the two most common options:

### Option A: Visual Studio (Windows/macOS) — Recommended for Beginners

1. During Unity Hub installation, check **Visual Studio Community** (free edition) if prompted.
2. If you didn't install it with Unity Hub:
   - Download Visual Studio Community from: https://visualstudio.microsoft.com/vs/community/
   - During installation, check the **.NET desktop development** workload.
3. In Unity Hub, go to **Preferences** (Windows) or **Unity Hub → Settings** (macOS).
4. Under **External Tools**, set **External Script Editor** to **Visual Studio**.

### Option B: VS Code + C# Dev Kit (Cross-Platform)

1. Download VS Code from: https://code.visualstudio.com
2. Open VS Code → Extensions (Ctrl+Shift+X or Cmd+Shift+X).
3. Search for **C# Dev Kit** and install it.
4. In Unity Hub → Preferences → External Tools, set **External Script Editor** to **Visual Studio Code**.

### Option C: Rider (JetBrains) — For Experienced Developers

1. Download Rider from: https://www.jetbrains.com/rider/
2. In Unity Hub → Preferences → External Tools, set **External Script Editor** to **Rider**.
3. Rider may prompt you to install additional tools — follow the prompts.

### Verifying Your Code Editor

1. Create a new C# script (right-click in the Project window → Create → C# Script).
2. Double-click the script.
3. It should open in your chosen code editor.
4. If it opens in the wrong program, go back to Preferences and check the External Script Editor setting.

---

## 0.6 Creating Your First Project

1. Open Unity Hub.
2. Click **New Project**.
3. Select the **3D URP** template (Universal Render Pipeline — optimized for performance across devices).
4. Name the project: `UnityFundamentals`.
5. Choose a location (e.g., `~/Projects/UnityFundamentals` or `C:\Projects\UnityFundamentals`).
6. Click **Create Project**.

### What Is URP?

The **Universal Render Pipeline (URP)** is Unity's rendering system. It's optimized for performance while still looking good. It's the recommended render pipeline for most projects, especially beginners.

---

## 0.7 First Look at the Editor

When the project opens, you'll see several windows. Let's explore them:

### The Five Main Windows

| Window | What It Does | Default Position | Menu Path to Open |
|--------|-------------|-----------------|-------------------|
| **Scene View** | Where you build and arrange your level. This is your "god view" of the game world. | Left | Window → 3D → Scene |
| **Game View** | What the player sees — the rendered output of the Main Camera. | Top-left (becomes visible when you press Play) | Window → General → Game |
| **Hierarchy** | Lists all GameObjects in the current scene, in order. Think of it as your level's cast list. | Top-right | Window → General → Hierarchy |
| **Inspector** | Shows the properties of the selected GameObject. This is where you change everything — position, materials, scripts, etc. | Right | Window → General → Inspector |
| **Project** | Your project's folder structure. Contains all your assets (models, scripts, materials, prefabs). | Bottom-left | Window → General → Project |
| **Console** | Shows warnings and errors. **Always check here if something isn't working.** | Bottom-right | Window → General → Console |
| **Animator** | For managing animation state machines. | — | Window → Animation → Animator |

> **If a window is missing:** Go to the **Window** menu at the top and select the window name to open it. Windows can be moved and docked anywhere in the editor.

### Navigation Controls

| Key | Action |
|-----|--------|
| **Q** | Orbit tool (click and drag to rotate the camera around the pivot) |
| **W** | Move tool (click and drag to move the selected object) |
| **E** | Rotate tool (click and drag to rotate the selected object) |
| **R** | Scale tool (click and drag to resize the selected object) |
| **F** | Frame (zoom the camera to fit the selected object in view) |
| **Alt + Left Click + Drag** | Orbit the scene camera (even without Q tool selected) |
| **Alt + Middle Click + Drag** | Pan the scene camera |
| **Scroll Wheel** | Zoom in / out |
| **Home** | Reset scene camera to its original position |
| **Shift + Home** | Reset scene camera and zoom to fit all objects |

### Play Mode vs Edit Mode

- **Edit Mode** (default): You can change the scene — move objects, add components, edit scripts. This is how you build the game.
- **Play Mode** (press ▶ at the top of the editor): The game runs as the player experiences it. You can move, jump, click — but you can't edit the scene while it's running.

> **What happens when you press Play?** Unity pauses the editor, runs your scripts in real-time, and simulates the game world. The Game View becomes active. To stop, press ▶ again (or press Esc).

---

## 0.8 Your First Scene: The "Hello World" of Unity

Let's do the Unity equivalent of "Hello World" — make something rotate.

### Step 1: Create a Cube

1. In the **Hierarchy** window, right-click → **3D Object → Cube**.
2. A cube appears in the center of the Scene view.

### Step 2: Add a Script

1. In the **Project** window, go to `Assets/Scripts/` (create the folder: right-click → Create → Folder → name it "Scripts").
2. Right-click in the Scripts folder → **Create → C# Script**.
3. Name it `Spin`.
4. **Double-click** the `Spin` script to open it in your code editor.

### Step 3: Write the Code

Replace the entire file with this:

```csharp
using UnityEngine;

public class Spin : MonoBehaviour
{
    // How many degrees per second the object rotates.
    // 'public' means this appears in the Inspector for editing.
    public float speed = 90f;

    // Update is called once per frame by Unity.
    void Update()
    {
        // Rotate the object around the Y axis (vertical).
        // Time.deltaTime makes rotation smooth regardless of frame rate.
        transform.Rotate(0, speed * Time.deltaTime, 0);
    }
}
```

5. Save the file (Ctrl+S / Cmd+S).

### Step 4: Attach the Script

1. Go back to Unity.
2. **Drag and drop** the `Spin` script onto the cube in the Hierarchy (or in the Scene view).
3. The script appears in the Inspector as a component.
4. You can adjust the **Speed** value in the Inspector (try 180f for a faster spin).

### Step 5: Press Play

1. Click the ▶ **Play** button at the top of the editor.
2. The cube starts rotating in the Scene view and Game view.
3. Click ▶ again to stop.

### What Just Happened?

- `Update()` was called ~60 times per second (once per frame).
- Each frame, the cube rotated by `speed * Time.deltaTime` degrees.
- `Time.deltaTime` is the time since the last frame — this ensures the rotation speed is the same regardless of frame rate.

---

## 0.9 Saving Your Work

Unity does **not** auto-save scenes. You must save manually:

| Action | Windows | macOS |
|--------|---------|-------|
| Save current scene | Ctrl+S | Cmd+S |
| Save all scenes | Ctrl+Alt+S | Cmd+Option+S |
| Save project | N/A (assets are saved automatically) | N/A |

> **Tip:** Save your scene frequently. Unity will prompt you to save the scene when you press Play if it hasn't been saved yet.

### Project vs Scene Saving

- **Scenes** (.unity files): These are your levels. They are NOT auto-saved. Always press Ctrl+S / Cmd+S after making changes.
- **Assets** (scripts, materials, prefabs, etc.): These are auto-saved when you edit them in external editors (VS Code, etc.). In the Unity editor, changes to assets are generally auto-saved.

---

## 0.10 Common Beginner Mistakes

1. **Forgetting to save the scene before pressing Play.** Unity will prompt you to save — click Yes. If you click No, any unsaved changes will be lost.
2. **Not knowing what to do when something breaks.** Check the **Console** window first. Red errors are critical; yellow warnings are usually fixable.
3. **Closing a window and not knowing how to reopen it.** Go to the **Window** menu and find it. All windows can be reopened.
4. **Moving the camera so far away that you can't find your object.** Press **F** while the object is selected to frame it. Or press Home to reset the camera.
5. **Not realizing the game is paused.** If objects aren't moving when you expect them to, check if you're in Edit mode (not Play mode). Press ▶ to start the game.

---

## 0.11 Troubleshooting

| Problem | Solution |
|---------|----------|
| Unity won't launch | Check system requirements. Make sure your GPU drivers are up to date. |
| Script editor doesn't open | Check Preferences → External Tools. Make sure the correct editor is selected. |
| Console shows red errors | Read the error message — it usually tells you the exact file and line number. Double-check your code. |
| Scene view is grey | GPU driver issue or rendering bug. Update GPU drivers; try switching the Graphics API in Player Settings. |
| Controls feel wrong | You're used to Blender or another 3D tool. Remember: Q = orbit, W = move, E = rotate, R = scale, F = frame |

---

## 0.12 Phase 0 Checklist

- [ ] Unity Hub is installed and you can launch it
- [ ] Unity 2022.3 LTS or 2023.3 LTS is installed
- [ ] A code editor (VS Code + C# Dev Kit, Visual Studio, or Rider) is installed and linked
- [ ] You created a new 3D URP project called `UnityFundamentals`
- [ ] You pressed Play and saw the default scene render
- [ ] You added a cube to the scene and moved the camera
- [ ] You created a `Spin` C# script, wrote the code, and attached it to the cube
- [ ] You saw the cube rotate when you pressed Play
- [ ] You understand the five main windows (Scene, Hierarchy, Game, Inspector, Project)
- [ ] You know the navigation controls (Q, W, E, R, F)
- [ ] You know how to save your work

---

## What's Next: Phase 1

In the next phase, you'll learn the Editor in depth — how to build a complete scene from imported Blender assets, how lighting works, how to position cameras for different effects, and how Prefabs turn your art into reusable game objects.

You'll go from "I see a spinning cube" to "I built an environment."
