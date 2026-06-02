---
name: explain-paper-architecture
description: Read a research-paper codebase and produce interlinked Chinese HTML architecture docs with a left-side outline, Mermaid diagrams, and per-module tensor shapes. Use when the user wants to understand or document a paper's model/training architecture, asks to "畫出架構", "寫成 HTML 架構文件", explain a model's norm/linear/attention/QKV, or turn a repo into navigable architecture notes.
---

# Explain Paper Architecture

Turn a research codebase into a set of **self-contained, interlinked Chinese HTML docs** that a researcher can read to understand the architecture down to tensor shapes. Output goes to `docs/architecture/` by default.

## Quick start

1. Find the paper context (`README*`, `*.md`, `arxiv`/project links) and the entry points.
2. Map the repo; **separate project-authored code from vendored libraries** (e.g. a bundled `diffusers/`, `eva_clip/`, `flux/`, third-party submodules). Only explain the authored code; name the excluded dirs in the doc header.
3. Read the core: model definition → forward pass → training step. Record input/output **tensor shapes** as you go.
4. Plan the doc set (one file per coherent layer), then draft each from [assets/template.html](assets/template.html).
5. Write `index.html` linking all docs; cross-link docs to each other.
6. Report the absolute paths and remind the user the HTML needs network on first open (Tailwind/Mermaid via CDN).

## Three fixed principles (non-negotiable)

- **Big module = single box, then expand.** Top-level diagram compresses each large module (e.g. a repeated block ×N) into one node. Give that module its own section lower down that drills into its internals. Use anchor links so a box points to its detail section.
- **Per-module tensor shapes.** Every module/op states its input→output shape. Pick one concrete batch/resolution (state it once up front, e.g. "512×512 → 1024 image tokens") and carry those numbers through every diagram.
- **Multiple files + `index.html`, all interlinked.** Split by coherent layer (e.g. `backbone` / `conditioning-or-extensions` / `training`). Each doc links back to the others and to `index.html`; never one giant page.

## Workflow checklist

- [ ] Located paper/README and entry points; listed vendored dirs to exclude
- [ ] Read model def, forward, and training step; noted shapes
- [ ] Decided the doc split (typically 3 + index)
- [ ] Each doc built from the template: left TOC (main + indented sub-items), color legend, big-box-then-expand, shapes everywhere
- [ ] Diagrams use Mermaid for graph-shaped relations (data flow, call graph) and the stacked `.op` color-blocks for sequential op + shape detail
- [ ] `index.html` written; all docs cross-linked
- [ ] Reported paths + CDN/network caveat; warned not to leave it only in `/tmp`

## Diagram conventions

- **Mermaid** (`theme:"neutral"`) for data flow / dependency / sequence graphs. Always define `classDef` colors matching the legend.
- **Stacked `.op` blocks** (hand-built divs with `↓` arrows) for "inside a module: op → op → op" with shape annotations — clearer than Mermaid for linear pipelines.
- **Color legend** maps a role to a class: Linear / Norm / Attention / MLP / Modulation / domain-module / misc. Keep colors consistent across every doc.

## Style & output rules

- Soft, light theme (warm off-white background, white cards, low-saturation accents). All scaffolding is in the template — copy it; don't reinvent the CSS.
- Traditional Chinese prose; keep code identifiers, class names, and shapes in `mono`.
- Cite source locations as `file.py:line` so the reader can jump to code.
- Be honest about gaps: if a flow is reconstructed/inferred rather than read verbatim (e.g. dual-fork functions, an inversion path), say so in a callout.
- Default output dir `docs/architecture/`. Do **not** leave deliverables only in a temp dir.

See [assets/template.html](assets/template.html) for the full scaffold (theme CSS, left-TOC layout, Mermaid setup, legend, example Mermaid + `.op`-stack + dims-table blocks) and an `index.html` skeleton.
