# Crimson noir comic-book portfolio

A single-page personal portfolio built with plain HTML, CSS and JavaScript.
Near-black, crimson and bone-white comic-book noir, mobile-first, with
self-hosted fonts and libraries so it runs with no network access.

The opening is an original six-second procedural Three.js night-city plunge
(no footage, characters or third-party properties), driven by **one GSAP master
timeline** and followed by smooth scrolling with **Lenis synced to
ScrollTrigger**.

## Run it

```bash
npm install          # only needed after a fresh checkout / deleting node_modules
npm run dev          # http://127.0.0.1:4173
```

`npm run dev` starts `tools/serve.mjs`, a tiny zero-dependency static server.
Any static host works too — upload the project folder (or at least `index.html`
and `assets/`). No build step is required to view the site: the intro bundle
and static posters are already built and committed under `assets/`.

Open `http://127.0.0.1:4173/` in a browser:

- **First visit in a tab** plays the six-second intro once
  (`sessionStorage` key `portfolio-intro-seen`).
- **Reload / repeat visits** show the final frame immediately.
- **`?intro=1`** (e.g. `http://127.0.0.1:4173/?intro=1`) replays the intro on
  demand for review.
- **Deep links** (`/#projects`) skip the intro and jump straight to that
  section.

## The opening (6.0 s)

| Time | What happens |
| --- | --- |
| 0–2 s | Top-down view between tall blue night towers. The camera plunges with a slow roll while the supplied logo falls ahead, rotating slightly. |
| 2–4 s | Camera speeds up; the palette blends from blue night to warm orange. A busy street with moving light trails passes below; motion blur and speed lines rise. |
| 4–5 s | The logo rushes close to the camera, then a brief, soft glitch (subtle RGB split, tear, scanline sheen — no harsh flashing). |
| 5–6 s | The camera levels out to a street view down a long avenue; the logo settles centred in its circular crop, and the name, role and scroll cue fade in. |

Details:

- **One timeline.** `assets/js/main.js` builds a single paused 6.0 s GSAP
  timeline that tweens a plain `state` object (`u, warm, speed, roll, fov,
  blur, glitch, speedLines, time`) plus the DOM logo/name/cue. `onUpdate`
  calls `scene.render(state)`. The camera follows one curved path with an
  eased profile; the blue ↔ orange blend is gradual.
- **Logo.** The supplied artwork (`assets/logo.png` / `logo.webp`) is reused
  untouched inside a square, circular-clipped wrapper; only its black side
  padding is cropped by `object-fit: cover`.
- **Controls.** “Skip intro”, `Escape`, and the keyboard “Skip to content” link
  cut the timeline to its final frame. Wheel/touch scrolling is locked while
  the intro owns the screen and released on finish.
- **After the intro.** A lightweight GSAP ticker keeps advancing elapsed time
  so the street light trails keep moving as ambient motion; it pauses when the
  intro is scrolled offscreen or the tab is hidden.
- **Once per visit.** The “seen” flag is written when playback starts (or on
  skip), so reloading mid-intro never replays it.
- **Fallbacks.** The final frame is baked to
  `assets/img/intro-final.webp` (1920×1080) and
  `assets/img/intro-final-portrait.webp` (780×1688) from the real scene at
  t = 6. Those posters are shown — with the circular logo, copy and cue, no
  WebGL — for `prefers-reduced-motion: reduce`, repeat visits, missing
  GSAP/ScrollTrigger, WebGL failure and JavaScript-off. Reduced motion gets a
  calm, still page (no Lenis, no reveals animation, no ticker).
- **Performance.** The scene bundle (`assets/vendor/city-intro.js`, Three.js
  bundled with esbuild) is lazily requested only when the intro will actually
  play, after the logo and fonts are ready. Geometry is shared into one
  `InstancedMesh` (one draw call for all buildings). Three quality tiers
  (`high` on desktop, `medium` on phones and narrower/weak devices, `low` on
  coarse-pointer small screens) are chosen before loading; phone tiers use
  fewer buildings, trails and lamps and trim post effects. Renderer pixel ratio
  is capped at 2, and device pixel ratio is fixed at load. All motion is based
  on elapsed time, so speed is identical on every screen.

## What else is on the page

1. **Opening** — the 6 s intro / final still described above (full viewport).
2. **About** — framed portrait / artwork panel, speech-bubble bio, quick facts
   and a CTA. Falls back to the supplied artwork when no photo is present.
3. **Projects** — three comic issue covers; clicking a cover opens an
   accessible `<dialog>` with the full description. The “View project” button
   appears only when `link` is a non-empty URL. `Escape` and the close button
   close it, and scrolling is locked while it is open.
4. **Skills** — eight animated sticker badges (bursts, pills, tickets) in four
   ink/paper tones, plus a scrolling ticker.
5. **Contact** — light paper panel with email button, social links and
   sign-off.

## Scroll feel (Lenis + ScrollTrigger)

`assets/js/main.js` uses Lenis only when GSAP + ScrollTrigger are present and
motion is allowed:

- `autoRaf: false`; Lenis is driven by `gsap.ticker`
  (`gsap.ticker.add((time) => lenis.raf(time * 1000))` with
  `lagSmoothing(0)`), and `lenis.on('scroll', ScrollTrigger.update)` keeps
  pinned/reveal triggers in sync.
- Lenis stays stopped during the intro, is started on finish, and is stopped
  again while the project dialog or mobile menu locks scrolling.
- Touch uses native scrolling (`syncTouch: false`).
- Every in-page anchor (`#about`, `#projects`, …) is scrolled through Lenis
  with the fixed-nav height subtracted, and the hash is updated with
  `history.replaceState`. Deep links and restored scroll positions are jumped
  to after load.
- `ScrollTrigger.refresh()` runs after content/fonts settle and on resize.
  `prefers-reduced-motion` users get no Lenis and native scrolling.

The small set of Lenis styles (`html.lenis`, `html.lenis-stopped`, etc. plus
`.lenis-smooth` anchor offsets) is inlined at the end of
`assets/css/styles.css`.

## Make it yours — one file

All personal copy lives in **`assets/js/content.js`** (`window.PORTFOLIO_DATA`).
No facts about the owner were invented: everything in `[square brackets]`
renders as a highlighted fill-in chip. Open the file and edit:

- `identity` — name, role, email, about image (and fallbacks / alt text)
- `opening` — kicker, scroll cue, skip label
- `about` — eyebrow, heading, caption, drop cap, bio, facts, CTA
- `projects.items` — number, title, tagline, description, meta, cover image,
  image alt, link (add/remove items freely; cards render from the array)
- `skills.items` — label, note, `tone` (`crimson` | `bone` | `ink` | `outline`),
  `shape` (`burst` | `pill` | `ticket`)
- `contact` — eyebrow, heading, blurb, email button label, socials (`url: ""`
  keeps a platform disabled / visibly an “add link” placeholder), footer note

Search the file for `[` and replace every bracket before launch. Navigation
labels live in `index.html` (`#siteNav`, `#mobileMenu`).

### Assets

| What | Where | Notes |
| --- | --- | --- |
| Supplied logo artwork | `assets/logo.png`, `assets/logo.webp` | Used untouched from the supplied image (intro logo + About fallback). Derived crops: `assets/logo-face.png` (circular face crop for the navbar) and `assets/favicon-32.png`, `assets/favicon-64.png`, `assets/apple-touch-icon.png`. |
| Intro scene | `src/city-scene.js`, `src/entry.js` → `assets/vendor/city-intro.js` | Original procedural Three.js scene. Edit `src/` and run `npm run build:intro`; or tune timings/easing in `assets/js/main.js` and rebuild the bundle. |
| Intro final-frame posters | `assets/img/intro-final.webp`, `assets/img/intro-final-portrait.webp` | Baked from the real scene at t = 6 by `npm run poster`. Regenerate after any change to the final-state look. |
| About photo | point `identity.aboutImage` to `assets/me.jpg` | `aboutImageFallback: "assets/logo.png"` is shown if it fails to load. No `me.jpg` was supplied, so the artwork is used. |
| Project covers | `assets/img/project-01..03.svg` | Original placeholder covers. Use any square-ish image (SVG/PNG/WebP/JPG) and update each project’s `image` and `imageAlt`. |
| Fonts | `assets/fonts/*.woff2` | Anton, Bangers, Barlow Condensed — self-hosted, SIL OFL. |
| Libraries | `assets/vendor/gsap.min.js`, `ScrollTrigger.min.js`, `lenis.min.js` | Self-hosted copies (GSAP, ScrollTrigger and Lenis). |
| Reference artwork | `source-assets/logo-original.jpg` | Original supplied reference file; not loaded by the site. |

### Editing the intro scene

The scene source is plain ES modules under `src/`:

```bash
npm run build:intro    # esbuild → assets/vendor/city-intro.js (classic IIFE)
npm run poster         # needs `npm run dev` running → rebakes both posters
```

`src/city-scene.js` exports `createCityScene(options)` and `buildCamEase()`.
`assets/js/main.js` exposes nothing by default, but sets
`window.__portfolioIntro = { timeline, state, scene, tier }` while an intro is
active and after it finishes, which the test/screenshot scripts use to scrub
the timeline. Quality tiers live in `chooseTier()` in `main.js` and
`TIERS` in `src/city-scene.js`.

## Checks

With the dev server running (`npm run dev` in another terminal):

```bash
npm run verify   # 57 behaviour checks: 6 s timeline beats, eased real-time
                 # playback, skip button/Escape/skip-link, deep links, repeat
                 # visit still, reduced motion, WebGL/GSAP/no-JS fallbacks,
                 # Lenis smooth wheel + ScrollTrigger hand-off, resize, mobile
                 # tier/layout/menu/dialog, small/landscape/tablet layout
npm run shots    # screenshots + layout/overflow/font audit → %TEMP%\opencode\shots
                 # or: node tools/shoot.mjs desktop|mobile|tablet|reduce|filmstrip|site|all
```

`tools/verify.mjs` and `tools/shoot.mjs` use `playwright-core` driving an
installed Chrome/Edge (`CHROME_PATH` overrides the browser path; headless
SwiftShader is enabled so WebGL runs without a GPU). `PORTFOLIO_URL` defaults
to `http://127.0.0.1:4173/`, and `SHOT_DIR` overrides the screenshot folder.

`tools/shoot.mjs` captures:

- `intro-desktop-0_0 … intro-desktop-6_0` and `intro-mobile-*` — frames
  scrubbed from the single GSAP timeline, plus `intro-*-done`;
- `desktop-*`, `mobile-*`, `tablet-*` — opening still and every section,
  project dialog, mobile menu (with an overflow/offender + font audit);
- `reduce-desktop-top`, `reduce-mobile-top` and `*-full` — reduced-motion
  stills and full-page captures.

## Structure

```
index.html                      page shell, header, intro stage, sections, dialog
assets/css/styles.css           all styles incl. intro, Lenis essentials, reduced/static fallbacks
assets/js/content.js            EDIT ME — every piece of personal copy
assets/js/main.js               content binding, nav, dialog, Lenis + GSAP intro/scroll
assets/fonts/                   self-hosted woff2 files
assets/vendor/                  city-intro.js (built), gsap.min.js, ScrollTrigger.min.js, lenis.min.js
assets/logo*                    supplied artwork + derived crops/icons
assets/img/intro-final*.webp    baked final-frame posters (static/reduced/fallback)
assets/img/project-*.svg        placeholder project covers
src/city-scene.js               procedural Three.js city, camera path, post-processing, tiers
src/entry.js                    bundle entry exposing window.CityIntro
tools/serve.mjs                 tiny static preview server
tools/build-intro.mjs           bundles src/ → assets/vendor/city-intro.js (esbuild)
tools/make-poster.mjs           bakes final-frame posters via headless Chrome + sharp
tools/verify.mjs                automated behaviour checks
tools/shoot.mjs                 screenshot + audit harness
source-assets/                  original supplied reference artwork + intro-filmstrip.jpg review sheet
```

## Notes

- The supplied artwork was used as-is at the owner’s request; the intro scene
  is original and adds no franchise characters, logos, footage or names
  anywhere in copy, metadata or code.
- No real details (name, role, bio, projects, skills, socials, email) or real
  `me.jpg` were provided, so those remain clearly marked placeholders.
- `html.reduce`, `html.static`, `html.no-js`, `html.webgl-failed` and
  `html.intro-still` select the non-animated/fallback layouts.
- The scene uses one shared-geometry `InstancedMesh`; buildings, roof props,
  light trails and lamps are instanced, and the bundle is only fetched when
  the intro is actually going to play.
