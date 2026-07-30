# Phase 7 — Build, Polish & Ship

**Duration:** 3–5 hours  
**Goal:** Create shareable builds (Windows executable and WebGL) and polish the final product.

---

## 7.1 Why Building Matters

Up until now, you've been testing in the Unity Editor. But players don't have Unity installed. A **build** packages your game into a standalone file (or website) that anyone can play.

Think of it like this: the Unity Editor is your kitchen — you prepare everything there. A build is the plated meal you serve to customers.

---

## 7.2 Build Settings

### Opening Build Settings

1. Go to **File → Build Settings**.
2. You'll see a list of **Scenes In Build** — these are the scenes your game can load.
3. Your scenes should be listed as:
   - 0: MainMenu
   - 1: GameScene
   - 2: GameOverScene

### Adding Scenes to the Build

1. Drag your scene files from the Project window into the **Scenes In Build** list.
2. Or click **Add Open Scenes** to add the currently open scene.
3. Use the up/down arrows to reorder scenes.
4. Make sure the **Scene** column shows the correct path for each entry.

### Build Target

At the top of the Build Settings window, select your target platform:

| Platform | Build Output | Use Case |
|----------|-------------|----------|
| **PC, Mac & Linux Standalone** | `.exe` (Windows), `.app` (Mac) | Desktop distribution |
| **WebGL** | `.html` + `.wasm` files | Browser-based play (any device with a browser) |
| **Android** | `.apk` / `.aab` | Mobile distribution |
| **iOS** | Xcode project | iOS distribution |
| **PlayStation / Xbox / Switch** | Requires developer account approval | Console distribution |

For this course, we'll cover **Standalone (Windows)** and **WebGL**.

---

## 7.3 Building a Windows Executable

### Step 1: Configure Build Settings

1. In **Build Settings**, select **PC, Mac & Linux Standalone**.
2. Click **Switch Platform** (this can take a moment).
3. Click **Player Settings** (opens the Inspector on the right).

### Step 2: Configure Player Settings

In the Inspector, under **Player → Other Settings**, set:

| Setting | Value |
|---------|-------|
| **Product Name** | Your game's name (e.g., "Collect the Crates") |
| **Company Name** | Your name or studio name |
| **Version** | `1.0.0` |
| **Default Orientation** | Landscape (for most games) |
| **Fullscreen Mode** | Fullscreen Window (or Exclusive Fullscreen) |
| **Auto Graphics API** | ✓ (checked, uses best available graphics API) |
| **Scripting Backend** | .NET (default, easier to debug) |
| **Api Compatibility Level** | .NET Standard 2.1 |
| **Scripting Define Symbols** | Leave empty for now |

Under **Player → Resolution and Presentation**, set:

| Setting | Value |
|---------|-------|
| **Default Screen Width** | 1280 |
| **Default Screen Height** | 720 |
| **Resizable Window** | ✓ (let players resize) |

### Step 3: Build

1. Back in Build Settings, click **Build**.
2. Choose a folder and name the executable (e.g., `CollectTheCrates.exe`).
3. Wait for the build to complete (can take 1–5 minutes).
4. When done, a folder opens containing your executable and data files.

### Distributing the Build

The build folder contains:
- `.exe` — the main executable (double-click to play)
- `.exe.data` — game data
- `.exe.pdb` — debug symbols (can be deleted for distribution)
- `UnityPlayer.dll` — Unity's runtime

To distribute, zip the entire folder and share it. Recipients just extract and run the `.exe`.

---

## 7.4 Building for WebGL

WebGL builds can be played in any modern web browser — on desktop, tablet, or phone. This is the easiest way to share your game.

### Step 1: Configure Build Settings

1. In **Build Settings**, select **WebGL**.
2. Click **Switch Platform**.

### Step 2: Configure Player Settings for WebGL

In the Inspector, under **Player → Other Settings**, verify:

| Setting | Value |
|---------|-------|
| **Product Name** | Your game's name |
| **Default Orientation** | Landscape |
| **Fullscreen Mode** | Fullscreen Window |

Under **Player → Resolution and Presentation**, set:

| Setting | Value |
|---------|-------|
| **Default Screen Width** | 1280 |
| **Default Screen Height** | 720 |

Under **Player → Publishing Settings**, set:

| Setting | Value |
|---------|-------|
| **Compression Format** | Gzip (smaller file, slower decompression) or Brotli (even smaller) |
| **Decompression Fallback** | ✓ (for browsers that don't support Brotli) |
| **Data Caching** | ✓ |

> **Note:** WebGL builds are large (50–200 MB) and run slower than native builds. Inform players about system requirements.

### Step 3: Build

1. Click **Build**.
2. Choose a folder and name it (e.g., `WebGLBuild`).
3. Wait for the build to complete.
4. The output is an `.html` file plus supporting files (`Build/`, `TemplateData/`, etc.).

### Publishing WebGL Builds

To share a WebGL build:
1. Upload the entire build folder to a web server.
2. Recommended hosting: **itch.io** (free), **GitHub Pages** (free), **Netlify** (free), or any web hosting service.
3. Players open the URL in their browser and play.

---

## 7.5 Polishing Your Game

"Polish" is what separates a prototype from a finished product. Here's a checklist of polish items you can add:

### Visual Polish

| Polish Item | How to Add It |
|-------------|--------------|
| **Particle Effects** | Use Unity's Particle System (Window → Animation → Particle System). Add particles on collectible pickup, jump, or damage. |
| **Screen Shake** | Add a small random offset to the camera position for a few frames when the player takes damage. |
| **Camera Zoom on Collection** | Briefly zoom the camera when a crate is collected, then zoom back out. |
| **Fade In / Fade Out** | Use a black Image overlay and animate its alpha to create smooth scene transitions. |
| **UI Animations** | Use Unity's **Animation** window or the **DOTween** package to animate UI elements (sliding menus, scaling buttons). |

### Audio Polish

| Polish Item | How to Add It |
|-------------|--------------|
| **Background Music** | Add an **Audio Source** component to an empty GameObject, set it to Loop, and assign a music clip. |
| **Sound Effects** | Add **Audio Source** components to collectible items (play a sound on pickup), player (footstep sounds, jump sounds). |
| **Audio Mixer** | Create an Audio Mixer (right-click in Project → Audio Mixer). Route sounds to different groups (Music, SFX, UI) so you can control volume separately. |
| **Mute Button** | Create a UI button that toggles the Audio Mixer's master volume. |

### Gameplay Polish

| Polish Item | How to Add It |
|-------------|--------------|
| **Start/End Animations** | Add a brief animation or text fade before the game starts (e.g., "3... 2... 1... Go!"). |
| **Score Popups** | Show a floating number (+1) at the collectible's position when it's picked up. |
| **High Score Display** | Save and display the player's best score on the Game Over screen. |
| **Level Progression** | After completing Level 1, unlock Level 2 with different obstacles. |
| **Hint System** | Show a subtle arrow or highlight pointing to uncollected items. |

### UI/UX Polish

| Polish Item | How to Add It |
|-------------|--------------|
| **Button Hover Effects** | Change the button's color or scale when the mouse hovers over it. |
| **Loading Screen** | Show a loading screen with progress bar while the next scene loads. |
| **Cursor Lock** | When in-game, lock the cursor to the center of the screen (`Cursor.lockState = CursorLockMode.Locked`). |
| **Instructions** | Show a brief "How to Play" overlay on the first playthrough. |

---

## 7.6 Optimization — Making It Run Smoothly

Before releasing, check these three things using the **Unity Profiler** (Window → Analysis → Profiler):

### 1. Frame Rate (FPS)

- Open the **Profiler** window.
- Look at the **FPS** graph in the top bar.
- Target: **60 FPS** minimum, **30 FPS** acceptable for mobile/WebGL.
- If FPS is low, reduce the number of real-time lights, shadows, or polygon count.

### 2. Memory Usage

- In the Profiler, click the **Memory** tab.
- Look at the **Used Memory** value.
- If memory usage is very high, reduce texture sizes or remove unused assets.

### 3. CPU Usage

- In the Profiler, click the **CPU Usage** tab.
- Look at what's taking the most time. Common culprits:
  - **Physics** — Too many active Rigidbodies or complex colliders.
  - **GC.Alloc** — Memory allocations (avoid creating objects in Update()).
  - **Rendering** — Too many draw calls (use batching or static batching).

### Quick Optimization Tips

| Tip | Impact |
|-----|--------|
| **Use static batching** | Mark static objects as Static (checkbox in the GameObject's header) — Unity batches them automatically. |
| **Reduce texture sizes** | Use 256×256 or 512×512 textures where possible. |
| **Disable unused components** | Remove or disable scripts and components you don't need. |
| **Use Object Pooling** | Instead of Destroy/Instantiate, reuse objects (e.g., for bullets). |
| **Limit real-time shadows** | Use baked shadows for static objects. |
| **Reduce physics updates** | Only use Rigidbody for objects that need physics. |

---

## 7.7 Publishing to itch.io

itch.io is the easiest platform for indie game distribution. It's free and beginner-friendly.

### Step 1: Create an Account

1. Go to https://itch.io
2. Click **Sign Up** and create an account.

### Step 2: Create a Game Page

1. Click your avatar → **Dashboard**.
2. Click **New Project** → **New Game**.
3. Fill in:
   - **Name:** Your game's name
   - **Description:** Brief description of the game
   - **Cover Image:** A screenshot (recommended size: 1280×720)
   - **Icon:** A small icon (recommended size: 400×400)

### Step 3: Upload Your Build

1. On your game's page, click **Add an upload**.
2. Upload the build folder (zip it first for Windows builds).
3. For WebGL, upload the entire WebGL build folder.
4. Click **Publish** on the upload.

### Step 4: Write a Good Game Description

A good description includes:
- **What the game is about** (1–2 sentences)
- **How to play** (controls)
- **What makes it fun** (your unique selling point)
- **Credits** (if you used assets from others, credit them)

Example:
> **Collect the Crates** — Guide your character through a maze, collect all the crates, and reach the goal before time runs out.
>
> **Controls:** WASD to move, Space to jump, Mouse to interact, Escape to pause.
>
> Built with Unity. Art created in Blender.

### Step 5: Share Your Game

Copy the game URL and share it on social media, Discord, or with friends. itch.io is a great community for indie games — consider joining their Discord server.

---

## 7.8 Common Beginner Mistakes

1. **Building but forgetting to add all scenes to Build Settings.** If a scene isn't in Build Settings, `SceneManager` can't load it and the game will crash.
2. **WebGL build is too large.** Compress textures, reduce polygon counts, and use Brotli compression.
3. **Game crashes on launch.** Check the Console for errors. Common causes: null references, missing assets, or missing scene entries in Build Settings.
4. **Build runs at low FPS.** Use the Profiler to find the bottleneck. Common fixes: reduce shadows, use baked lighting, lower texture quality.
5. **Audio doesn't play in the build.** Make sure audio clips are assigned correctly and the Audio Source components are enabled. Test in the editor first.
6. **Player can't quit the game.** In builds, `Application.Quit()` works for Standalone builds but not WebGL. For WebGL, show a "Close the tab" message instead.

---

## 7.9 Post-Launch Checklist

After publishing, consider these follow-up actions:

- [ ] Test the build on a different computer (not the one you built it on).
- [ ] Ask friends or family to play and give feedback.
- [ ] Fix any bugs they report.
- [ ] Update the game on itch.io with new builds as you fix issues.
- [ ] Consider adding a changelog on your itch.io page.
- [ ] Share your game in relevant communities (r/gamedev, Unity forums, itch.io game jams).
- [ ] Keep a copy of your project backed up (GitHub, Google Drive, or external hard drive).

---

## 7.10 Optional: Advanced Distribution Options

### Steam

- Requires a $100 submission fee per game.
- More complex setup (Steamworks SDK, store page, achievements).
- Much larger audience.
- Recommended after you've released 1–2 games on itch.io and understand the basics.

### Itch.io Game Jam Bundles

- Participate in game jams (e.g., Ludum Dare, Global Game Jam).
- Your game is bundled with others, increasing visibility.
- Great way to get feedback and build a portfolio.

### Itch.io "Name Your Own Price"

- Set the price to $0+ (players can pay more if they want).
- Encourages plays and donations.
- Good for portfolio pieces.

---

## 7.11 What's Next — Advanced Topics

When you're ready to go further, here are topics to explore:

| Topic | What It Covers | Difficulty |
|-------|---------------|------------|
| **Shader Graph** | Create custom materials without code | Beginner |
| **ScriptableObjects** | Data-driven design, inventory systems | Intermediate |
| **NavMesh** | AI pathfinding | Intermediate |
| **Timeline** | Cinematic sequences and cutscenes | Intermediate |
| **Addressables** | Dynamic asset loading for large games | Advanced |
| **Netcode for GameObjects** | Multiplayer networking | Advanced |
| **ML-Agents** | Train AI agents with machine learning | Advanced |
| **Terrain System** | Large outdoor environments | Intermediate |
| **Visual Effect Graph** | High-performance particle effects | Advanced |
| **DOTween** | Powerful animation library | Beginner |

### Learning Resources

- **Unity Learn** (official): https://learn.unity.com
- **Brackeys** (YouTube): https://youtube.com/brackeys (excellent for beginners)
- **Code Monkey** (YouTube): https://youtube.com/codemoney
- **Unity Forum**: https://forum.unity.com
- **Unity Documentation**: https://docs.unity3d.com
- **Unity Asset Store**: https://assetstore.unity.com (free assets for learning)

---

## 7.12 Phase 7 Checklist

- [ ] You added all scenes to Build Settings
- [ ] You configured Player Settings (Product Name, Version, Resolution)
- [ ] You built a Windows executable (.exe) and tested it
- [ ] You built a WebGL version and hosted it online
- [ ] You tested the build on a different computer
- [ ] You added at least 3 polish items (particles, audio, UI effects)
- [ ] You ran the Profiler and checked FPS, memory, and CPU
- [ ] You created an itch.io account and published your game
- [ ] You wrote a game description and added a cover image
- [ ] You asked someone to play your game and gave you feedback

---

## Congratulations!

You've completed the Unity Fundamentals course. You now know how to:
- Set up a Unity project
- Import and work with Blender assets
- Write C# scripts for game logic
- Build scenes with lighting, physics, and animation
- Create UI, menus, and game flow
- Ship a complete, playable game

The journey doesn't end here. Keep building, keep learning, and most importantly — have fun.

*Game development is a skill that improves with practice. The more games you make, the better you'll get. Start small, finish what you start, and iterate.*
