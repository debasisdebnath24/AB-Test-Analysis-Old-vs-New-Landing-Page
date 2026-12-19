# A/B Test Analysis: Old vs New Landing Page

A complete analysis of a landing-page experiment using frequentist and Bayesian methods, to decide whether a new page converts better than the old one.

**Verdict:** there is no evidence that the new page improves conversion. Keep the old page.

---

## Table of Contents

1. [Problem](#problem)
2. [Data](#data)
3. [Method](#method)
4. [Results](#results)
5. [Recommendation](#recommendation)
6. [Limitations](#limitations)
7. [How to Run](#how-to-run)
8. [Project Structure](#project-structure)

---

## Problem

An e-commerce company tested a redesigned landing page (`new_page`) against its existing page (`old_page`). Users were split into a **control** group (old page) and a **treatment** group (new page), and each user's outcome was recorded as converted or not.

**Question:** does the new page produce a different conversion rate from the old page?

- **H0:** the conversion rates are equal (p_new = p_old)
- **H1:** the conversion rates differ (p_new ≠ p_old), two-sided
- **Significance level:** α = 0.05

---

## Data

Source: `ab_data.csv` (294,478 rows, 5 columns, no missing values, about three weeks of traffic in January 2017), from the Kaggle [A/B Testing dataset](https://www.kaggle.com/zhangluyuan/ab-testing).

> The dataset is not stored in this repository. Download `ab_data.csv` from the Kaggle link above and place it in the `data/` folder before running the notebook.

| Column | Description |
|---|---|
| `user_id` | Unique identifier of the user |
| `timestamp` | Time of the visit |
| `group` | `control` or `treatment` |
| `landing_page` | `old_page` or `new_page` |
| `converted` | 1 if the user converted, 0 otherwise |

### Data cleaning

| Issue | Rows affected | Action |
|---|---|---|
| Group and page do not match (control on `new_page`: 1,928; treatment on `old_page`: 1,965) | 3,893 | Removed |
| Duplicate `user_id` (773192, both visits non-converting) | 1 | Kept first visit |
| `timestamp` stored as text | all | Converted to datetime |

**Final dataset: 290,584 unique users** (145,274 control, 145,310 treatment).

The mismatched rows (about 1.3% of the data) suggest a tracking or assignment problem, which in a real setting should be raised with the engineering team.

---

## Method

1. **Data validation:** cleaned mismatches and duplicates; checked group balance.
2. **Sample ratio mismatch (SRM) check:** chi-square goodness-of-fit against a 50/50 split.
3. **Two-proportion z-test** on conversion rates (two-sided, α = 0.05), with a 95% confidence interval for the difference.
4. **Chi-square test of independence** as a cross-check (equivalent to the z-test for a 2×2 table).
5. **Time-trend analysis:** daily and 3-day rolling conversion rates by group, to look for novelty effects or unusual days.
6. **Power analysis:** minimum detectable effect at 80% power.
7. **Bayesian re-analysis** (Beta-Binomial model, flat Beta(1, 1) prior):
   - posterior distributions and credible intervals
   - probability that the new page is better
   - expected loss for each decision
   - Region of Practical Equivalence (ROPE) of ±0.5 percentage points
   - prior sensitivity check

---

## Results

### Conversion rates

| Group | Users | Conversions | Conversion rate |
|---|---|---|---|
| Control (old page) | 145,274 | 17,489 | 12.04% |
| Treatment (new page) | 145,310 | 17,264 | 11.88% |

Observed difference (treatment − control): **−0.16 percentage points** (about −1.3% relative).

### Summary of evidence

| Check | Result | Conclusion |
|---|---|---|
| Data cleaning | 3,893 mismatches and 1 duplicate removed | Clean dataset of 290,584 users |
| SRM check | p = 0.95 | Randomization looks fine |
| z-test | z = −1.31, p = 0.19 | Not significant |
| Chi-square | p = 0.19 | Confirms the z-test |
| Confidence interval | (−0.39, +0.08) pp | Includes zero |
| Power / MDE | 0.34 pp (80% power) | Test rules out large effects |
| Bayesian | P(new > old) = 9.5%, 99.8% inside ±0.5 pp ROPE | Practically equivalent, old page safer |
| Time trend | Lines cross repeatedly | No novelty effect |

### Frequentist results

- z = −1.31 and p = 0.19, above α = 0.05, so we **fail to reject H0**.
- The 95% confidence interval for the difference, **−0.39 to +0.08 percentage points**, contains zero.
- The chi-square test gives the same p-value (0.19), as expected for a 2×2 table.
- The SRM check (p = 0.95) shows the 50/50 split held.
- A one-sided test of H1: p_new > p_old would give p ≈ 0.905, so it would not change the conclusion. A one-sided test is only appropriate when the direction is chosen before seeing the data.
- With this sample size the test could reliably detect differences of about **0.34 percentage points** (about a 2.8% relative change) or more, so large effects in either direction are unlikely.

### Time trend

![3-day rolling conversion rate](images/rolling_trend.png)

Daily and 3-day rolling conversion rates for both groups stay within roughly 11.5% to 12.4% and cross repeatedly. Neither page has a sustained advantage, and there is no sign of a novelty effect or a sudden shift during the test.

### Bayesian results

![Posterior distributions of conversion rate](images/posterior.png)

The new page's posterior (mean 11.88%) sits slightly left of the old page's (mean 12.04%), but the two distributions overlap heavily, so there is no clear difference in conversion rate. The probability that the new page is better is 9.5%.

| Metric | Value |
|---|---|
| Posterior mean, control | 12.04% (95% credible interval 11.87% to 12.21%) |
| Posterior mean, treatment | 11.88% (95% credible interval 11.72% to 12.05%) |
| P(new page better than old) | 9.5% |
| Mean difference | −0.16 pp (95% credible interval −0.39 to +0.08 pp) |
| Expected loss if the new page is shipped | 0.163 pp |
| Expected loss if the old page is kept | 0.005 pp |
| Posterior inside ±0.5 pp ROPE | 99.8% |
| P(new > old) under different priors | 9.5% to 9.7% (conclusion does not depend on the prior) |

---

## Recommendation

**Keep the old page.**

- No method found evidence that the new page improves conversion.
- There is a roughly 90% posterior probability that the new page is slightly worse, though the gap is small and the confidence interval includes zero.
- Shipping the new page carries about 30 times the expected loss of keeping the old one.
- The two pages are practically equivalent within ±0.5 percentage points. If the new design has other benefits (cost, maintenance, brand), switching would not cost meaningful conversion, but conversion alone does not justify the change.

If the team wants to pursue the redesign, iterate on the new page and run a fresh test with a pre-registered hypothesis and sample size.

---

## Limitations

- The test ran for only about three weeks, so longer-term or seasonal effects are not captured.
- The dataset has no user attributes (device, country, new vs returning), so segment effects cannot be examined.
- "No significant difference" means no evidence of an effect, not proof that the pages are identical. Effects smaller than about 0.34 pp may exist but cannot be reliably detected.
- About 1.3% of rows were removed because of group/page mismatches, and the cause is unknown.
- The Bayesian analysis uses a flat prior. It was checked against informative priors and gave the same result.

---

## How to Run

**Requirements:** Python 3.9+ and the packages below.

```bash
pip install pandas numpy scipy statsmodels matplotlib jupyter
```

1. Download `ab_data.csv` from [Kaggle](https://www.kaggle.com/zhangluyuan/ab-testing) and save it as `data/ab_data.csv`.
2. Open the notebook and run the cells in order:

```bash
jupyter notebook AB_test.ipynb
```

The notebook reads the data with a relative path: `pd.read_csv("data/ab_data.csv")`. Running it also saves the plots used in this README to the `images/` folder.

---

## Project Structure

```
.
├── AB_test.ipynb          # full analysis: cleaning, tests, plots, Bayesian analysis
├── data/
│   └── ab_data.csv        # download from Kaggle (not included in the repo)
├── images/
│   ├── posterior.png      # posterior distributions of conversion rate
│   └── rolling_trend.png  # 3-day rolling conversion rate by group
└── README.md
```

---

## Tools

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, Jupyter.
