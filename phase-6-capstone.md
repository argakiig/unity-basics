# Phase 6 — Capstone Project: "Collect the Crates"

**Duration:** 15–25 hours  
**Goal:** Build a small but complete game from start to finish.

---

## 6.1 What You're Building

A third-person game where you control a character through a simple level, collect crates, avoid obstacles, and reach a goal. The game has:
- A start menu
- A playable level with physics objects
- A character with animations
- A HUD (health bar, score counter)
- A win condition and a lose condition
- A pause menu
- A game-over screen

This is the project that ties every phase together.

> **How to approach this:** Don't try to build everything at once. Build and test each system individually (movement → collectibles → HUD → menus), then connect them. Think of it like building a house: foundation first, then walls, then paint.

---

## 6.2 Game Design Document

### Core Mechanics
- **Movement:** WASD to move, Space to jump
- **Objective:** Collect all crates in the level
- **Obstacles:** Falling blocks that damage the player
- **Win Condition:** Collect all crates and reach the goal zone
- **Lose Condition:** Health reaches zero

### HUD Elements
- Health bar (top-left)
- Score / Crate counter (top-right)
- Pause menu (Escape key)
- Win screen (collect all crates + reach goal)
- Game Over screen (health reaches zero)

---

## 6.3 Project Setup

### Step 1: Create the Project

1. Open Unity Hub.
2. Create a new 3D URP project called `CollectTheCrates`.
3. Set up your folder structure:
   ```
   Assets/
   ├── Scenes/
   │   ├── MainMenu.unity
   │   ├── GameScene.unity
   │   └── GameOverScene.unity
   ├── Scripts/
   ├── Models/
   ├── Materials/
   ├── Animations/
   └── Prefabs/
   ```
4. Go to **File → Build Settings** and add all three scenes. Note their indices.

### Step 2: Set Up Layers

1. Go to **Edit → Project Settings → Tags and Layers**.
2. Add these layers:
   - `Ground`
   - `Player`
   - `Collectible`
   - `Obstacle`
   - `Goal`

---

## 6.4 Building the Player

### Step 1: Create the Player GameObject

1. Create a **Capsule** in the scene (GameObject → 3D Object → Capsule).
2. Name it `Player`.
3. Add these components:

| Component | Settings |
|-----------|----------|
| **Rigidbody** | Mass: 1, Drag: 0.1, Use Gravity: ✓, Freeze Rotation X: ✓, Freeze Rotation Z: ✓ |
| **Capsule Collider** | Radius: 0.5, Height: 2, Center: (0, 0, 0) |

4. Drag the Player into `Assets/Prefabs/` to make it a **Prefab**.
5. Delete the instance in the scene — we'll instantiate from the Prefab later.

### Step 2: Create the PlayerController Script

Create `Assets/Scripts/PlayerController.cs`:

```csharp
using System.Collections;
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    // === Public variables — change these in the Inspector ===

    [Header("Movement")]
    [Tooltip("How fast the player moves horizontally")]
    public float moveSpeed = 5f;

    [Header("Jumping")]
    [Tooltip("How high the player jumps")]
    public float jumpForce = 7f;

    [Header("Ground Check")]
    [Tooltip("The size of the sphere that checks if the player is on the ground")]
    public float groundCheckRadius = 0.3f;

    [Tooltip("The Layer Mask for the ground. Set this in the Inspector.")]
    public LayerMask groundLayer;

    [Header("Damage")]
    [Tooltip("Maximum health points")]
    public int maxHealth = 3;

    [Tooltip("How long the player is invincible after taking damage (seconds)")]
    public float invincibilityDuration = 1.5f;

    // === Private variables — don't change these ===

    private Rigidbody rb;
    private int currentHealth;
    private bool isGrounded;
    private bool isInvincible;
    private Renderer playerRenderer;
    private Color originalMaterialColor;
    private PauseMenuUI pauseMenuUI;

    void Start()
    {
        // Get the Rigidbody component attached to this GameObject.
        rb = GetComponent<Rigidbody>();

        // Initialize health to max.
        currentHealth = maxHealth;

        // Get the Renderer to change the player's color during invincibility.
        playerRenderer = GetComponent<Renderer>();

        // Store the original material color so we can restore it later.
        if (playerRenderer != null && playerRenderer.material != null)
        {
            originalMaterialColor = playerRenderer.material.color;
        }

        // Make sure the Rigidbody doesn't rotate on its own.
        rb.freezeRotation = true;

        // Cache reference to the pause menu — don't call FindObjectOfType every frame.
        pauseMenuUI = FindObjectOfType<PauseMenuUI>();
    }

    void Update()
    {
        // Don't process input if the game is paused.
        if (PauseMenuUI.IsPaused) return;

        // --- Ground check: cast a sphere downward ---
        isGrounded = Physics.CheckSphere(
            transform.position,     // center of the sphere
            groundCheckRadius,      // radius
            groundLayer             // only check against Ground layer
        );

        // --- Jumping ---
        // Only jump if the Space key is pressed AND the player is grounded.
        // We use GetButtonDown instead of GetAxis for a crisp, one-time trigger.
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            Jump();
        }

        // --- Movement ---
        // Get horizontal (A/D or Left/Right) and vertical (W/S or Up/Down) input.
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");

        // Create a movement direction vector.
        // We ignore the Y component so the player doesn't fly up or down.
        Vector3 movement = new Vector3(horizontal, 0f, vertical).normalized;

        // Apply the movement as velocity.
        // This directly sets the Rigidbody's velocity (not AddForce),
        // giving tight, responsive controls.
        rb.velocity = new Vector3(
            movement.x * moveSpeed,
            rb.velocity.y,           // preserve vertical velocity (for gravity/jumping)
            movement.z * moveSpeed
        );
    }

    void Jump()
    {
        // Add upward force.
        // We add a force rather than setting velocity so gravity naturally brings the player back down.
        rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);

        // Debug log for testing — remove this later if you want.
        Debug.Log("Jumped!");
    }

    // Called by the GameManager when the player takes damage.
    public void TakeDamage(int amount)
    {
        // Don't take damage if already invincible.
        if (isInvincible) return;

        currentHealth -= amount;

        // Visual feedback: flash red.
        StartCoroutine(InvincibilityCooldown());

        // Report damage to the GameManager so the HUD can update.
        if (GameManager.Instance != null)
        {
            GameManager.Instance.OnPlayerHealthChanged(currentHealth);
        }

        // Check if the player died.
        if (currentHealth <= 0)
        {
            GameManager.Instance.GameOver();
        }
    }

    IEnumerator InvincibilityCooldown()
    {
        // This coroutine makes the player briefly invincible after taking damage.
        // It flashes the player's material on and off.

        isInvincible = true;

        // Flash the player's material on and off.
        if (playerRenderer != null && playerRenderer.material != null)
        {
            float elapsed = 0f;

            while (elapsed < invincibilityDuration)
            {
                // Toggle between white and red every 0.15 seconds
                playerRenderer.material.color = (elapsed % 0.3f < 0.15f)
                    ? Color.white
                    : new Color(1f, 0.2f, 0.2f); // red flash

                elapsed += Time.deltaTime;
                yield return null; // Wait one frame
            }
        }

        isInvincible = false;

        // Restore original color
        if (playerRenderer != null && playerRenderer.material != null)
        {
            playerRenderer.material.color = originalMaterialColor;
        }
    }

    // Called when the player enters a trigger zone (like the goal).
    void OnTriggerEnter(Collider other)
    {
        // Reference to the GameManager singleton.
        GameManager gameManager = GameManager.Instance;

        if (other.CompareTag("Collectible"))
        {
            // The player touched a crate.
            Destroy(other.gameObject); // Remove the crate.

            if (gameManager != null)
            {
                gameManager.IncreaseScore(1);
            }
        }

        else if (other.CompareTag("Goal"))
        {
            // The player reached the goal zone.
            if (gameManager != null)
            {
                gameManager.CheckWinCondition();
            }
        }

        else if (other.CompareTag("FallingBlock"))
        {
            // The player was hit by a falling block.
            if (!isInvincible && gameManager != null)
            {
                gameManager.TakeDamage(1);
                StartCoroutine(InvincibilityCooldown());
            }
        }
    }
}
```

> **Key concepts in this script:**
> - `Rigidbody`: Makes the player respond to gravity and forces.
> - `freezeRotation`: Prevents the player from tipping over on slopes.
> - `Physics.CheckSphere()`: A sphere-shaped check to see if the player is touching the ground.
> - `OnTriggerEnter`: A Unity callback that fires when another object enters a trigger collider.
> - `StartCoroutine()`: Runs a function asynchronously (in the background) so it doesn't block the rest of the game.

---

## 6.5 Building the GameManager

The `GameManager` is the brain of your game. It tracks score, health, and win/lose conditions. Every script in your game can ask the GameManager for the current score or tell it that something happened.

### Why a Singleton?

A **singleton** is a script that has exactly one instance in the entire game. `GameManager.Instance` lets any script access the same GameManager without needing to manually pass references. This is one of the most common patterns in Unity.

Create `Assets/Scripts/GameManager.cs`:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class GameManager : MonoBehaviour
{
    // === The Singleton Pattern ===

    // Static reference to the one and only GameManager instance.
    // Any script can access it with GameManager.Instance.
    public static GameManager Instance { get; private set; }

    void Awake()
    {
        // If there's already a GameManager, destroy this duplicate.
        // This prevents having two GameManagers running at once.
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }

        // This is the only GameManager, so save a reference to it.
        Instance = this;

        // DontDestroyOnLoad ensures the GameManager survives when
        // we load a new scene. Without this, the GameManager would
        // be destroyed when the game scene loads.
        DontDestroyOnLoad(gameObject);
    }

    // === Public Game State ===

    [Header("Game State")]
    [Tooltip("Current score")]
    public int Score { get; private set; }

    [Tooltip("Current health (updated by PlayerController)")]
    public int PlayerHealth { get; private set; }

    [Tooltip("Maximum health")]
    public int MaxHealth { get; private set; } = 3;

    [Tooltip("Total number of crates that need to be collected")]
    public int TotalCrates { get; private set; } = 10;

    [Tooltip("Number of crates already collected")]
    public int CollectedCrates { get; private set; }

    [Tooltip("Is the game over?")]
    public bool IsGameOver { get; private set; }

    [Tooltip("Did the player win (true) or lose (false)?")]
    public bool HasWon { get; private set; }

    // === Methods to Change Game State ===

    // Called by the PlayerController when a crate is collected.
    public void IncreaseScore(int amount)
    {
        Score += amount;
        CollectedCrates += amount;

        Debug.Log($"Score: {Score}, Crates: {CollectedCrates}/{TotalCrates}");

        // Notify the HUD to update the score display.
        OnScoreChanged?.Invoke(Score);
        OnCratesChanged?.Invoke(CollectedCrates);
    }

    // Called by the PlayerController when the player takes damage.
    public void TakeDamage(int amount)
    {
        // Don't process damage if the game is already over.
        if (IsGameOver) return;

        // Reduce player health and notify the HUD.
        PlayerHealth -= amount;
        OnPlayerHealthChanged(PlayerHealth);
    }

    // Called by the PlayerController when health changes.
    public void OnPlayerHealthChanged(int newHealth)
    {
        PlayerHealth = newHealth;
        OnHealthChanged?.Invoke(PlayerHealth, MaxHealth);
    }

    // Called by the PlayerController when they touch the goal zone.
    public void CheckWinCondition()
    {
        if (IsGameOver) return;

        // Win if all crates are collected.
        if (CollectedCrates >= TotalCrates)
        {
            Win();
        }
    }

    // Called when the player has won.
    public void Win()
    {
        IsGameOver = true;
        HasWon = true;

        // Freeze time so everything stops.
        Time.timeScale = 0f;

        Debug.Log("You Win!");

        // Load the GameOverScene with a parameter to indicate a win.
        // We use SceneManager.LoadScene directly since we want to show
        // the "you win" screen.
        Invoke("LoadWinScene", 1f); // Wait 1 second for dramatic effect
    }

    void LoadWinScene()
    {
        SceneManager.LoadScene("GameOverScene");
    }

    // Called when the player has lost.
    public void GameOver()
    {
        IsGameOver = true;
        HasWon = false;

        // Freeze time.
        Time.timeScale = 0f;

        Debug.Log("Game Over!");

        Invoke("LoadGameOverScene", 1.5f);
    }

    void LoadGameOverScene()
    {
        SceneManager.LoadScene("GameOverScene");
    }

    // Reset the game state for a new playthrough.
    public void ResetGame()
    {
        Score = 0;
        PlayerHealth = MaxHealth;
        CollectedCrates = 0;
        IsGameOver = false;
        HasWon = false;

        // Unfreeze time.
        Time.timeScale = 1f;

        // Reload the game scene.
        SceneManager.LoadScene("GameScene");
    }

    // === Unity Events for the HUD ===

    // These events fire when score or health changes.
    // The HUD script listens to them and updates the UI.
    // We use UnityEvents so the HUD can connect via the Inspector
    // without needing a direct code reference.
    [Header("Events for HUD")]
    public UnityEngine.Events.UnityEvent<int> OnScoreChanged;
    public UnityEngine.Events.UnityEvent<int, int> OnHealthChanged;
    public UnityEngine.Events.UnityEvent<int> OnCratesChanged;

    // === Debug: Print all state ===

    void Update()
    {
        // Press 'R' to reset the game (debug convenience).
        if (Input.GetKeyDown(KeyCode.R))
        {
            ResetGame();
        }

        // Press 'W' to force a win (debug convenience).
        if (Input.GetKeyDown(KeyCode.W))
        {
            Win();
        }

        // Press 'L' to force game over (debug convenience).
        if (Input.GetKeyDown(KeyCode.L))
        {
            GameOver();
        }
    }
}
```

> **Key concepts in this script:**
> - **Singleton Pattern:** `Instance` lets any script access the GameManager. `DontDestroyOnLoad` keeps it alive across scene loads.
> - **Properties:** `{ get; private set; }` means outside code can READ the value but only GameManager can WRITE it.
> - **UnityEvents:** `OnScoreChanged` is a Unity Event you can connect to in the Inspector, so the HUD script doesn't need a hardcoded reference.
> - **`Time.timeScale = 0f`** freezes everything (animations, physics, `Time.deltaTime`-based code). We set this to 0 on game over and reset to 1 in `ResetGame()`.
> - **Debug keys:** `R` resets, `W` triggers win, `L` triggers game over. Use these to test without playing the whole game.

---

## 6.6 Creating Collectible Crates

### Step 1: Create the Crate Prefab

1. Create a **Cube** (GameObject → 3D Object → Cube).
2. Name it `Crate`.
3. Add a **Box Collider** — make sure **Is Trigger** is checked.
4. Set the **Tag** to `Collectible` (you'll need to create this tag first: **Edit → Project Settings → Tags and Layers**).
5. Apply a bright color material to the crate.
6. Drag `Crate` into `Assets/Prefabs/` to make it a Prefab.
7. Delete the instance from the scene.

### Step 2: Create the Collectible Script

Create `Assets/Scripts/Collectible.cs`:

```csharp
using UnityEngine;

public class Collectible : MonoBehaviour
{
    [Header("Collection Settings")]
    [Tooltip("How fast the crate rotates while in the scene")]
    public float rotationSpeed = 60f;

    [Tooltip("How much the crate bobs up and down")]
    public float bobAmount = 0.2f;

    [Tooltip("How fast the crate bobs")]
    public float bobSpeed = 2f;

    // The starting Y position (so we can bob relative to it).
    private float startYPosition;

    // The animator if this crate has an animation.
    private Animator animator;

    void Start()
    {
        // Store the starting Y position for the bobbing animation.
        startYPosition = transform.position.y;

        // Get the Animator component if it exists.
        animator = GetComponent<Animator>();
    }

    void Update()
    {
        // Rotate the crate slowly so it looks alive.
        transform.Rotate(Vector3.up * rotationSpeed * Time.deltaTime);

        // Bob up and down (like it's floating).
        transform.position = new Vector3(
            transform.position.x,
            startYPosition + Mathf.Sin(Time.time * bobSpeed) * bobAmount,
            transform.position.z
        );
    }

    void OnTriggerEnter(Collider other)
    {
        // Check if the object that entered the trigger is the Player.
        if (other.CompareTag("Player"))
        {
            // Increment the score in the GameManager.
            if (GameManager.Instance != null)
            {
                GameManager.Instance.IncreaseScore(1);
            }

            // Play a collection animation (if the crate has an Animator).
            if (animator != null)
            {
                animator.SetTrigger("Collected");
            }

            // Optionally play a sound (see Phase 7 for audio polish).
            // GetComponent<AudioSource>()?.Play();

            // Destroy the crate.
            // We wait 0.1 seconds to allow the animation to start before destroying.
            Destroy(gameObject, 0.1f);
        }
    }
}
```

> **Key concepts:**
> - `Mathf.Sin()`: Creates a smooth oscillation between -1 and 1. We use it to make the crate float up and down.
> - `Time.time`: The total time (in seconds) since the game started. It increases continuously, so `Sin(Time.time)` creates a looping wave.
> - `Destroy(gameObject, 0.1f)`: Destroys the object after 0.1 seconds instead of immediately, giving time for a brief visual feedback.

---

## 6.7 Building the HUD

The HUD displays the player's score, crate count, and health bar. It lives on a Canvas that overlays the game camera.

### Step 1: Create the HUD GameObject

1. In `GameScene`, create a UI Canvas (right-click Hierarchy → UI → Canvas).
2. Create an empty child object and name it `HUD`.
3. Create the following children under `HUD`:

| Child | Type | Purpose |
|-------|------|---------|
| `HealthBarBackground` | Image | Grey background for the health bar |
| `HealthBarFill` | Image | Colored fill that shrinks when health drops |
| `ScoreText` | Text (TMP) | Displays the score |
| `CrateCountText` | Text (TMP) | Displays "Crates: X/Y" |

4. Set up the layout (use the RectTransform anchors shown in Phase 5):
   - **Health bar:** Top-left corner, width ~200, height ~30.
   - **Score text:** Top-right corner, large font (24+).
   - **Crate count text:** Below the score text, font size 20.

### Step 2: Create the HUDManager Script

Create `Assets/Scripts/HUDManager.cs`:

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class HUDManager : MonoBehaviour
{
    // === References — drag these into the Inspector ===

    [Header("Health Bar")]
    [Tooltip("The image that fills/diminishes based on health")]
    public Image healthBarFill;

    [Tooltip("The background image behind the health bar")]
    public Image healthBarBackground;

    [Header("Score Display")]
    [Tooltip("Text that shows the current score")]
    public TextMeshProUGUI scoreText;

    [Header("Crate Counter")]
    [Tooltip("Text that shows collected crates / total crates")]
    public TextMeshProUGUI crateCountText;

    // === Internal state ===

    private int currentHealth = 3;
    private int maxHealth = 3;

    void Start()
    {
        // Subscribe to the GameManager's events.
        // When the GameManager's score changes, UpdateScoreDisplay fires.
        if (GameManager.Instance != null)
        {
            GameManager.Instance.OnScoreChanged.AddListener(UpdateScoreDisplay);
            GameManager.Instance.OnHealthChanged.AddListener(UpdateHealthDisplay);
            GameManager.Instance.OnCratesChanged.AddListener(UpdateCrateCountDisplay);
        }

        // Set initial values.
        UpdateScoreDisplay(0);
        UpdateHealthDisplay(3, 3);
        UpdateCrateCountDisplay(0);
    }

    // Update the score text when the score changes.
    void UpdateScoreDisplay(int newScore)
    {
        scoreText.text = $"Score: {newScore}";
    }

    // Update the health bar when health changes.
    void UpdateHealthDisplay(int currentHealth, int maxHealth)
    {
        this.currentHealth = currentHealth;
        this.maxHealth = maxHealth;

        // Calculate the health percentage (0.0 to 1.0).
        float healthPercentage = Mathf.Clamp01((float)currentHealth / (float)maxHealth);

        // Set the health bar's horizontal extent to match the percentage.
        if (healthBarFill != null)
        {
            // The sizeDelta.x controls how wide the fill image is.
            // We base it on the background width.
            float baseWidth = healthBarBackground != null
                ? healthBarBackground.rectTransform.rect.width
                : 200f;

            healthBarFill.rectTransform.sizeDelta = new Vector2(
                baseWidth * healthPercentage,
                healthBarFill.rectTransform.rectTransform.height
            );

            // Change color based on health: green (healthy) → red (low health).
            if (healthPercentage > 0.5f)
            {
                healthBarFill.color = Color.green;
            }
            else if (healthPercentage > 0.25f)
            {
                healthBarFill.color = new Color(1f, 0.7f, 0f); // orange
            }
            else
            {
                healthBarFill.color = Color.red;
            }
        }
    }

    // Update the crate count text.
    void UpdateCrateCountDisplay(int collected)
    {
        if (GameManager.Instance != null)
        {
            int total = GameManager.Instance.TotalCrates;
            crateCountText.text = $"Crates: {collected}/{total}";
        }
    }

    // Update the health bar width based on percentage.
    // The Vector2's X is the width, Y is the height.
    // Mathf.Clamp01 ensures the value stays between 0 and 1.

    // When the game is over, hide the HUD.
    public void HideHUD()
    {
        gameObject.SetActive(false);
    }

    // When the game starts, show the HUD.
    public void ShowHUD()
    {
        gameObject.SetActive(true);
    }
}
```

> **Key concepts in this script:**
> - **`TextMeshProUGUI`:** The UI version of TextMeshPro (UGUI = Unity UI). This is what you use inside a Canvas, not the standard `TextMeshPro` component.
> - **`Mathf.Clamp01()`:** Ensures a value is between 0 and 1. This prevents the health bar from going negative or exceeding 100%.
> - **Event subscription:** In `Start()`, we subscribe to `GameManager.Instance.OnHealthChanged.AddListener(...)`. This means when the GameManager fires the event, `UpdateHealthDisplay` runs automatically. No need for the HUD to check anything every frame.
> - **`SetActive(false)`:** Completely disables the GameObject and all its children. Use this to hide the entire HUD.

### Connecting the HUD in the Inspector

1. Select the `HUD` GameObject.
2. In the Inspector, drag `HealthBarFill` into the HUDManager's `Health Bar Fill` slot.
3. Drag `HealthBarBackground` into the `Health Bar Background` slot.
4. Drag `ScoreText` into the `Score Text` slot.
5. Drag `CrateCountText` into the `Crate Counter Text` slot.

> **If the HUDManager can't find the GameManager:** Make sure the GameManager is in the scene before the HUD is created. Since we use `DontDestroyOnLoad`, the GameManager should persist between scene loads.

---

## 6.8 Setting Up the Main Menu

### Step 1: Create the MainMenu Scene

1. Create a new scene and save it as `Assets/Scenes/MainMenu.unity`.
2. Clear the default Main Camera.
3. Create a Canvas (right-click Hierarchy → UI → Canvas).
4. Under the Canvas, create these elements:

| Element | Type | Text |
|---------|------|------|
| `TitleText` | TextMeshPro | "Collect the Crates" |
| `PlayButton` | Button | "Play" |
| `QuitButton` | Button | "Quit" |

5. Position and style them as you like. Make the title large (font size 48+) and center it.

### Step 2: Create the MainMenuUI Script

Create `Assets/Scripts/MainMenuUI.cs`:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class MainMenuUI : MonoBehaviour
{
    // Called when the Play button is clicked.
    // Connect it in the Inspector: Button → OnClick() → drag this GameObject → select MainMenuUI → LoadGameScene.
    public void LoadGameScene()
    {
        // Load the GameScene by name.
        // SceneManager.LoadScene will load the scene by its name in Build Settings.
        SceneManager.LoadScene("GameScene");
    }

    // Called when the Quit button is clicked.
    public void QuitGame()
    {
        #if UNITY_EDITOR
            // If testing in the editor, stop Play mode.
            UnityEditor.EditorApplication.isPlaying = false;
        #else
            // In a built game, quit the application.
            Application.Quit();
        #endif
    }
}
```

> **Connecting the buttons:**
> 1. Select the `PlayButton`.
> 2. In the Inspector, find the **On Click ()** section at the bottom.
> 3. Click the **+** button.
> 4. Drag the GameObject that has the `MainMenuUI` script into the empty slot.
> 5. In the dropdown, select `MainMenuUI → LoadGameScene`.
> 6. Repeat for `QuitButton`, but select `QuitGame`.

### Step 3: Set Scene Build Order

Go to **File → Build Settings** and arrange:
- Scene 0: `MainMenu` (this is what loads first when you play the game)
- Scene 1: `GameScene`
- Scene 2: `GameOverScene`

---

## 6.9 Setting Up the Game Over / Win Screen

### Step 1: Create the GameOverScene

1. Create a new scene and save it as `Assets/Scenes/GameOverScene.unity`.
2. Create a Canvas with:
   - `ResultText` (TextMeshPro, centered, large) — will say "You Win!" or "Game Over"
   - `PlayAgainButton` (Button) — "Play Again"
   - `MainMenuButton` (Button) — "Main Menu"

### Step 2: Create the GameOverUI Script

Create `Assets/Scripts/GameOverUI.cs`:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;
using TMPro;

public class GameOverUI : MonoBehaviour
{
    [Header("Display")]
    [Tooltip("Text that shows the final result (Win/Lose)")]
    public TextMeshProUGUI resultText;

    [Tooltip("Text that shows the final score")]
    public TextMeshProUGUI finalScoreText;

    [Header("Color")]
    [Tooltip("Color for the 'Win' state")]
    public Color winColor = new Color(0f, 1f, 0f); // Green

    [Tooltip("Color for the 'Lose' state")]
    public Color loseColor = new Color(1f, 0f, 0f); // Red

    void Start()
    {
        // Show the final score.
        if (GameManager.Instance != null)
        {
            finalScoreText.text = $"Final Score: {GameManager.Instance.Score}";

            // Display win or lose based on the GameManager's HasWon flag.
            if (GameManager.Instance.HasWon)
            {
                resultText.text = "You Win!";
                resultText.color = winColor;
            }
            else
            {
                resultText.text = "Game Over";
                resultText.color = loseColor;
            }
        }
        else
        {
            // Fallback: if GameManager is missing, show a neutral message.
            resultText.text = "Game Over";
            resultText.color = loseColor;
        }
    }

    // Called by the Play Again button.
    public void PlayAgain()
    {
        // Reset the game state and reload the game scene.
        if (GameManager.Instance != null)
        {
            GameManager.Instance.ResetGame();
        }
        else
        {
            // If the GameManager was somehow destroyed, just reload the scene.
            SceneManager.LoadScene("GameScene");
        }
    }

    // Called by the Main Menu button.
    public void ReturnToMainMenu()
    {
        SceneManager.LoadScene("MainMenu");
    }
}
```

> **Note:** The GameManager now tracks `HasWon`, so the Game Over screen correctly displays "You Win!" in green or "Game Over" in red. No manual adjustment needed.

### Step 3: Connecting the Buttons

Same process as the main menu:
1. Select `PlayAgainButton` → OnClick() → drag GameOverUI GameObject → select `GameOverUI → PlayAgain`.
2. Select `MainMenuButton` → OnClick() → drag GameOverUI GameObject → select `GameOverUI → ReturnToMainMenu`.

---

## 6.10 Building the Level

### Step 1: Create the Ground

1. Create a **Plane** (GameObject → 3D Object → Plane).
2. Name it `Ground`.
3. Scale it to `(10, 1, 10)` for a good-sized play area.
4. Add a **Box Collider** (for physics).
5. Set its **Layer** to `Ground`.
6. Apply a dark or neutral material.

### Step 2: Add Walls

1. Create 4 boxes around the ground to form walls.
2. Make them about 2 units high and 10 units wide each.
3. Add Box Colliders.
4. Set their **Layer** to `Ground`.

### Step 3: Place the Collectible Prefabs

1. Drag the `Crate` Prefab from the Project window into the scene 10 times.
2. Arrange them around the level so the player has to explore.
3. Make sure each crate's Tag is set to `Collectible`.

### Step 4: Add the Goal Zone

1. Create a large, flat **Cube** at the far end of the level.
2. Name it `GoalZone`.
3. Scale it to `(4, 0.1, 4)`.
4. Add a **Box Collider** — make sure **Is Trigger** is checked.
5. Set the **Tag** to `Goal`.
6. Apply a bright, distinct material (e.g., bright blue or gold).

### Step 5: Add Falling Block Obstacles (Optional)

1. Create a **Cube** prefab named `FallingBlock`.
2. Add a **Rigidbody** (non-kinematic) and a **Box Collider**.
3. Set the **Tag** to `FallingBlock`.
4. Create a script `FallingBlock.cs`:

```csharp
using UnityEngine;

public class FallingBlock : MonoBehaviour
{
    [Header("Falling Settings")]
    [Tooltip("How long until the block starts falling (after the player gets close)")]
    public float triggerDistance = 5f;

    [Tooltip("Fall speed")]
    public float fallSpeed = 10f;

    [Tooltip("Reset the block to its starting position after falling?")]
    public bool shouldRespawn = true;

    [Tooltip("Time to wait before respawning")]
    public float respawnDelay = 3f;

    private Rigidbody rb;
    private Vector3 startPosition;
    private bool isFalling;
    private bool isTriggered;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
        startPosition = transform.position;

        // Start with gravity disabled so the block hovers until triggered.
        rb.useGravity = false;
    }

    void Update()
    {
        // Check if the player is within trigger distance.
        GameObject player = GameObject.FindGameObjectWithTag("Player");
        if (player != null)
        {
            float distance = Vector3.Distance(transform.position, player.transform.position);
            if (distance < triggerDistance && !isTriggered)
            {
                isTriggered = true;
                // Enable gravity to start the fall.
                rb.useGravity = true;
            }
        }
    }

    void OnBecameInvisible()
    {
        // The block has fallen off-screen.
        if (shouldRespawn)
        {
            Invoke(nameof(Respawn), respawnDelay);
        }
    }

    void Respawn()
    {
        transform.position = startPosition;
        rb.useGravity = false;
        rb.velocity = Vector3.zero;
        rb.angularVelocity = Vector3.zero;
        isFalling = false;
        isTriggered = false;
    }
}
```

> **How it works:** The block hovers above the level. When the player walks near it, gravity kicks in and the block falls. After it falls off-screen, it respawns at its starting position after a delay. This creates a dynamic, repeating obstacle.

---

## 6.11 Adding the Camera

### Step 1: Create the CameraFollow Script

Create `Assets/Scripts/CameraFollow.cs`:

```csharp
using UnityEngine;

public class CameraFollow : MonoBehaviour
{
    [Header("Target")]
    [Tooltip("The Player GameObject this camera follows")]
    public Transform target;

    [Header("Offset")]
    [Tooltip("Distance behind and above the player")]
    public Vector3 offset = new Vector3(0, 5, -8);

    [Header("Smoothness")]
    [Tooltip("Higher = slower, smoother follow. Lower = snappier")]
    public float smoothing = 5f;

    [Header("Look-ahead")]
    [Tooltip("How far ahead the camera looks based on player velocity")]
    public float lookAheadDistance = 3f;

    private Vector3 velocity;
    private Vector3 desiredPosition;

    void Start()
    {
        // If no target is assigned in the Inspector, find the Player.
        if (target == null)
        {
            GameObject player = GameObject.FindGameObjectWithTag("Player");
            if (player != null)
                target = player.transform;
        }
    }

    void LateUpdate()
    {
        if (target == null) return;

        // Calculate the desired position: behind and above the player.
        desiredPosition = target.position + offset;

        // Smoothly move toward the desired position.
        // Lerp (linear interpolation) moves the camera a fraction of the way
        // each frame, creating a smooth, natural follow effect.
        transform.position = Vector3.Lerp(
            transform.position,
            desiredPosition,
            Time.deltaTime * smoothing
        );

        // Look at the player.
        transform.LookAt(target);
    }
}
```

> **Note:** Attach this script to the **Main Camera** and drag the Player GameObject into the `Target` slot in the Inspector.

### Step 2: Configure the Camera

1. Set the Main Camera's **Clear Flags** to `Solid Color`.
2. Set the **Background** to a pleasant sky color (e.g., light blue `#87CEEB`).
3. Set the **Field of View** to `60` for a natural perspective.

---

## 6.12 Adding the Pause Menu

### Step 1: Create the Pause Menu UI

In `GameScene`, under the existing Canvas, create:
1. A **Panel** (UI → Panel) named `PauseMenuPanel`.
2. Set its color to semi-transparent black (RGBA: 0, 0, 0, 150).
3. Make it fill the entire screen (set anchors to stretch, size delta to match canvas).
4. Create a `PauseText` (TextMeshPro, "PAUSED").
5. Create `ResumeButton` (Button, "Resume").
6. Create `MainMenuButton` (Button, "Main Menu").
7. Create `QuitButton` (Button, "Quit").
8. Set the `PauseMenuPanel` to **inactive** by default (uncheck the checkbox next to the GameObject name).

### Step 2: Create the PauseMenuUI Script

Create `Assets/Scripts/PauseMenuUI.cs`:

```csharp
using UnityEngine;
using UnityEngine.SceneManagement;

public class PauseMenuUI : MonoBehaviour
{
    // Reference to this panel.
    private GameObject pauseMenuPanel;

    // Whether the game is currently paused.
    public static bool IsPaused { get; private set; }

    void Start()
    {
        // Get the panel GameObject.
        pauseMenuPanel = gameObject;

        // Start with the pause menu hidden.
        pauseMenuPanel.SetActive(false);
    }

    void Update()
    {
        // Toggle pause when Escape is pressed.
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            TogglePause();
        }
    }

    public void TogglePause()
    {
        // Don't unpause during game over.
        if (GameManager.Instance != null && GameManager.Instance.IsGameOver)
            return;

        IsPaused = !IsPaused;

        // If paused: freeze time and show the panel.
        // If unpaused: resume time and hide the panel.
        Time.timeScale = IsPaused ? 0f : 1f;
        pauseMenuPanel.SetActive(IsPaused);
    }

    // Called by the Resume button.
    public void ResumeGame()
    {
        Time.timeScale = 1f;
        pauseMenuPanel.SetActive(false);
        IsPaused = false;
    }

    // Called by the Main Menu button.
    public void ReturnToMainMenu()
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene("MainMenu");
    }

    // Called by the Quit button.
    public void QuitGame()
    {
        #if UNITY_EDITOR
            UnityEditor.EditorApplication.isPlaying = false;
        #else
            Application.Quit();
        #endif
    }
}
```

> **Connecting the Pause Menu buttons:**
> - `ResumeButton` → `PauseMenuUI → ResumeGame`
> - `MainMenuButton` → `PauseMenuUI → ReturnToMainMenu`
> - `QuitButton` → `PauseMenuUI → QuitGame`

### Step 3: Connecting Pause to PlayerController

The pause guard has already been added to `PlayerController.cs` in the `Update()` method
(it checks `PauseMenuUI.IsPaused` and returns early if the game is paused).

No additional code is needed — just make sure the `PauseMenuUI` script is attached to a
GameObject in `GameScene`.

---

## 6.13 Testing Each System

Before connecting everything, test each system in isolation:

1. **Movement test:** Place the Player in an empty scene. Does it move with WASD? Does it jump with Space? Is the ground check working?
2. **Collectible test:** Place one crate in the scene. Does it rotate and bob? Does the score increase when the player touches it?
3. **HUD test:** Does the score text update? Does the health bar shrink when health drops?
4. **Camera test:** Does the camera follow the player smoothly?
5. **Menu test:** Does the Play button load the game scene? Does the Quit button quit?
6. **Pause test:** Does Escape pause the game? Does Resume unpause?
7. **Win/Lose test:** Does touching the goal trigger a win? Does taking 3 damage trigger game over?

> **Debug keys:** Remember the GameManager has debug keys:
> - `R` = Reset game
> - `W` = Force win
> - `L` = Force game over
>
> Use these to test UI screens without playing the full game every time.

---

## 6.14 Common Debugging Issues

| Problem | Solution |
|---------|----------|
| Player falls through the ground | Make sure the ground plane has a collider and the player's Rigidbody has gravity enabled. |
| The score doesn't update | Check that `GameManager.Instance` is not null and that the HUD reference is properly assigned in the Inspector. |
| The camera doesn't follow | Make sure the CameraFollow script is attached to the Main Camera and the `Target` slot is filled. |
| Collectibles don't trigger | Make sure the crate has a trigger collider (Is Trigger checked) and the correct Tag. |
| Pause doesn't work | Make sure the PauseMenuUI script is attached to a GameObject in the scene and the panel is set to inactive by default. |
| Scene doesn't load | Make sure all scenes are added to Build Settings (File → Build Settings). |
| HUD is empty | Check that the HUDManager's references are properly assigned in the Inspector. |
| GameManager is null | Make sure the GameManager is in the scene and has `DontDestroyOnLoad` called in `Awake()`. |

---

## 6.15 Phase 6 Checklist

- [ ] You created three scenes (MainMenu, GameScene, GameOverScene) and added them to Build Settings
- [ ] You built a playable level with ground, walls, crates, falling blocks, and a goal zone
- [ ] You created a player with movement and jump mechanics (PlayerController)
- [ ] You created a camera that follows the player (CameraFollow)
- [ ] You implemented a collectible system — crates disappear when touched (trigger collider + code)
- [ ] You created a GameManager that tracks score, health, and win/lose conditions
- [ ] You built a HUD that displays score and health, and updates in real-time
- [ ] You implemented a pause menu (Escape key freezes the game)
- [ ] You tested each system individually before connecting them
- [ ] You can play from start menu → gameplay → win/lose → back to menu without bugs
- [ ] The game feels fun to play (adjust speed, jump height, and difficulty to taste)

---

## What's Next: Phase 7

Now that you have a working game, you'll learn how to build and ship it — creating executable files and WebGL builds that you can share with others.

You'll go from "I built a game" to "I shipped a game."
