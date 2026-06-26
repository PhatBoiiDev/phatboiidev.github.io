# Portfolio Project

A personal developer portfolio website. Single-page, vanilla HTML/CSS/JS — no build tools, no frameworks, no dependencies beyond a local dev server.

## Stack & constraints

- **Vanilla HTML/CSS/JS only.** No React, no bundler, no npm packages in the actual site code. Keep it that way unless explicitly asked to change.
- Everything lives in `index.html` — styles, markup, and script are all inline in one file by design.
- `npm run dev` serves the site locally at `http://localhost:3000` via the `serve` package (only dev dependency).

## Design direction

- **Aesthetic**: minimalist, black background (`#000`–`#161616`), red (`#e8412f`) and yellow (`#e8b820`) as the only accent colors, used sparingly.
- **Inspiration**: reactbits.dev — effects are hand-ported to vanilla JS (no React), not copy-pasted as React components.
- Typography: Inter (300/400/500 weights) for body, JetBrains Mono for labels/stats/tags.
- Default to brighter, punchier accents over muted ones — the most recent direction was "brighten it up, make elements pop more" rather than subtle.

## Implemented effects (all in `index.html`, ported from ReactBits)

| Effect | Source inspiration | Where |
|---|---|---|
| BlurText | ReactBits BlurText | Hero `<h1>` — chars fade in from blur, staggered |
| SplitText | ReactBits SplitText | Section titles — words slide up on scroll |
| ShinyText | ReactBits ShinyText | `.shiny` class — animated gradient sweep on key phrases |
| DotGrid | ReactBits DotGrid | Fixed canvas background, mouse-reactive glow, **vertical scroll parallax** (dots drift at 25% of scroll speed, lerped for inertia) |
| SpotlightCard | ReactBits SpotlightCard | `.skill-cell` — cursor-tracking radial glow, intensity matched to the red "view projects" button (`rgba(232,65,47,0.55)` core, two-stop falloff) |

## Project list pattern

Each project row uses an inline CSS custom property for its hover preview image, NOT a separate cursor-following tooltip (that approach was tried and replaced):

```html
<!-- ← CHANGE THIS IMAGE (project N): replace the URL inside url("...") below -->
<a href="..." class="project-row fade-in" style="--preview-img: url('...')">
```

On hover, `.project-row::after` crossfades from transparent to a dimmed background image (`box-shadow: inset 0 0 0 9999px rgba(0,0,0,0.82)` controls the dimming — lower = more visible image).

## History / things already tried and rejected

- An iOS 26 "liquid glass" look (frosted blur cards, glass borders) was built, then fully replaced with the current flat minimalist direction. Don't reintroduce `backdrop-filter` glass panels unless asked.
- A cursor-following floating image preview (tooltip that tracks mouse position) was built, then replaced with the current inline background-fade-on-hover approach. Don't reintroduce floating tooltips unless asked.

## Working style

- Changes are typically small, targeted, and visual — adjust one CSS value, see the result, iterate.
- Prefer specific numeric values when asked for visual tweaks (exact opacity, hex codes, px) over vague adjectives.
- Inline comments marking customization points (e.g. `← CHANGE THIS IMAGE`) should be preserved and extended to any new hardcoded content (placeholder URLs, sample text, etc.) so they're easy to find later.

## Commands

```bash
npm install     # installs the dev server (one-time)
npm run dev     # serves the site at localhost:3000
```
