# Phase 3 — Physics & Interaction

**Duration:** 4–6 hours  
**Goal:** Make objects collide, bounce, fall, and respond to forces — and pick them up with the mouse.

---

## 3.1 Why Physics Matters

Physics in Unity is what makes interactions feel *real*. Without it, objects pass through each other and nothing ever bounces. With it, you can create rolling balls, falling crates, swinging doors, and anything that behaves like the physical world.

Think of physics in Unity as a simplified version of the physical world: gravity pulls things down, colliding objects bounce or stop, and forces push things around. It's not perfect — it's an approximation — but it's fast enough to run in real-time, 60 times per second.

---

## 3.2 Colliders — "What Does This Object Touch?"

A **Collider** is an invisible shape attached to a GameObject that defines its collision boundary. Think of it as the object's "hitbox." Without a collider, objects pass right through each other.

### Types of Colliders

| Collider | Shape | Best For | Performance |
|----------|-------|----------|-------------|
| **Box Collider** | Box | Crates, walls, buildings | ★★★★★ (fastest) |
| **Sphere Collider** | Sphere | Balls, characters, projectiles | ★★★★☆ |
| **Capsule Collider** | Capsule | Characters, pillars | ★★★★☆ |
| **Mesh Collider** | Exact mesh shape | Complex shapes (expensive) | ★☆☆☆☆ (slowest) |
| **Edge Collider** | Line segments | Platforms, terrain edges | ★★★☆☆ |
| **Terrain Collider** | Terrain surface | Ground, hills | ★★★☆☆ |

> **Recommendation:** Use primitive colliders (Box, Sphere, Capsule) whenever possible. They're fast. Only use Mesh Collider when you need exact collision with complex shapes.

### Adding a Collider

1. Select a GameObject in the Hierarchy.
2. In the Inspector, click **Add Component**.
3. Search for the collider type (e.g., "Box Collider").
4. Click **Add**.
5. Adjust the collider's size in the Inspector if it doesn't match the object.

> **Tip:** Unity often adds a collider automatically when you import a model (if you check "Generate Colliders" in the import settings). For complex models, this creates a Mesh Collider, which can be slow. Replace it with a primitive collider if performance is an issue.

---

## 3.3 Rigidbodies — "What Makes This Object Move with Physics?"

A **Rigidbody** is a component that makes a GameObject subject to physics. Without a Rigidbody, an object is "static" — it doesn't fall, bounce, or react to forces.

### Rigidbody Settings

| Setting | What it does |
|---------|-------------|
| **Mass** | How heavy the object is. Heavier objects push lighter objects more. |
| **Drag** | Air resistance. Higher = slower movement. 0 = no drag. |
| **Use Gravity** | Whether gravity pulls the object down. |
| **Is Kinematic** | If checked, the object doesn't respond to physics forces — you move it with code. |
| **Interpolate** | Reduces jitter by smoothing the object's position between physics frames. |
| **Collision Detection** | Controls how accurately collisions are detected (Discrete, Continuous, Continuous Dynamic). |

### When to Use a Rigidbody

| Use Case | Rigidbody? |
|----------|-----------|
| Player character | ✓ (but often uses a Character Controller instead — see below) |
| Falling crates | ✓ |
| Rolling ball | ✓ |
| Moving platform | Is Kinematic = ✓ |
| Static ground | No (needs a Collider but not a Rigidbody) |
| Door that swings open | ✓ (or use a HingeJoint) |

---

## 3.4 Physics Materials — "What Does This Surface Feel Like?"

A **Physic Material** controls how objects interact when they collide — how much they bounce and how much friction they have.

### Creating a Physic Material

1. Right-click in the Project window → **Create → Physic Material**.
2. Name it (e.g., "Bouncy", "Icy", "Rough").
3. Select it and adjust:

   | Setting | What it does |
   |---------|-------------|
   | **Dynamic Friction** | Resistance when the object is sliding |
   | **Static Friction** | Resistance to starting movement |
   | **Bounciness** | How much the object bounces (0 = no bounce, 1 = full bounce) |
   | **Friction Combine** | How friction is combined when two surfaces collide (Average, Multiply, Minimum, Maximum) |
   | **Bounce Combine** | How bounciness is combined (same options) |

### Assigning a Physic Material

1. Select a GameObject with a Collider.
2. In the Collider's Inspector, find the **Material** slot.
3. Drag your Physic Material into the slot.

### Example Materials

| Material | Friction | Bounciness | Use For |
|----------|----------|-----------|---------|
| **Rubber** | 0.8 | 0.5 | Bouncy balls, playground equipment |
| **Ice** | 0.1 | 0.1 | Ice-skating levels |
| **Rough** | 0.9 | 0.0 | Concrete, gravel |
| **Super Bouncy** | 0.1 | 0.9 | Bouncy castle, trampoline |

---

## 3.5 Collisions vs Triggers — The Key Distinction

This is one of the most important concepts in Unity physics:

| | **Collision** | **Trigger** |
|---|-------------|-------------|
| **What happens** | Objects physically bounce or stop | Objects pass through each other |
| **When to use** | Walls, floors, solid objects | Collectibles, damage zones, checkpoints |
| **Collider setting** | Is Trigger = ✗ | Is Trigger = ✓ |
| **Code method** | `OnCollisionEnter()` | `OnTriggerEnter()` |

### Collision Example

```csharp
void OnCollisionEnter(Collision collision)
{
    // Called when this object collides with another object (Is Trigger = false on both).
    Debug.Log("Hit: " + collision.gameObject.name);

    // Check what we hit
    if (collision.gameObject.CompareTag("Ground"))
    {
        Debug.Log("Landed on the ground!");
    }
}
```

### Trigger Example

```csharp
void OnTriggerEnter(Collider other)
{
    // Called when another object enters this trigger zone.
    Debug.Log("Entered trigger: " + other.gameObject.name);

    if (other.CompareTag("Collectible"))
    {
        Destroy(other.gameObject);  // Collect the item
    }
}
```

> **Important:** For `OnCollisionEnter` to fire, **both** objects must have colliders, and at least one must have a Rigidbody. For `OnTriggerEnter`, only one object needs to have "Is Trigger" checked, and at least one must have a Rigidbody.

---

## 3.6 Forces — Pushing and Pulling Objects

The **Rigidbody** component lets you apply forces to objects. This is how you make things move with physics.

### Common Force Methods

| Method | What it does |
|--------|-------------|
| `rb.AddForce(Vector3.up * 10f)` | Pushes the object upward with a continuous force |
| `rb.AddForce(Vector3.forward * 100f, ForceMode.Impulse)` | Instant push (like a punch) |
| `rb.AddForce(Vector3.forward * 10f, ForceMode.Force)` | Continuous force (like an engine) |
| `rb.AddForce(Vector3.forward * 10f, ForceMode.Acceleration)` | Force that ignores mass |
| `rb.AddForce(Vector3.forward * 10f, ForceMode.VelocityChange)` | Directly changes velocity, ignoring mass |
| `rb.velocity = new Vector3(5, 0, 0)` | Directly sets velocity (no force) |
| `rb.position = new Vector3(0, 5, 0)` | Directly sets position (teleports) |

### Force Modes — When to Use Each

| Mode | Analogy | Best For |
|------|---------|----------|
| **Force** | Pushing a car steadily | Engines, wind, gravity |
| **Impulse** | A punch or explosion | Jumping, shooting, kicks |
| **Acceleration** | A constant pull (like gravity) | Things that fall at the same rate |
| **VelocityChange** | Teleporting speed | Instant speed changes |

### Jumping with Physics

```csharp
void Jump()
{
    // Add an upward impulse (instant push).
    rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
}
```

### Moving with Forces (Instead of Direct Velocity)

```csharp
void Update()
{
    float horizontal = Input.GetAxis("Horizontal");

    // Apply a force to move the object.
    rb.AddForce(Vector3.right * horizontal * accelerationForce, ForceMode.Force);
}
```

> **Note:** Direct velocity (Method 3 from Phase 2) gives tighter, more responsive controls. Force-based movement feels more natural but is harder to control precisely. For character controllers, use velocity. For objects like balls or cars, use forces.

---

## 3.7 Joints — Connecting Objects

**Joints** connect two GameObjects and constrain their movement. Common types:

| Joint | What it does | Example |
|-------|-------------|---------|
| **Hinge Joint** | Rotates around an axis (like a door) | Doors, pendulums |
| **Spring Joint** | Connects with a springy force | Bungee cord, slingshot |
| **Fixed Joint** | Locks two objects together | Glued boxes, carried objects |
| **Character Joint** | Simulates a human-like joint (arm, leg) | Ragdolls |

### Creating a Hinge Joint

1. Select two GameObjects (e.g., a door and its frame).
2. Add a **Hinge Joint** to the door.
3. Set the **Anchor** to the door's pivot point.
4. Set the **Connected Body** to the frame's Rigidbody (or leave empty for a fixed anchor).
5. Press Play — the door swings open!

---

## 3.8 Project: Bouncy Ball

### What You'll Build

A ball that rolls on the ground, can jump, and collects items. This exercise combines colliders, rigidbodies, triggers, forces, and input.

### Step 1: Set Up the Scene

1. Create a ground plane (GameObject → 3D Object → Plane), scale to 20 × 1 × 20.
2. Create walls around the edges (cubes scaled to ~20 × 2 × 0.5), add Box Colliders.
3. Create a sphere for the ball (GameObject → 3D Object → Sphere), scale to 0.5.
4. Create 5 collectible items (small cubes or spheres, golden color), place them around the ground.

### Step 2: Configure the Ball

1. The ball already has a **Sphere Collider** — check **Is Trigger = false**.
2. Add a **Rigidbody**:
   - Mass: 1
   - Use Gravity: ✓
   - Freeze Rotation X and Z (so the ball doesn't tumble)
3. Create a Physic Material ("Bouncy" — bounciness: 0.5, friction: 0.3) and assign it to the ball's collider.

### Step 3: The Ball Controller

```csharp
using UnityEngine;

public class BouncyBall : MonoBehaviour
{
    [SerializeField] private float moveSpeed = 5f;
    [SerializeField] private float jumpForce = 7f;

    private Rigidbody rb;
    private bool isGrounded;

    [SerializeField] private float groundCheckRadius = 0.3f;
    [SerializeField] private LayerMask groundLayer;

    void Awake()
    {
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        // Ground check
        isGrounded = Physics.CheckSphere(transform.position, groundCheckRadius, groundLayer);

        // Movement
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");

        Vector3 movement = new Vector3(horizontal, 0f, vertical).normalized;
        rb.velocity = new Vector3(movement.x * moveSpeed, rb.velocity.y, movement.z * moveSpeed);

        // Jumping
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            rb.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
        }
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Collectible"))
        {
            Destroy(other.gameObject);
            Debug.Log("Collected!");
        }
    }
}
```

### Step 4: Test

1. Press Play.
2. Use WASD to roll the ball.
3. Press Space to jump.
4. Roll over the collectibles — they should disappear.
5. Walk into a wall — the ball should stop (or bounce slightly, depending on your Physic Material).

---

## 3.9 Mouse Pick-Up System — "Grab Things with the Mouse"

This system lets the player pick up objects with the mouse, move them around, and drop them.

### The Full Code

```csharp
using UnityEngine;

public class MousePickup : MonoBehaviour
{
    [SerializeField] private float pickupDistance = 5f;
    [SerializeField] private float dropHeight = 1f;
    [SerializeField] private LayerMask pickupableLayers;

    private GameObject heldObject;
    private Vector3 offset;
    private Rigidbody heldRigidbody;
    private bool isDragging;

    void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            // Try to pick up an object.
            PickUp();
        }

        if (Input.GetMouseButtonUp(0))
        {
            // Drop the held object.
            DropObject();
        }

        if (heldObject != null && isDragging)
        {
            // Move the held object to follow the mouse.
            Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
            Vector3 point = ray.origin + ray.direction * pickupDistance;

            // Add the offset so the object doesn't snap to the mouse center.
            heldObject.transform.position = point + offset;
        }
    }

    void PickUp()
    {
        // Cast a ray from the camera through the mouse position.
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);

        if (Physics.Raycast(ray, out RaycastHit hit, pickupDistance, pickupableLayers))
        {
            // Check if the hit object has a Rigidbody.
            Rigidbody rb = hit.collider.GetComponent<Rigidbody>();
            if (rb != null)
            {
                heldObject = hit.collider.gameObject;
                offset = hit.collider.transform.position - Camera.main.ScreenToWorldPoint(
                    new Vector3(Input.mousePosition.x, Input.mousePosition.y, pickupDistance)
                );
                heldRigidbody = rb;
                heldRigidbody.isKinematic = true; // Don't let physics affect the held object
                isDragging = true;

                Debug.Log($"Picked up: {heldObject.name}");
            }
        }
    }

    void DropObject()
    {
        if (heldObject != null)
        {
            heldRigidbody.isKinematic = false; // Let physics take over again

            // Optional: Add a small upward force when dropping.
            heldRigidbody.AddForce(Vector3.up * 2f, ForceMode.Impulse);

            heldObject = null;
            heldRigidbody = null;
            isDragging = false;

            Debug.Log("Dropped object.");
        }
    }
}
```

### How It Works — Step by Step

1. **Raycast from the mouse:** When you click, a ray is shot from the camera through the mouse position.
2. **Check for a Rigidbody:** If the ray hits an object with a Rigidbody, grab it.
3. **Set Is Kinematic:** This stops physics from affecting the object while it's held.
4. **Move with mouse:** The object follows the mouse position in 3D space.
5. **Drop on release:** Set Is Kinematic back to false, and the object falls with gravity again.

### Setting Up Layers for Pick-Up

1. Create a Layer called "Pickupable" (Edit → Project Settings → Tags and Layers).
2. Assign pickupable objects to this layer.
3. In the MousePickup script, set the **Pickupable Layers** field to "Pickupable."

---

## 3.10 Physics Settings — Reference

These settings are available in **Edit → Project Settings → Physics** (for 3D) or **Edit → Project Settings → Physics 2D** (for 2D).

| Setting | What it does |
|---------|-------------|
| **Gravity** | The default gravity vector. Default is (0, -9.81, 0). |
| **Default Contact Offset** | How close objects must be before collision is detected. Higher = more accurate but slower. |
| **Solver Iteration Count** | How many times physics calculations are refined per frame. Higher = more accurate but slower. |
| **Sleep Threshold** | Objects below this velocity stop simulating (go to sleep). Reduces CPU usage. |
| **Bounce Threshold** | Objects with relative velocity below this don't bounce. |

> **For beginners:** Don't change these unless you notice issues. The defaults are good for most games.

---

## 3.11 Time Scale — "Slow Motion and Pauses"

`Time.timeScale` controls the speed of everything time-dependent in Unity: animations, physics, coroutines, `Time.deltaTime`.

### Examples

```csharp
// Slow motion
Time.timeScale = 0.5f;  // Everything runs at half speed

// Double speed
Time.timeScale = 2f;

// Reset to normal
Time.timeScale = 1f;
```

> **Warning:** `Time.timeScale` affects `Time.deltaTime`. When time is slowed, physics and animations slow too. To make UI update normally during slow-motion, use `Time.unscaledDeltaTime` instead.

```csharp
// This UI counter still updates at normal speed during slow motion:
float elapsed = 0f;
void Update()
{
    elapsed += Time.unscaledDeltaTime;
    // ...
}
```

---

## 3.12 Common Beginner Mistakes

1. **Forgetting to add a Rigidbody.** Colliders alone don't make objects move with physics. At least one object in a collision must have a Rigidbody.
2. **Using Mesh Collider on moving objects.** Mesh Colliders are slow. Use primitive colliders for moving objects.
3. **Not setting the Ground Layer.** If your ground check doesn't work, make sure the ground plane is on the correct layer.
4. **Not using IsTrigger for collectibles.** If the player walks through a collectible and it doesn't disappear, check that the collider has Is Trigger checked.
5. **Applying forces in Update instead of FixedUpdate.** Forces should be applied in `FixedUpdate()` for consistent physics behavior.
6. **Making the player a Rigidbody without freezing rotation.** The player will tip over on slopes. Freeze rotation on X and Z.

---

## 3.13 Phase 3 Checklist

- [ ] You added a Collider to an object
- [ ] You added a Rigidbody and saw gravity affect it
- [ ] You created a Physic Material and assigned it to a Collider
- [ ] You created a Trigger zone and detected entry/exit
- [ ] You applied force to a Rigidbody with `AddForce()`
- [ ] You built the Bouncy Ball project (roll, jump, collect)
- [ ] You tagged objects and used `CompareTag()` in code
- [ ] You implemented a basic mouse pick-up system
- [ ] You understand the difference between kinematic and non-kinematic Rigidbodies
- [ ] You understand `Time.timeScale` and its effects

---

## What's Next: Phase 4

Now that your objects can interact physically, you'll learn to animate them — blending between different motion states, triggering animations from code, and creating lifelike movement.

You'll go from "I built a physics system" to "I built a living world."
