# The Canvas

`canvas/`. `InfiniteCanvas` is a `Gtk.DrawingArea` showing one page. It is composed of small objects, each with one job:

| Attribute | Class | Job |
| --- | --- | --- |
| `canvas.input` | `InputRouter` | Events to gestures. See [Input and Pen Handling](Input-and-Pen-Handling) |
| `canvas.gesture` | a `Gesture` or `None` | The drag in progress |
| `canvas.selector` | `Selector` | Selection and clipboard-style edits |
| `canvas.editor` | `TextEditor` | Typing |
| `canvas.laser` | `LaserTrails` | Laser trails |
| (draw function) | `Painter` | See [Rendering and Export](Rendering-and-Export) |

Other public members: `page`, `document`, `tools`, `host`, `pointer` (last position, screen), `hovering`, and the view methods `screen_to_world`, `world_to_screen`, `zoom_at`, `zoom_center`, `pan_by`, `center_on`, `reset_view`, `view_size`, `visible_world_rect`, `hover_point`.

Two attributes are set by the window: `discard_on_close` and `save_warning`.

## The host interface

The canvas reports outwards only through `host`:

| Method | Called when |
| --- | --- |
| `canvas_changed()` | The page's content changed |
| `canvas_pressed()` | Any press began on the canvas |
| `selection_changed()` | The selection went from empty to non-empty, or back |
| `layer_blocked()` | Someone tried to edit a hidden layer |
| `view_changed()` | The cached picture was rebuilt: pan, zoom, resize or content |

## What a press does

`InfiniteCanvas._new_gesture()` checks in this order:

1. Pan requested (middle button) or Space held: `Pan`
2. Laser tool, and not the eraser end: `LaserDrag`
3. Selected layer hidden: nothing, and `layer_blocked()`
4. Eraser end, or an eraser tool: `Erase`
5. Text tool: the editor handles it
6. Select tool: `Selector.press()` returns `Transform`, `Lasso` or nothing
7. Line or Shape tool: `ShapeDrag`
8. Otherwise: `Freehand`

The order matters. Panning and the laser work on hidden layers because they come first.

## The Gesture interface

```python
class Gesture:
    cursor = None          # cursor name while running
    is_erasing = False     # show the eraser ring
    def move(self, samples): ...    # samples: [(x, y, pressure, tilt)] screen
    def finish(self): ...           # commit to the page
    def cancel(self): ...           # stop timers; change nothing
    def draw(self, cr): ...         # unfinished work, world coordinates
    def hidden_items(self): ...     # page items this gesture draws itself
```

The base class does nothing, and is used as the "ignored press".

| Gesture | Notes |
| --- | --- |
| `Pan` | Moves the offset by the drag distance |
| `Freehand` | Builds the stroke; handles hold-to-snap |
| `ShapeDrag` | Drags out a `Line` or `Shape`; Shift constrains; under 3 px is discarded |
| `Erase` | Both erasers; one undo step |
| `LaserDrag` | Feeds the laser; changes nothing |
| `Lasso` | Collects a loop, then sets the selection |
| `Transform` | Moves or resizes the selection |

### Freehand details

- Points closer than 0.6 px to the previous one are dropped.
- Width = base width x pressure factor x tilt factor, divided by zoom, then blended 35/65 with the previous width to hide jitter.
- The whole stroke's alpha follows the average tilt.
- The highlighter uses an even width and ignores pressure and tilt.
- **Hold to snap:** the gesture remembers where the pointer last moved more than 5 px. A timer checks every 60 ms whether it has rested for `settings["snap_hold"]`. After snapping, a line's end still follows the pen.
- A snapped stroke is committed as **two** undo steps: add the rough stroke, then replace it. One undo restores the rough drawing.

### Erase details

The stroke eraser removes items as it touches them and records `(index, item)` pairs. The pixel eraser replaces items with their pieces and remembers the list from before. Both skip pictures.

## Selection

`Selector.items` (also `canvas.selection`) always refers to items on the selected layer. The window clears the selection when you change layer, tool or tab, and before undo.

| Method | Does |
| --- | --- |
| `set(items)`, `clear()` | Change selection and notify |
| `prune()` | Drop items that no longer exist |
| `press(x, y)` | Interpret a press, return a gesture |
| `delete()`, `duplicate()`, `copy()`, `select_all()` | Commands |
| `paste(items, at)` | Paste copies at a point, under the pointer, or mid-view |
| `paste_picture(...)` | Make an `ImageItem` that fits the view and paste it |
| `add_pdf_pages(layer, pages)` | Insert imported pages |
| `replace(items, selection)` | The one undoable edit the others use |

Distances: handle reach 16 px, tap versus drag 4 px, double-tap slack 14 px (pens jitter). Double-tap timing follows the desktop's double-click time.

**PDF pages** are special-cased in `press()`: an unselected page under the pointer starts a `Lasso` with `under=page`. If the loop catches nothing, the page is selected. This lets you circle writing on a full-screen page, and makes a shaky pen tap work.

## Text

`TextEditor.edit` holds the text in progress. Editing an existing item **removes it from the page** and draws it from the editor, until `commit()`:

| Outcome | Result |
| --- | --- |
| New text with content | added |
| Existing text unchanged | put back, no undo step |
| Existing text changed | replaced, one undo step |
| Emptied | removed |

`commit()` is called before anything that needs a settled page: undo, save, export, switching tab, tool or layer. `canvas.cancel_gesture()` does this and also finishes any drag.

Ordinary characters arrive through the input method (so accents and non-Latin input work) via `insert()`. `handle_key()` deals with Enter, Escape, Backspace and Ctrl+V.

## Laser

Trails are lists of `(x, y, time)` in world coordinates. A 16 ms timer ages them and stops itself when nothing is left. Nothing touches the page.

## Cursor

`update_cursor()` picks: the gesture's cursor, a grab hand while Space is held, none while the eraser ring or laser dot is showing, a text beam for Text, an arrow for Select, otherwise a crosshair.
