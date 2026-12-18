# Student Performance Analytics & Prediction

An end-to-end data analytics and baseline machine learning project exploring student academic performance across Mathematics, Reading, and Writing. The project demonstrates data preparation, exploratory data analysis (EDA), feature engineering, visualization, regression modeling, and model evaluation.

## Project Overview

The goal of this project is to examine patterns in student assessment scores, explore how selected demographic and educational attributes relate to performance, and evaluate regression models for predicting subject scores.

The analysis uses a dataset of **1,000 student records** with demographic, educational, and academic score attributes.

## Objectives

- Inspect and prepare the student performance dataset.
- Create aggregate performance measures.
- Explore score distributions and relationships across student groups.
- Compare regression algorithms using consistent evaluation metrics.
- Document model performance and its limitations.

## Dataset

The dataset includes the following fields:

- Gender
- Race/Ethnicity
- Parental Level of Education
- Lunch
- Test Preparation Course
- Math Score
- Reading Score
- Writing Score

Two additional features were engineered:

- `total_score`: combined score across the three subjects.
- `avg_score`: average score across the three subjects.

Both the original and cleaned datasets are included in `src/edumetrics/Data/`.

## Workflow

1. **Data inspection and cleaning** — reviewed data quality, missing values, duplicates, and column consistency.
2. **Feature engineering** — created total and average score features.
3. **Exploratory data analysis** — examined score distributions and performance patterns.
4. **Visualization** — used charts to communicate findings.
5. **Model development** — trained and compared regression models.
6. **Model evaluation** — assessed predictions with R², MAE, and RMSE.
7. **Model export** — saved the fitted pipeline with Joblib.

## Exploratory Analysis

The analysis compares academic outcomes across attributes such as gender, lunch type, parental education, and test preparation status. The notebooks contain the detailed calculations, charts, and observations.

## Machine Learning

Because the target variables are numerical subject scores, this project uses regression rather than classification.

The modeling notebook compares:

- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Extra Trees Regressor

### Evaluation Results

The best result among the tested models was obtained with Linear Regression:

| Metric | Result |
|---|---:|
| R² | 0.1576 |
| MAE | 10.12 |
| RMSE | 13.28 |

**Important scope limitation:** The current predictive modeling experiment was trained and evaluated on the male-student subset (482 records), not the complete dataset. The model's R² indicates limited explanatory/predictive performance. These results should be treated as a baseline experiment, not as a high-accuracy prediction system or a basis for decisions about individual students.

## Repository Structure

```text
Student-Performance-Analytics/
├── src/
│   └── edumetrics/
│       ├── Data/
│       │   ├── data.csv
│       │   └── cleaned_student_performance.csv
│       └── notebook/
│           ├── EDA_analysis.ipynb
│           ├── Model.ipynb
│           ├── Report.txt
│           └── edumetrics_model.pkl
├── .gitignore
├── .python-version
├── pyproject.toml
├── requirements.txt
├── uv.lock
└── README.md
```

## Technology Stack

- **Python** — analysis and modeling
- **Pandas, NumPy** — data manipulation
- **Matplotlib, Seaborn** — visualization
- **Scikit-learn** — preprocessing, regression, and evaluation
- **Joblib** — model serialization
- **Jupyter Notebook** — analysis workflow

## How to Explore

1. Clone this repository.
2. Install the dependencies listed in `requirements.txt` (or use the project configuration with `uv`).
3. Open the notebooks in `src/edumetrics/notebook/`.
4. Run `EDA_analysis.ipynb` to review the exploratory analysis.
5. Run `Model.ipynb` to review model training and evaluation.

## Future Improvements

- Extend the modeling experiment to the full student dataset.
- Test additional features and validation strategies.
- Investigate feature importance and residual patterns.
- Improve predictive performance through careful model selection and tuning.
- Build an interactive dashboard to present the analysis.

---

**Project focus:** Data Analytics · Exploratory Data Analysis · Feature Engineering · Regression · Machine Learning
