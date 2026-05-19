# Video Composition

Video frames are not web pages. These rules apply to every composition regardless of brand, style, or design.md.

## design.md Is Brand, Not Layout

design.md defines what the brand looks like: colors, fonts, personality, constraints. It does NOT define how to compose a video frame. Use brand colors at video-appropriate intensity — not at web-UI opacity.

**Strict from design.md:** hex values (including background color), font families, weight relationships, Do's and Don'ts. If the user chose a light canvas, use a light canvas. If they chose dark, use dark. Do not override their palette.

**Adapt for video:** type sizes, spacing, decorative opacity, border weight, component treatments. A web UI card at `border: 1px solid #e2e3e6` with `box-shadow: 0 2px 4px rgba(0,0,0,0.06)` is invisible on video. The brand color is sacred; the application is yours.

## Density

A beat with 3 elements looks empty. A beat with 8-10 feels alive.

Every scene needs:

- **Background texture** — radial glow, oversized ghost type, color panel, grain, grid. Never solid flat color.
- **Midground content** — the actual message. Cards, stats, code blocks, images.
- **Foreground accents** — dividers, labels, data bars, registration marks, monospace metadata. The details that make it feel produced, not generated.

Aim for 8-10 visual elements per scene. Two of those should be decorative elements the user didn't ask for — you add them because empty frames look broken.

## Color Presence

Muted is fine. Flat is not. Every scene should have at least one color that pulls the eye.

- Brand accent should be VISIBLE — not a 5% opacity glow lost in compression. 15-25% for atmospheric, full saturation for focal elements.
- **Light canvases work differently than dark.** On dark: accent glows pop naturally. On light: use bolder borders (2px+ solid), stronger structural elements (rules, dividers), and full-saturation accent hits. Light backgrounds need texture (subtle grain, patterns) to avoid the "blank slide" feel. Don't switch to dark — make light cinematic.
- Tint neutrals toward the brand hue. Dead gray reads as undesigned.

## Scale

Web sizes are invisible on video. Everything scales up.

| Element            | Web     | Video    |
| ------------------ | ------- | -------- |
| Headlines          | 32-48px | 64-120px |
| Body text          | 14-16px | 28-42px  |
| Labels             | 12px    | 18-24px  |
| Decorative opacity | 3-8%    | 12-25%   |
| Borders            | 1px     | 2-4px    |
| Padding            | 16-32px | 60-140px |

If you're writing a font-size under 24px in a video composition, justify it. If you're writing decorative opacity under 10%, it's invisible.

## Motion Intensity

Subtle reads as static at 30fps. Err toward more movement than feels safe.

- Every decorative element should have ambient motion: breathe, drift, pulse, orbit. Static decoratives feel dead.
- Vary motion per scene — don't repeat the same ambient pattern.
- Scene entrances should use 3+ different eases and directions. If every element enters from `y: 30, opacity: 0`, the scene has no choreography.

## Frame Composition

- **Two focal points minimum.** The eye needs somewhere to travel.
- **Fill the frame.** Hero text: 60-80% of frame width.
- **Anchor to edges.** Pin content to left/top or right/bottom. Centered-and-floating is a web layout pattern.
- **Split frames.** Data panel left, content right. Top bar with metadata, full-width below. Zone-based layouts over centered stacks.
- **Structural elements.** Rules, dividers, border panels. They create visual paths and animate well (`scaleX: 0` → `1`).
- **Protect the subtitle band.** The bottom 1/8 of the frame is reserved for subtitles. Compose the main frame inside the remaining top 7/8. Decorative texture may continue behind the subtitle band, but important text, screenshots, source URLs, CTA buttons, faces, and card content must not.

## 9:16 From 16:9 With Blur Extension

When a dedicated 9:16 layout is not necessary, a 16:9 render may be adapted into a vertical video by placing the 16:9 frame centered over a blurred full-canvas duplicate.

Use this for:

- repo explainers where the 16:9 frame is already slide-like and readable
- screen recordings or app demos that should stay in landscape
- quick social variants where a native portrait redesign would not add clarity

Rules:

- Use a clean 16:9 source if subtitles will be burned later. Do not scale a subtitle-burned landscape master unless the user accepts smaller embedded captions.
- Build the 9:16 frame as blurred background + centered 16:9 foreground.
- Keep foreground width inside the 1080px canvas; do not crop the 16:9 foreground unless the subject is intentionally framed.
- Burn or render 9:16 subtitles on the final vertical canvas after the blur conversion.
- Inspect frames with subtitles near the bottom and sides; text must not be cut off.
- If the centered foreground collides with the subtitle band, scale the foreground smaller or move it upward slightly while keeping the blur background full-frame.

Basic composition:

```text
Layer 1: 16:9 source scaled/cropped to fill 1080x1920, heavy blur, slight dark overlay
Layer 2: 16:9 source scaled to 1080px width, centered or slightly above center
Layer 3: captions/subtitles in final 9:16 subtitle safe band
```

## Source Attribution Frames

For project-intro, research, repo, model, and tutorial videos, source URLs are part of the composition, not just the chat response.

- Add a compact source block in the opening 5-8 seconds so viewers know what the explainer is based on.
- Repeat the source block in the final 8-12 seconds with the clearest URLs: repository, docs/model card, paper, and project homepage when available.
- Treat source URLs as data labels: use monospace, tabular alignment, strong contrast, and enough hold time to read.
- In 16:9, source blocks usually work as a right-side panel, lower third, or top metadata rail.
- In 9:16, source blocks usually work as stacked rows in the upper third or above the subtitle safe area; do not place them behind burned-in captions.
- Do not shrink URLs below readable video size. If URLs are long, display host/path essentials visually and list the full clickable URLs in the final response.

## Conclusion and Summary Cards

For repo explainers, tutorials, research summaries, and project-intro videos, do not present a conclusion as a dense paragraph. Build it as a small sequence of visual cards.

Use conclusion cards when the script contains:

- "Conclusion", "summary", "takeaway", "what to remember", "quick recap"
- installation recap
- pros/limits/recommendations
- next steps or CTA

Card rules:

- One idea per card.
- 2-4 cards per summary beat.
- Each card gets its own entrance animation and enough hold time to read.
- Add seconds/frames freely; meeting the user's minimum duration matters more than compressing the ending.
- Keep cards above the subtitle safe band.
- If bilingual captions are present, let the card carry short visual labels while subtitles carry the spoken sentence.

Recommended timing for a conclusion beat:

```text
0.0-0.5s   section label enters
0.4-1.2s   card 1 enters
1.4-2.2s   card 2 enters
2.4-3.2s   card 3 enters
3.2-6.5s   all cards hold
6.5-7.2s   transition to source/CTA frame
```

Recommended structure:

```html
<section class="summary-cards content-safe">
  <article class="summary-card">
    <span class="summary-kicker">01</span>
    <h3>Install path is simple</h3>
    <p>Use Releases for users; use npm scripts for contributors.</p>
  </article>
  <article class="summary-card">
    <span class="summary-kicker">02</span>
    <h3>Configuration is centralized</h3>
    <p>Profiles, tools, skills, gateways, and memory live in one workspace.</p>
  </article>
</section>
```
