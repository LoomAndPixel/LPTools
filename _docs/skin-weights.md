---
layout: doc
title: Skin Weights for Maya Documentation
description: "Install Skin Weights, the free skin weight editor for Maya 2024 to 2027, and learn every section of the panel: list, colors, slider, Flex, smooth, mirror and more."
date: 2026-12-11
tool: skin-weights
---

## Requirements

Maya 2024, 2025, 2026 or 2027 on Windows. Tested in Maya 2024, 2025 and 2027. Maya 2026 runs the same Python as 2025. Weight colors need Viewport 2.0.

Maya 2024 doesn't include numpy, so the Maya 2024 build carries numpy 1.26.4 (BSD license, kept in its `numpy-1.26.4.dist-info` folder).

## Install

Pick one of the two ways.

**A. Drag and drop (recommended)**

1. Unzip the whole download.
2. Start Maya and drag `SkinWeights_drag_and_drop_install.py` into a viewport.

The Skin Weights panel opens, its **SKIN** button goes on the LP Tools shelf, and it gets an entry in the LP Tools menu under Rigging. One install covers Maya 2024, 2025, 2026 and 2027.

To remove it, choose LP Tools > Skin Weights > Uninstall.

**B. By hand, with two lines of Python**

1. Copy the whole `lp_skin_weights` folder from `SkinWeights\python\py310` (Maya 2024), `SkinWeights\python\py311` (Maya 2025 or 2026) or `SkinWeights\python\py313` (Maya 2027) into your Maya scripts folder, `Documents\maya\scripts`. For Maya 2024, also copy `numpy`, `numpy.libs` and `numpy-1.26.4.dist-info` from `py310`.
2. Copy `lp_skin_weights_plugin.py` from `SkinWeights\plug-ins` into `Documents\maya\plug-ins` (make the folder if it isn't there).
3. Restart Maya, then run these lines in the Script Editor (Python tab):

```python
import lp_skin_weights
lp_skin_weights.show()
```

To make a shelf button, select the lines and middle-mouse-drag them onto a shelf.

## Update

Drag `SkinWeights_drag_and_drop_install.py` from the new download into Maya. It replaces the old version. If you installed by hand, replace the files and restart Maya. Your settings are kept either way.

## Start here

- Not skinned yet? Select the mesh and one of its joints, then press **Bind** at the top of the panel.
- Select vertices (or the whole mesh), click a joint in the list, then click a value or drag the slider. Flex bends the joint so you can see the result while you work.
- The **?** button explains every section.

{% include figure.html slug="skin-weights" name="ui" alt="The Skin Weights panel in Maya" caption="The Skin Weights panel." %}

## The rules every edit follows

- Locked influences never change. The other influences share what's left, so every vertex adds up to 1.
- When the skin has **Maintain Max Influences** on, every action keeps to Max Influences.
- When a vertex's only unlocked weight is the one you lower, the rest goes to the closest unlocked influence (in the bind pose).
- Each action is one Ctrl+Z.
- It never changes your skinCluster's settings.

## Bind

Select a mesh and a joint (any order) and press **Bind**: the mesh is skinned to that joint's whole skeleton, or only to the selected joints with **Selected joints only**. Method: Closest Distance (Maya's default), Closest in Hierarchy, or Heat Map (needs a clean, closed mesh). **Max** sets Max Influences, which is then kept while you edit. **Add Joints** puts selected joints into an existing skin with no weight; **Unbind** removes the skin (Ctrl+Z brings it back). A line above the buttons says what they'll do with the current selection. The section folds while a skinned mesh is selected and opens again when you pick something unskinned.

## The list

The influences with weight on the selected vertices: a color swatch (the same color as in the All colors), the average weight plus the range when the vertices differ, and how many of the vertices it weighs (**Verts**). Sorted by weight; click a header to sort by name, lock or vertex count. **All** lists every influence of the skin. Filter by name. Joints that share a short name show enough of their path to tell them apart.

The lock box locks or unlocks the influence. Right-click for Lock All Others and Unlock All.

Keys while the list has focus: 0 to 9 set 0 to 0.9, = sets 1, - and + nudge, Ctrl+C and Ctrl+V copy and paste.

## Weight colors

- **Active:** the active influence's weight from dark (none) through blue, cyan, green and yellow to red (1).
- **All:** every influence in its own color, blended by weight.
- **Gray:** the active influence from black (0) to white (1), as Paint Skin Weights shows it.

The colors follow every edit, undo, the live slider, Flex and Maya's own Paint Skin Weights. They are display only: no color sets, nothing in the undo queue, nothing saved with the scene.

{% include figure.html slug="skin-weights" name="all" alt="A mannequin with every joint's weights in its own color" caption="All: every influence in its own color." %}

## Setting values

- **0 .1 .25 .5 .75 .9 1** set the active (clicked) influence to that value.
- **Set** uses the typed value; **+** and **-** add or take a step; **x0.9** and **x1.1** scale by 10%. Double-click a weight in the list to type it.
- **Live slider:** drag to set the active influence and watch the mesh deform as you go; letting go is one undo. It starts at the vertices' average, so grabbing it changes nothing, and it keeps the differences between vertices. Click the groove to jump there. Right-click while dragging cancels. The mouse wheel does nothing, so scrolling the panel can't change weights.

## Flex

Bends the active influence's joint around its own X, Y or Z axis (-120 to 120 degrees) so you can check the deformation while you edit. It stays bent while you pick other influences and change weights. It's never in the undo queue, and the joint goes back on **Reset**, a double-click, before saving or exporting, and when the panel closes. One joint at a time. Joints with locked or constrained rotation are refused.

{% include figure.html slug="skin-weights" name="flex" alt="The mannequin's forearm bent with Flex" caption="Flex at -60 degrees around Z." %}

## Tools

- **Smooth** blends each vertex toward its neighbors (strength, passes). **Keep influences** (on by default): a vertex keeps only the influences it already has, so smoothing the wrist doesn't spread finger weights up the forearm. **By distance**: closer neighbors count more. **In selection**: only selected neighbors count, so the selection's border holds.
- **Copy / Paste** copies the selected vertices' average weights and pastes onto every selected vertex. Influences missing from the target skin are added.
- **Normalize** makes the selected vertices add up to 1.
- **Grow / Shrink Range** widens or narrows the active influence's weighted area by one ring of vertices (inside the selection, or the whole mesh).

{% include figure.html slug="skin-weights" name="before-after" alt="Elbow weights before and after Smooth" caption="Before and after one click of Smooth." %}

## Move Weights

**Move** puts all of From's weight onto To; **Swap** exchanges them.

## Mirror

Across world X, Y or Z, + to - or - to +, in the bind pose. Joints are paired by name (L_ / R_, _l / _r, Left / Right, Lf / Rt, with namespaces) or by mirrored position. Pick vertices on either side, or select the mesh for all of it. Vertices on the middle line become symmetric. **Tolerance** (percent of the mesh size, 0.1 by default) is how far a vertex may be from its partner's mirrored spot; vertices without a partner are skipped, and **Select Unmatched** picks them.

## Copy Between Meshes

Select the source mesh, then the target mesh or some of its vertices, and press **Copy From Source**: each target vertex takes the source's weights at the closest point of its surface (bind pose). A target without a skin is bound to the source's joints first; missing joints are added. **Max distance** skips vertices too far from the source (0: any distance).

## Soft Select

With Maya's Soft Select on, Set, + / -, the scale buttons, the live slider, Smooth, Paste and Move fade out over the falloff.

## Clean Up and Select

- **Clean Up:** Prune (remove weights below a value; the largest always stays), Limit (keep the N largest), Select Over Limit.
- **Select:** Grow, Shrink, Loop, Ring, Element, Vertices of Influence, Influence Joint.

## Save / Load

Weights as JSON by vertex number, for the same mesh or one with the same vertex order. Influences are matched by full path, else by name.

## Several meshes

Select vertices (or whole meshes) on several skinned meshes: the list shows the influences of all of them, and every edit, the live slider and Copy apply to each mesh as one Ctrl+Z. A mesh whose skin lacks the influence is skipped with a warning. Weight colors show on every selected mesh.

## Skin Tools (ngSkinTools 2)

On a mesh with Skin Tools layers, edits go into the current layer, and the colors show that layer's own weights. With layers but no current layer, the panel says so.

## Support

Questions or a problem? Write to me at support@lptools.store.
