# User guide

blurz processes images in your browser. The application does not upload your images or call an external API. The bundled sample image and Plus Jakarta Sans fonts are embedded in `index.html`, so the downloaded application also works offline.

## Getting started

1. Open the [live application](https://nazyurtal.github.io/blurz/) or download and open `index.html`.
2. Choose **Upload image**, drop an image onto the page, or paste an image from the clipboard.
3. Select an effect from its preview card. Scroll within the gallery to see all 15 effects.
4. Open **Adjustments** or **Color & light** and edit the settings.
5. Select an export format and scale, then choose **Download image**.

The canvas stays in place while the settings scroll. On desktop, the export panel stays visible at the bottom of the sidebar. On smaller screens, the preview stays above the scrolling controls.

## Uploads

The file picker accepts PNG, JPG, WebP, AVIF, and GIF. Decoding depends on your browser; animated images are flattened to one frame. Files larger than 40 MB are rejected.

Images larger than the renderer's texture limit, 8192 pixels on either side, or 32 million pixels are reduced proportionally before processing. The export **Resolution** row shows the actual output size.

## Effects

The previews are rendered from your loaded image. Color adjustments also update the preview cards after a short pause.

| Effect | Result |
|---|---|
| Motion | Directional camera movement with a slight curved trajectory. |
| Horizontal | Stretches image colors into horizontal bands. |
| Vertical | Stretches a narrow horizontal sample into vertical color trails. |
| Weave | Staggered vertical strips with stepped sampling. |
| Soft focus | A soft blur with a subtle highlight lift. |
| Flow | A directional exposure following an undulating path. |
| Orbit | A smooth circular exposure around a movable center. |
| Spin | Circular trails with intermittent shutter weighting. |
| Sweep | Curved panning around a protected focal region. |
| Sway | A broad, curved camera movement. |
| Zoom | Radial motion with a protected focal point. |
| Burst | Stronger outward trails from a movable center. |
| Trails | A sharp exposure combined with directional, highlight-weighted trails. |
| Swirl | Rotation combined with radial movement. |
| Echo | Seven discrete zoom exposures. |

Results depend on the source image. Fine detail and bright highlights produce more visible trails than large areas of flat color.

## Adjustments

Drag a slider or type directly into its value field. Changes appear immediately. Press **Enter** to finish editing. Leaving a field clamps the value to its supported range; an empty field restores the current slider value. **Escape** leaves the current applied value in place and exits the field.

| Setting | Range | Meaning |
|---|---|---|
| Intensity | 0–100% | Blends the selected effect with the original image. Color and light edits still apply at 0%. |
| Spread | 0–100% | Controls the extent of the movement or blur. |
| Direction | −90° to 90° | Orients the path for directional effects. Disabled where it does not apply. |
| Rotation | −90° to 90° | Controls rotational movement for Orbit, Spin, and Swirl. |
| Grain | 0–100% | Adds fine texture, scaled by effect intensity. |
| Center X | 0–100% | Moves the focal center from left to right. |
| Center Y | 0–100% | Moves the focal center from top to bottom. |

Center controls appear for Orbit, Spin, Sweep, Zoom, Burst, Swirl, and Echo.

Each effect remembers its adjustment values while the page remains open. Switching effects does not reset your previous settings. The reset icon beside **Effects** restores the current effect's defaults. It does not reset global color edits.

**Randomize**, below **Upload image**, picks an effect and varies its motion settings. Color edits remain unchanged.

## Color & light

These settings apply across all effects. Open the panel by clicking its title.

| Setting | Range | Meaning |
|---|---|---|
| Exposure | −100% to 100% | Darkens or brightens the image, covering approximately −2 to +2 stops. |
| Contrast | −100% to 100% | Compresses or expands the difference between dark and light values. |
| Saturation | 0–200% | 0% produces grayscale; 100% is the original saturation. |
| Warmth | −100% to 100% | Shifts the balance toward cooler or warmer colors. |
| Vignette | 0–100% | Darkens the edges. |
| Color split | 0–100% | Separates red and blue channels horizontally. |

**Reset color** returns all six settings to neutral values without changing the selected effect.

## Compare

Hold **Compare** to see the original image, with all effect and color edits bypassed. Release it to return to the edited version.

You can also hold **Space** when the page canvas or Compare control has focus. Space does not interrupt typing in a value field.

## Export

| Control | Meaning |
|---|---|
| Format | PNG, JPG, or WebP. The selected option is highlighted. |
| Scale | x1, x2, or x3 relative to the processed image dimensions. |
| Resolution | The exact width and height of the next export, in pixels. |
| Download image | Renders and downloads the selected format and size. |

For example, the 1086 × 1448 sample exports at 2172 × 2896 with x2, or 3258 × 4344 with x3. Changing scale does not resize the preview canvas.

Exports are limited to the smaller of 8192 pixels and the device's WebGL viewport, texture, and renderbuffer limits, with a maximum of 32 million pixels. Unsupported scale options are disabled. The preview uses a maximum dimension of 1200 pixels; exports render independently at the selected size. Increasing scale increases pixel dimensions but does not recover detail missing from the source.

PNG and WebP can retain transparent pixels. JPG flattens transparency through the browser's encoder. JPG and WebP request 95% quality. If an encoder falls back to PNG, the downloaded file uses the `.png` extension.

Download names use local date and time: `blurz-YYYYMMDD-HHMMSS.ext`.

## Sessions and troubleshooting

Settings are held in memory for the current page session. Reloading returns to the bundled sample and default settings. There is no undo history, project saving, or account system.

If the renderer cannot start, use a browser with WebGL support and hardware acceleration. If a GPU context is lost, reload the page. For slow exports, choose a smaller scale or reduce Color split, which needs additional texture samples.
