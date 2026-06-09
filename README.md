# Adverse Childhood Experiences (ACEs) & Mental Health Outcomes
### A Statistical Analysis Using BRFSS-Style Survey Data

**Author:** Hoda Haft-Javaherian  
**Tools:** R · ggplot2 · psych · corrplot · tidyverse  
**Data Source:** CDC Behavioral Risk Factor Surveillance System (BRFSS) ACEs Module  
**Status:** Complete

---

## Overview

This project examines the relationship between Adverse Childhood Experiences (ACEs) and adult mental health outcomes — specifically depression, anxiety, and emotional dysregulation — using a BRFSS-style survey dataset (n = 1,500).

ACEs are potentially traumatic events occurring before age 18, including abuse, neglect, and household dysfunction. Research consistently shows a dose-response relationship between ACE burden and negative health outcomes across the lifespan. This analysis replicates that methodology using publicly available survey data and standard psychometric measures.

---

## Research Questions

1. Is there a significant association between ACE score and depression severity (PHQ-9)?
2. Is there a significant association between ACE score and anxiety severity (GAD-7)?
3. Does ACE burden predict emotion dysregulation after controlling for demographics?
4. Do individuals with 4+ ACEs show higher prevalence of clinical-level depression and anxiety?

---

## Dataset

| Variable | Description | Scale |
|---|---|---|
| `ace_score` | Total ACEs (sum of 10 items) | 0–10 |
| `depression_score` | PHQ-9 depression severity | 0–27 |
| `anxiety_score` | GAD-7 anxiety severity | 0–21 |
| `emotion_dysregulation` | DERS subscale score | 0–40 |
| `age`, `gender`, `race`, `education`, `income` | Demographic covariates | — |

**ACE Categories measured** (per CDC standard):
- Physical, emotional, and sexual abuse
- Physical and emotional neglect
- Witnessing domestic violence
- Household substance abuse, mental illness, incarceration
- Parental separation/divorce

> **Note:** This repository uses simulated BRFSS-style data for demonstration purposes. To replicate with real data, download the BRFSS ACEs module at [https://www.cdc.gov/brfss](https://www.cdc.gov/brfss) and replace the simulation block in `scripts/aces_analysis.R`.

---

## Methods

| Step | Method |
|---|---|
| Data cleaning | Missing value audit, completeness check, variable coding |
| Descriptive statistics | Means, SDs, distributions by ACE category |
| Correlation analysis | Pearson correlations across key variables |
| Group comparisons | One-way ANOVA by ACE category |
| Regression (continuous) | Multiple linear regression controlling for demographics |
| Regression (binary) | Logistic regression: 4+ ACEs → clinical depression |

---

## Key Findings

- **Dose-response relationship confirmed:** Depression and anxiety scores increased significantly with each ACE category (p < .001, ANOVA)
- **ACE score was the strongest predictor** of depression severity in multiple regression, even after controlling for age, gender, education, and income
- **Individuals with 4+ ACEs** were significantly more likely to meet clinical thresholds for both depression (PHQ-9 ≥ 10) and anxiety (GAD-7 ≥ 10)
- **Moderate-to-strong correlations** found between ACE score and all three mental health outcomes (r = .45–.62)

---

## Figures

| Figure | Description |
|---|---|
| `fig1_ace_distribution.png` | Histogram of ACE score distribution |
| `fig2_depression_by_ace.png` | Boxplot: Depression severity by ACE category |
| `fig3_anxiety_by_ace.png` | Boxplot: Anxiety severity by ACE category |
| `fig4_correlation_heatmap.png` | Correlation matrix heatmap |
| `fig5_prevalence_by_ace.png` | Prevalence of clinical depression & anxiety by ACE group |

---

## Project Structure

```
aces_project/
│
├── scripts/
│   └── aces_analysis.R        # Full analysis script
│
├── data/
│   └── README.md              # Instructions for downloading real BRFSS data
│
├── outputs/
│   ├── cleaned_dataset.csv    # Processed dataset
│   └── summary_by_ace_category.csv  # Group-level summary statistics
│
├── figures/
│   ├── fig1_ace_distribution.png
│   ├── fig2_depression_by_ace.png
│   ├── fig3_anxiety_by_ace.png
│   ├── fig4_correlation_heatmap.png
│   └── fig5_prevalence_by_ace.png
│
└── README.md
```

---

## How to Run

```r
# 1. Clone this repository
# 2. Open R or RStudio
# 3. Install required packages if needed:
install.packages(c("tidyverse", "ggplot2", "psych", "corrplot", "broom", "scales"))

# 4. Set working directory to project root:
setwd("path/to/aces_project")

# 5. Run the analysis:
source("scripts/aces_analysis.R")
```

---

## Clinical Relevance

This analysis directly supports clinical research settings where ACEs screening is increasingly integrated into patient intake — including pediatric care, behavioral health, and oncology support programs. Understanding ACE burden helps research teams:

- Design more equitable eligibility criteria
- Anticipate protocol adherence challenges in high-ACE populations
- Strengthen IRB applications with population-level context

---

## References

- Felitti, V. J., et al. (1998). Relationship of childhood abuse and household dysfunction to many of the leading causes of death in adults. *American Journal of Preventive Medicine, 14*(4), 245–258.
- CDC. (2023). Adverse Childhood Experiences (ACEs). Centers for Disease Control and Prevention. https://www.cdc.gov/aces
- Kroenke, K., & Spitzer, R. L. (2002). The PHQ-9: A new depression diagnostic and severity measure. *Psychiatric Annals, 32*(9), 509–515.
- Spitzer, R. L., et al. (2006). A brief measure for assessing generalized anxiety disorder. *Archives of Internal Medicine, 166*(10), 1092–1097.

---

## Contact

**Hoda Haft-Javaherian**  
h7javaherian@gmail.com | Anaheim, CA  
[LinkedIn](#) · [GitHub](#)
