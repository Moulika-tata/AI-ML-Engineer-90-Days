# Day 04 — Python For Loops and Pandas Basics

**90-Day AI/ML Engineer Learning Journey**

## 1. Python — For Loops

### Topics Covered
- Introduction to `for` loops
- The `range()` function
- Start, stop, and step parameters in `range()`
- Loop counters and iteration over number sequences
- Using loops to perform calculations

### Programs Practiced
1. Print numbers from 1 to n.
2. Calculate the sum of numbers from 1 to n.
3. Generate a multiplication table.
4. Print even numbers in a range.
5. Print odd numbers in a range.
6. Calculate squares of numbers.

### Concepts Learned
- Using `for` loops to repeat instructions
- Understanding that the stop value in `range()` is excluded
- Using counters and accumulators
- Applying the modulus operator (`%`) to identify even and odd numbers

### Communication Practice
Explained the difference between `range(1, 10)` and `range(1, 11)`.

### Assessment
- Loop-tracing questions: 10
- Score: **10/10 (100%)**

**Notebook:** `Day_04_For_Loops.ipynb`

---

## 2. AI/ML Data Analysis — Pandas Basics

### Topics Covered
- Importing Pandas
- Creating Pandas Series and DataFrames
- Understanding the difference between a Series and a DataFrame
- Saving and reading CSV files
- Exploring dataset structure and statistical summaries
- Selecting columns and filtering rows
- Applying multiple filtering conditions
- Sorting DataFrames

### Functions and Methods Practiced

| Command | Purpose |
|---|---|
| `pd.Series()` | Create a Series |
| `pd.DataFrame()` | Create a DataFrame |
| `pd.read_csv()` | Read a CSV file |
| `df.to_csv()` | Save a DataFrame to CSV |
| `df.head()` / `df.tail()` | View the first / last rows |
| `df.shape` | Check the number of rows and columns |
| `df.columns` | View column names |
| `df.dtypes` | Check column data types |
| `df.info()` | Inspect dataset structure and non-null counts |
| `df.describe()` | Generate a statistical summary |
| `df[condition]` | Filter rows |
| `df.sort_values()` | Sort rows |

### Practical Work
- Created a student dataset using a dictionary.
- Converted the data into a DataFrame.
- Saved the DataFrame as a CSV file and loaded it again.
- Selected individual and multiple columns.
- Filtered students based on marks and combined conditions.
- Sorted student records by marks in ascending and descending order.

### Assessment
- Score: **9/10 (90%)**
- Revision point: `pd.read_csv()` reads a CSV file, while `df.to_csv()` saves a DataFrame as a CSV file.

**Notebook:** `Day_4_Pandas_Basics.ipynb`

---

## Day 4 Summary

Day 4 covered Python loop practice and Pandas fundamentals for working with structured datasets. I practiced writing repetitive operations with `for` loops and learned how to create, inspect, filter, sort, read, and save tabular data using Pandas.

**Day 4 completed.** 🚀
