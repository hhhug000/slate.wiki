# Architecture Overview

Slate is a single-process GTK application. Everything runs on the GTK main thread. There are no background threads.

## The layers

```mermaid
graph TD
    app["app.py: starts GTK"] --> window
    window["window/: tabs, files, menus, clipboard"] --> canvas
    window --> widgets["widgets/: toolbars, panels, home, preferences"]
    window --> pen["pen/: tablet support"]
    canvas["canvas/: the drawing surface"] --> pen
    canvas --> drawing
    widgets --> drawing["drawing/: items to pixels and PDF"]
    drawing --> core["core/: data and files, no GTK"]
    widgets --> core
    canvas --> core
```

A folder may only import from folders below it. `constants.py` (fixed tuning values) and `tools.py` (the current tool and its options) are shared by everything except `core/`, which may use only `constants.py`. `paths.py` (where Slate keeps its own data) is used by `app.py` and `window/`.

`tests/test_architecture.py` fails if any of this is broken. It also fails on unused imports and on modules without a docstring.

| Folder | Responsibility | May import |
| --- | --- | --- |
| `core/` | Pages, items, undo, file format, saving, settings. Pure Python | nothing else in Slate but constants |
| `drawing/` | Cairo and Pango rendering, image decoding, PDF, export | `core` |
| `pen/` | Reading pressure and tilt; pressing buttons with a pen | only shared modules |
| `canvas/` | The drawing widget: input, gestures, selection, text, painting | `core`, `drawing`, `pen` |
| `widgets/` | Everything around the canvas. They report what the user did | `core`, `drawing` |
| `window/` | Wires it all together | everything below |

## Why the layering matters

- `core/` can be tested without a display, in milliseconds.
- `widgets/` never change your data. They call an `actions` object the window gives them, or trigger a named action.
- `canvas/` does not know the window exists. It talks to a small `host` interface.

So you can usually change one layer while reading only that layer.

## The objects at run time

```mermaid
graph LR
    App[SlateApp] --> Win[SlateWindow]
    Win --> Settings
    Win --> Tools[ToolState]
    Win --> Recent
    Win --> Controllers["Documents, Importer, Exporter, Clipboard, HomeActions, LayerActions, ToolController, PreferencesController"]
    Win --> Tabs[Adw.TabView]
    Tabs --> Canvas["InfiniteCanvas, one per tab"]
    Canvas --> Document
    Document --> Page
    Page --> Layer
    Layer --> Item
    Canvas --> Parts["InputRouter, Selector, TextEditor, LaserTrails, Painter"]
```

Points worth remembering:

- **One `ToolState`** is shared by all tabs. Switching tabs keeps your tool.
- **One `Page` per canvas.** Each page keeps its own pan, zoom, layers and undo history.
- **One clipboard** for copied items, owned by the window, so pasting between tabs works.
- Window controllers are plain objects holding a reference to the window.

## Startup, step by step

The short version. [From Entry Point to Main Loop](From-Entry-Point-to-Main-Loop) has the full story, with traces.

1. `app.main()` handles `--debug-input`, then runs `SlateApp`.
2. `SlateApp.do_startup` clears GTK's old dark-theme flag (see [Debugging and Gotchas](Debugging-and-Gotchas)), loads the CSS and adds the bundled icons.
3. `do_activate` (no files) or `do_open` (files named) creates `SlateWindow`.
4. The window loads settings and the recent list, creates the controllers, installs actions, builds widgets, connects signals, then applies preferences (colour scheme and shortcuts).
5. It shows Home if there are recent files (or old pages to convert), otherwise a blank page.

Actions must be installed **before** the widgets are built, because buttons refer to actions by name.

## How the parts talk

| Mechanism | Used for |
| --- | --- |
| GTK actions such as `win.undo` | Menus, buttons and shortcuts all trigger the same named action |
| The canvas `host` interface | Canvas to window: something changed |
| An `actions` object | `HomeView` and `LayersPanel` to their window controller |
| `Settings.connect(listener)` | Reacting to a changed preference |
| Reading shared state | The canvas reads `ToolState` and `Settings` when it needs them |

There is no event bus and no hidden global state, apart from one image cache in `drawing/media.py` and the `DEBUG_INPUT` flag in `pen/stylus.py`.

Next: [Key Concepts](Key-Concepts).
