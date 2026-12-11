# Design Decisions

Why things are the way they are, so you can judge whether a reason still holds before changing them.

## One self-contained file per page
Earlier versions kept pages in a hidden folder with pictures stored separately. Users could not choose where work lived, or share a page as one file. Embedding pictures as base64 makes files about a third larger, in exchange for one file that is easy to move, back up and send.

## JSON rather than a binary format
Readable, easy to evolve, needs no libraries. Pictures dominate the size anyway.

## Autosave, but only once a file is chosen
Slate does not store work anywhere the user did not pick. After that, saving is automatic. The cost is that an unsaved new page has no crash protection.

## Never overwrite a changed file
People keep lessons in synced folders. Losing another device's work is worse than asking.

## Tools only affect the selected layer
`page.items` being the selected layer enforces this everywhere at once. The cost is that users must switch layers to move something elsewhere.

## Items are replaced, not edited
Makes undo trivial and sharing between copies safe, at the cost of some allocation.

## Strokes are vectors, and erasing cuts them
Zooming stays sharp and selection works. The pixel eraser therefore splits strokes instead of painting over pixels.

## PDF pages become pictures
Cairo and GTK cannot hold a live PDF on an infinite canvas simply, and a bitmap behaves like every other item. The cost is blur at high zoom and larger files. Keeping the PDF and rendering on demand would be the way to improve this.

## One gesture object per drag
Replaced a single mode string with long `if` chains. A new tool is a new class and one line in `_new_gesture`.

## The window is split into controllers
Each concern is a small file. They share the window directly rather than through interfaces, which keeps them short.

## No third-party Python packages
Only the standard library and the GTK bindings, which distributions package. Installation is trivial and there is little to go out of date.

## No threads
Simpler, and nothing needed them. Long work (PDF pages) is cut into idle steps. Autosave of very large files is the weak spot.

## Preferences as JSON, not GSettings
GSettings needs a compiled schema installed system-wide, which would break running from the source tree.

## Pressure-based pen workarounds
The target tablet's driver does not send usable tip presses on the target desktop. Without them Slate would be unusable there. They are kept isolated so a well-behaved pen takes the normal path.

## A stack for Home and the editor, not a navigation view
The switch is a peer view, not a drill-down with a back button.

## Targets libadwaita 1.5
So current long-term distributions work. This is why some newer widgets and style names are not used.
