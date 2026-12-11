# Geometry, Erasing and Snapping

`core/erasing.py`, `core/geometry.py`, `core/snapping.py`. Pure functions, well covered by tests.

## Hit testing

`item_hit(item, x, y, radius)` answers whether a circle touches an item. It first rejects by bounding box.

| Item | Test |
| --- | --- |
| Stroke | Distance to each segment, allowing for its width |
| Line | Distance to the segment |
| Shape | Distance to the outline, or inside it when filled |
| Text, image | Distance to the rectangle |

## Pixel erasing

`erase_item(item, centers, radius)` returns:

- `None` if untouched,
- otherwise a list of replacement items, possibly empty.

`centers` holds several circle positions, covering the path since the last movement.

| Item | Result |
| --- | --- |
| Stroke | Remaining pieces, each a new `Stroke` |
| Line | Shorter `Line`s. Arrowheads stay only on original ends |
| Unfilled shape | The outline becomes `Stroke` pieces |
| Filled shape, text | Removed whole |
| Image | Never touched |

How cutting works:

1. **Densify:** add points so neighbours are at most a third of the radius apart. Without this, a long straight segment with two points could not be cut in the middle.
2. **Split:** drop every point whose round end would reach into a circle, and keep the runs of two or more.

For a closed outline, the ring is first rotated to start at an erased point, so one gap does not produce two pieces joined at an arbitrary seam.

## Lasso and transforms

`items_in_lasso(items, polygon)` samples points on each item (stroke points, nine along a line, 24 around a shape, a 3 by 3 grid for text and images) and selects those with **more than half** inside.

`topmost_at(items, x, y, radius)` returns the last (topmost) item hit.

`transform_item(item, factor, origin, dx, dy)` returns a **copy**, scaled about `origin` then moved. Widths, arrowheads and font size scale with it. Called with no arguments it is simply a copy, which is how copy and paste detach items.

`bounds(items)` is the combined bounding box.

## Shape recognition

`recognize(points)` takes the stroke in **screen** pixels, so thresholds mean the same at any zoom. It returns `None` or `(kind, data)`.

```mermaid
flowchart TD
    A[stroke] --> B{"bigger than 40 px?"}
    B -- no --> N[leave it]
    B -- yes --> C[resample to 96 even points]
    C --> D{"path length close to end-to-end distance?"}
    D -- yes --> E{"stays near the straight line?"}
    E -- yes --> L[line]
    E -- no --> N
    D -- no --> F{"ends meet?"}
    F -- no --> N
    F -- yes --> G{"close to its ellipse?"}
    G -- yes --> O[ellipse]
    G -- no --> H[find corners]
    H --> I{"3 or 4 corners, edges fit?"}
    I -- no --> N
    I -- yes --> J[rect, triangle or polygon]
```

| Threshold | Value | Raising it |
| --- | --- | --- |
| `MIN_SIZE` | 40 px | Leaves more small drawings alone |
| Line: length over chord | below 1.15 | Accepts wobblier lines |
| Line: furthest deviation | 7% of length, at least 5 px | Accepts bendier lines |
| `AXIS_SNAP` | 5 degrees | Levels more lines |
| Closed: gap between ends | at most 25% of size | Accepts bigger gaps |
| Ellipse: mean radial error | below 0.08 | Turns more squarish things into ovals |
| Polygon: mean distance from edges | at most 3% of size | Accepts sloppier polygons |
| `AXIS_ALIGNED` | 12 degrees | Calls more tilted rectangles level |

Corners are found with the Ramer-Douglas-Peucker simplification, then pruned of near-duplicates and nearly straight bends.

A level rectangle, or a roughly isosceles triangle with a level base, becomes a `Shape`. Other triangles and quadrilaterals are returned as `polygon`, and the canvas draws them as a stroke with straight edges, because `Shape` cannot represent them. Sides within 12% of each other are made exactly equal.

The result is turned into items by `Freehand.snap()` in [The Canvas](The-Canvas).

**To tune recognition**, add a case to `tests/test_snapping.py` with a realistic drawing first. The `rough()` helper there adds hand-like jitter, and each case runs with several random seeds.
