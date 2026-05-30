# Dynamic Programming — Reading Guide

A complete DP curriculum. Read these files **in order**. Each one builds on the previous.

---

## Reading Order

### 1. [dp-recursion-to-optimization.md](dp-recursion-to-optimization.md) — Start Here

**What it teaches:** The mechanics. How to transform any DP solution through 4 stages.

- What DP is and when to use it
- The 4-stage framework: **Recursion → Memoization → Tabulation → Space Optimization**
- How to identify states (what variables change across recursive calls)
- Templates for each stage
- 3 full walkthroughs showing all 4 stages: 0/1 Knapsack, LCS, Coin Change
- Common mistakes (wrong sentinel, wrong fill order, wrong iteration direction)

**Read this first** to understand HOW to optimize a DP solution step by step.

---

### 2. [dp-patterns-and-types.md](dp-patterns-and-types.md) — The 12 Patterns

**What it teaches:** Pattern recognition. Every DP problem fits into one of 12 patterns.

- Decision tree for identifying the pattern from a problem statement
- Templates and worked examples for each of the 12 patterns:
  1. Linear DP (Climbing Stairs, House Robber, Decode Ways)
  2. 0/1 Knapsack (Subset Sum, Equal Partition, Target Sum)
  3. Unbounded Knapsack (Coin Change, Rod Cutting)
  4. LCS Family (Edit Distance, Distinct Subsequences)
  5. LIS (O(n²) and O(n log n))
  6. Interval DP (Matrix Chain, Burst Balloons)
  7. Grid DP (Unique Paths, Min Path Sum)
  8. Partition DP (Palindrome Partitioning II)
  9. String DP (Word Break, LPS)
  10. State Machine DP (Stock Buy/Sell)
  11. Bitmask DP (TSP)
  12. Digit DP
- Pattern recognition cheatsheet at the end

**Read this second** to learn the standard recipes. After this, you can solve most LeetCode DP problems.

---

### 3. [dp-mastery-thinking-framework.md](dp-mastery-thinking-framework.md) — The Mindset + Advanced

**What it teaches:** How to THINK when you see a brand-new problem, plus advanced techniques not covered in patterns.

- Universal thinking framework (6 magic questions for any new problem)
- Live recurrence derivation (actual thought process on new problems)
- Choose vs Pick — two recursion styles
- Subsequence vs Subarray vs Substring (critical recurrence difference)
- Combinations vs Permutations in counting DP (loop order matters)
- **DP on Trees** (Diameter, House Robber III, Max Path Sum)
- **DP on Graphs / DAG** (Longest Increasing Path in Matrix)
- **Probability & Expected Value DP** (Knight Probability)
- **DP + Prefix Sum** optimization
- **DP + Monotonic Deque** (Jump Game VI — sliding window in DP)
- Solution reconstruction (parent array, DP replay)
- Debugging DP (checklist for wrong answers)
- Final mastery checklist (30+ problems graded by difficulty)

**Read this third** to develop intuition for unfamiliar problems and learn advanced techniques.

---

## How to Use These Files

```mermaid
graph LR
    A["File 1\nMechanics"] --> B["File 2\nPatterns"] --> C["File 3\nMindset + Advanced"] --> D["Practice 30-50\nLeetCode problems"]
```

### Recommended Study Plan

| Phase | Action | Goal |
|---|---|---|
| **Week 1** | Read File 1 + solve Fibonacci, Climbing Stairs, House Robber from scratch using all 4 stages | Internalize the 4-stage transformation |
| **Week 2** | Read File 2 (Patterns 1-6) + solve 1-2 problems per pattern | Recognize linear, knapsack, LCS, LIS, interval, grid |
| **Week 3** | Read File 2 (Patterns 7-12) + solve 1-2 problems per pattern | Recognize partition, string, state machine, bitmask, digit |
| **Week 4** | Read File 3 + complete the "Final Mastery Checklist" problems | Develop the thinking framework, solve any new problem |

### For Each Problem You Practice

1. **Identify the pattern** (File 2 cheatsheet)
2. **Write recursion first** (File 1 — Stage 1)
3. **Add memoization** (File 1 — Stage 2)
4. **Convert to tabulation** (File 1 — Stage 3)
5. **Space-optimize if possible** (File 1 — Stage 4)
6. **Verify against brute force** for small inputs (File 3 — Debugging)

---

## Quick Reference (Once You Know These Files)

| Need | Go to |
|---|---|
| How do I convert recursion to tabulation? | File 1, Section 7 |
| What's the recurrence for 0/1 Knapsack? | File 2, Pattern 2 |
| How do I find the state for a new problem? | File 1, Section 4 + File 3, Section 1 |
| How do I solve a tree DP problem? | File 3, Section 6 |
| Why is my counting DP giving wrong answer? | File 3, Section 5 (combinations vs permutations) |
| Why does iteration direction matter? | File 1, Section 8 + File 1, Mistake 4 |
| How do I reconstruct the actual sequence? | File 3, Section 11 |
| My DP gives wrong answer — how to debug? | File 3, Section 12 |

---

*All code snippets use C++. Total reading time: ~3-4 hours. Mastery time: ~4 weeks with practice.*
