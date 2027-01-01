# Origin

**Sourced.** This folder is vendored verbatim from two upstream projects.

| file here | upstream | commit | path in that repo | licence |
|---|---|---|---|---|
| `commands/research.md` | `Marazii/research-co-pilot` | `f824e6c1a7d243c5b6efa0765f302fc68a7e5ae8` | `commands/research.md` | MIT |
| `commands/review.md` | `cameronfreer/lean4-skills` | `3f913c66251b` | `plugins/lean4/commands/review.md` | MIT |
| `commands/checkpoint.md` | `cameronfreer/lean4-skills` | `3f913c66251b` | `plugins/lean4/commands/checkpoint.md` | MIT |
| `commands/diagnose.md` | `cameronfreer/lean4-skills` | `3f913c66251b` | `plugins/lean4/commands/diagnose.md` | MIT |
| `commands/INSTALLATION.md` is at `INSTALLATION.md` in this repository | `cameronfreer/lean4-skills` | `3f913c66251b` | `INSTALLATION.md` | MIT |

- Vendored: 2026-12-29
- Modifications: none

Every file above is byte-for-byte as upstream at those commits. Both licence texts are in
`LICENSE-UPSTREAM`, lean4-skills first.

One consequence of the layout change, recorded rather than edited: `commands/diagnose.md`
links `../../../INSTALLATION.md`, which upstream resolves to the root of `lean4-skills`
where `INSTALLATION.md` sits. Here `commands/` is at the repository root, so the same
three-level link points one directory above it. `INSTALLATION.md` is at the root of this
repository and the link is listed in `link-exceptions.txt` rather than rewritten, because
the file is vendored verbatim and a local edit would end that.
