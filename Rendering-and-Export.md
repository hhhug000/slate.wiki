# Rendering and Export

`drawing/render.py`, `drawing/media.py`, `drawing/export.py` and `canvas/painting.py`.

## Drawing items

`draw_item(cr, item, scale, full_detail)` draws any item into a cairo context that is already in **world** coordinates, with round caps and joins set.

### Strokes

- Samples are joined with quadratic curves through the midpoints between points, which turns a polyline into a smooth line.
- Cairo can only use one width per path, so a new path starts when the width changes by more than 6% (`WIDTH_TOLERANCE`). Fewer paths are faster.
- A see-through stroke is drawn opaque into a temporary group and composited once. Otherwise the overlapping round ends would show as darker beads.
- Alpha at or below 0.5 uses **multiply** blending, which keeps dark ink dark under a highlighter.

### Lines, shapes, text

Arrow shafts stop short of the tip so the round cap does not poke through. Text uses the `Sans` font through Pango. `measure_text()` gives sizes without a drawing context.

### Pictures

`draw_image` picks a **level**: 0 is full size and each step halves it, as long as the result still covers the pixels on screen. `full_detail=True` forces level 0, used for export.

## The image cache

`drawing/media.py` holds one cache of decoded surfaces, keyed by picture and level, limited to 256 MB, dropping the least recently used. A picture that cannot be decoded is drawn as a grey box and retried later.

Decoding goes through `Gdk.Texture` and `Gdk.TextureDownloader`, asking for the same byte layout cairo's `ARGB32` uses. The layout depends on the machine's byte order, handled by `CAIRO_FORMAT`.

## Incoming pictures and PDFs

`prepare_image(data)` keeps PNG and JPEG as they are. It re-encodes other formats to PNG, applies camera rotation, and shrinks anything over 4096 pixels on a side.

`PdfDocument` renders pages to PNG at about two pixels per world unit, at most 3000 pixels on a side, and refuses more than 200 pages. If Poppler is missing, importing fails with a message and the rest of Slate works.

## The dot grid

Dots are drawn in screen space. The world spacing doubles or halves as you zoom, so they stay between 14 and 56 pixels apart.

## Painting a frame

Redrawing thousands of strokes for every pen movement would be far too slow. `Painter` keeps two bitmaps:

```
screen = [ background, grid, layers up to the selected one ]   cached
       + [ the unfinished stroke or the text being typed    ]   drawn live
       + [ layers above the selected one                    ]   cached
       + [ selection box, eraser ring, laser                ]   drawn live
```

So the live stroke appears **in its own layer**, under the layers above it.

The cache is rebuilt when any of these change: page version, selected layer, offset, scale, widget size, whether a gesture is hiding items, or the grid setting. While rebuilding, items outside the view are skipped.

**If you add something that affects how the cached part looks, add it to the key in `Painter.paint`**, or the screen will not update.

After a rebuild the window is told, on the next idle, so the minimap and zoom label update. Widgets must not be changed during a draw.

## Export

`drawing/export.py` returns bytes; `window/exporting.py` writes them.

| Output | Detail |
| --- | --- |
| PNG | The visible content plus a 32 unit margin, 2 pixels per unit, at most 8000 pixels on a side |
| PDF | One page per canvas, sized to content, 0.75 points per unit, at most 14400 points |

Hidden layers and the dot grid are left out. A blank page raises `NothingToExport`.

**Imported PDFs:** if a page has `paper` images and the centre of every other item lies on one of them, the PDF has one page per paper, in layer order. Otherwise it is one large page, so nothing written outside is cut off.

PDF output is vector for ink, shapes and text. Imported pages and pictures are bitmaps.
