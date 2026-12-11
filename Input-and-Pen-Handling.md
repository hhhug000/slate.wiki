# Input and Pen Handling

`canvas/input.py`, `pen/stylus.py`, `pen/clicks.py`.

**This is the most delicate code in Slate. Do not change it without testing on a real tablet.** The automated tests imitate a pen, but cannot reproduce a driver.

## Samples

Everything becomes `(x, y, pressure, tilt)`: widget pixels, pressure 0 to 1, and tilt 0 to 1 meaning "how far beyond a normal writing grip".

`stylus.tilt_amount` ignores the first 35% of lean (`TILT_DEADZONE`). `stylus.pressure_to_width_factor` maps pressure to a width multiplier between 0.18 and 1.30. A mouse gets `DEFAULT_PRESSURE`, a fixed firm press that draws at about 1.2 times the base width.

## One press, one owner

Several GTK controllers may see the same physical press. The first to call `begin()` becomes the **owner**; others are ignored until release.

| Owner | Source | When |
| --- | --- | --- |
| `STYLUS` | `Gtk.GestureStylus` down, motion, up | A well-behaved pen |
| `DRAG` | `Gtk.GestureDrag`, primary button | Mouse, or a pen the stylus gesture missed |
| `MIDDLE` | `Gtk.GestureDrag`, middle or right button | Panning |
| `TIP` | Stylus **hover** events with pressure | No tip press ever arrives |

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> STYLUS: stylus down
    Idle --> DRAG: primary button down
    Idle --> MIDDLE: middle or right down
    Idle --> TIP: hover pressure rises
    DRAG --> STYLUS: stylus down for same press
    TIP --> STYLUS: stylus down for same press
    STYLUS --> Idle: stylus up
    DRAG --> Idle: drag end
    MIDDLE --> Idle: drag end
    TIP --> Idle: pressure falls
```

### Handover

If the drag or tip path saw a press first and a real stylus `down` follows, ownership moves to `STYLUS`. If it turns out to be the eraser end, a stroke already begun is swapped for an erase.

### Recovery from lost releases

A release sometimes never arrives, for example when a pen leaves range mid-drag. At the next press, if the owner is **stale** the old gesture is finished first. Stale means the GTK gesture is no longer active, or, for `TIP`, no event for 0.3 seconds.

## The pressure-tip path

For drivers that never send a tip press (see [Tablet Setup](Tablet-Setup-and-Troubleshooting)).

- A stroke starts when hover pressure reaches `settings["tip_pressure"]`.
- It ends when pressure drops to 30% of that (`TIP_OFF_RATIO`). The gap between the two stops flicker.
- After any stroke it will not start another until the pen has been seen lifted (`_tip_armed`).
- Leaving the canvas also disarms it, so dragging a slider with the pen and sliding onto the canvas does not draw.

## Backlog and history

The system bundles several movements into one event. Reading them keeps fast handwriting curved.

- Pen: `GestureStylus.get_backlog()`.
- Pen through the drag path: the event's history, shifted from surface to widget coordinates.
- **Mouse history is deliberately ignored.** It reported zero coordinates and drew lines to the top-left corner.

`stylus.plausible_samples` additionally drops any sample far outside the path between the previous point and the newest.

## Scrolling and pinching

| Input | Effect |
| --- | --- |
| Touchpad scroll | Pan |
| Wheel | Zoom at the pointer, or scroll if set in preferences |
| Shift and wheel | Pan sideways |
| Ctrl and either | Zoom |
| Pinch | Zoom about the pinch centre |

## Keys on the canvas

Only two cases are handled here: all keys while typing text, and Escape to clear a selection. Everything else is handled by the window. See [Settings and Shortcuts](Settings-and-Shortcuts).

## Pressing buttons with a pen

`PenClickBridge` solves the same missing-press problem for the rest of the window.

1. It watches stylus hover on the window and on each popover.
2. When pressure crosses the threshold it waits 80 ms.
3. If GTK delivers a real press, nothing else happens.
4. Otherwise `activate_at()` presses the widget under the pen.

`activate_at()` walks from the touched widget upwards:

| Finds | Does |
| --- | --- |
| The canvas (`handles_pen`) | Nothing; the canvas has its own path |
| A text field | Focus it |
| A slider, or anything with `pen_drag(x, y)` | Drag it while pressure lasts, then `pen_release()` |
| A button | Emit `clicked` |
| A tab | Select it, matched by on-screen order |
| An activatable preference row | Activate it |
| Anything else | `activate()` up the chain, for menu items |

**To make a new widget work with a pen:** use buttons, switches, rows or sliders. For custom dragging, give it `pen_drag` and `pen_release`. Avoid drop-down lists, which cannot be operated this way.

## Debugging

`./run.py --debug-input` logs which path handled each press and what each event carried. The flag is `stylus.DEBUG_INPUT`; log with `stylus.debug(...)`.
