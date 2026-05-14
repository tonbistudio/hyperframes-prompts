# HyperFrames Research Notes

## Short introduction

HyperFrames is an open-source framework for creating deterministic videos with web technology. You define a video as HTML, CSS, JavaScript, GSAP, Canvas, WebGL, WebGPU, Three.js, audio, and media assets, then HyperFrames renders it frame by frame into MP4 or other supported outputs.

The core idea is simple: **write HTML, render video.**

It is especially strong for AI-agent workflows because agents already understand HTML and can edit source files directly. Instead of dragging clips in a traditional editor, an agent can create a composition, validate it, preview it, iterate on the code, then render the final video.

## Core mental model

HyperFrames is best understood as an **agent-native motion design system**, not a generic prompt-to-video tool.

A HyperFrames video usually combines:

- HTML for layout
- CSS for styling and visual atmosphere
- GSAP for deterministic timelines
- Data attributes for timing and clip structure
- Canvas, WebGL, WebGPU, or Three.js for advanced visual effects
- FFmpeg for encoding
- Chrome for frame-accurate capture
- Registry blocks for reusable visual components
- AI agents for capture, scripting, storyboarding, code generation, iteration, and rendering

A typical composition looks like this:

```html
<div id="root" data-composition-id="demo" data-start="0" data-width="1920" data-height="1080">
  <video id="clip-1" data-start="0" data-duration="5" data-track-index="0" src="intro.mp4" muted playsinline></video>

  <h1 class="clip" data-start="1" data-duration="4" data-track-index="1">
    Welcome to HyperFrames
  </h1>
</div>
```

Then you render it:

```bash
npx hyperframes render --output demo.mp4
```

## Why it matters

Most AI video tools generate pixels directly. That is useful for surreal, cinematic, or generative clips, but weak for technical content because they often hallucinate UI, numbers, diagrams, code, or product details.

HyperFrames takes the opposite path. It makes video out of structured, inspectable web code. That means it is much better suited for:

- product explainers
- technical diagrams
- charts and benchmark stories
- website-to-video workflows
- repo architecture explainers
- motion graphics around real screenshots
- social-native overlays like X posts and Reddit posts
- talking-head enhancements with captions and foreground graphics

The key advantage is **determinism**. Same input, same output. That makes it useful for CI, agent workflows, batch rendering, and repeatable production systems.

## Best use cases

### 1. Website-to-video

This is probably the strongest workflow.

HyperFrames can capture a website and extract:

- screenshots
- visible text
- colors
- fonts
- page sections
- CTAs
- assets
- image descriptions
- videos
- Lottie files
- animation metadata
- shaders, when available

Then an agent can turn that source material into a script, design reference, storyboard, compositions, voiceover, and final video.

Best for:

- startup launch videos
- SaaS product explainers
- landing page summaries
- feature announcements
- founder pitch videos
- AI tool reviews
- homepage-to-ad transformations

Prompt shape:

```text
Create a 25-second product launch video from https://example.com.
Audience: technical founders.
Vibe: premium, technical, cinematic.
Structure:
1. Hook using the homepage hero claim.
2. Problem.
3. Top 3 product features.
4. Proof, metrics, or screenshots.
5. CTA.
Use captured colors, fonts, screenshots, and assets.
Avoid generic stock-video energy.
```

### 2. GitHub repo to architecture explainer

HyperFrames is strong for turning technical repositories into visual explanations.

Best for:

- “This repo in 45 seconds”
- architecture walkthroughs
- API explainers
- model or framework intros
- devtool launch trailers
- README-to-video summaries

Useful blocks and patterns:

- terminal typing
- flowchart blocks
- file-tree animations
- architecture diagrams
- animated code snippets
- data charts for benchmarks
- product UI screenshots in device frames

Prompt shape:

```text
Using HyperFrames, turn this GitHub repo into a 45-second architecture explainer:
https://github.com/example/project

Audience: AI engineers and technical founders.
Style: Swiss Pulse with Data Drift accents.
Structure:
1. Hook: what problem the repo solves.
2. Architecture: show major components as a flowchart.
3. Demo path: input to processing to output.
4. Why it matters: one concrete use case.
5. CTA: star the repo or try the demo.

Use terminal typing, flowchart connectors, and one cinematic zoom transition.
Do not invent features not present in the README or source.
```

### 3. Animated data stories

HyperFrames is excellent for technical charts because charts can be built as real DOM, SVG, or Canvas rather than hallucinated pixels.

Best for:

- benchmark comparisons
- model cost curves
- GPU memory comparisons
- open model versus closed model trends
- token price trends
- onchain metrics
- “one chart explains X” videos

Useful examples and blocks:

- `data-chart`
- `nyt-graph`
- Canvas 2D procedural charts
- SVG path drawing
- animated counters
- kinetic typography for the key number

Prompt shape:

```text
Turn this CSV into a 30-second animated data story.
Start with the surprising stat, animate the chart, then end with the implication.
Audience: technical founders.
Style: Data Drift.
Use large readable numbers, 2 to 3 colors max, and a final freeze-frame with the key stat.
```

### 4. Talking-head enhancement

HyperFrames can enhance talking-head content with captions, motion graphics, and transparent video overlays.

The background removal command can create a transparent WebM subject cutout:

```bash
npx hyperframes remove-background subject.mp4 -o subject.webm
```

It can also create an inverse-alpha background plate:

```bash
npx hyperframes remove-background subject.mp4 \
  -o subject.webm \
  --background-output plate.webm
```

That enables text-behind-subject effects:

- base video at the bottom
- giant headline or graphic in the middle
- transparent presenter cutout on top

Best for:

- short-form hooks
- YouTube intros
- AI explainers
- creator clips
- educational overlays
- text-behind-subject motion graphics

Prompt shape:

```text
Use this talking-head clip. Create a 9:16 short-form hook.
At 1.2s, reveal the phrase “LOCAL AI IS BACK” behind the subject.
Use background removal so the subject occludes the text.
Captions stay in the bottom safe zone.
Style: Shadow Cut with Data Drift accents.
Add subtle audio-reactive glow to the headline.
```

### 5. Social-native editorial videos

HyperFrames has registry blocks for internet-native content:

- `x-post`
- `reddit-post`
- `yt-lower-third`
- `tiktok-follow`
- `instagram-follow`
- `spotify-card`
- `macos-notification`

This makes videos feel native to online culture instead of corporate and generic.

Best formats:

- “This X post explains the new narrative”
- “A Reddit question answered visually”
- “GitHub commit as the hook”
- “Comment-to-explainer”
- “Notification-driven product story”

Prompt shape:

```text
Make a 20-second video around this X post.
Start with the post as a card, zoom into the key sentence, branch into 3 implications, then end with a CTA.
Use a clean technical style and one glitch transition for the reveal.
```

### 6. Kinetic typography

HyperFrames works well for bold text-driven videos.

Best for:

- hooks
- episode intros
- launch teasers
- hype reels
- title cards
- short-form claim videos

Useful example:

- `kinetic-type`

Prompt shape:

```text
Make a 12-second kinetic typography reel.
Text is the entire visual.
Style: Maximalist Type.
Fast, bold, high-contrast, with one ridged-burn transition.
```

### 7. Product demos from screenshots

HyperFrames can use screenshots as motion design material rather than static images.

Best for:

- SaaS feature demos
- AI app walkthroughs
- mobile app launch videos
- UI reveal sequences
- product comparison videos

Useful blocks:

- `app-showcase`
- `product-promo`
- `ui-3d-reveal`
- `vfx-iphone-device`

Prompt shape:

```text
Create a 30-second product demo from these screenshots.
Use three floating phone screens, zoom into feature moments, add concise captions, and avoid voiceover.
Style: premium app-store launch video.
```

## Registry items worth knowing

### Starter examples

- `warm-grain`: lifestyle, branding, editorial
- `play-mode`: energetic social media
- `swiss-grid`: corporate, technical, data
- `kinetic-type`: dramatic typography and title cards
- `decision-tree`: explainers and tutorials
- `product-promo`: product showcases
- `nyt-graph`: data stories
- `vignelli`: portrait announcements

### Blocks

- `data-chart`: animated bar and line chart
- `flowchart`: animated decision tree and diagram
- `flowchart-vertical`: portrait decision tree
- `logo-outro`: cinematic logo reveal
- `app-showcase`: floating smartphone product showcase
- `ui-3d-reveal`: perspective 3D UI reveal
- `vfx-iphone-device`: iPhone and MacBook 3D device block
- `x-post`: animated X/Twitter post card
- `reddit-post`: animated Reddit post card
- `yt-lower-third`: YouTube subscribe lower third
- `macos-notification`: macOS-style notification banner

### Transition and VFX blocks

- `whip-pan`
- `ridged-burn`
- `domain-warp-dissolve`
- `gravitational-lens`
- `glitch`
- `cinematic-zoom`
- `thermal-distortion`
- `sdf-iris`
- `light-leak`
- `chromatic-radial-split`
- `swirl-vortex`
- `ripple-waves`

Use shader transitions sparingly. One or two hero effects per video feel premium. Ten effects feel like a crypto casino.

### Components

- `grain-overlay`: analog film grain
- `shimmer-sweep`: light sweep for premium text reveals
- `texture-mask-text`: texture masks through letterforms
- `grid-pixelate-wipe`: pixelated grid transition

## Visual style library

HyperFrames has named visual styles that are useful for prompting.

### Swiss Pulse

Best for:

- SaaS
- technical explainers
- metrics
- clean data stories
- devtools

Feel:

- structured
- precise
- grid-based
- editorial

### Velvet Standard

Best for:

- premium products
- enterprise
- keynotes
- high-trust brand videos

Feel:

- refined
- slow
- confident
- elegant

### Deconstructed

Best for:

- security
- raw tech
- crypto/onchain
- glitchy narratives

Feel:

- punk
- fragmented
- high-energy
- rough-edged

### Maximalist Type

Best for:

- launch hype
- title cards
- hooks
- kinetic typography

Feel:

- loud
- punchy
- bold
- typographic

### Data Drift

Best for:

- AI
- ML
- model architectures
- futuristic technical content
- benchmark stories

Feel:

- atmospheric
- data-rich
- neural
- abstract but structured

### Soft Signal

Best for:

- human stories
- creator videos
- warm explainers
- personal narratives

Feel:

- soft
- approachable
- organic

### Folk Frequency

Best for:

- colorful consumer videos
- playful education
- festive social content

Feel:

- patterned
- bright
- friendly

### Shadow Cut

Best for:

- dark cinematic reveals
- dramatic intros
- high-contrast explainers
- AI mystery or security themes

Feel:

- black-stage
- cinematic
- sharp
- dramatic

## Motion design principles

HyperFrames outputs are best when treated as video frames, not web pages.

Important rules:

- Use large text. Web-sized type is too small for video.
- Fill the frame. Empty centered layouts feel like slides.
- Use at least 2 focal points per scene.
- Use 3 visual layers: background, midground, foreground.
- Add atmospheric detail: glows, grids, grain, ghost type, labels, ticks, dividers.
- Give every decorative element subtle motion.
- Vary easing, duration, direction, and stagger.
- Do not use the same slide-up fade-in on everything.
- Use hard cuts for disruption.
- Use velocity-matched transitions for continuous motion.
- Use shader transitions only for major moments.

A strong scene usually has:

- background texture or glow
- main message
- supporting visual or chart
- accent lines or labels
- ambient motion
- clear entrance choreography
- clear exit or transition

## GSAP rules for deterministic rendering

HyperFrames relies on deterministic seeking. Animation must be built so any frame can be rendered independently.

Important rules:

- Create a paused GSAP timeline synchronously.
- Register it on `window.__timelines` using the composition ID.
- Do not call `tl.play()` for render-critical motion.
- Avoid wall-clock animation like `Date.now()` or `performance.now()`.
- Avoid `requestAnimationFrame` as the source of truth for render-critical motion.
- Prefer `tl.fromTo()` over brittle `tl.from()` for scene-bound elements.
- Do not stack multiple transform tweens on the same element unless carefully coordinated.
- Put ambient pulses and loops on the seekable timeline, not standalone `gsap.to()` calls.
- Keep loops finite.

Pattern:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3/dist/gsap.min.js"></script>
<script>
  window.__timelines = window.__timelines || {};
  const tl = gsap.timeline({ paused: true });

  tl.fromTo(".title", { y: 48, opacity: 0 }, { y: 0, opacity: 1, duration: 0.6, ease: "power3.out" }, 0.2);

  window.__timelines["main"] = tl;
</script>
```

## HTML-in-Canvas and advanced VFX

One of the most interesting HyperFrames directions is HTML-in-Canvas.

The idea: capture live HTML content into a canvas, then use that canvas as a texture for WebGL, Three.js, or shader effects.

This enables:

- UI shattering into glass
- website content mapped onto a 3D phone
- dashboards bending through a portal
- text becoming a shader texture
- live HTML inside a 3D MacBook or iPhone model
- liquid glass distortion over real DOM content

Useful blocks:

- `vfx-iphone-device`
- `vfx-liquid-glass`
- `vfx-shatter`
- `vfx-portal`
- `vfx-magnetic`
- `vfx-liquid-background`
- `vfx-text-cursor`

This is one of the most cutting-edge uses because it treats interfaces as physical material, not flat screenshots.

## Three.js and WebGPU patterns

HyperFrames can use Three.js and WebGPU, but the key rule is deterministic seeking.

For Three.js:

- create scene, camera, renderer, and materials up front
- render from HyperFrames time
- listen for `hf-seek`
- avoid `requestAnimationFrame` as the source of truth
- pin renderer size and pixel ratio

For WebGPU:

- initialize GPU asynchronously if needed
- register GSAP timelines synchronously before awaits
- render from `hf-seek` time
- call `device.queue.onSubmittedWorkDone()` after submitting GPU work for reliable frame capture
- avoid `Math.random()` unless using a seeded PRNG

## Lottie patterns

HyperFrames can seek Lottie and dotLottie animations deterministically.

Important rules:

- load assets from local files when possible
- set `autoplay: false`
- use `loop: false` unless a loop is explicitly needed
- register animations on `window.__hfLottie`
- keep container dimensions stable

Good uses:

- logo reveals
- icon animations
- decorative accents
- After Effects exports that are known to render correctly in Lottie

Avoid:

- remote Lottie URLs at render time
- calling `play()` for render-critical motion
- assuming every After Effects effect survives Lottie export

## Audio-reactive motion

HyperFrames can use pre-extracted audio frequency data to drive animation.

Good mappings:

- bass to subtle scale pulse
- treble to glow or shimmer
- amplitude to opacity or breathing
- mids to shape morphing

Keep it subtle:

- text scale: 3 to 6 percent
- glow: soft and readable
- backgrounds can move more than text

Avoid:

- rainbow equalizers
- waveform bars everywhere
- heavy strobing
- unreadable pulsing text

Audio-reactive polish makes motion feel edited to the track rather than simply animated.

## 4K rendering

HyperFrames supports 4K rendering with:

```bash
npx hyperframes render --resolution 4k --output output-4k.mp4
```

It also supports portrait 4K:

```bash
npx hyperframes render --resolution portrait-4k --output output-portrait-4k.mp4
```

4K supersampling helps:

- text
- SVG
- CSS shapes
- browser-rendered gradients
- vector graphics

It does not magically improve:

- low-resolution images
- 1080p video sources
- canvas content authored at 1080p intrinsic dimensions

For canvas-heavy 4K work, author the canvas at the target pixel resolution.

## HDR rendering

HyperFrames can render HDR10 MP4 when source media contains HDR metadata.

It can detect HDR video or HDR still images, then output H.265 10-bit BT.2020 MP4.

Useful for:

- premium launch films
- drone or cinematic HDR footage
- product trailers with HDR media
- SDR DOM overlays on HDR footage

HDR output requires MP4. MOV and WebM fall back to SDR.

## Claude Design workflow

Claude Design can be used to create a first draft, then a coding agent can refine it.

Best division of labor:

- Claude Design: visual concept, first draft, composition layout
- Coding agent: correctness, GSAP timing, validation, rendering
- HyperFrames Studio: preview and timeline adjustment
- CLI: lint, validate, render

Claude Design is good for visual direction, but final polish should happen in a coding agent with the HyperFrames skills loaded.

## Strong prompt template

```text
Create a [duration] [format] video for [audience].
Source material: [URL, transcript, CSV, screenshots, article, repo, post].
Goal: [what viewer should understand or do].
Visual style: [named style].
Structure:
1. Hook
2. Proof
3. Explanation
4. Payoff or CTA
Use [specific blocks/transitions].
Avoid generic stock-video feel.
Render draft first, then provide still-frame checkpoints for review.
```

## Tonbi-specific content formats

For Onchain AI Garage and AI Garage Weekly, the best recurring HyperFrames formats are:

### 1. This website in 30 seconds

Use website capture to turn an AI product landing page into a short product explainer.

### 2. One chart explains X

Use data-chart or NYT-style graphing to explain model benchmarks, inference costs, GPU memory, token economics, or market shifts.

### 3. This X post changed the narrative

Start from an X post card, zoom into the key phrase, then branch into implications.

### 4. Architecture breakdown

Turn repos, papers, protocols, or AI systems into flowcharts and motion diagrams.

### 5. Launch trailer from a GitHub repo

Use README, screenshots, architecture, and install commands to make a product-style launch video.

### 6. Paper to visual abstract

Turn an arXiv paper into a 45-second visual explanation with mechanism diagram, results, and caveats.

### 7. Talking-head enhancement

Use transparent cutouts, text behind subject, kinetic captions, and charts inserted at key timestamps.

### 8. AI agent builds the video

Make the workflow itself the story:

1. prompt enters
2. site or repo gets captured
3. colors and assets extracted
4. storyboard appears
5. timeline assembles
6. render completes
7. final clip plays

This is very strong for demo videos because the process is the content.

## Practical limitations

HyperFrames is powerful, but it is not magic.

Watch out for:

- vague prompts producing generic videos
- SPAs or auth-gated sites capturing poorly
- advanced VFX requiring real HTML/CSS/JS skill
- Three.js/WebGPU needing deterministic seek logic
- too many filters, blurs, or giant images slowing preview
- transparent matting not being perfect around hair and hands
- low-resolution screen recordings staying low-resolution
- overusing shader transitions

Best results come from structured source material and iterative review.

## Best enhancement stack for existing videos

For existing creator or technical videos, the strongest HyperFrames stack is:

1. base footage or talking-head clip
2. transcript and word-level captions
3. transparent subject cutout if needed
4. kinetic captions
5. motion graphics layer with charts or diagrams
6. social-native cards when relevant
7. one or two shader transitions
8. subtle audio-reactive polish
9. 4K portrait or landscape render

This turns basic screen recordings or talking-head clips into produced explainers.

## Shrimp verdict

HyperFrames is best used as **deterministic motion design for structured technical content**.

It is not trying to be Runway, Pika, CapCut, or Descript. Its edge is different: it lets agents turn websites, repos, charts, transcripts, papers, and screenshots into real motion graphics using inspectable code.

For AI and onchain content, the highest-value uses are:

1. repo and paper explainers
2. website-to-product videos
3. animated data stories
4. talking-head enhancements
5. social-native short-form videos

The winning pattern is: **real source material in, structured motion graphics out.**
