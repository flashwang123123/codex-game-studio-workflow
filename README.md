# Codex Game Studio Workflow

This repository contains a Codex skill adaptation of
[Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios).

It lets Codex follow the same style of game-development workflow without requiring Claude Code:
idea generation, game design documents, engine setup planning, architecture, epics, stories,
sprints, implementation, QA, and release planning.

## Attribution

Original project:
[Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)

Original author:
Donchitos

Original license:
MIT License, Copyright (c) 2026 Donchitos.

This repository is an unofficial Codex version/adaptation. It is not the original Claude Code
template and does not claim ownership of the original workflow design, agent structure, or source
material.

## What This Includes

- `game-studio-workflow/SKILL.md`: Codex skill instructions
- `game-studio-workflow/references/source-map.md`: lookup map for the original template files
- `game-studio-workflow/agents/openai.yaml`: Codex UI metadata
- `LICENSE`: MIT license attribution from the original project

## Installation

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R game-studio-workflow ~/.codex/skills/
```

Then start a new Codex conversation and ask:

```text
Use game-studio-workflow to /start my game project.
```

## Required Source Template

This skill is designed to reference a local copy of the original Claude Code Game Studios template.
Clone it somewhere on your machine:

```bash
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git
```

If your local path differs from the default in the skill, tell Codex where you cloned the original
template.

## Notes

Claude Code-specific mechanics are translated into Codex behavior:

- Slash commands become Codex workflow requests.
- Claude agents become Codex role guidance.
- Claude `AskUserQuestion` steps become normal plain-text questions.
- Claude hooks become manual checks when relevant.

