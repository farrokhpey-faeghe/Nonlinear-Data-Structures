# EECS 2510 — Homework 6: Linear Sorting Algorithms

**Course:** EECS 2510 — Non-Linear Data Structures  
**Semester:** Fall 2026  
**Instructor:** Dr. Kishwar Ahmed  
**Topic:** Linear Sorting Algorithms  
**Assignment:** Homework 6

---

## 1. Assignment Overview

In this assignment, students will implement, test, and experimentally compare three sorting algorithms using C++.

The primary objectives are to understand how different sorting techniques operate, analyze their computational complexity, and evaluate their actual execution times.

Students will work with:

- **Insertion Sort**
- **Bucket Sort**
- **Radix Sort (Base 10)**

The assignment requires students to implement the algorithms, perform timing experiments with randomly generated data, calculate average execution times, and compare experimental observations with theoretical time-complexity analysis.

This README provides conceptual explanations and implementation guidance only. It does not contain completed implementations, experimental results, or answers to the assignment questions.

## 2. Learning Objectives

By completing this assignment, students should be able to:

1. Explain the fundamental principles of insertion sort, bucket sort, and radix sort.
2. Distinguish comparison-based sorting from distribution-based sorting.
3. Implement sorting algorithms using C++ vectors.
4. Understand how references allow functions to modify existing data structures.
5. Work with buckets and digit-based processing.
6. Generate random datasets for algorithm testing.
7. Measure wall-clock execution time.
8. Conduct controlled experiments across different input sizes.
9. Calculate average execution times from repeated trials.
10. Interpret experimental results in relation to theoretical time complexity.

## 3. Prerequisites

Before beginning the assignment, students should be familiar with:

- C++ functions and parameter passing
- `std::vector`
- Loops and conditional statements
- Integer division and modulo operations
- Basic sorting concepts
- Random number generation
- Time-complexity notation
- Compiling and running C++ programs

Students should review the sorting material covered in class and the relevant course resources.

## 4. Understanding In-Place Sorting

All three sorting functions in this assignment must use the specified function interfaces.

```cpp
void insertionSort(std::vector<int>& numbers);

void bucketSort(std::vector<int>& numbers, int numBuckets);

void radixSort(std::vector<int>& numbers);
```

### Passing a Vector by Reference

Consider the parameter:

```cpp
std::vector<int>& numbers
```

The `&` symbol indicates that the vector is passed by reference.

This means the function receives access to the original vector rather than a separate copy.

As a result, modifications made to the vector inside the function are reflected in the caller.

For this assignment, sorting in place means that the original input vector must contain the sorted result after the function finishes.

**Important distinction:** In this assignment, in-place sorting refers to modifying the original vector rather than returning a sorted copy. It does not mean that every algorithm must use constant additional memory.

Bucket sort and radix sort may require temporary storage during execution.

### Questions to Consider

- What is the difference between passing a vector by value and passing it by reference?
- Why is the reference symbol required in the specified function signatures?
- Why is returning a new vector unnecessary for these functions?

## 5. Part A — Insertion Sort

### Conceptual Overview

Insertion sort is a comparison-based sorting algorithm.

The algorithm builds a sorted portion of the input incrementally.

At each stage, it considers an element and determines its appropriate position among the elements that have already been processed.

The process continues until the entire sequence is ordered.

### Characteristics

- Comparison-based sorting algorithm
- Maintains a sorted portion of the input
- Does not require a separate bucket structure
- Can perform efficiently on small or nearly sorted inputs
- Its performance depends on the initial ordering of the elements

### Required Function

```cpp
void insertionSort(std::vector<int>& numbers);
```

Students must reuse the insertion sort function developed in Homework 5.

### Implementation Guidance

Students should review their existing implementation and ensure that:

- It accepts a vector by reference.
- It modifies the original vector.
- It correctly sorts integer values.
- It handles empty vectors.
- It handles vectors containing one element.
- It supports repeated values.
- It works with already sorted and reverse-ordered input.

### Time-Complexity Concepts

Review the distinction between:

- Best-case time complexity
- Average-case time complexity
- Worst-case time complexity
- Auxiliary space complexity

Consider how the number of comparisons and element movements depends on the original arrangement of the input.

Students should use their understanding of these concepts when interpreting their timing results.

## 6. Part B — Bucket Sort

### Conceptual Overview

Bucket sort is a distribution-based sorting algorithm.

Instead of immediately sorting every element together, the algorithm distributes input values among multiple groups called *buckets*.

The elements within each bucket are then sorted, and the buckets are combined to produce the final ordered sequence.

For this assignment, students must use **insertion sort to sort the contents of each bucket**.

### Required Function

```cpp
void bucketSort(std::vector<int>& numbers, int numBuckets);
```

### Understanding Buckets

A bucket is a container that holds elements belonging to a particular portion of the input's value range.

The distribution of values determines which bucket receives each element.

The number of buckets affects how many elements may be grouped together.

### Important Concepts

Students should understand:

- How the input value range is determined
- How values are assigned to buckets
- How the number of buckets influences distribution
- Why elements within individual buckets must be sorted
- How the sorted buckets are combined
- Why bucket order matters

### Bucket Distribution

The assignment provides pseudocode for determining the appropriate bucket index.

Students should carefully study the supplied calculation and understand how it maps a value into a valid bucket index.

Special attention should be given to boundary conditions and the maximum input value.

### Sorting Individual Buckets

The assignment explicitly requires insertion sort within each bucket.

Students should understand how the insertion sort function from Part A can be reused for this purpose.

### Combining Buckets

After the elements within each bucket have been sorted, the contents must be combined in the correct order.

Students should consider how to copy the final ordered sequence back into the original input vector.

### Edge Cases

Consider the following situations during development:

- Empty input
- A vector containing one element
- Repeated values
- All values being identical
- Values concentrated in a small range
- Values distributed across a wide range
- Empty buckets
- Buckets containing multiple elements

### Complexity Considerations

Bucket sort performance depends on several factors, including:

- The number of elements
- The number of buckets
- The distribution of values
- The algorithm used to sort individual buckets

Students should consider why a relatively balanced distribution may behave differently from a highly uneven distribution.

## 7. Part C — Radix Sort

### Conceptual Overview

Radix sort is a non-comparison-based sorting algorithm that processes integers according to their digits.

For this assignment, students must implement **base-10 radix sort** using the pseudocode provided in the homework document.

The supplied algorithm processes digits beginning with the least significant digit.

This approach is known as *Least Significant Digit (LSD) Radix Sort*.

### Required Function

```cpp
void radixSort(std::vector<int>& numbers);
```

### Understanding Base 10

The decimal number system uses ten possible digit values:

0 through 9.

Consequently, the algorithm uses ten digit buckets during each processing pass.

### Least Significant Digit

The least significant digit is the rightmost digit of a decimal integer.

The algorithm processes progressively more significant digit positions until all required positions have been considered.

### Important Concepts

Students should understand:

- Decimal digit positions
- Integer division
- Modulo operations
- Determining the number of digits in a value
- Distributing values into digit buckets
- Combining digit buckets
- Repeating the process for subsequent digit positions

### Integer Division and Modulo

In C++, integer division and modulo are useful for extracting information from integer values.

Review the following operators:

```cpp
/
%
```

Students should understand how these operators behave with non-negative integers and how they can support digit-based processing.

### Maximum Digit Length

The supplied pseudocode includes helper procedures to determine the maximum number of digits across the input values.

Students should understand why the number of passes is related to the digit length of the largest value.

### Stability

Stability is an important property of sorting algorithms.

A stable sorting procedure preserves the relative order of elements with equal sorting keys.

Students should understand why preserving order within digit buckets is important for LSD radix sort.

### Edge Cases

Students should consider:

- Empty vectors
- Single-element vectors
- Inputs containing zero
- Values with different numbers of digits
- Repeated values
- Already sorted vectors
- Reverse-ordered vectors

### Complexity Considerations

Radix sort performance is influenced by:

- The number of input elements
- The number of digit positions processed
- The numeric base
- The work required to distribute and collect elements during each pass

Students should consider how these factors influence theoretical running time.

## 8. Part D — Experimental Performance Comparison

The assignment requires students to compare the execution times of all three algorithms.

The purpose is to examine how running time changes with input size and how the observed results relate to theoretical analysis.

### Required Input Sizes

The assignment specifies the following input sizes:

| Experiment | Vector Size (N) |
|---|---:|
| 1 | 10 |
| 2 | 100 |
| 3 | 1,000 |
| 4 | 10,000 |

### Random Data Requirements

For each input size, generate random vectors containing non-negative integer values from:

**0 through 999, inclusive.**

Each input-size experiment must be repeated **10 times**.

### Fair Algorithm Comparison

A meaningful comparison requires consistent experimental conditions.

For each trial:

1. Generate a random input vector of the required size.
2. Preserve the original data before sorting.
3. Ensure all three sorting algorithms receive equivalent input data.
4. Measure the sorting operation separately for each algorithm.
5. Record the wall-clock execution time.
6. Repeat the experiment for the required number of trials.

Because the sorting functions modify their input vectors, students should ensure that one algorithm does not receive data already sorted by another algorithm.

### Measuring Wall-Clock Time

Wall-clock time represents the actual elapsed time between the start and end of an operation.

For this assignment, students must measure sorting time in **milliseconds**.

C++ provides timing utilities through:

```cpp
#include <chrono>
```

Students should review the following concepts:

- `std::chrono::steady_clock`
- Recording start and end timestamps
- Calculating elapsed durations
- Converting durations into milliseconds

Timing should focus on the sorting operation itself rather than unrelated setup or output operations.

### Important Measurement Considerations

Experimental timing can be influenced by:

- Input size
- Compiler optimization settings
- Processor performance
- Operating-system scheduling
- Background processes
- Memory allocation
- Timer resolution
- Measurement overhead

For small datasets, execution times may be extremely short.

Students should be careful when interpreting results that are close to the timer's measurement resolution.

## 9. Calculating Average Execution Time

For each algorithm and input size, students must calculate the average wall-clock execution time across ten trials.

The arithmetic mean is defined as:

\[
\overline{t}=\frac{1}{R}\sum_{i=1}^{R}t_i
\]

Where:

- \(\overline{t}\) represents average elapsed time.
- \(t_i\) represents the measured time for trial \(i\).
- \(R\) represents the number of trials.

For this assignment, \(R=10\).

All reported averages must be expressed in milliseconds.

Students should retain enough decimal precision to make meaningful comparisons between algorithms.

## 10. Suggested Experimental Data Organization

Students may organize their collected timing results using a table such as the following.

The table intentionally contains no measurements.

| Input Size (N) | Insertion Sort (ms) | Bucket Sort (ms) | Radix Sort (ms) |
|---|---|---|---|
| 10 | — | — | — |
| 100 | — | — | — |
| 1,000 | — | — | — |
| 10,000 | — | — | — |

Each cell should contain the average execution time calculated from ten trials.

Students should report their own measured values rather than theoretical estimates.

## 11. Understanding Time Complexity

The assignment requires students to compare experimental running times with average-case Big O time complexity.

Big O notation describes how the amount of computational work grows as the input size increases.

### Important Distinctions

**Theoretical time complexity**

Describes the asymptotic growth of an algorithm's computational requirements.

**Measured execution time**

Represents the actual elapsed time observed while running a program on a specific computer.

These concepts are related but are not identical.

### Factors Affecting the Comparison

Students should consider:

- Input size
- Input distribution
- Number of operations
- Memory allocation overhead
- Constant factors
- Compiler optimization
- System-level timing variability

An algorithm with favorable asymptotic complexity is not necessarily the fastest for every small input.

### Questions for Analysis

Students should independently investigate:

1. How does the running time of each algorithm change as N increases?
2. How does the data distribution affect bucket sort?
3. What role does digit length play in radix sort?
4. How do theoretical growth rates differ from observed elapsed times?
5. Why might measured results not perfectly follow theoretical predictions?

Do not assume that the experimental outcomes must match a particular ranking.

## 12. Correctness Testing

Before conducting performance experiments, students should verify the correctness of their sorting functions.

Timing an incorrect implementation does not produce a valid algorithm comparison.

### Recommended Test Categories

| Test Category | Purpose |
|---|---|
| Empty vector | Verify correct handling of zero elements |
| Single element | Verify behavior with minimal input |
| Already sorted input | Check handling of ordered data |
| Reverse-ordered input | Check handling of descending data |
| Duplicate values | Ensure repeated elements are preserved |
| All equal values | Check uniform-value handling |
| Input containing zero | Verify valid non-negative boundary handling |
| Random input | Check general correctness |
| Larger input | Check behavior with increasing vector size |

### Correctness Criteria

A sorting function should:

- Produce values in nondecreasing order.
- Preserve the number of elements.
- Preserve all original values, including duplicates.
- Avoid invalid memory accesses.
- Modify the original vector as required.

Students may compare the output against a trusted standard-library sort during local testing.

However, the submitted implementations must follow the algorithms required by the assignment.

## 13. Common Implementation Mistakes

The following issues are frequently encountered when implementing sorting algorithms.

### 13.1 Passing Vectors by Value

Accidentally passing a vector by value creates a copy rather than modifying the original vector.

Verify the required function signatures.

### 13.2 Incorrect Bucket Indexing

An incorrect index calculation can cause an invalid bucket access.

Students should verify that the calculated index remains within the allocated bucket range.

### 13.3 Forgetting to Sort Individual Buckets

Distributing values into buckets alone does not necessarily produce a sorted result.

The required sorting operation must be applied within each bucket.

### 13.4 Incorrect Digit Processing

For radix sort, students should carefully review the order in which digit positions are processed.

### 13.5 Losing Relative Order During Radix Processing

Incorrect handling of digit buckets may affect the ordering established during earlier passes.

Review the importance of stable collection and distribution.

### 13.6 Reusing Modified Experimental Data

Running one sorting algorithm on data already sorted by another algorithm makes the comparison less meaningful.

Every algorithm should receive equivalent input values within each trial.

### 13.7 Including Unrelated Work in Timing

Generating random numbers, printing vectors, and displaying results should not be included in the measured sorting duration.

### 13.8 Measuring Only One Trial

A single execution time may be affected by system noise.

The assignment specifically requires ten trials for each input size.

### 13.9 Confusing Milliseconds and Other Units

Students must report average wall-clock time in milliseconds.

Be consistent about the units used throughout the experiment and report.

## 14. Compiling and Running the Program

The assignment requires the source code to be submitted as:

```text
sortComparison.cpp
```

Students can compile the program using a C++ compiler.

For example, with GNU g++:

```bash
g++ -std=c++17 -Wall -Wextra sortComparison.cpp -o sortComparison
```

Run the compiled program on Linux or macOS:

```bash
./sortComparison
```

On Windows, the generated executable can be run from the appropriate terminal.

Students may use compiler optimization options, provided that the settings are applied consistently and are permitted by their instructor.

For reproducibility, students should record the compiler and relevant compilation settings used for their experiments.

## 15. Performance Report Guidelines

In addition to the C++ source code, students must submit a separate document containing their timing results and analysis.

The assignment permits a format such as PDF.

### Suggested Report Organization

**Section 1 — Experimental Setup**

Briefly describe the environment and experimental procedure.

**Section 2 — Average Execution Times**

Present the average running times for each sorting algorithm and input size.

**Section 3 — Small-Input Performance**

Discuss the observed behavior for smaller input sizes.

**Section 4 — Large-Input Performance**

Discuss the observed behavior as the input size increases.

**Section 5 — Theoretical Comparison**

Compare the experimental observations with the relevant average-case time complexities.

**Section 6 — Discussion**

Explain possible reasons for differences between theoretical expectations and measured performance.

The report should contain the student's own measurements and conclusions.

## 16. Submission Requirements

According to the assignment instructions, students must submit:

### C++ Source Code

File name:

```text
sortComparison.cpp
```

The source file must contain the required sorting functionality.

### Separate Results Document

A separate document, such as a PDF, containing:

- Average wall-clock execution times in milliseconds
- Results for all required input sizes
- Comparisons between the sorting algorithms
- Discussion of performance for small and large N
- Comparison with theoretical average-case complexity

### Assignment Grading Components

| Component | Points |
|---|---:|
| Bucket sort implementation | 3 |
| Radix sort implementation | 3 |
| Performance experiments and analysis | 4 |
| **Total** | **10** |

Insertion sort is reused from Homework 5.

## 17. Pre-Submission Checklist

Before submitting, verify the following:

- [ ] The source file is named `sortComparison.cpp`.
- [ ] Insertion sort from Homework 5 is included.
- [ ] Bucket sort follows the required function signature.
- [ ] Bucket sort uses insertion sort for individual buckets.
- [ ] Radix sort follows the required function signature.
- [ ] Radix sort uses base-10 digit processing.
- [ ] All sorting functions modify the original vector.
- [ ] All algorithms have been tested for correctness.
- [ ] All four required input sizes have been tested.
- [ ] Random values are generated within the specified range.
- [ ] Ten trials are completed for each input size.
- [ ] Equivalent input data is used for fair comparisons.
- [ ] Execution times are measured in milliseconds.
- [ ] Average execution times are calculated.
- [ ] A separate performance report is prepared.
- [ ] All required analysis questions are addressed.

## 18. Academic Integrity and Permitted Resources

The assignment explicitly permits using pseudocode and code provided in:

- The assignment document
- The Cormen textbook
- The course Blackboard materials

The assignment states that no other external sources are allowed for solving the problem.

Students must follow these restrictions when implementing and submitting their work.

This README is intended as a conceptual teaching guide and does not replace the official assignment instructions or provide implementation solutions.

## 19. Teaching Assistant Notes

The main learning objective is not simply to produce three working sorting functions.

Students are expected to understand the differences between the algorithms and develop practical experience with experimental algorithm analysis.

Particular attention should be given to:

- Correctness before benchmarking
- Proper use of vector references
- Accurate bucket and digit handling
- Consistent experimental methodology
- The distinction between algorithmic complexity and actual execution time
- Interpreting results rather than simply reporting numbers

Students are encouraged to consult course lectures, the prescribed textbook, and the official assignment document if clarification is needed.

---

**EECS 2510 — Non-Linear Data Structures**  
**Homework 6 — Linear Sorting Algorithms**  
*Teaching Assistant Guidance — No Assignment Solutions Included*
