# Portfolio

Personal developer portfolio. Vanilla HTML/CSS/JS, minimalist black design with red/yellow accents, effects inspired by [reactbits.dev](https://reactbits.dev) hand-ported to plain JS.

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000

## Structure

```
index.html   ← everything: markup, styles, and script
img/         ← drop local project preview images here
CLAUDE.md    ← context file for Claude Code (design decisions, history, conventions)
```

## Customizing project previews

Search `index.html` for `← CHANGE THIS IMAGE` to find the 5 project preview hooks. Replace the URL inside `url('...')` with a local path (e.g. `./img/project1.png`) or a hosted image URL.
