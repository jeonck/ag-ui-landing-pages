# AG-UI 1.0 sales landing pages

Three landing pages in three formats, built from the @think.5x Threads post
(Dec 3, 2026) about AG-UI 1.0 — the Agent-User Interaction Protocol.

- `index.html` — hub linking to the three pages
- `intro.html` — 소개형: what AG-UI is, how the event stream works, 8 building blocks
- `comparison.html` — 비교형: MCP vs A2A vs AG-UI, before/after hand-rolled wiring, transports, frameworks
- `hands-on.html` — 체험형: 30-line quickstart + a simulated event-stream demo

Every page has a working EN/KO toggle (English default, Korean in Gowun
Batang). The toggle is wired with `addEventListener` — no inline `onclick`
handlers, which sandbox iframes block.

## Facts used

- AG-UI 1.0 spec frozen; one event stream between agent and screen
- App sends one `RunAgentInput`; agent streams 8 families of typed events
  (only the run lifecycle is required); HTTP + SSE or Protobuf bindings
- 8 building blocks: streaming chat, Generative UI, shared state
  (JSON Patch deltas), frontend tools, Human in the loop, Reasoning,
  Subagents, multimodal
- 11 frameworks with demos (LangChain, CrewAI, Google ADK, AWS Strands,
  Mastra, Claude Agent SDK), 22 including additional support
- MCP = tools, A2A = agent-to-agent, AG-UI = user screen
- 22,487 stars total, +883 in the week cited — as of the Dec 3, 2026 post
- `npx create-ag-ui-app@latest`; no-API-key path: Python FastAPI endpoint +
  TypeScript `HttpAgent` streams "Hello from AG-UI!" (Python 3.9+, Node.js 20+)
- Live demo: https://dojo.ag-ui.com · Repo: https://github.com/ag-ui-protocol/ag-ui

## Hosting

GitHub Pages, served from the `main` branch root:
https://jeonck.github.io/ag-ui-landing-pages/
