# Godot 4 Quick Reference
# Table of Contents

1. [GDScript Basics](#1.%20GDScript%20Basics)
   - [Variables](#Variables)
   - [Types](#Types)
   - [Functions](#Functions)
   - [Control flow](#Control%20flow)
   - [Operators](#Operators)
1. [Built-in Functions (callbacks)](#2.%20Built-in%20Functions%20(callbacks))
2. [Nodes](#3.%20Nodes)
   - [Common types](#Common%20types)
   - [Access nodes](#Access%20nodes)
   - [Child functions](#Child%20functions)
4. [Scenes](#4.%20Scenes)
5. [Resources](#5.%20Resources)
   - [Custom resource](#Custom%20resource)
6. [Viewport and Aspect Ratio](#6.%20Viewport%20and%20Aspect%20Ratio)
7. [Position](#7.%20Position)
8. [Rotation](#8.%20Rotation)
9. [Scale](#9.%20Scale)
10. [Translate (moving)](#10.%20Translate%20(moving))
11. [Vectors and Look At](#11.%20Vectors%20and%20Look%20At)
   - [Basics](#Basics)
   - [Presets](#Presets)
   - [Look at](#Look%20at)
   - [Chase a target](#Chase%20a%20target)
   - [Direction from rotation](#Direction%20from%20rotation)
12. [Drawing Order](#12.%20Drawing%20Order)
13. [Transform](#13.%20Transform)
14. [Input](#14.%20Input)
15. [Signals](#15.%20Signals)
16. [Groups](#16.%20Groups)
17. [Useful Functions](#17.%20Useful%20Functions)
   - [Math](#Math)
   - [Print and debug](#Print%20and%20debug)
   - [Arrays](#Arrays)
   - [Strings](#Strings)
   - [Tree and timing](#Tree%20and%20timing)
18. [Flying Plane Example](#18.%20Flying%20Plane%20Example)
19. [Common Mistakes](#19.%20Common%20Mistakes)
20. [Quick Tips](#20.%20Quick%20Tips)
## 1. GDScript Basics

### Variables

```gdscript
var health = 10                 # untyped
var speed: float = 300.0        # typed
var name := "Player"            # type inferred
const MAX_HP = 100              # constant
@export var damage: int = 5     # editable in Inspector
@onready var sprite = $Sprite2D # set when node is ready
```

### Types

| Type | Example |
|---|---|
| `int` | `5` |
| `float` | `3.5` |
| `bool` | `true` / `false` |
| `String` | `"hello"` |
| `Vector2` | `Vector2(1, 2)` |
| `Array` | `[1, 2, 3]` |
| `Dictionary` | `{"hp": 10}` |
| `Color` | `Color.RED` |

### Functions

```gdscript
func add(a: int, b: int) -> int:
    return a + b

func hello() -> void:
    print("hi")
```

### Control flow

```gdscript
if hp <= 0:
    die()
elif hp < 5:
    warn()
else:
    pass

for i in 5:           # 0 to 4
    print(i)

for item in items:
    print(item)

while hp > 0:
    hp -= 1

match state:
    "idle": pass
    "run": pass
    _: pass            # default
```

### Operators

| Op | Meaning |
|---|---|
| `+ - * /` | math |
| `%` | remainder |
| `==  !=  <  >` | compare |
| `and  or  not` | logic |
| `+=  -=  *=` | shortcut |

---

## 2. Built-in Functions (callbacks)

| Function | When it runs |
|---|---|
| `_init()` | object created |
| `_ready()` | node + children entered tree |
| `_process(delta)` | every frame (visuals, UI) |
| `_physics_process(delta)` | fixed rate (movement, physics) |
| `_input(event)` | every input event |
| `_unhandled_input(event)` | input not used by UI |
| `_draw()` | custom drawing |
| `_exit_tree()` | node removed |

- `delta` = seconds since the last frame. Multiply movement by it.

---

## 3. Nodes

- **Node** = basic building block.
- Nodes form a **tree** (parent → children).
- Child inherits parent's position, rotation, scale.

### Common types

| Node | Use |
|---|---|
| `Node` | logic only |
| `Node2D` | 2D position/rotation/scale |
| `Sprite2D` | image |
| `CharacterBody2D` | player/enemy movement |
| `Area2D` | detect overlap |
| `CollisionShape2D` | hitbox shape |
| `Camera2D` | camera |
| `Timer` | countdown |
| `Control` | UI base |
| `CanvasLayer` | UI on top |

### Access nodes

```gdscript
$Sprite2D                    # child by name
$"../Boundary"               # sibling
get_node("Sprite2D")
get_node_or_null("Health")   # safe, returns null
get_parent()
get_tree().current_scene
```

### Child functions

```gdscript
add_child(node)
remove_child(node)
node.queue_free()            # delete safely
get_child_count()
get_children()
```

---

## 4. Scenes

- **Scene** = saved tree of nodes (`.tscn`).
- Reusable (player, enemy, bullet).
- One scene = one root node.

```gdscript
const ENEMY = preload("res://enemy.tscn")

var e := ENEMY.instantiate()
add_child(e)

get_tree().reload_current_scene()
get_tree().change_scene_to_file("res://menu.tscn")
```

---

## 5. Resources

- **Resource** = saved data (`.tres`). Not a node.
- Examples: textures, audio, fonts, custom data.
- Shared between all users unless duplicated.

```gdscript
var tex = preload("res://icon.png")   # load at compile time
var tex2 = load("res://icon.png")     # load at runtime
```

### Custom resource

```gdscript
# item_data.gd
class_name ItemData
extends Resource

@export var name: String
@export var price: int
```

- Create from Inspector: **New Resource → ItemData**.
- Copy instead of share: `res.duplicate()`.

---

## 6. Viewport and Aspect Ratio

- **Viewport** = the area the game draws into.

```gdscript
get_viewport_rect().size         # screen size
get_viewport().get_mouse_position()
get_global_mouse_position()      # mouse in world
```

### Project Settings → Display → Window

| Setting | Value |
|---|---|
| Viewport Width / Height | base size (e.g. 1152 × 648) |
| Stretch → Mode | `canvas_items` (2D games) |
| Stretch → Aspect | see below |

### Aspect options

| Option | Result |
|---|---|
| `keep` | black bars, same ratio |
| `expand` | shows more area |
| `keep_width` | width fixed |
| `keep_height` | height fixed |
| `ignore` | stretches (distorts) |

- Mobile tip: `canvas_items` + `expand`.

---

## 7. Position

- Origin `(0, 0)` = top-left. **X right, Y down.**

```gdscript
position = Vector2(100, 50)      # relative to parent
global_position = Vector2(0, 0)  # relative to world

position.x += 10
position += Vector2(5, 0)
```

---

## 8. Rotation

- Stored in **radians**.
- Clockwise is positive in 2D.

```gdscript
rotation = PI / 2                # 90°
rotation_degrees = 90            # easier
global_rotation

rotation += 2.0 * delta          # spin

deg_to_rad(90)
rad_to_deg(PI)
```

---

## 9. Scale

```gdscript
scale = Vector2(2, 2)            # double size
scale = Vector2(-1, 1)           # flip horizontally
scale *= 1.1
```

- Negative scale = flip.
- Scale also affects child nodes.

---

## 10. Translate (moving)

```gdscript
position += Vector2(100, 0) * delta   # move in world axes
translate(Vector2(100, 0) * delta)    # same, relative to parent
move_local_x(100 * delta)             # forward along own X
move_local_y(100 * delta)
```

### Move with physics body

```gdscript
velocity = Vector2(200, 0)
move_and_slide()
```

---

## 11. Vectors and Look At

### Basics

```gdscript
var v := Vector2(3, 4)

v.length()               # 5
v.normalized()           # length 1 (direction only)
v * speed                # scaled
a + b / a - b            # add / subtract
a.distance_to(b)
a.direction_to(b)        # normalized vector from a to b
a.angle_to_point(b)      # angle in radians
a.dot(b)
a.lerp(b, 0.5)           # halfway
a.move_toward(b, 10)     # step toward
```

### Presets

```gdscript
Vector2.ZERO   # (0, 0)
Vector2.ONE    # (1, 1)
Vector2.UP     # (0, -1)
Vector2.DOWN   # (0, 1)
Vector2.LEFT   # (-1, 0)
Vector2.RIGHT  # (1, 0)
```

### Look at

```gdscript
look_at(get_global_mouse_position())   # face mouse
look_at(target.global_position)        # face target
```

- Sprite must face **right** in the image.

### Chase a target

```gdscript
var dir = global_position.direction_to(player.global_position)
velocity = dir * speed
move_and_slide()
```

### Direction from rotation

```gdscript
Vector2.RIGHT.rotated(rotation)   # forward vector
transform.x                       # same (forward)
```

---

## 12. Drawing Order

Which node draws on top.

1. **Tree order**: lower in Scene dock = drawn on top.
2. **`z_index`**: higher = on top.
3. **`y_sort_enabled`**: lower on screen = on top (top-down games).
4. **`CanvasLayer`**: separate layer (UI, HUD).

```gdscript
z_index = 10
z_as_relative = false      # absolute, not parent-relative
```

- Background: `z_index = -1`.
- HUD: put in `CanvasLayer`.

---

## 13. Transform

- **Transform2D** = position + rotation + scale in one.

```gdscript
transform                      # local
global_transform               # world

transform.origin               # position
transform.x                    # right (forward) direction
transform.y                    # down direction

# copy position + rotation from another node
bullet.global_transform = $Muzzle.global_transform
```

### Convert space

```gdscript
to_local(world_point)
to_global(local_point)
```

---

## 14. Input

```gdscript
Input.is_action_pressed(&"shoot")        # held
Input.is_action_just_pressed(&"shoot")   # this frame only
Input.is_action_just_released(&"shoot")

Input.get_axis("left", "right")          # -1 to 1
Input.get_vector("left", "right", "up", "down")   # Vector2

Input.is_key_pressed(KEY_SPACE)
Input.is_mouse_button_pressed(MOUSE_BUTTON_LEFT)
```

- Add actions: **Project Settings → Input Map**.

### Event style

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_pressed(&"shoot"):
        shoot()
```

---

## 15. Signals

```gdscript
signal died(points: int)          # declare
died.emit(10)                     # send
enemy.died.connect(_on_died)      # receive
enemy.died.disconnect(_on_died)

func _on_died(points: int) -> void:
    pass
```

### Common built-in signals

| Node | Signal |
|---|---|
| `Timer` | `timeout` |
| `Button` | `pressed` |
| `Area2D` | `body_entered`, `area_entered` |
| `AnimationPlayer` | `animation_finished` |

---

## 16. Groups

```gdscript
add_to_group(&"enemy")
is_in_group(&"enemy")
get_tree().get_nodes_in_group(&"enemy")
get_tree().call_group(&"enemy", "freeze")
```

---

## 17. Useful Functions

### Math

```gdscript
abs(-5)                    # 5
clamp(x, 0, 100)
min(a, b) / max(a, b)
lerp(a, b, 0.5)
sqrt(16)
randf()                    # 0.0 to 1.0
randi() % 10               # 0 to 9
randf_range(1.0, 5.0)
randi_range(1, 6)
```

### Print and debug

```gdscript
print("hp:", hp)
print_debug(hp)
push_error("something wrong")
```

### Arrays

```gdscript
arr.append(5)
arr.pop_back()
arr.size()
arr.has(5)
arr.pick_random()
arr.shuffle()
```

### Strings

```gdscript
"HP: %d" % hp
"Name: %s" % name
str(5)
```

### Tree and timing

```gdscript
get_tree().paused = true
get_tree().quit()
await get_tree().create_timer(1.0).timeout   # wait 1 second
```

---

## 18. Flying Plane Example

```gdscript
extends CharacterBody2D

@export var speed: float = 300.0
@export var turn_speed: float = 3.0

func _physics_process(delta: float) -> void:
    var turn := Input.get_axis("move_left", "move_right")
    rotation += turn * turn_speed * delta
    velocity = transform.x * speed      # always move forward
    move_and_slide()
```

- Turn by rotating, move along `transform.x`.

---

## 19. Common Mistakes

- Forgetting `delta` → speed changes with FPS.
- Using degrees in `rotation` → use `rotation_degrees`.
- `.instance()` / `connect("sig", self, "fn")` → Godot 3, not valid in 4.
- Untyped nodes → no autocomplete. Add `: Type` or `as Type`.
- Spawning in `_process` without a condition → hundreds of nodes.
- Forgetting `queue_free()` → nodes pile up.
- Paused tree + restart without `paused = false` → frozen game.

---

## 20. Quick Tips

- `_physics_process` for movement, `_process` for visuals.
- `@export` for values you tweak in the Inspector.
- `@onready` for node references.
- Type everything you can.
- Press **F1** in the editor to open the built-in docs. Hold **Ctrl** and click a name to jump to its docs.