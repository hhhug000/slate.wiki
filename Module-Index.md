# Module Index

All paths are under `src/slate/`.

## Top level

| Module | Contents | Read about it in |
| --- | --- | --- |
| `__init__.py` | GTK version requirements and `__version__` | |
| `__main__.py` | `python3 -m slate` | |
| `app.py` | `SlateApp` and `main()` | [From Entry Point to Main Loop](From-Entry-Point-to-Main-Loop) |
| `constants.py` | Colours and tuning values | [Contributing](Contributing#tuning-values) |
| `tools.py` | Tool names and `ToolState` | [The Canvas](The-Canvas) |
| `paths.py` | Where Slate's data and icons live | [Files and Saving](Files-and-Saving) |
| `icons/` | The bundled toolbar icons | [Widgets](Widgets) |

## core/

| Module | Contents | Read |
| --- | --- | --- |
| `model.py` | The five item classes | [Data Model and Undo](Data-Model-and-Undo) |
| `page.py` | `Page`, `Layer`, undo and redo | [Data Model and Undo](Data-Model-and-Undo) |
| `erasing.py` | Hit testing and cutting | [Geometry, Erasing and Snapping](Geometry-Erasing-and-Snapping) |
| `geometry.py` | Bounds, lasso, transforms | same |
| `snapping.py` | Shape recognition | same |
| `storage.py` | The JSON format | [File Format](File-Format) |
| `files.py` | `Document`, `Recent`, atomic writes, converting old pages | [Files and Saving](Files-and-Saving) |
| `images.py` | `ImageSource`, picture bytes | [Files and Saving](Files-and-Saving) |
| `settings.py` | `Settings` | [Settings and Shortcuts](Settings-and-Shortcuts) |
| `shortcuts.py` | The list of commands and default keys | [Settings and Shortcuts](Settings-and-Shortcuts) |

## drawing/

| Module | Contents | Read |
| --- | --- | --- |
| `render.py` | Drawing each item type and the dot grid | [Rendering and Export](Rendering-and-Export) |
| `media.py` | Image decoding and cache, PDF rasterizing | same |
| `export.py` | PNG and PDF export | same |

## canvas/

| Module | Contents | Read |
| --- | --- | --- |
| `widget.py` | `InfiniteCanvas` | [The Canvas](The-Canvas) |
| `gestures.py` | Pan, Freehand, ShapeDrag, Erase, LaserDrag | same |
| `selection.py` | `Selector`, `Lasso`, `Transform` | same |
| `text.py` | `TextEditor` | same |
| `laser.py` | `LaserTrails` | same |
| `painting.py` | `Painter` and the layer cache | [Rendering and Export](Rendering-and-Export) |
| `input.py` | `InputRouter` | [Input and Pen Handling](Input-and-Pen-Handling) |

## pen/

| Module | Contents | Read |
| --- | --- | --- |
| `stylus.py` | Reading samples from events | [Input and Pen Handling](Input-and-Pen-Handling) |
| `clicks.py` | `PenClickBridge` | same |

## widgets/

| Module | Contents | Read |
| --- | --- | --- |
| `toolbar.py` | The floating toolbar | [Widgets](Widgets) |
| `tool_options.py` | Per-tool options bar | same |
| `layers_panel.py` | Layers list | same |
| `navigator.py` | Minimap and zoom buttons | same |
| `home.py` | Grid of recent files | same |
| `preferences.py` | The Preferences dialog | [Settings and Shortcuts](Settings-and-Shortcuts) |
| `keys.py` | Reading and showing key combinations | same |
| `style.py` | CSS | [Widgets](Widgets) |

## window/

| Module | Contents | Read |
| --- | --- | --- |
| `main.py` | `SlateWindow`: tabs, views, keyboard, host methods | [The Window](The-Window) |
| `layout.py` | Building widgets and the main menu | same |
| `actions.py` | Every `win.*` action | same |
| `documents.py` | Opening, saving, autosave, closing | [Files and Saving](Files-and-Saving) |
| `tool_state.py` | Tool, colour and option changes | [The Window](The-Window) |
| `preferences.py` | Applying settings and shortcuts | [Settings and Shortcuts](Settings-and-Shortcuts) |
| `clipboard.py` | Copy and paste | [The Window](The-Window) |
| `importing.py` | Open, drop, pictures, PDFs | same |
| `exporting.py` | PNG, PDF, all tabs in one file | same |
| `home.py` | Home view actions | same |
| `layers.py` | Layers panel actions | same |
| `dialogs.py` | Shared dialogs | same |

## Outside the package

| Path | Contents |
| --- | --- |
| `run.py` | Run from the source tree |
| `pyproject.toml` | Packaging |
| `tests/` | See [Testing](Testing) |
| `tools/ui-tests.sh` | Runs the window tests invisibly |
