# 🚀 Complete PySpark Interview Questions & Practical Preparation

A comprehensive collection of **PySpark Interview Questions** covering Spark Fundamentals, Architecture, DataFrame Operations, RDD, Performance Optimization, Memory Management, Window Functions, Date Functions, Caching, and Real-World Practical Coding Scenarios.

This repository is designed for Data Engineers and aspiring Big Data Engineers preparing for technical interviews.

**Preparation Objective:**
- Understand PySpark theoretical concepts.
- Practise PySpark DataFrame API.
- Solve interview questions using Spark SQL.
- Understand real-world Data Engineering scenarios.
- Prepare for performance optimization and debugging questions.

---

# 📚 Table of Contents

## Part 1: Theoretical Interview Questions

- [Page 1: PySpark Fundamentals & Spark Architecture](#page-1-pyspark-fundamentals--spark-architecture)
- [Page 2: Frequently Asked PySpark Interview Questions](#page-2-frequently-asked-pyspark-interview-questions)
- [Page 3: PySpark DataFrame Operations & Practical Concepts](#page-3-pyspark-dataframe-operations--practical-concepts)
- [Page 4: Advanced PySpark Concepts & Frequently Asked Questions](#page-4-advanced-pyspark-concepts--frequently-asked-questions)

## Part 2: Practical Interview Questions

1. Duplicate Records Handling
2. Customer and Order Table Questions
3. Employee and Department Table Questions
4. Array and Device Data Questions
5. JSON Data Processing Questions
6. Window Functions and Sales Analysis
7. Missing Number Problem
8. Group Multiple Rows into a Single Row
9. Combine Multiple Lists

## Final Sections

- Complete Topic Coverage
- Interview Preparation Checklist
- Preparation Strategy

---

# PART 1: THEORETICAL INTERVIEW QUESTIONS

# Page 1: PySpark Fundamentals & Spark Architecture

## 1. Spark Fundamentals

1. What is a Lineage Graph in Apache Spark?
2. What is DAG (Directed Acyclic Graph) in Spark?
3. What is Lazy Evaluation in Spark?
4. How does Spark perform Data Partitioning?

## 2. Data Partitioning

5. What is the difference between `repartition()` and `coalesce()` in Spark?

## 3. Transformations & Actions

6. What are Transformations in Spark?
7. Are Read and Write operations in Spark Transformations or Actions?

## 4. Spark Execution

8. What is the difference between a Job, Stage, and Task in Spark?
9. Does Spark perform In-Memory Computation? How does it work when running on a Cluster?
10. What happens when the Cluster's available memory is less than the size of the data being processed?

## 5. Spark Architecture & Deployment

11. Explain the Architecture of Apache Spark.
12. What are the different Deployment Modes of Spark?

---

# Page 2: Frequently Asked PySpark Interview Questions

## 6. Data Skewness & Performance

13. How does Data Skewness occur in Spark?
14. How can you deal with Data Skewness?
15. What is Salting in Spark?
16. How can you optimize a Spark Application? *(Commonly Asked Question)*

## 7. RDD & Data Processing

17. What is the difference between `reduceByKey()` and `groupByKey()`?
18. What is the difference between RDD, DataFrame, and Dataset?

## 8. Broadcast & Accumulator

19. What is the difference between Broadcast Variables and Accumulator Variables?

## 9. Memory Management & Failures

20. What causes Out-of-Memory (OOM) errors in Spark?
21. What are the common Driver and Executor OOM scenarios?
22. How can you prevent or handle OOM errors in Spark?

---

# Page 3: PySpark DataFrame Operations & Practical Concepts

## 10. Hadoop vs Spark & Spark Advantages

23. What is the difference between Hadoop and Spark?
24. Why is Spark faster than MapReduce or Hadoop?
25. What are the advantages of Apache Spark?

## 11. Spark Fundamentals & DataFrame / RDD

26. What is DAG?
27. What is Lazy Evaluation?
28. What is DataFrame / RDD?
29. What is the difference between DataFrame and RDD?

## 12. Reading Data & File Formats

30. What is the use of `header` and `inferSchema` in PySpark?
31. Which file format is better: Parquet, JSON, or CSV?

## 13. DataFrame Column Operations

32. What is the difference between `withColumn()` and `withColumnRenamed()`?
33. What is a Filter Condition in PySpark?

## 14. Duplicate Handling

34. What is the difference between `distinct()` and `dropDuplicates()`?
35. Does `distinct()` modify the original DataFrame?
36. What happens if we use `dropDuplicates()` without passing column names?
37. Can `distinct()` remove duplicates based on only one column?

## 15. Sorting Operations

38. What is the difference between `sort()` and `orderBy()`?
39. What is the difference between `sort()`, `orderBy()`, and `sortWithinPartitions()`?

## 16. Union Operations

40. What is the difference between `union()` and `unionAll()`?
41. Practise `union()`, `distinct()`, `dropDuplicates()`, and `unionByName()`.

## 17. Handling Null Values

42. What is the difference between `fill()` and `fillna()`?

## 18. Displaying & Collecting Data

43. What is the difference between `show()` and `collect()`?

## 19. Schema & Data Types

44. What is the difference between `StructType` and `StructField`? *(Important Interview Question)*
45. When do we use `StructType` and `StructField`?

## 20. Pivot & Unpivot

46. What is the difference between Pivot and Unpivot operations in PySpark?

---

# Page 4: Advanced PySpark Concepts & Frequently Asked Questions

## 21. UDF (User Defined Functions)

47. What is UDF in PySpark?
48. What is the difference between UDF and Built-in Functions?

## 22. DataFrame Transformations

49. What is the difference between `withColumn()` and `transform()`?
50. What is `transform()` in PySpark?

## 23. Temporary Views & Tables

51. What is `createOrReplaceTempView()`?
52. What is the difference between a Temporary View and a Permanent Table?
53. What is the difference between `createTempView()` and `createOrReplaceTempView()`?

## 24. Window Functions

54. What are Window Functions in PySpark?
55. What is the difference between `lag()` and `lead()`?
56. What is the difference between `row_number()`, `rank()`, and `dense_rank()`?

## 25. Partitioning & Grouping

57. What is the difference between `partitionBy()` and `groupBy()`?
58. What is the difference between `repartition()` and `coalesce()`?
59. What is `partitionBy()` in PySpark and what are its two types?

## 26. Date & Time Functions

60. What is the difference between `date_format()`, `to_date()`, and `to_timestamp()`?
61. What are `date_add()` and `date_sub()` in PySpark?

## 27. Explode & Array Functions

62. What is the difference between `explode()`, `explode_outer()`, and `flatten()`?
63. What are `explode()` and `explode_outer()` in PySpark?

## 28. Cache & Persist

64. What is the difference between Cache and Persist in PySpark?

---

# PART 2: PRACTICAL PYSPARK & SPARK SQL INTERVIEW QUESTIONS

This section contains practical PySpark and Spark SQL interview questions based on real-world Data Engineering scenarios.

**Objective:** Solve every question using both PySpark DataFrame API and Spark SQL wherever applicable.

---

# 1. Duplicate Records Handling

## Question 1: Find Duplicate Records

1. Find and display duplicate records present in a DataFrame.
2. Remove duplicate entries from a DataFrame.

**Topics:** `distinct()`, `dropDuplicates()`, GroupBy, Spark SQL.

**Solve using:** PySpark and Spark SQL.

---

# 2. Customer and Order Table Questions

## Given: Two Tables

- Customer Table
- Order Table

## Questions

1. Find customers who have not placed any orders.
2. Find customers who have placed at least one order.

**Topics:** Joins, Left Anti Join, Inner Join, Exists, Not Exists.

**Solve using:** PySpark and Spark SQL.

---

# 3. Employee and Department Table Questions

## Given: Two Tables

- Employee Table
- Department Table

## Questions

1. Find the highest salary in each department based on department name.
2. Find the employee who is receiving the highest salary in each department.
3. Find the lowest salary in each department based on department name.
4. Find the employee who is receiving the lowest salary in each department.

**Topics:** Joins, GroupBy, Aggregate Functions, Window Functions, Rank, Dense Rank.

**Solve using:** PySpark and Spark SQL.

---

# 4. Array and Device Data Questions

## Question 1: Flatten Array Data

We have data in a single row containing an array:

`[1, 2, 3]`

Convert the array elements into separate rows.

**Expected Concept:** Flattening an array into row-wise records.

## Question 2: Find Whether a Device Was Pinged or Not

Given a customer dataset containing device information and NULL values:

1. Find out whether a device was pinged or not.
2. Identify customers whose device information is NULL.
3. Identify customers whose device information is available.

**Topics:** Array, Explode, NULL Handling, Conditional Expressions, Filtering.

**Solve using:** PySpark and Spark SQL.

---

# 5. JSON Data Processing Questions

## Given: JSON Data in String Format

We are receiving data in the form of a JSON string.

Example:

```json
{
    "street": "123 St",
    "city": "Delhi"
}
```

## Questions

1. We are getting data in the form of a JSON string. Convert it into a structured JSON format.
2. After converting the JSON string, create separate columns from the JSON body.
3. Extract individual fields such as `street` and `city` into separate DataFrame columns.

**Topics:** JSON, StructType, StructField, `from_json()`, Schema Definition, Column Extraction.

**Solve using:** PySpark and Spark SQL.

---

# 6. Window Functions and Sales Analysis

## Given: Sales Data

| Date | Sales |
|---|---:|
| 2024-01-01 | 20000 |
| 2024-01-02 | 10000 |
| 2024-01-03 | 150000 |
| 2024-01-04 | 100000 |
| 2024-01-05 | 210000 |

## Questions

1. Find cumulative sales or running total sales.
2. Find the previous sales value for each record.
3. Find the next sales value for each record.

**Topics:** Window Functions, `Window()`, `sum()`, `lag()`, `lead()`, `orderBy()`.

**Solve using:** PySpark and Spark SQL.

---

# 7. Missing Number Problem

## Given: ID Column

```text
ID
---
1
2
5
7
8
10
```

## Questions

1. Find the missing numbers from the given sequence.
2. Identify all missing numbers between the minimum and maximum ID values.

**Topics:** Sequence Generation, Range, Joins, Anti Join, Explode.

**Solve using:** PySpark and Spark SQL.

---

# 8. Group Multiple Rows into a Single Row

## Question

Given multiple rows containing customer information and purchase details:

1. Group multiple rows into a single row.
2. Combine multiple values belonging to the same customer into one row.
3. Aggregate multiple purchase values into a single collection.

**Topics:** GroupBy, `collect_list()`, `collect_set()`, Aggregation.

**Solve using:** PySpark and Spark SQL.

---

# 9. Combine Multiple Lists

## Given: Two Lists

```python
list1 = ["a", "b", "c", "d"]

list2 = [1, 2, 3, 4]
```

## Questions

1. How do you combine two lists into a single list?
2. How do you combine multiple lists using PySpark?
3. How do you convert two lists into an RDD?
4. How do you create a DataFrame from two combined lists?

**Topics:** Python Lists, RDD, `parallelize()`, `zip()`, `toDF()`.

**Solve using:** PySpark and Spark SQL wherever applicable.

---

# 📌 COMPLETE TOPIC COVERAGE

## Theoretical Concepts

| No. | Topic |
|:---:|---|
| 1 | Spark Fundamentals & Architecture |
| 2 | DAG & Lineage |
| 3 | Lazy Evaluation |
| 4 | Data Partitioning |
| 5 | Transformations & Actions |
| 6 | Jobs, Stages & Tasks |
| 7 | Spark Deployment Modes |
| 8 | Data Skewness & Salting |
| 9 | Shuffle Optimization |
| 10 | RDD vs DataFrame vs Dataset |
| 11 | Broadcast & Accumulator |
| 12 | Memory Management & OOM |
| 13 | Hadoop vs Spark |
| 14 | File Formats: Parquet, JSON & CSV |
| 15 | DataFrame Operations |
| 16 | Duplicate Handling |
| 17 | Sorting & Union |
| 18 | Null Handling |
| 19 | StructType & StructField |
| 20 | Pivot & Unpivot |
| 21 | UDF & Built-in Functions |
| 22 | withColumn & transform |
| 23 | Temporary Views & Permanent Tables |
| 24 | Window Functions |
| 25 | lag, lead, row_number, rank, dense_rank |
| 26 | partitionBy vs groupBy |
| 27 | Date & Time Functions |
| 28 | explode, explode_outer & flatten |
| 29 | Cache & Persist |
| 30 | repartition & coalesce |

## Practical Concepts

| No. | Topic | Practical Concepts |
|:---:|---|---|
| 1 | Duplicate Records | distinct, dropDuplicates |
| 2 | Customer and Orders | Joins, Left Anti Join |
| 3 | Employee and Department | GroupBy, Max, Min, Window |
| 4 | Array and Device Data | Explode, NULL Handling |
| 5 | JSON Processing | from_json, StructType |
| 6 | Sales Analysis | Running Total, Lag, Lead |
| 7 | Missing Numbers | Sequence, Range, Anti Join |
| 8 | Group Multiple Rows | collect_list, collect_set |
| 9 | Combine Multiple Lists | RDD, parallelize, zip |

---

---

**Happy Learning & Happy Coding! 🚀**

*Keep Learning | Keep Practising | Become a Better Data Engineer*
