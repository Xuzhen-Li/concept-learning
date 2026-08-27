# Hot-topic research

Use this file only on the `write-new-concept` route, and only after the topic has been classed as hot.

## Why this exists

A hot field has reviews, CNS papers, museum pages, and new genomes. The failure mode is either a thin concept card or a year-by-year ledger. This brief forces the writer to collect papers first, then turn them into changing claims.

## Before the brief

Search public sources for:

1. one recent review that maps the field;
2. the first paper that made the current question answerable;
3. the papers that later revised timing, direction, geography, or population structure;
4. any high-coverage genome or population-structure paper of this taxon from the last 24 months.

Record DOI or URL, what the paper measured, and what sentence it forbids the writer to keep saying.

## Research brief

Write the brief before `article.md`. Default path:

```text
projects/biology-concept-learning/research/<id>-<slug>.md
```

The brief must contain:

- one reader question;
- four to six concept names that can become headings;
- the latest genome or structure paper, with DOI;
- a retired-sentence list (2010, 2017, and any later canon the new paper breaks);
- figure candidates that are actually open-license (Wikimedia / Smithsonian / explicit CC BY, including some *Nature* OA papers; not typical closed *PNAS* or *Science* panels).

Do not outline the article as `1856`, `1997`, `2010`, `2024`. If the brief looks like a chronology, rewrite the brief.

## Latest-paper gate

If the last 24 months produced a high-coverage genome or a paper that splits the taxon into regional groups, that paper must change a claim in the published article. A footnote, a final “also see,” or a 2025–2026 bucket heading does not pass.

For Neanderthals after March 2026, the default check is Massilani, Peyrégne, Iasi, Pääbo et al., *PNAS*, [10.1073/pnas.2534576123](https://doi.org/10.1073/pnas.2534576123) (Denisova 17 / D17; Eastern, Western, Western-derived clusters). Later genomes replace this default when they exist.

## What the brief is not

The brief is not a reader article. It may use dates, paper titles, and rejected outlines. The published article must still follow [new-concept-route.md](new-concept-route.md).
