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

This skill is repo-local and not auto-attached (`disable-model-invocation: true`). Two routes: `translate-next` for faithful corpus translation plus a meaning-preserving Chinese polish, `write-new-concept` for original lessons. Continuations after 21 load [series-style.md](references/series-style.md) plus one of 08 / 13 / 16; Chinese polish follows [chinese-polish.md](references/chinese-polish.md). Invoke with `/biology-concept` in this workspace, or say the load phrase below.

## 如何调用

Skill 在仓库里，不在 `~/.cursor/skills/`。Cursor 不会自动挂上。必须先让 Agent **Read** 本目录的 `SKILL.md`。

在本工作区任选一种：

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

也可用触发词：`续写进化基础`、`写下一篇概念`、`翻译系列下一篇`。Agent 应先读 [`../../workflows/od-biology-concept.md`](../../workflows/od-biology-concept.md)，再读 `SKILL.md`。

不要用这些来启动本 skill：

| 说了这个 | 实际会走 |
|----------|----------|
| `/famous-bio` / 写下一篇名人系列 | 公众号名人稿，不是本系列 |
| 概念教学 / 概念卡片 | 薄概念卡，`od-concept-teaching.md` |

先读项目名册、术语表、进度文件和[系列教学法](../../../articles/craft/craft-biologos-series-pedagogy.md)。

## 路由

### `translate-next`

适用于名册中的已有条目。按 `series-manifest.yml` 的 live source order 选择第一个未完成条目，执行完整抓取、精翻、源文审阅、[chinese-polish.md](references/chinese-polish.md) 顺稿（不改原意）、排版、媒体打包和验证。不得把摘要、改写或“差不多翻完”标记为完成。

### `write-new-concept`

适用于新的原创概念教学文章。先读[概念教学 SOP](../../../ai-use-note/workflows/od-concept-teaching.md)当质量清单，再读[series-style.md](references/series-style.md)和[new-concept-route.md](references/new-concept-route.md)。只读一篇范文（08 / 13 / 16），不要重读全部 21 篇。热门领域先写研究简报（见 [hot-topic-research.md](references/hot-topic-research.md)），并叠 22 的参考文献/图门。英文综述只排读者问题，不当中文句库。标题用概念名，禁止年份小标题。初稿用 `human-writing`；成稿后按 [chinese-polish.md](references/chinese-polish.md) 做 revision 2–4 和强制润色，最后才 `check_prose.py`。不要用 `human-writing` 替代 `translate-next` 的忠实翻译。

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

简要报告使用的 route、源文与输出路径、状态变更、验证命令及结果（含 `check_prose.py`）、未解决的 `[待确认]` 项。机械通过不等于中文通过。两个路由都禁止发布，尤其不要调用 `baoyu-post-to-wechat`。
