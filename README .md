# Day 3 · Phase 1 · Loops 🐍

## 📌 Overview

Day 3 of the AI/ML Python journey focusing on **loops** — the backbone of iteration in data science and machine learning workflows.

---

## 📚 Topics Covered

### 1. `for` Loop
- Iterating over lists, strings, and ranges
- `range(n)`, `range(start, stop)`, `range(start, stop, step)`
- Counting down with negative step
- `enumerate()` — getting index + value together

### 2. `while` Loop
- Repeating until a condition becomes `False`
- Use case: unknown number of iterations (e.g., ML training convergence)

### 3. `break` & `continue`
- `break` — exits the loop immediately
- `continue` — skips the current iteration and moves to the next

### 4. Nested Loops
- Loop inside a loop
- Applied to: multiplication tables, matrix operations, grid search

### 5. Useful Loop Patterns
| Pattern | Description |
|---|---|
| Accumulator | Running total with `+=` |
| Count | Counting items matching a condition |
| Max / Min | Finding extremes manually |
| Average | Sum ÷ count |

### 6. Full Practice Program
- **Multiplication table** — `for` loop with formatted output
- **Sum of digits** — looping over characters in a string
- **Number guessing game** — `while True` + `break`
- **FizzBuzz** — classic interview problem with nested conditions

---

## 🧠 Key Concepts

```python
# for loop with range
for i in range(1, 11):
    print(i)

# enumerate
for i, item in enumerate(my_list, start=1):
    print(f"{i}: {item}")

# while loop
while condition:
    # do something
    # update condition

# break & continue
for n in numbers:
    if n % 2 == 0:
        break       # stop loop
    if n < 0:
        continue    # skip this iteration
```

---

## 🔁 `for` vs `while` — Quick Reference

| Use `for` | Use `while` |
|---|---|
| Known number of repetitions | Repeat until something happens |
| Looping over a list/string/range | Waiting for valid user input |
| Processing every item | Looping until convergence |
| Fixed number of epochs | Loop until loss < threshold |

---

## 📁 File

| File | Description |
|---|---|
| `Day_3___Phase_1___Loops_.ipynb` | Jupyter notebook with all examples and practice |

---

## 🚀 How to Run

```bash
jupyter notebook Day_3___Phase_1___Loops_.ipynb
```

---

## 🗺️ Journey Progress

| Day | Topic |
|---|---|
| Day 1 | Python Basics |
| Day 2 | Conditionals |
| **Day 3** | **Loops ← You are here** |
| Day 4 | Functions *(upcoming)* |

---

*Part of the AI/ML learning journey — Phase 1: Python Foundations*
