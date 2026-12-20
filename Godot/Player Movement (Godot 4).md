
## Code

```gdscript
func _physics_process(_delta: float) -> void:
    var direction = Input.get_vector("move_left", "move_right", "move_up", "move_down")
    velocity = direction * speed
    move_and_slide()
    look_at(get_global_mouse_position())
```
## Line by line

- `_physics_process` → runs at a fixed rate, best for movement.
- `_delta` → underscore = unused, no warning.
- `Input.get_vector(...)` → returns a `Vector2` from 4 actions.
- `direction * speed` → sets velocity.
- `move_and_slide()` → moves the body and slides on collisions. It already uses delta, so don't multiply by it.
- `look_at(mouse)` → rotates the node to face the mouse.

## Needs

- Script on a `CharacterBody2D`.
- Variable: `@export var speed: float = 300.0`.
- Input Map actions: `move_left`, `move_right`, `move_up`, `move_down`.
  - Project → Project Settings → Input Map.

## Tips

- Sprite should face **right** in the image, because `look_at` points the +X axis at the mouse.
- Diagonal speed is already normalized by `get_vector`.
- Type the variable for autocomplete: `var direction: Vector2 = ...`.
- Rotate only the sprite, not the body, if collisions rotate badly: `$Sprite2D.look_at(...)`.