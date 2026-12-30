# TrialScope: Clinical Trial Efficacy Analysis (WKX-208)

Did a new tablet reduce knee pain more than placebo? Statistical analysis in Python and a 4-page Power BI dashboard.

> All data is made up for practice (Workora internship task kit). WKX-208 does not exist. Do not use for clinical decisions.

## Result
| | WKX-208 | Placebo |
|---|---|---|
| Analysed at week 12 | 190 | 181 |
| Mean reduction (SD) | 15.6 (8.3) | 8.2 (8.7) |

Difference **7.40 points** (95% CI 5.66 to 9.13), Welch p < 0.001, Mann-Whitney p < 0.001, Cohen's d 0.87.
With last score carried forward (all 420): 7.33 (95% CI 5.71 to 8.95).

## The study
420 adults with knee pain, 210 per group, 4 sites, 12 weeks, double-blind. Score 0 to 100, lower is better. Primary endpoint: baseline minus week 12.

## Questions answered
- **Does the medicine beat placebo?** Yes, by 7.4 points.
- **Could dropouts explain it?** The sensitivity analysis gives almost the same difference.
- **Is it only in one group of people?** The difference was above 0 in every subgroup examined (sex, age, site). These are exploratory.
- **What is the cost?** Adverse events: 67 (31.9%) on WKX-208, 50 (23.8%) on placebo. 7 and 3 people left because of them.
- **Other signals:** rescue medication 4.5 days against 7.7. Early dropouts 20 against 29.

## Dashboard
### Overview
![Overview](screenshots/overview.png)
### Primary result
![Result](screenshots/result.png)
### Subgroups (forest plot)
![Subgroups](screenshots/subgroups.png)
### Safety and summary
![Safety](screenshots/safety.png)

## Method
1. Calculated reduction for each participant.
2. Welch's t-test, Mann-Whitney U, 95% confidence interval and Cohen's d.
3. Repeated with last observation carried forward.
4. Box plot, subgroup forest plot and safety summary.
5. Built the Power BI dashboard with DAX measures, page navigation, slicers and a custom theme.

## Limitations
Made-up data; 12 weeks only; carrying scores forward is a simple assumption; subgroups not adjusted for multiple comparisons; more women in the WKX-208 group (67% against 55%); adverse events include any health problem.

## Files
| Path | What it is |
|---|---|
| `trial_analysis.ipynb` | Python analysis |
| `trial_wkx208_knee_pain.csv` | Input data |
| `data/` | Tables used by Power BI |
| `powerbi/` | Theme and DAX measures |
| `report/` | Efficacy report (PDF) |

**Tools:** Python (pandas, SciPy, Matplotlib), Power BI, DAX.
