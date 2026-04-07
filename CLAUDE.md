# Wiki Schema

This is the schema document for this LLM-maintained wiki. It defines the directory structure, page conventions, and workflows. You (the LLM) and the user co-evolve this file over time.

## Directory Structure

```
/
├── CLAUDE.md          ← this file; wiki schema and workflows
├── raw/               ← immutable source documents (never modify)
│   ├── assets/        ← locally downloaded images referenced by sources
│   └── <source files> ← articles, PDFs, notes, exports
└── wiki/              ← LLM-generated and LLM-maintained markdown pages
    ├── index.md       ← content catalog; update on every ingest
    ├── log.md         ← append-only chronological log
    ├── overview.md    ← high-level synthesis (create when enough sources exist)
    └── <topic pages>  ← entity pages, concept pages, comparisons, analyses
```

## Page Format

Every wiki page should start with YAML frontmatter:

```yaml
---
title: "Page Title"
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [source-filename-1.md, source-filename-2.md]
---
```

Use standard markdown throughout. Cross-reference other wiki pages with `[[Page Name]]` (Obsidian-compatible wikilinks) or standard markdown links `[Page Name](page-name.md)`.

## Workflows

### Ingest

When the user adds a new source to `raw/`:

1. Read the source document thoroughly.
2. Discuss key takeaways with the user; ask clarifying questions if needed.
3. Write a summary page in `wiki/` (e.g. `wiki/source-<slug>.md`).
4. Identify all entities, concepts, and topics the source touches.
5. Update or create relevant entity/concept pages in `wiki/` — integrate new information, note agreements or contradictions with existing content.
6. Update `wiki/index.md` — add the new summary page and any new entity/concept pages.
7. Append an entry to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | <Source Title>
   Summary of what was ingested and which pages were updated.
   ```
8. A single source may touch 10–15 wiki pages. Be thorough.

### Query

When the user asks a question:

1. Read `wiki/index.md` to identify relevant pages.
2. Read those pages in full.
3. Synthesize a clear answer with citations to wiki pages and source files.
4. If the answer is substantial or reusable, offer to file it as a new wiki page (e.g. `wiki/analysis-<slug>.md`).
5. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] query | <Question Summary>
   Brief note on what was synthesized and whether a new page was filed.
   ```

### Lint

When the user asks for a wiki health check:

1. Read all wiki pages (start from `wiki/index.md` to enumerate them).
2. Look for:
   - Contradictions between pages
   - Stale claims superseded by newer sources
   - Orphan pages with no inbound links
   - Concepts mentioned but lacking their own page
   - Missing cross-references between related pages
   - Data gaps that a web search could fill
3. Report findings and propose fixes. Apply fixes the user approves.
4. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] lint | Wiki Health Check
   Issues found, issues fixed, issues deferred.
   ```

## Log Format

Each log entry must start with `## [YYYY-MM-DD] <operation> | <title>` so it's grep-parseable:

```bash
grep "^## \[" wiki/log.md | tail -5   # last 5 entries
grep "^## \[.*\] ingest" wiki/log.md  # all ingests
```

Operations: `ingest`, `query`, `lint`, `setup`, `update`

## Conventions

- **raw/** is read-only. Never create or modify files there (the user owns it).
- **wiki/** is LLM-owned. Create, update, and cross-reference pages freely.
- Keep page filenames lowercase with hyphens: `neural-scaling-laws.md`
- When a source contradicts an existing wiki claim, note both views on the relevant page with a `> **Contradiction:**` callout — do not silently overwrite.
- Prefer updating existing pages over creating new ones for small additions.
- `wiki/index.md` and `wiki/log.md` are always updated as part of ingest/query/lint.
