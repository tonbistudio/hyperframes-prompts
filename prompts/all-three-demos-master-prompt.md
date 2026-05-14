# Master Prompt: Three HyperFrames Demos

```text
Create three separate HyperFrames demo videos for an Onchain AI Garage / AI Garage Weekly episode about agent-native motion design.

Overall framing:
HyperFrames is strongest when it turns structured source material into deterministic motion graphics. These three demos should prove that across three different inputs:

1. A newsletter landing page becomes a signup promo.
2. A GitHub repo becomes an architecture explainer.
3. An AI-designed product becomes a cinematic product trailer.

Shared audience:
AI builders, technical founders, creators, designers, and viewers of Onchain AI Garage / AI Garage Weekly.

Shared quality bar:
Each video must be source-grounded, deterministic, readable, and visually specific to its source. Do not create generic AI stock footage. Use captured site/repo material or deterministic HTML recreations. Preserve each source's real visual identity.

Shared deliverables for each demo:
- DESIGN.md
- SCRIPT.md
- STORYBOARD.md
- HyperFrames composition
- Studio preview URL
- 5 still-frame checkpoints
- final MP4 after approval

Shared technical rules:
- Use seekable GSAP timelines.
- Avoid fragile live iframes for render-critical UI.
- Inspect source material before writing final scenes.
- Do not invent product features, repo commands, metrics, or claims.
- Keep text large enough for 1080p playback.
- Use one or two hero effects per video, not a pile of random VFX.

Demo 1: AI Garage Weekly newsletter promo

Source:
https://www.onchainaigarage.com

Length:
25 seconds, 16:9.

Goal:
Drive newsletter signups by showing AI Garage Weekly as a fast, fun, useful Friday dispatch for AI tinkerers.

Visual identity:
Playful comic-zine garage-lab energy. Bright cyan hero, cream paper sections, red AI GARAGE WEEKLY headline, thick black outlines, offset shadows, doodle robots, stars, coins, squiggles, printed newsletter cards.

Core message:
A newsletter for AI tinkerers. Latest AI news, research finds, ML experiments, and project ideas. Free every Friday. 5 minute read. From the creator of Onchain AI Garage. 10K+ subscribers and 300K+ views.

Structure:
0-4s: cyan hero, doodles pop in, A NEWSLETTER FOR AI TINKERERS stamps in, AI GARAGE WEEKLY slams in.
4-8s: proof badges: creator, 10K+ subscribers, 300K+ views.
8-14s: paper cards for AI news, research finds, ML experiments, project ideas.
14-19s: recent issue cards fan into frame like printed zines.
19-23s: signup form interaction, type email, click SUBSCRIBE, doodle burst.
23-25s: CTA: AI GARAGE WEEKLY, Free every Friday, onchainaigarage.com.

Demo 2: LLM Wiki repo explainer

Source:
Use the LLM Wiki repo or implementation source provided in this project. If the featured repo is llm-wiki-compiler, use https://github.com/atomicmemory/llm-wiki-compiler. Also use Andrej Karpathy's LLM Wiki pattern as conceptual background: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

Length:
35 seconds, 16:9.

Goal:
Explain why an LLM Wiki is useful and show the implementation as a practical repo people can understand quickly.

Visual identity:
Swiss Pulse with Data Drift accents. Clean technical diagrams, markdown pages, file trees, terminal commands, wikilink graph nodes, and flowcharts.

Core idea:
Traditional RAG rediscovers knowledge at query time. An LLM Wiki compiles knowledge into a persistent, interlinked markdown knowledge base that gets better over time.

Suggested hook:
"RAG forgets. Wikis compound."

Structure:
0-4s: scattered source cards and repeated query reset. Text: RAG forgets. Cut to organized wiki graph. Text: Wikis compound.
4-10s: before/after diagram: one-off RAG answer versus persistent interlinked wiki.
10-17s: file tree: SCHEMA.md, index.md, log.md, raw/, entities/, concepts/, comparisons/, queries/.
17-24s: ingest flow: source to raw capture to entity/concept pages to cross-links to index/log update.
24-30s: query payoff: answer synthesized from cited wiki pages.
30-35s: GitHub repo CTA: clone the repo, try the pattern.

Demo 3: Zasshi King Claude Design to HyperFrames promo

Source:
https://www.zasshiking.com

Length:
30 seconds, 16:9.

Goal:
Show that AI design tools can create distinctive product systems, and HyperFrames can turn those systems into cinematic motion.

Core thesis:
"Claude Design made the product. HyperFrames makes it move."

Visual identity:
Match Zasshi King exactly. Red halftone hero, manga yellow display type, thick black outlines, cream paper background, manga covers, diagonal Japanese ticker tape, market cards, rank numbers, sold median prices, movement badges, sparklines, search interaction, shonen magazine energy.

Style:
"Weekly Shonen Jump meets Bloomberg Terminal."

Structure:
0-4s: manga splash intro, caption Designed with Claude Design.
4-8s: show website as product system, caption From prompt to product system.
8-13s: search interaction, type dragon ball vegeta, click GO.
13-19s: market movers proof, cards cascade, prices count up, sparklines draw.
19-23s: HTML-in-Canvas shatter transition. Click a market card, interface fractures into glass panels. Use vfx-shatter.
23-27s: 3D phone reveal. Shards reassemble onto a phone showing mobile Zasshi King. Use vfx-iphone-device.
27-30s: final lockup: ZASSHI KING, Sold comps daily, Mobile App Coming Soon, zasshiking.com.

Episode-level note:
These demos should feel like one coherent showcase, but not one visual template. Each source should keep its own identity:
- AI Garage Weekly: playful comic newsletter
- LLM Wiki: clean technical repo explainer
- Zasshi King: manga market product trailer

Final output order:
1. Build the newsletter promo first because it is the simplest website-to-video demo.
2. Build the LLM Wiki repo explainer second because it proves repo-to-video utility.
3. Build Zasshi King third because it is the strongest finale with Claude Design, UI shatter, and mobile app teaser.
```
