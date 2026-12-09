# APDS selection guide — what to learn and why

The original library notes teach NumPy, Pandas, Matplotlib and Scikit-Learn individually. The Titanic homework is workflow-oriented: combine libraries to inspect, clean, engineer, preprocess, train and evaluate. Supply both homework JSON and relevant theoretical notes.

## 1. Selected chapters (main + .5)

| Chapter | Priority | Relevance |
|---|---|---|
| 01 NumPy Foundations | Medium | Arrays, data types |
| 02 NumPy Array Manipulation | High | Indexing, masking |
| 03 Matplotlib Core | High | Figure, axes, plotting |
| 04 NumPy Mathematical Engine | High | Mean, std, axis |
| 05 NumPy Linear Algebra | Low | Matrix calculations |
| 06 Pandas Structural Primitives | High | DataFrames, Series |
| 07 Pandas Data Ingestion | Essential | read_csv, describe, info |
| 08 Pandas Indexing | Essential | loc, iloc, filtering |
| 09 Pandas Data Cleansing | Essential | Missing values, duplicates, encoding |
| 10 Statistical Plotting | Essential | EDA, correlation, distributions |
| 11 Pandas Grouping | Essential | groupby, aggregation, transform |
| 12 Pandas Relational Operations | Medium | merge, concat |
| 13 Pandas Reshaping | Medium | pivot, reshape |
| 14 Pandas Temporal Mechanics | High | Dates, student ages and monthly sales reference |
| 23 Scikit-Learn Primitives | Essential | ML, estimators |
| 27 Titanic EDA | Essential | Inspection, graph choices, interpretation |
| 28 Titanic Cleaning | Essential | Leakage, outliers, engineered features |
| 29 Titanic Preprocessing | Essential | Encoding, imputation, scaling, pipelines |
| 30 Titanic Modeling | Essential | Logistic regression, KNN, CV, metrics |
| 31 Student simulation | Essential for first homework | Python random, dates, statistics, reports |
| 32 Supplemental PCA and selection | Optional / separate tutorial | Feature selection, PCA and decision trees |

Chapters 15–22 and 24–26 are primarily TAI image processing and excluded. Existing roadmap/recovery sheet are included for reference but may mention excluded chapters.

## 2. Previously missing workflow topics, now covered

- Exploratory data analysis: univariate, bivariate and multivariate; selecting and interpreting graphs (27).
- Feature engineering: new features, missingness indicators, why columns are added/dropped (28).
- Preprocessing: StandardScaler, MinMaxScaler, OneHotEncoder, SimpleImputer; alternatives versus actual code (29).
- Feature selection: useful, redundant, irrelevant and leaking features (28, supplemental 32).
- Dimensionality reduction: PCA, explained variance, principal components (32, separate from Titanic).
- Supervised learning: logistic regression and KNN (30); decision trees as supplemental (32).
- Train/test splitting: train_test_split, test_size, random_state, stratify (28, 30).
- Evaluation: confusion matrix, accuracy, precision, recall, F1 (30).
- Pipelines: Pipeline, ColumnTransformer, fit, transform, fit_transform, predict (29, 30).
- Leakage and overfitting: train-only fitting, CV versus holdout (28–30).

## 3. Recall strategy
Read the main chapter to understand the choice. Close it, reconstruct code from the .5 chapter, explain each parameter, then solve a small output prediction. Prioritize actual homework code over generic alternatives. Use the JSON steps 1–9 for student simulation and 10–22 for Titanic. Test chart interpretation and decisions, not merely spelling functions.