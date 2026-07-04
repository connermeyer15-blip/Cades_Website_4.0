# Hero Background Video + Digital Text Intro Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the hero section's static background with a looping background video of real concrete work, plus a one-time "digital text" intro (Anduril-style) that plays once on page load before giving way to the site's existing permanent hero content.

**Architecture:** `index.html` is a single static file with no build step and no test framework — everything here is inline HTML/CSS/JS, and verification is manual (visual, in a browser) plus a couple of objective `ffprobe`/`ls` checks for the video-processing steps. The hero section is restructured into stacked absolutely-positioned layers (video → dark overlay → one-time text intro → permanent content), all inside the existing `.hero` element. Progressive enhancement: the JS only *adds* animated behavior — if JS fails to run or the visitor has `prefers-reduced-motion` set, the default CSS state already shows the permanent content immediately with the video paused on its poster frame, no special-case code required.

**Tech Stack:** Plain HTML/CSS/JS (matches existing site), `ffmpeg` (installed via Homebrew) for one-time video processing.

---

## Important context for whoever implements this

- Spec: `docs/superpowers/specs/2026-07-04-background-media-hero-design.md`
- Source video (do not commit this raw file): `/Users/agent/Downloads/combined_video_allfade.mp4` — 540×960 portrait, ~41s, 22MB, H.264+AAC. `ffmpeg` reads it directly from this path; it never needs to be copied into the repo.
- This branch is `background-media`, branched from `main`. It is independent of the separate `concrete-animation-realism` branch/work — do not touch the `.process-*` scrollytelling section.
- `ffmpeg` is already installed (`brew install ffmpeg`, confirmed present at `/opt/homebrew/bin/ffmpeg`).
- There is a local preview server already running at `http://localhost:8791/` serving this project directory — after each task, refresh that URL to check the result. If it's not running, start one with `python3 -m http.server 8791` from the project root.
- **Structural note carried over from spec review:** the current `<section class="hero wrap">` applies `.wrap`'s `max-width:1180px` directly to the hero section itself, which means today's decorative gradients and any future full-bleed background are actually clipped to a centered 1180px column, not the true viewport width. Task 3 below fixes this by separating the full-bleed background layer from the width-constrained content layer — this is necessary for the video to actually reach the screen edges as the spec requires, not a separate cleanup task.

---

### Task 1: Process the source video for web delivery

**Files:**
- Create: `assets/hero-bg.mp4`

- [ ] **Step 1: Create the assets directory**

```bash
mkdir -p assets
```

- [ ] **Step 2: Strip audio and compress the video with ffmpeg**

```bash
ffmpeg -y -i "/Users/agent/Downloads/combined_video_allfade.mp4" \
  -an \
  -c:v libx264 -crf 28 -preset veryslow -pix_fmt yuv420p \
  -movflags +faststart \
  assets/hero-bg.mp4
```

- [ ] **Step 3: Verify the audio track was stripped**

Run: `ffprobe -v error -show_entries stream=codec_type -of csv=p=0 assets/hero-bg.mp4`
Expected: only `video` printed — no `audio` line. If `audio` still appears, re-run Step 2 (check the `-an` flag was applied).

- [ ] **Step 4: Verify the file size dropped meaningfully**

Run: `ls -lh assets/hero-bg.mp4`
Expected: noticeably smaller than the 22MB source (aim for well under 10MB given the small 540×960 source resolution). If it's still large, re-run Step 2 with `-crf 32` instead of `-crf 28` (higher CRF = smaller file, more compression).

- [ ] **Step 5: Commit**

```bash
git add assets/hero-bg.mp4
git commit -m "Add compressed, audio-stripped hero background video"
```

---

### Task 2: Extract a poster frame

**Files:**
- Create: `assets/hero-poster.jpg`

- [ ] **Step 1: Extract a frame 2 seconds in (avoids a possible black/fade-in frame at t=0)**

```bash
ffmpeg -y -ss 00:00:02 -i assets/hero-bg.mp4 -frames:v 1 -q:v 3 assets/hero-poster.jpg
```

- [ ] **Step 2: Verify it's a valid image at the expected resolution**

Run: `file assets/hero-poster.jpg && sips -g pixelWidth -g pixelHeight assets/hero-poster.jpg`
Expected: `file` reports `JPEG image data`; `sips` reports `pixelWidth: 540` / `pixelHeight: 960`.

- [ ] **Step 3: Commit**

```bash
git add assets/hero-poster.jpg
git commit -m "Add hero poster frame"
```

---

### Task 3: Restructure the hero into background/content layers (no visual change yet)

This is a pure structural refactor — after this task, the hero should look **identical** to how it looks right now. It exists to separate the full-bleed background area (where the video will go) from the width-constrained content area (headline/CTAs), which the current markup doesn't do (see "Important context" above).

**Files:**
- Modify: `index.html:118-135` (`.hero` and `.hero::before`/`::after` CSS)
- Modify: `index.html:136` (`.hero-inner` CSS — trivial, see below)
- Modify: `index.html:315-327` (hero HTML markup)

- [ ] **Step 1: Replace the `.hero` CSS block**

Find (lines 118-135):
```css
  .hero{
    position:relative;
    min-height:100vh;
    display:flex; flex-direction:column; justify-content:center;
    padding-top:6rem;
    overflow:hidden;
  }
  .hero::before, .hero::after{
    content:''; position:absolute; border-radius:50%; pointer-events:none;
  }
  .hero::before{
    width:60vw; height:60vw; top:-20vw; right:-15vw;
    background:radial-gradient(circle, rgba(226,103,45,0.10), transparent 65%);
  }
  .hero::after{
    width:40vw; height:40vw; bottom:-15vw; left:-10vw;
    background:radial-gradient(circle, rgba(199,204,209,0.06), transparent 65%);
  }
```

Replace with:
```css
  .hero{
    position:relative;
    min-height:100vh;
    overflow:hidden;
  }
  .hero::before, .hero::after{
    content:''; position:absolute; border-radius:50%; pointer-events:none; z-index:0;
  }
  .hero::before{
    width:60vw; height:60vw; top:-20vw; right:-15vw;
    background:radial-gradient(circle, rgba(226,103,45,0.10), transparent 65%);
  }
  .hero::after{
    width:40vw; height:40vw; bottom:-15vw; left:-10vw;
    background:radial-gradient(circle, rgba(199,204,209,0.06), transparent 65%);
  }
  .hero-content{
    /* Mirrors .wrap's max-width/padding by hand (can't reuse .wrap directly —
       it isn't positioned, and this needs position:absolute to span the full
       hero height for .scroll-cue's offset to be measured from the right box). */
    position:absolute; top:6rem; right:0; bottom:0; left:0; z-index:2;
    max-width:1180px; margin:0 auto;
    padding-left:clamp(1.25rem,4vw,2.5rem); padding-right:clamp(1.25rem,4vw,2.5rem);
    display:flex; flex-direction:column; justify-content:center;
  }
```

(The `display:flex; flex-direction:column; justify-content:center; padding-top:6rem;` that used to vertically-center `.hero-inner` within `.hero` moves to `.hero-content`, which now plays that same role one level deeper.)

- [ ] **Step 2: Nest the existing hero content inside the new `.hero-content` wrapper**

Find (lines 316-327):
```html
  <!-- HERO -->
  <section class="hero wrap">
    <div class="hero-inner">
      <div class="eyebrow hero-eyebrow">Prime Concrete Solutions — Flatwork Specialists</div>
      <h1>Built from<br>the ground up.</h1>
      <p class="hero-sub">Driveways, patios, walkways, and slabs — dug right, based right, and finished clean. Scroll down and watch exactly how a job gets built, step by step.</p>
      <div class="hero-ctas">
        <a href="#contact" class="btn btn-ember">Get a Free Estimate</a>
        <a href="#process" class="btn btn-ghost">See How We Build It</a>
      </div>
    </div>
    <div class="scroll-cue"><div class="line"></div>Scroll</div>
  </section>
```

Replace with:
```html
  <!-- HERO -->
  <section class="hero">
    <div class="hero-content">
      <div class="hero-inner">
        <div class="eyebrow hero-eyebrow">Prime Concrete Solutions — Flatwork Specialists</div>
        <h1>Built from<br>the ground up.</h1>
        <p class="hero-sub">Driveways, patios, walkways, and slabs — dug right, based right, and finished clean. Scroll down and watch exactly how a job gets built, step by step.</p>
        <div class="hero-ctas">
          <a href="#contact" class="btn btn-ember">Get a Free Estimate</a>
          <a href="#process" class="btn btn-ghost">See How We Build It</a>
        </div>
      </div>
      <div class="scroll-cue"><div class="line"></div>Scroll</div>
    </div>
  </section>
```

Note `wrap` was removed from the `<section class="hero wrap">` tag — the hero section itself is now full-bleed, and `.hero-content` carries the equivalent width constraint instead.

- [ ] **Step 3: Verify no visual regression**

Open `http://localhost:8791/` (refresh) and confirm the hero looks pixel-for-pixel the same as before: headline, subhead, CTA buttons in the same position, "Scroll" cue in the same bottom-left spot, decorative glow shapes in the same corners. Resize the browser to a wide width (>1400px) and confirm the content column stays centered and the scroll cue stays aligned with the headline's left edge (this is the specific bug this task's restructuring prevents — if it drifts to the true browser edge instead of staying aligned with the headline, the `.hero-content` positioning was not copied exactly as above).

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Restructure hero into full-bleed background + constrained content layers"
```

---

### Task 4: Add the video background and dark overlay

**Files:**
- Modify: `index.html` (CSS: add after the `.hero-content` rule added in Task 3; HTML: inside `<section class="hero">`)

- [ ] **Step 1: Add CSS for the video and overlay**

Add immediately after the `.hero-content{...}` rule from Task 3:
```css
  .hero-bg-video{
    position:absolute; inset:0; z-index:0;
    width:100%; height:100%; object-fit:cover;
  }
  .hero-bg-overlay{
    position:absolute; inset:0; z-index:1;
    background:linear-gradient(180deg, rgba(11,11,12,0.55), rgba(11,11,12,0.78));
  }
```

- [ ] **Step 2: Add the video markup**

Inside `<section class="hero">`, immediately before the `<div class="hero-content">` line, add:
```html
    <video class="hero-bg-video" muted loop playsinline poster="assets/hero-poster.jpg">
      <source src="assets/hero-bg.mp4" type="video/mp4">
    </video>
    <div class="hero-bg-overlay"></div>
```

Note there is deliberately no `autoplay` attribute here — Task 6's JS calls `.play()` explicitly so playback can be skipped under `prefers-reduced-motion` without any extra CSS.

- [ ] **Step 3: Temporarily verify playback (before reduced-motion logic exists yet)**

For this step only, temporarily add `autoplay` to the `<video>` tag so you can see it play before Task 6 wires up the real playback trigger. Open `http://localhost:8791/`, confirm: video plays, loops seamlessly, is muted, fills the hero edge-to-edge at both a wide desktop width and a narrow (~390px) mobile width, and the existing headline/CTA text is still comfortably readable over it. Also glance at the bottom-left corner glow (`.hero::after`) — it now paints above the video at the same z-index level instead of above the old flat background; at its current ~6% opacity it should be unnoticeable, but flag it if it reads as a visible smudge over the footage. Then **remove the temporary `autoplay` attribute again** before committing — Task 6 is responsible for triggering playback correctly.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "Add looping background video and readability overlay to hero"
```

---

### Task 5: Add the digital text intro (markup, CSS choreography, and JS sequencing)

This is the one-time "video plays → text types on → tagline fades in → holds → fades out → permanent content fades in" sequence. Copy choice: the intro reuses the site's own existing name/positioning line ("Prime Concrete Solutions" / "Flatwork Specialists") rather than inventing new marketing copy.

**Files:**
- Modify: `index.html` (CSS: add after the overlay CSS from Task 4; HTML: inside `<section class="hero">`; JS: new `<script>` block before `</body>`)

- [ ] **Step 1: Add the intro CSS**

Add immediately after the `.hero-bg-overlay{...}` rule from Task 4:
```css
  .hero-intro{
    position:absolute; inset:0; z-index:3;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center; pointer-events:none;
    opacity:0; transition:opacity .7s ease;
  }
  .hero.intro-playing .hero-intro{ opacity:1; }
  .hero.intro-done .hero-intro{ display:none; }

  .hero-intro-line1{
    font-family:'Oswald',sans-serif; text-transform:uppercase;
    font-size:clamp(1.1rem,3.4vw,2.1rem); letter-spacing:0.12em;
    color:var(--steel-bright);
    white-space:nowrap; overflow:hidden; width:0;
    border-right:2px solid var(--ember);
  }
  .hero.intro-playing .hero-intro-line1{
    animation: heroIntroType 1.1s steps(24,end) forwards;
  }
  @keyframes heroIntroType{ from{ width:0; } to{ width:24ch; } }

  .hero-intro-line2{
    font-family:'Oswald',sans-serif; text-transform:uppercase;
    font-size:clamp(0.68rem,1.6vw,0.85rem); letter-spacing:0.28em;
    color:var(--ember);
    margin-top:0.8rem; opacity:0;
    transition:opacity .6s ease;
  }
  .hero.intro-playing .hero-intro-line2{
    opacity:1;
    transition-delay:1.3s;
  }

  .hero-content{ opacity:1; transition:opacity .7s ease; }
  .hero.intro-playing .hero-content{ opacity:0; }
```

(The last two lines add opacity/transition to the `.hero-content` rule from Task 3 — either merge them into that existing rule directly, or add as a separate rule as shown; both work identically in CSS.)

- [ ] **Step 2: Add the intro markup**

Inside `<section class="hero">`, immediately after the `<div class="hero-bg-overlay"></div>` line (and before `<div class="hero-content">`), add:
```html
    <div class="hero-intro" aria-hidden="true">
      <div class="hero-intro-line1">Prime Concrete Solutions</div>
      <div class="hero-intro-line2">Flatwork Specialists</div>
    </div>
```

- [ ] **Step 3: Add the sequencing JS**

Add a new `<script>` block right after the existing one that ends at (current) line 669, before `</body>`:
```html
<script>
(function(){
  var hero = document.querySelector('.hero');
  var video = hero.querySelector('.hero-bg-video');
  var reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  if (reduceMotion) return; // default CSS already shows permanent content + paused poster

  video.play().catch(function(){});

  var INTRO_START_DELAY = 1500;   // wait before intro begins
  var INTRO_VISIBLE_FOR = 4700;   // total time intro is on screen (typing + hold)
  var FADE_DURATION = 700;        // matches the CSS transition durations above

  setTimeout(function(){
    hero.classList.add('intro-playing');
  }, INTRO_START_DELAY);

  setTimeout(function(){
    hero.classList.remove('intro-playing');
  }, INTRO_START_DELAY + INTRO_VISIBLE_FOR);

  setTimeout(function(){
    hero.classList.add('intro-done');
  }, INTRO_START_DELAY + INTRO_VISIBLE_FOR + FADE_DURATION);
})();
</script>
```

- [ ] **Step 4: Verify the full sequence manually**

Open `http://localhost:8791/` (hard refresh to reset the page load timers). Confirm, in order: video starts playing immediately; after ~1.5s "PRIME CONCRETE SOLUTIONS" types on with a blinking-cursor look; shortly after, "FLATWORK SPECIALISTS" fades in below it; both hold on screen for a few seconds; everything fades out; the normal headline/subhead/CTA buttons fade in at the same time and remain, sitting over the still-looping video. Reload the page again and confirm it replays the same way each time (once per load — this is expected; "plays once" in the spec means once per page load, not literally once ever).

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "Add one-time digital text intro over hero background video"
```

---

### Task 6: Verify reduced-motion behavior

No new code is expected in this task — Task 5's JS returns early under `prefers-reduced-motion: reduce`, and the default (no-class) CSS state already shows the permanent hero content immediately with the video paused on its poster frame. This task exists to confirm that design assumption actually holds in a real browser rather than just on paper.

**Files:** none expected — only touch code if this step surfaces an actual bug.

- [ ] **Step 1: Enable reduced motion and reload**

On macOS: System Settings → Accessibility → Display → enable "Reduce motion". Alternatively, in Chrome DevTools: Cmd+Shift+P → "Show Rendering" → set "Emulate CSS media feature prefers-reduced-motion" to "reduce".

Reload `http://localhost:8791/`.

- [ ] **Step 2: Confirm expected behavior**

Confirm: the video does not play (stays on the static poster frame); no type-on/fade intro sequence appears at all; the headline/subhead/CTA buttons are visible immediately with no delay or fade-in. If any of this fails, the likely culprit is the `if (reduceMotion) return;` guard or a CSS default state that unintentionally depends on a class being present — fix and re-verify before moving on.

- [ ] **Step 3: Turn reduced motion back off** (so you don't accidentally leave your test machine in that state), and re-verify the normal sequence still plays.

---

### Task 7: Final cross-width check and wrap-up

**Files:** none expected — only touch code if this step surfaces an actual bug.

- [ ] **Step 1: Check mobile width**

Resize the browser to a narrow width (~375-414px, iPhone-sized) and reload. Confirm the video still fills the hero edge-to-edge, the intro text is legible and not overflowing/wrapping awkwardly, and the permanent hero content lays out the same as it does today at that width.

- [ ] **Step 2: Re-confirm asset sizes are reasonable**

```bash
ls -lh assets/hero-bg.mp4 assets/hero-poster.jpg
```
Sanity check both are small enough for a mobile page load (video well under 10MB, poster well under 200KB). If not, revisit Task 1 Step 2's `-crf` value.

- [ ] **Step 3: Push the branch**

```bash
git push -u origin background-media
```

- [ ] **Step 4: Report completion**

Summarize what was built and link back to the spec (`docs/superpowers/specs/2026-07-04-background-media-hero-design.md`) for anyone reviewing the branch.
