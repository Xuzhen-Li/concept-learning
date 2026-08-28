# concept-learning

Homemade Cursor skill. Biology and evolution concept lessons.

自制 Cursor 技能。生物学与进化概念课。

Two routes / 两条路：

- `translate-next` — faithful translation of the next item in a managed series, then a meaning-preserving Chinese polish / 先忠实翻译系列下一篇，再做不改义的中文打磨
- `write-new-concept` — a new source-grounded lesson: block the usual misread, one question, mechanism, one testable example, then the limit / 新写一课：挡住常见误读，一个问题，机制，一个可检验的例子，然后写限度

It does not publish. It does not dump a concept card.

不代发。不写成薄概念卡。

## Example / 案例

**08 Incomplete lineage sorting** — [full case](examples/08-incomplete-lineage-sorting/README.md)

`translate-next` of [Venema 2013, BioLogos](https://biologos.org/articles/incomplete-lineage-sorting). Why some gene trees conflict with the species tree.

`translate-next` 成稿。为什么有些基因树会和物种树冲突。

![ILS example opening](examples/08-incomplete-lineage-sorting/preview.png)

Chinese lesson only. Source-site figures stay at the original URL.

只放中文成稿。源站配图仍在原文，不进本仓库。

## Install / 安装

```bash
git clone https://github.com/Xuzhen-Li/concept-learning.git
mkdir -p ~/.cursor/skills
ln -sfn "$(pwd)/concept-learning" ~/.cursor/skills/concept-learning
```

This skill is not auto-attached. The agent must read `SKILL.md` first.

本技能不会自动挂上。Agent 必须先读 `SKILL.md`。

## Use / 用法

```text
/concept-learning write-new-concept: explain incomplete lineage sorting for a plant-genomics reader. Sources, a minimal example, and the limit.
```

```text
/concept-learning translate-next
```

Do not start this skill with `/famous-people` or a request for a thin concept card.

不要用 `/famous-people` 或一张薄概念卡来启动本技能。

More: [USAGE.md](USAGE.md). Route notes live in `references/`.

更多见 [USAGE.md](USAGE.md)。路由说明在 `references/`。
