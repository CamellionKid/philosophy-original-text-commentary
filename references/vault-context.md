# Vault Context

Use this file before writing to the configured `51-60 知识编译系统（Vault）` or equivalent Obsidian knowledge-compilation vault.

## Vault Root

Set `VAULT_ROOT` to the user's Obsidian vault root before running this skill.

Example:

```text
VAULT_ROOT=/path/to/your/obsidian/vault
```

## Canonical Philosophy Paths

- Raw philosophy root: `51 原始资料（Raw）/51.03 哲学（Philosophy）`
- Raw papers: `51 原始资料（Raw）/51.03 哲学（Philosophy）/51.03.01 论文文献（Papers）`
- Raw web: `51 原始资料（Raw）/51.03 哲学（Philosophy）/51.03.02 网页摘录（Web）`
- Raw analysis: `51 原始资料（Raw）/51.03 哲学（Philosophy）/51.03.03 分析与综述（Analysis）`
- Wiki philosophy root: `52 编译产物（Wiki）/52.03 哲学（Philosophy）`
- Sentence commentary: `52 编译产物（Wiki）/52.03 哲学（Philosophy）/52.03.05 原著句读`
- Concept notes: `52 编译产物（Wiki）/52.03 哲学（Philosophy）/52.03.02 概念（Concepts）`
- Philosophy sources index: `52 编译产物（Wiki）/52.03 哲学（Philosophy）/52.03.01 索引（Indexes）/Philosophy-Sources.md`
- Philosophy concepts index: `52 编译产物（Wiki）/52.03 哲学（Philosophy）/52.03.01 索引（Indexes）/Philosophy-Concepts.md`
- Global sources index: `52 编译产物（Wiki）/- 52.00 Wiki ALL/All-Sources.md`
- Global concepts index: `52 编译产物（Wiki）/- 52.00 Wiki ALL/All-Concepts.md`
- Global task doc: `60 Global Task Doc.md`

## ID Allocation

Allocate IDs before creating or renaming any Raw, Wiki, or concept note. Never assume the next ID from a local file alone.

For `SRC-PHI-XXXX`:

1. Scan `52 编译产物（Wiki）/- 52.00 Wiki ALL/All-Sources.md`.
2. Scan `52 编译产物（Wiki）/52.03 哲学（Philosophy）/52.03.01 索引（Indexes）/Philosophy-Sources.md`.
3. Scan Raw and Wiki philosophy filenames.
4. Scan Raw and Wiki frontmatter for `source_id`.
5. Take the largest used `SRC-PHI` number plus one, padded to four digits.
6. If that ID already appears anywhere, keep incrementing until an unused ID is found.

For `PHI-XXX`:

1. Scan philosophy concept filenames.
2. Scan concept note frontmatter for `concept_id`.
3. Scan `Philosophy-Concepts.md`.
4. Scan global `All-Concepts.md`.
5. Take the largest used `PHI` number plus one, padded to three digits.
6. If that ID already appears anywhere, keep incrementing until an unused ID is found.

When fixing a conflict, preserve the globally registered canonical or duplicate source unless there is explicit evidence that it is stale. Rename the conflicting local note to the next unused ID and update only links that include the old conflicting title, not every bare source ID string.

## Daily Log

Daily log root should be configured for the user's own vault. In the source workflow this points to a daily-log folder outside the main 51-60 knowledge-compilation tree.

After creating or materially updating a sentence-commentary note, append a compact entry to today's daily note:

```markdown
- [ ] [[Sentence Commentary Note]] · 来源：[[Raw Source Note]] · 加入：YYYY-MM-DD
```

If the daily note exists, append under `## 2. Events/Deadlines/Commitments` or `### 2.2 Knowledge Expand` when present. If no suitable section exists, append under a short `## Knowledge Expand` section.

## Raw Write Safety

- Do not rewrite Raw body content.
- Before touching Raw YAML, read the existing frontmatter and preserve author, translator, title, source URL, date, tags, aliases, and existing related links.
- Only remove YAML values that are confirmed duplicates, broken references, or stale pointers to an obsolete commentary note.
- Add missing provenance metadata when needed:

```yaml
source_id: SRC-PHI-XXXX
reviewed: YYYY-MM-DD
status: compiled
wiki_sentence_commentary: "[[SRC-PHI-XXXX ...句读]]"
related:
  - "[[SRC-PHI-XXXX ...句读]]"
tags:
  - kb/layer/raw
  - kb/domain/philosophy
  - source-text
```

## Wiki Routing

- Sentence-commentary notes belong in `52.03.05 原著句读`.
- The Wiki note must point back to Raw with `source`.
- Keep `parent_source` only for compatibility with existing notes; prefer `source` for the durable backlink.
- Use `source_id` consistently on Raw, Wiki commentary, indexes, and task entries.

## Index Updates

Update `Philosophy-Sources.md` when a commentary note is created or materially revised:

```markdown
| SRC-PHI-XXXX | [[SRC-PHI-XXXX Title 句读]] | Sentence Commentary | YYYY-MM-DD | Short note |
```

Update global `All-Sources.md` when a new Raw source enters the compilation system or when Raw-to-Wiki provenance is repaired:

```markdown
| SRC-PHI-XXXX | [[Raw Source Note]] | Philosophy | Original Source Text | YYYY-MM-DD | compiled | [[SRC-PHI-XXXX ...句读]] | | Short note |
```

Update `Philosophy-Concepts.md` and global `All-Concepts.md` only when a concept note is created or materially enriched.

When concept notes are created or materially enriched, update both `Philosophy-Concepts.md` and global `All-Concepts.md`. Use the concept note as the Concept link, include durable aliases, and point Evidence to the Wiki commentary or source summary that actually supports the concept.

Update `60 Global Task Doc.md` only with notes that already exist. Prefer one readable task per line:

```markdown
- [ ] 阅读 [[Sentence Commentary Note]] · 来源：[[Raw Source Note]] · 加入：YYYY-MM-DD
```

## Verification

Use `obsidian-cli` when available for search, backlinks, and read-back checks. If it is unavailable or Obsidian is closed, use `rg` and direct file reads, then state the fallback.
