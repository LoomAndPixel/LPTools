---
layout: tool
slug: seamstress
published: false
dcc: maya
gumroad: SeamstressForMaya
name: Seamstress for Maya
maya_versions: "2025, 2026, 2027"
maya_tested: "2025, 2027"
compat_note: "Windows only."
title: Maya Auto UV, Unwrap and UV Packer in One Tool
description: Automatic seams, low-stretch unwrapping and tight packing for Maya,
  inside the UV Editor you already use. Works on meshes with no UVs.
summary: Auto UV, low-stretch unwrap and shape-aware packing for Maya 2025 to 2027,
  built into the UV Editor.
features:
- "Auto UV: new seams, unwrap and pack from one button"
- Unwrap with no flipped faces and as little stretch as possible
- Nest packing that fits shells by their real shape, with UDIM tiles
faq:
- q: Does Maya have an automatic UV tool?
  a: Maya has Automatic Mapping, which makes a fixed set of projections. Seamstress
    cuts new seams where the stretch needs them, unwraps every piece and packs the
    result.
- q: Does Seamstress work on meshes with no UVs?
  a: Yes. Cut and Unwrap give a bare mesh a first projection, and Auto UV needs no
    UVs at all.
---

## Seams, unwrap and pack, inside Maya's UV Editor

Seamstress gives whole meshes new seams, unwraps every piece without flipping a face and packs the shells tightly into your UV tile or UDIM tiles. It works on meshes with no UVs, on a single shell, or on thousands of CAD parts at once. Every action is one Ctrl+Z.

## Why it exists

Maya's UV tools are fine for a shell or two. With a whole prop, a scan or a pile of hard-surface parts, cutting seams by hand and nudging shells into a layout takes the afternoon. Seamstress does the seams and the layout, then lets you fix whatever you like by hand with Cut, Sew, Unwrap and Pack in the UV Editor you already know.

## What you get

- **Auto UV:** new seams, an unwrap of every piece and a pack, from one button. Organic cuts only where the stretch needs it. Hard surface cuts the edges your normals shade hard first. Copies of a part get the same seams and can stack.
- **Unwrap:** as little stretch as possible and never a flipped face. Shells keep their place, rotation and texel density, and Maya's UV pins stay put.
- **Pack:** Nest fits every shell by its real shape, so small shells fill the holes of big ones. Padding in pixels, UDIM tiles, turns of 90, 45 or 15 degrees, exact padding and pixel-aligned modes, and packing into a painted region of a tile.
- **Cut, Sew, Straighten, Shape:** edit seams along selected edges and make shells regular with Gridify, Tube and Rectify.
- **Symmetry:** mirror the seams of a symmetric mesh and unwrap it symmetric.
- **Constraints, Groups and density maps:** hold pins and straight runs through every solve, give each group its own tiles, and paint where a mesh needs more texels.
- **Check:** stretch, flipped faces, overlaps, gaps under the padding and tile borders, with a Fix link for each.
- **Fast:** a native C++ core on all your cores. A 66,000-triangle model in 230 shells takes about 8 seconds for Auto UV.

## Requirements

For Maya 2025, 2026 and 2027 on Windows. Tested in Maya 2025 and 2027. Maya 2026 runs the same Python as 2025.

## Good to know

Meshes with modeling history can't take new UVs, so Seamstress offers to delete it first. Auto UV replaces the seams of the selected meshes and clears their UV pins.
