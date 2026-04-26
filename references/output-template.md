# Output Template

Use this file before writing Raw YAML, Wiki YAML, commentary cards, or concept notes.

## Wiki Sentence Commentary YAML

Use this as the default frontmatter. Preserve existing values when updating an existing note.

```yaml
---
source_id: SRC-PHI-XXXX
source: "[[Raw Source Note]]"
created: YYYY-MM-DD
updated: YYYY-MM-DD
domain: Philosophy
type: sentence-commentary
work_title: "Original Work Title"
work_author: "Author"
chapter_or_section: "Chapter, section, book, or passage range"
translator:
text_language:
commentary_language: zh-CN
commentary_status: draft
coverage:
  method: heading | section | page | margin-number | paragraph
  completed: false
  ranges: []
research_context:
  - "Source type · Author/entry/section · URL or bibliographic details · How this source was used"
concepts:
  - "[[PHI-XXX Concept Note]]"
tags:
  - kb/layer/wiki
  - kb/type/summary
  - kb/domain/philosophy
  - sentence-commentary
  - 句读
---
```

Set `coverage.completed: true` only after the completion checklist confirms full-source coverage.

`research_context` must use this fixed format:

```markdown
Source type · Author/entry/section · URL or bibliographic details · How this source was used
```

Examples:

- `Primary text · Schelling, System des transzendentalen Idealismus, Ch. 6 · Raw note margin III, 612-628 · established passage order and key terms`
- `Reference encyclopedia · Stanford Encyclopedia of Philosophy, German Idealism entry · https://plato.stanford.edu/... · checked historical framing`

Tag strategy: keep `type: sentence-commentary` and the `sentence-commentary` tag as the semantic type. Keep `kb/type/summary` only as a compatibility tag for vaults that route compiled Wiki notes through a summary-type hierarchy; it does not mean the note is a normal source summary.

## Raw YAML Backlink Overlay

Add only missing fields and preserve the Raw note's bibliographic metadata:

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
```

Do not rewrite the Raw body.

## Overall Note Structure Template

Use this template for the structure of the whole sentence-commentary note. It was originally shaped around a Schelling sentence-commentary note:

`52 编译产物（Wiki）/52.03 哲学（Philosophy）/52.03.05 原著句读/SRC-PHI-0003 谢林先验唯心论体系第六章句读.md`

This section governs the whole-note skeleton only. Do not copy that file's existing commentary-card prose style; paragraph-level commentary still follows the layered `句读解析：[核心标题]` format in the next section.

````markdown
---
[Use the Wiki Sentence Commentary YAML above]
---

# SRC-PHI-XXXX 作者《原著名》章节句读

> [!abstract] 阅读指南
> 本文件为 [[Raw Source Note]] 的逐段句读。每个关键段落下方都设有一个可折叠的「句读卡片」，用于呈现原文、概念分层、论证推进、哲学后果和相关概念链接。
>
> **使用方式**：
> - 快速浏览：先读各节标题、原文和每张卡片的 `句读要点`
> - 深入研读：展开每个 `句读解析` 卡片，逐层追踪论证
> - 交叉探索：点击 `参见` 中的概念笔记和 Raw 原文链接
>
> **全文覆盖**：按 [coverage method] 覆盖 [range list]。
>
> **核心论断**：[用 1-2 句概括本章/本文的主导论证，不替代细读]

---

## 阅读地图

```mermaid
graph TD
    A["§1/第一章 核心问题"] --> B["§2/第二章 论证推进"]
    B --> C["§3/第三章 体系后果"]
    A --> A1["关键概念 A"]
    B --> B1["关键区分 B"]
    C --> C1["最终论断 C"]
```

If Mermaid would be noisy, replace it with a concise outline. Keep the map tied to the actual Raw structure; do not invent sections.

---

## §1 / 第一章 / 第一节 原著章节标题

### 1.1 段落核心标题

#### 原文

> [保留原文段落，附页码、边码、章节目、段落号或其他标准定位]

#### 句读

> [Use the paragraph-level commentary-card template below]

---

### 1.2 段落核心标题

#### 原文

> [下一段原文]

#### 句读

> [Use the paragraph-level commentary-card template below]

---

## §2 / 第二章 / 第二节 原著章节标题

[Continue in source order until the full Raw text is covered.]
````

Structural rules:

- Keep the order of sections aligned with the Raw source.
- Use `##` for the source's major divisions and `###` for individual commentary units.
- Use `#### 原文` and `#### 句读` inside every commentary unit.
- Keep `## 阅读地图` near the top unless the source is too short to need it.
- Use `---` separators between major blocks when it improves scanability.
- Mark partial work clearly with `coverage.completed: false`; never imply full coverage before the checklist passes.

## Commentary Note Structure

Use this section for the paragraph-level `句读` card. It does not define the whole-note skeleton.

```markdown
> [!commentary]- 句读解析：核心标题
> 这段文字是……先用一小段说明本段在整部原著或本章论证中的位置。
>
> **第一层：层名**
>
> 解释第一层论证或概念动作。
>
> | 比较项 | A | B |
> |---|---|---|
> | 示例 | 只在真正需要比较时使用 | 不机械表格化 |
>
> **句读要点**：用一句或两句收束本层。
>
> **第二层：层名**
>
> 继续解释概念翻转、视角切换或论证推进。
>
> **句读要点**：……
>
> **哲学后果**：说明本段对作者体系、相关争论或当前章节的意义。
>
> **参见**：[[PHI-XXX Concept Note]] | [[Raw Source Note]]
```

## Style Rules

- Use "句读解析：[核心标题]" as the callout title.
- Use layered headings such as `第一层`, `第二层`, `第三层`.
- End each layer with `句读要点：`.
- Use explanatory density suitable for a philosophy master's student.
- Explain technical terms without diluting their philosophical force.
- When a translation choice matters, note the original term and possible alternatives.
- When external scholarship is used, cite it in prose or YAML `research_context`; do not overfill the card with bibliographic clutter.

## Concept Note Template

Create a new concept only after confirming no existing concept note covers it.

```markdown
---
concept_id: PHI-XXX
created: YYYY-MM-DD
updated: YYYY-MM-DD
aliases:
  - Original Term
domain: Philosophy
tags:
  - kb/layer/wiki
  - kb/type/concept
  - kb/domain/philosophy
---

# PHI-XXX 概念名（Original Or English Term）

> [!abstract] 概念定位
> 说明该概念在哲学史或当前作者体系中的位置。

## 定义

## 作者模式

### [[Author]]（Original Name）

**定义**：

**原著出处**：

**与前人的关系**：

**后续影响**：

**在当前句读中的功能**：

## Source Evidence

- [[Sentence Commentary Note]]

## 更新日志

- YYYY-MM-DD：创建概念，加入 Author 条目。
```

For existing concept libraries, append or update the author section instead of forcing this template.
