# lord-research-math

The full research lifecycle plus the skills a mathematics paper runs on: symbolic computation, formal proof in Lean 4, and the checkers that re-derive a claim instead of trusting it.

For A project whose output is a theorem, a proof, a derivation or a counterexample: a pure or applied mathematics paper, a theory chapter, a formalisation, a methods paper built on a derivation.

This repository is self-contained: 9 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-math
cd lord-research-math
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Symbolic and numerical work: `sympy`, `symbolic-check`, `numerical-check`.
- Proof: `lean4` for formalisation in Lean 4 and mathlib, `math-proof` for drafting a rigorous proof, `lean-check` for checking Lean code that accompanies a paper.
- Re-derivation and verification: `derivation-verify`, `verify-math`, `proof-readability`.
- The core's `proof-derivation-forensics` audits a derivation line by line and is the natural checker beside all of the above.

## Field skills in this repository (9)

| Skill | What it does |
|---|---|
| `derivation-verify` | Verify a formula, identity, bound, sign or branch choice before relying on it. For literature reproduction, compare an independent derivation with... |
| `lean-check` | Formalize a self-authored lemma or theorem in Lean 4/mathlib and require a clean `lake build` without `sorry`. Use when the mathematical claim can be... |
| `lean4` | Use when editing .lean files, debugging Lean 4 builds (type mismatch, sorry, failed to synthesize instance, axiom warnings, lake build errors),... |
| `math-proof` | Write clear, detailed mathematical proofs for academic papers. Use when |
| `numerical-check` | Numerically stress-test a self-authored mathematical claim over its parameter space to seek counterexamples or characterize violations. Use when... |
| `proof-readability` | Improve the exposition and readability of a mathematical proof already verified as correct without changing its mathematics. Use when polishing a... |
| `symbolic-check` | Use SymPy to prove or refute a self-authored algebraic identity, derivative, limit, comparative-static sign, or closed form. Use when exact symbolic... |
| `sympy` | Performs exact symbolic mathematics with SymPy for algebra, calculus, equation solving, symbolic linear algebra, physics, and lambdify or LaTeX code... |
| `verify-math` | Verify a self-authored mathematical result end to end by routing claims across adversarial review, numerical falsification, symbolic or CAS checks,... |

## What this repository does not cover

- No Isabelle, Coq, Agda or HOL tooling: only Lean 4 was found with a usable skill.
- No computer-algebra beyond SymPy: no Mathematica, Maple or Sage skill.
- No combinatorics or number-theory data tooling (OEIS, LMFDB).

## How this pipeline changes for this field

Mathematics changes the pipeline most at the analysis and review stages. There is no experiment to run and no dataset to leak, so the run stage collapses into symbolic and numerical checking: `symbolic-check` and `numerical-check` take the place that `data-leakage-audit` and `experiment-audit` hold in a data-driven field. The writing stage is dominated by the proof itself, so `proof-readability` and the core's `proof-derivation-forensics` are the checkers that matter, and a referee will read the definitions before the results. Where a formalisation exists, `lean4` gives a stronger check than any reviewer, but it also fixes the statement, so the design stage has to settle definitions before formalisation starts. The field layer is moderate: symbolic and Lean tooling are covered, Isabelle and the computer-algebra systems other than SymPy are not.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: 9 MIT for the 9 field skills, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
