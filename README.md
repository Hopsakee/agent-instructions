# Agent Instructions for AI-Assisted Python Web Development

This folder contains a reusable set of instructions for AI coding agents (Amp, Claude Code, Windsurf, Cursor, etc.) that enforce Jelle's preferred coding conventions for Python web application projects.

## What's included

### Root-level instructions

| File | Purpose | Where to place |
|---|---|---|
| `AGENTS.md` | Master instructions — tech stack, architecture, code style, process rules | Project root |
| `AGENTS-nbs.md` | Notebook-specific instructions for nbdev development | Rename to `AGENTS.md` and place in `nbs/` |
| `AGENTS-main.md` | Route handler patterns for `main.py` | Rename to `AGENTS.md` and place next to `main.py` (or keep in root AGENTS.md) |

### Skills (detailed reference for specific tasks)

| File | Purpose |
|---|---|
| `skills/fasthtml-monsterui.md` | FastHTML + MonsterUI component patterns, HTMX usage |
| `skills/nbdev-workflow.md` | nbdev commands, cell directives, git workflow |
| `skills/pydantic-sqlite.md` | Pydantic model ↔ SQLite serialization patterns |
| `skills/code-style-fastai.md` | fast.ai code style guide (brevity, naming, layout) |
| `skills/project-setup.md` | Step-by-step new project bootstrapping |

## How to use

### For a new project

1. Copy this entire `agent-instructions/` folder to your new project
2. Copy `AGENTS.md` to the project root
3. Rename `AGENTS-nbs.md` to `AGENTS.md` and place in `nbs/`
4. Also copy the `aicontext/` folder from the reference project (contains library docs)
5. The skills folder can stay as-is or be moved to wherever your AI agent expects skill files

### Agent-specific notes

**Amp (ampcode.com)**:
- Place `AGENTS.md` files in the directories they apply to — Amp reads them automatically
- Skills can be placed in `~/.config/agents/skills/` for global availability

**Claude Code**:
- Rename `AGENTS.md` to `CLAUDE.md` (Claude Code's convention)
- Content is the same; Claude Code reads `CLAUDE.md` from project root and subdirectories

**Windsurf**:
- Copy rules to `.windsurf/rules/` with `trigger: always_on` frontmatter
- Copy workflows to `.windsurf/workflows/`

**Cursor**:
- Place content in `.cursor/rules/` or use `.cursorrules` in project root

## Tech stack enforced

- **Python** ≥ 3.11
- **uv** for package management
- **nbdev** for notebook-driven development
- **FastHTML** for web framework
- **MonsterUI** for UI components
- **SQLite** via **fastlite** for database
- **Pydantic** for data models
- **fastcore** for utilities and testing
- **HTMX** for interactivity (via FastHTML)

## Design philosophy

1. **Notebooks are the source of truth** — never edit auto-generated `.py` files
2. **Brevity facilitates reasoning** — fast.ai code style
3. **Simple solutions first** — avoid over-engineering
4. **Small steps** — one feature or bug at a time
5. **Pydantic ↔ SQLite bridge** — rich models with explicit serialization
6. **HTMX-driven SPA-like UX** — server-rendered HTML with partial page swaps
