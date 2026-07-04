# Hero Background Video + Digital Text Intro

**Branch:** `background-media`

## Problem

The hero section currently has a static dark background (flat color + two subtle radial gradients). The goal is to replace it with a looping background video of real concrete work, plus a one-time "digital text" intro moment (styled after Anduril's hero treatment) that plays once on load, then gives way to the site's existing permanent hero content.

## Source asset

User-provided file: `/Users/agent/Downloads/combined_video_allfade.mp4`

- 540×960 (portrait/vertical, 9:16) — not the usual widescreen shape for a full-bleed hero
- ~41 seconds, 22MB, H.264 video + AAC audio track
- Already edited/combined by the user (clip transitions already baked in) — no concatenation work needed on our end

**Known tradeoff, accepted by user:** at 540px source width, the footage will look somewhat soft when scaled up to fill a wide desktop hero. Not addressed in this pass — revisit with higher-resolution source footage later if it reads as too blurry in practice.

## Design

### 1. Asset pipeline

Copy the source file into the project, then process with `ffmpeg` (already installed via Homebrew for this work):
- Strip the audio track (video will always play muted; no reason to ship the audio bytes)
- Re-encode/compress for web delivery — reduce bitrate from the source's ~4.4Mbps to a size appropriate for an autoplaying background loop on mobile connections
- Extract one frame as a poster image (JPEG)

Outputs committed to `assets/`: `assets/hero-bg.mp4`, `assets/hero-poster.jpg`.

### 2. Hero background rendering

Replace the hero's current flat background with:
```html
<video class="hero-bg" autoplay muted loop playsinline poster="assets/hero-poster.jpg">
  <source src="assets/hero-bg.mp4" type="video/mp4">
</video>
```
Styled with `object-fit: cover` and `position: absolute; inset: 0` so it fills the full hero section edge-to-edge at any viewport size — the browser crops the portrait source automatically based on container shape, no pre-cropping needed in the video file itself. A dark overlay (gradient, similar contrast level to the current `--void` background) sits on top so existing text/buttons keep their current contrast ratios. Plays identically on desktop and mobile (no reduced/disabled mobile path, confirmed earlier in this discussion).

### 3. Load sequence

On page load:
1. Video starts playing immediately (autoplay muted).
2. After a short delay (~1.5s), a one-time digital-text intro appears centered over the video: a headline types on character-by-character (monospace-cursor styled, e.g. "PRIME CONCRETE SOLUTIONS"), a tagline fades in beneath it, holds for a few seconds total.
3. The intro text fades out completely and does not reappear (not on loop, not on re-scroll into view — a single one-time moment per page load).
4. The hero's existing permanent content — eyebrow, "Built from the ground up" headline, subhead, the two CTA buttons, and the scroll cue — fades in once the intro text is gone, and remains on screen as it does today, now sitting over the looping video instead of the flat background.

The video itself keeps looping silently through and after this whole sequence; only the text layers change.

### 4. Reduced motion

For `prefers-reduced-motion: reduce` (the site already has an established pattern for this in the process-diagram section):
- The video does not autoplay; it stays paused on the poster frame.
- The digital-text intro sequence is skipped entirely (no type-on/fade choreography).
- The permanent hero content (headline/subhead/CTAs) is shown immediately, as it is today.

### 5. Scope

- Touches only the `.hero` section markup, its CSS, and adds a small JS sequence for the one-time intro timing, all within `index.html`.
- Adds `assets/hero-bg.mp4` and `assets/hero-poster.jpg` to the repo.
- No changes to the process-diagram (scrollytelling) section, services grid, finish options, or CTA/footer sections.
- Independent of the in-progress `concrete-animation-realism` branch — this lives on `background-media`, branched from `main`.

### Out of scope

- Video/photo backgrounds anywhere else on the site.
- A multi-clip slideshow or collage (explicitly ruled out in favor of a single continuous video).
- Further video editing/concatenation pipeline (the user already combined and fade-transitioned their clips before handing off the file).
- Sourcing or reshooting higher-resolution footage.

## Verification

Visual only — no test framework for a static marketing page. Verify by:
- Loading `index.html` locally, confirming the video autoplays, loops, and covers the hero at both desktop and mobile widths.
- Watching the load sequence once: video → intro text types on → holds → fades out → permanent hero content fades in and stays.
- Reloading the page to confirm the intro does not replay a second time incorrectly (i.e., it's tied to page load, not to scroll position).
- Checking `prefers-reduced-motion: reduce` shows the poster frame (no autoplay) and skips straight to the permanent hero content with no intro animation.
- Confirming final `assets/hero-bg.mp4` file size is reasonable for a mobile background load (meaningfully smaller than the 22MB source).
