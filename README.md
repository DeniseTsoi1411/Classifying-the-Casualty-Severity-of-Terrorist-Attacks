# How Deadly Will It Be? Classifying the Casualty Severity of Terrorist Attacks

Can the characteristics of a terrorist attack (how it was carried out, the weapon, the target and the location) predict how many people it will hurt? This project trains and compares five classifiers on 50 years of the Global Terrorism Database (GTD) to sort attacks into four severity classes.

> **Group project.** Completed by a team of 5 students for [UNIT CODE – Unit name] at the University of Sydney (Semester 2, 2026). Shared here as part of my portfolio, with the team's agreement. My contributions are listed [below](#my-contributions).

**[View the full report](terrorism_casualty_severity.html)**: download it, or see [Viewing the report](#viewing-the-report).

## Why it matters

When an attack is reported, hospitals, ambulance services and police must commit resources before the true toll is known. A model that benchmarks an attack against comparable past events supports two decisions:

- **Response planning.** Escalate immediately when an attack's profile resembles past mass-casualty events.
- **After-action review.** Ask whether an attack was *more or less* severe than its profile predicted, and why.

| Class | None | Low | Moderate | High |
|---|---|---|---|---|
| Casualties (killed + wounded) | 0 | 1–4 | 5–10 | >10 |

## Results

The tuned **random forest** was selected on 5-fold cross-validation, then evaluated once on a held-out test set of 31,818 attacks:

| Metric | Random forest | Majority-class baseline |
|---|---|---|
| Accuracy | **70.4%** | 40.2% |
| Macro-F1 | **0.620** | – |
| High-casualty recall | **60%** | 0% |

Cross-validated comparison of all five models (127,281 training attacks):

| Model | Tuned macro-F1 | Accuracy | High recall |
|---|---|---|---|
| **Random forest** | **0.616** | **0.700** | 0.588 |
| XGBoost | 0.598 | 0.671 | **0.630** |
| Multinomial logistic (elastic net) | 0.551 | 0.621 | 0.585 |
| Decision tree | 0.547 | 0.683 | 0.402 |
| Categorical Naive Bayes | 0.521 | 0.605 | 0.386 |

<img src="figures/confusion_matrix.png" width="650" alt="Test-set confusion matrix for the random forest">

### Key findings

- **How an attack is carried out matters most.** Attack type and weapon were the strongest predictors, followed by location, year and target.
- **Features beat algorithms.** Expanding from 4 to 26 engineered predictors raised the forest's macro-F1 from 0.46 to 0.58. That's a bigger gain than the gap between the best and worst of the five models.
- **Class weighting was the most important tuning decision.** It cut the share of mass-casualty attacks misread as None/Low from 50% to 21%, at a cost of about 4 points of accuracy.

<img src="figures/feature_importance.png" width="700" alt="Permutation importance of the top 12 predictors">

## Method

1. **Cleaning.** Started from 209,706 attacks (1970–2020). Dropped records with unknown casualty counts (blank means "unknown", not zero) and records flagged as doubtful terrorism, leaving 159,099 attacks.
2. **Leakage control.** Removed casualty counts, `success`, property damage and hostage outcomes, which all encode the outcome. Stratified 80/20 train/test split. Category grouping and coordinate imputation are learned on training data only and re-fitted inside every CV fold.
3. **Feature engineering.** 26 predictors, including:
   - grouped high-cardinality categories (e.g. the top 25 of 3,310 perpetrator groups)
   - binned perpetrator counts
   - a foreign-target flag
   - multi-weapon/multi-target counts
   - an imputed-coordinate flag
4. **Dimension reduction check.** PCA on the 191 one-hot columns: variance was spread thinly and the components didn't separate the classes, so the interpretable predictors were kept.
5. **Models.**
   - Multinomial logistic regression (`glmnet`)
   - Decision tree (`rpart`)
   - Random forest (`ranger`)
   - XGBoost
   - Categorical Naive Bayes
6. **Tuning.** Grid search over 44 configurations with 5-fold stratified CV on a 30,000-row stratified subsample. Selection by macro-F1, with class weighting (none vs balanced) tuned as a hyperparameter.

## Repository structure

```
├── terrorism_casualty_severity.Rmd    # full analysis: cleaning, EDA, modelling, evaluation
├── terrorism_casualty_severity.html   # knitted report (code folded, all outputs)
├── figures/                           # key plots used in this README
└── README.md
```

## How to run

1. Request the GTD from [START, University of Maryland](https://www.start.umd.edu/gtd). The data aren't included here because the GTD's terms don't allow redistribution.
2. Put `globalterrorismdb_0522dist.xlsx` in the project folder.
3. Install the packages:
   ```r
   install.packages(c("dplyr", "tidyr", "readxl", "tibble", "purrr", "ggplot2", "forcats", "scales",
                      "patchwork", "caret", "Matrix", "glmnet", "rpart", "ranger", "xgboost", "naivebayes"))
   ```
4. Knit `terrorism_casualty_severity.Rmd` in RStudio. Expensive steps (tuning, CV, final fits) are cached in `cache/`, so the first run takes a while and later runs are fast.

## Viewing the report

GitHub shows `.html` files as source code rather than a web page. To view the report, either:
- download `terrorism_casualty_severity.html` and open it in a browser, or
- view it through [htmlpreview](https://htmlpreview.github.io/): paste the file's GitHub URL there.

## Tech stack

R · R Markdown · tidyverse (dplyr, ggplot2) · caret · ranger · xgboost · glmnet · rpart · naivebayes

## My contributions

- [e.g. Designed the leakage-safe preprocessing and cross-validation pipeline]
- [e.g. Implemented and tuned the random forest and XGBoost models]
- [e.g. Wrote the EDA and evaluation sections of the report]

## Limitations

- The GTD is compiled from media reports, so coverage varies by region and era. 1993 records are missing.
- Some predictors (claims of responsibility, number of perpetrators) are often confirmed only after an attack.
- The split was random, so a temporal train-on-past/test-on-future split would be a stricter test.
- An ordinal model could exploit the ordered classes, since most errors fall between neighbouring classes.

## Data citation

National Consortium for the Study of Terrorism and Responses to Terrorism (START). (2022). *Global Terrorism Database 1970–2020* [Data set]. University of Maryland. https://www.start.umd.edu/gtd

AI tools (Claude) helped debug code, restructure the pipeline and edit the report, as disclosed in the report.
