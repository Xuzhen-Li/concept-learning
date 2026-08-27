# Reader preview and citation gates

Use this file on `write-new-concept` after the draft exists. Article 22 showed that a Markdown-preview bug can hide the rest of the file even when the source is complete.

## Captions

Never nest journal italics inside an italic caption.

Bad: `*Sümer 2025 *Nature* Fig. 3*`  
The first `*` after `Nature` closes the span. Cursor preview then swallows later figures and the reference list.

Use a blockquote. Keep journal names in roman type.

```markdown
> Sümer et al. 2025, Nature Fig. 3. Ranis 13 / Zlatý kůň segments. CC BY 4.0.
```

The same rule applies to *Science*, *PNAS*, *PLOS Genetics*, and any other starred journal name.

## References

The reader article must have a visible bilingual heading:

```markdown
## References / 参考文献
```

`qc_gate.py` splits the body on `## References` or `## 参考文献`. Keep this heading form.

- Put a jump link near the opening question (`[参考文献](#references--参考文献)` or the rendered slug).
- Number body cites `[1]`, `[2]`, … and keep them 1:1 with the bibliography.
- Write bibliography lines as `1. Author. Title. Journal. year. DOI`.
- Do not use Markdown reference definitions (`[1]: https://...`) for the bibliography. Those turn later `[1]` cites into link defs and hide the list.

## Images

Preview stalls on multi-megabyte or 4000-px-wide panels.

- Prefer local copies under 1 MB and about 1600–1800 px on the long edge.
- Downscale museum photos and journal panels after download; keep the original URL in `figures/SOURCES.md`.
- Put a licensed paper figure next to the claim it supports. Do not dump four panels into a recap section.

## Ending

The last two sections are still argument. They are not a five-sentence recap.

- “How to read the report” must use the latest genome or structure paper to change a sentence.
- “What is still unknown” must name a real gap, not restate the introduction.
