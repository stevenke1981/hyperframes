# Captions

## Language Rule (Non-Negotiable)

**Never use `.en` models unless the user explicitly states the audio is English.** `.en` models TRANSLATE non-English audio into English instead of transcribing it.

1. User says the language → `--model small --language <code>` (no `.en`)
2. User says English → `--model small.en`
3. Language unknown → `--model small` (no `.en`, no `--language`) — auto-detects

---

Analyze spoken content to determine caption style. If user specifies a style, use that. Otherwise, detect tone from the transcript.

## Transcript Source

```json
[
  { "text": "Hello", "start": 0.0, "end": 0.5 },
  { "text": "world.", "start": 0.6, "end": 1.2 }
]
```

For transcription commands, whisper models, external APIs, see [transcript-guide.md](transcript-guide.md).

## Style Detection (When No Style Specified)

Read the full transcript before choosing. Four dimensions:

**1. Visual feel** — corporate→clean; energetic→bold; storytelling→elegant; technical→precise; social→playful.

**2. Color palette** — dark+bright for energy; muted for professional; high contrast for clarity; one accent color.

**3. Font mood** — heavy/condensed for impact; clean sans for modern; rounded for friendly; serif for elegance.

**4. Animation character** — scale-pop for punchy; gentle fade for calm; word-by-word for emphasis; typewriter for technical.

## Per-Word Styling

Scan for words deserving distinct treatment:

- **Brand/product names** — larger size, unique color
- **ALL CAPS** — scale boost, flash, accent color
- **Numbers/statistics** — bold weight, accent color
- **Emotional keywords** — exaggerated animation (overshoot, bounce)
- **Call-to-action** — highlight, underline, color pop
- **Marker highlight** — for beyond-color emphasis, see [css-patterns.md](css-patterns.md)

## Script-to-Style Mapping

| Tone         | Font mood                | Animation                          | Color                       | Size    |
| ------------ | ------------------------ | ---------------------------------- | --------------------------- | ------- |
| Hype/launch  | Heavy condensed, 800-900 | Scale-pop, back.out(1.7), 0.1-0.2s | Bright on dark              | 72-96px |
| Corporate    | Clean sans, 600-700      | Fade+slide, power3.out, 0.3s       | White/neutral, muted accent | 56-72px |
| Tutorial     | Mono/clean sans, 500-600 | Typewriter/fade, 0.4-0.5s          | High contrast, minimal      | 48-64px |
| Storytelling | Serif/elegant, 400-500   | Slow fade, power2.out, 0.5-0.6s    | Warm muted tones            | 44-56px |
| Social       | Rounded sans, 700-800    | Bounce, elastic.out, word-by-word  | Playful, colored pills      | 56-80px |

## Word Grouping

- **High energy:** 2-3 words. Quick turnover.
- **Conversational:** 3-5 words. Natural phrases.
- **Measured/calm:** 4-6 words. Longer groups.

Break on sentence boundaries, 150ms+ pauses, or max word count.

## Positioning

- **Reserve the bottom 1/8 of the frame for captions.** Treat it as a protected subtitle safe band. All important composition content must stay above it.
- **Landscape (1920x1080):** reserve y=945-1080 for subtitles; keep core content above y=900. Center captions inside the band.
- **Portrait (1080x1920):** reserve y=1680-1920 for subtitles; keep core content above y=1600. Center captions inside the band.
- Never cover the subject's face
- `position: absolute` — never relative
- One caption group visible at a time

Reusable CSS safe-band pattern:

```css
:root {
  --caption-safe-band: 12.5%;
}

.content-safe {
  height: calc(100% - var(--caption-safe-band));
  padding-bottom: 0;
  box-sizing: border-box;
}

.caption-band {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: var(--caption-safe-band);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 7%;
  box-sizing: border-box;
  z-index: 80;
  pointer-events: none;
}
```

For FFmpeg/ASS burned subtitles, align the primary and secondary lines inside this same band:

- Primary language: larger, centered, just above the bottom margin.
- Secondary language: smaller, centered below or above the primary line with enough separation.
- Use `PlayResX/PlayResY` values that match the target aspect ratio; do not reuse a 16:9 ASS file for 9:16.
- Keep `MarginV` within the bottom 1/8 band. Increase `MarginV` if the text touches the frame edge.
- For 9:16 converted from a 16:9 master, burn subtitles after the conversion on the final 1080x1920 canvas. Do not rely on subtitles already burned into the 16:9 foreground; they may become too small, too low, or visually trapped inside the scaled landscape frame.

9:16 subtitle QA:

- Extract a frame from the first caption, a dense middle caption, and the final caption.
- Check the bottom, left, and right edges for clipped glyphs.
- Check Chinese descenders/punctuation and English lowercase letters; clipping is often subtle.
- If any text touches the edge, increase ASS `MarginV`, lower font size slightly, or split the caption into a shorter phrase group.
- If the 9:16 output uses a blurred 16:9 background, keep captions above the blur/foreground seam and inside the final canvas safe band.

Recommended FFmpeg order for 16:9-to-9:16 conversion with new subtitles:

```bash
# 1. Build vertical canvas: blurred background + centered 16:9 foreground
ffmpeg -i landscape-clean.mp4 \
  -filter_complex "[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=24:2[bg];[0:v]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2[v]" \
  -map "[v]" -map 0:a? -c:v libx264 -c:a copy portrait-clean.mp4

# 2. Burn a 9:16 ASS file on the final 1080x1920 canvas
ffmpeg -i portrait-clean.mp4 \
  -vf "subtitles=subtitles-9x16.ass" \
  -c:v libx264 -c:a copy portrait-final.mp4
```

## Progressive Caption Entry

Captions must arrive in phrase-sized groups. Do not display a whole paragraph, a full narration sentence block, or a bilingual transcript all at once.

Timing rules:

- Group 3-8 Chinese characters for energetic social captions, 8-16 characters for tutorial/explainer captions.
- Group 2-6 English words, depending on pace.
- Break on natural pauses, punctuation, or clause boundaries.
- Keep each group visible long enough to read, then kill it before the next group enters.
- For bilingual captions, show the primary language first and the secondary language 0.08-0.20s later. They may overlap as one bilingual pair, but the next pair must wait until the current pair exits.

Timeline pattern:

```js
groups.forEach(function (group, i) {
  const el = document.getElementById(`caption-${i}`);
  const start = group.start;
  const end = group.end;

  tl.from(
    el.querySelector(".caption-primary"),
    {
      y: 18,
      opacity: 0,
      filter: "blur(8px)",
      duration: 0.18,
      ease: "power3.out",
    },
    start,
  );

  tl.from(
    el.querySelector(".caption-secondary"),
    {
      y: 12,
      opacity: 0,
      filter: "blur(6px)",
      duration: 0.16,
      ease: "power2.out",
    },
    start + 0.12,
  );

  tl.to(
    el,
    {
      opacity: 0,
      y: -8,
      duration: 0.14,
      ease: "power2.in",
    },
    Math.max(start + 0.5, end - 0.14),
  );

  tl.set(el, { opacity: 0, visibility: "hidden" }, end);
});
```

For ASS subtitles, split long narration into multiple `Dialogue` events with staggered start/end times instead of placing the full paragraph in one event. When generating bilingual ASS, each language line should share the same phrase window, not the whole scene duration.

## Text Overflow Prevention

Use `window.__hyperframes.fitTextFontSize()`:

```js
var result = window.__hyperframes.fitTextFontSize(group.text.toUpperCase(), {
  fontFamily: "Outfit",
  fontWeight: 900,
  maxWidth: 1600,
});
el.style.fontSize = result.fontSize + "px";
```

Options: `maxWidth` (1600 landscape, 900 portrait), `baseFontSize` (78), `minFontSize` (42), `fontWeight`, `fontFamily`, `step` (2).

CSS safety nets: `max-width` on container, `overflow: visible` (**not** `hidden` — hidden clips scaled emphasis words and glow effects), `position: absolute`, explicit `height`. When per-word styling uses `scale > 1.0`, compute `maxWidth = safeWidth / maxScale` to leave headroom.

**Container pattern:** Full-width absolute container, centered. Do **not** use `left: 50%; transform: translateX(-50%)` — causes clipping at composition edges.

## Caption Exit Guarantee

Every group **must** have a hard kill after exit animation:

```js
tl.to(groupEl, { opacity: 0, scale: 0.95, duration: 0.12, ease: "power2.in" }, group.end - 0.12);
tl.set(groupEl, { opacity: 0, visibility: "hidden" }, group.end); // deterministic kill
```

Self-lint after building timeline — place **before** `window.__timelines[id] = tl` so it runs at composition init:

```js
GROUPS.forEach(function (group, gi) {
  var el = document.getElementById("cg-" + gi);
  if (!el) return;
  tl.seek(group.end + 0.01);
  var computed = window.getComputedStyle(el);
  if (computed.opacity !== "0" && computed.visibility !== "hidden") {
    console.warn(
      "[caption-lint] group " + gi + " still visible at t=" + (group.end + 0.01).toFixed(2) + "s",
    );
  }
});
tl.seek(0);
```

## Further References

- [dynamic-techniques.md](dynamic-techniques.md) — karaoke, clip-path reveals, slam words, scatter exits, elastic, 3D rotation
- [transcript-guide.md](transcript-guide.md) — transcription commands, whisper models, external APIs
- [css-patterns.md](css-patterns.md) — CSS+GSAP marker highlighting (deterministic, fully seekable)

## Constraints

- Deterministic. No `Math.random()`, no `Date.now()`.
- Sync to transcript timestamps.
- One group visible at a time.
- Every group must have a hard `tl.set` kill at `group.end`.
- The compiler embeds supported fonts automatically — just declare `font-family` in CSS.
