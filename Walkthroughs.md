# Walkthroughs

Following real actions through the code is the fastest way to learn it. Open the files alongside. For what happens before any of these, from launch to the main loop, see [From Entry Point to Main Loop](From-Entry-Point-to-Main-Loop).

## Drawing a pen stroke

```mermaid
sequenceDiagram
    participant G as GTK
    participant I as InputRouter
    participant C as InfiniteCanvas
    participant F as Freehand
    participant P as Page
    participant W as SlateWindow
    G->>I: pen down
    I->>C: start_gesture()
    C->>F: create Freehand
    loop while moving
        G->>I: motion
        I->>F: move(samples)
        F->>C: queue_draw()
    end
    G->>I: pen up
    I->>C: finish_gesture()
    C->>F: finish()
    F->>P: add_item(stroke)
    F->>W: host.canvas_changed()
```

1. `canvas/input.py`: one of the input sources calls `InputRouter.begin()` and becomes the **owner** of the press.
2. `canvas/widget.py`: `start_gesture()` tells the window a press happened (which closes the options bar), then `_new_gesture()` picks the gesture. **That method is the single place that decides what a press does.**
3. `canvas/gestures.py`: `Freehand` converts each sample to world coordinates. Width comes from `pen/stylus.pressure_to_width_factor`, plus tilt widening, lightly smoothed against the previous point.
4. `canvas/painting.py`: each repaint draws the cached page bitmap, then asks the gesture to draw its unfinished stroke.
5. On release, `finish()` calls `page.add_item()`, which records undo and bumps `page.version`.
6. `window/main.py`: `canvas_changed()` schedules autosave, updates tab names, and enables Undo.

## Erasing

The same path, but `_new_gesture` returns `Erase`. It samples along the eraser's path so a fast swipe skips nothing, and changes the page **without recording history** as it goes. `finish()` records the whole drag as one undo step.

## Clicking Undo

1. The header button names `win.undo`. The shortcut Ctrl+Z names it too.
2. `window/actions.py` maps it to `window.history("undo")`.
3. `history()` finishes any gesture or text in progress, clears the selection, calls `page.undo()`, repaints and calls `canvas_changed()`.
4. The change object restores the old state and selects the layer it affected.

## Selecting and moving

1. `_new_gesture` sees the Select tool and calls `Selector.press()`.
2. `press()` decides, in order: finishing open text; double tap on text; on the resize handle; inside the current selection; on an item; otherwise a loop.
3. It returns a `Transform` or `Lasso` gesture.
4. While moving, `Transform.hidden_items()` removes the selected items from the cached bitmap, and `Transform.draw()` draws them under a cairo transform. No new items are created yet.
5. `finish()` creates transformed copies and swaps them in with one `page.set_items()`.

## Autosave

```mermaid
flowchart LR
    change[canvas_changed] --> timer["schedule: 1.2 s"]
    timer --> busy{"stroke in progress?"}
    busy -- yes --> timer
    busy -- no --> flush["flush: every open canvas"]
    flush --> doc["Document.save"]
    doc --> has{"has a path and changed?"}
    has -- no --> skip[nothing]
    has -- yes --> disk{"file changed outside?"}
    disk -- yes --> warn[warn once, do not write]
    disk -- no --> write[write atomically]
```

Panning and zooming do not schedule autosave. The view is written the next time a flush happens: on a change, when going Home, closing the tab or quitting.

## Pasting a picture from another app

1. Ctrl+V is a *contextual* shortcut, so `window.on_key_pressed` handles it, only if you are not typing.
2. `window/clipboard.py` decides whether Slate's own copied items or the system clipboard is newer.
3. It reads the picture asynchronously, remembering where the pointer was **at the time of the paste**.
4. `window/importing.py`: `insert()` checks you are still on that tab, then `prepare_image()` validates and, if needed, re-encodes the bytes.
5. `Selector.paste_picture()` creates an `ImageItem` sized to fit the view and pastes it as one undo step.

## Importing a PDF

1. `Importer.insert()` recognises the `%PDF-` header.
2. `PdfDocument` opens it with Poppler and checks the page count.
3. Page sizes are known immediately, so placement is decided at once.
4. Pages are rasterized one per idle step, with a progress message.
5. When all are ready, `Selector.add_pdf_pages()` inserts them in one undo step, below the other items on the layer.

## Rebinding a shortcut

1. `widgets/preferences.py`: clicking a row calls `capture()`.
2. All shortcuts are switched off while the prompt is open, so pressing Ctrl+Z records it rather than undoing.
3. `widgets/keys.from_event()` turns the key press into an accelerator string.
4. `Settings.set_keys()` stores it and notifies listeners.
5. `window/preferences.py`: `apply_shortcuts()` re-registers accelerators and refreshes tooltips; the settings file is saved shortly after.

## Closing an unsaved tab

`Adw.TabView` emits `close-page` and waits. `Documents.on_close_page` finishes input and writes the file if there is one. If something would still be lost it asks **Save As / Discard / Cancel**, then answers with `close_page_finish()`.

Quitting asks about one unsaved page at a time. Cancel stops the quit.
