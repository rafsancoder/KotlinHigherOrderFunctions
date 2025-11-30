# Kotlin Higher-Order Functions Practice

This program demonstrates the use of Kotlin higher-order functions:
- `filter` to extract even numbers
- `map` to compute squares
- `reduce` to compute the sum of all numbers

## What the program does

1. Creates a list of numbers from 1 to 100.
2. Uses `filter { it % 2 == 0 }` to get even numbers.
3. Uses `map { it * it }` to get squares of each number.
4. Uses `reduce { acc, n -> acc + n }` to find the total sum.
5. Prints:
   - Evens
   - Squares
   - Sum

## Files Included

- `Main.kt` — Kotlin source code
- `output.txt` — Program output

## Note
Some parts of this code were written with AI assistance.
