<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/card.png"><img src="assets/card.gif" alt="Handoff screens for a cloud agent. Shows a developer what a remote agent is doing, and holds risky steps until a person approves them. Animation: a progress rail pauses at a yellow Approve?, then runs and ends with a blue check." width="100%"></picture></p>

# agent-handoff-canvas

[![CI](https://github.com/jkelleman/agent-handoff-canvas/actions/workflows/ci.yml/badge.svg)](https://github.com/jkelleman/agent-handoff-canvas/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-2347e8.svg)](LICENSE)
[![React 19](https://img.shields.io/badge/React-19-ffe066.svg?logo=react&logoColor=white)](https://react.dev)
[![TypeScript 5](https://img.shields.io/badge/TypeScript-5-2347e8.svg?logo=typescript&logoColor=white)](tsconfig.json)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4-ffe066.svg?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)

React 19 + TypeScript components for **human-in-the-loop agent interfaces**: the
moment a developer hands a long-running task from a local terminal to a cloud
agent, and needs to see, approve, and audit what happens next.

## Components

| Export | What it does |
| --- | --- |
| `<AgentStateIndicator>` | Lifecycle rail across six autonomy states: `planned`, `awaiting_approval`, `running_remote`, `healing`, `verified`, `failed`. Spins while remote work is active. |
| `<GuardrailGateCard>` | Pre-flight review card that holds a destructive action (e.g. `OVERWRITE`) until a person approves or rejects it. |
| `<RecoveryTelemetryBanner>` | Surfaces a self-healing event with an expandable in-memory AST diff drawer. |
| `<AgentTaskCenter>` | The full canvas composed from the pieces above: decoupled-CLI indicator, elapsed timer, compute budget meter, live log, and sync hint. |
| `useAgentRun()` | Small client-side state machine with `approve`, `reject`, `reset`, and an elapsed timer that only ticks while the job runs. Optional `simulate` mode for demos. |

## Usage

```bash
npm install github:jkelleman/agent-handoff-canvas react lucide-react
```

```tsx
"use client";
import { AgentTaskCenter } from "agent-handoff-canvas";

export default function Demo() {
  return <AgentTaskCenter taskName="orders_daily backfill" simulate />;
}
```

Compose your own canvas from the primitives:

```tsx
import { AgentStateIndicator, GuardrailGateCard, useAgentRun } from "agent-handoff-canvas";

function DeployGate() {
  const run = useAgentRun({ requiresApproval: true });
  return (
    <>
      <AgentStateIndicator state={run.state} />
      {run.state === "awaiting_approval" && (
        <GuardrailGateCard detail="Drop partition event_date=2026-10-31" onApprove={run.approve} onReject={run.reject} />
      )}
    </>
  );
}
```

### Styling

Components use [Tailwind CSS](https://tailwindcss.com) utility classes with a
dark slate palette. Add the package to Tailwind's content sources so the classes
are generated, e.g. in Tailwind v4:

```css
@import "tailwindcss";
@source "../node_modules/agent-handoff-canvas/dist";
```

## Design principles

- **State is never opaque.** Users can always see which phase the agent is in and whether the terminal is still attached.
- **Destructive actions need a person.** The guardrail gate is a component, not an afterthought.
- **Recovery is inspectable.** Self-healing shows the exact patch it applied, not just "fixed".
- **Cost is visible.** Capacity Unit consumption is surfaced alongside progress.

## Development

```bash
npm install
npm run typecheck
npm run build      # emits ESM + type declarations to dist/
```

## License

MIT © 2026 Jen Kelleman
