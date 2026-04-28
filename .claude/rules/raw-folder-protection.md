# /raw Folder Protection

The /raw folder is a read-only knowledge base for ingested research content.

## Rules

- ONLY the `research-ingestion` skill should write to /raw
- Never edit existing files in /raw -- they are ingested snapshots
- Never delete files from /raw -- if content is outdated, note it but don't remove
- Never reorganize /raw files outside of the skill workflow
- If the user manually places files in /raw, leave them as-is
- When referencing /raw content in other work, read from it but do not modify it
