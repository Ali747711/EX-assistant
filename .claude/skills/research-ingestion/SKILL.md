---
name: research-ingestion
description: >
  Researches topics and ingests web content into the /raw knowledge base.
  Use when the user says "research X", "look into X", "find articles about X",
  "ingest this URL", "add this to raw", "what's in raw", "summarize X for me",
  "find docs on X", "learn about X", or wants to save web content for later reference.
---

# Research & Content Ingestion

Find, fetch, and structure web content into the /raw knowledge base.

## Modes

Detect which mode based on the user's request:

### Mode 1: Topic Research

**Trigger:** "Research X", "Find articles about X", "Look into X", "Learn about X"

1. **Clarify scope** -- Ask if needed: breadth vs depth, beginner vs advanced, specific angles
2. **Search** -- Use WebSearch to find 3-5 high-quality sources
   - Prefer official docs, reputable blogs, tutorials with code examples
   - Avoid SEO spam, listicles, outdated content (check dates)
   - For library/framework docs, use Context7 MCP (resolve-library-id then query-docs)
   - For AI/ML topics, use Hugging Face MCP (paper_search, hf_doc_search)
3. **Fetch and extract** -- Use WebFetch on the best 2-3 results
   - Extract core content, skip nav/ads/boilerplate
   - If WebFetch returns thin or broken content, fall back to the firecrawl:firecrawl-cli skill
4. **Write to /raw** -- Create one MD file per source using the file format below
5. **Summarize** -- Report back to the user:
   - List of files created with one-line descriptions
   - Key takeaways across all sources
   - Gaps or areas worth deeper research

### Mode 2: URL Ingestion

**Trigger:** "Ingest this URL", "Add this to raw", "Save this article", or user provides a URL to save

1. **Fetch** -- Use WebFetch to get the page content
   - If it fails or returns incomplete content, fall back to firecrawl:firecrawl-cli skill
2. **Clean and structure** -- Extract meaningful content, remove boilerplate
3. **Write to /raw** -- One MD file using the file format below
4. **Confirm** -- Tell the user what was saved and the file path

### Mode 3: Folder Inventory

**Trigger:** "What's in raw?", "Show my research", "List raw files"

1. List all files in /raw with their frontmatter metadata (title, topic, date)
2. Group by topic subfolder if there are more than 5 files
3. Suggest related research if patterns emerge

## File Format

Every file written to /raw MUST follow this structure:

```markdown
---
title: "Article or Page Title"
source: "https://original-url.com/path"
date_ingested: "YYYY-MM-DD"
date_published: "YYYY-MM-DD"
topic: "primary-topic"
tags: [tag1, tag2, tag3]
type: "article | docs | tutorial | reference | discussion | paper"
---

# Title

> **Source:** [domain.com](full-url) | **Published:** date | **Type:** type

## Summary

2-3 sentence summary of what this content covers and why it's useful.

## Key Points

- Bullet point highlights
- Focus on actionable insights
- Include code snippets if relevant

## Content

[Main content, cleaned and well-structured. Preserve headings, code blocks,
lists, and tables from the original. Remove navigation, ads, footers, and
irrelevant sidebar content.]
```

If `date_published` is not available, omit the field entirely.

## File Naming Convention

```
/raw/{topic}/{YYYY-MM-DD}-{kebab-case-descriptive-title}.md
```

Examples:
- `raw/nextjs/2026-04-09-server-actions-complete-guide.md`
- `raw/ai-agents/2026-04-09-tool-use-patterns-with-claude.md`
- `raw/spring-boot/2026-04-09-jwt-authentication-best-practices.md`

Rules:
- Topic subfolder: lowercase kebab-case, matches the `topic` frontmatter field
- Date prefix: ingestion date in YYYY-MM-DD format
- Title: descriptive but under 60 characters, kebab-case
- Uncategorized or manually added files go in `raw/misc/`
- Create the topic subfolder automatically if it doesn't exist

## Tool Selection

| Need | Tool | When |
|------|------|------|
| Find sources | WebSearch | Always start here for topic research |
| Fetch a page | WebFetch | Default for fetching URL content |
| Deep scrape | firecrawl:firecrawl-cli skill | When WebFetch returns incomplete content or for JS-heavy sites |
| Library docs | Context7 MCP (resolve-library-id, query-docs) | When researching a specific library or framework |
| AI/ML papers | Hugging Face MCP (paper_search, hf_doc_search) | When researching AI/ML topics, models, or datasets |

## Quality Checks

Before writing any file to /raw:
- Is the content substantive (not just a landing page or paywall)?
- Is the source credible?
- Is the information current enough to be useful?
- Does the frontmatter have all required fields?
- Does the filename follow the naming convention?

If a source is behind a paywall or returns no useful content, skip it and note it in the summary.

## Duplicate Prevention

Before writing a new file, check if a file with the same `source` URL already exists in /raw. If it does:
- Warn the user
- Only overwrite if explicitly asked

## Examples

**Example 1 -- Topic Research:**

User: "Research how to build AI agents with tool use"

Actions:
1. WebSearch for "building AI agents tool use 2025 2026"
2. Fetch top 3 results
3. Create files:
   - `raw/ai-agents/2026-04-09-anthropic-tool-use-documentation.md`
   - `raw/ai-agents/2026-04-09-patterns-for-agentic-tool-calling.md`
   - `raw/ai-agents/2026-04-09-openai-function-calling-comparison.md`
4. Summarize key takeaways and gaps

**Example 2 -- URL Ingestion:**

User: "Ingest https://docs.example.com/some-guide"

Actions:
1. WebFetch the URL
2. Clean content, detect topic
3. Write to `raw/{detected-topic}/2026-04-09-some-guide.md`
4. Confirm file path and brief summary

**Example 3 -- Inventory:**

User: "What's in my raw folder?"

Actions:
1. Glob for `raw/**/*.md`
2. Read frontmatter from each file
3. Display grouped by topic with titles and dates
