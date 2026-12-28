# Origin

**Sourced.** This folder is vendored verbatim from another project.

- Upstream: `cameronfreer/lean4-skills`
- Commit: `3f913c66251b`
- Licence: MIT (full text in `LICENSE-UPSTREAM`)
- Path in that repo: `plugins/lean4/skills/lean4`
- Vendored: 2026-12-28
- Modifications: none

Every upstream file below this folder is byte-for-byte as upstream at that commit, apart from
`ORIGIN.md` and `LICENSE-UPSTREAM`, which were added here. Nothing in this folder is original to
this repository, and nothing in it should be edited in place: send fixes upstream, or record a patch
and say so here.

To check the copy against upstream:

```bash
git clone https://github.com/cameronfreer/lean4-skills /tmp/up && cd /tmp/up && git checkout 3f913c66251b
diff -r --exclude=.git --exclude=ORIGIN.md --exclude=LICENSE-UPSTREAM /tmp/up/plugins/lean4/skills/lean4 plugins/lean4/skills/lean4
```
