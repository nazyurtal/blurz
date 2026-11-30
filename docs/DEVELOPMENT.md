# Development notes

blurz is a single, self-contained `index.html`. It contains HTML, CSS, JavaScript, GLSL shaders, two embedded font files, and the default sample image. There is no framework, dependency installation, build step, or backend.

## Run locally

Open `index.html` directly, or serve the repository root:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Both routes use the same application. GitHub Pages serves the root `index.html`; `.nojekyll` skips Jekyll processing.

## Repository layout

| Path | Purpose |
|---|---|
| `index.html` | Complete runnable application and embedded assets. |
| `README.md` | Short overview and entry points. |
| `docs/USER_GUIDE.md` | Controls, effects, exports, and limits. |
| `docs/DEVELOPMENT.md` | Architecture and editing instructions. |
| `docs/TESTING.md` | Manual regression checklist and recorded validation scope. |
| `docs/screenshot.png` | Application screenshot used by the README. |
| `docs/PLUS_JAKARTA_SANS_OFL.txt` | Font license. |
| `THIRD_PARTY_NOTICES.md` | Embedded asset attribution. |
| `CONTRIBUTING.md` | Contribution workflow. |
| `CHANGELOG.md` | Notable changes. |

## Code map

The script follows this order:

| Function or state | Role |
|---|---|
| `effectKeys`, `colorKeys`, `defaults`, `colorDefaults` | Setting keys and neutral or per-effect defaults. |
| `effectSettings` | In-memory values retained separately for every effect. |
| `shader`, `setup` | Compile and link the WebGL program; initialize geometry and the source texture. |
| Fragment shader `mode` branches | Implement the 15 effects, keyed by the preset's numeric index. |
| `dimensions`, `exportDimensions`, `canExport`, `updateExport` | Calculate preview/export sizes and disable unsupported scales. |
| `draw` | Render a preview, thumbnail, or full export. |
| `sync`, `updateNumber` | Keep typed fields, sliders, disabled controls, and rendering synchronized. |
| `select` | Save the previous effect's settings and restore the selected effect. |
| `refreshThumbnails`, `scheduleThumbnails` | Render image-derived preset cards; debounce updates during color editing. |
| `load`, `openFile` | Decode, validate, and proportionally reduce uploaded images. |
| `compare` | Bypass all edits while comparing. |
| Event handlers | File selection, drop, paste, numeric input, reset, randomization, color, format, scale, and download. |

The base64 strings are assets, not application logic. Avoid formatting or manually editing their contents.

## Rendering architecture

The visible `canvas` is a 2D canvas. The separate, detached `renderer` canvas owns a WebGL 1 context with `preserveDrawingBuffer` enabled.

1. `load` decodes the source and uploads it as a texture.
2. `draw` sets uniforms for the current settings and renders a full-screen quad on `renderer`.
3. Preview draws copy the WebGL output into the visible 2D canvas.
4. Thumbnail draws use a maximum dimension of 160 pixels and never resize the visible canvas.
5. Export draws resize only `renderer` and encode its image with `toBlob`.

Keeping these canvases separate prevents export size changes and thumbnail generation from moving the artboard. Preview and export share the same shader. Source dimensions drive grain and aspect-ratio calculations, keeping effect coordinates consistent across export scales.

The fragment shader averages 160 weighted texture samples per output pixel. Directional modes displace UV coordinates; circular modes rotate aspect-correct coordinates around a movable center; zoom modes scale them toward the center. Out-of-bounds UVs are mirrored. Color split requests extra samples for red and blue. After effect blending, the shader applies exposure, contrast, saturation, warmth, and vignette.

There is no worker or asynchronous render queue. Rendering occurs on the browser's graphics path; `toBlob` completes asynchronously. The `busy` flag prevents overlapping downloads.

## State and controls

- Effect values are remembered only in the current page session.
- Color edits are global and survive effect changes.
- Reset beside Effects resets the selected effect; Reset color resets global color values.
- Input handlers clamp and round integer values. Temporary empty numeric input is allowed while typing.
- Preview updates are scheduled through `requestAnimationFrame`.
- Color-driven thumbnail updates are debounced by 240 ms.
- No local storage, cookies, telemetry, or remote API is used by the application.

## Adding an effect

1. Append a six-value default array to `defaults`, in `effectKeys` order: intensity, spread, angle, grain, center X, center Y.
2. Add a matching `.effect` button with the next `data-effect` index, an empty `.swatch`, and an English name. Set `aria-pressed="false"`.
3. Add the corresponding `mode` branch in the fragment shader. Keep sample coordinates in normalized UV space and account for aspect ratio during rotation.
4. Add its index to `centeredEffects` and/or `directedEffects` where applicable.
5. Extend the rotation-label condition if the angle field represents rotation.
6. Update the effect table in `docs/USER_GUIDE.md` and the changelog.
7. Test selection, numeric input, thumbnails, comparison, randomization, and export.

Randomization and per-effect storage derive their lengths from the preset arrays; do not introduce a separate hard-coded effect count.

## Adding a setting

Add the key to the appropriate key list, define its defaults, add a number field and a range input with matching `key` and `keyVal` IDs, and read the uniform in the shader. Both controls need matching min/max/step values and English accessible labels. Color settings also need a neutral default and a user-guide entry.

## Layout and visual conventions

Keep the interface flat, grayscale, compact, and in English. Plus Jakarta Sans uses only Regular (400) and Medium (500). Radius tokens define 8 px panels, 6 px controls, 4 px fields, 3 px inset corners, and 2 px image corners. Circular slider handles and the square edge of the export dock are intentional exceptions.

The desktop sidebar has an independently scrolling editor and a fixed export dock. On phones, the upper preview remains fixed above a scrolling control area. The effect gallery is one list without category tabs.

## Limits and failures

Uploads are capped at 40 MB and reduced to fit the source texture limit and 32 million pixels. Export dimensions must fit the smaller of 8192 and the device's texture, renderbuffer, and viewport limits, and must not exceed 32 million pixels. GPU limits differ between browsers and devices.

If WebGL is unavailable or its context is lost, the application displays a message and disables downloading. Browser-supported encoding determines whether PNG, JPG, or WebP can be produced. Always use the resulting blob's MIME type for the download extension.

## Embedded assets

The Plus Jakarta Sans font data uses `@font-face` with data URLs. The sample image is passed directly to `load` as a PNG data URL. Replacing an asset requires updating its data URL in `index.html`; preserve the font license and asset notices.

See [TESTING.md](TESTING.md) before publishing changes.
