# Adverse Childhood Experiences (ACEs) & Mental Health Outcomes
**An R-based statistical analysis using simulated BRFSS-style survey data**

**Tools:** R · tidyverse · ggplot2 · psych · corrplot · broom
**Status:** Complete (methods demonstration on simulated data)

## Summary
This project analyzes how adverse childhood experiences (ACEs) relate to adult depression, anxiety, and emotion dysregulation. It uses a simulated dataset (n = 1,500) modeled on the structure of the CDC's Behavioral Risk Factor Surveillance System (BRFSS) ACEs module, with standard clinical measures (PHQ-9, GAD-7, DERS).

> **Data note:** The data are simulated for demonstration. Results show that the analysis pipeline works as designed, not new empirical findings. The simulation was built to reflect the dose-response pattern in the published literature (Felitti et al., 1998). To replicate with real data, see `data/README.md`.

## Background
ACEs are potentially traumatic events before age 18, including abuse, neglect, and household dysfunction. Prior research shows that higher ACE counts are linked to worse health outcomes across the lifespan. This project applies that methodology end to end: cleaning, description, inference, and visualization.

## Research Questions
1. Is ACE score associated with depression severity (PHQ-9)?
2. Is ACE score associated with anxiety severity (GAD-7)?
3. Does ACE burden predict emotion dysregulation after controlling for demographics?
4. Do individuals with 4+ ACEs show a higher prevalence of clinical-level depression and anxiety (score ≥ 10)?

## Data
| Variable | Description | Range |
|---|---|---|
| `ace_score` | Total ACEs (sum of 10 items) | 0–10 |
| `depression_score` | PHQ-9 depression severity | 0–27 |
| `anxiety_score` | GAD-7 anxiety severity | 0–21 |
| `emotion_dysregulation` | DERS subscale score | 0–40 |
| `age`, `gender`, `race`, `education`, `income` | Demographic covariates | — |

**ACE categories (CDC standard):** physical, emotional, and sexual abuse; physical and emotional neglect; witnessing domestic violence; household substance abuse, mental illness, or incarceration; parental separation/divorce.

**Simulation approach:** [One or two sentences: how you generated the data, e.g., distributions used and how ACE score influences outcomes, plus the random seed.]

## Methods
| Step | Approach |
|---|---|
| Data cleaning | Missing-value audit, completeness checks, variable coding |
| Descriptives | Means, SDs, and distributions by ACE category |
| Correlation | Pearson correlations across key variables |
| Group comparison | One-way ANOVA across ACE categories |
| Linear regression | Multiple regression controlling for demographics |
| Logistic regression | Odds of clinical depression with 4+ ACEs |

## Results (on simulated data)
- **Dose-response pattern:** Depression and anxiety scores rose across ACE categories (ANOVA, p < .001).
- **Strongest predictor:** ACE score was the strongest predictor of depression severity after adjusting for age, gender, education, and income.
- **Clinical thresholds:** Individuals with 4+ ACEs were significantly more likely to meet thresholds for depression (PHQ-9 ≥ 10) and anxiety (GAD-7 ≥ 10).
- **Correlations:** ACE score correlated moderately to strongly with all three outcomes (r = .45–.62).

## Limitations
- Simulated data reflect assumptions built into the model, so effect sizes are not generalizable.
- Cross-sectional survey data cannot establish causation.
- ACE and symptom measures are self-reported, which introduces recall and reporting bias.
- Real BRFSS data would require survey weights and handling of complex sampling.

## Figures
| File | Description |
|---|---|
| `fig1_ace_distribution.png` | Distribution of ACE scores |
| `fig2_depression_by_ace.png` | Depression severity by ACE category |
| `fig3_anxiety_by_ace.png` | Anxiety severity by ACE category |
| `fig4_correlation_heatmap.png` | Correlation matrix |
| `fig5_prevalence_by_ace.png` | Clinical depression and anxiety prevalence by ACE group |

## Project Structure
(keep your tree as is)

## How to Run
(keep your steps as is)

## Why This Matters
ACEs screening is increasingly part of intake in pediatric care, behavioral health, and oncology support programs. Understanding ACE burden helps research teams design more equitable eligibility criteria, anticipate adherence challenges, and strengthen IRB applications with population-level context.

## References
(keep your four references as is)

## Contact
Hoda Haft-Javaherian · Anaheim, CA · [LinkedIn link]
