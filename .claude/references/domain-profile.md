# Domain Profile

<!--
HOW TO USE: This profile is pre-filled for Health Psychology / Physical Activity.
All agents read this file to calibrate their field-specific behavior.
-->

## Field

**Primary:** Health Psychology / Physical Activity and Mental Health
**Adjacent subfields:** Behavioral Medicine, Exercise Psychology, Public Health, Positive Psychology

---

## Target Journals (ranked by tier)

<!-- The Orchestrator uses this for journal selection. The Librarian prioritizes these in searches. -->

| Tier | Journals |
|------|----------|
| Top | Health Psychology (APA), Annals of Behavioral Medicine |
| Strong | International Journal of Behavioral Nutrition and Physical Activity, Psychology of Sport and Exercise |
| Good | Health Psychology Review, British Journal of Health Psychology |
| Broad | BMC Public Health, Preventive Medicine |

**NOTE:** Exclude ALL journals under MDPI and Frontiers publishers. Never cite or reference papers from these two publishers.

---

## Common Data Sources

<!-- Field-level instruments and datasets, not project-specific. -->

| Dataset / Instrument | Type | Access | Notes |
|----------------------|------|--------|-------|
| IPAQ | Self-report PA measure | Public instrument | Short/long forms; MET-minutes; Craig et al. (2003) |
| DASS-21 | Depression/Anxiety/Stress | Public instrument | 7 items per subscale; scores doubled for DASS-42 norms |
| Ryff PWB Scales | Psychological well-being | Licensed | 6 dimensions; 42/84-item versions |
| PANAS | Positive/Negative Affect | Public | 10+10 items; Watson et al. (1988) |
| PHQ-9 | Depression screening | Public | 9 items; clinical cutoffs |
| GAD-7 | Anxiety screening | Public | 7 items; clinical cutoffs |
| SF-36 / SF-12 | Health-related quality of life | Licensed | Physical + mental component scores |
| BRFSS | US population health survey | Public (CDC) | Large N; cross-sectional; behavioral risk factors |
| NHANES | US population survey | Public (CDC) | Accelerometer + survey; objective PA |

---

## Common Analysis Methods

<!-- The Strategist considers these first. The strategist-critic knows field-specific threats. -->

| Method | Typical Application | Key Assumption |
|--------|---------------------|----------------|
| Descriptive statistics | Sample characteristics, variable distributions | Appropriate summary statistics for data type |
| Multiple regression | Predicting outcomes from multiple predictors | Linearity, normality of residuals, homoscedasticity |
| Mediation (Baron & Kenny / Hayes PROCESS / SEM) | Testing indirect effects of X on Y through M | Temporal precedence; no unmeasured confounders |
| Moderation | Conditional effects (e.g., gender, age differences) | Interaction correctly specified; sufficient power |
| SEM / Path analysis | Testing complex theoretical models | Correct model specification; adequate sample size |
| CFA / Measurement model | Validating scale factor structure | Factor loadings > .40; adequate fit |
| Cross-lagged panel model (CLPM / RI-CLPM) | Temporal/causal ordering with longitudinal data | Stationarity; no time-varying confounders |
| Latent class analysis (LCA) | Identifying unobserved subgroups | Local independence; correct number of classes |
| Multi-group SEM | Testing invariance across groups | Configural → metric → scalar invariance |
| HLM / Multilevel modeling | Nested data (students in schools) | Random effects correctly specified |

---

## Field Conventions

<!-- The Coder and Writer follow these. The writer-critic checks for them. -->

- Report Cronbach's α (or McDonald's ω) for every scale used
- Report fit indices for all CFA/SEM: χ², df, CFI (≥.95), TLI (≥.95), RMSEA (≤.06 with 90% CI), SRMR (≤.08)
- Bootstrap indirect effects with ≥5,000 resamples for mediation
- Report standardized (β) alongside unstandardized (B) path coefficients
- APA 7th edition formatting throughout
- Tables follow APA format: no vertical lines, three horizontal rules only
- Report effect sizes (Cohen's d, η², R²) alongside p-values
- Address common method bias (Harman's single factor test or latent method factor)
- Cross-sectional designs: explicitly caveat against causal language
- Missing data: report pattern (MCAR/MAR/MNAR) and handling method (listwise/FIML/MI)
- Measurement invariance required before group comparisons in SEM
- For LCA: report fit indices (AIC, BIC, entropy, BLRT) for multiple class solutions
- For CLPM: report both autoregressive and cross-lagged paths
- Never cite papers from MDPI or Frontiers publishers

---

## Notation Conventions

<!-- The Writer and writer-critic enforce these. -->

| Symbol | Meaning | Anti-pattern |
|--------|---------|--------------|
| X | Independent/predictor variable | Don't use IV (confusion with instrumental variable) |
| M | Mediator variable | Don't use "mediating variable" |
| Y | Dependent/outcome variable | Don't use DV without definition |
| W | Moderator variable | — |
| a | Path from X to M | — |
| b | Path from M to Y (controlling for X) | — |
| c | Total effect of X on Y | — |
| c' | Direct effect of X on Y (controlling for M) | — |
| ab | Indirect effect (= a × b) | Don't call it "mediation effect" |
| β | Standardized path coefficient | Don't confuse with unstandardized B |
| B | Unstandardized path coefficient | — |
| α | Cronbach's alpha (reliability) | — |
| CFI, TLI, RMSEA, SRMR | Model fit indices | Always report all four together |

---

## Seminal References

<!-- The Librarian ensures these are cited when relevant. The strategist-critic knows their methods. -->

| Paper | Why It Matters |
|-------|----------------|
| Warburton et al. (2006) | PA health benefits evidence review |
| Rebar et al. (2015) | Meta-meta-analysis: PA on depression/anxiety |
| Hayes (2022) | Conditional process analysis standard |
| Baron & Kenny (1986) | Original mediation framework |
| Lovibond & Lovibond (1995) | DASS-21 development |
| Ryff (1989) | Psychological well-being 6-factor model |
| Craig et al. (2003) | IPAQ validation |
| Watson et al. (1988) | PANAS development |
| Preacher & Hayes (2008) | Bootstrap mediation testing |
| Hu & Bentler (1999) | CFA/SEM fit index cutoffs |
| Kline (2023) | SEM textbook reference |
| Hamaker et al. (2015) | RI-CLPM methodology |
| Nylund et al. (2007) | LCA class enumeration criteria |

---

## Theoretical Foundational References

<!-- Leave empty — not needed for applied empirical work. -->

---

## Paper Author Team

<!-- Leave empty. -->

---

## Field-Specific Referee Concerns

<!-- The domain-referee and methods-referee watch for these. -->

- "This is cross-sectional — you can't make causal claims"
- "Common method bias — all self-report from same source at same time"
- "Self-reported PA is unreliable — why not accelerometer?"
- "Why this depression measure and not [alternative]?"
- "Mediation requires temporal precedence — cross-sectional limitation"
- "Reverse causality? Depression → less PA, not just PA → less depression"
- "Effect sizes are small — clinically meaningful?"
- "Multiple testing — did you correct for familywise error?"
- "Measurement invariance not tested before group comparisons"
- "Sample generalizability — college students ≠ general population"
- "Why not use latent variables instead of observed composites?"
- "For LCA: how did you decide the number of classes?"
- "For CLPM: did you consider RI-CLPM to separate within/between effects?"

---

## Quality Tolerance Thresholds

<!-- Used by quality.md. -->

| Quantity | Tolerance | Rationale |
|----------|-----------|-----------|
| Factor loadings | ≥ 0.40 | Below this, item does not load adequately |
| CFI / TLI | ≥ 0.95 | Hu & Bentler (1999) |
| RMSEA | ≤ 0.06 | Hu & Bentler (1999) |
| SRMR | ≤ 0.08 | Hu & Bentler (1999) |
| Cronbach's α | ≥ 0.70 | Nunnally (1978) |
| Bootstrap resamples | ≥ 5,000 | Standard for indirect effects |
| Indirect effect CI | Must not include 0 | Significance criterion |
| LCA entropy | ≥ 0.80 | Adequate classification accuracy |
| N:parameter ratio (SEM) | ≥ 10:1 | Minimum for stable estimates |
