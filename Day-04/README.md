# 🚀 Day 04 — Python For Loops, OOP Polymorphism & Pandas Basics

## 📌 Overview

On Day 4 of my **90-Day AI/ML Engineer Learning Journey**, I focused on three important areas:

1. Python programming — For Loops
2. Object-Oriented Programming — Polymorphism
3. Data Analysis — Pandas Basics

---

## 🐍 1. Python — For Loops

### Topics Covered
- Introduction to `for` loops
- Using the `range()` function
- Understanding start, stop, and step
- Loop counters
- Iterating through number sequences
- Performing mathematical calculations using loops

### Practical Coding Exercises
1. Print numbers from 1 to N.
2. Calculate the sum of numbers from 1 to N.
3. Print the multiplication table of a number.
4. Print even numbers within a given range.
5. Print odd numbers within a given range.
6. Calculate squares of numbers.

### Key Learnings
- Using `for` loops to repeat instructions.
- Understanding that the stop value in `range()` is excluded.
- Using counters and accumulators.
- Applying the modulus operator (`%`) to identify even and odd numbers.

### Assessment Result

| Assessment | Score |
|---|---:|
| Python For Loops Test | 10/10 (100%) |

**Notebook:** `Day_04_For_Loops.ipynb`

---

## 🧩 2. Object-Oriented Programming — Polymorphism

### What is Polymorphism?

Polymorphism means **Many Forms**. It allows the same method, function, or operator to behave differently depending on the object or data type.

### Topics Covered

- Introduction to Polymorphism
- Method Overriding
- Polymorphism Using Inheritance
- Duck Typing in Python
- Method Overloading in Python
- Operator Overloading
- Magic Methods (Dunder Methods)

### Important Concepts

| Concept | Description |
|---|---|
| Polymorphism | Same interface with different behaviors |
| Method Overriding | Child class provides its own implementation of a parent method |
| Inheritance | Reusing and extending parent class functionality |
| Duck Typing | Object behavior matters more than its class or type |
| Method Overloading | Using different parameter combinations with the same method name |
| Operator Overloading | Defining how operators work with custom objects |

### Important Magic Methods

| Operator | Magic Method |
|---|---|
| `+` | `__add__()` |
| `-` | `__sub__()` |
| `*` | `__mul__()` |
| `==` | `__eq__()` |

### Practical Examples

- Created Dog, Cat, and Cow classes with different `sound()` methods.
- Implemented method overriding using an Animal parent class.
- Practiced polymorphism through inheritance.
- Demonstrated duck typing using Car, Bike, and Robot classes.
- Implemented method overloading alternatives using default arguments and `*args`.
- Practiced operator overloading using a Student class and `__add__()`.
- Implemented an `area()` method for Circle, Rectangle, and Square classes.

### Key Learnings

- Different objects can use the same method name with different behaviors.
- Method overriding is an example of runtime polymorphism.
- Python supports duck typing.
- Python does not directly support traditional method overloading through multiple method definitions with the same name.
- Special methods allow custom classes to work with operators.

**Notebook:** `Day_04_oops.ipynb`

---

## 🐼 3. Data Analysis — Pandas Basics

### Topics Covered

- Introduction to Pandas
- Importing Pandas
- Creating Pandas Series
- Creating Pandas DataFrames
- Understanding rows and columns
- Reading CSV files
- Writing DataFrames to CSV files
- Exploring datasets
- Selecting columns
- Filtering rows
- Sorting data

### Important Pandas Functions

| Function / Attribute | Purpose |
|---|---|
| `pd.Series()` | Creates a Series |
| `pd.DataFrame()` | Creates a DataFrame |
| `df.shape` | Returns rows and columns |
| `df.columns` | Displays column names |
| `df.dtypes` | Shows data types |
| `df.head()` | Displays first rows |
| `df.tail()` | Displays last rows |
| `df.info()` | Shows dataset information |
| `df.describe()` | Provides statistical summary |
| `pd.read_csv()` | Reads a CSV file |
| `df.to_csv()` | Saves a DataFrame as CSV |
| `df.sort_values()` | Sorts DataFrame values |

### Practical Work

- Created a student dataset using a Python dictionary.
- Converted the dataset into a Pandas DataFrame.
- Explored dataset structure and data types.
- Saved and loaded CSV files.
- Selected individual and multiple columns.
- Filtered rows using single and multiple conditions.
- Used `&` to combine filtering conditions.
- Sorted student records based on marks.

### Key Learnings

- A Series is a one-dimensional data structure.
- A DataFrame is a two-dimensional tabular data structure.
- Pandas makes data manipulation and analysis easier.
- `pd.read_csv()` reads CSV files.
- `df.to_csv()` saves DataFrames as CSV files.

### Assessment Result

| Assessment | Score |
|---|---:|
| Pandas Basics Test | 9/10 (90%) |

**Notebook:** `Day_4_Pandas_Basics.ipynb`

---

## 📂 Day 04 Repository Structure

```text
Day-04/
│
├── Day_04_For_Loops.ipynb
├── Day_04_oops.ipynb
├── Day_4_Pandas_Basics.ipynb
└── README.md
```

---

## 📊 Day 04 Progress Summary

| Subject | Progress |
|---|---|
| Python For Loops | Completed |
| OOP Polymorphism | Completed |
| Pandas Basics | Completed |

### Assessment Results

| Assessment | Score |
|---|---:|
| Python For Loops | 10/10 (100%) |
| Pandas Basics | 9/10 (90%) |

---

## 🎯 Key Takeaways

Today, I strengthened my Python programming skills, learned how polymorphism makes object-oriented programs more flexible, and explored Pandas for working with structured datasets.

These concepts will help me develop stronger programming, problem-solving, and data analysis skills for future Machine Learning and AI projects.

**Day 04 Completed Successfully! 🚀**

*Learn every day. Code every day. Keep improving.*
