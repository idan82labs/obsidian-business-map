# Extraction recipes

How to extract structured entities from each source type. Use these as the actual extraction prompts during Phase 2.

## General extraction principle

For each raw source file, produce a JSON object with the schema below. Merge across all sources at the end. Then convert to markdown pages.

```json
{
  "source_path": "raw/emails/2024-03-12-mizrahi-kickoff.md",
  "people": [
    {"name": "Dan Cohen", "aliases": ["Dan"], "role": "CFO", "company": "Mizrahi Bank", "evidence": "signature block + addressed-to"}
  ],
  "companies": [
    {"name": "Mizrahi Bank", "aliases": ["Mizrahi", "MZTF"], "relationship_hint": "client", "evidence": "domain mizrahi-bank.co.il + paying party"}
  ],
  "projects": [
    {"name": "Compliance Reporting Pipeline", "status_hint": "kickoff", "evidence": "subject line + body"}
  ],
  "concepts": [
    {"name": "FastAPI", "category": "tool", "evidence": "mentioned as proposed stack"},
    {"name": "Special Transactions Compliance", "category": "domain", "evidence": "primary subject"}
  ]
}
```

Every extraction includes evidence so the merge step can resolve duplicates and contradictions.

---

## Gmail (sent folder)

### What to pull
- Last 90 days of *sent* emails only (not received — sent reveals the user's network and voice)
- Exclude: auto-generated, calendar invites, receipts, anything in labels matching `legal|medical|finance|personal|hr|private` (case-insensitive)

### Per-email extraction prompt

```
Given this sent email, extract:

PEOPLE:
- Every recipient (To, Cc) — name + email domain
- Every named person mentioned in the body who isn't a recipient
- For each: role if inferable (from signature, prior mentions, job title), company if inferable

COMPANIES:
- Recipient domains (derive company from domain) — skip generic providers (gmail.com, hotmail.com)
- Companies named in body
- For each: relationship hint based on email tone (formal+invoice-related → likely client; casual+collaborative → likely partner or vendor)

PROJECTS:
- Named projects in subject or body
- Recurring threads (multiple emails on same topic over time) — extract project name from thread subject
- Status hints from language: "kickoff", "wrapping up", "blocked on", "shipped", "paused"

CONCEPTS:
- Tools, technologies, deliverable types mentioned repeatedly
- Process names ("weekly report", "monthly close", "quarterly review")
- Domain terms (regulatory frameworks, methodologies, industry-specific terms)

For each item: include a short evidence quote (under 15 words) from the source.

Skip:
- Items mentioned once and incidentally
- Generic concepts (e.g. "email", "meeting") with no domain specificity
```

### Voice patterns to extract (for style-profile)
- Greeting style (greeting + name | "Hi" + name | name only | none | Hebrew equivalent)
- Sign-off style (full name | first name only | "Best" + name | "Thanks" | Hebrew | none)
- Average length per email type (cold send, reply to client, reply to team, follow-up)
- Recurring opening phrases (appear in 3+ emails)
- Recurring closing phrases (appear in 3+ emails)
- Formality level (1=very casual, 5=very formal) — judge by contractions, sentence length, presence/absence of small talk
- Punctuation tics (em-dashes, ellipses, all-lowercase, exclamation frequency)
- Per language if multilingual

---

## Google Calendar

### What to pull
- Last 90 days of events the user *organized* (not just attended). Filter: organizer email == user email.
- Skip recurring events that have happened more than 4 times (they're templates, not signal). Note them separately in the style profile as "recurring meeting patterns".

### Per-event extraction prompt

```
Given this calendar event, extract:

PEOPLE:
- Attendees (exclude the user themselves)
- For each: company from email domain, role if inferable from event title or description

COMPANIES:
- Companies represented by attendees (derive from email domain)
- Companies named in the title or description

PROJECTS:
- Project name if explicitly in title (common patterns: "{Client} - {Project}", "{Project} kickoff", "{Project} review")
- Match against project names already extracted from emails — same project across sources

CONCEPTS:
- Meeting type ("kickoff", "review", "demo", "intro", "1:1") — these become process concepts
- Recurring meeting names — these are processes (e.g. "Weekly compliance sync")

For each: evidence from the event title, description, or attendee list.
```

### Meeting style patterns (for style-profile)
- Title format conventions: "{Client} – {Topic}" vs "Meeting with X" vs "Sync" vs Hebrew patterns
- Default duration: most common length across sample
- Description usage: % of events with agenda vs. empty
- Buffer behavior: do they leave gaps between meetings (gaps >15 min between back-to-back events on same day)
- Most frequent attendees (top 5 — these are the inner circle)

---

## Google Drive

### What to pull
- Last 20 docs the user authored or substantially edited (excludes drive-wide read-only viewing)
- Skip: spreadsheets, decks, anything <100 words
- Prioritize: proposals, reports, SOWs, memos, scopes-of-work

### Per-doc extraction prompt

```
Given this document, extract:

PEOPLE:
- Named people in the doc (author byline, "prepared for", attendees, signatories)
- For each: role if stated in the doc

COMPANIES:
- Client company (usually in header or "prepared for")
- Vendors / subcontractors mentioned
- Competitors named (extract as company with relationship_hint: "competitor")

PROJECTS:
- The project this doc is about (usually the doc title or first section heading)
- Related projects mentioned

CONCEPTS:
- Deliverable types (the doc type itself becomes a concept: "Proposal", "SOW", "Inspection Report")
- Methodologies, frameworks, technical approaches mentioned
- Tools / technologies named

For each: evidence quote under 15 words.

Document type classification:
- "proposal" if it has pricing or scope-of-work language
- "report" if it summarizes completed work
- "memo" if it's internal communication or analysis
- "scope" if it defines deliverables and timelines
- "note" if it's freeform working notes
```

### Document style patterns (for style-profile)
- Heading depth (flat, 2-level, nested)
- Prose vs. lists ratio
- Opening pattern (TL;DR / context paragraph / straight into the work)
- Closing pattern (next steps / questions / blank)
- Voice difference vs. email (more formal? same? less?)
- Proposal-specific patterns if 2+ proposals found:
  - Section order
  - How pricing is presented (table / inline / appendix)
  - Hedging vs. confident claims
  - Length norms

---

## Merge & dedupe (after per-source extraction)

After extracting from all sources, merge:

1. **People merge:** group by `name` (canonical form) + `email_domain`. If two extractions have similar names (e.g. "Dan" and "Dan Cohen") and overlap in source threads → merge to the longer form, add shorter as alias. If similar names but no source overlap → keep separate with a `^[ambiguous]` note in log.md for user review.

2. **Company merge:** group by `name` + `domain`. Aliases get collected. Pick the most-common form as canonical.

3. **Project merge:** group by `name` + people involvement overlap. If two projects share >50% of people and have similar names → merge. Otherwise keep separate.

4. **Concept merge:** stricter — concepts only merge on exact name match (case-insensitive). "FastAPI" and "Fast API" merge; "FastAPI" and "Python" don't.

5. **Confidence assignment:**
   - `high` — 3+ source mentions, no contradictions, recent activity (last 30 days)
   - `medium` — 2+ source mentions or 1 strong source (e.g. signed proposal), or older but consistent
   - `low` — single mention, ambiguous evidence, or stale (>180 days with no recent activity)

6. **Log every merge decision** to `_meta/log.md`. The user should be able to audit later.

## What NOT to extract

- Demographics, beliefs, relationships beyond professional
- Health, legal, financial details about third parties
- Anything sourced from labels matching the skip list (legal, medical, finance, personal, hr, private)
- Family members (unless they appear as professional contacts — rare)
- One-off names that appear in a forwarded email but aren't the actual correspondent

When in doubt, skip. Under-extraction is recoverable; a wiki page leaking sensitive third-party data is not.
