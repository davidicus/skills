# Favorite Agentic Skills

This repo collects portable skills that make agentic work more reliable, reusable, and personal. The canonical skills live under `.agents/skills`, and agent-specific folders symlink to those same skill folders.

## Layout

```text
.agents/
  skills/
    agentic-workflow/
      SKILL.md
      agents/openai.yaml
      references/

.codex/
  skills/
    agentic-workflow -> ../../.agents/skills/agentic-workflow

.claude/
  skills/
    agentic-workflow -> ../../.agents/skills/agentic-workflow

docs/
  catalog.md
  portability.md

templates/
  skill-idea.md
```

## Canonical Skill Contract

Every skill should be a folder under `.agents/skills/<skill-name>/` with:

- `SKILL.md`: canonical instructions with YAML frontmatter.
- `references/`: optional deeper docs loaded only when useful.
- `scripts/`: optional deterministic helpers.
- `assets/`: optional templates or files used in outputs.

Use symlinks from agent-specific locations whenever that agent can read the same folder:

```bash
ln -s ../../.agents/skills/agentic-workflow .codex/skills/agentic-workflow
ln -s ../../.agents/skills/agentic-workflow .claude/skills/agentic-workflow
```

## Frontmatter

Use the smallest shared frontmatter that both Codex-style and Claude-style skill readers can tolerate:

```yaml
---
name: agentic-workflow
description: Guide agentic work from ambiguous request to verified handoff.
---
```

Keep product-specific metadata in optional subfolders only when needed:

```text
.agents/skills/agentic-workflow/
  SKILL.md
  agents/openai.yaml
```

## Skill Principles

- Keep `SKILL.md` short enough to load comfortably.
- Put detailed procedures, examples, schemas, and checklists in `references/`.
- Add scripts only when repeatability matters.
- Add assets only when they are used in generated output.
- Prefer relative symlinks so the repo works when cloned elsewhere.
- Avoid keeping separate copies of the same skill unless a runtime truly requires a different file.

## Use With Any Agent

Point the agent at the canonical skill directly:

```text
Use the skill at /Users/davidicus/dev/skills/.agents/skills/agentic-workflow/SKILL.md for this task.
```

Or use the agent-specific symlink path:

```text
Use the Codex skill at /Users/davidicus/dev/skills/.codex/skills/agentic-workflow/SKILL.md.
Use the Claude skill at /Users/davidicus/dev/skills/.claude/skills/agentic-workflow/SKILL.md.
```

## Validate

```bash
ruby -ryaml -e 'path=".agents/skills/agentic-workflow/SKILL.md"; content=File.read(path); fm=content.match(/\A---\n(.*?)\n---/m)[1]; YAML.safe_load(fm); puts "skill ok"'
test "$(readlink .codex/skills/agentic-workflow)" = "../../.agents/skills/agentic-workflow"
test "$(readlink .claude/skills/agentic-workflow)" = "../../.agents/skills/agentic-workflow"
```

## Current Skills

See [docs/catalog.md](/Users/davidicus/dev/skills/docs/catalog.md).
