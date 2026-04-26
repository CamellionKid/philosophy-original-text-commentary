---
name: philosophy-original-text-commentary
description: Use only for Obsidian Raw-to-Wiki sentence or paragraph commentary on philosophy original source texts. Trigger when the request combines a philosophy original/Raw source with 句读, 逐句, 逐段, 原文疏解, Raw-to-Wiki commentary, or 52.03.05 原著句读. Do not use for ordinary philosophy Q&A, standalone concept cards, translation-only work, literature search, chapter summaries, archiving, or non-philosophy sources.
---

# 哲学原著句读

Use this skill to read a philosophy source text from an Obsidian `Raw` layer and compile a scholarly but explainable sentence/paragraph commentary into the matching `Wiki` layer.

Use it with `obsidian-cli` for vault search and verification, `obsidian-markdown` for frontmatter, wikilinks, callouts, and tables, and the local `knowledge-compiler` conventions for layer routing.

## Routing Boundaries

Use this skill only when both conditions hold:

1. The target is a philosophy original source or Raw philosophy source note.
2. The requested output is sentence/paragraph commentary: `句读`, `逐句`, `逐段`, `原文疏解`, Raw-to-Wiki commentary, or `52.03.05 原著句读`.

Do not use this skill for ordinary philosophy Q&A, bibliography lookup, chapter summaries without close reading, translation-only work, standalone concept cards, archival placement, or non-philosophy source compilation.

Precedence:

- Translation-only work uses `knowledge-compiler` plus `baoyu-translate` when relevant.
- Archive or placement-only work uses `darren-archive`.
- Ordinary concept-card creation uses the existing concept workflow, not this full-commentary workflow.
- If `knowledge-rwo` is referenced by vault docs but unavailable locally, fall back to `knowledge-compiler` for 51-60 layer routing and record that fallback in the final note or response.

## Core Contract

- Read the full Raw source before treating the commentary as complete.
- Do not skip, summarize away, silently omit, or selectively read only famous passages.
- Chunk long texts when needed, but keep a coverage map by heading, section, page, Bekker/Stephanus/standard number, margin number, or paragraph range.
- Do not rewrite the Raw body. Only repair or add Raw YAML metadata for provenance and backlinks.
- Write for a humanities master's student with philosophy training: academically usable, conceptually precise, and explainable without flattening the original argument.
- Never invent citations, page numbers, source claims, concept histories, or scholarly disputes.

## Read References

- Read `references/vault-context.md` before any vault write or index update.
- Read `references/output-template.md` before writing Raw YAML, Wiki YAML, or commentary cards.
- Read `references/research-sources.md` before external research or concept-note work.
- Read `references/completion-checklist.md` at the end of every full run and execute the checklist before reporting completion.

## Workflow

1. Identify the source text.
   - Locate the Raw philosophy note.
   - Read frontmatter and infer work title, author, translator, language, edition, chapter or section, and standard references where available.
   - If the work cannot be identified from the note or nearby context, ask for the missing bibliographic fact before writing.
2. Build the full-text coverage map.
   - List all source headings, sections, page or margin ranges, and paragraphs that must be read.
   - For long texts, process chunks in order and record the covered range for each chunk.
   - Keep unprocessed ranges visible until they are completed.
3. Research the work and author.
   - Use the Raw text, existing Vault notes, and authoritative external sources.
   - Record only verified research context in the Wiki YAML `research_context`.
4. Handle concepts before finalizing commentary.
   - Search existing concept notes and indexes for each central philosophical term in Chinese, English, original language, and common aliases.
   - If a concept exists, update it in author/work mode instead of creating a duplicate.
   - If it does not exist and is central to the passage, create the next `PHI-XXX` concept note and update indexes.
5. Write the commentary note.
   - Put it under `52.03.05 原著句读`.
   - Use the two-layer `原文` plus `句读` structure.
   - Wrap commentary in Obsidian callout cards.
6. Repair provenance and indexes.
   - Add or update Raw YAML metadata and the Raw-Wiki backlink.
   - Add the Wiki-to-Raw `source` backlink.
   - Update philosophy source and concept indexes, global `All-Sources.md` for new or repaired Raw provenance, global `All-Concepts.md` when concepts are created or materially enriched, `60 Global Task Doc.md`, and today's Daily Log.
7. Verify.
   - Re-open Raw and Wiki files.
   - Run the completion checklist.
   - Fix any coverage, metadata, format, or concept-index gaps before reporting success.

## Commentary Standard

- Keep the original text visible enough for close reading.
- Explain how the sentence works, not just what it says.
- Prefer layered analysis: first identify the claim, then the conceptual distinction, then the argument movement, then the philosophical consequence.
- Use tables only for real contrasts such as nature/art, subject/object, conscious/unconscious, finite/infinite, freedom/necessity.
- Link only to concept notes that exist or that you have created in the same run.
- When a term is uncertain, mark the uncertainty and its source, do not hide it.

## Stop And Ask

Ask before continuing only when the Raw note does not identify the source work, when multiple works/editions are plausible and the choice changes the commentary, or when the user asks for a partial commentary that conflicts with the full-text coverage requirement. Otherwise, proceed and document assumptions in YAML or a short note section.
