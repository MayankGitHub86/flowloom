# DECISIONS.md

## 1. Why this approach over the alternative I rejected?

I built Flowloom as a single-file static HTML page (Tailwind CDN, vanilla JS) instead of a React/component-framework build. The obvious alternative was a React + Framer Motion stack, which I considered given the product is an agent-orchestration tool that would naturally showcase a node-graph UI. I rejected it because a framework adds a build step, dependencies, and abstraction layers I'd have to explain in a follow-up call — and I wanted to be able to defend every decision without deferring to "the toolchain requires it." A single file I fully understand beats a framework I'd be reconstructing my own reasoning for under questioning.

I also chose to keep the interactive demo (execution trace, node graph) fully simulated rather than wiring a real LLM or RAG backend. A real backend would mean exposing an API key client-side or standing up a proxy server — neither of which was required by the brief, and both of which add real infrastructure risk for zero benefit on a home-page assessment. The demo communicates the product's value clearly without needing a live model call to do it.

## 2. One trade-off I made under the time limit

I kept the node-graph canvas using hardcoded, absolutely-positioned nodes rather than wiring up a full drag-and-drop library like React Flow or `@xyflow/react`. This was a deliberate scope call: a fully draggable, pannable canvas was not required, and building one properly would have consumed most of my remaining time for a feature that does not change what the page needs to demonstrate. The canvas does what matters — it shows a four-node directed graph, animates execution state through it, and lets users edit node labels inline.

The one area I'd harden before calling this production-ready is the "editable node text → live code sync" feature. Right now it syncs node names extracted from `add_node()` calls back to the visualizer, but the parsing is regex-based rather than a real AST walk, so edge cases (multiline calls, aliased imports) would break it. With a real week, I'd replace the regex parser with a proper AST traversal and also rebuild the canvas on `@xyflow/react` for genuine drag/pan/zoom. Those are the two places I made a time-conscious scope cut.

## 3. Where I used AI tools, and what I personally verified or changed afterward

I used AI tooling (Antigravity) throughout the build — for scaffolding the initial layout, iterating on the design system, and implementing specific features including the scroll-triggered edge animation, the execution trace playback engine, the contenteditable IDE, and the mobile responsive fixes.

**What I personally verified:** I manually tested the page at 390px and 1440px viewport widths in the browser myself rather than trusting automated reports. I clicked through every interactive element — Play, Pause, Step, all three IDE tabs, the copy button, the reset template button, the mobile hamburger menu, and the Konami code — multiple times to confirm reliability. I also checked the browser console for errors after each significant round of changes.

**What I changed or rejected:** I made the explicit call to remove the dark/light theme toggle once I found the light theme was incompletely specified — shipping a half-implemented second theme is worse than shipping one fully-finished one, so I cut it. I also stripped down the hover animations on the flow nodes that the AI added. They created competing motion moments, which ran against the design principle I set for this page: exactly one signature animation (the scroll-triggered edge draw-in) that earns its keep, rather than several smaller ones that collectively make the page feel restless. The final node hover state is a single border-color transition — fast, contained, non-distracting.

---

## Deployment Details

| Item | Link |
|------|------|
| **Live Site** | [https://flowloom-psi.vercel.app](https://flowloom-psi.vercel.app) |
| **GitHub Repo** | [https://github.com/MayankGitHub86/flowloom](https://github.com/MayankGitHub86/flowloom) |
| **Vercel Dashboard** | [https://vercel.com/mayanks-projects-a9062d58/flowloom](https://vercel.com/mayanks-projects-a9062d58/flowloom) |

## Tech Stack

| Layer | Choice |
|-------|--------|
| Structure | Single-file semantic HTML5 (`index.html`, ~68 KB) |
| Styling | Tailwind CSS v3 (CDN) + custom `<style>` block |
| Logic | Vanilla ES6+ JavaScript — no framework, no build step |
| Icons | Material Symbols Outlined (Google Fonts) |
| Typography | Inter (Google Fonts) |
| Hosting | Vercel (static deployment, connected to GitHub) |

## File Structure

```
flowloom/
├── index.html       ← Production entry point (served by Vercel)
├── code.html        ← Master source (always synced to index.html)
├── DESIGN.md        ← Design system tokens: colors, typography, spacing, elevation
├── README.md        ← Project overview and local run instructions
├── DECISIONS.md     ← This file — architecture decisions
├── screen.png       ← UI mockup asset
└── .gitignore       ← Ignores OS/editor junk files
```

## Interactive Features Shipped

1. **DAG Visualizer** — 4-node directed graph (User Input → Router Agent → web_search → LLM Synthesize) with scroll-triggered SVG edge draw-in animation
2. **Play / Step Debugger** — auto-play full 6-step trace or advance one checkpoint at a time
3. **Inline Node Editing** — click any node label or status text to edit it; edits persist across trace runs
4. **Live In-Browser IDE** — contenteditable code editor with 3 tabs (`agent.py`, `graph.ts`, `config.yaml`), dynamic line numbers, and regex-based AST sync back to the visualizer
5. **Copy / Share / Reset** — clipboard copy, URL fragment sharing, and template reset per tab
6. **Mobile Responsive** — hamburger menu at <768px, scaled canvas, `overflow-x-hidden` body
7. **Accessibility** — `prefers-reduced-motion` support, `focus-visible` outlines, ARIA labels
8. **Konami Code Easter Egg** — ↑↑↓↓←→←→BA triggers rainbow pulse on canvas nodes
