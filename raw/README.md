# /raw -- Research Knowledge Base

Ingested web content and research materials. Managed by the `research-ingestion` skill.

## Structure

```
raw/
  {topic}/
    {YYYY-MM-DD}-{title}.md
  misc/               # Uncategorized or manually added files
  README.md           # This file
```

## Rules

- Files here are **reference material** -- do not edit after ingestion
- Each file has YAML frontmatter with source, date, topic, and tags
- To add content: ask Claude to "research X" or "ingest [URL]"
- To add files manually: drop them in the appropriate topic folder or `raw/misc/`
