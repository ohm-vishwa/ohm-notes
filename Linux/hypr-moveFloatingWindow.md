# Hyprland: Move Window Binds (Lua)

## What it does

`SUPER + SHIFT + arrow key` moves the focused window in that direction.

- **Tiled window:** swaps places with the neighbor window.
- **Floating window:** also gets nudged by `nudge` pixels.

## The code

```lua
local nudge = 20  -- extra pixels to move a floating window

local dirs = {
    { key = "Left",  dir = "left",  x = -nudge, y = 0 },
    { key = "Right", dir = "right", x = nudge,  y = 0 },
    { key = "Up",    dir = "up",    x = 0,      y = -nudge },
    { key = "Down",  dir = "down",  x = 0,      y = nudge },
}

for _, d in ipairs(dirs) do
    hl.bind(K(mod .. " + SHIFT + " .. d.key), function()
        hl.dispatch(hl.dsp.window.move({ direction = d.dir }))
        hl.dispatch(hl.dsp.window.move({ x = d.x, y = d.y, relative = true }))
    end)
end
```

## How it works

| Part | Meaning |
|---|---|
| `nudge` | Step size in pixels. Change it to move more or less. |
| `dirs` | One row per arrow key: key name, direction, and x/y offset. |
| `for ... ipairs(dirs)` | Creates the four binds with one block of code. |
| `K(mod .. " + SHIFT + " .. d.key)` | Builds the key combo, for example `SUPER + SHIFT + Left`. |
| `function() ... end` | Runs when the keys are pressed. |
| `hl.dispatch(...)` | Required to actually run a dispatcher inside a function. |

## The two actions

1. `move({ direction = ... })` swaps a tiled window with its neighbor.
2. `move({ x, y, relative = true })` moves a floating window by a number of pixels. A tiled window ignores it.

## Sign of the offsets

The y axis grows downward on the screen.

- Left: `x = -nudge`
- Right: `x = +nudge`
- Up: `y = -nudge`
- Down: `y = +nudge`

## Important rules

- `hl.dsp.window.move(...)` on its own does nothing. It must be wrapped in `hl.dispatch(...)` inside a function.
- `K` and `mod` must be defined earlier in `hyprland.lua`.
- If another bind uses the same keys later in the file, it may override this one.

## Apply and check

```bash
hyprctl reload
hyprctl configerrors
```

## Test one move by hand

```bash
hyprctl dispatch 'hl.dsp.window.move({ x = 20, y = 0, relative = true })'
```

Use a floating window for this test.