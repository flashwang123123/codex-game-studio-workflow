---
name: game-studio-workflow
description: Use this skill when the user wants Codex to run Claude Code Game Studios style game-development workflows without Claude Code, including game ideation, GDD creation, engine setup planning, architecture, epics/stories/sprints, implementation, QA, release planning, or when they mention commands such as /start, /brainstorm, /setup-engine, /dev-story, /qa-plan, /story-done, or the downloaded Claude-Code-Game-Studios template.
---

# Game Studio Workflow

This skill adapts the downloaded Claude Code Game Studios template for Codex. Treat the original `.claude/skills/*/SKILL.md`, `.claude/agents/*.md`, and `.claude/docs/templates/*.md` files as source material, but execute the workflow using Codex tools and normal conversation instead of Claude Code slash commands, hooks, or `AskUserQuestion`.

## Attribution

This is an unofficial Codex adaptation of `Claude-Code-Game-Studios` by Donchitos:
`https://github.com/Donchitos/Claude-Code-Game-Studios`

Original project copyright: Copyright (c) 2026 Donchitos. The original project is licensed under the MIT License. This Codex skill preserves attribution and does not claim to be the original Claude Code template.

Default template path:
`/Users/yuhangwang/Documents/Playground/Claude-Code-Game-Studios`

If that path is missing, ask the user where the original `Claude-Code-Game-Studios` template is cloned, or proceed with the high-level workflow below.

## Operating Rules

- Keep the user in control: ask for creative choices, present 2-4 options when decisions matter, and do not invent a game direction after the user rejects one.
- Convert Claude-only mechanics into Codex behavior:
  - `AskUserQuestion` means ask a concise plain-text question.
  - Claude subagents mean adopt that role locally, or use Codex subagents only when the user explicitly asked for parallel agents.
  - Claude hooks mean run equivalent checks manually when relevant.
  - Claude slash commands mean read the matching source skill and perform its workflow.
- Before editing a user's game project, inspect the existing files and follow local patterns.
- For source-of-truth details, read the relevant original skill file rather than relying on memory. See `references/source-map.md`.
- When a workflow asks to write state, use the same project paths where practical: `production/stage.txt`, `production/review-mode.txt`, `design/gdd/`, `docs/adr/`, `production/sprints/`, and `tests/`.

## Start Workflow

Use this when the user says they want to start, use the game studio template, make a game, or run `/start`.

1. Inspect the current project:
   - Engine hints: `project.godot`, Unity `.sln`/`Assets/`, Unreal `.uproject`
   - Existing concept: `design/gdd/game-concept.md`
   - Source code: `src/`, engine folders, scripts
   - Prototypes: `prototypes/`
   - Production docs: `production/`
2. Ask where they are:
   - No idea yet
   - Vague idea
   - Clear concept
   - Existing work
3. Set the initial stage:
   - New idea, vague idea, or concept only: `Concept`
   - Existing GDDs but no architecture: `Systems Design`
   - Existing architecture or ADRs: `Technical Setup`
4. If writing project files is appropriate, create or update `production/stage.txt`.
5. Ask review mode once if `production/review-mode.txt` is missing:
   - `full`: director-style review at each key step
   - `lean`: review at phase gates
   - `solo`: fastest path, minimal review
6. Recommend the next command-style workflow, but do not auto-run it without user agreement.

## Workflow Router

When the user invokes a command-like request, read the matching source skill first:

- `/brainstorm`: idea generation and concept docs
- `/setup-engine`: engine selection/configuration plan
- `/prototype`: throwaway prototype plan or implementation
- `/art-bible`: visual identity
- `/map-systems`, `/design-system`, `/review-all-gdds`: system design and GDDs
- `/create-architecture`, `/architecture-decision`, `/create-control-manifest`, `/architecture-review`: technical architecture and ADRs
- `/ux-design`, `/vertical-slice`, `/playtest-report`: pre-production validation
- `/create-epics`, `/create-stories`, `/sprint-plan`, `/dev-story`, `/story-done`: production planning and implementation
- `/qa-plan`, `/smoke-check`, `/regression-suite`, `/test-evidence-review`: QA and testing
- `/release-checklist`, `/launch-checklist`, `/changelog`, `/patch-notes`: release

If the user asks generally what to do next, use this phase order:

1. Concept: brainstorm, setup engine, prototype, art bible
2. Systems Design: map systems, write GDDs, review all GDDs
3. Architecture: architecture doc, ADRs, control manifest, architecture review
4. Pre-Production: UX specs, vertical slice, playtest report
5. Production: epics, stories, sprint plan, dev story, story done
6. QA/Release: test plan, smoke/regression checks, release checklist, patch notes

## Agent Roles

When the workflow references an agent, use the original agent file for role boundaries. Common roles:

- `creative-director`: vision, pillars, player fantasy
- `producer`: scope, milestones, risk, coordination
- `technical-director`: architecture and technical risk
- `game-designer`: mechanics, systems, balance
- `lead-programmer`: implementation strategy
- `qa-lead`: test strategy and acceptance
- Engine specialists: Godot, Unity, Unreal-specific guidance

Do not claim multiple independent agents are running unless Codex subagents were explicitly requested and actually spawned.

## Templates

Use the original templates when producing docs:

- Concept: `game-concept.md`, `pitch-document.md`, `game-pillars.md`
- GDD: `game-design-document.md`, `systems-index.md`
- Architecture: `technical-design-document.md`, `architecture-decision-record.md`, `architecture-traceability.md`
- UX: `ux-spec.md`, `hud-design.md`, `interaction-pattern-library.md`
- Production: `sprint-plan.md`, `milestone-definition.md`, `risk-register-entry.md`
- QA/Release: `test-plan.md`, `test-evidence.md`, `release-checklist-template.md`, `release-notes.md`

## Reference

Read `references/source-map.md` for exact file locations and lookup commands before using source material from the Claude template.
