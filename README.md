##  Overview

This notebook contains implementations and analysis of fundamental algorithms covered in **Analysis and Design of Algorithms (ADA)**.

It includes:

* Searching Algorithms
* Sorting Algorithms
* Recursion vs Iteration Examples
* Time Complexity Visualization using Graphs
* Step Counting for Performance Comparison

The main goal of this assignment is to understand:

* How algorithms work internally
* Their time complexity
* Their growth rate using graphical visualization

---

#  1. Searching Algorithms

## 1.1 Linear Search

### 🔹 Concept

Linear Search checks each element one by one until the target is found.

### 🔹 Time Complexity

* Best Case: **O(1)**
* Worst Case: **O(n)**

### 🔹 Implementation Details

* Takes 5 user inputs.
* Searches for a fixed target (20).
* Prints index if found.

### 🔹 Graph

A comparison graph between:

* Linear Search → **O(n)**
* Binary Search → **O(log n)**

This shows that Binary Search grows much slower than Linear Search.

---

## 1.2 Binary Search

### 🔹 Concept

Binary Search works only on **sorted arrays**.
It repeatedly divides the search space into half.

### 🔹 Time Complexity

* Best Case: **O(1)**
* Worst Case: **O(log n)**

### 🔹 Implementation Details

* Uses `low`, `high`, and `mid`
* Returns index if element is found
* Returns -1 if not found

---

#  2. Sorting Algorithms

## 2.1 Bubble Sort

### 🔹 Concept

Repeatedly swaps adjacent elements if they are in the wrong order.

### 🔹 Time Complexity

* Best Case: **O(n)** (with swap optimization)
* Worst Case: **O(n²)**

### 🔹 Optimization Used

A `swapped` flag is used to stop early if the array is already sorted.

### 🔹 Graph

Quadratic graph showing **O(n²)** growth.

---

## 2.2 Selection Sort

### 🔹 Concept

* Finds the minimum element in each pass
* Places it at the correct position

### 🔹 Time Complexity

* Best Case: **O(n²)**
* Worst Case: **O(n²)**

### 🔹 Key Characteristic

Always performs comparisons even if array is sorted.

---

## 2.3 Insertion Sort

### 🔹 Concept

* Builds the sorted array one element at a time.
* Inserts elements into their correct position.

### 🔹 Time Complexity

* Best Case: **O(n)**
* Worst Case: **O(n²)**

### 🔹 Advantage

Efficient for small or nearly sorted datasets.

---

## 2.4 Merge Sort

### 🔹 Concept

Divide and Conquer algorithm:

1. Divide array into halves
2. Recursively sort halves
3. Merge them back together

### 🔹 Time Complexity

* Best Case: **O(n log n)**
* Worst Case: **O(n log n)**

### 🔹 Graph

Shows `n log n` growth which is more efficient than quadratic sorting.

---

#  3. Factorial (Iterative vs Recursive)

## 3.1 Iterative Factorial

* Uses loop
* More memory efficient

### Time Complexity: **O(n)**

---

## 3.2 Recursive Factorial

* Calls itself until base case
* Uses function call stack

### Time Complexity: **O(n)**

### Space Complexity: **O(n)** (due to recursion stack)

---

## Growth Graph

Factorial growth is extremely fast (super exponential compared to polynomial functions).

---

#  4. Fibonacci (Iterative vs Recursive with Step Count)

## 4.1 Iterative Fibonacci

### 🔹 Time Complexity: **O(n)**

* Uses loop
* Efficient
* Counts steps for comparison

---

## 4.2 Recursive Fibonacci

### 🔹 Time Complexity: **O(2ⁿ)**

* Very inefficient
* Recomputes same values repeatedly
* Step count grows exponentially

---

## Complexity Comparison Graph

Shows:

* Iterative → Linear growth
* Recursive → Exponential growth

This clearly demonstrates why naive recursion is inefficient for Fibonacci.

---

# Complexity Summary Table

| Algorithm             | Best Case  | Worst Case | Type         |
| --------------------- | ---------- | ---------- | ------------ |
| Linear Search         | O(1)       | O(n)       | Searching    |
| Binary Search         | O(1)       | O(log n)   | Searching    |
| Bubble Sort           | O(n)       | O(n²)      | Sorting      |
| Selection Sort        | O(n²)      | O(n²)      | Sorting      |
| Insertion Sort        | O(n)       | O(n²)      | Sorting      |
| Merge Sort            | O(n log n) | O(n log n) | Sorting      |
| Factorial             | O(n)       | O(n)       | Mathematical |
| Fibonacci (Iterative) | O(n)       | O(n)       | Recurrence   |
| Fibonacci (Recursive) | O(2ⁿ)      | O(2ⁿ)      | Recurrence   |

---

# Learning Outcomes

After completing this notebook, you should understand:

* Difference between linear and logarithmic growth
* Why O(n²) algorithms are inefficient for large inputs
* Power of Divide and Conquer (Merge Sort)
* Difference between iteration and recursion
* Why naive recursive Fibonacci is inefficient
* How to visualize algorithm complexity using graphs

---

#  Requirements

To run this notebook:

```bash
pip install matplotlib numpy
```

---

