# Lighting workflow

<!-- languages:start -->
**English** · [[Deutsch|Lighting-workflow-de]] · [[Español|Lighting-workflow-es]] · [[Français|Lighting-workflow-fr]] · [[Bahasa Indonesia|Lighting-workflow-id]] · [[Italiano|Lighting-workflow-it]] · [[Nederlands|Lighting-workflow-nl]] · [[Polski|Lighting-workflow-pl]] · [[Português|Lighting-workflow-pt]] · [[Kaszëbsczi|Lighting-workflow-csb]] · [[العربية|Lighting-workflow-ar]] · [[اردو|Lighting-workflow-ur]] · [[हिन्दी|Lighting-workflow-hi]] · [[日本語|Lighting-workflow-ja]] · [[한국어|Lighting-workflow-ko]] · [[简体中文|Lighting-workflow-zh-CN]] · [[繁體中文|Lighting-workflow-zh-TW]]
<!-- languages:end -->

A good way to work: render the picture plainly, then try out the lighting,
and add the slow parts at the end.

## 1. Render

Set the view and the formulas, then **Calculate 3D**. With hard shadows,
ambient occlusion or reflections switched on, those are calculated after
the main rendering; the line beside the bar shows the stage and the time
left for the whole picture.

## 2. Try out the light

Open **Lighting** and change things; every change shows at once:

- **Colour, intensity, specular, diffuse:** repaint straight away with the
  hard shadows as they were calculated.
- **Moving a light** (Light Xangle / Yangle, or a positional light): the
  picture changes at once; the shadows of that light stay where they were for
  the moment.
- **Reflections and depth of field** are left out while you change things.

When you leave the lighting alone for a second and a half, the program adds
the reflections and depth of field again and recalculates the shadows of a
light you moved. The line says what follows (*reflections next*,
*shadows next*) and what runs (*adding reflections*, *redoing shadows*). A
new change stops it, so the sliders always respond.

## 3. Post processing

The **Postprocess** window calculates hard shadows (choose the lights with
*HS*), ambient occlusion, reflections and depth of field explicitly, also
for a selection only.

## 4. Save

Save once the line beside the bar is empty again: then the reflections and
shadows are in the picture. *Save pic* saves the picture; *Save m3i* keeps
the whole result, so you can change the lighting again later.

## Stopped renders

A render you stop (after its first 10 seconds) is kept. You can change the
lighting meanwhile: the next **Calculate 3D** of the same picture asks
whether to continue it, and it goes on where it was. See
[unfinished renders](https://github.com/thr32423/mb3d-rs#good-to-know-1) in the README.
