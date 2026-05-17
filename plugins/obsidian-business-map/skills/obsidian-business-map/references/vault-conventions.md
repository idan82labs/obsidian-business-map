# Vault conventions

## Folder structure (canonical)

```
{vault}/
├── raw/                      # IMMUTABLE — never modify after write
│   ├── emails/
│   ├── calendar/
│   └── docs/
├── wiki/                     # AGENT-OWNED — read and write
│   ├── people/               # one file per person
│   ├── companies/            # one file per client / vendor / org
│   ├── projects/             # one file per active or completed project
│   ├── concepts/             # recurring topics, processes, deliverable types
│   └── synthesis/            # cross-cutting maps, corrections, retrospectives
├── journal/                  # daily notes (future use)
├── _meta/
│   ├── index.md              # machine-readable catalog of every wiki page
│   ├── overview.md           # human entry point — the hub note
│   ├── style-profile.md      # how the operator writes
│   └── log.md                # append-only operation log
└── CLAUDE.md                 # schema — read by every future agent first
```

## Frontmatter schemas

### Person (`wiki/people/{Name}.md`)
```yaml
---
type: person
created: 2025-05-17
aliases: ["Dan", "D. Cohen"]
role: CFO
company: "[[Mizrahi Bank]]"
relationship: client
languages: [he, en]
first_seen: 2024-01-15
last_seen: 2024-05-10
interaction_count: 47
confidence: high
sources:
  - raw/emails/2024-01-15-kickoff.md
  - raw/calendar/2024-03-22-quarterly-review.md
---
```

### Company (`wiki/companies/{Name}.md`)
```yaml
---
type: company
created: 2025-05-17
aliases: []
relationship: client          # client | vendor | partner | prospect
industry: banking
people: ["[[Dan Cohen]]", "[[Ronit Levi]]"]
active_projects: ["[[Compliance Reporting Pipeline]]"]
languages: [he, en]
first_seen: 2024-01-10
last_seen: 2024-05-12
confidence: high
sources: [...]
---
```

### Project (`wiki/projects/{Name}.md`)
```yaml
---
type: project
created: 2025-05-17
status: active                # active | paused | completed | unknown
client: "[[Mizrahi Bank]]"
people: ["[[Dan Cohen]]"]
concepts: ["[[Compliance Reporting]]", "[[FastAPI]]"]
started: 2024-01-15
last_activity: 2024-05-12
confidence: high
sources: [...]
---
```

### Concept (`wiki/concepts/{Topic}.md`)
```yaml
---
type: concept
created: 2025-05-17
category: process             # process | deliverable | tool | domain | other
related_projects: ["[[Compliance Reporting Pipeline]]"]
related_people: ["[[Dan Cohen]]"]
confidence: medium
sources: [...]
---
```

### Synthesis (`wiki/synthesis/{Topic}.md`)
```yaml
---
type: synthesis
created: 2025-05-17
covers: ["[[Project A]]", "[[Project B]]"]
purpose: comparison           # comparison | retrospective | correction | how-to
confidence: medium
sources: [...]
---
```

## Linking rules

1. **Every mention of an entity is a `[[wikilink]]`.** No exceptions. This is what builds the graph.
2. **Filename is the canonical name.** `Dan Cohen.md` not `dan-cohen.md`. Wikilinks use the filename: `[[Dan Cohen]]`.
3. **Aliases via frontmatter.** If "Dan" and "Dan Cohen" appear in sources, the canonical file is `Dan Cohen.md` with `aliases: ["Dan"]`. Obsidian resolves `[[Dan|Dan]]` aliases automatically.
4. **No orphans.** If you mention an entity, create at least a stub page for it. Stubs have `confidence: low` and a single line of body.
5. **No broken links.** Before writing a page that links to `[[X]]`, ensure `X.md` exists somewhere in `/wiki/`.

## Provenance markers (inline)

- Default: extracted directly from a source. No marker needed.
- `^[inferred]` — synthesis from the LLM that isn't in any single source verbatim.
- `^[ambiguous]` — sources disagree or the signal is weak. Pair with explicit citations.

Example:
> Started working with Mizrahi in early 2024 ^[per email 2024-01-15]. Primary contact is [[Dan Cohen]] (CFO) ^[inferred from signature blocks and meeting roles]. Engagement appears to be ongoing ^[ambiguous: last email 2024-05-10 but no recent calendar events].

## `_meta/index.md` format

Machine-readable catalog. Future agents read this first to know what's in the vault.

```markdown
---
generated: 2025-05-17T10:30:00Z
last_updated: 2025-05-17T10:30:00Z
counts:
  people: 23
  companies: 8
  projects: 11
  concepts: 14
---

# Vault Index

## People
| Name | Company | Role | Last Seen |
|---|---|---|---|
| [[Dan Cohen]] | [[Mizrahi Bank]] | CFO | 2024-05-10 |
| ... | | | |

## Companies
| Name | Relationship | Active Projects |
|---|---|---|
| [[Mizrahi Bank]] | client | [[Compliance Reporting Pipeline]] |
| ... | | |

## Projects
| Name | Status | Client | Last Activity |
|---|---|---|---|
| [[Compliance Reporting Pipeline]] | active | [[Mizrahi Bank]] | 2024-05-12 |
| ... | | | |

## Concepts
| Name | Category | Related Projects |
|---|---|---|
| [[FastAPI]] | tool | [[Compliance Reporting Pipeline]] |
| ... | | |
```

## `_meta/log.md` format

Append-only. One line per operation.

```markdown
# Operation log

## 2025-05-17
- 10:00:00 — bootstrap: created vault at ~/Obsidian/Business
- 10:01:23 — ingest: 87 emails into raw/emails/
- 10:03:45 — ingest: 34 events into raw/calendar/
- 10:05:12 — ingest: 18 docs into raw/docs/
- 10:08:30 — extract: 23 people, 8 companies, 11 projects, 14 concepts
- 10:09:55 — wiki: wrote 56 entity pages
- 10:10:20 — meta: wrote overview.md, index.md, style-profile.md
- 10:12:01 — correction: [[Sherman Industries]] reclassified from client to vendor (per user)
```

## CLAUDE.md template (write this to vault root)

```markdown
# Business Vault — Agent Instructions

This is an Obsidian vault structured as an LLM-native knowledge base of {USER_NAME}'s business. Every future Claude Code or Codex session that operates inside this vault MUST read this file first.

## What this vault contains

A map of the business: people, companies, projects, concepts. Sourced from Gmail, Calendar, and Drive on {BOOTSTRAP_DATE}. Maintained by AI agents under the rules below.

## How to read the vault

When you start a session in this vault:

1. Read this file (CLAUDE.md) — the schema
2. Read `_meta/index.md` — the catalog
3. Read `_meta/overview.md` — the hub
4. Only then drill into specific `/wiki/` pages as needed for the task

Do NOT read raw/ as a starting point. Raw is for archival reference, not for orientation.

## Layers

- **`/raw/`** — Immutable sources. Emails, calendar events, docs. You may read these to resolve ambiguity but you must NEVER modify them.
- **`/wiki/`** — Entity pages. You own this. People, companies, projects, concepts, synthesis.
- **`/journal/`** — Daily notes. Future use.
- **`/_meta/`** — index, overview, style-profile, log. You maintain these on every change.

## Rules for writing

1. **One file per entity.** Filename = canonical name.
2. **Every entity mention is a `[[wikilink]]`.** No exceptions.
3. **Every page has typed frontmatter.** See {USER_NAME}'s frontmatter schemas in the original bootstrap docs.
4. **Provenance:** every claim traces to a source path in `/raw/` or is marked `^[inferred]`.
5. **Contradictions:** record both versions with citations. Do not silently pick one.
6. **No orphans:** if you mention an entity, ensure the page exists. Create stubs if needed.
7. **Log every operation** to `_meta/log.md` with timestamp.
8. **Update `_meta/index.md`** whenever you add or remove a page.

## Writing in {USER_NAME}'s voice

When drafting emails, proposals, or documents on behalf of the user, read `_meta/style-profile.md` first. Match:
- Greeting and sign-off conventions
- Length distribution for the message type
- Recurring phrases (use sparingly — don't stuff)
- Phrases to avoid (hard rule)
- Language per audience (e.g. Hebrew with Israeli clients, English with international)

## Don'ts

- Don't write generic LLM filler ("I hope this finds you well", "Just wanted to circle back", "Let's touch base") unless the style profile explicitly shows the user uses them.
- Don't invent entities. If a name appears that has no wiki page and no clear source, create a `confidence: low` stub and log it for user review.
- Don't merge entities without confidence. "John" and "John Smith" might be different people. When unsure, keep them separate and flag in log.md.
- Don't modify `/raw/`. Ever.

## When to ask the user vs. just act

- **Act:** routine extraction, link maintenance, stub creation, log updates.
- **Ask:** entity merges with `confidence: medium` or below; any deletion; status changes (active → completed); reclassification (client → vendor).
```

## Style profile note

The style profile (`_meta/style-profile.md`) is intentionally placed in `_meta/` rather than `_meta/profile/` or similar. Reason: it's a singleton, machine-read by every downstream agent. Keep it findable at a stable path.
