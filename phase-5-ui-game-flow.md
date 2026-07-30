# Phase 5 — UI & Game Flow

**Duration:** 4–6 hours  
**Goal:** Build menus, HUDs, and dialogs with Unity's Canvas system, and manage scene transitions.

---

## 5.1 Why UI Is Different in Unity

In Blender, you can't build UI (it's not what it's for). In Unity, UI is a first-class citizen — a complete system for menus, health bars, score displays, and dialogs. It's based on the same principle as web development: **nested elements arranged in a hierarchy.**

---

## 5.2 TextMeshPro: The Modern Text System

> **Critical:** Unity's old Text component (Legacy) is outdated. Starting with Unity 2020+, TextMeshPro is the standard and, in many cases, required. If you try to add a "Text" UI element, you'll get a TMP text element by default. If you don't have TMP installed, follow these steps:

### Installing TextMeshPro

1. Go to **Window → Package Manager**.
2. In the Package Manager, set the dropdown from "Packages: In Project" to **"Packages: Unity Registry"**.
3. Search for "TextMeshPro" and click **Install**.
4. When prompted, also install the TMP Essential Resources and TMP Extensions packages.
5. Wait for the installation to complete.

### Using TextMeshPro

1. Right-click in the Hierarchy → **UI → Text - TextMeshPro**.
2. A text element appears with the default text "TextMeshPro".
3. Select it and in the Inspector, you'll see the **TextMeshPro (Text)** component.
4. Change the text, font size, color, and alignment here.

> **TMP vs Legacy Text:** TMP supports rich text formatting, custom fonts, outlines, shadows, and better performance. Always use TMP unless you have a specific reason not to.

---

## 5.3 The Canvas — Unity's UI Workspace

A **Canvas** is the root of all UI in a scene. Everything that appears on screen must be inside a Canvas.

### Creating a Canvas

1. Right-click in the Hierarchy → **UI → Canvas**.
2. A Canvas is created along with an **EventSystem** (this handles mouse/touch input for UI).

### Render Modes

The Canvas has a **Canvas** component with a **Render Mode** dropdown. There are three options:

| Render Mode | When to Use | Example |
|-------------|-------------|---------|
| **Screen Space - Overlay** | UI that's always on top (menus, HUD) | Start menu, pause screen |
| **Screen Space - Camera** | UI rendered by a specific camera | Score display floating in 3D |
| **World Space** | UI that exists in the 3D world | Signs, billboards, floating labels |

**For this course, we'll use Screen Space - Overlay for all UI.**

---

## 5.4 RectTransform: Positioning UI Elements

Unlike regular **Transform**, a **RectTransform** has additional properties for UI layout:

| Property | What it does |
|----------|-------------|
| **Anchors** | Defines where the element is attached relative to its parent |
| **Pivot** | The "handle" point for rotation and scaling (0 = corner, 0.5 = center, 1 = opposite corner) |
| **Offset Min/Max** | The position and size of the element relative to its anchors |
| **Size Delta** | The width and height of the element (alternative to Offset Min/Max) |

### Understanding Anchors (The Most Important Concept)

Anchors define the "anchor points" of a UI element. They determine how the element resizes when the screen size changes.

#### Common Anchor Presets

| Preset | What it does |
|--------|-------------|
| **Stretch-Stretch (center)** | Element is centered within its parent |
| **Top-Left** | Element stays at the top-left corner |
| **Top-Right** | Element stays at the top-right corner |
| **Bottom-Left** | Element stays at the bottom-left corner |
| **Bottom-Right** | Element stays at the bottom-right corner |
| **Stretch-Stretch (full)** | Element fills the entire parent |

### The "Min/Max" System Explained

When you stretch anchors (drag them to the edges), each anchor becomes a pair:

- **Offset Min** (x, y): How far the bottom-left corner is from the bottom-left anchor.
- **Offset Max** (x, y): How far the top-right corner is from the top-right anchor.

For a simple centered element:
- Set Offset Min and Offset Max to (0, 0) → the element fills the entire parent.
- Set Offset Min to (50, 50) and Offset Max to (-50, -50) → the element is 100 pixels smaller than the parent on each side (a 100px margin).

### The Shortcut: Size Delta

Instead of setting Offset Min/Max, you can use **Size Delta**:

- **Size Delta** directly sets the width and height of the element.
- A Size Delta of (200, 100) means "200 pixels wide, 100 pixels tall."

**Rule of thumb:** Use Size Delta for fixed-size elements (like buttons) and Offset Min/Max for elements that should resize with the screen.

---

## 5.5 Building a Start Menu

Let's build a simple start menu with a title, instructions, and a "Play" button.

### Step 1: Create the Canvas

1. Right-click in the Hierarchy → **UI → Canvas**.
2. Ensure the **Render Mode** is "Screen Space - Overlay".

### Step 2: Add a Title

1. Right-click the Canvas → **UI → Text - TextMeshPro**.
2. Name it `Title`.
3. Set the text to "My Game" in the Inspector.
4. Set the font size to 48.
5. Set the color to white.
6. Center the text (Alignment: Center/Middle).
7. Position it near the top of the screen.

### Step 3: Add Instructions

1. Right-click the Canvas → **UI → Text - TextMeshPro**.
2. Name it `Instructions`.
3. Set the text to "Press Play to start".
4. Set the font size to 24.
5. Position it below the title.

### Step 4: Add a Play Button

1. Right-click the Canvas → **UI → Button - TextMeshPro**.
2. This creates a Button with a child TextMeshPro element.
3. Name the Button `PlayButton`.
4. Set the Button text to "Play".
5. Resize and position the button below the instructions.

### Step 5: Make the Button Work

Create a new script called `MenuController`:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class MenuController : MonoBehaviour
{
    // This method is called when the Play button is clicked.
    // It's connected via the Button component's "On Click ()" event.
    public void OnPlayButtonClicked()
    {
        // Load the scene named "GameScene" (must be in Build Settings).
        SceneManager.LoadScene("GameScene");
    }

    public void OnQuitButtonClicked()
    {
        // Quit the application (only works in builds, not in the editor).
        Application.Quit();

        // If running in the editor, stop playing.
        #if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
        #endif
    }
}
```

### Connecting the Button

1. Select the Play Button in the Hierarchy.
2. In the Inspector, scroll to the **Button (Script)** component.
3. In the **On Click ()** section, click the **+** button to add a new entry.
4. Drag the GameObject that has the `MenuController` script onto the empty slot.
5. In the dropdown below, select `MenuController → OnPlayButtonClicked()`.

Now when you press Play and click the button, it loads the GameScene.

---

## 5.6 Building a HUD

A **HUD** (Heads-Up Display) shows game information that's always visible during gameplay: health, score, ammo, etc.

### Step 1: Create the HUD Canvas

1. Create a new Canvas (or reuse the one from the main menu).
2. Ensure **Render Mode** is "Screen Space - Overlay".

### Step 2: Add a Score Display

1. Right-click the Canvas → **UI → Text - TextMeshPro**.
2. Name it `ScoreText`.
3. Set the text to "Score: 0".
4. Position it in the top-right corner.
5. Set the font size to 28.

### Step 3: Add a Health Bar

1. Right-click the Canvas → **UI → Image**.
2. Name it `HealthBarBackground`.
3. This is the background of the health bar.
4. Set the color to dark gray.
5. Resize it to 200 × 20.
6. Position it in the top-left corner.

7. Right-click the HealthBarBackground → **UI → Image**.
8. Name it `HealthBarFill`.
9. Set the color to green.
10. In the **Rect Transform**, set **Offset Max (x)** to 0 (this makes it fill from the left).
11. Set the **Size Delta (x)** to 200 (same as the background).

> **Key insight:** The HealthBarFill's width is controlled by code. When health is 100%, width = 200. When health is 50%, width = 100. When health is 0%, width = 0.

### Step 4: Create the `HUD` Script

```csharp
using UnityEngine;
using TMPro;

public class HUD : MonoBehaviour
{
    [SerializeField] private TextMeshProUGUI scoreText;
    [SerializeField] private UnityEngine.UI.Image healthBarFill;

    void Update()
    {
        // Update the score display.
        if (scoreText != null && ScoreTracker.Instance != null)
        {
            scoreText.text = $"Score: {ScoreTracker.Instance.score}";
        }

        // Update the health bar.
        if (healthBarFill != null && GameManager.Instance != null)
        {
            // Normalize health (0 to 1).
            float healthPercent = GameManager.Instance.health / GameManager.Instance.maxHealth;
            healthBarFill.fillAmount = healthPercent;

            // Change color based on health level.
            if (healthPercent <= 0.3f)
            {
                healthBarFill.color = Color.red;
            }
            else if (healthPercent <= 0.6f)
            {
                healthBarFill.color = new Color(1f, 0.6f, 0f);  // Orange
            }
            else
            {
                healthBarFill.color = Color.green;
            }
        }
    }
}
```

### Connecting the HUD

1. Attach the `HUD` script to a GameObject.
2. In the Inspector, drag the `ScoreText` TMP element into the **Score Text** field.
3. Drag the `HealthBarFill` Image into the **Health Bar Fill** field.

> **Note:** `fillAmount` on an Image is a value from 0 to 1 that controls how much the image is "filled." This is perfect for health bars, progress bars, and timers.

---

## 5.7 Scene Management

Unity uses **scenes** to organize different parts of your game: menus, levels, cutscenes, etc. The `SceneManager` class handles loading, unloading, and transitioning between scenes.

### Adding Scenes to the Build

Before you can load a scene in a build, it must be added to the **Build Settings**:

1. Go to **File → Build Settings**.
2. Drag your scenes from the Project window into the **Scenes In Build** list.
3. Ensure the order is correct (Scene 0 = the first scene that loads).

### Loading Scenes

```csharp
using UnityEngine.SceneManagement;

// Load a scene by name.
SceneManager.LoadScene("GameScene");

// Load a scene by index (the order in Build Settings).
SceneManager.LoadScene(1);

// Load a scene additively (keep the current scene loaded too).
SceneManager.LoadScene("LoadingScreen", LoadSceneMode.Additive);
```

### Scene Lifecycle Events

```csharp
using UnityEngine;

public class SceneListener : MonoBehaviour
{
    // Called when a new scene is loaded.
    void OnLevelWasLoaded(int level)
    {
        Debug.Log($"Loaded scene: {level}");
    }

    // Called when this GameObject's scene becomes active.
    void OnEnable()
    {
        // Reinitialize anything that depends on the scene.
        Debug.Log($"Scene active: {SceneManager.GetActiveScene().name}");
    }
}
```

### Common Scene Loading Pattern

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class SceneLoader : MonoBehaviour
{
    public void LoadScene(string sceneName)
    {
        // Disable the menu so buttons don't keep responding to clicks.
        GetComponent<UnityEngine.UI.CanvasGroup>().alpha = 0;
        GetComponent<UnityEngine.UI.CanvasGroup>().interactable = false;

        // Load the new scene.
        SceneManager.LoadScene(sceneName);
    }
}
```

---

## 5.8 Pause Menu

A **pause menu** freezes the game while keeping the HUD visible.

### The `PauseManager` Script

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class PauseManager : MonoBehaviour
{
    [SerializeField] private GameObject pauseMenuUI;  // The pause menu panel (inactive by default)
    private bool isPaused;

    void Update()
    {
        // Press Escape or P to toggle pause.
        if (Input.GetKeyDown(KeyCode.Escape) || Input.GetKeyDown(KeyCode.P))
        {
            TogglePause();
        }
    }

    void TogglePause()
    {
        isPaused = !isPaused;

        if (isPaused)
        {
            // Freeze the game.
            Time.timeScale = 0f;

            // Show the pause menu.
            pauseMenuUI.SetActive(true);
        }
        else
        {
            // Unfreeze the game.
            Time.timeScale = 1f;

            // Hide the pause menu.
            pauseMenuUI.SetActive(false);
        }
    }
}
```

### Connecting the Pause Menu Buttons

Create a `PauseMenuController` script:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class PauseMenuController : MonoBehaviour
{
    public void Resume()
    {
        // Resume the game.
        Time.timeScale = 1f;
        Time.fixedDeltaTime = 0.02f;  // Reset fixed timestep.
        gameObject.SetActive(false);  // Hide the pause menu.
    }

    public void Restart()
    {
        // Restart the current scene.
        Time.timeScale = 1f;
        Time.fixedDeltaTime = 0.02f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }

    public void QuitToMainMenu()
    {
        // Load the main menu scene.
        Time.timeScale = 1f;
        SceneManager.LoadScene("MainMenu");
    }
}
```

### Important Note About `Time.timeScale`

When `Time.timeScale = 0`:
- All time-based operations are paused (animations, coroutines, `Time.deltaTime`-based movement).
- **BUT:** `Time.unscaledDeltaTime` still returns the real time between frames.
- If you need UI to update while the game is paused (e.g., a "Paused" text that pulses), use `Time.unscaledDeltaTime` in your `Update()` loop.

---

## 5.9 Saving and Loading Data

For simple data persistence (high scores, settings), Unity provides `PlayerPrefs`:

```csharp
// --- SAVING ---
// Save an integer.
PlayerPrefs.SetInt("HighScore", 1000);

// Save a float.
PlayerPrefs.SetFloat("Volume", 0.75f);

// Save a string (e.g., player name).
PlayerPrefs.SetString("PlayerName", "Hero");

// IMPORTANT: Always call Save() to flush to disk.
PlayerPrefs.Save();
```

```csharp
// --- LOADING ---
// Load with a default value (returned if the key doesn't exist).
int highScore = PlayerPrefs.GetInt("HighScore", 0);
float volume = PlayerPrefs.GetFloat("Volume", 0.5f);
string playerName = PlayerPrefs.GetString("PlayerName", "Player");
```

```csharp
// --- DELETING ---
// Delete a single key.
PlayerPrefs.DeleteKey("HighScore");

// Delete all saved data (use with caution!).
PlayerPrefs.DeleteAll();
```

### Data Persistence Caveats

> **Warning:** `PlayerPrefs` is NOT a good system for storing game save data that matters. It stores data in the OS registry (Windows) or plist (macOS/iOS), which can be edited by the user. It's fine for settings (volume, graphics quality) and high scores, but NOT for:
> - Character stats
> - Inventory items
> - Progress markers

> **For real save systems,** you'll need to write data to a file (JSON, BinaryFormatter). This course doesn't cover that — it's an advanced topic for a follow-up course.

---

## 5.10 Common Beginner Mistakes

1. **Not creating an EventSystem.** Every scene with UI needs an EventSystem. If buttons don't respond to clicks, check that an EventSystem exists in the scene.
2. **Forgetting to add scenes to Build Settings.** You can't load a scene by name if it's not in the Build Settings. Unity will show an error: "Scene '...' couldn't be loaded because it has not been added to the build settings."
3. **Using regular Transform on UI elements.** UI elements use **RectTransform**, not Transform. Trying to set the position of a UI element with a regular Transform won't work as expected.
4. **Setting the Canvas Render Mode incorrectly.** If your UI appears at the wrong scale or doesn't show up, check the Render Mode. "Screen Space - Overlay" is the simplest and most common choice.
5. **Not using `Time.timeScale` correctly.** Pausing the game with `timeScale = 0` affects all time-based operations (animations, physics, coroutines, `Time.deltaTime`). If you need UI to update normally during a pause, use `Time.unscaledDeltaTime` in your `Update()` loops.
6. **Forgetting to call `PlayerPrefs.Save()`.** If you don't call `Save()`, your saved data may not persist between play sessions.

---

## 5.11 Phase 5 Checklist

- [ ] You created a Canvas with Render Mode set to Screen Space - Overlay
- [ ] You understand RectTransform (Anchors, Pivot, Size Delta) and can position UI elements
- [ ] You installed and configured TextMeshPro
- [ ] You added Text, Image, Button, and Slider elements
- [ ] You built a Start Menu with a title, button, and instructions
- [ ] You made a button load a different scene using SceneManager
- [ ] You built a HUD with a health bar and score display
- [ ] You updated the HUD from C# code (using a reference to the GameManager)
- [ ] You created a Pause Menu that freezes the game with Time.timeScale
- [ ] You added a Quit button
- [ ] You saved and loaded data using PlayerPrefs
- [ ] You understand how scene loading works (Build Settings prerequisite)

---

## What's Next: Phase 6

Now you have all the pieces: a scene, movement, physics, animation, UI, and menus. In Phase 6, you'll put them all together into a complete, playable game from start to finish.

You'll go from "I know the tools" to "I built a game."