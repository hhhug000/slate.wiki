# Settings and Shortcuts

`core/settings.py`, `core/shortcuts.py`, `widgets/preferences.py`, `widgets/keys.py`, `window/preferences.py`.

## Options

Every remembered preference is one entry in `OPTIONS`: `name: (default, allowed)`. `allowed` is a tuple of choices, a `(low, high)` range for numbers, or `None` for on/off.

| Name | Default | Allowed | Read by |
| --- | --- | --- | --- |
| `color_scheme` | `system` | system, light, dark | `window/preferences.py` |
| `show_grid` | on | | `canvas/painting.py` |
| `show_minimap` | on | | `widgets/navigator.py` |
| `wheel` | `zoom` | zoom, scroll | `canvas/input.py` |
| `pressure` | on | | `canvas/gestures.py` |
| `tilt` | on | | `canvas/gestures.py` |
| `snap` | on | | `canvas/gestures.py` |
| `snap_hold` | 0.6 s | 0.3 to 1.5 | `canvas/gestures.py` |
| `tip_pressure` | 0.04 | 0.01 to 0.30 | `canvas/input.py`, `pen/clicks.py` |

Use it like a dictionary:

```python
settings["wheel"]            # read
settings["wheel"] = "scroll" # validate, store, notify
```

An invalid value raises `ValueError`.

## The settings file

```json
{
  "options": {"wheel": "scroll"},
  "shortcuts": {"win.tool::pen": ["p"], "win.undo": []}
}
```

Only changes from the defaults are stored, so improving a default reaches existing users. Anything unknown or invalid is ignored, and an unreadable file means all defaults. An empty list means "no shortcut".

Writes are delayed 400 ms (a slider would otherwise write constantly) and flushed on quit.

## Reacting to changes

Most code just reads the setting when it needs it, so nothing has to be wired. Only if something must redraw or be re-registered, add a branch in `PreferencesController._on_changed`.

`pressure` and `snap` also appear in the pen's options bar. `ToolState` exposes them as properties backed by `Settings`, and `_on_changed` updates the action state, so both places agree.

## Commands

`core/shortcuts.py` lists every command that can have a shortcut:

```python
Command("win.undo", "Undo", ("<Control>z",))
Command("win.copy", "Copy", ("<Control>c",), contextual=True)
```

Keys use GTK accelerator syntax, such as `<Control><Shift>z`, `F11`, `p`.

## Two routes for a key

This is the part to understand.

| Route | Which shortcuts | Behaviour |
| --- | --- | --- |
| Application accelerators (GTK) | Those with Ctrl, Alt or Super, and function keys | Fire even while typing. Menus show them |
| The window's key handler | Commands marked `contextual`, and keys without Ctrl, Alt or Super (`p`, `Delete`) | Only when you are **not typing** |

If `p` were an application accelerator you could never type a "p". `apply_shortcuts()` sorts each key into a route.

"Typing" means a dialog is open, a text field has focus, or text is being edited on the canvas.

A window-routed command only runs if its action is enabled. Select all additionally requires the Select tool.

## Tooltips

Never write a key name into a tooltip. Use:

```python
keys.hint(button, "Undo", "win.undo")             # shows "Undo (Ctrl+Z)"
keys.hint(button, "Line", "win.tool::line", "Shift snaps the angle")
```

`refresh_hints()` walks the widget tree and rewrites them after a change.

Two messages elsewhere still name keys literally: the "not saved yet" tab tooltip and the "changed outside Slate" warning. See [Known Limitations](Known-Limitations).

## The dialog

`PreferencesDialog` has three pages: General, Pen, Shortcuts. It uses only switches, linked toggle buttons and sliders, so a pen can operate everything.

It listens to `Settings`, so it stays correct if something changes elsewhere, and disconnects when closed. `_refreshing` prevents the dialog from writing back while it is updating its own controls.

## Capturing a shortcut

1. `capture(action)` opens a prompt and calls `on_capturing(True)`, which **removes every shortcut**, so pressing one records it rather than running it.
2. `on_capture_key` handles Escape (cancel) and Backspace (remove).
3. `keys.from_event` rejects lone modifiers, and Space, Escape, Tab and Return without Ctrl, Alt or Super.
4. `assign()` checks for a conflict and asks before moving the keys.
5. Closing the prompt restores shortcuts.
