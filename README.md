<h1 align="center">LiveBoard</h1>

<p align="center">
  <b>Draw on the canvas. Try a voice action. See the board change.</b><br/>
  <sub>VoiceBoard is a tldraw canvas copilot prototype with simulated push-to-talk and an agent chat sidebar.</sub>
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/UI-React-087ea4?style=flat-square&amp;logo=react&amp;logoColor=white"/>
  <img alt="TypeScript" src="https://img.shields.io/badge/code-TypeScript-3178c6?style=flat-square&amp;logo=typescript&amp;logoColor=white"/>
  <img alt="tldraw" src="https://img.shields.io/badge/canvas-tldraw-18181b?style=flat-square"/>
  <img alt="Vite" src="https://img.shields.io/badge/dev-Vite-646cff?style=flat-square&amp;logo=vite&amp;logoColor=white"/>
  <img alt="Cloudflare Workers" src="https://img.shields.io/badge/chat-Cloudflare%20Workers-f38020?style=flat-square&amp;logo=cloudflare&amp;logoColor=white"/>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" alt="Animated illustration of mock voice controls, ActionBridge, and the tldraw canvas" width="960"/><br/>
  <sub>Illustrated workflow · the push-to-talk session is simulated, and the mock action buttons edit the real canvas.</sub>
</p>

<p align="center">
  <a href="#the-pipeline-at-a-glance">Pipeline</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#checks">Checks</a>
</p>

---

## The problem

A canvas copilot needs to know what's on the board and turn a request into a concrete edit. LiveBoard builds on the tldraw Agent Starter Kit to prototype that workflow: it snapshots the canvas and selection, exposes structured editing actions, and lets you exercise those actions through a mock voice sidebar. The separate text chat uses a model-backed worker; **the push-to-talk UI does not stream microphone audio or turn speech into edits on this branch.**

## The pipeline at a glance

```mermaid
flowchart LR
    P["Hold to talk"] --> C["Snapshot the canvas"] --> V["Mock session<br/>state and transcript"]
    M["Mock action buttons"] --> B["ActionBridge"] --> E["tldraw canvas"]
    T["Text chat"] --> W["Cloudflare Worker<br/>model stream"] --> E
```

| Stage | What it does |
| --- | --- |
| **Voice UI** | The [React app](client/App.tsx) exposes push-to-talk, transcript, and mock action buttons. The [mock session](src/voice/VoiceSessionManager.ts) simulates state changes and replies. |
| **Context** | The [push-to-talk controller](src/voice/PushToTalkController.ts) requests a snapshot before starting the mock session. The [context provider](src/voice/CanvasContextProvider.ts) captures shapes, selection, viewport, and bounds. |
| **Actions** | The [tool schemas](src/voice/tools.ts) define structured actions; the [ActionBridge](src/voice/ActionBridge.ts) handles shape creation, updates, deletion, connections, layout, and a canvas critique stub. |
| **Text chat** | The [client agent](client/agent/TldrawAgent.ts) sends prompts to the [Worker route](worker/routes/stream.ts) and applies streamed actions to the board. |

## Demo

<p align="center">
  <img src="docs/assets/canvas-demo.png" alt="LiveBoard in Chrome showing two rectangles and a sticky note created by the mock action, with the transcript open" width="960"/><br/>
  <sub>Local Chrome capture after clicking <b>Mock: create 3 shapes</b>. The edits are real; the prompt and reply are simulated.</sub>
</p>

## Quick start

Use Node.js 22 (22.12 or later) and npm. From the repo root:

```bash
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in Chrome. In the **Transcript** panel, click **Open** → **Mock: create 3 shapes**. No API key or token proxy is needed for this demo.

For model-backed **text chat**, put the selected model provider's key in a local `.dev.vars` file and restart Vite: `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, or `OPENAI_API_KEY`. See the [model list](shared/models.ts) and [Worker service](worker/do/AgentService.ts) for the provider mapping.

The standalone Realtime [token proxy](server/proxy.ts) is separate from both the mock demo and text chat. Run `npm run dev:proxy` to start it on port 3001. Without `OPENAI_API_KEY` in the process environment, `POST /api/realtime-token` returns a mock token. The browser's mock session does not call this endpoint.

## Checks

```bash
npm test
```

The [test script](package.json) runs the deterministic [VoiceBoard harness](scripts/voiceboard-qa-harness.ts) and the voice unit tests. No model credentials are needed.

---

Built on the [tldraw Agent Starter Kit](https://github.com/tldraw/tldraw) · [Repository MIT license](LICENSE.md) · [tldraw SDK license](https://github.com/tldraw/tldraw/blob/main/LICENSE.md)
