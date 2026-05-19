# Web Asset Sourcing

Use when a video needs screenshots, product imagery, logos, background footage, UI examples, diagrams, or contextual visuals and the user allows internet search.

## Source Strategy

Prefer assets in this order:

1. **User-provided files** — already cleared by the user for this project.
2. **Official project sources** — repository README images, documentation screenshots, press kits, demo videos, release assets, model cards, papers, or official websites.
3. **Permissive/public-domain libraries** — assets with clear usage terms suitable for the requested deliverable.
4. **Generated or self-created assets** — diagrams, UI mockups, abstract backgrounds, title textures, charts, and icon-like visualizations created specifically for the video.
5. **ChatGPT/Codex generated images** — when running in a ChatGPT/Codex environment with built-in image generation, create custom images directly for the video when web assets would be generic, unclear, or hard to license.

Avoid using random web images or videos as final assets when the source, author, or usage terms are unclear. They may be used as visual references for creating a new transformed asset, but not copied directly into the deliverable.

## Modification and Adaptation

Downloaded web assets should be made production-ready before entering the composition:

- Crop to the target aspect ratio or into an intentional frame.
- Remove browser chrome, compression artifacts, dead margins, and unrelated UI.
- Adjust exposure, contrast, sharpness, and color so it matches `design.md`.
- Add depth treatment: border, shadow, glow, scanline, blur background, or panel mask.
- Convert long screenshots into readable detail cards or motion pans instead of shrinking them.
- For vertical videos, redesign the asset placement; do not blindly scale down a landscape screenshot.
- If an official screenshot contains small UI text that will not read in video, recreate the key point as a designed card or callout.

When a web asset is only an inspiration/reference, create a new derivative visual such as:

- diagram card
- stylized UI mockup
- simplified architecture map
- cropped texture/background
- animated stat or timeline
- source-attributed screenshot montage

## ChatGPT/Codex Image Generation

When the environment provides built-in image generation, use it for custom visuals that should be owned by the video rather than copied from the web.

Good uses:

- mascot or character cutouts
- product-metaphor illustrations
- background plates and textures
- transparent icons or object cutouts
- scene-specific concept art
- abstract data/AI/architecture visuals
- social-card hero images

Prompt rules:

- Ask for a clean composition that can be cropped for both 16:9 and 9:16 when needed.
- If the asset will be layered over a HyperFrames scene, request "transparent background" or "removed background" when supported.
- Avoid embedded text in generated images unless the text is decorative only; render important text in HTML/CSS instead.
- Request separated subjects with clear silhouettes for motion and parallax.
- For UI-like images, generate visual metaphors or mockups, not fake screenshots that could be mistaken for the real product.

Post-process generated images before use:

- Save the generated file under `assets/source/original/`.
- If the background is not actually transparent, remove or mask it before use.
- Crop, pad, sharpen, color-match, and export a production version under `assets/source/processed/`.
- Prefer PNG/WebP for transparent cutouts and JPG/WebP for full-frame backgrounds.
- Test the asset on both dark and light scenes if it appears in multiple contexts.

## Source Ledger

Every externally sourced asset must be recorded in a local ledger:

```text
assets/source/asset-ledger.md
```

Minimum fields:

```md
| File              | Source URL or generation prompt                                      | Source type                   | License/permission note  | Changes made                                    | Used in scenes |
| ----------------- | -------------------------------------------------------------------- | ----------------------------- | ------------------------ | ----------------------------------------------- | -------------- |
| hero.png          | https://example.com/repo/README.md                                   | official README image         | official project source  | cropped, sharpened, color-matched               | 01, 15         |
| mascot-cutout.png | Prompt: friendly desktop AI assistant mascot, transparent background | ChatGPT/Codex generated image | generated for this video | background removed, color-matched, exported PNG | 03, 12         |
```

Also keep original downloads separate from processed assets:

```text
assets/source/original/
assets/source/processed/
```

Composition files should use `processed/` assets unless there is a reason to show an untouched source screenshot.

## In-Video Attribution

For project-intro, research, repo, model, and tutorial videos:

- Include source URLs in the opening and closing source blocks.
- If a specific third-party asset is central to a scene, add a small readable source label near the asset or list it in the closing source block.
- Do not put source labels inside the bottom 1/8 subtitle safe band.

## Quality Gate

Before final render:

- Check that every non-user-provided asset appears in `asset-ledger.md`.
- For generated images, record the prompt or a concise prompt summary in `asset-ledger.md`.
- For requested transparent/removed-background images, visually confirm the alpha channel or mask works in the actual composition.
- Confirm the final composition uses processed local files, not hotlinked remote URLs.
- Confirm important visual details survive both 16:9 and 9:16 renders.
- Take at least one screenshot containing a web-sourced asset and inspect readability.
- If usage rights are unclear, replace the asset with a generated/self-created equivalent or an official project source.
