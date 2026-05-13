# Source Map

Default source template on the original author's Codex machine:
`/Users/yuhangwang/Documents/Playground/Claude-Code-Game-Studios`

For other users, ask where they cloned:
`https://github.com/Donchitos/Claude-Code-Game-Studios`

## Key Directories

- Skills: `$CCGS_TEMPLATE/.claude/skills`
- Agents: `$CCGS_TEMPLATE/.claude/agents`
- Templates: `$CCGS_TEMPLATE/.claude/docs/templates`
- Workflow catalog: `$CCGS_TEMPLATE/.claude/docs/workflow-catalog.yaml`
- Agent roster: `$CCGS_TEMPLATE/.claude/docs/agent-roster.md`
- Coordination rules: `$CCGS_TEMPLATE/.claude/docs/coordination-rules.md`
- Review workflow: `$CCGS_TEMPLATE/.claude/docs/review-workflow.md`

## Lookup Commands

List available skills:

```bash
find "$CCGS_TEMPLATE/.claude/skills" -maxdepth 2 -name SKILL.md | sort
```

Open a specific skill:

```bash
sed -n '1,240p' "$CCGS_TEMPLATE/.claude/skills/brainstorm/SKILL.md"
```

Open an agent role:

```bash
sed -n '1,220p' "$CCGS_TEMPLATE/.claude/agents/creative-director.md"
```

Find templates:

```bash
find "$CCGS_TEMPLATE/.claude/docs/templates" -maxdepth 2 -type f | sort
```

## Command-to-File Map

- `/start`: `.claude/skills/start/SKILL.md`
- `/brainstorm`: `.claude/skills/brainstorm/SKILL.md`
- `/setup-engine`: `.claude/skills/setup-engine/SKILL.md`
- `/prototype`: `.claude/skills/prototype/SKILL.md`
- `/art-bible`: `.claude/skills/art-bible/SKILL.md`
- `/map-systems`: `.claude/skills/map-systems/SKILL.md`
- `/design-system`: `.claude/skills/design-system/SKILL.md`
- `/review-all-gdds`: `.claude/skills/review-all-gdds/SKILL.md`
- `/create-architecture`: `.claude/skills/create-architecture/SKILL.md`
- `/architecture-decision`: `.claude/skills/architecture-decision/SKILL.md`
- `/create-control-manifest`: `.claude/skills/create-control-manifest/SKILL.md`
- `/architecture-review`: `.claude/skills/architecture-review/SKILL.md`
- `/ux-design`: `.claude/skills/ux-design/SKILL.md`
- `/vertical-slice`: `.claude/skills/vertical-slice/SKILL.md`
- `/playtest-report`: `.claude/skills/playtest-report/SKILL.md`
- `/create-epics`: `.claude/skills/create-epics/SKILL.md`
- `/create-stories`: `.claude/skills/create-stories/SKILL.md`
- `/sprint-plan`: `.claude/skills/sprint-plan/SKILL.md`
- `/dev-story`: `.claude/skills/dev-story/SKILL.md`
- `/story-done`: `.claude/skills/story-done/SKILL.md`
- `/qa-plan`: `.claude/skills/qa-plan/SKILL.md`
- `/smoke-check`: `.claude/skills/smoke-check/SKILL.md`
- `/regression-suite`: `.claude/skills/regression-suite/SKILL.md`
- `/release-checklist`: `.claude/skills/release-checklist/SKILL.md`
- `/launch-checklist`: `.claude/skills/launch-checklist/SKILL.md`
- `/changelog`: `.claude/skills/changelog/SKILL.md`
- `/patch-notes`: `.claude/skills/patch-notes/SKILL.md`
