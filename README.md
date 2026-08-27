# concept-learning

Homemade Cursor skill. Biology and evolution concept lessons.

Two routes:

- `translate-next` — faithful translation of the next item in a managed series, then a meaning-preserving Chinese polish
- `write-new-concept` — a new source-grounded lesson: block the usual misread, one question, mechanism, one testable example, then the limit

It does not publish. It does not dump a concept card.

## Install

```bash
git clone https://github.com/Xuzhen-Li/concept-learning.git
mkdir -p ~/.cursor/skills
ln -sfn "$(pwd)/concept-learning" ~/.cursor/skills/concept-learning
```

This skill is not auto-attached. The agent must read `SKILL.md` first.

Point it at your series folder (manifest, glossary, status). If you do not have one, start a new `write-new-concept` lesson and keep sources next to the draft.

## Use

```text
/concept-learning write-new-concept: explain incomplete lineage sorting for a plant-genomics reader. Sources, a minimal example, and the limit.
```

```text
/concept-learning translate-next
```

Or: "Load concept-learning and run write-new-concept: …"

Do not start this skill with `/famous-people` or a request for a thin concept card.

More: [USAGE.md](USAGE.md). Route notes live in `references/`.
