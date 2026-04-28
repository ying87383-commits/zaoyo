# LLM Wiki Obsidian Maintenance Playbook

Use this reference for non-trivial vault maintenance, raw-to-wiki compilation, and audits.

## Initialization Checklist

1. Identify the vault path.
2. Inspect current contents with a shallow file listing.
3. Preserve `.obsidian/`.
4. Copy `assets/seed-vault/` into the vault.
5. Resolve conflicts conservatively.
6. Verify the final tree includes `AGENTS.md`, `首页.md`, `_meta/`, `10-Raw/`, `20-Wiki/`, and `50-Concepts/`.
7. Tell the user the important files to open first.

## Raw-to-Wiki Compilation

Compilation means integrating sources into a living knowledge system, not summarizing files in isolation.

For each raw source:

- Capture the source title, URL, author, and date when available.
- Extract durable claims and definitions.
- Identify related existing pages.
- Update existing wiki/concept pages first.
- Create new pages only when the concept is likely to recur.
- Link synthesized claims to source notes.
- Add TODOs for uncertainty or missing evidence.

Recommended wiki page sections:

```markdown
---
type: wiki
status: active
created:
updated:
confidence:
sources:
---

# Title

## Core Idea

## Why It Matters

## Key Mechanisms

## Practical Use

## Related

## Sources

## Open Questions
```

Recommended concept page sections:

```markdown
---
type: concept
status: draft
created:
updated:
confidence:
sources:
---

# Concept

## Definition

## Why It Matters

## Common Misunderstandings

## Related

## Sources

## TODO
```

## Maintenance Log Entry

Append concise entries to `_meta/maintenance-log.md`:

```markdown
## YYYY-MM-DD Session title

- Processed sources:
- Updated pages:
- Created pages:
- Open questions:
- Next actions:
```

## Health Check Report Shape

When the user asks for a report first, use:

```markdown
# Vault Health Check

## Summary

## Findings

## Recommended Changes

## Pages to Merge

## Pages to Archive

## Missing Sources

## Next Actions
```

## Safety Rules

- Do not delete raw notes unless explicitly asked.
- Do not rewrite the user's voice in personal logs unless asked.
- Do not flatten all notes into one giant page.
- Do not create many tiny pages from one source unless those concepts are reusable.
- Do not hide uncertainty. Mark it.
- Prefer archiving over deletion.

