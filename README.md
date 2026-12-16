# AI Data Visualization: Student Participation Analysis

Analysis of learner applications to Rochester Institute of Technology (RIT) opportunities, from data cleaning to a Power BI dashboard, predictive models and recommendations. I completed it as part of **Team 6** in the AI Powered Data Analysis Remote Internship.

**Author:** Sudheer Muthyala ([@M-Sudheer18](https://github.com/M-Sudheer18))

## Questions

1. Where is demand concentrated?
2. When does demand peak?
3. What should program managers do about it?

## My contribution

- **Week 1:** data understanding, data dictionary, quality assessment, cleaning and historical analysis report
- **Week 2:** exploratory data analysis, visualizations, quarterly application analysis and final report compilation
- **Week 3:** built the XGBoost model
- **Week 4:** forecast results and model evaluation

## Dataset

`cleaned_data1.xlsx` holds 8,553 records and 16 columns (8,558 before removing five test records).

| Group | Columns |
|---|---|
| Learner | First name, date of birth, gender, country, institution, major |
| Opportunity | ID, name, category, start date, end date |
| Application | Sign-up time, apply date, status, status code, entry date |

It covers 5 categories, 22 opportunity names and 71 countries. Records run from late 2022 to early 2024.

## Workflow

1. **Cleaning:** removed test records, standardized names, institutions and countries, and marked missing text as `Not Provided`.
2. **Feature engineering:** added date parts, quarters, durations, lead times and learner age.
3. **Exploratory analysis:** studied category, time, country, status, gender and institution patterns.
4. **Dashboard:** summarized participation in Power BI.
5. **Modeling:** compared Random Forest and XGBoost.
6. **Recommendations:** turned findings into actions and KPIs.

## Key findings

| Area | Finding |
|---|---|
| Categories | Internships 63.4% (5,419), Courses 23.8% (2,034), Events 6.4%, Competitions 5.0%, Engagement 1.5% |
| Countries | United States 3,976, India 2,832, Nigeria 760 |
| Status | Rejected 41.7%, Team Allocated 38.3%, Started 8.9%, Dropped Out 7.2% |
| Peak quarter | Q1, about 58% of applications with a valid apply date |
| Sign-ups | Highest month was January 2024 (1,547), followed by August 2023 (1,133) |
| Institution | Saint Louis University has about 51% of records |

Percentages count records, not unique learners. Q2 2024 is incomplete.

## Dashboard

Open `Visual.pbix` in Power BI Desktop. It shows total records, category and opportunity counts, status (column and funnel charts), gender, country and sign-ups over time.

## Modeling

### XGBoost acceptance model

| Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC | Log loss | Brier |
|---|---|---|---|---|---|---|---|
| 93.10% | 86.00% | 97.86% | 91.55% | 93.60% | 78.97% | 0.2785 | 0.0647 |

![XGBoost KPI scorecard](xgboost_kpi_scorecard.png)
![XGBoost KPI radar](xgboost_kpi_radar.png)

### Quarterly demand (Random Forest)

| Quarter | Actual | Predicted |
|---|---|---|
| Q1 | 4,871 | 4,924 |
| Q2 | 605 | 530 |
| Q3 | 1,690 | 1,744 |
| Q4 | 1,239 | 1,207 |

## Limitations

- **Possible data leakage:** outcome fields such as `Status Description`, and dates that identify an opportunity, can inflate scores. The near-perfect category results (99.64% to 100%) should not be read as real-world performance.
- **Weak on surges:** backtests forecast about 2,000 applications for Q1 2024, against 4,696 actual.
- **Missing dates:** 3,793 records have no opportunity start date and 56 have no apply date.
- **Date anomalies:** some records have negative durations or applications after closing.

## Recommendations

- Plan staff and reviewer capacity ahead of Q1.
- Prioritize Internships and Courses, about 87% of applications.
- Send early outreach and post-sign-up reminders, and test their effect.
- Investigate internship rejections and dropouts.
- Retrain without outcome fields and validate on later time periods.

## Repository contents

| File | Description |
|---|---|
| `Week1_SudheerMuthyala_Team6.pdf` | Data understanding and initial analysis |
| `Week2_SudheerMuthyala_Team6.docx` | Cohort analysis and visual insights |
| `Week3_SudheerMuthyala_Team6.pdf` | Models and predictions |
| `Week4_SudheerMuthyala_Team6.pdf` / `.pptx` | Final report and presentation |
| `cleaned_data1.xlsx` | Cleaned dataset |
| `Visual.pbix` | Power BI dashboard |
| `xgboost_kpi_*.png` | Model performance charts |

## Tools

Python (pandas), XGBoost, scikit-learn (Random Forest), Power BI, Excel and Power Query. AI assistants (ChatGPT, Claude, Gemini) helped with code, explanations and wording, as noted in the weekly reports.

## Team 6

Sudheer Muthyala, Genevieve Ah Shene, Busayo Salau, Chiamaka Joy, Rejoice Daniel, Usman Bin Yousuf, Yonnie Ntsubane and Vritaant Bajaj.
