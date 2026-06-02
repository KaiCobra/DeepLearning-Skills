# DeepLearning-Skills

Agent skills for understanding & documenting deep-learning research codebases, installable with the [Vercel `skills`](https://github.com/vercel-labs/skills) CLI.

## Install

```bash
npx skills@latest add KaiCobra/DeepLearning-Skills
```

The installer lets you pick which skill and which agent (Claude Code, etc.) to install to. Other commands: `npx skills list`, `npx skills update`, `npx skills remove`.

## Skills

### `explain-paper-architecture`
Read a research-paper codebase and produce interlinked **Chinese HTML architecture docs** with a left-side outline, Mermaid diagrams, and per-module tensor shapes.

**Use when** you want to understand or document a paper's model/training architecture, ask to「畫出架構」/「寫成 HTML 架構文件」, explain a model's norm/linear/attention/QKV, or turn a repo into navigable architecture notes.

Three fixed principles:
- **Big module = single box, then expand** — top-level diagram compresses each repeated block into one node; a dedicated section drills into it via anchor links.
- **Per-module tensor shapes** — every op states its input→output shape, using one concrete batch/resolution carried throughout.
- **Multiple files + `index.html`, all interlinked** — split by layer (backbone / extensions / training), never one giant page.

Ships a reusable `assets/template.html` (soft light theme, left-TOC layout, Mermaid setup, color legend, example diagram blocks).

## Repo layout

```
skills/
└── <skill-name>/
    ├── SKILL.md          # required, with name + description frontmatter
    └── assets/           # bundled resources (copied on install)
```
