# Installing and Running

## Requirements

- Linux with Wayland or X11
- Python 3.10 or newer
- GTK 4.12 or newer
- libadwaita 1.5 or newer
- PyGObject and pycairo from your distribution
- Poppler, only for importing PDFs

In practice that means Ubuntu 24.04 or newer, Debian 13 or newer, Fedora 39 or newer, or a current Arch Linux.

## System packages

| Distribution | Command |
| --- | --- |
| Ubuntu, Debian | `sudo apt install python3-gi python3-gi-cairo gir1.2-gtk-4.0 gir1.2-adw-1 gir1.2-poppler-0.18` |
| Fedora | `sudo dnf install python3-gobject python3-cairo gtk4 libadwaita poppler-glib` |
| Arch | `sudo pacman -S python-gobject python-cairo gtk4 libadwaita poppler-glib` |

Do not `pip install PyGObject` or `pycairo`. `pyproject.toml` deliberately lists no dependencies, so pip never tries to compile them.

## Run from the source tree

No install step is needed.

```sh
./run.py                     # Home, or a blank page on first run
./run.py lesson.slate        # open a page file
./run.py worksheet.pdf       # add a PDF to a new page
./run.py --debug-input       # also log pen and mouse events to the terminal
```

`run.py` only adds `src/` to Python's path and calls `slate.app.main`.

## Install the `slate` command

The environment must be able to see the system's PyGObject:

```sh
pipx install --system-site-packages .
slate
```

Building the package needs setuptools 77 or newer. pip downloads it automatically.

Slate does not yet install a desktop launcher or register the `.slate` file type, so it will not appear in your application menu. See [Known Limitations](Known-Limitations).

## One window

Slate allows one window per session. Starting it again brings the existing window forward and opens any files you named in it. This stops two windows from autosaving the same file.

## Where Slate keeps its own data

Your pages go wherever you save them. Slate itself stores only:

| What | Location |
| --- | --- |
| Preferences and custom shortcuts | `~/.config/slate/settings.json` |
| Recently used files | `~/.local/state/slate/recent.json` |

Both follow the usual `XDG_CONFIG_HOME` and `XDG_STATE_HOME` variables. Deleting either is safe: you lose preferences or the Home list, never your pages.

An earlier version kept pages in `~/.local/share/slate/library`. If that folder still holds pages, Home offers to move them somewhere of your choice.
