# Changelog

## v1.0.0 - 2026-12-28

First release of this repository as its own area.

- Shared lifecycle pipeline at core commit `d67fd6b` (d67fd6b866dce621627515ed32f5d143d8ca2208): the entry interview and project branch, the doer/checker pairs, and the nine-seat review panel.
- 8 field skills vendored byte-for-byte from `K-Dense-AI/scientific-agent-skills` at `e4e38c16181e`; `cameronfreer/lean4-skills` at `3f913c66251b`; `fkguo/nullius` at `3188486f1eaf`; `flonat/flonat-research` at `1718155d1510`, each with `ORIGIN.md` and `LICENSE-UPSTREAM`.
- `CREDITS.md` and `upstream.lock` cover every vendored skill, including the field layer.
- `skills.json`: one machine-readable entry per skill, with stage, input, hand-off and boundary.
- MIT for the pipeline and everything written here.
