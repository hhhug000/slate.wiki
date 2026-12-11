# Key Concepts

Seven ideas explain most of the code.

## 1. World and screen coordinates

The page is infinite. Everything stored on it is in **world** coordinates. The window shows part of it in **screen** coordinates, meaning widget pixels.

```
screen = world * page.scale + page.offset
world  = (screen - page.offset) / page.scale
```

Use `canvas.world_to_screen()` and `canvas.screen_to_world()`. Variable names usually tell you which you hold: `sx, sy` are screen, `wx, wy` are world.

Anything the user should perceive as a constant size, such as eraser radius, handle size or pen thickness, is defined in screen pixels and **divided by `page.scale`** when used. A 3 pixel pen at 200% zoom stores a width of 1.5 world units.

## 2. Pages, layers and items

```
Page
 ├─ title, offset_x, offset_y, scale
 ├─ layers   (index 0 is the bottom)
 │    └─ Layer: name, visible, items   (later items draw on top)
 ├─ active   index of the selected layer
 └─ undo_stack, redo_stack, version
```

Items are `Stroke`, `Line`, `Shape`, `TextItem` and `ImageItem`.

## 3. `page.items` is the selected layer

`page.items` is a property that returns the selected layer's list. Every tool edits `page.items`, so no tool can touch another layer, and none has to check.

When you need everything on screen, use `page.visible_items()`.

## 4. Items are not edited in place

Once an item is on a page it is not modified. Moving, resizing, cutting or retyping creates **new** item objects and swaps them in. Undo can therefore simply keep references to the old ones, and copies can be shared safely.

Two exceptions: an item being drawn is mutated until it is committed, and the renderer re-measures `TextItem`s, because fonts differ between machines.

## 5. Undo is a list of change objects

Edits are recorded as small objects with `undo()` and `redo()`. Either use a method that records for you (`add_item`, `set_items`), or make several raw changes and record once. See [Data Model and Undo](Data-Model-and-Undo).

`page.version` increases on every change. Painting uses it to know the cache is stale; saving uses it to know there is work to do.

## 6. One gesture at a time

When the pointer goes down, the canvas creates one **gesture** object for that drag: draw, erase, pan, and so on. It receives movements and is finished on release. Unfinished work belongs to the gesture and reaches the page only in `finish()`.

## 7. Named actions

Every command is a `Gio.SimpleAction` on the window, such as `win.undo` or `win.tool`. A menu item, a button and a shortcut all just name the action. Enabling or disabling the action updates all of them at once.

Some actions hold a value. `win.tool::eraser` means "set the `win.tool` action to `eraser`".

## Glossary

| Term | Meaning |
| --- | --- |
| Page | One canvas: one tab and one file |
| Document | A `Page` plus the path it is saved to, if any |
| Item | One thing on a layer |
| Sample | `(x, y, pressure, tilt)` for one pen position, in screen pixels |
| Gesture | The object handling one press-drag-release |
| Host | What a canvas reports to (the window) |
| Pressure tip | Starting and stopping strokes from pressure because no tip press arrives |
| Contextual shortcut | One handled by the window only when you are not typing |
| Paper | An `ImageItem` that is an imported PDF page |
| Old library | The hidden folder earlier versions saved into |
