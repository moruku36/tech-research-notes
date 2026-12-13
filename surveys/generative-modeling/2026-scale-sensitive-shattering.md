**English** | [日本語](2026-scale-sensitive-shattering.ja.md)

# Scale-sensitive shattering and the limits of statistical model evaluation

## Overview

- For bounded real-valued classes satisfying the paper’s measurability assumptions, Theorem 1 equates uniform convergence at scale γ, agnostic learning at scale γ/2 under absolute loss, and finite fat-shattering dimension at every γ′ strictly above γ. Fat-shattering counts how many points can realize every pattern of signs about individual thresholds with a margin. The convergence and learning scales each allow an arbitrary additional ε and a specified failure probability under i.i.d. sampling. [§1, Theorem 1 and §4.2](https://arxiv.org/html/2605.13684v2)
- With finite fat-shattering dimension d at the target scale, the paper gives sample bounds with leading dependence d/ε² up to logarithmic factors, suppressing the confidence and range dependence. The proof bounds empirical sup-norm covers directly. At fixed scales strictly above half the critical fat-shattering scale γ*, log cover size is O(log² n) up to 2γ*. Above 2γ*, the bound improves to O(log n). Some classes below γ* nearly attain the squared-log growth. The exact transition above γ* and sharp sample complexity remain open. [Theorem 2 and §§4.1–4.3](https://arxiv.org/html/2605.13684v2)
- For an integral probability metric (IPM) induced by bounded test functions, Theorem 3 says the numerical distance to the target distribution is either estimable, or the best general factor for comparing two candidate distributions is 3. The latter guarantee allows additive ε and high-probability failure tolerance. It bounds the selected candidate’s distance by three times the alternative’s distance plus ε. On finite domains every bounded IPM is estimable, with a general bound of O(N/ε²) samples at fixed confidence for a domain of size N. [§1.1, Theorem 3 and §5.2](https://arxiv.org/html/2605.13684v2)

## Six practical points

- Name the bounded test-function class before applying a distributional evaluation metric.
- Specify the tolerance for uniform convergence and the excess absolute loss separately.
- Keep the strict inequality γ′ > γ when applying the qualitative characterization.
- Report confidence and sample size alongside any stated error tolerance.
- Distinguish choosing between two candidates from estimating a numerical distance.
- Treat finite-domain and computation budgets as separate questions when using these bounds.

## Sources and verification scope

- Shashaank Aiyer, Yishay Mansour, Shay Moran, Han Shao, and Tom Waknine, [*Scale-Sensitive Shattering: Learnability and Evaluability at Optimal Scale*](https://arxiv.org/abs/2605.13684v2), v2 dated 2026-09-29. Checked the definitions, Theorems 1–3, and the corresponding proof sections on 2026-12-13 JST. This is a theoretical result. An independent proof audit was outside the reading scope. [v2 full text](https://arxiv.org/html/2605.13684v2)
- The earlier framework gives the evaluation setup and results for binary-valued test classes. [*A Theoretical Framework for Statistical Evaluability of Generative Models*](https://arxiv.org/abs/2604.05324)
