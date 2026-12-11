`window/`. `SlateWindow` would be enormous if it did everything, so each job is a small object that holds a reference to the window.

| Attribute | Class | File |
| --- | --- | --- |
| `window.documents` | `Documents` | `documents.py` |
| `window.importer` | `Importer` | `importing.py` |
| `window.exporter` | `Exporter` | `exporting.py` |
| `window.clips` | `Clipboard` | `clipboard.py` |
| `window.home_actions` | `HomeActions` | `home.py` |
| `window.layer_actions` | `LayerActions` | `layers.py` |
| `window.tool_ui` | `ToolController` | `tool_state.py` |
| `window.preferences` | `PreferencesController` | `preferences.py` |

## main.py

Holds what is left:

- **Tabs:** `tabs()`, `canvases()`, `current_canvas()`, `tab_for(path)`, `add_page()`, `show_tab()`, `close_tab()`
- **Views:** the editor and Home (`show_home`, `toggle_home`, `in_editor`), fullscreen
- **Refreshing:** `update_titles()`, `update_actions()`, `update_selection_bar()`
- **Host methods** for canvases
- **Editing:** `history("undo" or "redo")`, `clear_layer()`
- **Keyboard:** Space, Shift and window-handled shortcuts
- **Messages:** `toast(message, timeout)`

`current_canvas()` is `None` on Home. Most commands start by checking it.

## Views

A `Gtk.Stack` holds `editor` and `home`. Switching also shows or hides header widgets: the tab bar, undo and redo, clear and Layers belong to the editor; **Select** belongs to Home.

## layout.py

Builds widgets and assigns the ones needed later to the window. It contains no behaviour. The main menu is the `MAIN_MENU` table.

The editor is a `Gtk.Overlay`: the tab view underneath, with the bottom-centre bars, the layers panel (top right) and the navigator (bottom right) on top.

## actions.py

The table of every command. Three kinds:

| Kind | Example | Defined with |
| --- | --- | --- |
| Simple | `win.undo` | a name and a function |
| Value | `win.tool::eraser`, `win.color`, `win.arrow`, `win.shape`, `win.fill`, `win.text-size` | a change handler |
| On or off | `win.pressure`, `win.dashed`, `win.snap`, `win.layers` | a change handler |

`update_actions()` and `update_selection_bar()` enable and disable them.

## tool_state.py

When the tool changes: remember the eraser kind, commit text, clear selection and laser as appropriate, close a mismatched options bar, and show that tool's colour on the dot.

When a colour changes: apply to text being typed, and switch from an eraser back to the pen.

It also opens and closes the options bar. A press anywhere else closes it, reported from three places: a window-wide click gesture, the canvas (`canvas_pressed`), and the pen bridge (`on_tap`).

## clipboard.py

Copied items are held in `clips.items`. Copying also places a marker on the system clipboard, so an older picture there is not pasted instead. Pasting chooses between them, and reads pictures, file lists or PDF data asynchronously.

## importing.py

Open, drag and drop, and paste all end in `Importer.insert(files, canvas, at)`, where `files` is `[(name, bytes)]`. PDF data is recognised by its header, not its name. If the user has switched tabs meanwhile, nothing is inserted.

`.slate` files are not "inserted": they are opened by `documents`.

## exporting.py

Asks for a path, then writes PNG or PDF bytes, or a multi-page `.slate`. See [Rendering and Export](Rendering-and-Export).

## home.py and layers.py

The Home view and Layers panel only report what was clicked. These classes act. For example `HomeActions.reveal(path)` asks GTK's `Gtk.FileLauncher` to show a file in the desktop's file manager, and reports a failure with a message instead of raising. `LayerActions._edit()` is the single route for layer changes: finish input, clear selection, change the page, repaint, save.

## dialogs.py

`ask()` (an alert with buttons), `ask_name()`, `choose_save_path()`, `file_filters()`, `start_in()`. Use these instead of building dialogs inline.
