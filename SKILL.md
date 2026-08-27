---
name: biology-concept-learning-writer
description: Produces faithful Chinese biology and evolution concept articles from a managed BioLogos-style corpus, or develops new source-grounded concept lessons using a tested teaching pattern. Use when the user asks to translate the next series article, write a new biology concept article, continue the biology-concept-learning project, or apply its pedagogy.
disable-model-invocation: true
---

# Biology Concept Learning Writer

## Purpose

This skill coordinates existing skills and the local knowledge base. It does not copy their full instructions, silently skip source material, or publish content.

Before either route, read:

1. `../../../projects/biology-concept-learning/series-manifest.yml`
2. `../../../projects/biology-concept-learning/glossary.md`
3. `../../../projects/biology-concept-learning/STATUS.md`
4. `../../../articles/craft/craft-biologos-series-pedagogy.md`
5. The matching route reference in `references/`

Use the project-local `EXTEND.md` files when present. Do not create or modify global preferences.

## translate-next

Use this route for a listed source article. Process rows in manifest order.

1. Select the first row that is not `reader-clean`; verify its URL, source path, output path, and analysis path.
2. Read `/Users/lixuzhen/.cursor/skills/baoyu-url-to-markdown/SKILL.md`. Capture the exact URL with media download into the row’s self-contained source bundle. Inspect the saved Markdown; a successful command is not proof of a complete capture.
3. Read `/Users/lixuzhen/.cursor/skills/baoyu-translate/SKILL.md`. Use refined EN→zh-CN translation for Chinese college students and researchers, with the project glossary. Preserve every source paragraph, heading, example, link, citation, image position, caption, and scientific/theological qualification.
4. Review the translation against the source before formatting. Keep specialized English terms at first occurrence and keep one stable Chinese term thereafter.
5. Read [chinese-polish.md](references/chinese-polish.md) and run the **translate-next** polish: natural Chinese against the same source paragraph. `human-writing` may smooth wording only; it must not replace faithful translation, summarize, add claims, or drop a difficult paragraph. Do not run `nature-polishing`.
6. Read `/Users/lixuzhen/.cursor/skills/baoyu-format-markdown/SKILL.md` and format only after that polish. Formatting may improve hierarchy and typography; it must not add, remove, summarize, or rewrite source content.
7. Package `article.md`, `figures/`, and `SOURCES.md` under the manifest output directory. Keep original media in `sources/`. If `reader: public`, run `scripts/debrand_reader.py` so the reader file has no source-site URL, brand name, or author byline. If `reader: parked`, keep full attribution in the parked copy.
8. Run `check_prose.py` last (see chinese-polish), then the project validator. Do not cut science to satisfy the script. Advance the row durably through `fetched → translated → reviewed → figured → reader-clean`; never advance a partial row.

Detailed handoff and checks: [translation-route.md](references/translation-route.md).

## write-new-concept

Use this route for an original, source-grounded concept lesson. It is not a shortcut for translating a listed article. Continuations after 22 must match the 02–16 / 18–19 Chinese teaching voice; the public corpus is in `articles/biology-concept-learning/`.

1. Read `../../../ai-use-note/workflows/od-concept-teaching.md` and [new-concept-route.md](references/new-concept-route.md). The on-demand file is a quality list, not the published outline.
2. Read [series-style.md](references/series-style.md). Then read **one** hard-rule exemplar (08 mechanism, 13 tree/ladder, 16 paleogenomics). Do not reload the whole public set.
3. Define one learner, one question, the evidence boundary, and the canonical destination using the Topic-First placement rules.
4. If the topic is hot, read [hot-topic-research.md](references/hot-topic-research.md) and write a research brief before drafting. Also read 22’s opening, last two sections, and reference list as an influence layer. A concept-card sketch is not a finished article. Cover the field to the latest high-coverage genome or population-structure paper, but do not use years as the outline.
5. Research factual claims from public sources. Record URLs or DOI references near the claims, and mark unresolved claims `[待确认]`.
6. Keep the teaching spine in [series-style.md](references/series-style.md) and the craft note: block the misread, one question, mechanism, evidence, limits. Headings must be concept names. Ban `YYYY`, `YYYY 到 YYYY`, and `YYYY，` as H2 or H3. Dates stay inside sentences. Papers stay as evidence. First mention of a term: `中文（English）`. Analogies must earn a later prediction and state what they cannot explain.
7. For the first Chinese draft only, Read `/Users/lixuzhen/.cursor/skills/human-writing/SKILL.md` plus `forum-prose.md` and `reality.md`. Do not read `revision.md` before a complete draft exists. English papers and reviews may order reader questions; they must not supply Chinese sentences. This must not override [series-style.md](references/series-style.md), and it must never replace faithful translation on `translate-next`.
8. After the draft exists, follow [chinese-polish.md](references/chinese-polish.md): `revision.md` passes 2–4, then paragraph diagnosis, whole-paragraph rewrite, sentence integrity, reader-only pass, read-aloud, and `check_prose.py` last. Do not run `nature-polishing` on Chinese.
9. Prefer existing open-license figures already on the web (Wikimedia Commons, Smithsonian, CC-BY / CC-BY-SA journal figures). Download them locally and record URL, author, license, and retrieval date in `figures/SOURCES.md`. Do not invent a schematic as the main illustration when fossils, maps, or published figures exist. Typical closed *PNAS*, *Science*, and non-OA *Nature* panels are not reusable. An explicit CC BY paper, including some *Nature* OA papers, is allowed. Use `visualization/skills/schematic-design/SKILL.md` (Cursor: `~/.cursor/skills/schematic-design/SKILL.md`) only when no suitable licensed figure can carry the spatial or temporal burden.
10. Produce reader-clean Markdown with bilingual title or `English Summary`, English tags, source links, consistent glossary terms, relative internal links, and no unsupported certainty. Use a visible `## References / 参考文献` heading, a jump link near the question, and `[n]` cites that match the bibliography 1:1. Read [reader-preview.md](references/reader-preview.md) before calling the draft done: never nest journal italics inside italic captions; keep journal names roman in `>` captions; downscale multi-MB or 4k-wide images. Do not shorten a required argument just to satisfy a WeChat length warning.
11. Run the hold-out checklist in [series-style.md](references/series-style.md). The last sections are still argument, not a five-sentence recap. Place licensed paper figures next to the claims they support. Validate links, claims, figures, concept headings, preview/caption gates, series-style, chinese-polish, and the latest-paper gate. Do not post to WeChat or any other service.

Detailed handoff and checks: [new-concept-route.md](references/new-concept-route.md).

## Non-negotiable boundaries

- The series manifest is authoritative for `translate-next`; do not crawl extension links or unrelated site sections.
- The source is evidence, not automatically truth. Verify legacy material and distinguish source claims from analysis.
- Never omit a difficult paragraph to make the Chinese article shorter.
- Keep one canonical file per topic; indexes and MOCs link to it rather than duplicating its body.
- Keep source snapshots and original media unchanged.
- Publication is out of scope. Never invoke `baoyu-post-to-wechat`; `published` is not a valid completion state.

## Verification

At handoff, report the route, source/output paths, status transition, validator command and result, link/QC commands and results, and any `[待确认]` items. If capture, source access, or a required validator is definitively unavailable, stop with the precise blocker rather than fabricating content.

## References

- [translation-route.md](references/translation-route.md)
- [new-concept-route.md](references/new-concept-route.md)
- [hot-topic-research.md](references/hot-topic-research.md)
- [reader-preview.md](references/reader-preview.md)
- [series-style.md](references/series-style.md)
- [chinese-polish.md](references/chinese-polish.md)
- [model-essays.md](references/model-essays.md)
- [output-contract.md](references/output-contract.md)
