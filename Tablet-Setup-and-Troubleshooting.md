# Tablet Setup and Troubleshooting

Slate was developed with an XP-Pen Deco 01 V3 on KDE Plasma under Wayland, using the official XP-Pen driver. Other setups should work, but have had less use.

## Why tablets are awkward

A pen can reach an application in several ways, depending on the driver and the desktop:

1. As a proper pen: a tip press, movement with pressure and tilt, and a release.
2. As a mouse button on a pen device: GTK 4 ignores this press, so the application only sees the pen **hovering**, with pressure.
3. As a plain mouse: no pressure at all.

The XP-Pen driver on KDE often does number 2. Slate works around it by watching pressure while the pen hovers:

- on the canvas, a stroke starts when pressure rises and ends when it falls;
- over buttons, tabs, sliders and menus, Slate presses whatever is under the pen.

Details are in [Input and Pen Handling](Input-and-Pen-Handling).

## See what your tablet sends

```sh
./run.py --debug-input
```

Draw one short line and read the terminal.

| What you see | Meaning | What to do |
| --- | --- | --- |
| `stylus down` with a pressure value | A proper pen. Everything should work | Nothing |
| `drag begin` with `tool=pen` and pressure | The pen arrives through the mouse path, with pressure | Nothing |
| `stylus hover`, then `pressure-tip down` | The hover workaround is drawing for you | Nothing |
| Hover lines with `pressure=0.0` while pressing | The driver sends no pressure | Change the pen tip action in the driver from a mouse click to the pen tip |
| `drag begin` with `tool=None` | The driver is acting as a mouse | Turn off mouse mode in the driver |
| No lines at all | Nothing reaches the window | Check the tablet works in other applications |

## Common complaints

**Marks appear while the pen is only hovering.** Raise **Preferences > Pen > Tap firmness**.

**Light strokes are missed.** Lower the same setting.

**Everything looks faded or fat.** Your resting grip counts as tilt. Switch off **Tilt shading**.

**A menu will not close when I tap outside it.** Menus opened by the hover workaround need Escape, or another tap on the button that opened them.

**I cannot drag-scroll long lists with the pen.** The workaround presses things but does not scroll. Use the mouse wheel.

**I cannot select a picture or PDF page.** It is probably on a different layer from the selected one.

**Pen marks do not appear and there is a message about a hidden layer.** Show the layer in the Layers panel.

## Tablet express keys

The tablet's buttons are configured in the driver, not in Slate. Set a button to send a key, then bind that key in **Preferences > Shortcuts**. Single keys work.

## A cleaner alternative to the vendor driver

The Linux kernel supports many tablets directly, and desktops such as KDE have their own tablet settings. Without the vendor driver, the tip usually behaves as a proper pen in every GTK 4 application. The trade-off is losing the vendor's button configuration.
