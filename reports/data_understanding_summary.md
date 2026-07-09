# Data Understanding Summary

This report summarizes the raw OULAD files currently available in `data/raw/`. It is a Phase 2 data understanding artifact only. No cleaning, feature engineering, model training, SQL, Feast, MLflow, SHAP, Streamlit, or FastAPI work has been added.

## Files Loaded

| File | Rows | Columns |
| --- | ---: | ---: |
| `assessments.csv` | 206 | 6 |
| `courses.csv` | 22 | 3 |
| `studentAssessment.csv` | 173,912 | 5 |
| `studentInfo.csv` | 32,593 | 12 |
| `studentRegistration.csv` | 32,593 | 5 |
| `studentVle.csv` | 10,655,280 | 6 |
| `vle.csv` | 6,364 | 6 |

## Missing Value Notes

The loaded CSV files did not show blank missing values in this quick Phase 1 inspection. Some OULAD files may use placeholder values such as `?`; those should be reviewed carefully in the cleaning phase before modeling.

## Target Distribution

The target source column is `final_result` in `studentInfo.csv`.

| final_result | Count |
| --- | ---: |
| Pass | 12,361 |
| Withdrawn | 10,156 |
| Fail | 7,052 |
| Distinction | 3,024 |

In a later phase, the binary target will be created as:

- `at_risk = 1` for `Fail` or `Withdrawn`
- `at_risk = 0` for `Pass` or `Distinction`

## Useful Columns Identified

- Student identifier: `id_student`
- Course/module identifiers: `code_module`, `code_presentation`
- Assessment identifiers and scores: `id_assessment`, `assessment_type`, `date`, `weight`, `date_submitted`, `is_banked`, `score`
- VLE activity/click data: `id_site`, `activity_type`, `date`, `sum_click`
- Registration data: `date_registration`, `date_unregistration`
- Student background and outcome data: `gender`, `region`, `highest_education`, `imd_band`, `age_band`, `num_of_prev_attempts`, `studied_credits`, `disability`, `final_result`

## Relationship Notes

- `studentInfo` connects with `studentAssessment`, `studentVle`, and `studentRegistration` using `id_student`, `code_module`, and `code_presentation` where available.
- `assessments` connects with `studentAssessment` through `id_assessment`.
- `vle` connects with `studentVle` through `id_site`.
- `courses` connects to module-level data using `code_module` and `code_presentation`.

## Notes For Next Cleaning Phase

- Keep files in `data/raw/` unchanged.
- Review placeholder values such as `?` and decide how to handle them.
- Convert numeric-looking columns, such as assessment `score`, to numeric types safely.
- Check invalid assessment scores, negative or unusual activity counts, duplicated records, and inconsistent labels.
- Create the binary `at_risk` target from `final_result` in the cleaning phase.
