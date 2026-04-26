# Completion Checklist

Load and execute this checklist before reporting that a philosophy sentence-commentary run is complete.

## 1. Raw YAML

- [ ] Raw body content was not rewritten.
- [ ] Existing bibliographic metadata was preserved.
- [ ] `source_id` exists and matches the Wiki note and indexes.
- [ ] `reviewed` is set to today's date.
- [ ] `status: compiled` is present when the commentary is complete.
- [ ] `wiki_sentence_commentary` points to the Wiki commentary note.
- [ ] `related` includes the Wiki commentary note without duplicate stale links.
- [ ] Tags include `kb/layer/raw` and `kb/domain/philosophy` where appropriate.

## 2. Full-Text Coverage

- [ ] A coverage map exists in the Wiki YAML or reading guide.
- [ ] All Raw headings, sections, margin/page ranges, or paragraphs were read.
- [ ] Every chunk range has been processed or explicitly marked as not yet complete.
- [ ] No passage was silently skipped because it was difficult, repetitive, or less famous.
- [ ] `coverage.completed: true` is set only when the full source is covered.

## 3. Commentary Completeness

- [ ] Each key passage has both `原文` and `句读`.
- [ ] Long passages are split by argument movement, not arbitrary length.
- [ ] Each commentary card uses `句读解析：[核心标题]`.
- [ ] The card has layered analysis such as `第一层`, `第二层`, and `句读要点：`.
- [ ] Tables are used only where comparison or polarity makes them useful.
- [ ] The commentary explains the sentence's function in the argument, not only its surface meaning.

## 4. Scholarly Reliability

- [ ] Major claims are grounded in the Raw text, author system, Vault notes, or verified external sources.
- [ ] Technical terms include original language or translation variants when relevant.
- [ ] Primary and secondary evidence are not blurred together.
- [ ] Unverified claims are marked `待核验`.
- [ ] No source, page number, controversy, or scholarly consensus was invented.

## 5. Concept Handling

- [ ] Existing concept notes and concept indexes were searched before creating anything.
- [ ] Existing concepts were enriched by author/work section instead of duplicated.
- [ ] New concepts use the next unused `PHI-XXX` ID.
- [ ] New or enriched concepts include source evidence linking back to the commentary.
- [ ] `Philosophy-Concepts.md` was updated when concept notes changed.
- [ ] Global `All-Concepts.md` was updated when a durable concept was created or materially enriched.

## 6. Obsidian Format

- [ ] YAML parses as plain frontmatter.
- [ ] Wikilinks point to existing notes or notes created in this run.
- [ ] Callout cards use valid Obsidian syntax.
- [ ] Tables render as Markdown tables.
- [ ] File paths follow the vault's numbered folder structure.
- [ ] `obsidian-cli` was used for search/read-back when available; otherwise `rg` and direct file reads were used.

## 7. Index And Task Sync

- [ ] `Philosophy-Sources.md` contains or updates the sentence-commentary row.
- [ ] `Philosophy-Concepts.md` reflects concept changes.
- [ ] Global concept/source indexes were updated when required.
- [ ] `60 Global Task Doc.md` has a compact reading task for newly created notes.
- [ ] Today's Daily Log has a compact link entry for the new or updated commentary.

## 8. Final Review

- [ ] The commentary is suitable for a philosophy-trained humanities master's reader.
- [ ] It is more than a summary: it reconstructs claims, distinctions, argument movement, and consequences.
- [ ] It is explainable without becoming shallow.
- [ ] The final response states what was created or updated and any remaining gaps.
