---
layout: tool
slug: skin-weights
dcc: maya
gumroad: SkinWeightsForMaya
name: Skin Weights for Maya
maya_versions: "2024, 2025, 2026, 2027"
maya_tested: "2024, 2025, 2027"
compat_note: "Windows only. Weight colors need Viewport 2.0. The Maya 2024 build carries its own numpy."
os: Windows
title: Free Skin Magic Alternative for Maya, Skin Weights
description: "A free skin weight editor for Maya 2024 to 2027 in the spirit of Skin Magic and 3ds Max: weights in a list, live colors on the mesh, Flex, smooth and mirror."
summary: A skin weight panel for Maya. Select vertices, see every joint and its weight, set them in one click or drag them live while the mesh deforms.
features:
- Free
- Weights in a list, set in one click or with a live slider
- Weight colors on the mesh and Flex to test the bend
- Smooth, mirror, copy between meshes, Skin Tools layers
faq:
- q: Is Skin Weights a Skin Magic alternative?
  a: "Yes. Skin Magic stopped working in Maya 2025 and newer, so I wrote Skin Weights from scratch with the same pick-vertices, click-a-value workflow, for Maya 2024 to 2027. It shares no code with Skin Magic and isn't affiliated with it."
- q: Does it work like skinning in 3ds Max?
  a: "The idea is the same: a list of joints for the selected vertices with numbers you set directly, plus locks, smooth and mirror. If you've weighted in the 3ds Max Skin modifier, it will feel familiar."
- q: Which versions of Maya does it support?
  a: "Maya 2024, 2025, 2026 and 2027 on Windows, tested in 2024, 2025 and 2027. Maya 2024 doesn't include numpy, so the Maya 2024 build carries it."
- q: Does it work with ngSkinTools?
  a: "Yes, with Skin Tools (ngSkinTools 2): on a mesh with layers, every edit goes into the current layer."
- q: Is it really free?
  a: "Yes, for personal and commercial work, including client projects."
---

## A Skin Magic alternative, with 3ds Max style weights

{% include figure.html slug="skin-weights" name="ui" alt="The Skin Weights panel in Maya with two joints listed for the selected elbow vertices" caption="The Skin Weights panel." side="right" %}

Select some vertices and Skin Weights lists every joint that moves them, with its weight. Click a value to set it, or drag the slider and watch the mesh deform as you go. Flex bends the joint while you work, and the weights show as colors right on the mesh, so you see what you're changing as you change it.

For years riggers have asked for a Skin Magic update. It stopped opening in Maya 2025 and newer, and it was built on the same idea as the 3ds Max Skin modifier: pick vertices, see the numbers, set them. I [rebuilt that workflow from scratch](/guides/skin-magic-alternative-for-maya/) for current Maya, then added what I always wanted on top: live colors, Flex, Skin Tools layers and several meshes at once. It shares no code with Skin Magic and isn't affiliated with it.

## Setting weights

One-click values (0, .1, .25, .5, .75, .9 and 1), a typed value, + and - steps, and x0.9 / x1.1. Number keys work while the list has focus. The live slider keeps the differences between vertices and lands as one undo. Locked joints never change, the other joints share what's left, and every vertex always adds up to 1. Max Influences is kept when the skin asks for it.

{% include figure.html slug="skin-weights" name="before-after" alt="The mannequin's elbow weights before and after one click of Smooth, shown as a color ramp" caption="The elbow before and after one click of Smooth." %}

## Fixing weights

Smooth with strength and passes; Keep influences stops finger weights from creeping up the forearm. Mirror across X, Y or Z, with joints paired by name or by position. Copy and paste between vertices, copy between meshes by closest point, move or swap weight between two joints, grow or shrink a joint's range by one ring, prune, and limit influences. Soft Select fades every edit over its falloff.

## Seeing weights

{% include figure.html slug="skin-weights" name="flex" alt="The mannequin's forearm bent with Flex, the weight ramp following the bend" caption="Flex bends the joint while you edit, then puts it back." %}

Flex bends the active joint around X, Y or Z and keeps it bent while you edit. It never touches your undo queue or your saved file. The colors show the active joint, every joint in its own color, or gray as Paint Skin Weights does. They follow every edit, undo and Maya's own Paint Skin Weights, and nothing is saved into the scene.

{% include figure.html slug="skin-weights" name="all" alt="The mannequin with every joint's weights drawn in its own color" caption="Every joint in its own color." %}

## Also in the panel

Bind a mesh to a skeleton or to selected joints (Closest Distance, Closest in Hierarchy or Heat Map). Edit several meshes at once with one undo. Work inside Skin Tools (ngSkinTools 2) layers. Save and load weights as JSON. It's fast on dense meshes: on a 50,000 vertex mesh a weight change takes about a quarter of a second.

The [documentation](/docs/skin-weights/) covers every section of the panel.

## Requirements

For Maya 2024, 2025, 2026 and 2027 on Windows, tested in 2024, 2025 and 2027. Weight colors need Viewport 2.0. Maya 2024 doesn't include numpy, so its build carries numpy 1.26.4 (BSD license, included). Free for personal and commercial work, including client projects.
