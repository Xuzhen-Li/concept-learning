# write-new-concept route

## Before drafting

Read `ai-use-note/workflows/od-concept-teaching.md`, [series-style.md](series-style.md), the canonical craft note, [model-essays.md](model-essays.md), and the relevant topic README. Load **one** exemplar named in series-style (08 / 13 / 16), not the whole public set. Define:

- the learner and their current task;
- one question the article will answer;
- the minimum prerequisite concepts;
- the evidence and source boundary;
- the single canonical output path.

`od-concept-teaching.md` is a quality list. It is not the outline of the published article.

Decide whether the topic is **thin** or **hot**.

- Thin topic. Few primary papers, little public imagery. A short concept lesson plus one necessary diagram may be enough.
- Hot topic. Active CNS papers, recent reviews, museum pages, and abundant published figures. A definition-plus-analogy sketch is incomplete. Follow [hot-topic-research.md](hot-topic-research.md) and write a research brief before drafting.

Neanderthals, archaic introgression, modern human origins, and Denisovans are hot unless the user asks for a one-page card.

Research factual claims when public sources are available. Start with a recent review to map the field, then read the landmark primary papers and the newest high-coverage genome or population-structure paper of that taxon. Record URLs or DOI references near the claims, and mark unresolved details `[待确认]`. Do not turn a source-specific finding into a universal rule. Do not treat a 2010–2017 result as the last word if later papers revised the timing, direction, geography, or population structure.

English reviews and explainers may list `reader question → evidence → next question`. They have no authority over Chinese wording, sentence length, or transitions. Do not translate or paraphrase their English into the reader article.

## Draft sequence

Use this sequence as a guide, not as a reason to add filler:

1. Open with a familiar observation, concrete question, or real consequence.
2. Give a one-sentence English and Chinese definition.
3. Explain only prerequisites needed for the current question.
4. Advance by changing claims, not by decades. Each section answers the opening question or retires a sentence the reader was still allowed to believe.
5. Use one bounded analogy only if it earns a later prediction. State what it does not explain.
6. Move from mechanism to evidence, then separate observation from interpretation.
7. Place existing licensed figures where the fossils, maps, or published panels carry the load.
8. State limits, competing explanations, uncertainty, and appropriate use.
9. End with a useful next question, a jump to `## References / 参考文献`, and a relative link to the canonical note. The last two sections must still change a claim; they are not a recap. Put a licensed paper figure next to the sentence it supports.

For a hot topic, the research brief supplies the papers. The published headings stay concept names. Dates belong inside sentences.

## Anti-annals

The 02–16 / 18–19 public lessons are not research ledgers. [08](../../../../articles/biology-concept-learning/08-incomplete-lineage-sorting/article.md) uses `物种树` and `基因树`. [16](../../../../articles/biology-concept-learning/16-paleogenomics-and-the-tangled-web-of-human-speciation/article.md) asks whether interbreeding happened, then lets each evidence type change the answer.

Original extensions use the same spine. Research history is evidence, never the table of contents.

Ban these as H2 or H3:

- a four-digit year by itself, such as `2010`;
- a year range, such as `1856 到 1913` or `2014–2017`;
- a year plus a comma or pause, such as `2010，核基因组…`.

A draft that uses those heading shapes is not done. Rewrite the headings as concept names before QC.

## Latest-paper gate

If a high-coverage genome or a population-structure paper of this taxon was published in the last 24 months, the article must use it to change a claim. Naming the paper in a late “updates” section is not enough. If the draft can still be read as if that paper did not exist, it is not done.

## Figures

Prefer images that already exist and can be saved locally.

1. Wikimedia Commons, Smithsonian, US government, and CC-BY or CC-BY-SA journal figures.
2. Record page URL, direct file URL, author, license, retrieval date, and what the figure is allowed to show.
3. Caption must say whether the file is a fossil, a cast, a reconstruction, or a schematic map.
4. Do not present an artist reconstruction as a photograph of a living person.
5. Do not invent a local SVG or AI illustration as the main figure when a licensed fossil, map, or paper figure exists.
6. Do not lift closed-license journal panels. Typical *PNAS*, *Science*, and non-OA *Nature* figures are not reusable. An explicit CC BY paper, including some *Nature* OA papers, is allowed. Record the license in `figures/SOURCES.md`.
7. `schematic-design` is a last resort for a relation that no licensed figure can carry.
8. After download, compress images that stall preview (multi-MB or ~4000 px wide). Keep about 1600–1800 px on the long edge.
9. Captions and the reference list follow [reader-preview.md](reader-preview.md). Never nest `*Nature*` inside an italic caption.

## Writing and packaging

This route creates original explanatory prose; it must not imitate a source article so closely that attribution becomes unclear.

First draft: Read `human-writing` `SKILL.md`, `forum-prose.md`, and `reality.md`. Do not load `revision.md` yet.

After a complete draft: follow [chinese-polish.md](chinese-polish.md) (`revision.md` passes 2–4, then the six polish steps). Mechanical gates last:

```bash
python3 ~/.cursor/skills/human-writing/scripts/check_prose.py \
  articles/biology-concept-learning/<slug>/article.md
```

Do not run `nature-polishing` on Chinese. A script pass does not prove the Chinese is natural.

Package the result with:

- bilingual title or a short `English Summary`;
- English frontmatter tags and source links;
- stable glossary terms with English at first occurrence;
- relative Markdown links;
- no publication metadata that claims the article was posted.

For a hot topic, also keep the research brief next to the analysis file.

Run the applicable Markdown link checker and QC/lint commands. If a length heuristic conflicts with a required argument, keep the argument and record the warning. Do not weaken the content just to satisfy the heuristic.

Then run the hold-out table in [series-style.md](series-style.md). A rewrite also fails if the draft cannot name which exemplar (08 / 13 / 16) supplied the spine, or if it copies that exemplar’s sentences.

A rewrite fails if any H2 or H3 is a year heading, if the latest-paper gate fails, if the reference heading is missing, if italic-nested journal names break the Markdown preview, or if [chinese-polish.md](chinese-polish.md) still finds translated syntax or editorial leakage.
