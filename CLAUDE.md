# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A collection of Claude Code agent skills for PHP development. Each skill provides specialized knowledge (OPcache tuning, Mago linter interpretation, etc.) that activates automatically when relevant context appears in conversation.

This is a pure documentation/knowledge repo — no build, test, or lint commands.

## Skill Structure

Each skill lives under `skills/<skill-name>/` and must contain a `SKILL.md` with YAML frontmatter:

```yaml
---
name: <skill-name>
description: <when this skill should activate — used for trigger matching>
---
```

The body is markdown containing the skill's knowledge and instructions. Supporting detail files (e.g., `configuration.md`, `production.md`) sit alongside `SKILL.md` in the same directory.

## Architecture

- `skills/` — Skill definitions. Each subdirectory is one skill with `SKILL.md` as the entry point.
- `docs/superpowers/specs/` — Design specifications for skills before implementation.
- `docs/superpowers/plans/` — Step-by-step implementation plans for skills.

## Workflow for Adding a New Skill

1. Write a design spec in `docs/superpowers/specs/`
2. Write an implementation plan in `docs/superpowers/plans/`
3. Create `skills/<name>/SKILL.md` with frontmatter and content
4. Add optional supporting `.md` files for detailed reference material
5. Update `README.md` with the new skill's description and trigger conditions
