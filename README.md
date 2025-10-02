
# Big-O Notation & Algorithm Analysis

### 1. What is Algorithm Analysis?

Algorithm analysis is the process of determining the efficiency of an algorithm in terms of:

* **Time Complexity** → How long an algorithm takes to run as a function of input size *n*.
* **Space Complexity** → How much memory an algorithm uses as a function of input size *n*.

It helps predict performance and compare algorithms without actually running them.

---

### 2. Why Use Big O Notation?

* Big O provides an **upper bound** on the growth of an algorithm’s running time (or space) relative to input size.
* Focuses on **asymptotic behavior** → how algorithms behave when *n* becomes very large.
* Ignores constants and less significant terms since they become negligible for large inputs.

---

### 3. Common Big O Notations

| Complexity | Name         | Example                           | Notes                                |
| ---------- | ------------ | --------------------------------- | ------------------------------------ |
| O(1)       | Constant     | Accessing an array element        | Time doesn’t depend on input size    |
| O(log n)   | Logarithmic  | Binary Search                     | Very efficient for large inputs      |
| O(n)       | Linear       | Traversing an array               | Time grows proportionally with input |
| O(n log n) | Linearithmic | Merge Sort, Quick Sort (avg)      | Efficient for sorting large data     |
| O(n²)      | Quadratic    | Bubble/Selection Sort             | Slow for large inputs                |
| O(n³)      | Cubic        | Triple nested loops               | Rarely practical                     |
| O(2ⁿ)      | Exponential  | Recursive Fibonacci               | Extremely slow for large n           |
| O(n!)      | Factorial    | Travelling Salesman (brute force) | Only feasible for very small n       |

---

### 4. Steps to Analyze an Algorithm

1. **Identify basic operations** (loops, comparisons, recursive calls).
2. **Count the number of times operations run** → express in terms of *n*.
3. **Express in Big O** → keep only dominant term, drop constants.

---

### 5. Examples

* **Example 1: Linear Search**

```cpp
for (int i = 0; i < n; i++) {
    if (arr[i] == key) return i;
}
```

→ O(n)

* **Example 2: Nested Loop**

```cpp
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        // constant operation
    }
}
```

→ O(n²)

* **Example 3: Binary Search**

```cpp
int low = 0, high = n-1;
while (low <= high) {
    int mid = (low + high)/2;
    if (arr[mid] == key) return mid;
    else if (arr[mid] < key) low = mid+1;
    else high = mid-1;
}
```

→ O(log n)

---

### 6. Rules for Big O Simplification

* Drop constants: **O(2n) → O(n)**
* Keep dominant term: **O(n² + n) → O(n²)**
* Multiply for nested loops: **O(n ⋅ m)**
* Add for sequential operations: **O(n) + O(m) → O(n + m)**

---

### 7. Space Complexity

* **Auxiliary space** = extra memory used (e.g., recursion stack, temporary arrays).
* Example: **Merge Sort uses O(n)** extra memory for temporary arrays.

---

### 8. Why Big O is Important

* Predicts performance for large inputs.
* Helps choose efficient algorithms.
* Allows algorithm comparison without actual implementation.

---

### 9. Conclusion

* Algorithm analysis using **Big O notation** is a core tool in computer science.
* It predicts how algorithms scale with increasing input size.
* Big O helps:

  * Design efficient algorithms.
  * Improve software performance.
  * Prepare for **competitive programming & technical interviews**.

Big O notation gives a **clear, language-independent** way to describe performance, making it easier to build optimized and reliable code.

