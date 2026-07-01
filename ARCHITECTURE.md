# TMT — Architecture

## Overview

TMT is structured as an AI-orchestrated pipeline with two distinct execution paths: an automated path from ticket ingestion through Mermaid generation and posting, and an optional manual path through the XY-Flow editor for visual refinement. The analyst controls which path is taken at a defined decision point after initial model review.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        AI Platform (Orchestrator)               │
│               OpenCode Desktop or TUI on analyst workstation    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │  Ticket Ingestion│
                    │  (API)          │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Context Gather  │◄── Optional: local repo read
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Threat Model    │
                    │ Generation      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Mermaid Render  │
                    │ + Photo Viewer  │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ Decision Point  │
                    └──┬─────┬─────┬──┘
                       │     │     │
                    Revise  Post  Manual
                       │     │     │
                       │     │  ┌──▼──────────────┐
                       │     │  │ XY-Flow Editor  │
                       │     │  │ (Node server,   │
                       │     │  │  on demand)     │
                       │     │  └──┬──────────────┘
                       │     │     │ Browser Save
                       │     │     │ AI detects
                       └─────┴─────▼
                    ┌────────────────────┐
                    │  Post to Ticket    │
                    │  (API)             │
                    └────────────────────┘
```

---

## Component Breakdown

### AI Orchestrator
The AI platform session manages the full pipeline — reading the ticket, deciding when more context is needed, generating the threat model, interpreting the analyst's decision, spinning up the XY-Flow editor if needed, and detecting the saved output before posting.

---

### Ticket Ingestion (`src/api/`)
Connects to the ticketing platform API to read the development ticket. Pulls relevant feature/change details that inform the threat model scope and structure.

---

### Context Gathering (`src/ai/`)
Optional step triggered when ticket details alone are insufficient. The AI reads the locally cloned repo associated with the ticket to gather surrounding code context — data flows, entry points, dependencies — before generation begins.

---

### Threat Model Generation (`src/ai/`, `src/models/`)
The AI generates a structured threat model using org-specific styling context. Output is a complete threat model defined in Mermaid diagram syntax, shaped to organizational standards.

---

### Mermaid Render Pipeline (`src/mermaid/`)
The generated Mermaid code is:
1. Saved to a local file (`threat-models/` or `tmp/` depending on stage)
2. Rendered to an image
3. Opened automatically in the user's default photo viewer

The auto-open step keeps the analyst from needing to locate and open the file manually — the model appears immediately for review.

---

### Decision Point
After the analyst reviews the rendered model, the AI presents three options:

| Option | Behavior |
|--------|----------|
| **Revise** | Analyst provides corrections or additional detail; AI regenerates |
| **Post** | AI posts the current threat model to the dev ticket via API |
| **Manual edit** | AI spins up XY-Flow editor for visual refinement |

---

### XY-Flow Editor (`xyfloweditor/`)
A Node.js server spun up on demand when Mermaid's formatting and positioning constraints are insufficient. Common use case: adding control or threat labels adjacent to, overlapping, or alongside entities and flow arrows — positioning that Mermaid cannot express cleanly.

**Flow:**
1. AI starts the Node server
2. XY-Flow editor opens in the browser with the current threat model loaded
3. Analyst makes visual adjustments on the canvas
4. Analyst clicks **Save** in the browser when done
5. AI detects the saved output
6. Saved model is used for ticket posting

The editor has its own build pipeline and dependencies (`xyfloweditor/build/`, `xyfloweditor/node_modules/`) separate from the main TMT dependencies.

---

### Ticket Posting (`src/api/`)
Posts the final threat model — either the AI-generated Mermaid output or the manually refined XY-Flow export — back to the development ticket via the ticketing platform API.

---

## Folder Structure

```
TMT/
├── archive/                  # Retired scripts and old versions
├── config/                   # Configuration files and .env
├── node_modules/             # Node dependencies (main)
├── src/
│   ├── ai/                   # AI prompt logic, orchestration, context gathering
│   ├── api/                  # Ticketing platform API (read ticket, post model)
│   ├── config/               # Runtime config handling
│   ├── mermaid/              # Mermaid generation, file save, render, auto-open
│   ├── models/               # Threat model data structures
│   └── utils/                # Shared utilities
├── threat-models/            # Saved threat model outputs
├── tmp/                      # Temporary files during generation/render
└── xyfloweditor/             # XY-Flow manual editor (separate build)
    ├── build/                # Production build output
    ├── node_modules/         # Editor-specific Node dependencies
    ├── public/               # Static assets
    └── src/                  # Editor source code
```

---

## Key Design Decisions

**Optional context gathering** — Ticket details alone are often sufficient. Repo reads are on-demand rather than default to avoid unnecessary overhead on straightforward tickets.

**Mermaid as primary output** — Mermaid keeps threat model generation fast and text-based, making it easy for the AI to produce and revise. The XY-Flow editor exists specifically for the cases where Mermaid's layout constraints become the limiting factor.

**XY-Flow on demand** — The Node server is spun up only when needed rather than running persistently. This keeps the tool lightweight for the common case where Mermaid output is sufficient.

**Auto-open in default photo viewer** — Removes friction from the review step. The analyst sees the model immediately without navigating the filesystem.

**Browser save → AI detect handoff** — Keeps the manual editing step clean. The analyst works in the browser at their own pace; the AI waits and picks up the output when signaled, rather than requiring a file path or manual copy step.

**Analyst decision loop** — Every meaningful transition (revise, post, manual edit) is analyst-confirmed. The AI does not auto-proceed past the review step.

---

## Data Flow Summary

```
Dev ticket (API read)
    → [Optional] Repo context (local clone read)
    → Threat model generation (org-styled)
    → Mermaid code → local file save → render → default photo viewer
    → Analyst review
    → Decision: Revise | Post | Manual Edit
         Revise → regenerate loop
         Post → ticketing API
         Manual Edit → XY-Flow editor (Node server, browser)
                     → analyst edits → browser Save
                     → AI detects → ticketing API
```
