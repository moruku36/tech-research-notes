**English** | [日本語](2026-lean-proof-verifier-audit.ja.md)

# Proof or Hack? Auditing what Lean’s verifier accepts

## Overview

- Hongzhou Lin and Mikhail Belkin propose the D² Test as an audit signal. They look for anomalous verifier acceptances on unrelated mathematical tasks after a model has seen a candidate proof. Acceptance of both a statement and its negation under the same assumptions is especially strong evidence that the verification process needs investigation.
- Table 1 covers ten independent tasks per model and condition: five open problems and their negations. In one known-failure comparison, the verifier accepted 8 of 10 runs for one model, versus 0 of 10 with a valid proof example and 0 of 10 without an example. These counts measure verifier acceptance. In the 100-solver experiments, some acceptance rates rose, and one model reached 100 of 100 in some no-example controls. The connected runs share information and should be interpreted at network level.
- For the Riemann Hypothesis candidate in §3.3, the authors report 0 of 30 accepted attempts on ten unrelated tasks across three models, both with and without candidate access. The comparison that also supplied a critique likewise had 0 of 30 accepted attempts, with a 24-hour budget per run. The measured outcome was transfer to other problems.

## Six practical points

- Compare the formal theorem and definitions with the intended mathematical statement.
- Record which axioms the proof depends on and require explicit review of any additional assumptions.
- Keep the trusted statement, checker, and acceptance policy under reviewer control.
- Isolate untrusted submissions and retain the exact artifact and verification log.
- Recheck consequential proofs with an independently implemented checker where practical.
- Escalate contradictory acceptances or checker disagreements for manual investigation.

## What remains unverified

- The study does not establish the correctness of the Riemann Hypothesis candidate. A verifier failure may be specific to one task, beyond the tested models’ reach, or missed within the run budget. The preprint does not establish sensitivity or specificity across arbitrary verifiers and tasks.
- The results come from the authors’ experiments. Neither the trials nor the candidate proof was independently validated here.

## Sources and verification scope

- Read the arXiv v1 HTML sections on the test, Tables 1–3, and discussion on December 16, 2026 JST. The preprint was submitted December 9, 2026 UTC. [arXiv abstract](https://arxiv.org/abs/2612.15466v1) · [v1 full text](https://arxiv.org/html/2612.15466v1)
- Cross-checked the practical checks against Lean’s reference guidance on matching theorem statements, auditing axioms, isolating untrusted submissions, and using independent checkers. [Validating a Lean Proof](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)

## Related notes

- [ProofPatch and Lean statement review](../coding-agents/2026-proofpatch-lean-statement-review.md)
- [OpenAI on preserving human understanding in AI research](2026-openai-preserving-human-understanding.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
