# Mathlib's citations

[`citations.jsonl`](citations.jsonl) has the citations of [Mathlib](https://github.com/leanprover-community/mathlib4)
master, with its Archive and Counterexamples, as
[Literature Links](https://github.com/mathlib-initiative/literature-links) annotations. Each line
links a work to the declaration or module that cites it, at a commit of Mathlib: a citation of
`docs/references.bib` in a docstring, such as `[Alon_1999]`, or a cross-reference tag, such as
`@[stacks 0014]`. Every Lean end takes its `type`, `uri` and the commit of Mathlib from
[`_defaults.json`](_defaults.json), as the
[spec](https://github.com/mathlib-initiative/literature-links/blob/main/docs/spec.md#folder-defaults)
says, so a reader of `citations.jsonl` applies that file too.
They come from Mathlib, and are under Mathlib's licence, Apache 2.0: see [`LICENSE`](LICENSE).

Every day, the `update` workflow exports them with `export_citations` and commits them, with the
`lean-toolchain` and `lake-manifest.json` that made them, when they change. To export them
yourself, after `lake update`:

```sh
lake exe cache get Mathlib Archive Counterexamples
lake exe export_citations --repo https://github.com/leanprover-community/mathlib4 \
  --commit $(git -C .lake/packages/mathlib rev-parse HEAD) \
  --bib .lake/packages/mathlib/docs/references.bib \
  --bibliography https://leanprover-community.github.io/mathlib4_docs/references.html \
  Mathlib Archive Counterexamples
```
