# Experiment: For Loop and Its Applications in Python

## Aim

To study the syntax and working of the `for` loop in Python and implement it in various applications such as number printing, summation, matrix operations, prime number generation, and pattern printing.

---

## Theory

A `for` loop in Python is used to iterate over a sequence (such as a list, tuple, string, or range). It executes a block of statements repeatedly for each element in the sequence.

### Syntax of `for` Loop

```python
for variable in sequence:
    statement(s)
```

- `variable` takes the value of each element in the sequence.
- `sequence` can be a list, tuple, string, or generated using the `range()` function.
- The loop continues until all elements in the sequence are processed.

### Applications Covered

1. Printing numbers using `range()`
2. Printing odd numbers with step size
3. Finding sum of first `n` natural numbers
4. Displaying a matrix using nested loops
5. Matrix multiplication using triple nested loops
6. Printing prime numbers within a range
7. Printing inverted right-angled triangle pattern
8. Printing pyramidal star pattern

Nested loops are used when working with two-dimensional structures like matrices or when creating patterns.

---

## Algorithm

### 1. Print Numbers from 1 to 5
1. Use `range(1, 6)`.
2. Iterate using a `for` loop.
3. Print each number.

---

### 2. Print Odd Numbers Between 1 and 10
1. Use `range(1, 11, 2)` where 2 is the step size.
2. Iterate using a `for` loop.
3. Print each value.

---

### 3. Find Sum of First `n` Natural Numbers
1. Input value of `n`.
2. Initialize `total = 0`.
3. Iterate from 1 to `n`.
4. Add each number to `total`.
5. Print the final sum.

---

### 4. Display a Matrix
1. Define a 3×3 matrix.
2. Use two nested loops:
   - Outer loop for rows.
   - Inner loop for columns.
3. Print each element.
4. Move to next line after each row.

---

### 5. Matrix Multiplication
1. Define matrices A and B.
2. Initialize result matrix with zeros.
3. Use three nested loops:
   - Outer loop for rows of A.
   - Middle loop for columns of B.
   - Inner loop for multiplication and summation.
4. Store result in the result matrix.
5. Print the result matrix.

---

### 6. Print Prime Numbers in a Range
1. Iterate numbers from 2 to 50.
2. For each number, check divisibility from 2 to number-1.
3. If divisible, break the loop.
4. If not divisible by any number, print it as prime.

---

### 7. Inverted Right-Angled Triangle Pattern
1. Use `range(12, 0, -1)` to decrease the count.
2. Print `"* "` multiplied by loop variable.
3. Repeat until 1 star remains.

---

### 8. Pyramidal Pattern
1. Set number of rows.
2. Iterate from 1 to number of rows.
3. Print spaces `(rows - i)` for alignment.
4. Print stars `"* "` multiplied by `i`.
5. Repeat until pyramid is formed.

---

## Conclusion

From this experiment, we learned the syntax and usage of the `for` loop in Python. We implemented it in various practical applications including number generation, summation, matrix operations, prime number detection, and pattern printing. 

The `for` loop, along with nested loops, is a powerful control structure that enables efficient iteration and handling of repetitive tasks in programming. It plays a fundamental role in solving computational and logical problems in Python.
