# GTK Primer

Only what you need to read Slate. Skip this if you already know GTK 4.

## PyGObject

GTK is a C library. PyGObject exposes it to Python through the `gi` module:

```python
import gi
gi.require_version("Gtk", "4.0")   # must happen before the import
from gi.repository import Gtk
```

Slate does every `require_version` call in `slate/__init__.py`, so importing any `slate` module first is enough.

C functions that return several values return tuples, often with a success flag first:

```python
ok, pressure = gesture.get_axis(Gdk.AxisUse.PRESSURE)
```

## Libraries Slate uses

| Library | For |
| --- | --- |
| `Gtk` | Widgets and input |
| `Adw` (libadwaita) | GNOME-style window, tabs, dialogs, preferences |
| `Gdk` | Devices, cursors, clipboard, textures |
| `Gio` | Files, actions, application |
| `GLib` | Main loop, timers, XDG folders |
| `cairo` | Drawing: paths, strokes, fills, PNG and PDF output |
| `Pango`, `PangoCairo` | Laying out text |
| `GdkPixbuf` | Reading and converting images |
| `Poppler` | Rendering PDF pages |

## Widgets and signals

Widgets form a tree. They emit **signals** you connect to:

```python
button.connect("clicked", self.on_clicked)
```

**Errors raised inside a signal handler do not stop the program.** GTK prints them and carries on. Always run Slate from a terminal while developing.

## The main loop

GTK runs one loop that handles events and timers. Long work freezes the window. To defer or repeat work:

```python
GLib.idle_add(function)                 # run when idle
GLib.timeout_add(milliseconds, function)
```

The function's return value matters: `GLib.SOURCE_REMOVE` (False) runs it once; `GLib.SOURCE_CONTINUE` (True) runs it again. A function returning `None` runs once. Beware of accidentally returning something truthy, which repeats forever.

Slate renders a long PDF one page per idle step for this reason.

## Asynchronous operations

File dialogs and clipboard reads return immediately and call you back:

```python
dialog.open(window, None, done)

def done(dialog, result):
    try:
        gfile = dialog.open_finish(result)
    except GLib.Error:
        return          # cancelled or failed
```

By the time the callback runs, the user may have switched tabs. Slate checks for that.

## Input: event controllers

Input is received by **controllers** and **gestures** attached to a widget:

| Class | Receives |
| --- | --- |
| `GestureStylus` | Pen down, motion, up, hover ("proximity") |
| `GestureDrag` | Press and drag with a mouse button |
| `GestureClick` | Clicks |
| `GestureZoom` | Pinch |
| `EventControllerScroll` | Wheel and touchpad scroll |
| `EventControllerMotion` | Pointer movement, enter, leave |
| `EventControllerKey` | Key presses |

Events travel **down** from the window to the target (capture phase), then back **up** (bubble phase, the default). A handler can stop the journey. Slate's window listens for keys in the capture phase, so it sees them first.

A gesture can *claim* a sequence (it is mine) or *deny* it (not interested).

## Actions

```python
action = Gio.SimpleAction.new("undo", None)
action.connect("activate", handler)
window.add_action(action)                      # now "win.undo"
Gtk.Button(action_name="win.undo")             # wired
app.set_accels_for_action("win.undo", ["<Control>z"])
```

A *stateful* action also holds a value, and toggle buttons bound to it show as pressed automatically. Slate uses this for the tool, colour and options.

## Drawing with cairo

A `Gtk.DrawingArea` calls your draw function with a cairo context. You build paths and fill or stroke them:

```python
cr.set_source_rgb(0, 0, 0)
cr.set_line_width(2)
cr.move_to(0, 0)
cr.line_to(100, 100)
cr.stroke()
```

`cr.translate()` and `cr.scale()` change the coordinate system, which is how pan and zoom work. `cr.save()` and `cr.restore()` bracket such changes. Call `widget.queue_draw()` to ask for a repaint; never draw directly.
