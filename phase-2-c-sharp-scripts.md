# Phase 2 — C# Scripts: The Bare Minimum

**Duration:** 5–8 hours  
**Goal:** Write simple C# scripts that make objects move, react to input, and communicate with each other.

---

## 2.1 Why Learn C#?

C# is Unity's native language. You don't need to be a programmer — you just need to understand the *patterns* Unity uses. Think of C# in Unity as a set of "instructions you write once and Unity calls for you" rather than a program you run from start to finish.

### The Key Insight

In a normal C# program, you write a `Main()` function and the computer executes it top-to-bottom. In Unity, you write **methods with special names** (like `Update()`, `Start()`) and Unity calls them for you at the right time.

---

## 2.2 Your First Script: Make Something Move

### Creating and Attaching a Script

1. In the **Project** window, go to `Assets/Scripts/` (create this folder if it doesn't exist).
2. Right-click → **Create → C# Script**.
3. Name it `Spin`.
4. **Drag and drop** this script onto a GameObject in the Hierarchy (e.g., a cube).
5. The script appears in the Inspector as a component.

### The Code

Open the script (double-click it) and replace everything with:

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
        // transform gives access to this GameObject's Transform component.
        // Rotate(x, y, z) rotates the object by those many degrees.
        // Time.deltaTime is the time (in seconds) since the last frame.
        // Multiplying by deltaTime makes rotation smooth regardless of frame rate.
        transform.Rotate(0, speed * Time.deltaTime, 0);
    }
}
```

Save the file. Go back to Unity, select the cube, and change the **Speed** value in the Inspector. Press Play. The cube rotates.

### Line-by-Line Breakdown

| Line | What it does | Why it matters |
|------|-------------|----------------|
| `using UnityEngine;` | Imports Unity's core API | Without this, you can't use Unity classes like `Transform` or `Vector3` |
| `public class Spin : MonoBehaviour` | Defines a new script type | All Unity scripts must inherit from `MonoBehaviour` |
| `public float speed = 90f;` | A configurable number | `public` makes it visible in the Inspector. The `f` means "float" (decimal number) |
| `void Update()` | Called 60–144 times per second (once per frame) | This is your "every frame" loop |
| `Time.deltaTime` | Seconds since the last frame | Makes movement frame-rate independent |
| `transform.Rotate(...)` | Rotates the object | `transform` is shorthand for "this GameObject's Transform component" |

---

## 2.3 The Unity Script Lifecycle

Every script has a life cycle of methods Unity calls for you:

| Method | When it runs | What it's for |
|--------|-------------|---------------|
| `Awake()` | Once, when the script loads | Initialize variables, find references |
| `Start()` | Once, before the first Update | Set up anything that depends on other objects |
| `Update()` | Every frame (60–144+ times/sec) | Handle input, move things, check conditions |
| `FixedUpdate()` | Every physics frame (~50 times/sec) | Apply forces, read physics state |
| `OnDestroy()` | When the object is destroyed | Clean up, save data |

```csharp
using UnityEngine;

public class LifecycleDemo : MonoBehaviour
{
    void Awake()
    {
        // Runs FIRST. Use for setup that doesn't depend on other objects.
        Debug.Log("Awake: Script has loaded.");
    }

    void Start()
    {
        // Runs SECOND, before any Update().
        // Safe to reference other GameObjects here.
        Debug.Log("Start: Ready to go.");
    }

    void Update()
    {
        // Runs EVERY frame.
        // Do input checks and movement here.
    }

    void FixedUpdate()
    {
        // Runs on a fixed schedule (physics timestep).
        // Use this when applying forces to Rigidbodies.
    }

    void OnDestroy()
    {
        // Runs when this GameObject is destroyed.
        Debug.Log("OnDestroy: Goodbye!");
    }
}
```

> **Common mistake:** Putting movement logic in `FixedUpdate` when it should be in `Update`. Only put physics-related code (forces, velocity) in `FixedUpdate`. Everything else goes in `Update`.

---

## 2.4 Variables: Making Your Script Configurable

There are two ways to expose variables to the Inspector:

### `public` — Always Visible
```csharp
public float speed = 5f;  // Always appears in the Inspector
```

### `[SerializeField] private` — Hidden from other scripts, visible in Inspector
```csharp
[SerializeField] private float speed = 5f;  // Only visible in Inspector, not from other scripts
```

### Why the distinction?
- `public` variables can be read and changed by **any** other script.
- `[SerializeField] private` variables can only be changed in the Inspector. This is a safer, more controlled approach.

**Recommendation:** Use `[SerializeField] private` for most variables. Only use `public` when you genuinely need other scripts to access the value directly.

---

## 2.5 Making Things Move

There are three main ways to move objects in Unity:

### Method 1: `transform.Translate()` — Direct Position Change
```csharp
void Update()
{
    // Move forward 1 unit per second.
    transform.Translate(Vector3.forward * Time.deltaTime);
}
```
**Best for:** Simple movement where you don't need physics (e.g., a floating platform).

### Method 2: `Rigidbody.velocity` — Physics-Based Movement
```csharp
Rigidbody rb;

void Awake()
{
    rb = GetComponent<Rigidbody>();
}

void Update()
{
    float horizontal = Input.GetAxis("Horizontal");
    rb.velocity = new Vector3(horizontal * 5f, rb.velocity.y, 0);
}
```
**Best for:** Characters, vehicles, anything affected by gravity.

### Method 3: `Rigidbody.AddForce()` — Apply a Push
```csharp
Rigidbody rb;

void Awake()
{
    rb = GetComponent<Rigidbody>();
}

void Update()
{
    // Apply an impulse (instant push)
    rb.AddForce(Vector3.up * 10f, ForceMode.Impulse);
}
```
**Best for:** Jumping, shooting, explosions.

---

## 2.6 Player Movement: The Full Script

This script combines movement + jumping. It's the foundation for any character controller.

```csharp
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    [SerializeField] private float moveSpeed = 5f;
    [SerializeField] private float jumpForce = 7f;

    private Rigidbody rb;
    private bool isGrounded;

    // Distance to check for "ground" beneath the player.
    [SerializeField] private float groundCheckRadius = 0.3f;
    [SerializeField] private float groundCheckDistance = 0.4f;
    [SerializeField] private LayerMask groundLayer;

    void Awake()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        // --- Ground Check ---
        // Cast a sphere downward from the player's feet.
        // If it hits something on the Ground layer, we're grounded.
        isGrounded = Physics.CheckSphere(
            transform.position,
            groundCheckRadius,
            groundLayer
        );

        // --- Movement ---
        float horizontal = Input.GetAxis("Horizontal");  // A/D or Left/Right
        float vertical = Input.GetAxis("Vertical");      // W/S or Up/Down

        // Create a movement direction.
        Vector3 movement = new Vector3(horizontal, 0f, vertical).normalized;

        // Apply movement as velocity.
        rb.velocity = new Vector3(
            movement.x * moveSpeed,
            rb.velocity.y,
            movement.z * moveSpeed
        );

        // --- Jumping ---
        // Only jump if Space is pressed AND the player is on the ground.
        // GetKeyDown (not GetAxis) ensures the jump triggers once per press.
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            Jump();
        }
    }

    void Jump()
    {
        // Apply an upward impulse force.
        // ForceMode.Impulse means "instant push" rather than a sustained force.
        rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
    }
}
```

### How to Set This Up

1. Create a **Capsule** (GameObject → 3D Object → Capsule).
2. Name it `Player`.
3. Add a **Rigidbody** component.
4. Freeze rotation on X and Z (so it doesn't tip over).
5. Create a Layer called `Ground` (Edit → Project Settings → Tags and Layers → + Layer).
6. Select your ground plane and set its Layer to `Ground`.
7. Attach the `PlayerMovement` script.
8. In the Inspector, drag the `Ground` layer into the **Ground Layer** field.
9. Press Play. Move with WASD, jump with Space.

> **Note on Input:** This course uses Unity's legacy Input Manager (`Input.GetAxis`, `Input.GetKeyDown`) throughout all phases. It requires zero setup, works out of the box, and is perfectly adequate for everything this course teaches. The modern Input System is more powerful (gamepad support, input rebinding, actions-as-data) but requires installing a package, creating input action assets, and learning a completely different API — topics better suited for an advanced follow-up course.

---

## 2.7 Raycasting: Detecting What the Player Clicks

A **raycast** is an invisible line shot from a point in a direction. If it hits something, you know what you hit. This is the foundation of shooting games, point-and-click interfaces, and the "pick up" mechanic.

### The Full Code

```csharp
using UnityEngine;

public class Clicker : MonoBehaviour
{
    [SerializeField] private float raycastDistance = 100f;

    void Update()
    {
        // Only fire when the left mouse button is clicked.
        if (Input.GetMouseButtonDown(0))
        {
            // Get the camera's ray (a line from the camera through the mouse position on screen).
            Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);

            // RaycastHit stores information about what the ray hit.
            if (Physics.Raycast(ray, out RaycastHit hit, raycastDistance))
            {
                // hit.collider is the Collider of whatever was hit.
                // hit.transform is the Transform of the GameObject that was hit.

                Debug.Log($"Hit: {hit.transform.name}");

                // Example: Destroy the object you clicked on.
                // Destroy(hit.collider.gameObject);
            }
            else
            {
                // The ray didn't hit anything within range.
                Debug.Log("Nothing hit.");
            }
        }
    }
}
```

### How It Works — Step by Step

1. `Input.GetMouseButtonDown(0)` — Returns `true` on the exact frame the left mouse button is pressed.
2. `Camera.main.ScreenPointToRay(Input.mousePosition)` — Creates a ray from the Main Camera, passing through the mouse's screen position.
3. `Physics.Raycast(...)` — Shoots the ray forward. If it hits something, it returns `true` and fills the `hit` variable with details.
4. `hit.transform.name` — The name of the GameObject that was hit.

> **Tip:** In the Scene view, you can visualize the ray by enabling "Gizmos" in the top-right of the Scene view and adding this to your script:
> ```csharp
> void OnDrawGizmosSelected()
> {
>     Gizmos.DrawRay(transform.position, transform.forward * 10f);
> }
> ```

---

## 2.8 Making Scripts Talk to Each Other

Scripts rarely work alone. Here are three ways one script can talk to another:

### Method 1: `GetComponent<T>()`

```csharp
public class ScoreReporter : MonoBehaviour
{
    void Update()
    {
        // Find the ScoreTracker script on the same GameObject.
        ScoreTracker st = GetComponent<ScoreTracker>();

        if (st != null)
        {
            // Read the score.
            Debug.Log("My score: " + st.score);

            // Call a method on the other script.
            st.AddScore(5);
        }
    }
}
```

### Method 2: Static Reference (Singleton Pattern)

```csharp
public class ScoreTracker : MonoBehaviour
{
    // A static reference that any script can access.
    public static ScoreTracker Instance;

    public int score = 0;

    void Awake()
    {
        // Ensure there's only one ScoreTracker.
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }
        Instance = this;
    }

    public void AddScore(int amount)
    {
        score += amount;
        Debug.Log($"Score is now: {score}");
    }
}

// Anywhere in the game:
// ScoreTracker.Instance.AddScore(10);
```

### Method 3: Tags + `FindGameObjectWithTag()`

```csharp
// Find any GameObject with the tag "ScoreTracker".
GameObject tracker = GameObject.FindGameObjectWithTag("ScoreTracker");
if (tracker != null)
{
    ScoreTracker st = tracker.GetComponent<ScoreTracker>();
    st.AddScore(1);
}
```

### Method 4: Public References in the Inspector (Simplest)

```csharp
public class Player : MonoBehaviour
{
    [SerializeField] private ScoreTracker scoreTracker;

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Coin"))
        {
            // scoreTracker is already assigned in the Inspector.
            scoreTracker.AddScore(1);
            Destroy(other.gameObject);
        }
    }
}
```

**Which to use?** For beginners, Method 4 (Inspector references) is the easiest. As your project grows, Method 2 (Singletons) becomes more convenient.

---

## 2.9 Coroutines: Doing Something After a Delay

A **coroutine** is a method that can pause itself mid-execution and resume later. Think of it as "start this, wait X seconds, then continue."

```csharp
using System.Collections;  // Required for IEnumerator

public class DelayedAction : MonoBehaviour
{
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.Space))
        {
            // Start a coroutine — it runs independently of Update().
            StartCoroutine(DoDelayedThing());
        }
    }

    IEnumerator DoDelayedThing()
    {
        Debug.Log("Action starting...");

        // Wait 2 seconds.
        // yield return null = wait one frame.
        // yield return new WaitForSeconds(2f) = wait 2 seconds.
        yield return new WaitForSeconds(2f);

        Debug.Log("Two seconds have passed!");

        // Wait another 1 second.
        yield return new WaitForSeconds(1f);

        Debug.Log("Three seconds total!");
    }
}
```

### Why Coroutines?
- They let you write sequential code that spans multiple frames.
- You don't need to track timers manually in `Update()`.
- You can cancel them with `StopCoroutine()`.

> **Note:** Coroutines are only available on `MonoBehaviour` classes (which is all Unity scripts). They run on the main thread, so don't put heavy calculations inside them.

---

## 2.10 Debugging: Talking to Yourself

Unity's Console is your best friend. Here's how to use it:

### `Debug.Log()` — Print a Message
```csharp
Debug.Log("Player is at position: " + transform.position);
```
The message appears in the **Console** window (Window → General → Console). It's color-coded: blue for normal, yellow for warnings, red for errors.

### `Debug.LogWarning()` — Print a Warning
```csharp
if (speed > 100f)
{
    Debug.LogWarning($"Speed is unusually high: {speed}");
}
```

### `Debug.LogError()` — Print an Error
```csharp
if (target == null)
{
    Debug.LogError("Target is null! Something went wrong.");
    return;  // Stop executing the rest of the method
}
```

### `Debug.Break()` — Pause the Editor
```csharp
Debug.Break();  // Freezes the editor at the current frame — useful for inspecting state
```

### `Debug.DrawLine()` — Visualize in Scene View
```csharp
// Draws a red line from point A to point B (visible in Scene view while playing).
Debug.DrawLine(transform.position, transform.position + transform.forward * 10f, Color.red);
```

---

## 2.11 Project: Clickable Collection

### What You'll Build
A simple scene with floating objects that respond to clicks.

### Step 1: Set Up the Scene
1. Create a new scene called `ClickableCollection`.
2. Create a ground plane (GameObject → 3D Object → Plane).
3. Create 5–10 floating objects:
   - For each: Create a primitive (cube, sphere, cone).
   - Give each a different material so they're visually distinct.
   - Position them at various heights above the ground (y = 1 to y = 5).
   - Add a **Rigidbody** to each and check **Is Kinematic** (so they don't fall).
   - Create a script called `Clickable` and attach it to each one.

### Step 2: The `Clickable` Script

```csharp
using UnityEngine;

public class Clickable : MonoBehaviour
{
    [SerializeField] private Color hoverColor = new Color(1f, 0.8f, 0f);
    [SerializeField] private Color clickedColor = new Color(0f, 1f, 0f);

    private Renderer myRenderer;
    private Color originalColor;

    void Awake()
    {
        myRenderer = GetComponent<Renderer>();
        originalColor = myRenderer.material.color;
    }

    void OnMouseEnter()
    {
        // Highlight when the mouse hovers over this object.
        myRenderer.material.color = hoverColor;
    }

    void OnMouseExit()
    {
        // Reset color when the mouse leaves.
        myRenderer.material.color = originalColor;
    }

    void OnMouseDown()
    {
        // When clicked:
        // 1. Change color.
        myRenderer.material.color = clickedColor;

        // 2. Log a message.
        Debug.Log($"Clicked: {gameObject.name}");

        // 3. Add to score.
        ScoreTracker.Instance?.AddScore(1);

        // 4. Destroy after a short delay (so the player sees the color change).
        Destroy(gameObject, 0.5f);
    }
}
```

### Step 3: The `ScoreTracker` Script

```csharp
using UnityEngine;

public class ScoreTracker : MonoBehaviour
{
    public static ScoreTracker Instance;

    public int score = 0;

    void Awake()
    {
        if (Instance != null && Instance != this)
        {
            Destroy(gameObject);
            return;
        }
        Instance = this;
    }

    public void AddScore(int amount)
    {
        score += amount;
        Debug.Log($"Score: {score}");
    }

    public void ResetScore()
    {
        score = 0;
        Debug.Log("Score reset.");
    }
}
```

### Step 4: Test
1. Press Play.
2. Hover over objects — they should highlight.
3. Click objects — they should turn green, log to Console, and disappear.
4. Watch the score increase in the Console.

---

## 2.12 Common Beginner Mistakes

1. **Forgetting `Time.deltaTime`.** Without it, movement speed depends on frame rate. On a fast computer, objects move faster; on a slow one, they move slower. `deltaTime` normalizes this.
2. **Not checking for null.** `GetComponent<T>()` returns `null` if the component doesn't exist. Always check before using it.
3. **Using `Update()` for physics.** Force application should go in `FixedUpdate()`. Movement velocity is fine in `Update()`.
4. **Naming scripts the same as classes.** The class name and file name must match. If your file is `Spin.cs`, the class must be `public class Spin`.
5. **Not saving scripts.** After editing a script in the code editor, save the file (Ctrl+S / Cmd+S). Unity will compile it. If there's an error, it shows in the Console.
6. **Putting logic in `Awake()` that depends on other objects.** `Awake()` runs before `Start()`, so other objects might not be ready. Use `Start()` for inter-object setup.

---

## 2.13 Phase 2 Checklist

- [ ] You created a C# script and attached it to a GameObject
- [ ] You made an object move with `transform.Translate()`
- [ ] You made an object respond to keyboard input (WASD + Space jump)
- [ ] You used `Raycast` to detect what the player clicked
- [ ] You made public variables appear in the Inspector
- [ ] You understood the script lifecycle (`Awake`, `Start`, `Update`, `OnDestroy`)
- [ ] You communicated between scripts (`GetComponent`, method calls, Inspector references)
- [ ] You used tags and `CompareTag()` in code
- [ ] You wrote a coroutine that waits and then does something
- [ ] You understood object pooling conceptually (optional but recommended)
- [ ] You used `Debug.Log`, `Debug.LogWarning`, and `Debug.LogError`
- [ ] You completed the Clickable Collection project

---

## What's Next: Phase 3

Now that your objects can move and respond, you'll learn to make them *interact physically* — colliding, bouncing, and being affected by gravity. This is where things start feeling "real."

You'll go from "I made a cube rotate" to "I built a physics system."