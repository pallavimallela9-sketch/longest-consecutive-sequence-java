# Longest Consecutive Sequence

## LeetCode Problem

**Problem Number:** 128 - Longest Consecutive Sequence

## Problem Description

Given an unsorted integer array, find the length of the longest sequence of consecutive integers.

## Example

### Input

```text
[100, 4, 200, 1, 3, 2]
```

### Output

```text
4
```

The longest consecutive sequence is:

```text
[1, 2, 3, 4]
```

## Approach

1. Store all numbers in a HashSet.
2. Check whether the previous number exists.
3. If `num - 1` does not exist, the current number is the beginning of a sequence.
4. Continue checking `num + 1`, `num + 2`, and so on.
5. Keep track of the longest sequence.

## Concepts Used

* HashSet
* Arrays
* Consecutive Sequence
* Searching
* Iteration

## Time Complexity

`O(n)`

## Space Complexity

`O(n)`

## Language

Java

## File Name

`LongestConsecutiveSequence.java`

## Author

**M. Pallavi**
