# Student Learning Risk Prediction & Analytics System

Portfolio-level learning analytics and machine learning project using the OULAD dataset.

## Project Status

Current phase: **Phase 1 - Dataset Setup Documentation**

This repository is being built phase by phase. The current version contains the initial project structure, project rules, dependency list, documentation skeleton, and dataset setup instructions. Model training code and notebooks will be added in later phases.

## Problem Statement

Universities and online learning platforms need early signals that identify students who may fail, withdraw, or perform poorly. This project will use learning activity, assessment, registration, and course data from OULAD to predict whether a student is at risk.

Target definition:

- `at_risk = 1`: Fail or Withdrawn
- `at_risk = 0`: Pass or Distinction

## Dataset

Dataset: **OULAD - Open University Learning Analytics Dataset**

OULAD contains student information, course and module data, assessments, student assessment results, registration information, Virtual Learning Environment activity and click data, and final student outcomes.

The raw OULAD CSV files must be downloaded manually and placed in:

```text
data/raw/
```

Expected raw files:

- `assessments.csv`
- `courses.csv`
- `studentAssessment.csv`
- `studentInfo.csv`
- `studentRegistration.csv`
- `studentVle.csv`
- `vle.csv`
- `OULAD.names`

Raw data must stay unchanged. Cleaned and ML-ready outputs will be created later in `data/processed/`.

Detailed setup instructions are available in [docs/dataset_setup.md](docs/dataset_setup.md).

## Planned Workflow

1. Project setup
2. Data understanding
3. Data cleaning
4. EDA and analytics
5. Feature engineering
6. Model training in Google Colab
7. Evaluation and SHAP explainability
8. Feast feature store
9. MLflow tracking
10. Streamlit dashboard
11. FastAPI prediction API
12. Tests and final documentation

## Core Models

Only these models will be used:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- SVM

## Folder Structure

```text
data/raw/              Raw OULAD CSV files uploaded by the user. Not committed.
data/processed/        Cleaned CSV, ML-ready CSV, and Feast-ready Parquet outputs.
notebooks/             Google Colab-friendly notebooks for each project phase.
src/                   Reusable Python modules for cleaning, features, models, and prediction.
feast_repo/            Local Feast feature store files using Parquet and SQLite.
app/                   Streamlit dashboard and FastAPI prediction service.
models/                Saved model and preprocessing artifacts. Not committed.
reports/figures/       Generated charts, evaluation plots, and explainability figures.
tests/                 Pytest tests added in later phases.
.github/workflows/     Future CI workflow files.
```

## Important Rules

- No SQL folder.
- No SQL workflow.
- Raw input files are CSV.
- Processed ML-ready data must be saved as both CSV and Parquet.
- Parquet will be used for Feast-ready feature data because it is efficient, preserves data types better, and works well with the Feast feature store workflow.
- Modeling notebooks must be Google Colab friendly.
- Raw dataset files, processed files, Parquet files, model files, and MLflow outputs must not be pushed to GitHub.
- Feast must be implemented as a separate phase using a local Parquet offline source and SQLite online store.

See [PROJECT_RULES.md](PROJECT_RULES.md) for the full project rules.

## References

- OULAD official page: https://analyse.kmi.open.ac.uk/open-dataset
- OULAD UCI mirror: https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset
- OULAD Figshare mirror: https://figshare.com/articles/dataset/OULAD_Open_University_Learning_Analytics_Dataset/5081998
- Apache Parquet: https://parquet.apache.org/
- Feast: https://docs.feast.dev/
