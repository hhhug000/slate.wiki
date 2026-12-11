## First steps

1. **Run from a terminal.** GTK prints errors from callbacks and carries on, so a silent "nothing happened" usually has a traceback there.
2. For pen or mouse problems, run `./run.py --debug-input`.
3. For layout and CSS, run with `GTK_DEBUG=interactive` to open the GTK inspector.
4. For deprecation warnings, run with `G_ENABLE_DIAGNOSTIC=1 PYTHONWARNINGS=default`.
5. To rule out your preferences or recent list, run with temporary folders: `XDG_CONFIG_HOME=/tmp/c XDG_STATE_HOME=/tmp/s ./run.py`.

## Symptom to place

| Symptom | Look at |
| --- | --- |
| Screen does not update | `queue_draw()` missing, or the cache key in `Painter.paint` |
| Undo restores the wrong thing | Items changed without recording ([Data Model and Undo](Data-Model-and-Undo)) |
| A press does the wrong thing | `InfiniteCanvas._new_gesture` |
| Selection will not pick something | It is on another layer |
| Shortcut does nothing | Is its action enabled? Is something counted as typing? |
| Shortcut steals typing | It should be window-routed ([Settings and Shortcuts](Settings-and-Shortcuts)) |
| Changes not saved | Does the page have a file? Was `host.canvas_changed()` called? |
| Pen draws but cannot press a button | `pen/clicks.py` |

## Gotchas

Each of these caused a real bug while Slate was being built.

### Input

- **A `GestureStylus` in the capture phase swallows all pen input** to the widgets inside. The pen bridge must stay in the bubble phase.
- **Mouse motion history has no usable coordinates.** Reading it drew lines to the top-left corner.
- **Some drivers send the pen tip as a button that GTK ignores.** Only hover events arrive. Hence the pressure-tip path.
- **A release may never come.** Always allow a new press to recover.
- **Pens jitter.** A tap can move 10 pixels or more. Do not require a tap to be perfectly still.
- `EventControllerLegacy`'s event argument arrives as `None` in PyGObject. Use `controller.get_current_event()`.

### Widgets

- **Menus and popovers are separate surfaces.** To simulate a pen tap on something inside one, use the popover as the root (`tap_widget(item, root=popover)` in `tests/ui_driver.py`). Using the main window picks whatever is underneath.
- `Gtk.Button.activate()` fires `clicked` only after about 250 ms. Emit `clicked` for an immediate response.
- `Adw.ActionRow.activate()` returns nothing, so do not treat its result as failure and carry on.
- `Gtk.DropDown` rows could not be activated from code, so pen users could not use one. Prefer toggle buttons.
- A button cannot contain another button. Overlay them.
- Widgets may not be changed from inside a draw function. Use `GLib.idle_add`.
- Python's `id()` of a destroyed widget can be reused. Mark the widget itself instead of remembering ids.
- Symbolic icons are recoloured by GTK. Outline-only SVGs can render blank or solid; use filled paths.

### GLib and GTK

- **Only one copy of Slate runs per login session.** Starting another, even from a script or test, passes its request to the running one and exits, and any file you name opens in your real window. Test code must set the `NON_UNIQUE` flag. See [From Entry Point to Main Loop](From-Entry-Point-to-Main-Loop).
- A function given to `GLib.idle_add` or `timeout_add` **repeats while it returns something truthy**.
- GLib reads `XDG_*` variables once per process. Changing them later has no effect.
- `Gtk.DropTarget.new()` needs a real type; set more with `set_gtypes()`.
- Clipboard formats from other apps list MIME types, not Python types. Use `union_deserialize_gtypes()`. A texture set by your own process is a *subclass* of `Gdk.Texture`.
- KDE writes `gtk-application-prefer-dark-theme` into GTK's settings file, which libadwaita warns about. `app.py` clears it for this process before Adwaita starts.

### Data

- Items have `__slots__`. A new attribute must be declared.
- Existing text being edited is **not on the page**. Saving passes `overrides_for_save()`; remember this if you add another writer.
- The loader skips items it cannot read, and the next save loses them. Raise `FILE_VERSION` when adding item types.
