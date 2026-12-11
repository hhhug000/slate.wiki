Shortcuts shown here are the defaults. All of them can be changed. See [Keyboard Shortcuts](Keyboard-Shortcuts).

## The window

| Area | What is there |
| --- | --- |
| Header bar | Home, new page, undo, redo, Layers, fullscreen, clear layer, main menu |
| Tab bar | One tab per open page. Right-click a tab to rename or close it |
| Bottom centre | The toolbar: tools, a colour dot and a thickness slider |
| Bottom right | Minimap and zoom buttons |
| Top right | The Layers panel, when open |

Click a tool to use it. Clicking a tool button also opens its **options bar** above the toolbar. The options bar closes when you click or tap anywhere else, or click the same button again.

## Moving around

| To | Do |
| --- | --- |
| Pan | Middle-button or right-button drag, Space and drag, or two fingers on a touchpad. Pen side buttons set to middle or right click also work |
| Zoom at the pointer | Mouse wheel, pinch, or Ctrl and touchpad scroll |
| Scroll sideways | Shift and mouse wheel |
| Zoom in or out | The buttons bottom right, or Ctrl and `+` or `-` |
| Back to 100% | Click the percentage |
| 100% and centre on your work | Ctrl+0 |
| Jump somewhere | Click or drag on the minimap |

Zoom ranges from 2% to 4000%. You can set the mouse wheel to scroll instead of zoom in [Preferences](Settings-and-Shortcuts). Ctrl and wheel always zooms.

## Tools

### Pen
Width follows pen pressure. Leaning the pen over makes the line wider and slightly see-through. Its options switch off pressure, and shape snapping. The thickness slider goes from 0.8 to 30 pixels, with finer steps at the thin end.

**Shape snapping:** draw, then hold still before lifting. After a moment (0.6 seconds by default) a recognisable drawing becomes clean:

| You draw | You get |
| --- | --- |
| A roughly straight stroke | A line, made exactly level or upright if nearly so. Keep the pen down to move its end |
| A circle or oval | A perfect circle or oval |
| A rectangle or square | A level rectangle or square |
| A triangle or a tilted four-sided shape | The same shape with straight edges |

Undo once to get your rough drawing back, and again to remove it. Drawings smaller than about 40 pixels are never snapped, so handwriting is left alone.

### Highlighter
An even, see-through stroke. Dark text and ink stay dark underneath. It remembers its own colour (yellow at first), separate from the pen. The thickness slider sets its width. Snapping only straightens highlighter strokes into lines.

### Laser pointer
A red dot follows the pointer. Dragging leaves a trail that fades in about a second. Nothing is added to the page, so it works even on a hidden layer.

### Line
Drag from one end to the other. Options: plain, one arrowhead or two, and dashed. Hold Shift to snap to 15 degree steps.

### Shape
Drag from corner to corner. Options: rectangle, ellipse or triangle, with no fill, light fill or solid fill. Hold Shift for a square or circle.

### Text
Click and type. Enter adds a line. Esc, Ctrl+Enter, or clicking elsewhere finishes. Click existing text to edit it. Ctrl+V pastes ordinary text.

Editing is simple: you type at the end and Backspace removes the last character. There is no moving cursor or text selection.

### Erasers
- **Stroke eraser:** removes any whole item it touches.
- **Pixel eraser:** removes only the part under the circle. Lines and outlines are split. Text and filled shapes are removed whole.

Neither eraser touches pictures or PDF pages. A pen's eraser end uses whichever eraser you picked last. One drag is one undo step. Eraser size is in the options bar.

### Select and move
- Draw a loop around items, or tap one. An item is caught when more than half of it is inside the loop.
- Drag inside the dashed box to move. Drag the round handle to resize, keeping proportions. Line thickness and text size scale too.
- Tap one item inside a group to select only that one.
- Double-click or double-tap text to edit it.
- Copy, Paste, Duplicate and Delete buttons appear above the toolbar. Escape clears the selection.

**PDF pages behave slightly differently.** Tap a page to select it, then drag to move it. Dragging across a page that is not selected draws a loop instead, so you can circle writing on top of it.

**Selection only reaches the selected layer.** If something will not select, check the Layers panel.

## Copy and paste

Copied items stay inside Slate and can be pasted onto any page. They land under the pointer, or in the middle of the view. You can also paste pictures, image files and PDFs copied from other applications. Whatever you copied most recently wins.

## Colours

Click the colour dot for a palette of 27 colours: grey, charcoal and black, plus eight hues in light, normal and dark. Picking a colour while an eraser is active switches back to the pen.

## Layers

Open the panel with the **Layers** button or Ctrl+L. The top row is the top layer.

- Click a name to select that layer.
- Click the eye to hide or show it.
- The buttons underneath add, move up, move down, rename and delete.

Drawing, erasing, text, selection and Clear only affect the selected layer. A hidden layer cannot be edited. Undo covers adding, deleting and reordering layers, but not renaming or hiding. The last layer cannot be deleted.

## Pictures and PDFs

Add them to the current page by dragging them in, pasting, or **Open** (Ctrl+O). Several files are placed side by side. Each PDF page becomes its own item, stacked downwards, placed underneath whatever is already on that layer. A PDF can have at most 200 pages.

A useful pattern for annotating: import the PDF, add a new layer, and write on that one. The document then cannot be moved by accident.

## Pages, files and Home

- A new page is not saved anywhere until you press Ctrl+S and choose a file.
- After that, Slate keeps the file up to date by itself.
- A dot on a tab name means there are changes that are not in any file. Slate asks before closing it or quitting.
- Renaming a page renames its file.
- If another program changes, moves or deletes the file, Slate will not overwrite it. Use **Save As** (Ctrl+Shift+S).

**A page you have never saved is lost if Slate or the computer crashes.** Save at the start of a lesson.

**Home** (Ctrl+H) lists recently used files. Click a card to open it. The three-line menu on a card offers Open, Rename, Show in File Manager (opens your file manager with the file highlighted), Remove from Home (the file is kept) and Delete File (moved to the trash). **Select** lets you act on several at once.

## Sharing and exporting

| Menu entry | Result |
| --- | --- |
| Save All Tabs as One File | A `.slate` file with several pages, for another Slate user. Opening it gives copies, so each page must be saved again |
| Export Page as PNG | An image cropped to your drawing |
| Export Page as PDF | One PDF page, or one per imported PDF page |
| Export All Tabs as PDF | The above for every open tab |

Hidden layers are left out of PNG and PDF exports. They **are** included in `.slate` files, so delete an answers layer before sharing one.

When a page holds imported PDF pages and all your writing sits on them, PDF export keeps the original page layout. If you wrote beside them, you get one large page so nothing is cut off.
