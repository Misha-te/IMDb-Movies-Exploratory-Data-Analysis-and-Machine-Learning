# IMDb Movies: Exploratory Data Analysis and Machine Learning

**Author:** Misha Awan · [GitHub](https://github.com/Misha-te) · [LinkedIn](https://www.linkedin.com/in/misha-awan)

**Status:** In Progress — Data exploration and initial data cleaning completed.

## Summary

This project investigates the relationships between movie characteristics, audience ratings, critical reception, production budgets, and commercial performance using statistical analysis and machine learning.

The dataset contains 1,000 IMDb movies with 98 original features, including genres, duration, ratings, budgets, revenues, filming locations, awards, and content classifications.

The objective is to identify meaningful relationships between movie characteristics and develop predictive models using relevant features. The final prediction target will be selected following feature engineering and further analysis.

**Why it matters:** Understanding the factors associated with movie reception and commercial performance can inform decision-making within the film industry.

**Where things stand:** Data exploration and an initial cleaning pass are complete. The next stage is feature engineering, followed by feature selection, model training, and evaluation. No predictive modeling has been conducted yet.

## Key Findings So Far

- Four features contained between 99.3% and 100% missing data, making them unsuitable for reliable analysis.
- Approximately 83.4% of budget currency information is missing, presenting a challenge when comparing production budgets across currencies.
- Approximately 66.9% of Metascore observations are missing. This feature was retained because professional critics' ratings may provide useful predictive information.
- No completely duplicated observations were identified.
- Eight features were removed while retaining all 1,000 movie observations.
![Image description](resource/Before_and_after_cleaning_comparison.png)

## Data

| Attribute | Description |
|---|---|
| Dataset | Awesome Movies — IMDb movie dataset |
| Observations | 1,000 movies |
| Original features | 98 |
| Features after cleaning | 90 |
| Data types | Numerical and categorical |
| Target variable | To be determined |

The dataset includes information related to movie characteristics, audience engagement, critical reception, financial performance, awards, and content classifications.

## Project Workflow

| Stage | Status | Description |
|---|---|---|
| 01 — Data Exploration | Completed | Summary statistics, distributions, and visualizations |
| 02 — Data Cleaning | Initial pass completed | Missing values, duplicates, and inconsistent formats |
| 03 — Feature Engineering | Next | Transformations, encoding, and currency handling |
| 04 — Feature Selection | Planned | Identifying relevant predictors and reducing dimensionality |
| 05 — Model Training | Planned | Developing and comparing predictive models |
| 06 — Model Evaluation | Planned | Cross-validation, performance metrics, and error analysis |

## 01 — Data Exploration

The initial exploration focused on understanding the structure, characteristics, and quality of the dataset.

The following analyses were conducted:

- Examined dataset dimensions, structure, and data types.
- Generated descriptive statistics for numerical and categorical variables.
- Investigated movie genre distributions.
- Examined the distribution of adult and non-adult movies.
- Identified movies with the longest and shortest durations.
- Explored audience ratings and professional critics' ratings.
- Investigated estimated movie production budgets.
- Visualized the relationship between movie duration and Metascore.
- Explored award nominations and wins.
- Created scatter plots and bar charts to visualize relationships and distributions.

These analyses established a foundation for subsequent data cleaning and feature engineering decisions.

## 02 — Data Cleaning

The initial data cleaning stage focused on improving data quality while minimizing the loss of observations.

### Missing Values

- Calculated the number and percentage of missing values across features.
- Established a threshold of 90% missing data for feature removal.
- Removed eight features containing substantial missing information.
- Applied mean and mode imputation to selected numerical and categorical features.
- Used Boolean indexing and NumPy's `random.choice()` to replace selected missing-value placeholders.
- Applied categorical imputation to five related content severity features.

Mean imputation was applied to the following numerical features:

- `budget_amount`
- `opening_weekend_us_canada_amount`
- `gross_us_canada_amount`
- `metascore`

The calculated means were rounded to the nearest whole number before imputation.

### Duplicate Detection

The dataset was examined for completely duplicated observations using Pandas. No duplicate rows were identified.

### Data Consistency

Data types and formatting consistency were reviewed. No significant formatting inconsistencies were identified during the initial inspection.

### Cleaning Results

| Metric | Before Cleaning | After Cleaning |
|---|---:|---:|
| Movie observations | 1,000 | 1,000 |
| Features | 98 | 90 |
| Features removed | 0 | 8 |
| Duplicate rows identified | 0 | 0 |
| Observation retention | 100% | 100% |

The preliminary cleaned dataset was exported as `movies_cleaned.csv`.

## Methodological Considerations

The initial cleaning stage established a preliminary dataset. Additional preprocessing will be implemented before model training to improve statistical validity, prevent data leakage, and ensure reproducibility.

### 1. Data Leakage

Some missing values were imputed using statistics calculated from the entire dataset during the initial cleaning stage.

Before model training, the preprocessing workflow will be rebuilt from the original dataset using scikit-learn's `Pipeline` and `ColumnTransformer`. Statistical imputation, scaling, and feature selection will be fitted using training data only, within each cross-validation fold.

### 2. Imputation Strategies

Mean imputation may be sensitive to extreme observations, particularly in financial variables such as production budgets and gross revenues.

The distributions of these variables will be examined to determine appropriate imputation strategies. Potential alternatives include median imputation and missing-value indicators.

Random imputation will also be reconsidered to avoid introducing unnecessary noise or artificial relationships.

### 3. Mixed Currencies

Financial variables may be reported in different currencies, making direct comparisons potentially misleading.

Budget currency information has been retained despite its high missing-value percentage. Currency standardization and the treatment of missing currency information will be investigated before financial variables are used for modeling.

### 4. Target Leakage

Predictors will be evaluated based on their relationship with the selected target variable and their availability at the intended time of prediction.

Features that directly contain information about the target or would be unavailable at prediction time will be excluded.

### 5. Notebook Reproducibility

Most initial cleaning operations were performed using the same DataFrame. Consequently, modifications made in later notebook cells affect the results of earlier cells when they are rerun.

The `errors="ignore"` argument was included in selected feature removal operations to prevent errors when attempting to remove previously dropped columns.

The notebooks should be executed from top to bottom after restarting the kernel. Subsequent preprocessing will use separate raw and processed DataFrames, reusable functions, and fixed random seeds where applicable.

## 03 — Feature Engineering

The next stage will focus on preparing relevant features for machine learning.

Planned procedures include:

- Encoding categorical variables.
- Transforming multi-valued features, including movie genres.
- Investigating and standardizing financial variables.
- Examining numerical distributions and potential transformations.
- Creating meaningful derived features.
- Evaluating missing-value indicators.
- Preparing numerical and categorical preprocessing pipelines.

## 04 — Feature Selection

With 90 remaining features and 1,000 observations, feature selection will be important for reducing model complexity and minimizing overfitting.

Potential approaches include:

- Correlation analysis.
- Removal of irrelevant and redundant features.
- Identification of constant and near-constant features.
- LASSO regularization.
- Model-based feature importance.
- Dimensionality reduction, where appropriate.

Any data-dependent feature selection will be performed within the training and cross-validation workflow to prevent data leakage.

## 05 — Modeling Plan
## Modeling Approach

The primary modeling approach for this project is Principal Component Regression (PCR), which combines unsupervised dimensionality reduction with supervised regression.

Given the high dimensionality of the dataset, Principal Component Analysis (PCA) will be used to transform the original predictors into a smaller set of uncorrelated principal components.

The number of principal components will be determined by examining cumulative explained variance and cross-validated predictive performance. Linear regression will then be performed using the selected principal components.

Model performance will be compared against a simple baseline and evaluated using appropriate regression metrics and cross-validation.

### Future Extension

Partial Least Squares Regression (PLSR) will be explored as a potential extension to this project. Unlike PCR, PLSR incorporates information about the response variable when constructing components.

A future comparison between PCR and PLSR will investigate whether supervised dimensionality reduction improves predictive performance.
## 06 — Model Evaluation

Model performance will be evaluated using appropriate statistical metrics and validation procedures.

### Validation Strategy

- Separate the dataset into training and held-out testing sets.
- Perform 5-fold cross-validation on the training data.
- Fit preprocessing and feature selection within cross-validation folds.
- Tune model hyperparameters using training data.
- Evaluate the selected final model on the held-out test set.
- Conduct error analysis to identify model limitations.

### Evaluation Metrics

If a continuous prediction target is selected, the following regression metrics will be considered:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² | Coefficient of Determination |

Alternative metrics will be selected if the final prediction task is formulated as a classification problem.

## Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Scikit-learn | Preprocessing, machine learning, and model evaluation |
| Jupyter Notebook | Interactive development and documentation |
| VS Code | Development environment |
| Git and GitHub | Version control and project management |

## How to Run

Clone or download the repository and navigate to the project directory.

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, open the project in VS Code and select the appropriate Python environment.

Execute the notebooks sequentially, restarting the kernel before running each notebook from top to bottom.

## Planned Repository Structure

```text
imdb-movies-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│       └── movies_cleaned.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_feature_selection.ipynb
│   ├── 05_model_training.ipynb
│   └── 06_model_evaluation.ipynb
│
├── images/
├── requirements.txt
└── README.md
```

## Limitations

- The dataset contains only 1,000 movie observations, which may limit model complexity and generalization.
- Several features contain substantial missing information.
- Preliminary imputation methods may alter original feature distributions.
- Financial variables reported in different currencies require further investigation.
- The representativeness of the dataset relative to the broader film industry has not yet been established.
- Observed relationships between variables do not necessarily imply causation.

These limitations will be considered throughout feature engineering, model development, and interpretation of results.

## Project Status

**In Progress**

- [x] Data exploration
- [x] Initial data cleaning
- [ ] Choose the prediction target and finalize the research question
- [ ] Rebuild preprocessing as a leakage-free pipeline
- [ ] Feature engineering
- [ ] Feature selection
- [ ] Model training and comparison
- [ ] Model evaluation
- [ ] Final results and conclusions

The project is currently transitioning from data cleaning to feature engineering. The final prediction target, model performance, and analytical conclusions will be documented as the project progresses.