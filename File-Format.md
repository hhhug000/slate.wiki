# File Format

A `.slate` file is UTF-8 JSON. `core/storage.py` reads and writes it. The current version is **4** (`FILE_VERSION` in `constants.py`).

## Structure

```json
{
  "format": "slate",
  "version": 4,
  "selected": 0,
  "pages": [
    {
      "title": "Fractions",
      "view": {"x": 0.0, "y": 0.0, "scale": 1.0},
      "active": 0,
      "layers": [
        {"name": "Layer 1", "visible": true, "items": []}
      ]
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `selected` | Which page was showing, for multi-page files |
| `view.x`, `view.y` | Screen offset of the world origin |
| `view.scale` | Zoom, 1.0 is 100% |
| `active` | Selected layer index |
| `layers` | Bottom first |

A saved page file normally has exactly one page. "Save All Tabs as One File" writes several.

## Items

Colours are `[r, g, b, a]` from 0 to 1. Three components are accepted and get alpha 1.

```json
{"type": "stroke", "color": [0.17, 0.17, 0.19, 1],
 "points": [[10.0, 20.0, 3.2], [12.5, 21.0, 3.4]]}

{"type": "line", "color": [0.84, 0.16, 0.16, 1],
 "from": [0, 0], "to": [100, 0], "width": 3.2,
 "arrow_start": false, "arrow_end": true, "dashed": false, "head": 17.7}

{"type": "shape", "shape": "ellipse", "color": [0.11, 0.38, 0.85, 1],
 "from": [0, 0], "to": [80, 60], "width": 3.2, "fill": "tint"}

{"type": "text", "color": [0, 0, 0, 1], "at": [5, 5],
 "text": "Hello\nworld", "size": 26, "extent": [64.0, 72.0]}

{"type": "image", "at": [0, 0], "extent": [400, 300],
 "pixels": [1600, 1200], "paper": false, "data": "<base64 PNG or JPEG>"}
```

Positions are rounded to two decimals, widths to three.

## Reading is forgiving, within limits

| Problem | Behaviour |
| --- | --- |
| One item is corrupt or of an unknown type | That item is skipped, the rest loads |
| Zoom out of range | Reset to 100% |
| Bad layer or page index | A valid one is chosen |
| Not JSON, not a Slate file, no pages list | `ValueError`; nothing opens |
| Version newer than this Slate | Refused |

Note the consequence of the first row: a skipped item is gone from the file at the next save. That is why a new item type **must** raise the version number, so older copies refuse the file instead of silently dropping things.

## Older versions

| Version | Difference | Loaded as |
| --- | --- | --- |
| 1 | `strokes` on the page, no `type` | one layer |
| 2 | `items` on the page | one layer |
| 3 | `layers` | as is |
| 4 | images | as is |

Early builds of version 4 used `"asset": "<sha256>"` in place of `"data"`. Those are resolved only during conversion of the old library.

## Changing the format

1. Raise `FILE_VERSION`.
2. Keep reading every older version.
3. Add a test that loads a literal example of the old format (see `tests/test_layers.py` and `tests/test_items.py`).
4. Update this page.
