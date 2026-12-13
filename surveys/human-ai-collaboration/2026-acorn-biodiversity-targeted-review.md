**English** | [日本語](2026-acorn-biodiversity-targeted-review.ja.md)

# ACORN: choosing which biodiversity observations experts review

## Overview

- ACORN uses continuous classifier scores as noisy evidence in a Bayesian occupancy model. Repeated observations help distinguish whether a species is present at a site from whether it was detected on a particular visit. Confirmed labels contribute directly to the occupancy model without counting their scores a second time as evidence of presence. The review policy ranks unreviewed observations by expected information gain for quantities such as site occupancy and covariate effects. [§3](https://arxiv.org/html/2609.25657v2)
- The authors simulated expert review using existing labels for 50 acoustic species and 25 camera-trap species. To reach site occupancy agreement of 0.90 with the fully labeled reference on acoustics, ACORN needed a median of 35 reviews per species versus 130 for the highest-classifier-score policy using the same continuous-score model. On camera traps at the stricter 0.95 threshold, the comparison was 50 versus 125. Each review was a recording or camera location-day. Acoustic detection-coefficient agreement went the other way at its all-coefficients-match threshold, with 45 reviews for ACORN versus 35 for highest-score review. [Table 1, §4 and Appendix A](https://arxiv.org/html/2609.25657v2)
- The reference is a Bernoulli occupancy model fitted to all available reviewed labels. Agreement measures recovery of that model’s estimates. It does not directly establish true occupancy or staff time saved. ACORN fits one species at a time, assumes occupancy is constant within the survey season, and needs repeated observations, covariates, and a classifier covering the target species. [§4.3, §6 and Appendix](https://arxiv.org/html/2609.25657v2)

## Six practical points

- Set the ecological quantity of interest before deciding which observations to verify.
- Preserve classifier scores and test their calibration on reviewed observations.
- Keep site presence and observation-level detection separate in the model.
- Compare against both random review and highest-score review at the same budget.
- Measure staff time and refitting time alongside the number of reviewed observations.
- Monitor changes in site estimates and coefficient conclusions before choosing a stopping point.

## Sources and verification scope

- Timm Haucke, Lauren Harrell, Justin Kay, Mary Clapp, and Sara Beery, [*Targeted Review for AI-Assisted Biodiversity Surveys: Active Continuous-Score Occupancy Modeling*](https://arxiv.org/abs/2609.25657v2), v2 dated 2026-12-01. Checked §§3–6, Table 1, the dataset and review details in the appendix, and the authors’ repository on 2026-12-13 JST. The code and experiment scripts are public. The evaluations were not rerun. [v2 full text](https://arxiv.org/html/2609.25657v2) · [Authors’ code](https://github.com/timmh/acorn)
