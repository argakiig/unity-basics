# Phase 4 — Animation & States

**Duration:** 4–6 hours  
**Goal:** Import and play animations from Blender, blend between states, and control animation from code.

---

## 4.1 Why Animation in Unity Is Different

In Blender, you animate objects directly on the timeline. In Unity, animations are **states** that can be **blended** and **triggered by code**. This is more flexible — an object can smoothly transition from walking to running to idle based on player input, rather than playing a pre-set sequence.

Think of it this way: in Blender, you're painting a movie frame by frame. In Unity, you're directing a stage play — the animator is an actor on stage, and the AnimatorController is the director who decides when the actor should walk, run, or stand still.

---

## 4.2 Animators & AnimatorControllers

### What Is an Animator?

An **Animator** is a component attached to a GameObject that controls animation states. It's like Blender's Action Editor but more powerful — it can blend between multiple animations and respond to code.

### What Is an AnimatorController?

An **AnimatorController** is a file that defines *which* animations play and *how* they transition between each other. Think of it as a flowchart for animation states.

### Creating an AnimatorController

1. In the Project window, go to `Assets/Animations/` (create it if needed).
2. Right-click → **Create → Animator Controller**.
3. Name it (e.g., `PlayerAnimator`).
4. Double-click the controller to open the **Animator** window.

### The Animator Window

The Animator window shows a graph of animation states and transitions:

- **State:** An animation clip (e.g., "Idle", "Walk", "Run"). Each state is a box showing the animation name.
- **Transition:** An arrow between states, with conditions (parameters) that trigger the switch.
- **Entry:** The starting state (green arrow) — the animation that plays when the Animator first activates.
- **Any State:** A special state that can transition to any other state (useful for interrupts like getting hit).
- **State Machine Behaviours:** Scripts that run when entering/exiting a state.

### Setting the Default State

The state with the green entry arrow is the default — the animation that plays when the game starts. Right-click on the state you want as default and select **Set Transition**.

---

## 4.3 Importing Animations from Blender

### Exporting Animations

1. In Blender, open your scene with the animated object.
2. Select the object and go to the **Dope Sheet** or **Action Editor**.
3. Make sure your animation is selected in the Action Editor.
4. Go to **File → Export → FBX (.fbx)**.
5. In the export settings:

   | Setting | Value |
   |---------|-------|
   | Apply Scalings | FBX All |
   | Forward | -F Forward |
   | Up | Y Up |
   | Include → Armatures | ✓ (if exporting a character) |
   | Include → Animations | ✓ |
   | Include → Shapes | Optional |
   | Apply Unit | Checked |
   | Selection Only | Checked |
   | **Bake Animation** | ✓ |
   | **Resample Animation** | ✓ |
   | Sample Rate | 30 or 60 (match your Blender timeline) |

6. Save the `.fbx` file.

### Importing into Unity

1. Drag the `.fbx` file into the `Assets/Animations/` folder.
2. Select the imported file and check the **Inspector**:

   | Setting | Recommended |
   |---------|-------------|
   | Rigid Body | Static (unless the model moves) |
   | Animate | ✓ (this is where animation data appears) |
   | Animations | You should see your animation listed here |
   | Import BlendShapes | Optional |
   | Import Cameras | No |
   | Import Lights | No |

3. Under the **Animations** tab in the Inspector:
   - You'll see each animation clip listed with its name, start frame, end frame, and **Loop Time**.
   - Check **Loop Time** for animations that should repeat (idle, walk cycle).
   - Uncheck **Loop Time** for one-shot animations (jump, attack, die).

---

## 4.4 Setting Up the Animator

### Step 1: Attach the Animator Component

1. Select your GameObject (the character or animated object).
2. In the Inspector, click **Add Component**.
3. Search for **Animator** and add it.
4. In the Animator component's **Controller** slot, drag your AnimatorController file.

### Step 2: Add Animation Clips to the Animator

1. Open the Animator window (Window → Animation → Animator).
2. Drag animation clips from the Project window into the Animator window.
3. Each clip becomes a **State** (a box with the animation name).

### Step 3: Create Transitions

1. Right-click on a state → **Make Transition** → click on another state.
2. An arrow appears between the states — this is a **transition**.
3. Click the arrow to configure it in the Inspector:

   | Setting | What it does |
   |---------|-------------|
   | Has Exit Time | If checked, the animation plays to the end before transitioning |
   | Exit Time | How long (in seconds) to wait before transitioning (if Has Exit Time is on) |
   | Duration | How long the transition takes (blending time between animations) |
   | Conditions | Parameters that must be true for the transition to trigger |

---

## 4.5 Animator Parameters — Controlling Transitions with Code

**Parameters** are variables that the Animator watches to decide which transition to fire. They are set in the **Parameters** tab (left side of the Animator window).

### Types of Parameters

| Parameter Type | What it holds | Best For |
|---------------|--------------|----------|
| **Float** | Decimal number (e.g., 0.0, 1.5, 3.2) | Speed-based blending (idle → walk → run) |
| **Int** | Whole number (e.g., 0, 1, 2) | State selection (0 = idle, 1 = walk, 2 = run) |
| **Bool** | True or false | On/off states (isJumping, isAttacking) |
| **Trigger** | Fires once, then resets | One-shot events (hit, die, collect) |

### Creating Parameters

1. In the Animator window, click the **Parameters** tab (left side).
2. Click the **+** button next to the parameter type you want.
3. Name it (e.g., `isJumping`, `speed`, `attackTrigger`).

### Using Parameters in Transitions

1. Click on a transition arrow.
2. In the Inspector, scroll to **Conditions**.
3. Click **+** to add a condition.
4. Select the parameter from the dropdown.
5. Set the condition (e.g., `isJumping = true`, or `speed > 0.1`).

> **Tip:** Use **Has Exit Time = false** for transitions that should happen instantly (like jumping). Use **Has Exit Time = true** for transitions that should wait for the animation to finish (like idle → walk).

---

## 4.6 Controlling Animations from Code

### Setting Parameters via C#

```csharp
using UnityEngine;

public class AnimatorController : MonoBehaviour
{
    private Animator animator;

    void Awake()
    {
        // Get the Animator component on this GameObject.
        animator = GetComponent<Animator>();
    }

    void Update()
    {
        // --- Float: Speed ---
        // Set a float parameter. The Animator uses this to decide which transition to fire.
        float speed = 5f; // example value
        animator.SetFloat("speed", speed);

        // --- Bool: isJumping ---
        // Set a boolean parameter.
        animator.SetBool("isJumping", true);  // or false

        // --- Trigger: hitTrigger ---
        // Triggers fire once, then reset automatically.
        // Use this for one-shot events like getting hit.
        animator.SetTrigger("hitTrigger");

        // --- Int: state ---
        // Set an integer parameter.
        animator.SetInt("state", 1); // 0 = idle, 1 = walk, 2 = run
    }
}
```

### Reading Animation State

```csharp
void Update()
{
    // Check if the current state is "Jump"
    if (animator.GetCurrentAnimatorStateInfo(0).IsName("Jump"))
    {
        Debug.Log("The player is currently jumping!");
    }

    // Get the hash of a state name (faster than string comparison)
    int jumpStateHash = Animator.StringToHash("Jump");
    if (animator.GetCurrentAnimatorStateInfo(0).IsName(jumpStateHash))
    {
        // Same as above, but slightly more efficient
    }
}
```

### Common Animator Methods

| Method | What it does |
|--------|-------------|
| `animator.SetFloat("speed", value)` | Sets a float parameter |
| `animator.SetBool("isJumping", value)` | Sets a bool parameter |
| `animator.SetTrigger("hitTrigger")` | Fires a trigger (fires once, then resets) |
| `animator.SetInt("state", value)` | Sets an int parameter |
| `animator.ResetTrigger("hitTrigger")` | Manually resets a trigger |
| `animator.Play("Jump")` | Forces the animation to "Jump" (bypasses transitions) |
| `animator.Play("Jump", layerIndex)` | Forces animation on a specific layer |
| `animator.CrossFade("Run", 0.5f)` | Smoothly fades to "Run" over 0.5 seconds |
| `animator.SetLayerWeight(1, 0.5f)` | Sets the weight of a layer (0 = off, 1 = full) |

---

## 4.7 Animation Events

An **Animation Event** is a marker placed on an animation clip that calls a C# method at a specific time. This lets the animation itself trigger game logic.

### Use Cases
- A footstep sound plays exactly when the foot hits the ground.
- A projectile spawns at the exact moment the weapon fires.
- A character performs an attack animation and deals damage at the peak of the swing.

### Setting Up an Animation Event

1. Open the **Animation** window (Window → Animation → Animation).
2. Select your GameObject and click **Create** (or open an existing animation).
3. Scrub the timeline to the frame where you want the event.
4. Click the **Add Event** button (a small clock icon in the Animation window toolbar).
5. A red diamond marker appears on the timeline.
6. Select the event marker and in the Inspector, set:
   - **Function:** The name of the C# method to call (it will auto-complete if the method exists).
   - **Float Parameter, Int Parameter, String Parameter, Object Parameter:** Optional values to pass to the method.

### The C# Method

```csharp
using UnityEngine;

public class AnimationEventHandler : MonoBehaviour
{
    // This method will be called by an animation event.
    // It can have no parameters, or match the event's parameters.
    public void OnFootstep()
    {
        // Play a footstep sound.
        AudioSource audio = GetComponent<AudioSource>();
        if (audio != null)
            audio.Play();

        Debug.Log("Footstep!");
    }

    public void OnAttack()
    {
        Debug.Log("Attack!");
        // Deal damage, spawn particles, etc.
    }

    // Methods with parameters:
    public void OnSpawnProjectile(string projectileName)
    {
        Debug.Log($"Spawning: {projectileName}");
    }
}
```

> **Important:** The method must be **public** and on a script attached to the same GameObject that has the Animator.

---

## 4.8 Blend Trees — Smooth Transitions Between Animations

A **Blend Tree** lets you smoothly blend between multiple animations based on a single parameter (usually speed or direction). This is how character controllers transition from idle to walk to run naturally.

### Creating a Blend Tree

1. In the Animator window, right-click → **Create State** → **From New Blend Tree**.
2. Name it (e.g., "Locomotion").
3. Double-click the Blend Tree state to open it.
4. In the Blend Tree Inspector:

   | Setting | What it does |
   |---------|-------------|
   | Blend Parameter | The parameter that controls blending (e.g., "speed") |
   | Blend Type | 1D (one parameter), 2D Simple Directional, or 2D Freeform Directional |
   | Motion Threshold | Minimum value before the next animation plays |

5. Click the **+** button to add animation clips.
6. For each clip, set:
   - The animation clip.
   - The **Threshold** value (the parameter value at which this animation plays).

### Example: Idle → Walk → Run (1D Blend Tree)

| Clip | Threshold |
|------|----------|
| Idle | 0 |
| Walk | 2 |
| Run | 5 |

When the `speed` parameter is 0, the character is idle. At 2, they walk. At 5, they run. Between these values, the animation blends smoothly.

### Setting Up the Blend Tree Transition

1. Create a transition from the default state (idle) to the Blend Tree.
2. Set the condition: `speed > 0` (or whatever value triggers movement).
3. Create a transition from the Blend Tree back to the default state.
4. Set the condition: `speed < 0.1` (a small threshold to prevent flickering).

---

## 4.9 Project: Character Animation Controller

### What You'll Build

A simple character (a capsule or imported model) with four states: Idle, Walk, Run, and Jump. The character transitions smoothly based on movement.

### Step 1: Set Up the GameObject

1. Create a **Capsule** (GameObject → 3D Object → Capsule).
2. Name it `Player`.
3. Add an **Animator** component.
4. Create an **AnimatorController** called `PlayerAnimator` and assign it.

### Step 2: Import or Create Animations

If you have Blender animations:
1. Import your character's animations (Idle, Walk, Run, Jump) as FBX files.
2. Assign them to the Animator states.

If you don't have animations, use Unity's built-in animations:
1. Create a new animation clip (right-click in Project → Create → Animation).
2. Name it `Idle`, record the capsule in a stationary pose.
3. Create `Walk`, `Run`, and `Jump` clips similarly.

### Step 3: Build the Animator

1. **Idle** → default state.
2. **Walk** and **Run** inside a **Blend Tree** (controlled by `speed`).
3. **Jump** as a separate state (triggered by `isJumping` bool).

### Transitions:

```
Idle → BlendTree (speed > 0)
BlendTree → Idle (speed < 0.1)
Idle → Jump (isJumping = true)
Jump → Idle (exit time = 1.0)  // Jump finishes, then returns to idle
```

### Step 4: Add the Controller Script

```csharp
using UnityEngine;

public class CharacterAnimation : MonoBehaviour
{
    private Animator animator;
    private Rigidbody rb;

    [SerializeField] private float walkSpeed = 2f;
    [SerializeField] private float runSpeed = 5f;

    void Awake()
    {
        animator = GetComponent<Animator>();
        rb = GetComponent<Rigidbody>();
    }

    void Update()
    {
        // Calculate movement speed.
        float horizontal = Input.GetAxis("Horizontal");
        float vertical = Input.GetAxis("Vertical");
        float speed = Mathf.Sqrt(horizontal * horizontal + vertical * vertical);

        // Pass the speed to the Animator.
        animator.SetFloat("speed", speed);

        // Jump input.
        if (Input.GetKeyDown(KeyCode.Space) && isGrounded)
        {
            animator.SetBool("isJumping", true);
            rb.AddForce(Vector3.up * 7f, ForceMode.Impulse);
        }
    }

    void OnAnimationEventJumpEnd()
    {
        animator.SetBool("isJumping", false);
    }
}
```

---

## 4.10 Root Motion

**Root Motion** is when the character's animation drives its movement, rather than your code. The animation itself contains positional data — when the character walks in the animation, the character moves in the game world.

### When to Use Root Motion

| Use Case | Root Motion | Scripted Motion |
|----------|------------|-----------------|
| Platformer character | ✓ (animation defines step height and distance) | |
| Top-down game | | ✓ (direct control is better) |
| Cinematic character movement | ✓ (precise control over timing) | |
| FPS character | | ✓ (responsive controls are critical) |
| NPC walking in a path | ✓ (pre-designed movement) | |

### Enabling Root Motion

1. Select your FBX animation file in the Project window.
2. In the Inspector, under the **Rig** tab, set **Animation Type** to **Humanoid** (if applicable).
3. Under the **Animation** tab, check **Root Transform Rotation** and **Root Transform Position (Y)**.
4. In the Animator component on your character, check **Apply Root Motion**.

```csharp
// You can enable/disable root motion per-state:
animator.ApplyRootMotion = true;   // Enable root motion
animator.ApplyRootMotion = false;  // Disable root motion
```

---

## 4.11 Optional: Advanced Topics

### Inverse Kinematics (IK)

IK lets you position a character's limbs to interact with the world — placing feet on uneven ground, aiming a weapon at a target, or reaching for an object.

> **Note:** IK is an advanced topic. For a beginner, understanding the concept is enough. You don't need IK for the capstone project.

To use IK:
1. The character's avatar must be set to **Humanoid** in the Rig import settings.
2. Use `Animator.SetIKPosition()` and `Animator.SetIKRotation()` in the `OnAnimatorIK()` callback.

```csharp
void OnAnimatorIK(int layerIndex)
{
    // Set the right hand's position and rotation.
    animator.SetIKPosition(AvatarIKGoal.RightHand, rightHandTarget.position);
    animator.SetIKRotation(AvatarIKGoal.RightHand, rightHandTarget.rotation);
}
```

---

## 4.12 Common Beginner Mistakes

1. **Animation plays too fast or slow.** Check the import speed — the sample rate in the FBX import settings must match your animation's frame rate.
2. **Character is floating.** Root motion may not be baked correctly, or the model's scale is wrong. Check the model's scale in Blender and the import settings in Unity.
3. **Animations don't blend smoothly.** Make sure transitions have a non-zero **Duration** and that **Has Exit Time** is set correctly.
4. **Character is stretched or squished.** The import scale is wrong. Set the Scale Factor to the correct value (e.g., 0.01 if your Blender model is in centimeters).
5. **IK doesn't work.** The avatar must be set to **Humanoid** in the Rig import settings.
6. **Animation events don't fire.** The method must be `public`, on a script attached to the same GameObject as the Animator.

---

## 4.13 Phase 4 Checklist

- [ ] You imported an animation from Blender (FBX with animation data)
- [ ] You created an AnimatorController
- [ ] You set up multiple animation states in the Animator
- [ ] You created transitions between states with conditions
- [ ] You created Animator parameters (Float, Bool, Trigger)
- [ ] You wrote code to control animation parameters (`SetFloat`, `SetBool`, `SetTrigger`)
- [ ] You set up a Blend Tree for smooth transitions between states
- [ ] You added an Animation Event that triggers a C# method
- [ ] You built the Character Animation project (Idle, Walk, Run, Jump)
- [ ] You understand how Root Motion works and when to use it

---

## What's Next: Phase 5

Now that your characters can move and animate, you need to give the player information and choices. In Phase 5, you'll learn to build UI elements (menus, HUDs, dialogs) and manage scene transitions.

You'll go from "I built a living world" to "I built a playable game."
