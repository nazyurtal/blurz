# Testing

There is no automated test runner or build step. Use the checklist below for changes to `index.html`.

## Basic load and privacy

- Open `index.html` directly from disk and through a static HTTP server.
- Confirm the default image, both font weights, and all 15 preview cards load without page errors.
- Confirm the application does not require remote fonts, images, libraries, or APIs.
- Resize to desktop and phone widths. Check that the preview stays in place and controls remain reachable.
- On desktop, scroll the editor and open Color & light. Confirm the export dock does not move.

## Effects and state

- Select every effect and confirm a visible, nonempty result.
- Check that each preview card shows the loaded image with its corresponding effect.
- Change Orbit's Spread, select Flow, then return to Orbit. The edited value should remain.
- Edit a focal center on a centered effect. Check that the image changes without moving the canvas.
- Run Randomize several times. It should select from all 15 effects and preserve color edits.
- Reset the selected effect; confirm unrelated effect values and global color edits remain intact.

## Numeric fields

- Type `37` for Intensity and `-45` for Direction, then press Enter. Both sliders must match.
- Type `150` for Intensity and leave the field. It must clamp to `100`.
- Empty Grain and leave the field. It must restore the current slider value.
- Use the keyboard on a slider and confirm the number field updates.
- Confirm fields for unavailable direction/rotation settings are disabled.

## Color and comparison

- Set Saturation to `0`; the edited image should be grayscale.
- Change Exposure, Contrast, Warmth, Vignette, and Color split independently.
- Switch effects and confirm color values remain unchanged.
- Choose Reset color and confirm all six values return to neutral.
- Hold Compare or Space with the canvas/page focused. The unedited original must appear; release to restore edits.
- Type into a numeric field and confirm Space does not trigger comparison.

## Uploads

- Upload a PNG and a JPG with different aspect ratios.
- Drop an image and paste a clipboard image.
- Confirm effect previews update to the new image.
- Try a non-image file and a file above 40 MB; verify the application reports the problem.
- Test a transparent PNG and confirm PNG/WebP can retain alpha.

## Export

- Select PNG, JPG, and WebP in turn; confirm the selected format is highlighted.
- Select x1, x2, and x3 and confirm Resolution updates while the visible canvas dimensions and position remain unchanged.
- With the bundled sample, expected sizes are 1086 × 1448, 2172 × 2896, and 3258 × 4344.
- Download a file and inspect its pixel dimensions and file type with an image viewer.
- Confirm names follow `blurz-YYYYMMDD-HHMMSS.ext` using local time.
- Confirm unavailable scales are disabled when device or pixel-count limits are exceeded.
- Confirm the download button recovers after an export completes.

## Validation scope

During development, the application was checked in the desktop in-app browser. All ten added motion effects were rendered and their outputs compared for distinctness. Typed values, clamping, empty input recovery, focal-center editing, per-effect setting retention, color edits, format selection, scale changes, and stable preview bounds were checked through the UI.

This is not a claim of a completed cross-browser, operating-system, or device compatibility matrix. Recheck exports and GPU limits in the browser targeted by a change.
