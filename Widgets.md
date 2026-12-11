`widgets/`. These draw controls and report what the user did. They do not change page content.

## FloatingToolbar (toolbar.py)

Tool buttons, one colour dot and a thickness slider with a preview.

- Tools are listed in the `TOOLS` table: `(tool, icon, tooltip, note)`.
- Tool buttons are bound to `win.tool`, so the pressed state follows the action.
- `on_tool_clicked(name)` fires on every click, even on the active tool, so the options bar can toggle. The colour dot reports `"color"`.
- The slider is logarithmic: `slider_to_width` and `width_to_slider`.

## ToolOptions (tool_options.py)

A `Gtk.Revealer` with a stack of pages. `PAGES` maps a tool (or `"color"`) to a page:

| Page | Shown for | Contents |
| --- | --- | --- |
| `pen` | Pen | Pressure, Snap shapes |
| `color` | colour dot, Highlighter | the palette |
| `select` | Select | Select all |
| `eraser` | both erasers | size slider and preview |
| `line` | Line | arrowheads, dashed |
| `shape` | Shape | kind, fill |
| `text` | Text | three sizes |

A tool with no entry, such as the laser, has no options bar.

## LayersPanel (layers_panel.py)

Rows top layer first, each an eye button and a name button, with five buttons underneath. It takes an `actions` object providing `select`, `toggle`, `add`, `move_up`, `move_down`, `rename`, `delete`. `refresh(page)` rebuilds it.

## Navigator and Minimap (navigator.py)

The minimap shows all visible items and a box for the current view.

- Items are rendered into a small bitmap once per page version, then just rescaled while panning.
- The map's scale is **frozen during a drag**. Otherwise moving the view would rescale the map under the pointer, and the view would run away.
- `refresh()` coalesces many calls into one redraw every 80 ms.

## HomeView (home.py)

A `Gtk.FlowBox` of cards: New Page, Open File, then one per recent file with a thumbnail. It takes an `actions` object providing `new`, `browse`, `open`, `rename`, `reveal`, `delete`, `forget`, `migrate`. Files are identified by path.

The per-card menu (Open, Rename, Show in File Manager, Remove from Home, Delete File) is a button laid **over** the card, because a button cannot sit inside a button. Each entry is a plain button, so a pen can use it. To add an entry, add a line to the list in `HomeView._menu_button` and a method to `HomeActions`. Selection mode hides those menus and shows a bottom bar. The banner at the top appears while old-library pages remain.

## PreferencesDialog (preferences.py)

See [Settings and Shortcuts](Settings-and-Shortcuts).

## Style (style.py)

All CSS is in one string, loaded by `app.py`. Swatch classes are generated from the palette in `constants.py`.

| Class | Used for |
| --- | --- |
| `floating-toolbar` | Toolbar, options, selection bar, panels |
| `swatch`, `swatch-<colour>` | Colour dots |
| `layer-row`, `selected-layer` | Layers panel |
| `canvas-card`, `ticked`, `card-menu`, `card-check`, `thumbnail` | Home |

Toasts have a large bottom margin so they clear the toolbar.

## Icons

SVG files in `src/slate/icons/`, named `slate-*-symbolic.svg`, 16 by 16. GTK recolours symbolic icons, so **draw them as filled shapes**. Outline-only icons have rendered blank or solid. They are packaged through `pyproject.toml` and added to the icon theme at startup.
