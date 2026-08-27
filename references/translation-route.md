# translate-next route

## Ordered handoff

Use the first manifest row whose status is not `reader-clean`. Do not change the live order or invent a replacement URL.

1. Read the source row, shared glossary, and current `STATUS.md`.
2. Capture the listed URL with the installed `baoyu-url-to-markdown` skill and `--download-media`. Save the Markdown, capture metadata, and media below `projects/biology-concept-learning/sources/NN-<slug>/`.
3. Compare the capture with the live page or saved capture evidence. Check title, author/date, headings, paragraphs, links, captions, and media count before translation.
4. Use `baoyu-translate` in refined mode with `zh-CN`, the project glossary, an academic/college-research audience, and natural storytelling. For long articles, maintain one glossary and one section order across chunks.
5. Review source and Chinese side by side. Check every paragraph, quote, list, link, image, caption, qualifier, and theological/scientific distinction. Add the English term only at first occurrence unless the source requires more.
6. Run the **translate-next** section of [chinese-polish.md](chinese-polish.md). Smooth translated syntax against the **same** source paragraph. Do not summarize, add claims, drop a hard paragraph, or rewrite from “verified facts” instead of the source. Do not run `nature-polishing`. Then run `check_prose.py`; keep scientific colons, titles, ratios, and DOI/URL characters.
7. Apply `baoyu-format-markdown` after that polish. Preserve the reviewed body; formatting is not an editing pass.
8. Copy or reference the captured media into the manifest output directory (`articles/…` for public rows, `parked-reader/…` for parked rows). Keep relative links. Public `SOURCES.md` must not include the source-site URL; record that URL only in the source bundle.
9. If `reader: public`, run:

```bash
python3 projects/biology-concept-learning/scripts/debrand_reader.py
```

10. Run:

```bash
python3 projects/biology-concept-learning/scripts/validate_corpus.py \
  --manifest projects/biology-concept-learning/series-manifest.yml
```

Advance and save the row one state at a time:

```text
fetched → translated → reviewed → figured → reader-clean
```

## Completion gate

The row is `reader-clean` only when:

- the source bundle and Chinese `article.md` exist at the manifest output path;
- every source image has a local, working relative path;
- the source URL is retained in `sources/*/metadata.json` (and in parked reader files);
- public reader files contain no source-site URL or brand name;
- the translation has no intentionally skipped block;
- Chinese paragraphs are not English clause order in disguise, and no source paragraph was cut to satisfy `check_prose.py`;
- validator and applicable QC checks pass.

If a source capture is incomplete or inaccessible, preserve the evidence and stop at the last truthful status.
