---
type: reference
up: "[[Home_microelectronics-tutor-demo]]"
---

# Wiki Schema — microelectronics-tutor-demo

> Conventions and workflows for LLM maintenance of this wiki.
> Based on the [llm-wiki pattern](https://github.com/tobi/llm-wiki).

## Purpose

This wiki is a persistent, compounding knowledge base. The LLM writes and maintains all pages. The human curates sources, directs analysis, and asks questions. Knowledge is compiled once and kept current, not re-derived every session.

## Source of Truth

**Raw sources** (immutable — read but never modify):
- Project code and documentation
- Data files and results
- External references

**The wiki** (LLM-owned — create, update, cross-reference, maintain):
- All `.md` files in this directory

## Page Format

Every content page should include:

1. **Title** — `# Page Name` as H1
2. **Opening line** — One sentence summarizing what this page is about
3. **Body** — Tables, prose, code blocks as appropriate. Concise reference style.
4. **Cross-references** — `See also:` line at the bottom with `[Display Name](Page-Name)` links

## Frontmatter

Every page gets standard YAML frontmatter:

```markdown
---
type: concept | entity | source-summary | synthesis | index | comparison | untyped
up: "[[Parent-Page]]"
tags: [topic-a, topic-b]
---
```

**Required fields**:
- `type:` — what kind of page this is (use `untyped` if unsure)
- `up:` — parent page in the hierarchy (usually a category page or index)

**Optional typed edges** (add when the relationship is clear):
- `source:` — literature or raw source this page summarizes
- `extends:` — concept or page this builds upon
- `supports:` / `criticizes:` — claim or page this provides evidence for or against
- `related:` — lateral connection (prefer specific edges above when possible)

**Rules**:
- Every page gets frontmatter — no exceptions
- Use `type: untyped` rather than skipping frontmatter entirely
- Cross-references in frontmatter use `[[Page-Name]]` wikilink format for Obsidian compatibility
- Cross-references in body text use `[Display](Page-Name)` format for GitHub wiki compatibility
- The frontmatter feeds the knowledge graph pipeline for SPARQL queries

## Naming Convention

- Use `Title-Case-Hyphenated.md` for page files (e.g., `Neural-Embeddings.md`)
- Navigation files are namespaced: `index_microelectronics-tutor-demo.md`, `log_microelectronics-tutor-demo.md`, etc.

## Special Files

### index_microelectronics-tutor-demo.md
- Catalog of every page with one-line descriptions
- Organized by category
- **Update on every ingest**

### log_microelectronics-tutor-demo.md
- Append-only chronological record
- Format: `## [YYYY-MM-DD] verb | Subject` (verbs: ingest, query, lint, update, create)
- 2-5 bullet points per entry
- **Append on every operation**

### Home.md
- GitHub wiki redirect only — do not edit
- Real home page is [Home_microelectronics-tutor-demo](Home_microelectronics-tutor-demo)

## Cross-Referencing

- Use `[Display Text](Page-Name)` format in body text (GitHub wiki style)
- Use `[[Page-Name]]` wikilinks in frontmatter edge fields (Obsidian graph)
- Every page should have at least 2 inbound and 2 outbound links
- Link concepts on first mention within a page
- Bidirectional: if A links to B, B should link back to A

## Operations

### Ingest (new work completed)

When new sources, experiments, or milestones arrive:

1. Read the source material
2. Discuss key takeaways with the user
3. Create new pages or update existing ones (with frontmatter)
4. Update cross-references on all affected pages
5. Update `index_microelectronics-tutor-demo.md`
6. Append to `log_microelectronics-tutor-demo.md`

A single ingest typically touches 5-15 pages.

### Query (answering questions)

1. Read `index_microelectronics-tutor-demo.md` to find relevant pages
2. Read those pages and synthesize an answer
3. If the answer is valuable and reusable, offer to file it as a new page

### Lint (health check)

Periodically check for:
- Orphan pages (no inbound links)
- Dead links (links to non-existent pages)
- Stale claims (superseded by newer work)
- Missing pages (concepts mentioned but lacking their own page)
- Missing cross-references
- **Pages missing frontmatter** — add it based on page content (infer type, parent, tags)
- **Pages with `type: untyped`** — review and assign a proper type if now obvious

## When to Update

- **Always**: After completing significant work (experiments, milestones, key findings)
- **Always**: When findings contradict or supersede previous ones
- **Often**: When analytical questions produce reusable answers
- **Periodically**: Lint pass every few sessions

## When NOT to Update

- Routine debugging or code fixes (git history is enough)
- Temporary analysis that won't be referenced again
- Speculative plans that haven't been executed

## Git Workflow

After wiki updates:
1. Stage changed files by name
2. Commit with descriptive message
3. Do NOT push unless the user requests it

## Evolution

Update this schema as the project's needs change. It's a living document.
