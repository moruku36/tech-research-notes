**English** | [日本語](2026-karamage-lean-guide-authorization.ja.md)

# A Lean 4 introduction for checking authorization logic

## Overview

karamage’s December 18 Zenn book introduces Lean 4 for software engineers using authorization rules as its worked example. The public material explains why example-based tests can miss a policy interaction and shows a small Boolean authorization function in the Lean web editor. The contents list extends the example to rule lists, specification review, and CI. [Book and contents](https://zenn.dev/karamage/books/bd6fad78f81c42) · [Public introduction](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/64f453)

## Six practical points

1. Write expected authorization outcomes independently of the implementation. The opening chapter uses a case where a valid test suite misses a policy conflict. Decide how explicit denial, valid permission, and absence of applicable rules should behave before asking an assistant to produce code or tests. [Public motivation chapter](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/376950)
2. Start with a small pure function. The browser chapter evaluates the four combinations of two Boolean inputs, inspects the type, and gives small proof examples. Use the exercise to learn what evaluation, a type check, and a proof establish, and keep runtime integration tests for the code that supplies those inputs. [Public browser chapter](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/e462a0) · [Lean web editor](https://live.lean-lang.org/)
3. Check for a specification that accepts an implementation which always denies. A theorem that only requires refusal when a denial applies leaves other outcomes unrestricted. Specify when a valid permission must succeed and what to do if no rule applies. The book lists this topic in a paid chapter, and the public motivation chapter states the intended outcomes. [Contents](https://zenn.dev/karamage/books/bd6fad78f81c42) · [Public motivation chapter](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/376950)
4. Review assumptions as well as the theorem statement. Lean’s documentation explains how to inspect transitive axiom dependencies with #print axioms and how sorryAx indicates an incomplete dependency. For independent checking, pin the toolchain and use the reference’s validation guidance. [Lean proof validation](https://lean-lang.org/doc/reference/latest/ValidatingProofs/)
5. Map the proven function to the deployed authorization path. Check that the runtime extracts identities and applicable rules according to the modeled assumptions and invokes the reviewed function. Exercise configuration changes and system boundaries with integration tests. The public browser example covers two supplied flags. Cedar’s documentation describes differential testing between its Lean model and its production Rust engine. [Public browser chapter](https://zenn.dev/karamage/books/bd6fad78f81c42/viewer/e462a0) · [Cedar verification](https://docs.cedarpolicy.com/other/security.html)
6. Distinguish a formal proof check from broader review. The book cites the Alpöge Riemann work. The Lean FRO and Mathlib Initiative published their verification of the statement and proof on November 21. The Clay Mathematics Institute describes rigorous human understanding as ongoing. Use the example to distinguish checking a formal statement, understanding the argument, and meeting wider acceptance criteria. [Lean and Mathlib joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) · [Clay Mathematics Institute](https://www.claymath.org/news/millennium-prize-problems-update/)

## Sources and verification scope

On December 19, 2026 JST, read the public landing page and the three freely available chapter texts. Checked the contents for the paid chapters, whose bodies were not accessed. Reviewed the relevant Lean documentation and the mathematics statements cited above. The book examples and CI workflow were not run.

## Related notes

- [Lean statement review with ProofPatch](2026-proofpatch-lean-statement-review.md)
- [Auditing what Lean’s verifier accepts](../agent-safety/2026-lean-proof-verifier-audit.md)

[Theme index](README.md) | [Reading list](../../docs/reading-list.md)
