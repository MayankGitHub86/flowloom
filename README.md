# Flowloom

**Open-source observable runtime for LangGraph agents.**

Flowloom gives you time-travel debugging, human-in-the-loop controls, and real-time execution streaming — without intrusive code decorators.

## What this is

A static single-file HTML landing page with a fully interactive in-browser demo. There is **no build step, no framework, no backend** — just `index.html`.

## Run locally

```bash
# Python (built-in — works everywhere)
python -m http.server 5500

# Then open:
# http://localhost:5500
```

## Interactive features

- **Node Visualizer** — click any node label to edit it inline
- **Play / Step debugger** — auto-play or step through checkpoints one at a time
- **Live IDE** — edit `agent.py`, `graph.ts`, or `config.yaml` directly in the browser; edits sync to the graph
- **Konami code** — try it on the visualizer canvas ↑↑↓↓←→←→BA

## Files

| File | Purpose |
|------|---------|
| `index.html` | Production entry point (served directly) |
| `code.html` | Master source (kept as a second copy; always synced to `index.html`) |
| `DESIGN.md` | Design system tokens and layout spec |
| `DECISIONS.md` | Architecture decisions template |

## Stack

- HTML5 + Tailwind CSS (CDN) + Vanilla JS (ES6+)
- Google Fonts: Inter + Material Symbols
- No npm, no bundler, no dependencies to install
