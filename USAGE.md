---
title: "Biology Concept Learning Writer 使用说明 / Usage"
tags: [biology, evolution, writing, translation, skill]
created: 2026-08-22
updated: 2026-08-27
status: budding
audience: team
source_quality: S
---

# Biology Concept Learning Writer 使用说明 / Usage

## English Summary

This skill lives inside the repository and does not load automatically (`disable-model-invocation: true`). It has two routes: `translate-next` for faithfully translating the next piece in the series and polishing the Chinese wording without changing the meaning, and `write-new-concept` for writing an original lesson. When continuing the series after lesson 21, it loads [series-style.md](references/series-style.md) along with one reference lesson from 08, 13, or 16. The Chinese polish step follows [chinese-polish.md](references/chinese-polish.md). You can start it in this workspace by typing `/biology-concept` or by using one of the loading phrases below.

## 如何调用

这个 skill 存放在当前仓库里，不在 `~/.cursor/skills/` 目录中，所以 Cursor 不会自动加载它。使用前，必须先让 Agent **Read** 本目录下的 `SKILL.md`。

在当前工作区中，任选下面一种说法都可以启动：

```text
/biology-concept write-new-concept：为中国生信研究生写丹尼索瓦人是谁
```

```text
/biology-concept translate-next
```

```text
加载 biology-concept-learning-writer，执行 write-new-concept：……
```

```text
加载 biology-concept-learning-writer，执行 translate-next。
```

你也可以直接说这些触发词：`续写进化基础`、`写下一篇概念`、`翻译系列下一篇`。遇到这些说法时，Agent 应先读 [`../../workflows/od-biology-concept.md`](../../workflows/od-biology-concept.md)，再去读 `SKILL.md`。

请注意，不要用下面这些说法来启动本 skill：

| 说了这个 | 实际会走 |
|----------|----------|
| `/famous-bio` / 写下一篇名人系列 | 公众号名人稿，不是本系列 |
| 概念教学 / 概念卡片 | 薄概念卡，`od-concept-teaching.md` |

正式动手前，请先让 Agent 读项目名册、术语表、进度文件和[系列教学法](../../../articles/craft/craft-biologos-series-pedagogy.md)。

## 路由

### `translate-next`

这条路线用来处理名册里已经列出的文章。Agent 会按照 `series-manifest.yml` 中的 live source order 找到第一篇还没完成的条目，依次完成全文抓取、精翻、对照原文审阅、按 [chinese-polish.md](references/chinese-polish.md) 在不改变原意的前提下把中文顺一遍，最后做好排版、媒体打包和验证。不要把摘要、改写或只翻了一大半的稿子标记成已完成。

### `write-new-concept`

这条路线用来写新的原创概念课。动手前，先读[概念教学 SOP](../../../ai-use-note/workflows/od-concept-teaching.md)当作质量清单，再读[series-style.md](references/series-style.md)和[new-concept-route.md](references/new-concept-route.md)。范文只需要读一篇（从 08、13、16 里选一篇），不用把全部 21 篇都重读一遍。如果写的是热门领域，需要先写一份研究简报（具体见 [hot-topic-research.md](references/hot-topic-research.md)），同时叠加第 22 篇的参考文献和配图门槛。英文综述只用来梳理读者会关心的问题，不要拿来当中文句子库照搬。文章标题直接用概念名，不要加带年份的小标题。初稿阶段用 `human-writing` 来写；成稿后按 [chinese-polish.md](references/chinese-polish.md) 做第 2 到 4 轮修改和强制润色，最后再运行 `check_prose.py`。另外，不要用 `human-writing` 去替代 `translate-next` 里的忠实翻译。

## 示例提示词

```text
加载 biology-concept-learning-writer，执行 translate-next。
```

```text
加载 biology-concept-learning-writer，执行 write-new-concept：
为中国生信研究生解释 incomplete lineage sorting，要求有来源、最小例子和局限。
```

```text
/biology-concept write-new-concept：按 02–16 的课，写丹尼索瓦人是谁。
读者是中国生信研究生。先写研究简报，必须纳入最近 24 个月高质量基因组。
```

## 完成时报告

任务完成后，请简要汇报用了哪条 route、原文和输出文件在哪里、状态有哪些变化、跑了哪些验证命令以及结果如何（包括 `check_prose.py`），还有哪些没解决的 `[待确认]` 项。自动检查通过不代表中文表达已经过关。两条路线都禁止直接发布，尤其不要调用 `baoyu-post-to-wechat`。
