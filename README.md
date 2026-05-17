# obsidian-business-map

One-shot bootstrap of an Obsidian vault that maps your business — clients, projects, people, recurring topics, and personal communication style — by extracting entities from Gmail, Calendar, and Drive into a [Karpathy LLM Wiki](https://github.com/karpathy/llm-wiki) pattern. Also generates business-specific skills derived from the vault.

The output: a navigable graph in Obsidian's graph view where every node is a person, company, project, or concept; every edge is a real reference from your actual work history. Plus a CLAUDE.md schema that makes future Claude Code / Codex sessions inherit the rules of the vault.

---

## Install (in Claude Code)

Two slash commands:

```
/plugin marketplace add idan82labs/obsidian-business-map
/plugin install obsidian-business-map@82labs
```

That's it. Claude Code will install the skill into `~/.claude/skills/obsidian-business-map/` (or `.claude/skills/` if you choose project scope).

## Run it

Once installed, just tell Claude what you want:

```
bootstrap my business vault
```

or

```
map out my business into Obsidian
```

The skill will:

1. **Pre-flight** — check that you have Gmail, Calendar, and Drive MCPs connected, and ask for your vault path.
2. **Pull raw sources** — last 90 days of sent emails, organized calendar events, authored docs.
3. **Extract entities** — people, companies, projects, recurring concepts. Cross-source merge with confidence levels.
4. **Write the wiki** — one markdown file per entity, cross-linked with `[[wikilinks]]`. This is what Obsidian's graph view renders.
5. **Build the hub** — `_meta/overview.md` as the entry point, `_meta/index.md` as the catalog, `_meta/style-profile.md` as your communication style.
6. **Generate the schema** — `CLAUDE.md` at the vault root that tells every future agent how to read and maintain the vault.
7. **Generate business-specific skills** — analyzes your vault and proposes 5–10 skills tailored to your actual clients, projects, and patterns. You pick which to generate.
8. **Validate** — shows you specific extractions and asks if anything is wrong before finalizing.

ETA: 10–15 minutes the first run, depending on how much history is in your accounts.

## Prerequisites

- Claude Code (or Codex with skill support)
- MCPs connected: **Gmail** and **Google Calendar** (required), **Google Drive** (strongly recommended)
- ≥30 sent emails in the last 90 days for a useful sample (fewer = sparse map, still works but labeled "preliminary")
- An Obsidian vault path (the skill creates one if you don't have one)

## What you get

```
{vault}/
├── raw/                      # immutable source dumps
│   ├── emails/
│   ├── calendar/
│   └── docs/
├── wiki/                     # entity pages, cross-linked
│   ├── people/
│   ├── companies/
│   ├── projects/
│   ├── concepts/
│   └── synthesis/
├── _meta/
│   ├── overview.md           # the hub — your business at a glance
│   ├── index.md              # machine-readable catalog
│   ├── style-profile.md      # how you write
│   └── log.md
├── .claude/skills/           # business-specific generated skills
└── CLAUDE.md                 # schema for future agents
```

Open the vault in Obsidian, run **Graph View** (`Cmd/Ctrl+G`), and you'll see your business as a network.

## Design philosophy

This skill follows Andrej Karpathy's [LLM Wiki pattern](https://github.com/karpathy/llm-wiki) and extends it:

- **Three layers, separated:** raw sources (immutable), wiki (LLM-generated entity pages), schema (rules the next agent reads first).
- **One file per entity.** Filename = canonical name. Forces deduplication.
- **Every mention is a `[[wikilink]]`.** No exceptions. That's how the graph builds.
- **Provenance is non-negotiable.** Every claim traces to a source path or is marked `^[inferred]`. Contradictions are noted, not silently resolved.
- **Meta-skill, not just a vault-builder.** It produces both memory *and* skills derived from that memory.

## Honest caveats

- First-run entity merge is imperfect. Plan to spend 15–20 min after bootstrap reviewing `_meta/log.md` and fixing obvious wrong calls.
- 90-day window is opinionated. People with longer sales cycles will want 180+ days — see Phase 1 in the SKILL.md.
- If you've been writing emails with an LLM lately, the extracted style profile reflects the LLM as much as you. The skill calls this out at the end.
- Sensitive labels (`legal`, `medical`, `finance`, `personal`, `hr`, `private`) are hard-filtered. If in doubt about a label, the skill skips it. Better to under-extract than to leak third-party data.

## License

MIT. See [LICENSE](./LICENSE).

## Author

[82Labs](https://82labs.com) — Idan Tal
