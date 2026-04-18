# Daily DSA Log

A running log of problems covered. Each new session should read this file to avoid repeats, then append a new entry.

## Index

| # | Date | Problem | Pattern / Algorithm |
|---|------|---------|---------------------|
| 1 | 2026-04-18 | Maximum Subarray Sum | Kadane's Algorithm (DP) |

---

## Day 1 — 2026-04-18

### Maximum Subarray Sum (Kadane's Algorithm)

**Problem.** Given an integer array `nums` (may contain negatives), find the contiguous subarray with the largest sum and return that sum.

Example: `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]` → answer is `6`, from subarray `[4, -1, 2, 1]`.

**Naive approach — O(n²) or O(n³).**
Try every `(i, j)` pair, sum the window, track the max. Works, but wasteful.

**Key insight — Kadane's Algorithm — O(n) time, O(1) space.**
Walk the array once. At each index `i`, ask one question:

> Is it better to *extend* the best subarray ending at `i-1`, or *start fresh* at `i`?

Formally, let `best_ending_here` be the max sum of any subarray that ends exactly at index `i`. Then:

```
best_ending_here = max(nums[i], best_ending_here + nums[i])
best_so_far      = max(best_so_far, best_ending_here)
```

If the running sum ever turns negative, it can only hurt future subarrays, so we drop it and restart from the current element.

**Reference implementation (Python).**
```python
def max_subarray(nums):
    best_ending_here = best_so_far = nums[0]
    for x in nums[1:]:
        best_ending_here = max(x, best_ending_here + x)
        best_so_far = max(best_so_far, best_ending_here)
    return best_so_far
```

**Why it matters.**
- Canonical introduction to dynamic programming: the subproblem is "best subarray *ending at* `i`", not "best subarray in `nums[0..i]`". Choosing the right subproblem is the whole trick.
- Generalizes: maximum product subarray (track min and max), circular maximum subarray, 2-D version (max submatrix sum) reduces to running Kadane across row ranges.

**Practice extensions.**
1. Return the actual subarray (indices), not just the sum.
2. Handle the all-negatives case — does your code still work? (Yes, because we initialize with `nums[0]` instead of `0`.)
3. Max Circular Subarray Sum (LeetCode 918): trick is `total - min_subarray`.
4. Maximum Product Subarray (LeetCode 152): track both min and max because a negative can flip.

**LeetCode:** [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)
