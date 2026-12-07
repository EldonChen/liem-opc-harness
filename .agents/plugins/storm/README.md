# STORM Plugin for Antigravity

Native Antigravity port of the Stanford OVAL **STORM** & **Co-STORM** research and roundtable workflows (adapted from `coolTheWorld/stanford-oval-storm-skills` and the local Cursor port).

## Included Components

- **Skills**
  - `storm-research`: 5-stage multi-perspective deep research pipeline producing a Wikipedia-style cited article under `storm/<slug>/article.md`.
  - `storm-discuss`: Co-STORM interactive expert roundtable backed by a dynamic mind map (`mindmap.md`) and wrappable into a cited report (`report.md`).
- **Subagents** (enforced with Antigravity native least-privilege `tools:` allowlists — no runtime hooks required)
  - `storm-researcher`: `[search_web, write_file]`
  - `storm-expert`: `[search_web, read_file]`
  - `storm-writer`: `[read_file, write_file]`

## Usage

Ask Antigravity explicitly to run either skill:

- `Use storm-research on <topic> [--depth quick|standard|deep] [--lang <language>] [--perspectives N] [--turns N] [--yes] [--fresh]`
- `Use storm-discuss on <topic> [--experts N] [--beat N] [--lang <language>] [--fresh]`
