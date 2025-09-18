# 🕰️ Time Complexity

Time Complexity is used to measure the efficiency of an algorithm in terms of speed, as the input size grows.

⚠️ Important:

Time complexity is **not** the same as the actual time taken to run.
The real time depends on things like:

- Your computer’s speed
- The programming language
- Compiler/Interpreter optimizations

Instead, time complexity gives us a **general idea of efficiency** as input size grows.

👉 We usually express time complexity using **Big O Notation**.

- Big O always considers the worst-case scenario.
- It tells us the upper bound of operations an algorithm may take.

## Common Time complexities

- **O(1) -> Constant Time**

  - Operations don’t depend on input size.
  - Example: Accessing an array element by index.
  - For 10 inputs → **1 operation**

- **O(log n) -> Logarithmic Time**

  - Number of steps grows much slower than input size (divides problem into halves each time).
  - Example: Binary search in a sorted array.
  - For 10 inputs → about **4 operations**

- **O(n) -> Linear Time**

  - Number of steps grows directly with input size.
  - Example: Looping through an array once.
  - For 10 inputs → about **10 operations**

- **O(n log n) -> Linearithmic Time**

  - Work grows a little faster than linear (n) but much better than quadratic (n²).
  - Typically happens when a problem is **divided into parts (log n)** and each part requires **processing all items (n)**.
  - Common in **efficient sorting algorithms** (like Merge Sort, Quick Sort, Heap Sort).
  - O(n log n) → 10 × log(10) ≈ **33 operations**
  - one loop with a divide-and-conquer step

    ```js
    let n = 16;
    for (let step = n; step > 1; step = Math.floor(step / 2)) {
      // log n times
      for (let i = 0; i < n; i++) {
        // n times
        // Some constant-time operation
        console.log(`Step ${step}, i = ${i}`);
      }
    }
    ```

- **O(n²) -> Quadratic Time**

  - Work grows with the square of input size (nested loops).
  - Example: Comparing every student with every other student, bubble sort, insertion sort.
  - For 10 inputs → **100 operations**

- **O(n³) -> Cubic Time**

  - Happens when you have three nested loops, each running up to n.
  - Total work = n × n × n = n³.
  - Grows much faster than quadratic time.
  - For 10 inputs - **1000 operation**

- **O(2ⁿ) -> Exponential Time**

  - Work doubles with every extra input.
  - Often comes from recursion where each call branches into 2 calls.
  - Very inefficient for large n — grows much faster than cubic time.

  ```js
  function fib(n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
  }
  ```

  - n = 5 → ~32 operations
  - n = 10 → ~1,024 operations
  - n = 20 → ~1,048,576 operations
  - n = 50 → practically impossible to compute in reasonable time

- **O(n!) → Factorial Time**

  - Growth is even worse than O(2ⁿ).
  - Appears when the algorithm needs to **generate all possible permutations** or arrangements.
  - Becomes impossible to compute for even medium-sized n.
  - For n = 3, we generate 3! = 6 permutations.
  - For n = 4, we generate 4! = 24 permutations.
  - For n = 10, we generate 10! = 3,628,800 permutations 😱.
  - For n = 20, we generate 20! = 2.43 \* 10¹⁸ (astronomical 🚀).

### 🚀 Ranking (from fastest → slowest)

- O(1) (best, fastest)
- O(log n)
- O(n)
- O(n log n)
- O(n²)
- O(n³)
- O(2ⁿ)
- O(n!) (worst, slowest)

### 👉 The key idea:

- **O(1), O(log n), O(n), O(n log n)** → usually efficient.
- **O(n²), O(n³)** → okay for small n, but not scalable.
- **O(2ⁿ), O(n!)** → explode very fast, only feasible for tiny inputs.

# 🧠 Space Complexity

Space Complexity is used to measure the efficiency of an algorithm in terms of memory usage, as the input size grows.

⚠️ Important:

Just like time complexity is not about actual seconds, space complexity is not about exact MBs/GBs.
It gives us a general idea of how much memory an algorithm needs compared to input size.

We also express it using **Big O Notation**.

## Common Space Complexities

- **O(1) -> Constant Space**

  - Needs the same fixed amount of memory, no matter input size.
  - Example: Swapping two numbers, simple arithmetic.

- **O(log n) -> Logarithmic Space**

  - Often happens with recursive algorithms (like binary search).
  - Memory grows with recursion depth.

- **O(n) -> Linear Space**

  - Memory grows directly with input size.
  - Example: Storing an array, DFS recursion stack.

- **O(n²) -> Quadratic Space**

  - Needs a 2D structure (like an adjacency matrix).
  - Example: Dynamic Programming table for edit distance.

### Ranking (least → most memory)

O(1) < O(log n) < O(n) < O(n²) < ...

### 👉 The key idea:

- Lower space = more memory-efficient.
- Trade-off: Sometimes we use **extra space** to make an algorithm **faster** (time vs space tradeoff).

## Quick Note: Constants Don’t Matter in Big O

Big O focuses on the **dominant term** and ignores constants because they don’t affect the growth rate for large inputs.

**Example:**

Input size = 100

f(n)= n² + n = 10,000 + 100

Here, 100 is negligible compared to the dominant term 10,000.

**Examples in Big O notation:**

```
f(n) = 2n = O(n)
f(n) = 5n² + 3n + 7 = O(n²)
```

**Quick Rule of Thumb**

- Multiply by a constant -> ignore it
- Add smaller terms -> ignore them
- Keep only the highest order term
