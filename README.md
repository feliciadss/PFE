# PFE — Fisher Information and Covariate Effects in PK Models

This project studies how the Fisher Information Matrix (FIM) can predict uncertainty in covariate effects and support study planning in nonlinear mixed-effects pharmacokinetic models.

It is based on Fayette, Brendel and Mentré (2025), *Using Fisher Information Matrix to predict uncertainty in covariate effects and power to detect their relevance in Non-Linear Mixed Effect Models in pharmacometrics*.

## Objectives

- Understand the PK models, assumptions, and mathematical derivations.
- Examine how observed profiles, independent distributions, and copulas represent patient covariates.
- Connect Fisher information to standard errors, confidence intervals, test power, and required sample size.
- Assess the method through the paper’s controlled simulations and cabozantinib application.

## Workflow

1. Review the paper and its supporting references.
2. Work through the mathematical derivations and PFIM implementation.
3. Examine the data, model parameters, and simulation scenarios.
4. Compare Fisher predictions with results from simulated and refitted trials.
5. Discuss the findings, limitations, and implications for study design.

Statistical significance concerns whether a covariate coefficient differs from zero. Clinical relevance concerns whether its effect exceeds prespecified margins, assessed through a ratio of typical PK parameters.