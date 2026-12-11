Honest list of what is missing or weak. Good places to start contributing.

## Data safety
- A new page that has never been saved is lost if Slate or the computer crashes. A recovery copy would fix this.
- Undo history is not saved; it ends when the tab closes.

## Desktop integration
- No `.desktop` launcher, application icon or `.slate` MIME type. The About window uses a generic icon.
- No translations; text is hard-coded in English.

## Editing
- Text has no movable cursor or selection; you type and delete at the end.
- Selected items cannot be recoloured or reordered.
- Copied items cannot be pasted into other applications. Use export.
- Shape snapping does not produce tilted ellipses or shapes with more than four sides.

## PDFs and large files
- PDF pages are bitmaps: blurry far zoomed in, text not selectable, files grow. A 30-page text PDF made a file of about 26 MB.
- Autosave runs on the main thread. For that 26 MB file it took under a tenth of a second on the development machine; much larger files would stutter.

## Pen
- With the pressure workaround, the pen cannot drag-scroll, and menus opened by pen do not close on an outside tap.
- A slightly shaky tap on a selected picture can move it a few pixels.
- Tabs are matched to pages by on-screen order, because libadwaita does not expose them.

## Interface
- "Show in File Manager" relies on the desktop providing a file manager service (the standard `org.freedesktop.FileManager1` interface or the desktop portal). If there is none, Slate shows a message.
- In a narrow window the toolbar can overlap the minimap.
- The tooltip for unsaved tabs and the "changed outside Slate" message name Ctrl+S and Ctrl+Shift+S even if you rebound them.

## Future maintenance
- The `dim-label` style class is deprecated from libadwaita 1.7; `dimmed` replaces it once 1.5 support is dropped.
- The Python GTK bindings emit `asyncio` deprecation warnings on Python 3.14. This is in PyGObject, not Slate.
- The code for converting pages from the old library can eventually be removed.
- There is no continuous integration.
