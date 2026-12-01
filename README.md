# Assignment 4: Student Performance EDA and Duka Board Visual Report

Two engagements, one repository. Engagement 1 finds which learners are most at risk for a county education office; Engagement 2 turns Duka Electronics sales data into a one-page report and a live dashboard for the board.

## Engagements at a glance

| | Engagement 1: County education office | Engagement 2: Duka Electronics board |
|---|---|---|
| Client need | Where to target a learner-support programme, with honest limits | A one-page H1 2026 report a non-technical board can read on a phone, and a recommendation for H2 |
| Data | `student_performance.csv` (1,200 students, seed 55) | `duka_sales.csv` (1,000 orders, seed 2026) |
| Deliverable | `student_eda.ipynb` and `figures/` | `board_report.ipynb`, `reports/duka_board_report.png`, `dashboard.md` |

## How to run

```bash
pip install -r requirements.txt
python generate_data.py            # writes student_performance.csv and duka_sales.csv
jupyter notebook                   # open student_eda.ipynb and board_report.ipynb, then Kernel > Restart & Run All
```

Both notebooks create the CSVs automatically if they are missing. Running `board_report.ipynb` rewrites `figures/before.png`, `figures/after.png` and `reports/duka_board_report.png`, and also writes `outputs/duka_dashboard_data.csv` (the file uploaded to Looker Studio). Running `student_eda.ipynb` rewrites the EDA charts in `figures/`.

## Repository map

| Path | What it is |
|---|---|
| `generate_data.py` | Both generators, unchanged (student performance seed 55, Duka Electronics seed 2026) |
| `student_eda.ipynb` | Structure, Univariate, Bivariate, Multivariate, Hypotheses, then Findings, Recommendations, Limitations |
| `board_report.ipynb` | Storyboard first, then every chart, the before-and-after makeover, and the one-page layout |
| `figures/` | `study_hours_hist.png`, `correlation_heatmap.png`, `county_and_school_type.png`, `school_gap_by_segment.png`, `score_vs_study_hours.png`, plus `before.png` and `after.png` |
| `reports/duka_board_report.png` | The one-page board report |
| `dashboard.md` | Looker Studio link and screenshots |

## Five key EDA insights (Engagement 1)

1. **Study hours is the strongest factor associated with scores.** Correlation with average score is 0.70; each extra study hour goes with about 2.1 more marks, and the trend line explains 50% of the variation.
2. **Attendance is a separate lever.** Correlation 0.36. 24% of students attending under 70% of days are At Risk, against 2% of those at 85% or more.
3. **Private-school students score about 5.5 points higher, and attendance and study time do not explain it.** The gap stays between 4.7 and 6.3 points across attendance bands and between 3.6 and 7.8 across study-hour quartiles.
4. **County and gender are not useful ways to target.** Nairobi has the highest At Risk share (9.2%) but counties range only from 6.4% to 9.2% (chi-square p = 0.92), and the gender gap is 0.2 points.
5. **At Risk learners are few and concentrated.** 99 students (8.2%) are At Risk and 95% of them are in public schools. Low attendance together with the lowest study quartile identifies 30 of them, and 60% of that group is At Risk.

**Recommendations:** (1) target by behaviour, not county: attendance under 70% or lowest study quartile reaches 87% of At Risk learners while covering 39% of students, and students meeting both criteria go first; (2) prioritise public schools and run the programme as a pilot with a comparison group so the next report can test cause. **Everything here is an association, not proof of cause**; see "Limitations" in the notebook.

## The board report (Engagement 2)

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary (150 words)

> Duka Electronics sold KES 71.8M in the first half of 2026 from 1,000 orders. Nairobi is our biggest branch, bringing in 36% of sales. Sales were flat between the first and second quarters (KES 36.0M, then KES 35.8M). Behind that flat total, branches moved in different directions: Eldoret grew 50% and Kisumu 17%, while Mombasa and Nakuru each fell by about a quarter. Almost all of that fall came from laptops, which make up 58% of our revenue; other products held steady in those two branches. Daily sales have also run about 17% below their April peak since May. We recommend putting the second-half budget first into winning back laptop customers in Mombasa and Nakuru, protecting Nairobi, and testing what works in Eldoret, our smallest branch, so its growth starts from a low base. Because laptop orders are few, results can swing, so we will check progress monthly and adjust.

## Notes

- The raw CSVs are generated, not committed. `python generate_data.py` recreates them.
- June 2026 ends on the 29th, so the board report's trend chart uses average sales per day.
- Marks in the student data are capped at 100, which flattens relationships at the top; the trend line is straight and must not be used to predict beyond the data.
