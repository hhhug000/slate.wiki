# From Entry Point to Main Loop

What happens between typing `./run.py` and the window waiting for you to draw. Open the files beside this page and follow along.

## 1. Four ways in, one way on

| You run | What starts |
| --- | --- |
| `./run.py` | `run.py` |
| `python3 -m slate` | `src/slate/__main__.py` |
| `slate` (after installing) | the console script from `pyproject.toml`: `slate.app:main` |
| `python3 -c "from slate.app import main; main()"` | the same function |

All of them end by calling `slate.app.main()` and passing its result to `sys.exit`.

`run.py` does one extra thing first: it puts `src/` on Python's import path, so the `slate` package can be found without installing it.

## 2. Importing `slate` prepares GTK

The first import of anything in `slate` runs `slate/__init__.py`, which calls `gi.require_version(...)` for GTK 4, GDK, libadwaita, Pango and GdkPixbuf. GTK refuses to load a library without a version, so this must happen before any `from gi.repository import ...`.

Importing `Gtk` also **initialises GTK and opens the display**. This matters later: `do_startup` can ask GTK for its settings before libadwaita has started, because the display already exists.

Python then imports the rest of the application. Importing creates classes and a few module-level objects (the colour palette, the image cache) but starts nothing. There is no code at import time that opens windows or reads your files.

## 3. `main()`

`slate/app.py`:

```python
def main(argv=None):
    argv = list(sys.argv if argv is None else argv)
    if "--debug-input" in argv:
        argv.remove("--debug-input")
        stylus.DEBUG_INPUT = True
    return SlateApp().run(argv)
```

`--debug-input` is Slate's own flag, so it is removed before GTK sees the argument list and rejects it as unknown.

`SlateApp()` is an `Adw.Application` created with two things (`SlateApp.__init__`):

- an **application id**, `io.github.slate_whiteboard.Slate` (`APP_ID` in `constants.py`)
- the `HANDLES_OPEN` flag, which says that file names on the command line should be handed to us as files, not ignored

Nothing visible exists yet. `.run(argv)` is where control passes to GIO.

## 4. `Gio.Application.run()`

This single call does everything until you quit:

```mermaid
sequenceDiagram
    participant M as main()
    participant G as Gio.Application.run
    participant A as SlateApp
    participant W as SlateWindow
    M->>G: run(argv)
    G->>G: register on the session bus under the application id
    alt another copy already owns that id
        G-->>G: forward the request to it, then return
    else this is the first copy
        G->>A: do_startup()
        alt files named on the command line
            G->>A: do_open(files)
        else no files
            G->>A: do_activate()
        end
        A->>W: create the window
        G->>G: run the main loop
    end
    G-->>M: exit status
```

### Only one copy runs

If Slate is already running, a second `./run.py` **does not start a second window**. It asks the first copy to present itself (or to open the files you named), and exits. This prevents two windows autosaving the same file.

> **When testing, remember this.** A test run that forgets to opt out will talk to your real, running Slate. The window tests set `NON_UNIQUE`, so they never do.

## 5. `do_startup`

Runs once in the first copy, before any window:

1. **Clear GTK's old dark-mode flag.** KDE writes `gtk-application-prefer-dark-theme` into GTK's settings file, and libadwaita complains if it sees it. Slate remembers whether it was set (`wants_dark`) and clears it for this process.
2. **`Adw.Application.do_startup(self)`.** Calls the parent, which starts libadwaita. The order matters: step 1 must come first.
3. **Load the stylesheet** (`widgets/style.py`) into the display.
4. **Add the bundled icons** (`src/slate/icons`) to the icon search path, so the toolbar icons work with any icon theme.

## 6. `do_activate` and `do_open`

Both create the window if there is none (`self.get_active_window() or SlateWindow(self)`) and call `present()`.

`do_open` then hands each file to `window.importer.load()`, which opens `.slate` files and adds PDFs and pictures to the current page.

## 7. `SlateWindow.__init__`

The order here is deliberate. Each step needs the ones before it.

| # | Step | Why this position |
| --- | --- | --- |
| 1 | Load `Settings`, create `ToolState`, `Recent`, `OldLibrary` | Everything reads them |
| 2 | Create the controllers: documents, importer, exporter, clipboard, home, layers, tools, preferences | They only store a reference to the window, so they can exist before it has widgets |
| 3 | `actions.install(window)` | Buttons refer to actions **by name**, so the actions must exist before the buttons |
| 4 | `layout.build(window)` | Creates every widget and attaches them to the window |
| 5 | Create `PenClickBridge`, then `_connect_signals()` | Needs the tab view from step 4 |
| 6 | `preferences.apply_all()` | Sets the colour scheme, registers keyboard shortcuts and fills in tooltips, which need the widgets |
| 7 | `show_home()` or `add_page()` | The first thing you see: Home if there are recent files (or old pages to convert), else a blank page |

`add_page()` creates a `Document`, an `InfiniteCanvas`, and a tab for it. The canvas constructor creates its own helpers: the text editor, selector, laser, input router and painter. The input router attaches all the GTK event controllers.

## 8. The main loop

When `do_activate` returns, GIO runs the **GLib main loop**. From here on, almost nothing happens unless something wakes the loop. It waits.

The loop wakes for:

| Source | Example in Slate |
| --- | --- |
| Input events from the display | A pen touches down; a key is pressed |
| Timers | Autosave 1.2 s after a change; the laser trail fading; the hold-to-snap check every 60 ms |
| Idle callbacks | Rendering the next PDF page; telling the window a redraw finished |
| Asynchronous results | A file dialog closing; clipboard data arriving |

**The first frame is drawn here, not during construction.** In the trace below, `Painter.paint` appears after the loop has started. Building widgets only describes them; GTK paints them once the loop runs.

Everything runs on this one thread, so a slow handler freezes the window. That is why PDF pages are rendered one per idle step.

### How an event reaches your code

For a pen touching the canvas:

1. The compositor delivers the event to GTK.
2. GTK finds the widget under it, and offers it to that widget's **controllers**.
3. `Gtk.GestureStylus` (created in `canvas/input.py`) fires its `down` signal.
4. That calls `InputRouter.on_stylus_down`, and from there the path in [Walkthroughs](Walkthroughs#drawing-a-pen-stroke).

For a keyboard shortcut, the window's key controller sees the key first (capture phase), then GTK's accelerator system, then the focused widget. See [Settings and Shortcuts](Settings-and-Shortcuts#two-routes-for-a-key).

## 9. Shutting down

1. You close the window. GTK emits `close-request`, which `SlateWindow` handles in `_on_close_request`.
2. Pending preference changes are saved. Then `Documents.on_close_window` writes every file, and if unsaved work remains it **cancels the close** and asks Save As, Discard or Cancel for one page at a time.
3. When nothing is left to ask, the window is destroyed.
4. `Adw.Application` quits automatically when its last window is gone.
5. `Gio.Application.run` returns the exit status, `main()` returns it, and `sys.exit()` ends the process.

## What the code does, in the order it runs

These are real traces: the functions of interest, indented by call depth, captured from actual runs.

**No arguments, no recent files (first run):**

```
app.main
Gio.Application.run: parses arguments, then runs the main loop
  SlateApp.do_startup
  SlateApp.do_activate
    SlateWindow.__init__
      actions.install
      layout.build
      SlateWindow._connect_signals
      PreferencesController.apply_all
      SlateWindow.add_page
  Painter.paint
```

**No arguments, with recent files:**

```
  SlateApp.do_startup
  SlateApp.do_activate
    SlateWindow.__init__
      actions.install
      layout.build
      SlateWindow._connect_signals
      PreferencesController.apply_all
      SlateWindow.show_home
```

No `Painter.paint`: Home is showing, and no canvas is on screen yet.

**With a file argument (`./run.py lesson.slate`):**

```
  SlateApp.do_startup
  SlateApp.do_open
    SlateWindow.__init__
      ...
      SlateWindow.add_page
    Importer.load
      Documents.open
        SlateWindow.add_page
  Painter.paint
```

`do_open` replaces `do_activate`, and then the file is opened. If you had no recent files, the window first made its usual blank page, so you end up with that page and the file side by side. An untouched blank page costs nothing: closing it never asks.

## Where to read next

- The per-object story of the window: [The Window](The-Window)
- What a press does once the loop delivers it: [Walkthroughs](Walkthroughs) and [The Canvas](The-Canvas)
- GTK terms used above (signals, controllers, actions): [GTK Primer](GTK-Primer)
