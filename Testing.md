## Running

```sh
python3 -m unittest discover -s tests -t .   # logic tests: fast, no display
tools/ui-tests.sh                            # window tests: about a minute, needs mutter
```

Run both after any change. The first command skips the window tests, so no windows pop up unexpectedly.

To run one test:

```sh
python3 -m unittest tests.test_snapping
tools/ui-tests.sh -k test_erasers
```

`tools/ui-tests.sh` starts an invisible Wayland session with `mutter` (the GNOME compositor, installable on any desktop), sets `SLATE_UI_TESTS=1`, runs `tests/test_ui.py` and shuts the session down.

## What is where

| File | Covers |
| --- | --- |
| `test_model.py` | Strokes, undo, pixel erasing |
| `test_items.py` | Lines, shapes, text: hits, erasing, saving |
| `test_layers.py` | Layers, their undo and file format |
| `test_selection.py` | Lasso, transforms, PNG and PDF export |
| `test_snapping.py` | Shape recognition on jittery input |
| `test_storage.py` | Loading and rejecting files |
| `test_files.py` | Saving, outside changes, recent list, converting old pages |
| `test_media.py` | Pictures, pixel colours, PDF rendering |
| `test_settings.py` | Preferences and the shortcut list |
| `test_input.py` | Pressure, tilt and sample filtering |
| `test_architecture.py` | The layering rules, unused imports, docstrings |
| `test_ui.py` | The real application |

## The window tests

`tests/ui_driver.py` is the **only** place that knows how to poke the app: simulated mouse and pen, keys, dialog buttons, files. `test_ui.py` reads as behaviour. When you rename internals, fix the driver, not the tests.

A test looks like this:

```python
class StampTests(UiCase):
    def test_stamp_places_one_dot(self):
        ui = self.ui
        ui.tool("stamp")
        ui.click(300, 300)
        self.assertEqual(self.kinds(), ["Shape"])
        ui.action("undo")
        self.assertEqual(ui.page.items, [])
```

(`stamp` is the example tool from [Recipes](Recipes).)

Each test gets a fresh window and a temporary folder. The functions in `slate.paths` are replaced, so **tests never touch your real files or preferences**. Keep it that way: any new location Slate writes to must go through `paths.py` and be replaced in `UiCase.setUp`.

### Errors in callbacks

GTK prints exceptions raised in callbacks and carries on, so a test could pass while something is broken. `UiCase` captures them and fails the test.

### Timing

GTK is asynchronous. Use `pump(seconds)` to let timers and animations run. Common waits:

| Waiting for | About |
| --- | --- |
| A dialog or sliding bar | 0.4 s |
| A switch to change after a tap | 0.4 s |
| Autosave | 1.8 s |
| PDF pages to render | 1 s |

## Not covered

Check these by hand when you change related code:

- A real tablet and its driver
- The system's file and folder choosers, and the file manager that "Show in File Manager" opens (the window test replaces `Gtk.FileLauncher` with a stand-in)
- Dragging from another application
- Copying from another application
- Typing with an input method
- Appearance
