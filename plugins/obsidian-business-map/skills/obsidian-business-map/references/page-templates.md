# Page templates

Markdown templates for each entity type. Use these verbatim — frontmatter fields are read by future agents.

## Person — `wiki/people/{Name}.md`

```markdown
---
type: person
created: {ISO date}
aliases: [{alt names if any}]
role: {title if known, else "unknown"}
company: "[[{Company}]]"          # or null if independent
relationship: {client | vendor | partner | prospect | internal | unknown}
languages: [{language codes}]
first_seen: {ISO date}
last_seen: {ISO date}
interaction_count: {N}
confidence: {high | medium | low}
sources:
  - {path/to/raw/file.md}
---

# {Name}

## Role & company
{One sentence. Linked.} ^[evidence: source]

## How they show up in the business
{2–3 sentences about what work involves this person. Linked.}

## Communication patterns
- Primary channel: {email | calendar | both}
- Language(s) used: {list}
- Tone: {formal | semi-formal | casual} ^[inferred from N emails]
- Response cadence: {fast | slow | variable | unknown}

## Recent interactions
- {YYYY-MM-DD}: {one-line summary} — [[{Project if applicable}]]
- ...

## Related
- Company: [[{Company}]]
- Projects: [[{P1}]], [[{P2}]]
- Recurring topics: [[{C1}]]

## Notes
{Any other extracted facts, with provenance.}
```

---

## Company — `wiki/companies/{Name}.md`

```markdown
---
type: company
created: {ISO date}
aliases: []
relationship: {client | vendor | partner | prospect | competitor}
industry: {if known}
people: ["[[{Person 1}]]", "[[{Person 2}]]"]
active_projects: ["[[{Project}]]"]
languages: [{codes}]
first_seen: {ISO date}
last_seen: {ISO date}
confidence: {level}
sources: [...]
---

# {Name}

## What they do
{One sentence. ^[inferred if not stated explicitly anywhere]}

## How we work together
{Relationship summary. What kind of engagement, scope, history.}

## People
- [[{Person 1}]] — {role}
- [[{Person 2}]] — {role}

## Projects
### Active
- [[{Project A}]] — {one line, status}

### Completed
- [[{Project B}]] — {one line, ended {date}}

## Working patterns
- Primary contact: [[{Person}]]
- Typical engagement length: {extracted from project durations}
- Communication: {channels, languages, formality}
- Recurring deliverables: [[{Concept}]]

## Notes
{Other facts with provenance.}
```

---

## Project — `wiki/projects/{Name}.md`

```markdown
---
type: project
created: {ISO date}
status: {active | paused | completed | unknown}
client: "[[{Company}]]"          # or null if internal
people: ["[[{Person 1}]]"]
concepts: ["[[{Tool}]]", "[[{Methodology}]]"]
started: {ISO date}
last_activity: {ISO date}
confidence: {level}
sources: [...]
---

# {Name}

## What this project is
{One paragraph. What's being delivered, for whom, why it matters.}

## Status
{active | paused | completed} as of {date}. ^[evidence]

## Team
- Client side: [[{Person}]] ({role})
- Vendor side: {if applicable}
- Internal: {if applicable}

## Approach / stack
{Tools and methods used. Linked concepts.}
- [[{Tool 1}]]
- [[{Tool 2}]]

## Timeline
- Started: {date} ^[evidence]
- Key milestones:
  - {date}: {what happened}
- Last activity: {date}

## Deliverables
- [[{Deliverable type 1}]]
- [[{Deliverable type 2}]]

## Open questions / unknowns
{Things the extraction couldn't determine. Useful for the user to fill in.}

## Notes
{Other facts with provenance.}
```

---

## Concept — `wiki/concepts/{Topic}.md`

```markdown
---
type: concept
created: {ISO date}
category: {process | deliverable | tool | domain | methodology | other}
related_projects: ["[[{Project}]]"]
related_people: ["[[{Person}]]"]
confidence: {level}
sources: [...]
---

# {Topic}

## Definition
{One sentence. What is this thing in the user's business context.}

## Where it appears
{2–3 sentences about how this concept shows up across the user's work.}

## Related projects
- [[{Project}]] — {how it relates}

## Related people
- [[{Person}]] — {how they relate to this concept}

## Notes
{Patterns, gotchas, recurring details with provenance.}
```

---

## Synthesis — `wiki/synthesis/{Topic}.md`

For cross-cutting maps, retrospectives, corrections, how-tos. The agent writes these when patterns emerge across multiple entities or when the user asks for synthesis.

```markdown
---
type: synthesis
created: {ISO date}
covers: ["[[{Entity 1}]]", "[[{Entity 2}]]"]
purpose: {comparison | retrospective | correction | how-to | analysis}
confidence: {level}
sources: [...]
---

# {Title}

## What this covers
{One paragraph framing the synthesis.}

## Body
{The actual content. Heavily linked.}

## Sources
{Links to the entity pages this draws from.}
```

---

## Overview — `_meta/overview.md`

The hub. The first thing a human opens.

```markdown
---
type: overview
generated: {ISO datetime}
last_updated: {ISO datetime}
---

# {User's business name or description}

Bootstrapped {date} from {N emails, N events, N docs}.

## What this business does
{One paragraph. Combines user's input with extracted patterns. Honest about confidence.}

## Active clients
- [[{Company A}]] — {one line, last interaction date}
- [[{Company B}]] — ...

## Active projects
- [[{Project X}]] ({status}) — {one line, client}
- [[{Project Y}]] ({status}) — ...

## Key people
{Top 10 by interaction frequency, linked, with one-line context}

## Recurring processes & deliverables
- [[{Concept 1}]] — {one line}
- [[{Concept 2}]] — ...

## How the operator writes
See [[style-profile]].

## Vault map
- People → `wiki/people/`
- Companies → `wiki/companies/`
- Projects → `wiki/projects/`
- Concepts → `wiki/concepts/`
- Synthesis → `wiki/synthesis/`

## Open questions
{Things the bootstrap couldn't determine — useful for the user to answer manually.}
```

---

## Style profile — `_meta/style-profile.md`

```markdown
---
type: style-profile
generated: {ISO datetime}
sample:
  emails: {N}
  events: {N}
  docs: {N}
languages: [{codes}]
confidence: {high | medium | low based on sample size}
---

# Communication style profile — {User name}

## TL;DR voice
{2–3 plain sentences. Concrete. Example: "Direct, terse, skeptical of hype. Opens replies without greeting when the contact is known. Signs off with first name only in 80% of cases."}

## Email patterns

### {Language 1, e.g. English}
**Length distribution:** {% short / medium / long}
**Greeting:** {pattern} — used in {N}% of emails
**Sign-off:** {pattern}
**Formality (1–5):** {N}
**Recurring phrases (verbatim, used 3+ times):**
- "{phrase 1}"
- "{phrase 2}"
**Punctuation tics:** {em-dashes / ellipses / lowercase / etc.}
**By audience:**
- To clients: {tone shift}
- To team / internal: {tone shift}
- Cold sends: {tone shift}

### {Language 2 if multilingual}
{same shape}

## Meeting patterns
- Title convention: {pattern}
- Default duration: {N min}
- Agenda in description: {yes / sometimes / never}
- Buffer behavior: {description}

## Document patterns
- Heading style: {flat / 2-level / nested}
- Prose vs. lists: {ratio}
- Opening pattern: {TL;DR / context / straight in}
- Closing pattern: {next steps / questions / nothing}

## Proposal skeleton (if extracted)
{Section order with rough word counts per section}

## Phrases to use
{10–20 verbatim phrases the user actually uses}

## Phrases to AVOID
Generic LLM-speak the user has never produced. Hard rule for downstream agents.
- "I hope this email finds you well"
- "Just wanted to circle back"
- "Let's touch base"
- "Per my last email"
- {add anything observed in sources where the user does NOT use these but they're common defaults}

## Open questions
{Things the extraction couldn't determine. User should fill in manually.}

---

*This profile is a draft. Edit it directly — you own the source of truth. Downstream agents read this file when writing in your voice.*
```

---

## Stub template (for low-confidence entities)

When an entity is mentioned but evidence is thin, create a stub rather than skipping:

```markdown
---
type: {person | company | project | concept}
created: {ISO date}
confidence: low
sources: [{single source path}]
status: stub
---

# {Name}

Mentioned in {source} but evidence is thin. ^[Stub created during bootstrap — user review needed.]

{One line of context if any.}
```

This keeps the graph complete (no broken links) and gives the user a clear list of things to review.
