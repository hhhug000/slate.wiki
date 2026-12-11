# Slate

Slate is an infinite-canvas whiteboard for Linux, made for notes, drawing and teaching with a drawing tablet. It is written in Python with GTK 4 and libadwaita, and uses no third-party Python packages beyond the GTK bindings.

## What it does

- Infinite pages in tabs, with pan and zoom
- Pressure and tilt sensitive pen, highlighter, laser pointer
- Lines, arrows, shapes, typed text, and hold-to-snap shape recognition
- Two erasers: one removes whole items, one cuts away only what it touches
- Lasso selection, move, resize, copy and paste between pages
- Layers that can be hidden, renamed, reordered and deleted
- Pictures and PDF pages by drag and drop, paste or open
- One self-contained `.slate` file per page, saved where you choose, then autosaved
- Export to PNG and PDF
- Rebindable keyboard shortcuts and other preferences

## Where to start

| If you want to | Read |
| --- | --- |
| Run it | [Installing and Running](Installing-and-Running) |
| Learn to use it | [User Guide](User-Guide) |
| Fix a tablet that misbehaves | [Tablet Setup and Troubleshooting](Tablet-Setup-and-Troubleshooting) |
| Understand the code in half an hour | [Architecture Overview](Architecture-Overview), then [From Entry Point to Main Loop](From-Entry-Point-to-Main-Loop), [Key Concepts](Key-Concepts) and [Walkthroughs](Walkthroughs) |
| Find which file does something | [Module Index](Module-Index) |
| Add a feature | [Contributing](Contributing), then [Recipes](Recipes) |
| Chase a strange bug | [Debugging and Gotchas](Debugging-and-Gotchas) |
| Know why it was built this way | [Design Decisions](Design-Decisions) |

New to GTK? Read the [GTK Primer](GTK-Primer) before the code reference. It covers only the parts of GTK that Slate uses.
