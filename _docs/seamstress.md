---
layout: doc
published: false
title: Seamstress for Maya Documentation
description: "Install Seamstress for Maya, run Auto UV, unwrap and pack, use the UV Editor row and hotkeys, and fix common problems."
date: 2026-11-21
tool: seamstress
---

## Requirements

Maya 2025, 2026 or 2027 on Windows. Tested in Maya 2025 and 2027. Maya 2026 runs the same Python as 2025.

## Install

Pick one of the two ways.

**A. Drag and drop (recommended)**

1. Unzip the whole download.
2. Start Maya and drag `Seamstress_drag_and_drop_install.py` into a viewport.

Seamstress opens as a tab next to the UV Toolkit, its **SEAM** button goes on the LP Tools shelf, and it gets an entry in the LP Tools menu. One install covers Maya 2025, 2026 and 2027.

To remove it, choose LP Tools menu > Seamstress > Uninstall.

**B. By hand, with two lines of Python**

1. Copy the `lp_seamstress` folder from `Seamstress\python\py311` (Maya 2025 or 2026) or `Seamstress\python\py313` (Maya 2027), and `lp_seamstress_plugin.py` from `Seamstress\plug-ins`, into your Maya scripts and plug-ins folders.
2. Restart Maya, then run these lines in the Script Editor (Python tab):

```python
import lp_seamstress
lp_seamstress.show()
```

## Update

Drag `Seamstress_drag_and_drop_install.py` from the new download into Maya. It closes the running copy and replaces it. Your settings are kept.

## A quick start

1. Select one or more meshes.
2. Click **Auto UV** (the arrow on the UV Editor row picks Organic or Hard surface).
3. Open the **Check** section and press **Measure** to see stretch and layout problems. Click a problem to select it, or **Fix** to repair it.

To work by hand, select edges and **Cut (C)** or **Sew (S)**, then **Unwrap (U)** and **Pack (P)**.

## In the UV Editor

A Seamstress row sits under the UV Editor's toolbar: a projection list, Auto UV, Select, Cut, Sew, Unwrap, Straighten, Shape, Align, Re-solve, Pin, Unpin and Pack, a Check summary and a gear that opens the full panel. The buttons use the panel's settings.

## Hotkeys

The first time the panel opens, Seamstress sets keys that work only while the UV Editor has focus: **C** Cut, **S** Sew, **U** Unwrap, **T** Straighten, **P** Pack, **Shift+R** Re-solve, **L** Loop select, **Shift+H** Align Horizontal, **Shift+V** Align Vertical and **Shift+M** Mirror stack. Keys the UV Editor already uses are left alone. Maya's default hotkey set can't be changed, so a copy named `LP_Tools` is made and used. Every action is in the Hotkey Editor under Custom Scripts > LP Seamstress, where you can rebind or remove it.

## Check

Check lists stretch (average, worst 1% and worst), flipped faces, closed shells, overlaps, shells closer than the padding, tile borders and group or constraint problems. It reads nothing until you press **Measure**. Tick **Measure on selection** to check every time the selection changes (up to 50,000 faces); you may not want that on heavy scenes.

## Pack

**Mode** is Nest (fits shells by their real shape, the default), Nest best (tightest, slower) or Fast. **Rotate** allows turns of 90, 45 or 15 degrees. **Precision** is Normal, Exact padding, Pixel aligned or Pixel art. **Tiles** packs across UDIM tiles. **Skip instances** works on one path of each instanced shape. Shells with a pinned UV stay where they are and the rest is packed around them.

## Troubleshooting

**The SEAM button isn't on the shelf.** One install covers Maya 2025, 2026 and 2027, but in a version other than the one you dragged the file into, the button appears the first time you start it.

**"Has construction history".** Meshes with modeling history can't take new UVs. Seamstress asks to delete the history (Edit > Delete by Type > Non-Deformer History). Deformer history such as skins is fine.

**It is slower than expected.** Without its native core Seamstress falls back to a slower path. The core needs Windows and the Visual C++ runtime that Maya installs.

**A hotkey does nothing.** A key already used by the UV Editor is left alone. Rebind it in the Hotkey Editor under Custom Scripts > LP Seamstress, or choose Set UV Editor Hotkeys in the Settings section.

Questions or a problem? Write to [{{ site.support_email_display }}](mailto:{{ site.support_email }}).
