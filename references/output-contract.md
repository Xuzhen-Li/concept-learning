# Output contract

## Series translation package

For a manifest row `NN-<slug>`, the package is:

```text
projects/biology-concept-learning/sources/NN-<slug>/
├── article.md
├── figures/
└── capture metadata

articles/biology-concept-learning/NN-<slug>/
├── article.md
├── figures/
│   ├── local media
│   └── SOURCES.md
└── optional reviewed intermediates
```

The source Markdown is preserved as captured. Public reader files drop source-site URL, brand name, and author; they keep natural Chinese, source order, examples, citations, image positions, captions, and qualifications. Parked reader files keep full attribution. Source URLs live in `sources/*/metadata.json`.

## Status evidence

The manifest and `STATUS.md` must agree. A row can move only after the evidence for the previous state is saved:

```text
fetched       source bundle inspected
translated    complete Chinese body exists
reviewed      source-to-translation review recorded
figured       media and captions packaged
reader-clean  validator/QC/link checks pass
```

`published` is never a project state.

## New concept package

An original concept article has a single canonical destination selected by the Topic-First rules. It includes:

- a clear learner question and English Summary;
- source/DOI evidence for factual claims;
- stable terminology and relative internal links;
- figure source/license notes when figures are used;
- for hot topics, existing open-license figures rather than invented schematics;
- a statement of uncertainty where evidence is incomplete;
- a visible `## References / 参考文献` heading and `[n]` cites that match the bibliography;
- `>` captions with journal names in roman type, per [reader-preview.md](reader-preview.md);
- local figures small enough for Markdown preview (prefer <1 MB, ~1600–1800 px);
- a pass on the hold-out table in [series-style.md](series-style.md) (spine named as 08 / 13 / 16, no copied exemplar sentences);
- a pass on [chinese-polish.md](chinese-polish.md) (no English clause order, no editorial asides; `check_prose.py` last).

For a hot topic, also keep a research brief at `projects/biology-concept-learning/research/<id>-<slug>.md`. The brief may use dates. The reader article may not use year-range headings.

A new-concept draft is not `reader-clean` if any H2 or H3 is a year heading, if a high-coverage genome of that taxon from the last 24 months was not used to change a claim, if the last sections are only a recap, if nested italics hide the preview, if the series-style hold-out fails, or if Chinese polish still finds translated syntax.

Do not copy a full source article into an index, analysis, or craft note. Link to the canonical file instead.
