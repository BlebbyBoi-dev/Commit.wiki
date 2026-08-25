# Player Character Controller Documentation

This script controls the player's movement, jumping, backstepping, animations, particles, death, winning, and interaction with hazards and the finish line.

The script extends `CharacterBody2D`, so it uses Godot's built-in `velocity`, collision detection, and `move_and_slide()` functionality.

---

## 1. Variables

### Movement Variables

| Variable | Default | Purpose |
|---|---:|---|
| `gravity` | `400` | Controls how quickly the player falls. |
| `accel` | `500` | Horizontal acceleration while moving on the ground. |
| `jump_power` | `-20000` | Controls the strength of the player's jump. |
| `max_speed` | `1000` | Maximum horizontal movement speed. |
| `dashpower` | `700` | Speed applied when performing a backstep. |
| `friction` | `100` | Slows the player down when they stop moving on the ground. |
| `airfriction` | `100` | Horizontal acceleration value used while moving in the air. |

### Player State Variables

| Variable | Default | Purpose |
|---|---:|---|
| `PlayerFacing` | `0` | Stores which direction the player is facing. |
| `dashing` | `false` | Determines whether the player is currently performing a backstep. |
| `codeworking` | `false` | Debug/status variable that is set to `true` every physics frame. |
| `was_airborne` | `false` | Tracks whether the player was previously in the air so landing can be detected. |
| `locked` | `false` | Prevents player movement during states such as death and victory. |

### Node References

```gdscript
@onready var sprite = $AnimatedSprite2D
```

Stores a reference to the player's `AnimatedSprite2D` node so its animation state can be accessed later.

---

# 2. `_physics_process(delta)`

`_physics_process()` is the main player controller. It runs every physics frame and handles almost all player behavior.

---

## 2.1 Code Working Check

```gdscript
if 1+1 == 2:
    codeworking = true
```

This is effectively a permanent debug check.

Because `1 + 1` always equals `2`, `codeworking` is always set to `true`.

It appears to be included as a humorous way of confirming that the script is running.

---

# 3. Gravity

```gdscript
if !locked:
    velocity.y += gravity * delta
```

Gravity is continuously applied to the player's vertical velocity unless the player is locked.

When `locked` is `true`, gravity is disabled because the player should no longer move.

---

# 4. Ground Movement

## Moving Left

```gdscript
if Input.is_action_pressed("Left") and is_on_floor() and !dashing and !locked:
    PlayerFacing = 1
    velocity.x += accel * delta * -1
```

The player accelerates to the left when:

- The `Left` action is held.
- The player is on the floor.
- The player is not backstepping.
- The player is not locked.

`PlayerFacing` is set to `1`, which is later used to flip the sprite.

## Moving Right

```gdscript
if Input.is_action_pressed("Right") and is_on_floor() and !dashing and !locked:
    PlayerFacing = -1
    velocity.x += accel * delta
```

This performs the same job as the left movement code, but accelerates the player to the right.

`PlayerFacing` is set to `-1`.

---

# 5. Ground Friction

```gdscript
if !Input.is_action_pressed("Left") and !Input.is_action_pressed("Right") and !dashing and !locked:
    velocity.x = move_toward(velocity.x, 0, friction * delta)
```

When neither movement key is being held, horizontal velocity gradually approaches zero.

This prevents the player from stopping instantly.

---

# 6. Air Movement

The script also allows horizontal movement while airborne.

### Airborne Left Movement

```gdscript
if Input.is_action_pressed("Left") and !is_on_floor() and !dashing and !locked:
    PlayerFacing = 1
    velocity.x += airfriction * delta * -1
```

### Airborne Right Movement

```gdscript
if Input.is_action_pressed("Right") and !is_on_floor() and !dashing and !locked:
    PlayerFacing = -1
    velocity.x += airfriction * delta
```

These work similarly to ground movement but use `airfriction` instead of `accel`.

Despite the name, `airfriction` is functioning as an air-control acceleration value rather than friction.

---

# 7. Wall Collision

```gdscript
if is_on_wall():
    velocity.x = 0
```

When the player is touching a wall, horizontal velocity is immediately set to zero.

This prevents the player from continuing to move horizontally into a wall.

---

# 8. Horizontal Speed Limit

```gdscript
if velocity.x <= -1 * max_speed:
    velocity.x = -1 * max_speed
elif velocity.x >= 1 * max_speed:
    velocity.x = 1 * max_speed
```

The player's horizontal velocity is clamped to `max_speed`.

With the default value of `1000`, the player's horizontal velocity cannot normally exceed:

```text
-1000 to +1000
```

---

# 9. Jumping

```gdscript
if Input.is_action_just_pressed("Jump") and is_on_floor():
    velocity.y += jump_power * delta
```

The player can jump when:

- The `Jump` action is pressed.
- The player is standing on the floor.

The jump modifies the player's vertical velocity.

Because `jump_power` is negative, the player moves upward.

---

# 10. Backstep

## Starting the Backstep

```gdscript
if Input.is_action_just_pressed("Dash") and !dashing:
    backstep()
```

Pressing the `Dash` action starts a backstep as long as the player is not already backstepping.

The actual backstep behavior is handled by the `backstep()` function.

---

## Backstep Decay

```gdscript
if velocity.x < 0 and dashing: 
    velocity.x += 20

if velocity.x > 0 and dashing: 
    velocity.x -= 20
```

While backstepping, the horizontal velocity gradually moves toward zero.

This creates a deceleration effect instead of having the player instantly stop.

Once the velocity reaches zero:

```gdscript
if velocity.x == 0:
    dashing = false
    $CPUParticles2D3.emitting = false
```

The backstep ends and its particle effect is disabled.

---

# 11. Landing Detection

```gdscript
if is_on_floor():
    if was_airborne:
        _on_landed()
    was_airborne = false
else:
    was_airborne = true
```

This tracks whether the player has been airborne.

When the player transitions from:

```text
Airborne -> Grounded
```

`_on_landed()` is called.

This means the landing effects are triggered once per landing instead of every frame while standing on the ground.

---

# 12. Void Death

```gdscript
if position.y >= 1500:
    die()
```

If the player's Y position reaches `1500` or greater, the player dies.

This acts as a death boundary for falling into the void.

---

# 13. Player Locking

```gdscript
if locked:
    velocity.x = 0
    velocity.y = 0
```

When the player is locked, both horizontal and vertical velocity are set to zero.

This is used for states where normal player control should stop, such as:

- Death
- Victory

---

# 14. Movement

```gdscript
var player_velocity = velocity
move_and_slide()
velocity.x = player_velocity.x
```

The current velocity is stored before calling `move_and_slide()`.

Afterward, the script restores the previous horizontal velocity.

This appears to be intended to preserve horizontal movement behavior while still allowing `move_and_slide()` to handle collision movement.

---

# 15. Additional Speed Clamp

```gdscript
if abs(velocity.x) > max_speed:
    velocity.x = sign(velocity.x) * max_speed
```

This is another horizontal speed limit.

It performs essentially the same job as the earlier speed-limit section, but uses `abs()` and `sign()` to handle both directions.

---

# 16. Debug Output

```gdscript
print(velocity, PlayerFacing)
print(codeworking)
```

Every physics frame, the script prints:

- Current velocity
- Player facing direction
- The `codeworking` status

This is useful during development but can generate a very large amount of output.

---

# 17. Player Direction

```gdscript
if PlayerFacing == 1:
    $AnimatedSprite2D.flip_h = true
elif PlayerFacing == -1:
    $AnimatedSprite2D.flip_h = false
```

The sprite is horizontally flipped depending on `PlayerFacing`.

The current setup means:

```text
PlayerFacing = 1  -> Sprite flipped
PlayerFacing = -1 -> Sprite normal
```

---

# 18. Animation System

The script selects animations based on the player's movement state.

## Idle

```gdscript
if velocity.x == 0:
    $AnimatedSprite2D.play("Idle")
```

Plays `Idle` when horizontal velocity is zero.

## Walking

```gdscript
elif velocity.x > -500 and velocity.x < 500 and !dashing and !is_on_wall():
    $AnimatedSprite2D.play("Walking")
```

Plays `Walking` when the player is moving horizontally at a relatively low speed.

## Running

```gdscript
elif velocity.x > 500 or velocity.x < -500 and !dashing and !is_on_wall():
    $AnimatedSprite2D.play("Running")
```

Plays `Running` when horizontal velocity exceeds `500` in either direction.

## Falling

```gdscript
if velocity.y > 0 and !is_on_wall():
    $AnimatedSprite2D.play("FallLand")
```

Plays `FallLand` while the player is moving downward.

## Jumping

```gdscript
elif velocity.y < 0 and !is_on_wall():
    $AnimatedSprite2D.play("Jump")
```

Plays `Jump` while the player is moving upward.

## Backstep in Air

```gdscript
if dashing and !is_on_floor() and !is_on_wall():
    $AnimatedSprite2D.play("Backstep")
```

Plays `Backstep` while performing a backstep in the air.

## Backstep on Ground

```gdscript
elif dashing and is_on_floor() and !is_on_wall():
    $AnimatedSprite2D.play("Backstep Land")
```

Plays `Backstep Land` while performing a grounded backstep.

---

# 19. Animation Debugging

```gdscript
var current_anim = sprite.animation

if sprite.is_playing():
    print("Playing: ", current_anim)
else:
    print("Stopped on: ", current_anim)
```

This checks the current animation and prints whether it is currently playing.

Example output:

```text
Playing: Running
```

or:

```text
Stopped on: Idle
```

---

# 20. `backstep()`

```gdscript
func backstep():
    dashing = true

    if dashing:
        $CPUParticles2D3.emitting = true

    velocity.x = dashpower * PlayerFacing
    move_and_slide()
```

This function starts the player's backstep.

### Process

1. Sets `dashing` to `true`.
2. Enables the backstep particle effect.
3. Sets horizontal velocity using `dashpower`.
4. Multiplies the dash speed by `PlayerFacing` to determine direction.
5. Immediately calls `move_and_slide()`.

With the default values:

```text
dashpower = 700
```

The backstep starts with a horizontal velocity of either `700` or `-700`.

---

# 21. `die()`

```gdscript
func die():
    locked = true
    get_tree().paused = true
    await get_tree().create_timer(1.0).timeout
    $DeathScreen.visible = true
    print($DeathScreen.visible)
    velocity.x = 0
    velocity.y = 0
```

This handles player death.

### Process

1. Locks the player.
2. Pauses the scene tree.
3. Waits for one second.
4. Makes the death screen visible.
5. Prints the visibility state.
6. Stops the player's velocity.

The death screen therefore appears one second after death.

---

# 22. `_on_landed()`

```gdscript
func _on_landed() -> void:
    $CPUParticles2D.emitting = true
    $CPUParticles2D2.emitting = true
```

This function is called when the player lands after being airborne.

It activates two particle systems.

These can be used for effects such as:

- Dust
- Impact particles
- Landing effects

---

# 23. Finish Line

```gdscript
func _on_finish_line_body_entered(body: Node2D) -> void:
    if body.name == "PlayerCharacter":
        print("YOU WIN!!!!!!!")
        win()
```

This function responds to a body entering the finish-line area.

If the body is named `PlayerCharacter`, the game considers the player to have won.

---

# 24. `win()`

```gdscript
func win():
    locked = true
    velocity.x = 0
    $FadeOut/AnimationPlayer.play("FadeOut")
    await get_tree().create_timer(1.5).timeout
    $FadeOut/Label.visible = true
```

This handles the victory sequence.

### Process

1. Locks the player.
2. Stops horizontal movement.
3. Plays the `FadeOut` animation.
4. Waits 1.5 seconds.
5. Shows the victory label.

The player is therefore prevented from continuing to move after reaching the finish line.

---

# 25. Respawn Button

```gdscript
func _on_button_button_down() -> void:
    get_tree().paused = false

    if locked:
        get_tree().reload_current_scene()
        print("button pressed", locked)
```

This function is connected to the death-screen button.

### Process

1. Unpauses the scene tree.
2. Checks whether the player is locked.
3. Reloads the current scene.
4. Prints a debug message.

Reloading the current scene effectively resets the player and level.

---

# 26. Hazard Detection

The following functions all perform the same basic job:

```gdscript
func _on_area_2d_body_entered(body: Node2D) -> void:
    if body.name == "PlayerCharacter":
        print("you died lmao", body.name)
        die()
```

The spike functions follow the same pattern:

```gdscript
func _on_spike_body_entered(body: Node2D) -> void:
    if body.name == "PlayerCharacter":
        print("you died lmao", body.name)
        die()
```

There are currently handlers for:

```text
Area2D
Spike
Spike2
Spike3
Spike4
Spike5
Spike6
Spike7
Spike8
Spike9
```

Whenever the player enters one of these hazard areas, `die()` is called.

---

# 27. Overall Player State Flow

The controller can be roughly represented as:

```text
                    Player starts
                         |
                         v
                  Normal movement
                  /      |       \
                 /       |        \
              Jump    Backstep   Walk/Run
                |         |          |
                v         v          v
             Airborne  Dashing    Grounded
                |         |          |
                +---------+----------+
                          |
                          v
                       Landing
                          |
                          v
                    Continue playing
                          |
              +-----------+-----------+
              |                       |
              v                       v
          Hazard/Void             Finish line
              |                       |
              v                       v
             Die                    Win
              |                       |
              v                       v
       Death screen             Fade-out
              |                       |
              v                       v
          Respawn                 Victory
```

---

# 28. Main Systems Summary

| System | Implementation |
|---|---|
| Gravity | Adds `gravity * delta` to vertical velocity |
| Ground movement | Accelerates horizontally using `accel` |
| Air movement | Uses `airfriction` for horizontal control |
| Friction | Gradually moves horizontal velocity toward zero |
| Jumping | Changes vertical velocity when `Jump` is pressed |
| Speed limit | Limits horizontal velocity to `max_speed` |
| Wall collision | Sets horizontal velocity to zero |
| Backstep | Applies `dashpower` in the facing direction |
| Landing detection | Uses `was_airborne` to detect the landing frame |
| Landing particles | Activates two particle systems |
| Void death | Calls `die()` at Y position `1500` |
| Hazard death | Hazard signals call `die()` |
| Death screen | Pauses the game and displays `DeathScreen` |
| Respawning | Reloads the current scene |
| Finish line | Calls `win()` when the player enters it |
| Victory | Locks movement and plays a fade-out |
| Direction | Uses `PlayerFacing` and `flip_h` |
| Animation | Changes animations based on movement state |
| Debugging | Prints velocity, state, and animation information |

---

# 29. Scene Dependencies

For this script to function correctly, the player scene appears to require the following nodes:

```text
PlayerCharacter
├── AnimatedSprite2D
├── CPUParticles2D
├── CPUParticles2D2
├── CPUParticles2D3
├── DeathScreen
└── FadeOut
    ├── AnimationPlayer
    └── Label
```

The script also expects external nodes or signals to call:

```text
_on_finish_line_body_entered()
_on_button_button_down()
_on_area_2d_body_entered()
_on_spike_body_entered()
_on_spike_2_body_entered()
_on_spike_3_body_entered()
_on_spike_4_body_entered()
_on_spike_5_body_entered()
_on_spike_6_body_entered()
_on_spike_7_body_entered()
_on_spike_8_body_entered()
_on_spike_9_body_entered()
```

---

# 30. Input Actions

The controller expects these actions to exist in the project's Input Map:

| Action | Purpose |
|---|---|
| `Left` | Move left |
| `Right` | Move right |
| `Jump` | Jump |
| `Dash` | Perform a backstep |

---

# 31. Animation Requirements

The `AnimatedSprite2D` is expected to contain these animations:

```text
Idle
Walking
Running
Jump
FallLand
Backstep
Backstep Land
```

If any of these animations are missing, the corresponding `play()` call will not behave as intended.

---

# 32. Design Overview

This controller is built around a fairly direct state-based movement system.

The player can:

- Move left and right.
- Accelerate rather than instantly reaching maximum speed.
- Control their movement in the air.
- Jump.
- Backstep.
- Detect walls.
- Detect landings.
- Trigger particle effects.
- Die from hazards or falling into the void.
- Respawn by reloading the level.
- Finish the level.
- Lock themselves during death and victory.
- Switch animations based on their current movement.

The script also contains several development/debugging elements, particularly the `codeworking` variable and the frequent `print()` calls.

---

# 33. Notable Implementation Details

## `PlayerFacing` doubles as a direction multiplier

The values are intentionally:

```text
1  = Left
-1 = Right
```

This allows the backstep to use:

```gdscript
velocity.x = dashpower * PlayerFacing
```

so the backstep travels in the player's current facing direction.

## Landing detection is transition-based

The script does not simply check `is_on_floor()` and emit particles every frame.

Instead, it remembers:

```gdscript
was_airborne
```

and only calls `_on_landed()` when the player changes from airborne to grounded.

## Death is centralized

All hazards ultimately call:

```gdscript
die()
```

This keeps the actual death sequence in one function rather than duplicating the death behavior for every hazard.

## Victory is centralized

The finish-line handler calls:

```gdscript
win()
```

which contains the entire victory sequence.

This keeps the level-completion behavior separate from the collision detection itself.