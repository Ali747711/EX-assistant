# Skill Authoring Guide

Quick reference based on official Claude skill best practices.
Source: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

## SKILL.md Structure

```yaml
---
name: skill-name-in-kebab-case    # max 64 chars, lowercase + hyphens only
description: Third-person description of what the skill does and when to use it. Max 1024 chars.
---

# Skill Title

[Body content -- under 500 lines]
```

## Naming Convention

Use gerund form (verb + -ing): `generating-proposals`, `preparing-applications`, `scaffolding-projects`

## Description Rules

- Write in third person ("Generates reports..." not "I generate reports...")
- Include WHAT it does AND WHEN to use it
- Include specific trigger terms/keywords
- Be specific, not vague

## Content Principles

1. **Be concise** -- only add context Claude doesn't already have
2. **Set freedom levels** -- high for creative, low for fragile operations
3. **Progressive disclosure** -- SKILL.md as overview, link to detail files
4. **One level deep** -- all references link directly from SKILL.md
5. **Consistent terminology** -- pick one term, use it everywhere
6. **No time-sensitive info** -- use "current method" / "old patterns" sections

## Workflow Pattern

```markdown
Copy this checklist and track progress:

- [ ] Step 1: ...
- [ ] Step 2: ...
- [ ] Step 3: ...
```

Include feedback loops: draft -> validate -> fix -> repeat

## Examples Pattern

Provide input/output pairs for quality-sensitive output.

## Anti-Patterns

- Don't over-explain things Claude already knows
- Don't offer too many tool/approach options -- give a default
- Don't nest references more than one level deep
- Don't use vague descriptions like "helps with documents"
- Don't use Windows-style paths

## File Organization

```
skill-name/
├── SKILL.md              # Main instructions (loaded when triggered)
├── reference.md          # Detail docs (loaded on demand)
├── examples.md           # Usage examples (loaded on demand)
└── scripts/              # Utility scripts (executed, not loaded)
```
