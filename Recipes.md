# Recipes

Step-by-step changes. Each code example has been applied to a copy of the project and tested.

After any of them, run both test sets ([Testing](Testing)). Paths are under `src/slate/`.

---

## Add a command

Example: a command that shows or hides the dot grid.

**1. The action**, in `window/actions.py`. Add a function inside `install()`, above the `simple` table:

```python
    def toggle_grid():
        window.settings["show_grid"] = not window.settings["show_grid"]
```

and an entry in the table:

```python
        "toggle-grid": toggle_grid,
```

**2. A shortcut**, in `core/shortcuts.py`, in the `"View"` group:

```python
        Command("win.toggle-grid", "Show or hide the dot grid", ("<Control>g",)),
```

It now appears in Preferences and can be rebound. Use `()` for no default.

**3. A menu entry or button**, in `window/layout.py`. For the menu, add to a section of `MAIN_MENU`:

```python
    (("Preferences", "win.preferences"), ("Dot Grid", "win.toggle-grid"), ("About Slate", "win.about")),
```

For a header button, use `_button(icon, tooltip, "win.toggle-grid")`, which also wires the tooltip's shortcut.

If the command only makes sense with a page open, enable or disable it in `update_actions()` in `window/main.py`. If a text field would also want the keys (like Ctrl+C), mark the command `contextual=True`.

---

## Add a preference

Example: how long the laser trail lasts.

**1. Declare it**, in `OPTIONS` in `core/settings.py`:

```python
    "laser_fade": (1.2, (0.5, 3.0)),  # seconds
```

Use a float default for a numeric range.

**2. A control**, in `widgets/preferences.py`, in `_pen_page()` before `return page`:

```python
        group = Adw.PreferencesGroup(title="Laser")
        group.add(self._scale("laser_fade", "Trail length", 0.1, lambda v: f"{v:.1f} s"))
        page.add(group)
```

The helpers are `_switch(name, title)`, `_choice(name, title, options)` and `_scale(name, title, step, describe)`.

**3. Use it**, in `canvas/laser.py`. Replace both uses of `LASER_FADE_SECONDS` with:

```python
self.canvas.tools.settings["laser_fade"]
```

then remove the `LASER_FADE_SECONDS` import from that file and the constant from `constants.py`. The architecture test fails on unused imports.

Nothing else is needed. Saving, loading and validation are automatic.

---

## Add a tool

Example: a stamp that places a filled dot where you click.

**1. Name it**, in `tools.py`:

```python
STAMP = "stamp"
```

**2. Write its gesture**, at the end of `canvas/gestures.py`:

```python
class Stamp(Gesture):
    """Places a filled dot where you press."""

    def __init__(self, canvas, x, y):
        super().__init__(canvas)
        wx, wy = canvas.screen_to_world(x, y)
        scale = canvas.page.scale
        radius = 12.0 / scale  # 12 screen pixels at any zoom
        self.item = Shape("ellipse", canvas.tools.rgba, wx - radius, wy - radius,
                          wx + radius, wy + radius, 1.0 / scale, fill="solid")

    def finish(self):
        self.canvas.page.add_item(self.item)
        self.canvas.host.canvas_changed()
        self.canvas.queue_draw()

    def draw(self, cr):
        draw_item(cr, self.item, self.canvas.page.scale)
```

**3. Start it**, in `canvas/widget.py`. Import `Stamp` and `STAMP`, and add to `_new_gesture()` just before the final `return Freehand(...)`:

```python
        if tool == STAMP:
            return Stamp(self, x, y)
```

Placed there, it already respects hidden layers, panning and the eraser end.

**4. A button**, in `TOOLS` in `widgets/toolbar.py`:

```python
    ("stamp", "media-record-symbolic", "Stamp", None),
```

For your own icon, add `icons/slate-stamp-symbolic.svg` (filled shapes) and use its name.

**5. A shortcut**, in the `"Tools"` group in `core/shortcuts.py`:

```python
        Command("win.tool::stamp", "Stamp"),
```

**6. Options, if any.** Add a page in `widgets/tool_options.py` and map the tool in `PAGES`. Store the value on `ToolState` and add an action with `tool_ui.option("name")` in `window/actions.py`. Without a `PAGES` entry the tool simply has no options bar.

---

## Add a kind of item

This touches several files. Work through the list; skipping one fails in a different way each time.

| File | Add | If you forget |
| --- | --- | --- |
| `core/model.py` | The class, with `__slots__` and a bounding box | |
| `core/erasing.py` | A branch in `item_hit` and `erase_item` | Treated as a rectangle; pixel eraser removes it whole |
| `core/geometry.py` | `transform_item` (and `_sample_points` for better lasso) | Moving or copying raises `TypeError` |
| `core/storage.py` | `item_to_dict` and `item_from_dict` | **Saving the page fails** |
| `drawing/render.py` | A branch in `draw_item` | It is invisible |
| `constants.py` | Raise `FILE_VERSION` | Older Slate silently drops your items |
| `tests/` | A save and load round trip | |

Then create items from a gesture as above. Remember not to modify an item after it is on a page.

---

## Add a colour

Palette colours are in `_HUES` in `constants.py`: `key, label, light, normal, dark`. Adding a row adds a column of three swatches. The CSS and options grid follow automatically.

Files store the colour values, not the keys, so changing a colour does not alter existing drawings.

---

## Ask the user something

Use `window/dialogs.py`:

```python
dialogs.ask(window, "Heading", "Explanation.",
            [("cancel", "Cancel", None), ("ok", "Do It", Adw.ResponseAppearance.SUGGESTED)],
            lambda response: response == "ok" and do_it())
```

Dialogs are asynchronous: continue your work in the callback.

---

## Change the file format

See [File Format](File-Format#changing-the-format).
