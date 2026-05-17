---
name: obsidian-business-map
description: >
  One-shot bootstrap of an Obsidian vault that maps the user's business — clients, projects, people, recurring topics, processes, and personal communication style — by extracting entities from Gmail, Google Calendar, and Google Drive and writing them as cross-linked markdown notes following Andrej Karpathy's LLM Wiki pattern. Use this skill when the user says any of: "map out my business", "build my second brain", "bootstrap my vault", "set up my Obsidian from Gmail/Calendar/Drive", "create my business graph", "extract my business into Obsidian", "I want to see my business in graph view", or asks to turn their work history into a structured knowledge base. Also trigger when a user wants to "give an AI agent context about my business" and no vault exists yet. The output is an Obsidian vault with one markdown file per entity (person, company, project, concept), cross-linked with [[wikilinks]] so the graph view renders the business as a navigable map. A CLAUDE.md schema file is written to the vault root so future Claude Code / Codex sessions know how to maintain it.
---

# Obsidian Business Map — Karpathy LLM Wiki bootstrap

## What this skill produces

This is a meta-skill. It runs an agentic workflow that produces **two outputs**:

**A — The memory layer:** a working Obsidian vault with three sub-layers:

1. **Raw sources** (`/raw/`) — immutable dumps from Gmail, Calendar, Drive. Never modified after write.
2. **Wiki** (`/wiki/`) — one markdown file per entity (person, company, project, concept), cross-linked with `[[wikilinks]]`. This is what the graph view renders.
3. **Schema** (`CLAUDE.md` at vault root) — standing instructions that tell every future Claude Code / Codex session how to read and update the vault.

**B — The skill layer:** business-specific skills generated *from* the memory, written to `{vault}/.claude/skills/` (or `~/.claude/skills/` if user prefers global). These are NOT generic skills — they're tailored to the user's actual clients, projects, deliverables, and voice. Examples: `draft-{client}-followup`, `prep-{recurring-meeting-type}`, `summarize-{deliverable-type}`, `triage-{client}-inbox`, plus judgment skills like `when-to-ping` and `escalation-policy` that reference the user's actual escalation patterns extracted from their sent mail.

The user opens the vault in Obsidian, hits graph view, and sees their business as a network. Every node is clickable. Every edge is a real reference from their actual work history. They run `claude` in the vault directory and immediately have a set of skills that know who their clients are and how they work.

## When to NOT use this skill

- If a vault already exists with real content, **do not overwrite it.** Ask the user whether to bootstrap into a new vault or merge into the existing one. Merging is risky — recommend a new vault and a manual merge later.
- If Gmail and Calendar connectors are not available, stop. The skill needs both at minimum.

## Pre-flight (do all of this before writing anything)

1. **Verify connectors.** Gmail and Google Calendar are required. Google Drive is strongly recommended. Tell the user explicitly if anything is missing — don't try to compensate with weak signal.

2. **Ask for the vault path.** If they don't have one, propose `~/Obsidian/Business` and create it. If they pass an existing vault, check whether it's empty — if not, refuse to bootstrap and recommend a fresh vault.

3. **Ask three orientation questions** — keep them tight:
   - "What's the business in one sentence?" (e.g. "Solo data consultancy serving Israeli fintechs")
   - "Solo, freelancer with subcontractors, or team?"
   - "Primary working languages?" (multi-language is common — handle Hebrew + English, Spanish + English, etc.)

   Store the answers. They seed the overview and constrain extraction.

4. **Confirm scope.** Read back: "I'm going to pull the last 90 days of sent emails, 90 days of calendar events you organized, and 20 most recently authored docs. Extract people, companies, projects, and recurring topics. Write them as cross-linked notes. ETA ~10–15 min. Proceed?"

## Process

### Phase 0 — Scaffold

Create the directory tree at `{vault}/`:

```
{vault}/
├── raw/
│   ├── emails/
│   ├── calendar/
│   └── docs/
├── wiki/
│   ├── people/
│   ├── companies/
│   ├── projects/
│   ├── concepts/
│   └── synthesis/
├── journal/
├── _meta/
│   ├── index.md
│   ├── overview.md
│   ├── style-profile.md
│   └── log.md
└── CLAUDE.md
```

Write `CLAUDE.md` first, using the template in `references/vault-conventions.md`. This is the **schema layer** — every future agent that touches this vault reads this file first.

Initialize empty `_meta/index.md` and `_meta/log.md` with the headers specified in `references/vault-conventions.md`.

### Phase 1 — Pull and dump raw

Pull from each MCP. Write to `/raw/` in markdown with frontmatter. **Do not analyze yet.** Separating ingest from extraction is what makes the skill resumable if it crashes.

- **Gmail:** last 90 days of *sent* emails. Skip auto-generated, calendar invites, receipts, sensitive labels (`legal`, `medical`, `finance`, `personal`, `hr`, `private`). One file per thread: `raw/emails/{date}-{subject-slug}.md` with frontmatter `from`, `to`, `date`, `thread_id`, `lang`.
- **Calendar:** last 90 days of events the user *organized* (not just attended). Skip recurring 1:1s and standups. One file per event: `raw/calendar/{date}-{title-slug}.md` with frontmatter `start`, `duration`, `attendees`, `lang`.
- **Drive:** last 20 docs the user authored or substantially edited. Skip spreadsheets and decks. One file per doc: `raw/docs/{date}-{title-slug}.md` with frontmatter `created`, `modified`, `lang`, `doc_type` (proposal / report / memo / scope / note).

Append a line to `_meta/log.md` after each batch: `{ISO timestamp} — ingested {N} {type} into raw/`.

### Phase 2 — Extract entities

Walk `/raw/` and extract structured entities. For each source file, extract:

- **People:** name, role (if inferable), relationship (client / vendor / collaborator / internal), languages used with them, frequency of contact
- **Companies / orgs:** name, relationship, what work involves them
- **Projects:** name (or inferred name), status (active / completed / paused / unknown), people involved, companies involved
- **Concepts:** recurring topics, processes, deliverable types (e.g. "weekly compliance report", "FAI inspection", "fund transaction validation")

Merge across sources. **Deduplicate aggressively** — "Idan" in one thread and "Idan Tal" in another are probably the same person; collapse to the longer form. When uncertain, write one canonical page and note alternate names in frontmatter `aliases:`.

See `references/extraction-recipes.md` for exact prompts and field-by-field guidance per source type.

### Phase 3 — Write wiki pages

For each entity, write **one file** in the appropriate `/wiki/` subfolder. Filename is the entity's canonical name (spaces OK, no path separators). Use the templates in `references/page-templates.md`.

**Hard rules** — these come from the LLM Wiki pattern and are not optional:

- Every page has frontmatter with at minimum: `type`, `created`, `sources` (array of paths into `/raw/`), `confidence` (`high` / `medium` / `low`)
- Every mention of another entity is a `[[wikilink]]`. No exceptions. This is what builds the graph.
- Inferred claims (not directly in the source) get the inline marker `^[inferred]`
- Contradictions across sources are noted explicitly, not silently resolved. Example: `Started in March 2024 ^[per email 2024-03-12] vs. April 2024 ^[per kickoff doc]`
- Do **not** paste verbatim source content into wiki pages — extract patterns and facts, leave the source in `/raw/`
- Skip pages with `low` confidence and only one source. Note them in `log.md` as deferred.

### Phase 4 — Build the hub

Write `_meta/overview.md` — the entry point. Structure:

```markdown
# {Business name or description}
Bootstrapped: {ISO date} · Sample: {N emails, N events, N docs}

## What this business does
{One paragraph from the user's input plus extracted patterns. Honest about what was extracted vs. user-stated.}

## Active clients
- [[Company A]] — {one line, last interaction date}
- [[Company B]] — ...

## Active projects
- [[Project X]] ({status}) — {one line}

## Key people
{Top 10 by interaction frequency, linked}

## Recurring processes
- [[Weekly compliance report]] — {one line}
- [[Proposal generation]] — ...

## How the operator writes
See [[style-profile]].

## Vault map
- People → /wiki/people/
- Companies → /wiki/companies/
- Projects → /wiki/projects/
- Concepts → /wiki/concepts/
```

Write `_meta/index.md` as the machine-readable catalog. Future agents read this first. Format per `references/vault-conventions.md`.

### Phase 5 — Style profile

Write `_meta/style-profile.md` using the patterns from sent-email analysis. This is now one node in the bigger graph, not the whole output. Template in `references/page-templates.md`. Per-language sections if the user works in multiple languages.

### Phase 6 — Validate

Show the user **five specific extractions** and ask if anything is wrong. Examples:
- "I identified [[Mizrahi Bank]] as a recurring client — last interaction 2024-03-14 via email about compliance reporting. Correct?"
- "I see [[Sherman QC]] as an active project with [[Dani Levy]] as the primary contact. Correct?"
- "Your sent-email sign-off is just your first name in 80% of cases. Correct?"

Fix anything wrong. Log corrections to `log.md`. Do not silently overwrite — if the user says "wrong, that's not a client, that's a vendor", update the file and note the correction in log.md with timestamp.

### Phase 7 — Open

Tell the user to open the vault in Obsidian and run **Graph View** (`Ctrl/Cmd+G`). The graph IS the visualization. Filter by folder color (people / companies / projects / concepts) to make the structure visible.

### Phase 7 — Generate business-specific skills

This is the second output. After the vault is built and validated, scan it for patterns that warrant a dedicated skill. The point is to produce 5–10 high-leverage skills tailored to *this* business, not a generic library.

**What to look for in the vault:**

- **Recurring deliverable types** (`wiki/concepts/` where `category: deliverable`) → propose a `generate-{deliverable-type}` skill that uses the user's voice and the project context. Example: vault has [[Compliance Reporting]] referenced from 4 projects → propose `generate-compliance-report`.
- **Recurring meeting types** (from style-profile meeting patterns + project relationships) → propose `prep-{meeting-type}` + `summarize-{meeting-type}` pairs. Example: weekly client syncs → `prep-weekly-sync` and `summarize-weekly-sync` that update the relevant project page.
- **High-frequency clients** (`wiki/companies/` with `interaction_count` in top 20%) → propose `triage-{client}-inbox` and `respond-as-me-{client}`. These skills load the company page, the people pages, and recent project context before drafting.
- **Style-keyed content skills** → `draft-email`, `draft-proposal`, `draft-sow` that read `_meta/style-profile.md` first and match user voice. Generic in name, specific in behavior because of the profile.
- **Judgment patterns extracted from sent mail** — look for signals like: which senders the user *always* replies to within X hours vs which sit; which subjects trigger calendar holds; which clients the user CCs their team on. These become the judgment skills (`when-to-ping`, `escalation-policy`, `triage-inbox`).

**How to generate:**

1. Produce a candidate list with one-line descriptions and a confidence score. Format:
   ```
   1. generate-compliance-report (high) — Drafts a compliance report in user voice. References active project and last 3 reports for that client.
   2. prep-mizrahi-quarterly (high) — Prepares quarterly review brief: open items, recent threads, pending decisions.
   3. when-to-ping (medium) — Decides whether new inbound warrants notifying the user. Reads escalation patterns from style-profile + client priority.
   ...
   ```

2. **Ask the user to select** which to generate (multi-select). Do not generate without confirmation — generating skills the user doesn't want is noise pollution.

3. For each selected skill, write a `.skill`-format file (frontmatter + body) to `{vault}/.claude/skills/{skill-name}/SKILL.md`. The skill file MUST:
   - Reference the vault as memory: "Before any output, read `{vault}/CLAUDE.md`, then `{vault}/_meta/style-profile.md`, then relevant `{vault}/wiki/` pages."
   - List the specific entities/concepts/clients it covers (so the trigger description is precise).
   - Include the relevant page templates inline (so the skill is portable even if the templates move).
   - For judgment skills: explicitly state what triggers an escalation and what doesn't, with examples drawn from the user's actual extraction.

4. Update `CLAUDE.md` with a new section listing the generated skills, what each one does, and when to invoke each. Future agents discover their toolkit by reading this section.

5. Log every generated skill to `_meta/log.md` with the entities it was derived from. If the user later edits or deletes a skill, this trace explains where it came from.

**What NOT to generate:**

- Skills based on `confidence: low` entities. Wait until the entity is validated.
- Skills that duplicate generic capabilities (don't make `summarize-text` — that's not business-specific).
- More than 10 skills in the first pass. Beyond that, the user can't remember they exist, and CLAUDE.md gets noisy. Quality over quantity.
- Per-person skills unless the person is the *sole* contact for a high-value relationship. Per-client is usually the right granularity.

**Output:** a `.claude/skills/` directory with 5–10 skill files, plus an updated `CLAUDE.md` schema that knows about them. The user can run `claude` in the vault and immediately invoke any of them.



- `/raw/` is immutable after write. The agent never modifies raw files. If a source needs to change, write a correction note in `/wiki/synthesis/` and link from the affected pages.
- The agent owns `/wiki/` and `_meta/` entirely.
- Update `index.md` and `log.md` on every operation.
- Wikilinks must point to real files. If the agent mentions an entity that doesn't have a page yet, create a stub with `confidence: low` rather than leaving a broken link.
- Provenance is non-negotiable — every claim traces to a source path in `/raw/` or is marked `^[inferred]`.

## Failure modes & honest caveats

- **Thin sample:** if the user has <30 sent emails in the window, the map will be sparse. Produce it anyway, label it "preliminary", recommend re-running in 90 days.
- **Mixed languages:** detect per source. Multi-language users get per-language sections in style-profile and bilingual entity pages where the entity is referenced in both languages.
- **AI-assisted emails:** the user may have used Claude/GPT to write some sampled emails. The skill can't detect this. **Tell the user explicitly** at the end: "if you've been writing with an LLM, the style profile reflects the LLM as much as you. Flag any threads to exclude and I'll re-run."
- **Contradictions:** if sources disagree about a fact, the wiki page records both with provenance. The user resolves manually.
- **Private content leaking through:** the label-skip list is a hard filter, not a soft preference. If in doubt about a label, skip it. Better to under-extract than to write a wiki page sourced from a divorce-attorney email.
- **Drive doc bias:** Drive often contains template fragments, AI-generated drafts, and abandoned files. Weight Gmail and Calendar higher than Drive for entity confidence.

## Downstream — making the vault alive

Once the vault exists with both memory and generated skills, every future Claude Code or Codex session run in the vault directory will:

1. Read `CLAUDE.md` — the schema, including the list of available business-specific skills
2. Read `_meta/index.md` — the catalog
3. Read `_meta/overview.md` — the hub
4. Discover the generated skills in `.claude/skills/` and know when to use each
5. Drill into specific `/wiki/` pages only as the task requires

The bootstrap has done its job: there is now a memory layer the business can write to, and a skill layer the business runs on. Triggers (calendar webhooks, inbox arrival, manual invocation) wire into the generated skills. Content skills produce artifacts and write back to memory. Judgment skills decide when to wake the human.

This is the architecture that makes the difference between a notebook and an operating system for the business.

## Reference files

- `references/vault-conventions.md` — folder structure, frontmatter schemas, linking rules, CLAUDE.md template
- `references/extraction-recipes.md` — what to extract from each source, with examples
- `references/page-templates.md` — markdown templates for person / company / project / concept / synthesis / style-profile
