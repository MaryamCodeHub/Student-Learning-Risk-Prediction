# OULAD Dataset Setup

This project uses the **Open University Learning Analytics Dataset**, also known as **OULAD**.

OULAD is a learning analytics dataset that includes student information, course and module data, assessment details, student assessment results, registration information, Virtual Learning Environment activity and click data, and final student outcomes.

## Dataset Source

Download the OULAD dataset from one of these sources:

- Official OULAD page: https://analyse.kmi.open.ac.uk/open-dataset
- UCI Machine Learning Repository mirror: https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset
- Figshare mirror: https://figshare.com/articles/dataset/OULAD_Open_University_Learning_Analytics_Dataset/5081998

Use the official source first when possible. The mirror links are useful backups if the official page is unavailable.

## Expected Files

After downloading and extracting the dataset zip file, the raw dataset folder should contain these files:

- `assessments.csv`
- `courses.csv`
- `studentAssessment.csv`
- `studentInfo.csv`
- `studentRegistration.csv`
- `studentVle.csv`
- `vle.csv`
- `OULAD.names`

## Where To Place The Files

Place all extracted dataset files inside:

```text
data/raw/
```

The expected local structure is:

```text
data/
  raw/
    assessments.csv
    courses.csv
    studentAssessment.csv
    studentInfo.csv
    studentRegistration.csv
    studentVle.csv
    vle.csv
    OULAD.names
```

## Raw Data Rule

Files inside `data/raw/` are the original dataset files.

Do not edit these files manually. Keeping raw files unchanged makes the project easier to reproduce and debug.

## Processed Data Rule

Cleaned and transformed files will be created later and saved inside:

```text
data/processed/
```

Raw files stay in `data/raw/`. Processed files go in `data/processed/`.

## CSV And Parquet Rule

- Raw input files are CSV files.
- Processed ML-ready data will be saved as CSV so it is easy to open, inspect, and debug.
- Processed Feast-ready feature data will also be saved as Parquet.

Parquet is used because it is efficient for analytics workflows, usually stores data more compactly than CSV, preserves data types better, and works well with Feast feature store workflows.

## GitHub Rule

Do not push raw dataset files, generated processed files, Parquet files, model files, or MLflow outputs to GitHub.

These files can be large, generated, or environment-specific. The repository should keep code, notebooks, documentation, and lightweight placeholders only.

The `.gitignore` file should protect files such as:

- `data/raw/*.csv`
- `data/raw/OULAD.names`
- `data/processed/*.csv`
- `data/processed/*.parquet`
- `models/*.pkl`
- `mlruns/`

## Google Colab Rule

Project notebooks will be Google Colab friendly.

When running notebooks in Colab, the dataset can be loaded after mounting Google Drive. A typical Drive layout will place the project folder and `data/raw/` inside Google Drive, then the notebook will set a project path after Drive is mounted.

The notebooks should also be able to load the dataset from the project folder structure when the repository is available locally.

## Important Project Boundaries

- Do not use SQL.
- Do not create a SQL folder.
- Do not train models during dataset setup.
- Do not create full notebooks during this documentation-only phase.
