# TMT — Threat Modeling Tool

## Overview

TMT is an AI-assisted threat modeling tool that automates the creation of structured, org-styled threat models from development tickets. It combines ticketing platform integration, optional codebase exploration, Mermaid diagram generation, and an interactive XY-Flow editor — reducing the manual effort of building and posting threat models while keeping the analyst in control of final output.

---

## The Problem It Solves

Threat modeling new development work is time-consuming when done manually. Reading tickets, gathering context, structuring a model to org standards, drawing it, formatting it, and posting it back to the ticket all add up. TMT handles the pipeline from ticket to posted model, with human review and optional manual refinement at every meaningful decision point.

---

## How It Works

### 1. Ticket Ingestion
TMT reads the development ticket via the ticketing platform API, pulling relevant details about the new feature or change being modeled.

### 2. Context Gathering (Optional)
If the ticket details are insufficient, TMT reads the locally cloned repo associated with the ticket to gather surrounding code context before generating the model.

### 3. Threat Model Generation
Using org-specific styling and context, the AI generates a threat model and produces it as Mermaid diagram code.

### 4. Render & Review
The Mermaid diagram is saved locally and rendered to an image, which is automatically opened in the user's default photo viewer — no manual file hunting required. The analyst reviews the model as rendered.

### 5. Decision Point
After review, the AI presents three options:

- **Revise** — provide additional details or adjustments and regenerate
- **Post** — post the threat model directly to the development ticket
- **Manual edit** — hand off to the XY-Flow editor for visual refinement

### 6. XY-Flow Manual Editor (Optional)
When Mermaid's formatting and positioning constraints aren't enough — typically when adding control or threat labels adjacent to, overlapping, or alongside entities and flow arrows — the AI spins up a local Node server and opens the XY-Flow editor in the browser. This separates controls and threat links into a more flexible canvas. The analyst makes adjustments visually, then clicks **Save** in the browser when done.

### 7. Post to Ticket
The analyst notifies the AI when manual editing is complete. TMT detects the saved output and uses the final threat model to post back to the development ticket.

---

## Key Features

- **Ticketing platform integration** — reads dev tickets and posts completed models directly
- **Repo context** — optional codebase read for richer model generation
- **Org-styled output** — threat models generated to organizational standards
- **Mermaid generation + auto-render** — diagram opened automatically in default photo viewer
- **Interactive decision loop** — revise, post, or hand off at analyst discretion
- **XY-Flow editor** — on-demand Node server for visual refinement when Mermaid hits its limits
- **Browser save → auto-detect** — analyst saves in browser, AI picks up and posts

---

## Requirements

- AI platform session (OpenCode Desktop or TUI)
- Ticketing platform API token
- Locally cloned repo(s) for context gathering
- Node.js (for XY-Flow editor, spun up on demand)
- Default photo viewer (any — used for Mermaid render preview)

---

## Folder Structure

```
TMT/
├── archive/                  # Retired scripts and old versions
├── config/                   # Configuration files and .env
├── node_modules/             # Node dependencies
├── src/
│   ├── ai/                   # AI prompt logic and orchestration
│   ├── api/                  # Ticketing platform API integration
│   ├── config/               # Runtime config handling
│   ├── mermaid/              # Mermaid generation and render pipeline
│   ├── models/               # Threat model data structures
│   └── utils/                # Shared utilities
├── threat-models/            # Saved threat model outputs
├── tmp/                      # Temporary files during generation
└── xyfloweditor/             # XY-Flow manual editor
    ├── build/                # Production build output
    ├── node_modules/         # Editor-specific dependencies
    ├── public/               # Static assets
    └── src/                  # Editor source code
```
