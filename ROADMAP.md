# TMT — Roadmap

## Current Status

TMT is operational. The core pipeline — ticket ingestion, optional repo context, threat model generation, Mermaid render, and ticket posting — is stable. The XY-Flow editor covers the manual refinement use case where Mermaid layout constraints are insufficient. The tool is not feature-incomplete; known friction is limited to diagram formatting constraints and tooling integration gaps.

---

## Known Friction

### Mermaid Layout Limitations
Mermaid is well-suited for fast, AI-generated diagram output but has meaningful constraints around label positioning, node placement, and the separation of control and threat annotations. These limitations are what the XY-Flow editor was built to address.

**Attempted alternatives:**
- Python/SVG-based editing was explored but required too much iterative refinement and failure recovery to be worth maintaining as a path. Removed from the pipeline.

**Current resolution:** XY-Flow editor handles cases where Mermaid output needs visual refinement. This is the stable solution for now.

### Draw.io Integration Gap
Draw.io is the established manual threat modeling tool in the org and supports Mermaid import natively — meaning analysts who prefer it can still use it by importing TMT's Mermaid output manually. However, there is no known automated path to push TMT output directly into the org's draw.io integration.

This is a known gap, not an oversight. It's documented here so it's not mistaken for missing functionality.

### XY-Flow Editor Familiarity
The XY-Flow editor solves the Mermaid layout problem but is a custom-built tool that analysts need to learn, whereas draw.io is already familiar to the team. For analysts who prefer draw.io, the manual import path remains available — it just isn't automated.

---

## Potential Future Improvements

These are not committed — they represent directions worth revisiting if the right opportunity arises.

### Draw.io Automated Import
If the org's draw.io integration ever exposes an API or import mechanism, automating the handoff from TMT's Mermaid output to draw.io would be a meaningful quality-of-life improvement and would align TMT output with the team's existing tooling preference.

### XY-Flow Editor Enhancements
The editor is functional but was built to meet a specific need. If usage grows or analyst feedback surfaces consistent pain points, targeted improvements to the editor UI or save/export flow could be worth pursuing.

---

## What's Not on the Roadmap

- **Replacing Mermaid as primary output format** — Mermaid keeps AI generation fast, text-based, and revisable. It remains the right choice for the automated path despite its layout constraints.
- **Reviving Python/SVG editing** — Explored and removed. The iteration cost outweighed the benefit. XY-Flow is the maintained solution.
- **Forcing draw.io as the primary editor** — No automated integration path currently exists, and the XY-Flow editor covers the refinement use case adequately in the meantime.
