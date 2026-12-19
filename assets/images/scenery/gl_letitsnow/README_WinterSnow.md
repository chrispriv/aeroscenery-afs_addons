# Aerofly FS 4 Winter Snow

ReShade effect for Aerofly FS 4. It grades the finished picture toward winter and can cover green and brown ground with snow. Falling snow is optional and off by default.

There is no cool tint. **Vegetation Frost** is the cold gray when snow cover is off. **Snow Tint** decides how much of the ground color stays in the snow.

The effect does not replace scenery textures. It only recolors the image Aerofly has already drawn.

## Install

1. Download ReShade from [reshade.me](https://reshade.me).
2. Point the installer at `bin64_windows\aerofly_fs_4.exe`.
   In Aerofly, set the API under **Settings > Graphics settings > 3D graphics API**. Those settings are stored in `Documents\Aerofly FS 4\main.mcf`. Choose the same API in the ReShade installer. Vulkan is the usual choice.
   A typical Steam path is `...\Aerofly FS 4 Flight Simulator\bin64_windows\`.
3. Copy `AeroflyFS4_WinterSnow.fx` to `bin64_windows\reshade-shaders\Shaders\`.
4. Start a flight, open the ReShade overlay (Home by default), and enable **Aerofly FS 4 Winter Snow**.
5. After replacing the shader file, click **Reload** at the bottom of the overlay.

ReShade keeps slider values from the previous preset. After a reload, set **Snow Ground Cover** to 1.50, **Snow Tint** to 0.30, **Vegetation Frost** to 0.60, and **Desaturation** to 0.20 if they do not move. **Cool Tint** is gone.

## Controls

**Grade** desaturates the frame a little, flattens contrast, and lifts the shadows. **Desaturation** defaults to 0.20. **Vibrance** (default 0, range -1 to 1) uses the qUINT Lightroom curve. It runs after the snow and the grade, before the flakes. Negative values mute the pale colors first, which is the useful direction for winter. **Vegetation Frost** (default 0.60) pulls greens and yellow-greens toward a cold gray. That is the winter look when **Snow Ground Cover** is off. The snow paints over the frost as the cover rises. Frost also touches green cockpit details.

**Snow Ground**

- **Snow Ground Cover** (default 1.50, range 0 to 2) covers forest green, meadow green, and brown fields, including reddish brown around #A16356 and #9A6150. 1 keeps some ground texture. 2 covers further. Only the very dark green rock tint around #172317 and #0a1912 stays nearly uncovered. Lighter greens, browns, and reds are covered.
- **Snow Tint** (default 0.30, range 0 to 1) sets how much of the ground color stays in the snow. 0 is the original flat white. 1 is the full stain, slightly darker, with a green, violet, or yellow hint from the texture. The stain stays put as the camera moves.

**Snow Masking**

Both heights are measured from the bottom of the frame. **Snow Mask Strength** (default 1) applies to both. Set it to 0 in an external view. Otherwise the bottom band of the landscape stays green and, when flakes are on, loses snow.

- **Snow Ground Mask Height** (default 0.10) keeps a short bottom band free of ground whitening. Raise it toward 0.20 if the attitude indicator still changes.
- **Snow Flakes Mask Height** (default 0.6) keeps falling flakes off the lower instruments.

**Snow Flakes**

- **Density** defaults to 0. Raise it only for a temporary falling-snow overlay. **Fall Speed** at 0 freezes the flakes for a screenshot.

Leaving **Snow Mask Strength** at 1 in the cockpit is intentional. On an airliner such as the A320 the instruments stay readable, and a mask that is not zero is only mildly visible from outside.

## Simulator weather

Under **Settings > Conditions > Clouds**, set **Visibility** high. The ground colors have to reach the screen. In white fog the filter has nothing left to recolor.

Keep **Cumulus cloud height** from sitting on the surface for the same reason. A low deck hides the ground the same way fog does.

## Known limits

- Roads, runways, clouds, and blue water stay as they are. Black and blue are not recolored. Very dark green rock around #172317 and #0a1912 stays nearly uncovered. Lighter rock is covered with the ground. Dark green water is whitened, because the filter cannot tell it from forest. Brown-tinted roads can be whitened too. There is no separate mask for roads or water.
- Green and brown liveries can look frosted in the external view. The same colors inside the cockpit, above the ground mask, can shift as well. The default ground mask protects the attitude indicator in the standard airliner view. It does not protect every brown or green instrument.
- Falling flakes are drawn on the screen, not in the world. They do not move with the aircraft. At flying speed this reads as an overlay, which is why density starts at 0.
- Flakes still fall through the upper cockpit. Aerofly does not give ReShade a depth buffer that covers the whole cockpit, so the filter cannot cut flakes to the window outline. Only the bottom fraction set by **Snow Flakes Mask Height** is cleared.
- The filter cannot lay snow on roofs, trees, or the runway surface. It only shifts colors that are already green or brown.
- Low **Visibility**, or a **Cumulus cloud height** down at the surface, fills the view with white fog. Ground cover and the winter grade then show little or no change. Raise visibility and lift the cloud base before judging the effect.
