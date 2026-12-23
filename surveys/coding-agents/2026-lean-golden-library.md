**English** | [日本語](2026-lean-golden-library.ja.md)

# Checking Lean definitions against the literature in a quantum topology library

## Overview

In a [guest article for Anthropic](https://www.anthropic.com/research/tools-for-a-golden-library), mathematician David Jordan describes using Claude and Lean to build a shared library of quantum topology. Lean can verify a proof of the encoded statement. Dropping a condition in translation can leave a valid proof of a weaker claim.

### Independent tests from the source

A cataloger builds tests from published examples without seeing the implementation. The author’s statements and associated definitions are locked once proof work starts. A referee compares natural-language readings of Lean with the source and plants errors to test the checks. An auditor looks across completed modules for missed problems. The lowest fidelity score among dependencies caps the score for a statement, helping prioritize review.

In one [audit entry](https://github.com/formal-math-library/quantum-topology/blob/4934c65/audit/known-faults.csv), the source addresses surface, line and point defects. The formal conditions allow a theory that assigns zero to all line and point defects. A practical response is to select examples that require meaningful behavior before looking at the implementation.

### What the 421 landmarks count

The [linked snapshot](https://github.com/formal-math-library/quantum-topology/blob/4934c65/README.md) classifies 380 of 421 landmarks as fully proved. Another 34 include unproved conjectures, five contain conflicts with the authors’ reading of the literature, and two contain an open or outstanding result. Statement files deliberately use `sorry`. Separate files provide proofs and checks of their types and axioms.

## Six practical steps

1. Record the source passage and interpretation.
2. Select examples and counterexamples independently.
3. Freeze statements and definitions when proof work begins.
4. Check that dropping a condition breaks a test.
5. Review axioms and source correspondence separately.
6. Publish known differences and gaps.

## Sources and scope

Added 2026-12-24 JST. Checked the article, pinned README, [audit guide](https://github.com/formal-math-library/quantum-topology/blob/4934c65/audit/README.md) and an example. AI performed most audits. The maintainers report no mathematical peer review of the proofs. No independent rebuild or proof validation.

[Topic index](README.md)
