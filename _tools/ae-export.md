---
layout: tool
slug: ae-export
dcc: maya
gumroad: AEExportForMaya
name: AE Export for Maya
maya_versions: "2024, 2025, 2026, 2027"
maya_tested: "2024, 2025, 2027"
compat_note: "Windows only. Nothing to install in After Effects: the .jsx runs in stock After Effects (tested in 2026)."
os: Windows
title: Free Maya to After Effects Camera Export, AE Export
description: Export a Maya camera and locators to After Effects for free. One .jsx builds a matching 3D camera
  and 3D nulls keyed on every frame, with an image on each locator.
summary: Bake a Maya camera and any locators to one After Effects script, with a matching 3D camera and nulls
  keyed on every frame.
features:
- Free
- Maya camera to After Effects 3D camera, film back and zoom matched
- One 3D null per locator, control or object, keyed on every frame
- New comp, add to a comp, or update it after the animation changes
faq:
- q: How do I get a Maya camera into After Effects?
  a: Select the camera and the locators in Maya, click Export in AE Export, then run the .jsx it writes in After
    Effects with File > Scripts > Run Script File. You get a comp with a matching 3D camera and one 3D null per
    locator, keyed on every frame.
- q: Do I need to install anything in After Effects?
  a: No. You only install AE Export in Maya. The .jsx works with stock After Effects, no plug-in or script
    install, and holds all the data, so you can send the file to a compositor on its own.
- q: Does it work with rigs, constraints and parented controls?
  a: Yes. Everything is baked in world space on every frame, so controls come through exactly where the viewport
    shows them, whatever drives them.
- q: Can I update the comp after the animation changes in Maya?
  a: Yes. Export again and choose Update the open comp. The camera and nulls are re-keyed over their old keys,
    and your images, offsets and effects are kept.
---

## From Maya's camera to After Effects in one file

AE Export bakes your shot camera and any locators, controls or objects into one After Effects script. Run it in After Effects and you get a comp with a matching 3D camera and one 3D null per locator, keyed on every frame. Pin text, logos or callouts to the nulls and they stick to your render.

<figure class="fig"><video src="/assets/video/ae-export-demo.mp4" poster="/assets/img/tools/ae-export-video-poster.webp" width="1920" height="1080" controls muted loop playsinline preload="none"></video><figcaption>A camera and three locators from Maya, with a label on each locator in After Effects.</figcaption></figure>

## In Maya

{% include figure.html slug="ae-export" name="ui" alt="The AE Export window in Maya with a camera and three locators picked" caption="The AE Export window." side="right" %}

Select the camera and the controls you want to track, check the frame range and where to save, and click Export. The window shows what will go out as you select.

Everything is baked in world space, one scene evaluation per frame, so parents, constraints and rigs come through exactly as you see them. The camera matches Maya's render view, including the film back, film fit, camera scale and an animated focal length. I tested it to a fraction of a pixel against Maya on every film fit. The comp takes your render resolution, frame rate and frame numbers.

The file goes next to your scene, or into the shot's Export folder in a Prism project.

## In After Effects

{% include figure.html slug="ae-export" name="import-window" alt="The Import from Maya window in After Effects with Update the open comp chosen" caption="One window: new comp, add or update, and an image per locator." %}

Choose File > Scripts > Run Script File and pick the .jsx. One window asks whether to make a new comp, add to the open comp at your playhead, or update the open comp after the animation changed in Maya. Update re-keys the camera and nulls in place and keeps your images, offsets and effects. Each locator can get an image right in that window. It is attached to the null and turns to face the camera. One undo removes everything the script did.

{% include figure.html slug="ae-export" name="after-effects" alt="After Effects with the Maya camera, three nulls and a label on each, one locator's baked path shown" caption="The baked camera and nulls in After Effects." %}

## Good to know

After Effects cameras have no film offset, lens squeeze, pre or post scale, film roll or camera shake, so AE Export lists those as warnings instead of exporting them. Orthographic cameras are refused.

## Requirements

For Maya 2024, 2025, 2026 and 2027 on Windows, tested in 2024, 2025 and 2027. You only install it in Maya: the .jsx runs in stock After Effects with no plug-in or script to install, tested in After Effects 2026. Free for personal and commercial work, including client projects.
