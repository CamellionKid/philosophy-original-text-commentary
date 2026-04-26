# Philosophy Original Text Commentary

An agent skill for turning philosophy source notes in an Obsidian `Raw` layer into close-reading commentary notes in a `Wiki` layer.

The workflow is designed for sentence-by-sentence or paragraph-by-paragraph commentary on primary philosophical texts. It emphasizes full-source coverage, provenance repair, concept-note hygiene, Obsidian-compatible Markdown, and explicit verification before a commentary is treated as complete.

## What It Does

This skill helps an AI agent:

- locate a philosophy source note in an Obsidian vault's Raw layer;
- read the full source text before writing commentary;
- build a coverage map by heading, page, margin number, section, or paragraph range;
- research the work using primary text, vault notes, and reliable academic references;
- create or update concept notes without duplicating existing concepts;
- write a Wiki-layer commentary note with visible original text and layered analysis;
- repair Raw-to-Wiki backlinks, source IDs, indexes, task notes, and daily logs;
- verify coverage, metadata, links, and Obsidian formatting before reporting completion.

## Who It Is For

This skill is most useful for:

- philosophy students doing close reading of original texts;
- researchers maintaining an Obsidian-based knowledge system;
- humanities writers who want structured commentary rather than loose summaries;
- AI-agent users who need a repeatable Raw-to-Wiki workflow for philosophy notes.

It is intentionally not a general philosophy Q&A skill. It should not be used for casual explanations, bibliography lookup, translation-only work, standalone concept cards, chapter summaries without close reading, or non-philosophy sources.

## Trigger Conditions

Use this skill only when both conditions are true:

1. The target is a philosophy original source note or Raw philosophy source.
2. The requested output is close commentary: `句读`, `逐句`, `逐段`, `原文疏解`, Raw-to-Wiki commentary, or a dedicated original-text commentary folder such as `52.03.05 原著句读`.

Example prompts:

```text
请对这篇 Raw 哲学原文做逐段句读，并写入 Wiki 层。
```

```text
Use the philosophy-original-text-commentary skill to compile this Schelling source note into a sentence commentary.
```

```text
把这篇原著摘录做 Raw-to-Wiki commentary，注意更新概念索引和来源索引。
```

## Repository Contents

```text
.
├── SKILL.md
└── references
    ├── completion-checklist.md
    ├── output-template.md
    ├── research-sources.md
    └── vault-context.md
```

- `SKILL.md` defines when to use the workflow and the full execution contract.
- `references/vault-context.md` documents expected vault routing, ID allocation, index updates, and write safety.
- `references/output-template.md` provides YAML, note, commentary-card, and concept-note templates.
- `references/research-sources.md` defines source priority and concept research standards.
- `references/completion-checklist.md` is the final verification checklist.

## Installation

Copy this directory into your agent skills folder, for example:

```bash
mkdir -p ~/.agents/skills
cp -R philosophy-original-text-commentary ~/.agents/skills/
```

If your agent runtime uses another skills directory, place the folder there and keep the internal structure unchanged.

## Configuration

Before using the skill, update `references/vault-context.md` for your own Obsidian vault:

- set `VAULT_ROOT` to your vault path;
- adapt the Raw, Wiki, concept, source index, task, and daily-log paths;
- adjust ID prefixes if your knowledge system does not use `SRC-PHI-XXXX` and `PHI-XXX`;
- remove or rename any folders that do not exist in your vault.

The templates assume an Obsidian knowledge system with:

- Raw source notes;
- Wiki or compiled notes;
- concept notes;
- source and concept indexes;
- daily log or task capture files.

You can still use the commentary method without this exact vault structure, but the routing and index-update instructions should be adapted first.

## Workflow Summary

1. Identify the Raw philosophy source and its bibliographic metadata.
2. Build a full-text coverage map.
3. Research the author, work, and key terms with reliable sources.
4. Search for existing concept notes before creating any new ones.
5. Write the commentary note in source order using `原文` and `句读` sections.
6. Repair provenance, backlinks, indexes, task entries, and daily logs.
7. Re-open the files and run the completion checklist.

## Design Principles

- Full coverage before completion: no selective reading of famous passages only.
- Original text remains visible enough for close reading.
- Commentary explains argumentative function, not just surface meaning.
- Claims must be grounded in the source text, existing notes, or verified references.
- Concept notes are enriched rather than duplicated.
- Raw source bodies are not rewritten.

## License

MIT License. See `LICENSE`.
