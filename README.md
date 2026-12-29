# lord-research-math

Nine agent skills for a mathematics paper, on top of the 128-skill research pipeline: symbolic and numerical checking, proof writing, formalisation in Lean 4, and checkers that re-derive a claim instead of taking it on trust.

It is for work whose output is a theorem, a derivation, a bound or a counterexample: a pure or applied mathematics paper, a theory chapter, a formalisation. A referee reads the definitions before the results, so this pipeline is weighted towards checking the statement and each step rather than towards running experiments.

The nine field skills below are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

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

- Symbolic work: `sympy` for exact algebra, calculus and closed forms, `symbolic-check` to prove or refute a single identity, derivative, limit or comparative-static sign.
- Numerical falsification: `numerical-check` searches a claim's parameter space for counterexamples.
- Proofs: `math-proof` for drafting a rigorous proof, `proof-readability` for the exposition once the proof is correct.
- Formalisation: `lean4` for Lean 4 and mathlib work, `lean-check` to require a clean `lake build` with no `sorry`.
- End-to-end verification: `verify-math` routes a result across adversarial review, numerical falsification and a CAS check; `derivation-verify` checks one step at a time.
- From the core: `proof-derivation-forensics` audits a derivation line by line and is the natural checker beside all of the above.

## Field skills in this repository (9)

| Skill | What it does |
|---|---|
| `derivation-verify` | Verify a formula, identity, bound, sign or branch choice before relying on it. |
| `lean-check` | Formalize a self-authored lemma or theorem in Lean 4/mathlib and require a clean `lake build` without `sorry`. |
| `lean4` | Use when editing .lean files, debugging Lean 4 builds (type mismatch, sorry, failed to synthesize instance, axiom warnings, lake build errors), searching mathlib for lemmas, formalizing mathematics in Lean, finding a ... |
| `math-proof` | Write clear, detailed mathematical proofs for academic papers. |
| `numerical-check` | Numerically stress-test a self-authored mathematical claim over its parameter space to seek counterexamples or characterize violations. |
| `proof-readability` | Improve the exposition and readability of a mathematical proof already verified as correct without changing its mathematics. |
| `symbolic-check` | Use SymPy to prove or refute a self-authored algebraic identity, derivative, limit, comparative-static sign, or closed form. |
| `sympy` | Performs exact symbolic mathematics with SymPy for algebra, calculus, equation solving, symbolic linear algebra, physics, and lambdify or LaTeX code generation. |
| `verify-math` | Verify a self-authored mathematical result end to end by routing claims across adversarial review, numerical falsification, symbolic or CAS checks, and Lean, then aggregating one report. |

## What this repository does not cover

- No Isabelle, Coq, Agda or HOL tooling: only Lean 4 was found with a usable skill.
- No computer algebra beyond SymPy: no Mathematica, Maple or Sage skill.
- No combinatorics or number-theory data tooling (OEIS, LMFDB).
- No empirical or statistical work: a paper with data belongs in the machine-learning, social-science or bio repository, not here.

## How this pipeline changes for this field

Mathematics changes the pipeline most at the analysis and review stages. There is no experiment to run and no dataset to leak, so the run stage collapses into symbolic and numerical checking: `symbolic-check` and `numerical-check` take the place that `data-leakage-audit` and `experiment-audit` hold in a data-driven field. The writing stage is dominated by the proof itself, so `proof-readability` and the core's `proof-derivation-forensics` are the checkers that matter. Where a formalisation exists, `lean4` gives a stronger check than any reviewer, but it also fixes the statement, so the design stage has to settle definitions before formalisation starts.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for all nine field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
