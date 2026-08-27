# Series style profile（02–16、18–19 主力 + 22 热门层）

续写用这份档案，不要另开 `style-extract` / `write-like-me`。策略来自那两套公开 skill，配方来自本库已经定稿的中文读者稿。

## English Summary

Treat 02–16 and 18–19 Chinese reader articles as the hard teaching voice. Treat 22 as an influence layer for hot taxa (citations, licensed figures, latest-genome). Load this file plus one exemplar before drafting `write-new-concept`. Do not paste source-site wording or theology into original lessons.

## 从公开 skill 收来的策略（不装、不复制 JSON 工作区）

| 来源 | 收什么 | 本系列怎么用 |
|------|--------|----------------|
| [simonwong/writing-skills `style-extract`](https://github.com/simonwong/writing-skills) | 风格是可复制维度，不是「写得好」；先 3–5 篇再融合主力档案 | 下面的语言/结构表就是融合结果。不要为每篇续写再建 `my_style.json` |
| [Hiro-Inagawa/write-like-me](https://github.com/Hiro-Inagawa/write-like-me) | 语料分 **hard rules** 与 **admired-author influence**；范文必须出自语料；写完做 hold-out 对照 | 02–16、18–19 = 硬规则。22 = 热门原创影响层。Hawks /《知识分子》只当结构参考，不当句库 |

不收：`stylometry.py`（英文惯例，本系列是中文）、语雀 MCP、个人作者画像 Skill。`human-writing` 管句子；[chinese-polish.md](chinese-polish.md) 管润色顺序。本档案管教学走法，三者都不互相替代。

## 语料分层

| 层 | 文件 | 角色 |
|----|------|------|
| **Hard** | `articles/biology-concept-learning/02-…` 到 `16-…`，以及 `18`、`19` 的 `article.md` | 教学脊柱、中文节奏、开场/类比/回接。续写必须像这套课，不像新闻年报 |
| **Hot influence** | [22](../../../../articles/biology-concept-learning/22-who-were-the-neanderthals/article.md) | 编号参考文献、开放许可图、latest-paper 改写主张、`>` 图注 |
| **Not hard** | 源站英文原文、已归档的 01/17/20/21、Hawks、《知识分子》 | 可学结构。禁止抄句、抄比喻、把神学写进非神学题 |

02–16、18–19 是精翻去品牌后的读者课，不是作者随笔。续写学的是**教学走法**。不要把译文整段改写进第 23 篇。

## 动笔前加载（不要读完全部公开课）

1. 读本文件。
2. 按题目只读 **一篇** 硬规则范文：
   - 机制 / 种群遗传 → [08](../../../../articles/biology-concept-learning/08-incomplete-lineage-sorting/article.md)
   - 阶梯误读 / 人族树 → [13](../../../../articles/biology-concept-learning/13-evolution-basics-from-primate-to-human/article.md)
   - 古 DNA / 杂交网 → [16](../../../../articles/biology-concept-learning/16-paleogenomics-and-the-tangled-web-of-human-speciation/article.md)
3. 热门分类群再读 22 的开场 + 最后两节 + `## References / 参考文献`，学证据门，不学编年标题。
4. 教学法总表仍读 [craft-biologos-series-pedagogy.md](../../../../articles/craft/craft-biologos-series-pedagogy.md) §一–八、§十。

## 主力风格（从 08 / 13 / 16 抽出）

### 语言

| 维度 | 本系列 |
|------|--------|
| vocabulary_level | 书面科普 + 必要术语。第一次：`中文（English）`。之后只用稳定中文 |
| sentence_rhythm | 中长说明句为主。短句用来钉定义或转向，不拿短句堆金句 |
| favorite_expressions | 「在本系列上一篇/前面的文章中」「正如我们所见」「换句话说」「一种可能性是」 |
| punctuation_habits | 括号补英文或限定。少用破折号和「不是 A 而是 B」翻案句（与 `human-writing` 一致） |
| person_perspective | 「我们」= 这门课的师生；偶尔「你」提醒已学工具。不要「笔者」「小编」 |
| emotion_intensity | 克制。可以承认难（08 的「有挑战性」），不要煽情收束 |

### 结构

| 维度 | 本系列 |
|------|--------|
| opening_pattern | 回接已学内容，或先挡住误读，再抛本篇一个问题。不要新闻导语式「重磅基因组」 |
| paragraph_rhythm | 一段推进一个推理步。关键定义可单独成段。不要每段等长排比 |
| argument_logic | 演绎：问题 → 机制 → 证据改写主张。每节必须让读者不能再说上一节那句 |
| transition_style | 用「现在可以问」「剩下的工作是把这些思想联系起来」承接，少用「首先其次最后」 |
| closing_pattern | 回扣开场问题 + 一个真的下一问 + 链回系列。不是口号，不是五句复述 |
| title_pattern | 概念名或一句判断。禁用年份 H2/H3 |

### 最值得借的三招（要具体）

1. **先宣布「这其实是预期的」**（08）：冲突数据不是打脸，是模型已经预告的。
2. **一个问题，换证据就换答案**（16）：线粒体 → 核基因组 → 第三个类群，每步改写「能不能说杂交」。
3. **类比必须能预测，并写失效处**（craft §三）：基因组当古文本、树改成网，下一节要用这个预测。

## 热门层（只从 22 借，不覆盖硬规则）

- 文首用读者会碰到的数字或报告（「大约 2%」），立刻变成一个可检验的问题。
- 主张配 `[n]`，文末 `## References / 参考文献`，条数 1:1。
- 最近 24 个月高质量基因组必须改写一个句子，不能只出现在「进展」节。
- 图：开放许可，图注写清化石 / 模型 / 论文图；期刊名不要嵌进斜体。见 [reader-preview.md](reader-preview.md)。

## 禁止（hard bans）

- 年份、年份区间做 H2/H3。
- 把 02–19 公开课译文或已归档篇的神学段落洗进原创正文。
- 发明示意主图，却明明有 Commons / CC BY 论文图。
- 用 `od-concept-teaching` 卡片当大纲。
- 用 `/famous-bio` 名人稿骨架。
- 发布到微信。

## 写完抽检（write-like-me Stage 7 的瘦身版）

对照刚读的那篇范文，逐项回答。答不上来就改，不要补一段「也符合系列风格」。

| 检查 | 通过条件 |
|------|----------|
| 开场 | 有误读或系列回接，不是论文摘要腔 |
| 一问 | 全文只追一个问题；各节在改这句话 |
| 标题 | 概念名或判断句；无 `YYYY` H2/H3 |
| 范文痕迹 | 能指出结构学自 08 或 13 或 16，但没有复述其比喻原句 |
| 中文冷读 | 每句说清谁做了什么；没有按英文分句逐项换词 |
| 旁白 | 没有「本文只停在」「要另核」这类写给编辑的话 |
| 热门 | 若是热门题：latest-paper 改了主张；有参考文献节 |
| 结尾 | 最后两节仍在论证，不是复述 |

## 与相邻栏目

`articles/古人类演化/`、`articles/演化随想/` 的公众号名词习惯（「演化」、假说名当小节）可以借术语，**不是**本系列续写的骨架。本系列 22 以后仍走 02–16、18–19 的课，不发公众号。
