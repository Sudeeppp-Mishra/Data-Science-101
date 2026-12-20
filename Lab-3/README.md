# Lab 3: Titanic Dataset Exploratory Data Analysis and Preprocessing

## Objectives

- Load and inspect the Titanic dataset using Pandas.
- Summarize numerical and categorical data and identify duplicates and missing values.
- Apply introductory missing-value handling, encoding, scaling, and outlier filtering.
- Explore survival and fare patterns with visualizations.
- Save and reload a cleaned dataset.

## Theory

Exploratory data analysis (EDA) uses summaries and visualizations to understand a dataset before further analysis. Missing values and categorical variables require explicit preprocessing: numerical values can be imputed with a statistic such as the median, categorical values with the mode, and categories can be converted into numeric columns through encoding. Standard scaling centers values relative to their mean and standard deviation, while min-max scaling maps values to a bounded range. The interquartile range (IQR) provides a rule for flagging unusually low or high observations. These transformations should be chosen with the analysis goal in mind.

## Procedure and Results

1. Loaded `Titanic-Dataset.csv` from the `yasserh/titanic-dataset` Kaggle dataset using `kagglehub` and inspected sample rows, dimensions, data types, dataset information, and descriptive summaries.
2. Examined age statistics and quantiles, duplicate counts, unique values, and missing-value counts.
3. Created a working copy; filled missing ages with the median and missing embarkation ports with the mode, then removed the `Cabin` column.
4. Encoded `Sex` with `LabelEncoder` and converted `Embarked` categories into dummy columns.
5. Added standardized and min-max-scaled versions of `Age` and `Fare` to the working data.
6. Used the IQR rule to filter records outside the age bounds and compared the original and filtered shapes.
7. Grouped ages into labeled ranges and plotted age-group counts, survival by sex and passenger class, fare and age by survival status, and a numeric-feature correlation heatmap.
8. Exported the filtered data to `cleaned_data.csv`, reloaded it, and checked its dimensions.

## Conclusion

The exercise provides an end-to-end introduction to EDA and preprocessing on a real-world dataset. It demonstrates how to inspect data quality, apply common transformations, visualize relationships, and export a processed table. The cleaning choices are instructional examples; they should be reviewed for the needs of any later analysis, and preprocessing decisions can affect subsequent findings.

## Requirements

The notebook uses Python with Pandas, scikit-learn, Matplotlib, and Seaborn. Install `kagglehub[pandas-datasets]` to load the dataset; the notebook also uses Google Colab's interactive Sheets integration in one cell. Access to the Kaggle dataset and an internet connection may be needed when loading it.
