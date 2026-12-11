# Data Model and Undo

`core/model.py` and `core/page.py`. Pure Python, no GTK.

## Items

All items have a bounding box: `min_x`, `min_y`, `max_x`, `max_y`, in world units. It is used to skip off-screen items when drawing and to reject hit tests cheaply. `item.intersects(min_x, min_y, max_x, max_y)` tests overlap.

All item classes use `__slots__`, which keeps memory low with thousands of strokes. Add a new attribute to `__slots__` or assigning it will fail.

Items compare by identity. Two identical strokes are different items, which is why `set()` and `dict` keys of items work as you would hope.

### Stroke

Freehand ink.

| Attribute | Meaning |
| --- | --- |
| `points` | `[(x, y, width)]`. Width varies along the stroke |
| `color` | `(r, g, b, a)`, each 0 to 1 |

`add_point()` extends the bounding box, including half the width. `points_for_scale(scale)` returns fewer points when zoomed out, cached for each power-of-two zoom level.

Alpha carries meaning:

| Alpha | Meaning |
| --- | --- |
| 1.0 | Normal ink |
| about 0.72 to 1.0 | A tilted pen |
| 0.4 | Highlighter. Anything at or below 0.5 is drawn with multiply blending |

### Line

`x0, y0, x1, y1`, `width`, `color`, `arrow_start`, `arrow_end`, `dashed`, and `head` (arrowhead length in world units). `set_end()` moves the second end and updates the box.

### Shape

`kind` is `rect`, `ellipse` or `triangle`. `fill` is `none`, `tint` or `solid`. It spans the corners `(x0, y0)` and `(x1, y1)`, in either order.

- `box()` returns the corners sorted.
- `outline()` returns the border as points. Ellipses become a 72-sided polygon. Triangles are always isosceles with the point at the top.
- `contains()` tests the filled area.

### TextItem

`x, y` (top left), `text` (may contain newlines), `size` (font size in world units), `color`, and the measured `width` and `height`. It caches a Pango layout in `_layout`.

### ImageItem

`source` (an `ImageSource` holding the bytes), `x, y, width, height` on the page, `pixel_width, pixel_height` of the picture, and `paper` (true for an imported PDF page). Copies share one `source`, so duplicating a large page costs almost nothing.

## Layers and pages

`Layer(name, items, visible)`. Later items draw over earlier ones. `Page.layers[0]` is the bottom layer.

A `Page` holds `title`, `layers`, `active`, the view (`offset_x`, `offset_y`, `scale`), `undo_stack`, `redo_stack` and `version`.

| Member | Returns |
| --- | --- |
| `page.layer` | The selected `Layer` |
| `page.items` | The selected layer's list (readable and assignable) |
| `page.visible_items()` | Items of all visible layers, bottom first |
| `page.has_items()` | True if any layer holds anything |

## Changing a page

### One complete edit

```python
page.add_item(item)        # append, undoable
page.set_items(new_list)   # replace the layer's contents, undoable
page.clear()               # empty the layer; False if already empty
```

### Many small changes, one undo step

Erasing a drag across twenty strokes should undo at once. Use the methods that do **not** record, then record once:

```python
before = list(page.items)           # copy first
page.replace_item(index, pieces)    # no history
page.insert_item(index, item)       # no history
index = page.remove_item(item)      # no history
page.record_replacement(before)     # one undo step
```

The stroke eraser instead collects `(index, item)` pairs from `remove_item` and calls `page.record_removals(pairs)`.

**If you change items and record nothing, undo will be wrong** and may raise, because an older change expects the list to be as it left it.

### Layers

| Method | Effect | Undoable |
| --- | --- | --- |
| `add_layer()` | New empty layer above the selected one, and selects it | yes |
| `delete_layer(layer)` | Refuses to delete the last one | yes |
| `move_layer(layer, step)` | Positive is up | yes |
| `set_active(layer)` | Selection | no |
| `rename_layer(layer, name)` | | no |
| `set_layer_visible(layer, visible)` | | no |

## Undo and redo

Four change classes, each with `undo(page)` and `redo(page)`:

| Class | Records | Used by |
| --- | --- | --- |
| `_ItemAdded` | the item | drawing, new shapes and text |
| `_ItemsRemoved` | `(index, item)` pairs | stroke eraser |
| `_ItemsReplaced` | the layer's list before and after | everything else |
| `_LayersChanged` | layer list and selection before and after | layer operations |

Item changes also remember their layer, and select it when undone or redone, so you can see what changed.

Recording a new change empties the redo stack. History is per page, lives in memory only, and is lost when the tab closes.

`_ItemsReplaced` stores two lists of references per edit. That is cheap in memory compared with copying items, but a very long session on a very large page does grow.

## `page.version`

An integer bumped by every change worth repainting or saving. `Painter` includes it in its cache key; `Document` compares it with the last saved value. Raw methods bump it too.
