# Lab 1: Introduction to NumPy and Pandas

## Objectives

- Create and inspect one-dimensional and two-dimensional NumPy arrays.
- Practice array indexing, slicing, masking, reshaping, and element-wise operations.
- Calculate descriptive statistics and perform basic matrix operations.
- Create and explore Pandas Series and DataFrames.
- Select, filter, sort, and summarize tabular data, and handle a missing value.

## Theory

NumPy represents numerical data as fixed-type, multidimensional arrays. Array attributes such as `ndim`, `shape`, `size`, and `dtype` describe an array's structure. Slicing and Boolean masks provide ways to select elements, while vectorized operations and aggregation functions apply calculations efficiently across arrays. Reshaping and matrix operations support common numerical workflows.

Pandas builds on these ideas with labeled Series and DataFrame structures. DataFrames make it possible to inspect, select, filter, sort, and summarize mixed tabular data. Missing values can be identified and handled with operations such as `isna()` and `fillna()`.

## Procedure and Results

1. Constructed NumPy arrays and checked their dimensions, shapes, sizes, and data types.
2. Practiced array slicing and Boolean selection, then applied arithmetic and statistical functions including sum, mean, median, variance, and standard deviation.
3. Reshaped an array, calculated sums by axis, and demonstrated matrix addition, element-wise multiplication, matrix multiplication, transpose, determinant, and inverse.
4. Generated random values and sampled from a normal distribution.
5. Created a Pandas Series and a student DataFrame; inspected its rows, columns, data types, and summary statistics.
6. Selected rows and columns by label and position, filtered and sorted students by marks, calculated summary statistics, and added pass/fail results using a 40-mark threshold.
7. Counted a missing mark and filled it with the column mean.

## Conclusion

The exercises demonstrate how NumPy supports efficient numerical array work and how Pandas provides convenient tools for tabular data analysis. Together, the libraries support common data-science tasks, from inspecting and transforming data to calculating summaries and addressing missing values.
