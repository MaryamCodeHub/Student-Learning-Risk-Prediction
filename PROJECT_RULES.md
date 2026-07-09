# Project Rules

This file defines the fixed scope for the **Student Learning Risk Prediction & Analytics System**. Follow these rules in every phase.

## Project Scope

- Build an end-to-end learning analytics and machine learning portfolio project.
- Use the OULAD - Open University Learning Analytics Dataset.
- Predict whether a student is at risk of failing or withdrawing.
- Work phase by phase. Do not jump ahead.
- Keep the repository professional for GitHub and resume use.

## Data Rules

- Use CSV files as the raw input format.
- Keep all raw OULAD files unchanged in `data/raw/`.
- Do not manually edit raw CSV files.
- Write cleaned and engineered outputs to `data/processed/`.
- Save processed ML-ready data as both:
  - CSV for inspection and debugging.
  - Parquet for Feast feature store integration.
- Include an `event_timestamp` column in the Feast-ready feature data.
- Do not commit raw datasets, large processed datasets, or generated model artifacts.

Expected raw OULAD files:

- `courses.csv`
- `assessments.csv`
- `vle.csv`
- `studentInfo.csv`
- `studentRegistration.csv`
- `studentAssessment.csv`
- `studentVle.csv`

## No SQL Rule

- Do not add a SQL folder.
- Do not create SQL scripts.
- Do not use SQL as a project workflow.
- Feast will later use a local SQLite online store only as part of the Feast feature store configuration.

## Modeling Rules

- Modeling notebooks must be Google Colab friendly.
- Do not hardcode local Windows paths inside notebooks.
- Use beginner-friendly code with clear comments.
- Add markdown explanations inside notebooks.
- Use only these core models:
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - XGBoost
  - SVM
- Do not add extra model families unless the project scope is explicitly changed.
- Select the best model mainly by Recall and F1-score, not Accuracy alone.
- Use `random_state=42` where practical for reproducibility.

## Feature Store Rules

- Implement Feast as a separate phase after feature engineering.
- Use local Parquet as the Feast offline source.
- Use SQLite as the Feast online store.
- Keep Feast code isolated in `feast_repo/` and `notebooks/06_feast_feature_store.ipynb`.
- Keep the base ML workflow usable even if Feast installation fails in Colab.
- Do not describe the Feast setup as production-level.

## Tracking and Explainability Rules

- Include MLflow tracking where practical.
- Track model names, parameters, metrics, and useful artifacts when MLflow is added.
- Include SHAP explainability where practical.
- If SHAP is difficult for the selected model or pipeline, use permutation importance as a fallback.

## Application Rules

- Add a Streamlit dashboard in a later phase.
- Add a FastAPI prediction API in a later phase.
- Both apps must load saved model artifacts safely and handle missing files gracefully.
- Do not implement dashboard or API logic during Phase 0.

## Phase Order

1. Phase 0 - Project setup
2. Phase 1 - Data understanding
3. Phase 2 - Data cleaning
4. Phase 3 - EDA and analytics
5. Phase 4 - Feature engineering
6. Phase 5 - Model training in Google Colab
7. Phase 6 - Evaluation and explainability
8. Phase 7 - Feast feature store
9. Phase 8 - MLflow tracking
10. Phase 9 - Streamlit dashboard
11. Phase 10 - FastAPI prediction API
12. Phase 11 - Tests and cleanup
13. Phase 12 - Final README and documentation

## Phase 0 Boundary

Phase 0 creates only the initial project structure and setup files.

Allowed in Phase 0:

- Required folders
- `README.md` skeleton
- `PROJECT_RULES.md`
- `requirements.txt`
- `.gitignore`
- Dockerfile placeholder
- Placeholder `.gitkeep` files

Not allowed in Phase 0:

- Full notebook code
- Data cleaning implementation
- Feature engineering implementation
- Model training code
- Feast implementation
- Streamlit dashboard code
- FastAPI API code
