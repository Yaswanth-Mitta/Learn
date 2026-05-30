# Dynamic Programming — From Recursion to Space Optimization

> A step-by-step framework to solve ANY DP problem. Master the 4-stage transformation: Recursion → Memoization → Tabulation → Space Optimization.

---

## Table of Contents

1. [What is Dynamic Programming?](#1-what-is-dynamic-programming)
2. [When to Use DP](#2-when-to-use-dp)
3. [The 4-Stage Framework](#3-the-4-stage-framework)
4. [How to Identify States](#4-how-to-identify-states)
5. [Stage 1 — Pure Recursion](#5-stage-1--pure-recursion)
6. [Stage 2 — Memoization (Top-Down)](#6-stage-2--memoization-top-down)
7. [Stage 3 — Tabulation (Bottom-Up)](#7-stage-3--tabulation-bottom-up)
8. [Stage 4 — Space Optimization](#8-stage-4--space-optimization)
9. [Full Walkthrough: 0/1 Knapsack](#9-full-walkthrough-01-knapsack)
10. [Full Walkthrough: Longest Common Subsequence](#10-full-walkthrough-longest-common-subsequence)
11. [Full Walkthrough: Coin Change (Minimum Coins)](#11-full-walkthrough-coin-change-minimum-coins)
12. [Comparison Table](#12-comparison-table)
13. [Common Mistakes](#13-common-mistakes)

---

## 1. What is Dynamic Programming?

DP is an **optimization technique** for problems with two properties:

| Property | Meaning | Example |
|---|---|---|
| **Overlapping Subproblems** | Same subproblem is solved multiple times | `fib(3)` is called from both `fib(4)` and `fib(5)` |
| **Optimal Substructure** | Optimal solution can be built from optimal solutions of subproblems | Shortest path A→C = shortest A→B + shortest B→C |

**If a problem has both properties → DP applies.**

---

## 2. When to Use DP

Ask yourself these questions:

```
1. Can I break this into smaller subproblems?          → Yes? Continue.
2. Do subproblems repeat (overlap)?                    → Yes? DP applies.
3. Does the problem ask for:
   - Count of ways?
   - Minimum / Maximum?
   - Is it possible (true/false)?
   - Longest / Shortest?
   → Yes to any? Almost certainly DP.
```

**Keyword triggers in problem statements:**
- "How many ways..."
- "Minimum cost to..."
- "Maximum profit..."
- "Is it possible to..."
- "Longest / shortest subsequence / substring..."

---

## 3. The 4-Stage Framework

Every DP problem should be solved in this order. Never jump to tabulation directly — start with recursion, then optimize step by step.

```mermaid
graph LR
    A["1. Recursion\n(Brute Force)"] -->|"Add cache"| B["2. Memoization\n(Top-Down)"]
    B -->|"Flip direction"| C["3. Tabulation\n(Bottom-Up)"]
    C -->|"Reduce space"| D["4. Space Optimization"]
    
    A -.- ANote["Exponential O(2^n)\nEasy to write"]
    B -.- BNote["O(n) states\nStill uses recursion stack"]
    C -.- CNote["O(n) iterative\nNo stack overhead"]
    D -.- DNote["O(1) or O(n)\nMinimal memory"]
```

| Stage | Time | Space | Stack | When to Use |
|---|---|---|---|---|
| Recursion | Exponential | O(n) stack | Yes | Understand the problem |
| Memoization | O(states) | O(states) + stack | Yes | Quick optimization |
| Tabulation | O(states) | O(states) | No | Production / interviews |
| Space Opt. | O(states) | O(reduced) | No | When space matters |

---

## 4. How to Identify States

**A state is the minimum set of variables that uniquely describe where you are in the problem at any point.**

### Step-by-Step Process

```
Step 1: What CHANGES across recursive calls?
        → Those changing variables ARE your states.

Step 2: What is the BASE CASE?
        → When the changing variables reach their boundary.

Step 3: What CHOICES do I have at each step?
        → These form your recurrence relation.
```

### Examples of State Identification

| Problem | What changes? | States | Dimensions |
|---|---|---|---|
| Fibonacci | Current index `n` | `dp[n]` | 1D |
| 0/1 Knapsack | Index `i`, remaining capacity `w` | `dp[i][w]` | 2D |
| LCS | Index in string1 `i`, index in string2 `j` | `dp[i][j]` | 2D |
| Matrix Chain | Start `i`, end `j` | `dp[i][j]` | 2D |
| Edit Distance | Index in word1 `i`, index in word2 `j` | `dp[i][j]` | 2D |
| Coin Change | Index `i`, remaining amount `amount` | `dp[i][amount]` | 2D |
| House Robber | Current house index `i` | `dp[i]` | 1D |

**Rule:** Count the number of parameters that change in your recursive function. That's your DP table dimensions.

---

## 5. Stage 1 — Pure Recursion

### Purpose
- Understand the problem structure
- Find the recurrence relation
- Identify base cases
- **Do NOT skip this step**

### Template

```cpp
// f(state1, state2, ...) = answer for this state
int solve(int state1, int state2, ...) {
    // 1. BASE CASE — when do we stop?
    if (baseCondition) return baseValue;
    
    // 2. CHOICES — what decisions can we make?
    int choice1 = solve(newState1, newState2);
    int choice2 = solve(newState3, newState4);
    
    // 3. AGGREGATE — combine choices (min, max, sum, etc.)
    return aggregate(choice1, choice2);
}
```

### Example: Fibonacci

```cpp
// State: n (which Fibonacci number)
// Base: fib(0) = 0, fib(1) = 1
// Recurrence: fib(n) = fib(n-1) + fib(n-2)

int fib(int n) {
    if (n <= 1) return n;              // base case
    return fib(n - 1) + fib(n - 2);   // recurrence
}
// Time: O(2^n) — TERRIBLE
// Space: O(n) — recursion stack
```

**Why is this slow?** The same subproblem is solved exponentially many times:

```
                    fib(5)
                   /      \
              fib(4)       fib(3)      ← fib(3) computed TWICE
             /    \        /    \
         fib(3)  fib(2) fib(2) fib(1)  ← fib(2) computed THREE times
         /   \
     fib(2) fib(1)
```

---

## 6. Stage 2 — Memoization (Top-Down)

### Significance
- **Eliminates redundant computation** by caching results
- Same logic as recursion — just add a lookup table
- Easiest optimization — mechanical transformation
- Only computes states that are actually needed (lazy evaluation)

### Transformation Rules (Recursion → Memoization)

```
1. Create a cache (array/map) initialized to -1 or sentinel value
2. Before computing, CHECK the cache — return if found
3. After computing, STORE the result in cache
4. Everything else stays EXACTLY the same
```

### Template

```cpp
int dp[MAXN][MAXM]; // cache — dimensions = number of states
memset(dp, -1, sizeof(dp)); // -1 means "not computed yet"

int solve(int state1, int state2) {
    // 1. BASE CASE — same as recursion
    if (baseCondition) return baseValue;
    
    // 2. CHECK CACHE — if already solved, return cached answer
    if (dp[state1][state2] != -1) return dp[state1][state2];
    
    // 3. COMPUTE — same recurrence as recursion
    int choice1 = solve(newState1, newState2);
    int choice2 = solve(newState3, newState4);
    int result = aggregate(choice1, choice2);
    
    // 4. STORE IN CACHE — save before returning
    return dp[state1][state2] = result;
}
```

### Example: Fibonacci with Memoization

```cpp
int dp[1001];
memset(dp, -1, sizeof(dp));

int fib(int n) {
    if (n <= 1) return n;                  // base case (unchanged)
    if (dp[n] != -1) return dp[n];         // CHECK cache
    return dp[n] = fib(n-1) + fib(n-2);   // STORE result
}
// Time: O(n) — each state computed once
// Space: O(n) — cache + recursion stack
```

**What changed from recursion?** Only 2 lines added — check cache and store result. The recurrence is identical.

```
                    fib(5)
                   /      \
              fib(4)       fib(3) ← CACHED, instant return
             /    \
         fib(3)  fib(2) ← CACHED
         /   \
     fib(2) fib(1) ← CACHED
```

### When Memoization is Sufficient
- Tree-shaped recursion where not all states are visited (sparse)
- Problem constraints are small enough that stack depth isn't an issue
- You want a quick working solution in an interview

---

## 7. Stage 3 — Tabulation (Bottom-Up)

### Significance
- **Eliminates recursion stack** — pure iteration
- No stack overflow risk for large inputs
- Often faster in practice (no function call overhead)
- Required for space optimization (Stage 4)

### Transformation Rules (Memoization → Tabulation)

```
1. Create a DP table with same dimensions as memoization cache
2. Fill BASE CASES in the table first
3. Determine the FILL ORDER:
   - Look at your recurrence: which states does the current state depend on?
   - Fill the table so dependencies are always computed BEFORE they're needed
4. Replace recursive calls with table lookups
5. The answer is in dp[final_state]
```

### How to Find Fill Order

```
In memoization: solve(n) calls solve(n-1) and solve(n-2)
→ Current state depends on SMALLER values
→ Fill order: LEFT to RIGHT (small → large)

In memoization: solve(i, j) calls solve(i+1, j-1)
→ Current state depends on LARGER i and SMALLER j
→ Fill order: i from BOTTOM to TOP, j from LEFT to RIGHT
```

**Key insight:** The fill order is the REVERSE of how recursion would naturally call. Recursion goes top-down; tabulation fills bottom-up.

### Template

```cpp
int solve(int n) {
    // 1. CREATE TABLE — same dimensions as memo cache
    vector<int> dp(n + 1, 0);
    
    // 2. BASE CASES — fill known values
    dp[0] = baseValue0;
    dp[1] = baseValue1;
    
    // 3. FILL TABLE — iterate in correct order
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i-1] + dp[i-2]; // table lookup instead of recursion
    }
    
    // 4. RETURN ANSWER
    return dp[n];
}
```

### Example: Fibonacci with Tabulation

```cpp
int fib(int n) {
    if (n <= 1) return n;
    
    vector<int> dp(n + 1);
    dp[0] = 0;                         // base case
    dp[1] = 1;                         // base case
    
    for (int i = 2; i <= n; i++) {     // fill left → right
        dp[i] = dp[i-1] + dp[i-2];    // table lookup
    }
    
    return dp[n];                       // final answer
}
// Time: O(n)
// Space: O(n) — table only, NO recursion stack
```

### 2D Tabulation Template

```cpp
int solve(int n, int m) {
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    
    // Base cases
    for (int i = 0; i <= n; i++) dp[i][0] = baseCaseRow;
    for (int j = 0; j <= m; j++) dp[0][j] = baseCaseCol;
    
    // Fill table
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            // recurrence — using dp[i-1][...] and dp[...][j-1]
            dp[i][j] = /* combine dp[i-1][j], dp[i][j-1], dp[i-1][j-1] */;
        }
    }
    
    return dp[n][m];
}
```

---

## 8. Stage 4 — Space Optimization

### Significance
- Reduces space from O(n×m) to O(m) or even O(1)
- The key insight: **if the current row only depends on the previous row, you only need 2 rows**
- If the current cell only depends on the previous 2 values, you only need 2 variables

### How to Determine if Space Optimization is Possible

```
Look at your tabulation recurrence:

dp[i][j] depends on dp[i-1][j], dp[i-1][j-1], dp[i][j-1]
→ Current row depends ONLY on previous row
→ Can optimize to 2 rows: prev[] and curr[]

dp[i] depends on dp[i-1] and dp[i-2]
→ Current value depends on previous 2 values
→ Can optimize to 2 variables: prev1, prev2
```

### Pattern 1: 1D → O(1) using variables

```cpp
// Fibonacci: dp[i] depends on dp[i-1] and dp[i-2]
int fib(int n) {
    if (n <= 1) return n;
    
    int prev2 = 0;  // dp[i-2]
    int prev1 = 1;  // dp[i-1]
    
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;  // dp[i] = dp[i-1] + dp[i-2]
        prev2 = prev1;             // shift window
        prev1 = curr;
    }
    
    return prev1;
}
// Time: O(n)
// Space: O(1) ← from O(n)!
```

### Pattern 2: 2D → 1D using two arrays

```cpp
// When dp[i][j] depends on dp[i-1][...] (previous row only)
int solve(int n, int m) {
    vector<int> prev(m + 1, 0);  // previous row
    vector<int> curr(m + 1, 0);  // current row
    
    // Base case for first row
    for (int j = 0; j <= m; j++) prev[j] = baseCase;
    
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= m; j++) {
            curr[j] = /* combine prev[j], prev[j-1], curr[j-1] */;
        }
        prev = curr;  // current becomes previous for next iteration
    }
    
    return prev[m];
}
// Space: O(m) instead of O(n × m)
```

### Pattern 3: 2D → 1D using single array (when possible)

```cpp
// When dp[i][j] depends on dp[i-1][j] and dp[i-1][j-1]
// AND we iterate j from RIGHT to LEFT
// We can reuse a single array because dp[j] still holds the "previous row" value

int solve(int n, int m) {
    vector<int> dp(m + 1, 0);
    
    for (int i = 1; i <= n; i++) {
        for (int j = m; j >= 1; j--) {  // RIGHT to LEFT — crucial!
            dp[j] = /* combine dp[j], dp[j-1] */;
            // dp[j] on right side = dp[i-1][j] (not yet overwritten)
            // dp[j-1] = dp[i-1][j-1] (not yet overwritten since j goes right→left)
        }
    }
    
    return dp[m];
}
```

**Why right to left?** If we go left to right, `dp[j-1]` would already be overwritten with the current row's value. Right to left ensures we read the previous row's values before overwriting.

---

## 9. Full Walkthrough: 0/1 Knapsack

**Problem:** Given `n` items with weights and values, and a knapsack of capacity `W`. Maximize total value without exceeding capacity. Each item can be taken at most once.

### State Identification

```
What changes? → Current item index (i), remaining capacity (w)
States: dp[i][w] = max value using items i..n-1 with capacity w
Choices: Take item i or skip it
Base case: No items left (i == n) or no capacity (w == 0) → value = 0
```

### Stage 1: Recursion

```cpp
int knapsack(vector<int>& wt, vector<int>& val, int i, int w) {
    // Base: no items or no capacity
    if (i == 0 || w == 0) return 0;
    
    // Choice 1: Skip item i (always possible)
    int skip = knapsack(wt, val, i - 1, w);
    
    // Choice 2: Take item i (only if it fits)
    int take = 0;
    if (wt[i - 1] <= w) {
        take = val[i - 1] + knapsack(wt, val, i - 1, w - wt[i - 1]);
    }
    
    return max(skip, take);
}
// Time: O(2^n) — two choices per item
```

### Stage 2: Memoization

```cpp
int dp[101][1001]; // items × capacity
memset(dp, -1, sizeof(dp));

int knapsack(vector<int>& wt, vector<int>& val, int i, int w) {
    if (i == 0 || w == 0) return 0;
    
    if (dp[i][w] != -1) return dp[i][w];  // CHECK cache
    
    int skip = knapsack(wt, val, i - 1, w);
    int take = 0;
    if (wt[i - 1] <= w) {
        take = val[i - 1] + knapsack(wt, val, i - 1, w - wt[i - 1]);
    }
    
    return dp[i][w] = max(skip, take);    // STORE result
}
// Time: O(n × W), Space: O(n × W) + stack
```

### Stage 3: Tabulation

```cpp
int knapsack(vector<int>& wt, vector<int>& val, int n, int W) {
    // dp[i][w] = max value using first i items with capacity w
    vector<vector<int>> dp(n + 1, vector<int>(W + 1, 0));
    
    // Base case: dp[0][w] = 0 (no items) — already 0
    // Base case: dp[i][0] = 0 (no capacity) — already 0
    
    for (int i = 1; i <= n; i++) {
        for (int w = 1; w <= W; w++) {
            // Skip item i
            dp[i][w] = dp[i - 1][w];
            
            // Take item i (if it fits)
            if (wt[i - 1] <= w) {
                dp[i][w] = max(dp[i][w], val[i - 1] + dp[i - 1][w - wt[i - 1]]);
            }
        }
    }
    
    return dp[n][W];
}
// Time: O(n × W), Space: O(n × W)
```

**Fill order:** `dp[i][w]` depends on `dp[i-1][w]` and `dp[i-1][w - wt[i-1]]` — both from previous row. So fill i from 1→n, w from 1→W.

### Stage 4: Space Optimization

```cpp
int knapsack(vector<int>& wt, vector<int>& val, int n, int W) {
    // Only need previous row → single 1D array
    vector<int> dp(W + 1, 0);
    
    for (int i = 1; i <= n; i++) {
        // MUST iterate w from RIGHT to LEFT
        // If left→right: dp[w - wt[i-1]] would use current row's value (wrong!)
        for (int w = W; w >= wt[i - 1]; w--) {
            dp[w] = max(dp[w], val[i - 1] + dp[w - wt[i - 1]]);
        }
    }
    
    return dp[W];
}
// Time: O(n × W), Space: O(W) ← reduced from O(n × W)
```

**Why right to left?** `dp[w - wt[i-1]]` must still hold the previous row's value. Going right to left guarantees smaller indices are not yet overwritten.

---

## 10. Full Walkthrough: Longest Common Subsequence

**Problem:** Given two strings `s1` and `s2`, find the length of their longest common subsequence.

### State Identification

```
What changes? → Position in s1 (i), position in s2 (j)
States: dp[i][j] = LCS length of s1[0..i-1] and s2[0..j-1]
Choices: If s1[i-1] == s2[j-1] → match (take it); else → skip from s1 or s2
Base case: Either string empty → LCS = 0
```

### Stage 1: Recursion

```cpp
int lcs(string& s1, string& s2, int i, int j) {
    // Base: one string exhausted
    if (i == 0 || j == 0) return 0;
    
    // Characters match — include in LCS
    if (s1[i - 1] == s2[j - 1]) {
        return 1 + lcs(s1, s2, i - 1, j - 1);
    }
    
    // Don't match — try skipping from each string, take the better one
    return max(lcs(s1, s2, i - 1, j), lcs(s1, s2, i, j - 1));
}
// Call: lcs(s1, s2, s1.size(), s2.size())
// Time: O(2^(m+n))
```

### Stage 2: Memoization

```cpp
int dp[1001][1001];
memset(dp, -1, sizeof(dp));

int lcs(string& s1, string& s2, int i, int j) {
    if (i == 0 || j == 0) return 0;
    if (dp[i][j] != -1) return dp[i][j];       // CHECK
    
    if (s1[i - 1] == s2[j - 1]) {
        return dp[i][j] = 1 + lcs(s1, s2, i - 1, j - 1);
    }
    return dp[i][j] = max(lcs(s1, s2, i - 1, j), lcs(s1, s2, i, j - 1));
}
// Time: O(m × n), Space: O(m × n) + stack
```

### Stage 3: Tabulation

```cpp
int lcs(string& s1, string& s2) {
    int m = s1.size(), n = s2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    // Base: dp[0][j] = 0, dp[i][0] = 0 — already initialized
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1[i - 1] == s2[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1];     // match
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]); // skip
            }
        }
    }
    
    return dp[m][n];
}
// Time: O(m × n), Space: O(m × n)
```

### Stage 4: Space Optimization

```cpp
int lcs(string& s1, string& s2) {
    int m = s1.size(), n = s2.size();
    vector<int> prev(n + 1, 0), curr(n + 1, 0);
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1[i - 1] == s2[j - 1]) {
                curr[j] = 1 + prev[j - 1];          // dp[i-1][j-1]
            } else {
                curr[j] = max(prev[j], curr[j - 1]); // dp[i-1][j], dp[i][j-1]
            }
        }
        prev = curr;
        fill(curr.begin(), curr.end(), 0); // reset for next row
    }
    
    return prev[n];
}
// Time: O(m × n), Space: O(n) ← reduced from O(m × n)
```

**Why two arrays?** `dp[i][j]` depends on `dp[i-1][j-1]` (previous row, previous col), `dp[i-1][j]` (previous row, same col), and `dp[i][j-1]` (current row, previous col). We need both `prev` and `curr` because we access `prev[j-1]` which would be lost with a single array left-to-right pass.

---

## 11. Full Walkthrough: Coin Change (Minimum Coins)

**Problem:** Given coins of different denominations and a target amount, find the minimum number of coins needed.

### State Identification

```
What changes? → Remaining amount
States: dp[amount] = minimum coins to make this amount
Choices: Try each coin denomination
Base case: amount = 0 → 0 coins needed
```

This is a **1D DP** — only one state variable changes.

### Stage 1: Recursion

```cpp
int coinChange(vector<int>& coins, int amount) {
    // Base cases
    if (amount == 0) return 0;
    if (amount < 0) return INT_MAX;  // invalid
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int sub = coinChange(coins, amount - coin);
        if (sub != INT_MAX) {
            minCoins = min(minCoins, 1 + sub);
        }
    }
    
    return minCoins;
}
// Time: O(coins^amount) — exponential
```

### Stage 2: Memoization

```cpp
unordered_map<int, int> memo;

int coinChange(vector<int>& coins, int amount) {
    if (amount == 0) return 0;
    if (amount < 0) return INT_MAX;
    if (memo.count(amount)) return memo[amount];  // CHECK
    
    int minCoins = INT_MAX;
    for (int coin : coins) {
        int sub = coinChange(coins, amount - coin);
        if (sub != INT_MAX) {
            minCoins = min(minCoins, 1 + sub);
        }
    }
    
    return memo[amount] = minCoins;               // STORE
}
// Time: O(amount × coins), Space: O(amount)
```

### Stage 3: Tabulation

```cpp
int coinChange(vector<int>& coins, int amount) {
    // dp[a] = min coins to make amount a
    vector<int> dp(amount + 1, INT_MAX);
    dp[0] = 0;  // base case: 0 coins for amount 0
    
    for (int a = 1; a <= amount; a++) {
        for (int coin : coins) {
            if (coin <= a && dp[a - coin] != INT_MAX) {
                dp[a] = min(dp[a], 1 + dp[a - coin]);
            }
        }
    }
    
    return dp[amount] == INT_MAX ? -1 : dp[amount];
}
// Time: O(amount × coins), Space: O(amount)
```

### Stage 4: Space Optimization

**Not applicable here** — the 1D table is already the most compact representation. `dp[a]` depends on `dp[a - coin]` which could be any earlier index, so we can't reduce to O(1).

**This is important to know:** Not every problem can be space-optimized further.

---

## 12. Comparison Table

| | Recursion | Memoization | Tabulation | Space Opt. |
|---|---|---|---|---|
| **Direction** | Top → Base | Top → Base | Base → Top | Base → Top |
| **Approach** | Divide & conquer | Lazy caching | Pre-compute all | Keep only needed |
| **Time** | Exponential | O(states) | O(states) | O(states) |
| **Space** | O(depth) stack | O(states) + stack | O(states) | O(reduced) |
| **Stack overflow?** | Yes, for large n | Yes, for large n | No | No |
| **Implementation** | Easiest | Easy (add 2 lines) | Moderate | Hardest |
| **Computes** | All reachable states | Only needed states | All states | All states |
| **Best for** | Understanding | Quick solution | Interviews | Optimization |

---

## 13. Common Mistakes

### Mistake 1: Jumping to Tabulation Without Recursion

**Problem:** You miss edge cases and get wrong recurrences.

**Fix:** Always start with recursion. Verify it works on small inputs. Then optimize.

### Mistake 2: Wrong Memoization Sentinel

```cpp
// BAD — if answer can be 0, you'll return -1 check incorrectly
dp[n] = -1; // sentinel
// What if the actual answer IS 0? You'll recompute every time.

// FIX — use a separate visited array or use a value outside answer range
vector<int> dp(n, -1); // OK if answers are always >= 0
// OR
vector<int> dp(n, INT_MIN); // safer sentinel for min/max problems
```

### Mistake 3: Wrong Fill Order in Tabulation

```cpp
// If dp[i] depends on dp[i+1] but you fill i from 0→n
// You're reading values that haven't been computed yet!

// FIX: Look at dependencies. If dp[i] needs dp[i+1], fill RIGHT to LEFT.
for (int i = n; i >= 0; i--) { ... }
```

### Mistake 4: Wrong Iteration Direction in Space Optimization

```cpp
// 0/1 Knapsack — MUST go right to left (each item used once)
for (int w = W; w >= wt[i]; w--) { ... }

// Unbounded Knapsack — MUST go left to right (items reusable)
for (int w = wt[i]; w <= W; w++) { ... }

// Getting this wrong gives WRONG answers, not errors
```

### Mistake 5: Not Handling Edge Cases in Base

```cpp
// BAD — missing edge case
if (i == n) return 0; // what if we need to return INT_MAX?

// Think carefully: what does the base case MEAN?
// "No items left, but amount > 0" → impossible → return INT_MAX (or infinity)
// "Amount exactly 0" → success → return 0
```

### Mistake 6: Confusing Subsequence vs Substring

```
Subsequence: characters don't need to be contiguous (LCS)
Substring: characters MUST be contiguous (Longest Common Substring)

The recurrence is DIFFERENT:
- Subsequence: dp[i][j] = max(dp[i-1][j], dp[i][j-1]) when no match
- Substring: dp[i][j] = 0 when no match (reset — not max of neighbors)
```

---

*End of DP Recursion to Optimization Guide*
