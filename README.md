# Unity Fundamentals — Beginner Course

**A visual-first, low-code path into game development for Blender artists.**

---

## Who This Is For

- **You have:** Working knowledge of Blender (modeling, basic scene composition, UVs/texturing, importing models). Unity already installed.
- **You need:** Minimal coding background is fine. We start from "what is a script?" and build up gradually.
- **You want:** To take art assets from Blender into a working interactive scene — and eventually ship something small but complete.

---

## What You Will Be Able to Do

By the end of this course you will:

1. Navigate the Unity Editor confidently — Hierarchy, Scene, Game, Inspector, Project, Console, Animator, and Timeline windows.
2. Build complete scenes from imported 3D models using lighting, cameras, post-processing, and audio.
3. Write simple C# scripts (with full line-by-line explanation) to make objects react to input and the environment.
4. Use Unity's physics system, colliders, and rigidbodies to create believable interactions.
5. Control animations with the Animator state machine, blend trees, and animation events.
6. Build UI with Unity's Canvas system for menus, HUDs, dialogs, and pause screens.
7. Manage game flow with scene loading, saving, and the `PlayerPrefs` system.
8. Build a complete, playable game from start menu to game-over screen.
9. Create shareable builds (Windows executable and WebGL) and publish them online.

---

## Prerequisites

| Prerequisite | Why It Matters |
|-------------|----------------|
| Blender basics (modeling, UVs, exporting) | You'll bring your own art assets from Blender into Unity |
| A computer that can run Unity | See the system requirements in Phase 0 |
| Patience | Game development is a new skill — you'll be unlearning Blender habits |

---

## Course Roadmap

| Phase | Title | Duration | What You'll Build |
|-------|-------|----------|-------------------|
| **0** | Setup & Orientation | 1–2 hours | Your first Unity project and a spinning cube |
| **1** | The Editor & Your First Scene | 3–5 hours | A lit, composed scene with imported Blender models |
| **2** | C# Scripts: The Bare Minimum | 4–6 hours | Scripts for movement, clicking, raycasting, and object communication |
| **3** | Physics & Interaction | 3–4 hours | A bouncy ball game with colliders, forces, and mouse pick-up |
| **4** | Animation & States | 3–4 hours | A character with idle/walk/run/jump animations controlled by code |
| **5** | UI & Game Flow | 3–4 hours | Menus, HUDs, pause screens, scene loading, and save system |
| **6** | Capstone: Collect the Crates | 8–12 hours | A complete game with movement, collectibles, obstacles, HUD, menus, and win/lose states |
| **7** | Build, Polish & Ship | 2–3 hours | Windows executable and WebGL builds published online |

> **Total estimated time:** 27–40 hours. Work at your own pace — each phase is self-contained.

---

## How to Use This Course

### For Each Phase

1. **Read the intro** — understand *why* this phase matters before you start.
2. **Follow the instructions step by step** — don't skip ahead. Each step builds on the previous one.
3. **Do the project/exercise** — this is where real learning happens.
4. **Check the checklist** — verify you can actually do the things the phase promised.
5. **Move on** — don't get stuck. If something doesn't work, check the troubleshooting section and the Console for errors.

### Tips

- **Save your scenes frequently.** Unity doesn't auto-save `.unity` files.
- **Read errors in the Console.** Red = critical, yellow = warning. The error message usually tells you exactly what's wrong.
- **Use the `Debug.Log()` method.** It's your best debugging tool.
- **Build the mini-projects.** They're designed to cement each phase's concepts.
- **Come back later.** You don't need to master everything on the first pass.

---

## What Each File Contains

- **`phase-0-setup.md`** — Install Unity, set up your code editor, create your first project.
- **`phase-1-editor-scene.md`** — Import Blender models, lighting, cameras, prefabs, scene composition.
- **`phase-2-c-sharp-scripts.md`** — Write C# scripts for movement, input, raycasting, coroutines, and debugging.
- **`phase-3-physics-interaction.md`** — Colliders, rigidbodies, physics materials, forces, mouse pick-up.
- **`phase-4-animation.md`** — Animator state machines, blend trees, animation events, root motion.
- **`phase-5-ui-game-flow.md`** — Canvas, TextMeshPro, menus, HUDs, pause menus, scene loading, save system.
- **`phase-6-capstone.md`** — Complete game: "Collect the Crates" with movement, collectibles, obstacles, win/lose states, and menus.
- **`phase-7-build-ship.md`** — Build Windows executable and WebGL, optimize, publish to itch.io.

---

## Where to Go Next

After completing this course, here are natural paths forward:

- **Advanced C# & Architecture** — Design patterns, ScriptableObjects, event systems, dependency injection
- **Shader Graph / Visual Shaders** — Create custom materials without writing HLSL
- **Animation & State Machines** — Blend trees, IK (inverse kinematics), Timeline for cutscenes
- **Procedural Generation** — Noise, instancing, world generation
- **Multiplayer with Netcode** — PlayerSync, RPCs, authoritativeness
- **Mobile Optimization** — LODs, occlusion culling, platform-specific builds
- **Shooting a Game Jam Entry** — Apply everything in 48 hours

---

## Quick Reference: Common Unity Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+S` / `Cmd+S` | Save current scene |
| `Ctrl+D` / `Cmd+D` | Duplicate selected object |
| `Ctrl+Z` / `Cmd+Z` | Undo |
| `F` | Frame selected object in the Scene view |
| `Ctrl+Shift+F` | Frame all |
| `Q` / `W` / `E` / `R` | Orbit / Move / Rotate / Scale tools |
| `Alt+Click+Drag` | Orbit camera |
| `Alt+MiddleClick+Drag` | Pan camera |
| `Scroll Wheel` | Zoom |
| `Ctrl+/` / `Cmd+/` | Toggle console |

---

*This course was designed for artists transitioning from Blender to Unity. All code examples use C# and include line-by-line commentary. No prior programming experience is required. The course is operating-system-agnostic — instructions work on Windows, macOS, and Linux.*
