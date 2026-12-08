---
layout: doc
title: AE Export for Maya Documentation
description: "Install AE Export, the free Maya to After Effects camera export, and learn the Maya window and the After Effects import window."
date: 2026-12-07
tool: ae-export
---

## Requirements

Maya 2024, 2025, 2026 or 2027 on Windows. Tested in Maya 2024, 2025 and 2027. Maya 2026 runs the same Python as 2025.

Nothing to install in After Effects: you only install AE Export in Maya. The exported .jsx works with stock After Effects, no plug-in or script install (tested in After Effects 2026).

## Install

Pick one of the two ways.

**A. Drag and drop (recommended)**

1. Unzip the whole download.
2. Start Maya and drag `AEExport_drag_and_drop_install.py` into a viewport.

The AE Export window opens, its **AE** button goes on the LP Tools shelf, and it gets an entry in the LP Tools menu under Import / Export. One install covers Maya 2024, 2025, 2026 and 2027.

To remove it, click the option box next to LP Tools > Import / Export > AE Export and choose Uninstall.

**B. By hand, with two lines of Python**

1. Copy the whole `lp_ae_export` folder from `AEExport\python\py310` (Maya 2024), `AEExport\python\py311` (Maya 2025 or 2026) or `AEExport\python\py313` (Maya 2027) into your Maya scripts folder, `Documents\maya\scripts`.
2. Restart Maya, then run these lines in the Script Editor (Python tab):

```python
import lp_ae_export
lp_ae_export.show()
```

To make a shelf button, select the lines and middle-mouse-drag them onto a shelf.

## Update

Drag `AEExport_drag_and_drop_install.py` from the new download into Maya. It replaces the old version. If you installed by hand, replace the folder in `Documents\maya\scripts` and restart Maya.

## In Maya

{% include figure.html slug="ae-export" name="ui" alt="The AE Export window in Maya" caption="The AE Export window." %}

1. Select the camera and the controls you want to track, in any order. The window shows the camera and the nulls it will make, and follows the selection as it changes.
2. Check the frame range. It starts as the playback range; **Playback Range** sets it back.
3. Check **Save to** and click **Export**. Export writes what is selected when you click it.

- **Save to** starts next to your scene, as `<scene>_ae.jsx`. In a Prism project it starts in the shot's or asset's Export folder, as the next version of an AEExport product. An unsaved scene goes to `Documents\LPTools\Data\AEExport`. **Browse** picks any other place, and a missing folder is made for you.
- **Pixels per scene unit** sets how big the scene is in After Effects (10 by default). The camera's view is the same at any value. Maya's origin lands at the center of the comp.
- **Null rotation** is off by default, since position is enough for tracking. Turn it on to pin cards or solids that should turn with the control.
- Everything is baked in world space, one scene evaluation per frame, so parents, constraints and rigs come through as the viewport shows them.
- The comp takes the render resolution, the scene frame rate and the frame numbers. The focal length can be animated; the film back, film fit and camera scale are matched.
- Not exported, with a warning in the Script Editor: film offset, lens squeeze, pre and post scale, film roll and camera shake, which After Effects cameras don't have. Orthographic cameras are refused. Two objects with the same name get a warning, because Update finds layers by name.

## In After Effects

{% include figure.html slug="ae-export" name="import-window" alt="The Import from Maya window in After Effects" caption="The Import from Maya window." %}

Choose **File > Scripts > Run Script File...** and pick the .jsx. The file holds all the data, so you can send it on its own to anyone with After Effects.

A window shows the shot (frames, frame rate and size) and asks what to do:

- **Make a new comp**, starting at any frame you type in.
- **Add to the open comp.** Maya's first frame goes on your playhead.
- **Update the open comp.** The camera and nulls already in the comp, found by name, are re-keyed over their old keys, on the same frames. Images, offsets, effects and everything else are kept. Anything not found is added. Layers that are parented or driven by an expression are skipped and listed.

The window warns when the open comp has a different size or frame rate, or is too short for the shot.

**Images on locators:** each locator row has **Choose image...**. The image becomes a 3D layer attached to that locator's null, on its center, turned to face the camera. The same image can go on several locators. In Update, locators that already have an image show its name.

One undo removes everything the script did. Cancel changes nothing.

{% include figure.html slug="ae-export" name="after-effects" alt="The baked camera and nulls in After Effects" caption="The Maya camera and three nulls in After Effects, one locator's baked path shown." %}

## Support

Questions or a problem? Write to me at support@lptools.store.
