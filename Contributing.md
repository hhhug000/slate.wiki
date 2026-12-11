# Contributing

## Setup

1. Install the system packages ([Installing and Running](Installing-and-Running)), plus `mutter` for the window tests.
2. Clone, then `./run.py`.
3. Run both test sets once so you know they pass before you change anything ([Testing](Testing)).

## Learning the code

Read [Architecture Overview](Architecture-Overview), [Key Concepts](Key-Concepts) and [Walkthroughs](Walkthroughs). Then open the module you need from the [Module Index](Module-Index).

## Ground rules

- **Respect the layers.** The architecture test enforces it. If `core/` seems to need GTK, pass the value in instead.
- **Every command is an action**, so menus, buttons and shortcuts stay in step.
- **Record undo** for every change to a page.
- **Do not edit items in place** once they are on a page.
- **Never lose the user's work.** Write atomically; do not overwrite files you did not expect; ask before discarding.
- **Keep it usable with a pen:** buttons, switches and sliders, not drop-downs.
- **No new third-party Python packages** without a strong reason.

## Style

- Every module starts with a docstring saying what it is for.
- Comment the non-obvious: why, and which pitfall is being avoided. Do not narrate the code.
- Lines up to about 120 characters.
- Prefer a small new object over adding another responsibility to an existing one.
- Show errors to the user with `window.toast()`; do not swallow them silently unless losing the operation is truly harmless, and say why in a comment.

## Tuning values

Most feel-related numbers are in `constants.py`. Others sit at the top of the module that uses them.

| Value | Where | Effect |
| --- | --- | --- |
| `TILT_DEADZONE`, `TILT_MAX_WIDEN`, `TILT_MIN_ALPHA` | `constants.py` | Tilt shading |
| `HIGHLIGHT_ALPHA`, `HIGHLIGHT_WIDTH_FACTOR` | `constants.py` | Highlighter |
| `MIN_SCALE`, `MAX_SCALE` | `constants.py` | Zoom limits |
| `GRID_*` | `constants.py` | Dot grid |
| `SNAP_HOLD_SLOP_PX` | `constants.py` | How still a "held" pen must be |
| `TAP_SLOP_PX`, `HANDLE_REACH_PX`, `DOUBLE_TAP_PX` | `canvas/selection.py` | Selection feel |
| thresholds | `core/snapping.py` | Shape recognition |
| `AUTOSAVE_DELAY_MS` | `window/documents.py` | Autosave delay |
| `pressure_to_width_factor` | `pen/stylus.py` | Pressure curve |

Things users should control belong in [Settings](Settings-and-Shortcuts) instead.

## Before you commit

- [ ] `python3 -m unittest discover -s tests -t .` passes
- [ ] `tools/ui-tests.sh` passes
- [ ] New behaviour has a test
- [ ] Tried on a real tablet, if input code changed
- [ ] The wiki page for what you changed is updated, and the README if users are affected

## Updating this wiki

The wiki is its own git repository, usually cloned next to the code as `slate.wiki`. Page names come from file names, with hyphens shown as spaces. `_Sidebar.md` is the navigation; add new pages there.
