# Lab 4: Correlation Analysis and Relationship Visualization

## Objectives

- Inspect a small dataset with descriptive statistics.
- Visualize relationships between study hours, attendance, and marks.
- Calculate Pearson and Spearman correlation coefficients and their p-values.
- Build and plot a Pearson correlation matrix.
- Repeat relationship analysis for age and fare in the Seaborn Titanic dataset.

## Theory

Correlation describes the direction and strength of association between variables; it does not establish that one variable causes another. Pearson's correlation coefficient measures linear association, while Spearman's rank correlation measures monotonic association using ranked values. Their p-values provide a statistical test of evidence against a zero-correlation null hypothesis under the test's assumptions. A regression plot offers a visual summary of a relationship, and a correlation heatmap displays pairwise coefficients in a matrix.

## Procedure and Results

1. Created a ten-row example dataset containing study hours, marks, and attendance, then inspected its dimensions, data types, and descriptive statistics.
2. Used regression plots to visualize study hours versus marks and attendance versus marks.
3. Calculated Pearson and Spearman coefficients and p-values for each pair.
4. Computed and visualized the Pearson correlation matrix as a heatmap.
5. Loaded the Seaborn Titanic dataset, selected age and fare observations with no missing values, reviewed their summaries, plotted age versus fare, and calculated both correlation measures.

## Conclusion

The lab applies complementary statistical and visual methods to assess relationships between numeric variables. The example plots and coefficients describe associations in the supplied datasets, while the Titanic analysis demonstrates the same workflow on real data. Correlation results should be interpreted in context and not as evidence of causation.

## Requirements

The notebook uses Python with Pandas, NumPy, Matplotlib, Seaborn, and SciPy.
