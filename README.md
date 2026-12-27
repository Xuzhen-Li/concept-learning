# concept-learning

A homemade Cursor skill for writing biology and evolution concept lessons.

一个自制的 Cursor 技能，用来编写生物学和进化相关的概念课。

Two routes / 两条路：

- `translate-next`: faithfully translates the next article in a managed series, then polishes the Chinese wording without changing the meaning / 先忠实翻译系列里的下一篇，再在不改变原意的前提下把中文打磨顺畅
- `write-new-concept`: writes a new lesson grounded in real sources by clearing up the most common misunderstanding first, framing one core question, explaining the mechanism, walking through one testable example, and ending with where the concept reaches its limit / 依据可靠来源新写一课，先挡住最常见的误读，再围绕一个核心问题讲清机制、给出一个可检验的例子，最后交代这个概念的适用限度

It will not publish anything for you, and it will not turn a topic into a thin summary card.

它不会替你发布内容，也不会把主题敷衍成一张单薄的概念卡。

## Example / 案例

**08 Incomplete lineage sorting** ([full case](examples/08-incomplete-lineage-sorting/README.md))

This lesson was produced with `translate-next` from [Venema 2013, BioLogos](https://biologos.org/articles/incomplete-lineage-sorting). It explains why some gene trees disagree with the species tree.

这篇示例是用 `translate-next` 完成的成稿，讲的是为什么有些基因树会和物种树产生冲突。

![ILS example opening](examples/08-incomplete-lineage-sorting/preview.png)

Only the finished Chinese lesson is stored here. Figures from the original site stay at their source URLs and are not copied into this repository.

本仓库只存放最终的中文成稿。源站的配图仍留在原文链接里，不会放进本仓库。

## Install / 安装

```bash
git clone https://github.com/Xuzhen-Li/concept-learning.git
mkdir -p ~/.cursor/skills
ln -sfn "$(pwd)/concept-learning" ~/.cursor/skills/concept-learning
```

This skill does not load automatically. The agent needs to read `SKILL.md` before starting.

这个技能不会自动生效，Agent 必须先读过 `SKILL.md` 再开始工作。

## Use / 用法

```text
/concept-learning write-new-concept: explain incomplete lineage sorting for a plant-genomics reader. Sources, a minimal example, and the limit.
```

```text
/concept-learning translate-next
```

Do not start this skill with `/famous-people` or ask it to make a thin concept card.

不要用 `/famous-people` 来启动这个技能，也不要让它只写一张薄概念卡。

For more details, see [USAGE.md](USAGE.md). Notes for each route are in `references/`.

更多用法请看 [USAGE.md](USAGE.md)，各条路线的具体说明放在 `references/` 目录里。
