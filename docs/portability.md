# Skill Portability

The portability model is: one canonical skill folder, many agent-specific paths.

## Canonical Location

```text
.agents/skills/<skill-name>/SKILL.md
```

The canonical folder may also include `references/`, `scripts/`, `assets/`, and optional product metadata like `agents/openai.yaml`.

## Symlink Views

Agent-specific folders should point at the canonical folder:

```text
.codex/skills/<skill-name> -> ../../.agents/skills/<skill-name>
.claude/skills/<skill-name> -> ../../.agents/skills/<skill-name>
```

This keeps one editable skill while letting each agent discover it through its expected directory.

## Why Uppercase SKILL.md

Use uppercase `SKILL.md` as the shared convention. Codex expects it, and broader agent-skill tooling commonly treats `SKILL.md` as the operational skill document. If a specific agent requires different casing or a different filename, add a small symlink or wrapper for that agent instead of forking the skill content.

## Adding A Skill

1. Create `.agents/skills/<skill-name>/SKILL.md`.
2. Add `references/`, `scripts/`, or `assets/` only when useful.
3. Symlink into `.codex/skills/` and `.claude/skills/`.
4. Validate that both symlinks resolve and that `SKILL.md` has valid frontmatter.
