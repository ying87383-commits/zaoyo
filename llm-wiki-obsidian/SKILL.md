---
name: llm-wiki-obsidian
description: Build, initialize, and maintain Obsidian vaults as LLM Wiki knowledge bases. Use when the user asks to create an AI-assisted personal knowledge management system, initialize an Obsidian vault, set up a Karpathy-style LLM Wiki workflow, organize raw notes into wiki pages, compile raw materials into evergreen Markdown knowledge pages, add Obsidian wikilinks/YAML properties/templates, create agent rules for a vault, run a vault health check, or generate weekly knowledge reviews.
---

# LLM Wiki Obsidian

Use this skill to turn an Obsidian vault into a local-first LLM Wiki: raw sources are preserved, agent-assisted synthesis is written into durable wiki pages, and the vault remains readable, linked, and maintainable.

## Core Model

Use this mental model for every task:

```text
00-Inbox/ -> 10-Raw/ -> 20-Wiki/ + 50-Concepts/ -> review/maintenance
```

- `00-Inbox/`: unsorted capture.
- `10-Raw/`: original sources and raw notes; preserve by default.
- `20-Wiki/`: synthesized evergreen knowledge pages.
- `50-Concepts/`: compact concept cards.
- `_meta/`: rules, templates, health checks, reference projects, maintenance logs.

## Initialize a Vault

When the user asks to create or initialize an Obsidian LLM Wiki:

1. Confirm or infer the vault path. If the path does not exist, create it only when the user clearly requested a new vault.
2. Inspect existing files before editing. Preserve `.obsidian/` and user-created notes.
3. Copy the seed vault from `assets/seed-vault/` into the target vault.
4. Do not overwrite meaningful user files without reading them first. If a seed file conflicts with a user file, merge conservatively or ask.
5. Report the created directories and important entry files.

The bundled seed vault contains:

```text
AGENTS.md
首页.md
00-Inbox/
10-Raw/
20-Wiki/
30-Projects/
40-People/
50-Concepts/
60-Reading/
70-Logs/
90-Archive/
_meta/
```

Use shell copy commands or file edits appropriate to the environment. If copying is not possible, recreate the same structure manually from `assets/seed-vault/`.

## Required Vault Rules

Ensure the target vault has an `AGENTS.md` that tells future agents:

- Preserve raw sources in `10-Raw/`.
- Separate original material from synthesized knowledge.
- Prefer Obsidian wikilinks, for example `[[LLM Wiki 工作流]]`.
- Link important synthesized claims back to source notes.
- Mark uncertainty with `confidence: low` or TODO.
- Update `_meta/maintenance-log.md` after meaningful maintenance.
- Report large cleanup plans before moving, merging, or archiving many notes.

## Ingest Raw Material

When asked to ingest, compile, or organize new material:

1. Read `AGENTS.md` and `_meta/llm-wiki-principles.md` if they exist.
2. Scan `00-Inbox/` and `10-Raw/` for relevant or recently changed notes.
3. Identify durable concepts, claims, contradictions, examples, and action items.
4. Update existing `20-Wiki/` and `50-Concepts/` pages before creating new ones.
5. Create new pages only for stable concepts or themes that deserve reuse.
6. Add wikilinks among sources, concepts, projects, people, and wiki pages.
7. Preserve source notes and add source links from synthesized pages.
8. Record the maintenance session in `_meta/maintenance-log.md`.

Do not merely summarize one document. Compile it into the existing knowledge structure.

## Query the Vault

When answering questions from the vault:

1. Search broadly across `20-Wiki/`, `50-Concepts/`, `60-Reading/`, `70-Logs/`, and `10-Raw/`.
2. Distinguish sourced claims from inferred synthesis.
3. Cite relevant local notes by wikilink or file path.
4. Mention missing evidence, weakly sourced claims, or unresolved questions.

## Health Check

When asked to audit or review the vault:

Check for:

- Unprocessed `00-Inbox/` items.
- Raw sources not linked from any wiki/concept page.
- Orphan pages with no useful inbound or outbound links.
- Duplicate concepts with different names.
- Long pages that should be split.
- Tiny pages that should be merged.
- Important claims without sources.
- Broken or suspicious wikilinks.
- Stale projects that should be archived.

For broad changes, report findings first. Modify only after the user approves or when the request clearly asks you to clean up.

## Markdown Conventions

Use Obsidian-friendly Markdown:

- Wikilinks: `[[Page Name]]` or `[[path/Page Name|display text]]`.
- External links: `[label](https://example.com)`.
- Tasks: `- [ ] task` and `- [x] done`.
- YAML properties for typed notes.
- Code fences with language labels, for example ` ```text `.

Prefer readable filenames. Keep directory prefixes stable.

## References

For detailed operational guidance, read `references/maintenance-playbook.md` when performing maintenance, health checks, or raw-to-wiki compilation.

