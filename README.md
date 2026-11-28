
# 🚀 PySpark Interview Questions

A comprehensive collection of **PySpark Interview Questions** covering Spark Fundamentals, Architecture, DataFrame Operations, RDD, Performance Optimization, Memory Management, and Practical Coding Concepts.

This repository is designed for Data Engineers and aspiring Big Data Engineers preparing for technical interviews.

---

## 📚 Table of Contents

- [Page 1: PySpark Fundamentals & Spark Architecture](#page-1-pyspark-fundamentals--spark-architecture)
- [Page 2: Frequently Asked PySpark Interview Questions](#page-2-frequently-asked-pyspark-interview-questions)
- [Page 3: PySpark DataFrame Operations & Practical Questions](#page-3-pyspark-dataframe-operations--practical-questions)
- [Topic Coverage](#-topic-coverage)

---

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

# Page 3: PySpark DataFrame Operations & Practical Questions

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

# 📌 Topic Coverage

| No. | Topics |
|:---:|---|
| 1 | Spark Fundamentals & Architecture |
| 2 | DAG & Lineage |
| 3 | Lazy Evaluation |
| 4 | Data Partitioning |
| 5 | Transformations & Actions |
| 6 | Jobs, Stages & Tasks |
| 7 | Deployment Modes |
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

---

## 📊 Interview Preparation Progress

| Description | Count |
|---|:---:|
| Original Interview Questions | 22 |
| Additional Interview Questions | 24 |
| **Total Questions** | **46** |
| Preparation Pages | 3 |

---

## 🎯 Preparation Strategy

- Understand the theoretical concepts.
- Practise every DataFrame operation using real datasets.
- Write PySpark code for each practical question.
- Understand Spark execution plans using `explain()`.
- Practise performance optimization and debugging scenarios.
- Prepare real-world examples for interview discussions.

---

**Happy Learning & Happy Coding! 🚀**

*Keep Learning | Keep Practising | Become a Better Data Engineer*
