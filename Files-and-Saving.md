# Files and Saving

`core/files.py`, `core/images.py`, `window/documents.py` and `paths.py`.

## The model

One page is one `.slate` file, wherever the user chose. Pictures are inside it. There is no database and no hidden copy.

`core.files.Document` pairs a `Page` with a path (or none) and remembers what was last written.

| Member | Meaning |
| --- | --- |
| `path` | Resolved file path, or `None` |
| `unsaved` | Would closing now lose something? |
| `save(overrides)` | Write if there is a path and something changed |
| `save_as(path, overrides)` | Choose a file. The title becomes the file name |
| `moved_to(path)` | Slate renamed the file; keep tracking it |
| `renamed` | The user named a page that has no file yet |

**When is a page with no file "unsaved"?** Only if it has changed since opening *and* holds something worth keeping: items, a chosen name, or more than one layer. So closing an untouched blank page never asks.

## Writing safely

`write_atomic(path, data)`:

1. writes a temporary file in the same folder,
2. forces it to disk,
3. renames it over the target.

A crash leaves either the old file or the new one, never half. Symlinks are followed, so a linked file stays linked, and permissions are preserved.

## Not overwriting other people's changes

`Document` records the file's modification time and size after reading or writing. If they differ at the next save, including because the file is gone, it raises `ChangedOnDisk` and writes nothing. The user must use Save As. This matters in synced folders.

## When saving happens

`window/documents.py`:

| Trigger | What happens |
| --- | --- |
| A change on a canvas | `schedule_autosave()`, 1.2 seconds later |
| Autosave fires during a stroke | Postponed, so the stroke does not stutter |
| Going Home, closing a tab, quitting, exporting | `flush()` immediately |
| Ctrl+S | Save now, or ask for a file |

A save failure is shown once per distinct message, not on every autosave.

`canvas.editor.overrides_for_save()` handles one subtle case: while you edit existing text it is temporarily removed from the page, so the save is told to write the original.

## Opening

`Documents.open(paths)`:

- A file already open is shown rather than opened twice.
- A single-page file opens bound to that path.
- A **multi-page** file opens each page as an unsaved copy. This way saving one page can never destroy the others in that file.

## The recent list

`Recent` keeps up to 60 paths, newest first, and the last folder used, in `recent.json`. `entries()` reads each file for its thumbnail, caching by modification time and size. Files that are missing (an unplugged drive) are skipped but stay on the list.

Failing to write the recent list is ignored on purpose: losing it costs nothing.

## Pictures

`ImageSource` holds the bytes of one picture, identified by their SHA-256. Its base64 text is cached, because every autosave needs it again.

## Pages from earlier versions

Earlier builds saved into `~/.local/share/slate/library`, with pictures in an `assets/` subfolder. `OldLibrary.migrate(folder)`:

- loads each old page with its pictures,
- writes a self-contained file into the chosen folder, never overwriting,
- moves the original to `library/moved/`.

A page with a missing picture is counted as failed and left where it is. Nothing is deleted.

`Assets` and the `asset` branch of the loader exist only for this. They can be removed once nobody has old pages.

## Paths

`paths.py` is the only place that knows where Slate's own files go, using GLib's XDG functions. `core/` receives paths as arguments, which keeps it free of GTK and easy to test.

GLib reads the XDG environment variables **once**. Tests therefore replace the functions in `paths.py` instead of changing the environment.
