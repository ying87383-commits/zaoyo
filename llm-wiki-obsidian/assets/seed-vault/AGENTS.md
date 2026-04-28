# Obsidian Agent Rules

This vault is maintained as a local-first LLM Wiki for long-term knowledge work.

## Core Principles

- Preserve source material. Do not delete or rewrite files in `10-Raw/` unless explicitly asked.
- Separate raw input from synthesized knowledge. Raw notes go in `10-Raw/`; durable knowledge goes in `20-Wiki/`, `50-Concepts/`, or project folders.
- Prefer Obsidian wikilinks such as `[[LLM Wiki]]` over plain repeated names.
- Every important claim synthesized from source material should cite or link back to its source note.
- Keep notes atomic enough to be reusable, but not so small that they become fragments without context.
- Mark uncertainty directly in the note with `confidence: low` or a visible TODO.
- Update `_meta/maintenance-log.md` after each meaningful maintenance session.

## Directory Intent

- `00-Inbox/`: Temporary capture. Sort these notes before they become permanent.
- `10-Raw/`: Original materials, excerpts, transcripts, reading dumps, meeting notes, and copied context.
- `20-Wiki/`: Compiled evergreen knowledge pages.
- `30-Projects/`: Active projects, project decisions, implementation notes, and retrospectives.
- `40-People/`: People, authors, researchers, collaborators, and their ideas.
- `50-Concepts/`: Stable concept cards and definitions.
- `60-Reading/`: Reading notes for articles, papers, books, podcasts, and videos.
- `70-Logs/`: Daily, weekly, and session logs.
- `90-Archive/`: Inactive material that should remain available.
- `_meta/`: Operating rules, index pages, maintenance records, templates, and vault health reports.

## Agent Workflow

When asked to ingest new material:

1. Scan `10-Raw/` for new or changed notes.
2. Identify durable concepts, claims, examples, contradictions, and action items.
3. Merge updates into existing notes where possible.
4. Create new notes only when the idea deserves its own durable page.
5. Add wikilinks both to source notes and related concept pages.
6. Record the session in `_meta/maintenance-log.md`.

When asked to query the vault:

1. Search broadly before answering.
2. Cite the most relevant notes by wikilink.
3. Distinguish between sourced claims, inferred synthesis, and personal interpretation.
4. Point out missing evidence or weak areas when relevant.

When asked to clean up the vault:

1. Report proposed changes first if the edit is large.
2. Avoid deleting notes by default.
3. Prefer merging, redirecting, or archiving over removal.
4. Keep filenames readable and stable.

