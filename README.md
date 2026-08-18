# Flowloom

> Open-source visual runtime and observability platform for LangGraph agents.

Flowloom provides interactive DAG visualization, real-time Server-Sent Events (SSE) streaming, durable PostgreSQL checkpointing, and in-browser AST synchronization without intrusive decorators.

## ⚡ Architecture
- **Single-File Distribution**: Built entirely with static HTML5, Tailwind CSS, and vanilla ES6+ JavaScript.
- **Zero Build Step**: No npm build, bundling, or node modules required to run.

## 🚀 Running Locally

To run locally with Python's built-in static server:

```bash
# Start local HTTP server on port 5500
python -m http.server 5500 --bind 127.0.0.1
```

Then open your browser and navigate to:
**[http://127.0.0.1:5500](http://127.0.0.1:5500)** (or `http://localhost:5500`)

## 🛠️ Features
- **Interactive Visualizer Canvas (`#demo`)**: Real-time step-by-step DAG execution and breakpoint stepper.
- **In-Browser Code Suite (`#code`)**: Live Python and TypeScript LangGraph editor with dynamic line counting and AST state synchronization.
- **Durable Checkpointing**: Time-travel debugging and human-in-the-loop (HITL) approval gates.
