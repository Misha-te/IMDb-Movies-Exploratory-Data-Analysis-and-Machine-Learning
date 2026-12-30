# IMDb Movies: Exploratory Data Analysis and Machine Learning

**Author:** Misha

## Project Overview

This project explores an IMDb movie dataset using Python, statistical analysis, and machine learning. The objective is to understand movie characteristics, identify relationships between variables, and develop predictive models using relevant features.

The original dataset contains 1,000 movies and 98 features, including movie genres, duration, ratings, and other movie-related attributes.

## Project Objectives

- Explore numerical and categorical variables.
- Identify patterns and relationships within the dataset.
- Clean and preprocess the data.
- Engineer and select relevant predictors.
- Develop and compare machine learning models.
- Evaluate predictive performance using appropriate statistical metrics and cross-validation.

## Project Workflow

| Stage | Description |
|---|---|
| 01 — Data Exploration | Descriptive statistics, data distributions, and visualizations. |
| 02 — Data Cleaning | Handling missing values, duplicates, and inconsistent data formats. |
| 03 — Feature Engineering | Transforming, encoding, and creating features. |
| 04 — Feature Selection | Identifying relevant predictors and reducing dimensionality. |
| 05 — Model Training | Developing and comparing predictive models. |
| 06 — Model Evaluation | Assessing model performance and generalization. |

## Progress

### 01 — Data Exploration

- Examined dataset dimensions, structure, and data types.
- Generated numerical and categorical summaries.
- Explored movie characteristics and distributions.
- Created scatter plots and bar charts to visualize relationships and patterns.

### 02 — Data Cleaning

- Examined the distribution of missing values across features.
- Removed four columns containing 99.3% to 100% missing values.
- Checked for duplicate observations and found none.
- Applied categorical imputation to five related severity features.
- Retained all 1,000 movie observations.

## Technologies and Libraries

- **Python** — Programming language
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical computation
- **Matplotlib** — Data visualization
- **Scikit-learn** — Machine learning and model evaluation
- **Jupyter Notebook** — Interactive development
- **VS Code** — Development environment

## Limitations

Some features contain substantial missing information. The imputation methods used during data cleaning may introduce bias and alter the original distributions. These limitations will be considered during model development and evaluation.

## Project Status

**In Progress**

- [x] Data Exploration
- [ ] Data Cleaning — In Progress
- [ ] Feature Engineering
- [ ] Feature Selection
- [ ] Model Training
- [ ] Model Evaluation

The project is currently in the data cleaning stage, focusing on handling missing values and improving data quality while minimizing data loss.

The final prediction target and modeling approach will be determined following further exploration and preprocessing. No predictive modeling has been conducted yet.
