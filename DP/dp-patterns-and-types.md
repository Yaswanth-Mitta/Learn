# Dynamic Programming — Patterns & Problem Types

> Recognize the pattern → Identify the state → Write the recurrence → Build the table. Every DP problem falls into one of these patterns.

---

## Table of Contents

1. [How to Identify the Pattern](#1-how-to-identify-the-pattern)
2. [Pattern 1 — Linear DP (1D)](#2-pattern-1--linear-dp-1d)
3. [Pattern 2 — 0/1 Knapsack Family](#3-pattern-2--01-knapsack-family)
4. [Pattern 3 — Unbounded Knapsack](#4-pattern-3--unbounded-knapsack)
5. [Pattern 4 — Longest Common Subsequence (LCS) Family](#5-pattern-4--longest-common-subsequence-lcs-family)
6. [Pattern 5 — Longest Increasing Subsequence (LIS)](#6-pattern-5--longest-increasing-subsequence-lis)
7. [Pattern 6 — Gap / Interval DP](#7-pattern-6--gap--interval-dp)
8. [Pattern 7 — DP on Grids](#8-pattern-7--dp-on-grids)
9. [Pattern 8 — Partition DP](#9-pattern-8--partition-dp)
10. [Pattern 9 — DP on Strings](#10-pattern-9--dp-on-strings)
11. [Pattern 10 — State Machine DP](#11-pattern-10--state-machine-dp)
12. [Pattern 11 — Bitmask DP](#12-pattern-11--bitmask-dp)
13. [Pattern 12 — Digit DP](#13-pattern-12--digit-dp)
14. [Pattern Recognition Cheatsheet](#14-pattern-recognition-cheatsheet)

---

## 1. How to Identify the Pattern

```mermaid
graph TD
    START["Read Problem"] --> Q1{"Two sequences?"}
    Q1 -->|Yes| LCS["LCS Family (Pattern 4)"]
    Q1 -->|No| Q2{"Items with weight/value\n& capacity?"}
    Q2 -->|Yes| Q2a{"Each item once?"}
    Q2a -->|Yes| KNAP["0/1 Knapsack (Pattern 2)"]
    Q2a -->|No| UKNAP["Unbounded Knapsack (Pattern 3)"]
    Q2 -->|No| Q3{"Grid with paths?"}
    Q3 -->|Yes| GRID["Grid DP (Pattern 7)"]
    Q3 -->|No| Q4{"Partition array/string\ninto groups?"}
    Q4 -->|Yes| PART["Partition DP (Pattern 8)"]
    Q4 -->|No| Q5{"Single sequence,\nordering matters?"}
    Q5 -->|Yes| Q5a{"Subsequence?"}
    Q5a -->|Yes| LIS["LIS (Pattern 5)"]
    Q5a -->|No| LIN["Linear DP (Pattern 1)"]
    Q5 -->|No| Q6{"Merge intervals or\nbreak a range?"}
    Q6 -->|Yes| GAP["Interval DP (Pattern 6)"]
    Q6 -->|No| Q7{"Buy/sell states\nor modes?"}
    Q7 -->|Yes| SM["State Machine (Pattern 10)"]
    Q7 -->|No| Q8{"Small n ≤ 20,\nassign items?"}
    Q8 -->|Yes| BIT["Bitmask DP (Pattern 11)"]
    Q8 -->|No| OTHER["String DP / Digit DP"]
```

---

## 2. Pattern 1 — Linear DP (1D)

### When to Use
- Single sequence / single variable
- Each step depends on the previous 1–3 steps
- Problems: climbing stairs, house robber, decode ways, jump game

### State
`dp[i]` = answer for the first `i` elements (or ending at index `i`)

### Template

```cpp
int solve(int n) {
    vector<int> dp(n + 1, 0);
    dp[0] = base0;
    dp[1] = base1;
    
    for (int i = 2; i <= n; i++) {
        dp[i] = f(dp[i-1], dp[i-2]); // depends on previous states
    }
    return dp[n];
}
```

### Problem: Climbing Stairs (LC 70)

**You can climb 1 or 2 steps. How many ways to reach step `n`?**

```
State: dp[i] = number of ways to reach step i
Recurrence: dp[i] = dp[i-1] + dp[i-2]
  (arrive from i-1 by taking 1 step, or from i-2 by taking 2 steps)
Base: dp[0] = 1 (one way to stand at ground), dp[1] = 1
```

```cpp
int climbStairs(int n) {
    if (n <= 1) return 1;
    int prev2 = 1, prev1 = 1; // space optimized directly
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
// Time: O(n), Space: O(1)
```

### Problem: House Robber (LC 198)

**Rob houses in a line. Can't rob adjacent houses. Maximize money.**

```
State: dp[i] = max money robbing from house 0 to i
Recurrence: dp[i] = max(dp[i-1], dp[i-2] + nums[i])
  (skip house i → dp[i-1], or rob house i → dp[i-2] + nums[i])
Base: dp[0] = nums[0], dp[1] = max(nums[0], nums[1])
```

```cpp
int rob(vector<int>& nums) {
    int n = nums.size();
    if (n == 1) return nums[0];
    
    int prev2 = nums[0];
    int prev1 = max(nums[0], nums[1]);
    
    for (int i = 2; i < n; i++) {
        int curr = max(prev1, prev2 + nums[i]);
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

### Problem: Decode Ways (LC 91)

**Given a digit string, count ways to decode it (A=1, B=2, ..., Z=26).**

```
State: dp[i] = number of ways to decode s[0..i-1]
Recurrence:
  if s[i-1] is '1'-'9': dp[i] += dp[i-1]        (single digit)
  if s[i-2..i-1] is 10-26: dp[i] += dp[i-2]     (two digits)
Base: dp[0] = 1 (empty string = 1 way), dp[1] = (s[0] != '0')
```

```cpp
int numDecodings(string s) {
    int n = s.size();
    if (s[0] == '0') return 0;
    
    int prev2 = 1, prev1 = 1; // dp[0], dp[1]
    
    for (int i = 2; i <= n; i++) {
        int curr = 0;
        int oneDigit = s[i-1] - '0';
        int twoDigit = (s[i-2] - '0') * 10 + oneDigit;
        
        if (oneDigit >= 1) curr += prev1;
        if (twoDigit >= 10 && twoDigit <= 26) curr += prev2;
        
        prev2 = prev1;
        prev1 = curr;
    }
    return prev1;
}
```

---

## 3. Pattern 2 — 0/1 Knapsack Family

### When to Use
- Collection of items, each used **at most once**
- Choose subset that satisfies a constraint (capacity, sum, count)
- Problems: 0/1 knapsack, subset sum, equal partition, target sum, last stone weight

### State
`dp[i][w]` = optimal value using items `0..i-1` with capacity/target `w`

### Key Signature
- Iterate items in outer loop
- Iterate capacity/target in inner loop (**RIGHT to LEFT** for space optimization)

### Problem: Subset Sum (is there a subset that sums to target?)

```
State: dp[i][s] = can we form sum s using items 0..i-1?
Recurrence: dp[i][s] = dp[i-1][s] || dp[i-1][s - nums[i-1]]
  (skip item i, or take item i if s >= nums[i-1])
Base: dp[i][0] = true (empty subset sums to 0)
```

```cpp
bool subsetSum(vector<int>& nums, int target) {
    vector<bool> dp(target + 1, false);
    dp[0] = true; // sum 0 always achievable
    
    for (int num : nums) {
        // RIGHT to LEFT — each item used at most once
        for (int s = target; s >= num; s--) {
            dp[s] = dp[s] || dp[s - num];
        }
    }
    return dp[target];
}
// Time: O(n × target), Space: O(target)
```

### Problem: Equal Partition (LC 416)

**Can we partition array into two subsets with equal sum?**

```
Insight: If total sum is odd → impossible
         If total sum is even → find subset with sum = total/2 → subset sum problem!
```

```cpp
bool canPartition(vector<int>& nums) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if (total % 2 != 0) return false;
    
    int target = total / 2;
    vector<bool> dp(target + 1, false);
    dp[0] = true;
    
    for (int num : nums) {
        for (int s = target; s >= num; s--) {
            dp[s] = dp[s] || dp[s - num];
        }
    }
    return dp[target];
}
```

### Problem: Target Sum (LC 494)

**Assign `+` or `-` to each number to reach target. Count ways.**

```
Insight: Let P = numbers with +, N = numbers with -
         P + N = total, P - N = target
         → P = (total + target) / 2
         → Count subsets with sum = (total + target) / 2
```

```cpp
int findTargetSumWays(vector<int>& nums, int target) {
    int total = accumulate(nums.begin(), nums.end(), 0);
    if ((total + target) % 2 != 0 || total + target < 0) return 0;
    
    int sum = (total + target) / 2;
    vector<int> dp(sum + 1, 0);
    dp[0] = 1; // one way to make sum 0
    
    for (int num : nums) {
        for (int s = sum; s >= num; s--) { // right to left
            dp[s] += dp[s - num];
        }
    }
    return dp[sum];
}
```

---

## 4. Pattern 3 — Unbounded Knapsack

### When to Use
- Same as 0/1 knapsack but each item can be used **unlimited times**
- Problems: coin change, rod cutting, unbounded knapsack, ribbon cut

### Key Difference from 0/1 Knapsack
- Inner loop goes **LEFT to RIGHT** (allows reusing items)
- In 0/1 knapsack, right-to-left prevents reuse; here we WANT reuse

### Template

```cpp
// 0/1 Knapsack:     for (int w = W; w >= wt[i]; w--)  // right to left
// Unbounded Knapsack: for (int w = wt[i]; w <= W; w++)   // left to right
```

### Problem: Coin Change — Count Ways (LC 518)

**How many ways to make `amount` using given coins (unlimited supply)?**

```
State: dp[a] = number of ways to make amount a
Recurrence: dp[a] += dp[a - coin] for each coin
Base: dp[0] = 1 (one way to make amount 0 — use no coins)
```

```cpp
int change(int amount, vector<int>& coins) {
    vector<int> dp(amount + 1, 0);
    dp[0] = 1;
    
    // IMPORTANT: coins in OUTER loop → counts combinations (not permutations)
    for (int coin : coins) {
        for (int a = coin; a <= amount; a++) { // LEFT to RIGHT
            dp[a] += dp[a - coin];
        }
    }
    return dp[amount];
}
```

**Why coins in outer loop?** If `amount` is outer, you get permutations (order matters). Coins in outer ensures each combination counted once.

```
Coins in outer loop: {1,2} → amount 3 → [1,1,1], [1,2] → 2 ways (combinations)
Amount in outer loop: {1,2} → amount 3 → [1,1,1], [1,2], [2,1] → 3 ways (permutations)
```

### Problem: Rod Cutting

**Cut rod of length `n` to maximize profit. Piece of length `i` has price `price[i]`.**

```cpp
int rodCutting(vector<int>& price, int n) {
    vector<int> dp(n + 1, 0);
    
    for (int len = 1; len <= n; len++) {        // each possible piece length
        for (int rod = len; rod <= n; rod++) {  // left to right (reuse pieces)
            dp[rod] = max(dp[rod], price[len - 1] + dp[rod - len]);
        }
    }
    return dp[n];
}
```

---

## 5. Pattern 4 — Longest Common Subsequence (LCS) Family

### When to Use
- **Two sequences** given
- Find longest common part, edit distance, or interleaving
- Problems: LCS, edit distance, shortest common supersequence, distinct subsequences, interleaving string

### State
`dp[i][j]` = answer for `s1[0..i-1]` and `s2[0..j-1]`

### Template

```cpp
int solve(string& s1, string& s2) {
    int m = s1.size(), n = s2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1[i-1] == s2[j-1]) {
                dp[i][j] = 1 + dp[i-1][j-1];          // match
            } else {
                dp[i][j] = max(dp[i-1][j], dp[i][j-1]); // skip from either
            }
        }
    }
    return dp[m][n];
}
```

### Problem: Edit Distance (LC 72)

**Minimum operations (insert, delete, replace) to convert `word1` to `word2`.**

```
State: dp[i][j] = min edits to convert word1[0..i-1] to word2[0..j-1]
Recurrence:
  if word1[i-1] == word2[j-1]: dp[i][j] = dp[i-1][j-1]         (no edit)
  else: dp[i][j] = 1 + min(dp[i-1][j],       // delete from word1
                            dp[i][j-1],       // insert into word1
                            dp[i-1][j-1])     // replace
Base: dp[i][0] = i (delete all), dp[0][j] = j (insert all)
```

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    
    for (int i = 0; i <= m; i++) dp[i][0] = i; // delete all
    for (int j = 0; j <= n; j++) dp[0][j] = j; // insert all
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i-1] == word2[j-1]) {
                dp[i][j] = dp[i-1][j-1];
            } else {
                dp[i][j] = 1 + min({dp[i-1][j], dp[i][j-1], dp[i-1][j-1]});
            }
        }
    }
    return dp[m][n];
}
```

### Problem: Distinct Subsequences (LC 115)

**Count occurrences of `t` as a subsequence in `s`.**

```
State: dp[i][j] = ways to form t[0..j-1] from s[0..i-1]
Recurrence:
  if s[i-1] == t[j-1]: dp[i][j] = dp[i-1][j-1] + dp[i-1][j]
    (use this match + skip this match)
  else: dp[i][j] = dp[i-1][j] (skip character in s)
Base: dp[i][0] = 1 (empty t is subsequence of anything)
```

```cpp
int numDistinct(string s, string t) {
    int m = s.size(), n = t.size();
    vector<vector<unsigned long long>> dp(m + 1, vector<unsigned long long>(n + 1, 0));
    
    for (int i = 0; i <= m; i++) dp[i][0] = 1;
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            dp[i][j] = dp[i-1][j]; // always can skip s[i-1]
            if (s[i-1] == t[j-1]) {
                dp[i][j] += dp[i-1][j-1]; // additionally, match
            }
        }
    }
    return dp[m][n];
}
```

---

## 6. Pattern 5 — Longest Increasing Subsequence (LIS)

### When to Use
- Find longest subsequence with a monotonic property (increasing, decreasing, etc.)
- Problems: LIS, longest bitonic, maximum envelopes, longest chain

### State
`dp[i]` = length of LIS ending at index `i`

### Classic O(n²) Solution

```
State: dp[i] = LIS length ending at i
Recurrence: dp[i] = max(dp[j] + 1) for all j < i where nums[j] < nums[i]
Base: dp[i] = 1 (element itself is a subsequence of length 1)
```

```cpp
int lengthOfLIS(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1);
    int ans = 1;
    
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = max(dp[i], dp[j] + 1);
            }
        }
        ans = max(ans, dp[i]);
    }
    return ans;
}
// Time: O(n²)
```

### Optimized O(n log n) with Binary Search

```
Maintain a "tails" array where tails[i] = smallest tail element for
all increasing subsequences of length i+1.

For each num: binary search for the position to insert.
```

```cpp
int lengthOfLIS(vector<int>& nums) {
    vector<int> tails; // tails[i] = smallest end of IS of length i+1
    
    for (int num : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), num);
        if (it == tails.end()) {
            tails.push_back(num); // extends longest IS
        } else {
            *it = num; // replace with smaller tail (greedy)
        }
    }
    return tails.size();
}
// Time: O(n log n), Space: O(n)
```

---

## 7. Pattern 6 — Gap / Interval DP

### When to Use
- Problem involves a range/interval `[i, j]`
- Optimal solution for `[i, j]` depends on splitting into `[i, k]` and `[k+1, j]`
- Problems: matrix chain multiplication, burst balloons, palindrome partitioning, merge stones

### State
`dp[i][j]` = optimal answer for the subarray/range from index `i` to `j`

### Key Insight
Iterate by **gap length** (subproblem size), not by index. Small gaps first → build up to full range.

### Template

```cpp
int solve(vector<int>& arr) {
    int n = arr.size();
    vector<vector<int>> dp(n, vector<int>(n, 0));
    
    // Base: dp[i][i] = single element = base value
    for (int i = 0; i < n; i++) dp[i][i] = baseValue;
    
    // Fill by increasing gap length
    for (int gap = 2; gap <= n; gap++) {           // gap = j - i + 1
        for (int i = 0; i <= n - gap; i++) {
            int j = i + gap - 1;
            dp[i][j] = INT_MAX; // or INT_MIN for max problems
            
            // Try every split point
            for (int k = i; k < j; k++) {
                dp[i][j] = min(dp[i][j], dp[i][k] + dp[k+1][j] + cost(i, j, k));
            }
        }
    }
    return dp[0][n-1];
}
```

### Problem: Matrix Chain Multiplication

**Minimum scalar multiplications to compute chain of matrices.**

```
Matrices: A1(p0×p1), A2(p1×p2), ..., An(p_{n-1}×p_n)
State: dp[i][j] = min cost to multiply matrices i through j
Recurrence: dp[i][j] = min over k of (dp[i][k] + dp[k+1][j] + p[i-1]*p[k]*p[j])
Base: dp[i][i] = 0 (single matrix, no multiplication)
```

```cpp
int matrixChain(vector<int>& dims) {
    int n = dims.size() - 1; // number of matrices
    vector<vector<int>> dp(n + 1, vector<int>(n + 1, 0));
    
    for (int gap = 2; gap <= n; gap++) {
        for (int i = 1; i <= n - gap + 1; i++) {
            int j = i + gap - 1;
            dp[i][j] = INT_MAX;
            
            for (int k = i; k < j; k++) {
                int cost = dp[i][k] + dp[k+1][j] + dims[i-1] * dims[k] * dims[j];
                dp[i][j] = min(dp[i][j], cost);
            }
        }
    }
    return dp[1][n];
}
// Time: O(n³), Space: O(n²)
```

### Problem: Burst Balloons (LC 312)

```
State: dp[i][j] = max coins from bursting all balloons between i and j
Key: Think of k as the LAST balloon burst in range [i, j]
Recurrence: dp[i][j] = max over k of (dp[i][k-1] + dp[k+1][j] + nums[i-1]*nums[k]*nums[j+1])
```

```cpp
int maxCoins(vector<int>& nums) {
    int n = nums.size();
    // Add boundary balloons with value 1
    vector<int> a(n + 2, 1);
    for (int i = 0; i < n; i++) a[i + 1] = nums[i];
    n += 2;
    
    vector<vector<int>> dp(n, vector<int>(n, 0));
    
    for (int gap = 2; gap < n; gap++) {
        for (int i = 0; i < n - gap; i++) {
            int j = i + gap;
            for (int k = i + 1; k < j; k++) { // k is LAST to burst
                dp[i][j] = max(dp[i][j], dp[i][k] + dp[k][j] + a[i]*a[k]*a[j]);
            }
        }
    }
    return dp[0][n - 1];
}
```

---

## 8. Pattern 7 — DP on Grids

### When to Use
- 2D grid, move right/down (or all 4 directions)
- Count paths, find min/max cost path, or check reachability
- Problems: unique paths, min path sum, dungeon game, cherry pickup

### State
`dp[i][j]` = answer for reaching cell `(i, j)`

### Problem: Unique Paths (LC 62)

**Count paths from top-left to bottom-right, moving only right or down.**

```
State: dp[i][j] = number of paths to reach (i, j)
Recurrence: dp[i][j] = dp[i-1][j] + dp[i][j-1]
  (come from above + come from left)
Base: dp[0][j] = 1, dp[i][0] = 1 (only one way along edges)
```

```cpp
int uniquePaths(int m, int n) {
    vector<int> dp(n, 1); // first row all 1s
    
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[j] += dp[j - 1]; // dp[j] already has "from above" value
        }
    }
    return dp[n - 1];
}
// Time: O(m × n), Space: O(n) — space optimized
```

### Problem: Minimum Path Sum (LC 64)

**Find path from top-left to bottom-right with minimum sum.**

```cpp
int minPathSum(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    vector<int> dp(n);
    
    dp[0] = grid[0][0];
    for (int j = 1; j < n; j++) dp[j] = dp[j-1] + grid[0][j]; // first row
    
    for (int i = 1; i < m; i++) {
        dp[0] += grid[i][0]; // first column
        for (int j = 1; j < n; j++) {
            dp[j] = min(dp[j], dp[j-1]) + grid[i][j]; // min(above, left)
        }
    }
    return dp[n-1];
}
```

---

## 9. Pattern 8 — Partition DP

### When to Use
- Divide an array/string into **k groups** (or optimal number of groups)
- Minimize/maximize cost of partition
- Problems: palindrome partitioning II, split array largest sum, partition equal subset

### State
`dp[i]` = optimal answer for partitioning elements `0..i` (sometimes `dp[i][k]` if k partitions required)

### Problem: Palindrome Partitioning II (LC 132)

**Minimum cuts to partition string into palindromes.**

```
State: dp[i] = min cuts for s[0..i]
Recurrence: For each j ≤ i, if s[j..i] is palindrome:
            dp[i] = min(dp[i], dp[j-1] + 1)
Base: dp[-1] = -1 (no cuts before string starts)
```

```cpp
int minCut(string s) {
    int n = s.size();
    // Precompute palindrome table
    vector<vector<bool>> isPalin(n, vector<bool>(n, false));
    for (int i = n - 1; i >= 0; i--) {
        for (int j = i; j < n; j++) {
            if (s[i] == s[j] && (j - i <= 2 || isPalin[i+1][j-1])) {
                isPalin[i][j] = true;
            }
        }
    }
    
    vector<int> dp(n, INT_MAX);
    for (int i = 0; i < n; i++) {
        if (isPalin[0][i]) {
            dp[i] = 0; // whole prefix is palindrome
        } else {
            for (int j = 1; j <= i; j++) {
                if (isPalin[j][i]) {
                    dp[i] = min(dp[i], dp[j-1] + 1);
                }
            }
        }
    }
    return dp[n-1];
}
```

---

## 10. Pattern 9 — DP on Strings

### When to Use
- Operations on a single string (not two strings — that's LCS family)
- Palindromes, parentheses, decoding, partitioning
- Problems: longest palindromic subsequence, longest palindromic substring, word break

### Problem: Longest Palindromic Subsequence (LC 516)

**Key insight:** LPS of string `s` = LCS of `s` and `reverse(s)`.

```cpp
int longestPalinSubseq(string s) {
    int n = s.size();
    string t(s.rbegin(), s.rend()); // reverse
    
    // Standard LCS
    vector<int> prev(n + 1, 0), curr(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            if (s[i-1] == t[j-1]) {
                curr[j] = 1 + prev[j-1];
            } else {
                curr[j] = max(prev[j], curr[j-1]);
            }
        }
        prev = curr;
        fill(curr.begin(), curr.end(), 0);
    }
    return prev[n];
}
```

### Problem: Word Break (LC 139)

**Can string be segmented into dictionary words?**

```
State: dp[i] = can s[0..i-1] be segmented?
Recurrence: dp[i] = true if dp[j] && s[j..i-1] is in dict, for any j < i
Base: dp[0] = true (empty string)
```

```cpp
bool wordBreak(string s, vector<string>& wordDict) {
    unordered_set<string> dict(wordDict.begin(), wordDict.end());
    int n = s.size();
    vector<bool> dp(n + 1, false);
    dp[0] = true;
    
    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            if (dp[j] && dict.count(s.substr(j, i - j))) {
                dp[i] = true;
                break; // found one valid split
            }
        }
    }
    return dp[n];
}
```

---

## 11. Pattern 10 — State Machine DP

### When to Use
- Problem has multiple **modes/states** you switch between
- At each step, you transition between states with rules
- Problems: buy/sell stock (with cooldown, with fee, k transactions), paint house

### State
`dp[i][state]` = optimal answer at step `i` in a particular state

### Problem: Buy & Sell Stock with Cooldown (LC 309)

**States: HOLD (have stock), SOLD (just sold), REST (can buy)**

```mermaid
graph LR
    REST["REST\n(can buy)"] -->|buy| HOLD["HOLD\n(have stock)"]
    HOLD -->|sell| SOLD["SOLD\n(just sold)"]
    SOLD -->|cooldown| REST
    HOLD -->|hold| HOLD
    REST -->|wait| REST
```

```
dp[i][hold] = max profit at day i while holding stock
dp[i][sold] = max profit at day i having just sold
dp[i][rest] = max profit at day i doing nothing (can buy)

Transitions:
  hold[i] = max(hold[i-1], rest[i-1] - prices[i])  // keep or buy
  sold[i] = hold[i-1] + prices[i]                   // sell
  rest[i] = max(rest[i-1], sold[i-1])                // wait or after cooldown
```

```cpp
int maxProfit(vector<int>& prices) {
    int n = prices.size();
    if (n <= 1) return 0;
    
    int hold = -prices[0]; // bought on day 0
    int sold = 0;
    int rest = 0;
    
    for (int i = 1; i < n; i++) {
        int newHold = max(hold, rest - prices[i]);
        int newSold = hold + prices[i];
        int newRest = max(rest, sold);
        hold = newHold;
        sold = newSold;
        rest = newRest;
    }
    return max(sold, rest);
}
// Time: O(n), Space: O(1)
```

### Problem: Buy & Sell Stock with K Transactions (LC 188)

```
State: dp[t][i] = max profit using at most t transactions by day i
Recurrence:
  dp[t][i] = max(dp[t][i-1], max over j<i of (prices[i] - prices[j] + dp[t-1][j]))
Optimization: Track maxDiff = max(dp[t-1][j] - prices[j])
```

```cpp
int maxProfit(int k, vector<int>& prices) {
    int n = prices.size();
    if (n <= 1 || k == 0) return 0;
    
    // If k >= n/2, unlimited transactions
    if (k >= n / 2) {
        int profit = 0;
        for (int i = 1; i < n; i++)
            profit += max(0, prices[i] - prices[i-1]);
        return profit;
    }
    
    vector<vector<int>> dp(k + 1, vector<int>(n, 0));
    
    for (int t = 1; t <= k; t++) {
        int maxDiff = -prices[0]; // dp[t-1][0] - prices[0]
        for (int i = 1; i < n; i++) {
            dp[t][i] = max(dp[t][i-1], prices[i] + maxDiff);
            maxDiff = max(maxDiff, dp[t-1][i] - prices[i]);
        }
    }
    return dp[k][n-1];
}
```

---

## 12. Pattern 11 — Bitmask DP

### When to Use
- Small `n` (≤ 20)
- Track which items are "used" or "assigned"
- Problems: TSP, assign tasks to people, min cost to visit all nodes, partition into groups

### State
`dp[mask]` = answer when the set of used items is represented by `mask`

A bitmask of `n` items has `2^n` possible states. Bit `i` in `mask` = 1 means item `i` is used.

### Template

```cpp
int n = items.size();
vector<int> dp(1 << n, INT_MAX); // 2^n states
dp[0] = 0; // no items used

for (int mask = 0; mask < (1 << n); mask++) {
    if (dp[mask] == INT_MAX) continue;
    
    for (int i = 0; i < n; i++) {
        if (mask & (1 << i)) continue; // item i already used
        
        int newMask = mask | (1 << i); // mark item i as used
        dp[newMask] = min(dp[newMask], dp[mask] + cost(mask, i));
    }
}
return dp[(1 << n) - 1]; // all items used
```

### Problem: Travelling Salesman (TSP)

**Visit all cities exactly once, minimize total distance.**

```
State: dp[mask][i] = min cost to visit cities in mask, ending at city i
Recurrence: dp[mask][i] = min over j of (dp[mask ^ (1<<i)][j] + dist[j][i])
  (came from city j, which was the previous end city)
Base: dp[1][0] = 0 (start at city 0)
```

```cpp
int tsp(vector<vector<int>>& dist) {
    int n = dist.size();
    vector<vector<int>> dp(1 << n, vector<int>(n, INT_MAX));
    dp[1][0] = 0; // visited city 0, currently at city 0
    
    for (int mask = 1; mask < (1 << n); mask++) {
        for (int u = 0; u < n; u++) {
            if (dp[mask][u] == INT_MAX) continue;
            if (!(mask & (1 << u))) continue; // u must be visited
            
            for (int v = 0; v < n; v++) {
                if (mask & (1 << v)) continue; // v not yet visited
                int newMask = mask | (1 << v);
                dp[newMask][v] = min(dp[newMask][v], dp[mask][u] + dist[u][v]);
            }
        }
    }
    
    int ans = INT_MAX;
    int fullMask = (1 << n) - 1;
    for (int u = 0; u < n; u++) {
        if (dp[fullMask][u] != INT_MAX) {
            ans = min(ans, dp[fullMask][u] + dist[u][0]); // return to start
        }
    }
    return ans;
}
// Time: O(2^n × n²), Space: O(2^n × n)
```

---

## 13. Pattern 12 — Digit DP

### When to Use
- Count numbers in range `[L, R]` satisfying some digit-based property
- Properties: digit sum divisibility, specific digit patterns, no consecutive same digits
- `n` can be very large (up to 10^18) — can't iterate all numbers

### Key Idea
Process number digit by digit, left to right. Track:
- `pos` — current digit position
- `tight` — are we still bounded by the upper limit?
- `state` — whatever the problem needs (sum, last digit, etc.)

### Template

```cpp
string num;
int dp[20][2][/* state dims */]; // position × tight × state
memset(dp, -1, sizeof(dp));

// Count numbers from 0 to num satisfying property
int solve(int pos, bool tight, int state) {
    if (pos == num.size()) {
        return /* check if state satisfies condition */;
    }
    
    if (dp[pos][tight][state] != -1) return dp[pos][tight][state];
    
    int limit = tight ? (num[pos] - '0') : 9;
    int result = 0;
    
    for (int digit = 0; digit <= limit; digit++) {
        result += solve(pos + 1,
                        tight && (digit == limit),
                        newState(state, digit));
    }
    
    return dp[pos][tight][state] = result;
}

// Count in range [L, R] = count(R) - count(L-1)
```

### Problem: Count numbers in `[1, N]` where digit sum is divisible by `k`

```cpp
string num;
int k;
int dp[20][2][200]; // pos × tight × sum_mod_k

int solve(int pos, bool tight, int sumMod) {
    if (pos == num.size()) {
        return sumMod == 0 ? 1 : 0; // digit sum divisible by k?
    }
    
    if (dp[pos][tight][sumMod] != -1) return dp[pos][tight][sumMod];
    
    int limit = tight ? (num[pos] - '0') : 9;
    int result = 0;
    
    for (int d = 0; d <= limit; d++) {
        result += solve(pos + 1,
                        tight && (d == limit),
                        (sumMod + d) % k);
    }
    
    return dp[pos][tight][sumMod] = result;
}

int countInRange(int N, int K) {
    num = to_string(N);
    k = K;
    memset(dp, -1, sizeof(dp));
    return solve(0, true, 0) - 1; // subtract 1 to exclude 0
}
```

---

## 14. Pattern Recognition Cheatsheet

| Problem Clue | Pattern | State | Example Problems |
|---|---|---|---|
| "How many ways to reach..." | Linear / Grid DP | `dp[i]` or `dp[i][j]` | Climbing Stairs, Unique Paths |
| "Can't use adjacent" | Linear DP | `dp[i]` | House Robber |
| Items + capacity, each once | 0/1 Knapsack | `dp[i][w]` | Subset Sum, Equal Partition |
| Items + capacity, unlimited | Unbounded Knapsack | `dp[w]` | Coin Change, Rod Cutting |
| Two strings, compare/match | LCS Family | `dp[i][j]` | LCS, Edit Distance |
| Longest increasing order | LIS | `dp[i]` | LIS, Envelopes |
| Split range optimally | Interval DP | `dp[i][j]` | Matrix Chain, Burst Balloons |
| Grid, move right/down | Grid DP | `dp[i][j]` | Min Path Sum, Unique Paths |
| Cut/split into groups | Partition DP | `dp[i]` or `dp[i][k]` | Palindrome Partition |
| Single string property | String DP | `dp[i]` or `dp[i][j]` | Word Break, Palindrome |
| Buy/sell, hold/rest modes | State Machine DP | `dp[i][state]` | Stock Buy/Sell |
| Small n ≤ 20, assign items | Bitmask DP | `dp[mask]` | TSP, Task Assignment |
| Count numbers in range | Digit DP | `dp[pos][tight][state]` | Digit Sum, Count Numbers |

### Quick Approach Steps

```
1. READ the problem → Identify the pattern from clues above
2. DEFINE the state → What changes between subproblems?
3. WRITE the recurrence → What choices do I have? How do I combine?
4. SET base cases → When does recursion stop?
5. DETERMINE fill order → What direction resolves dependencies?
6. CODE tabulation → Fill table, return dp[final_state]
7. OPTIMIZE space → Does current row only need previous row?
```

### Space Optimization Quick Rules

| Dependency | Optimization | Inner Loop Direction |
|---|---|---|
| `dp[i-1][j]` only | 1D array (reuse in-place) | Left → Right |
| `dp[i-1][j]` + `dp[i-1][j-1]` | 1D array | **Right → Left** (0/1 Knapsack) |
| `dp[i-1][j]` + `dp[i][j-1]` + `dp[i-1][j-1]` | Two 1D arrays (`prev`, `curr`) | Left → Right |
| `dp[i-1]` + `dp[i-2]` (1D) | Two variables | N/A |
| `dp[i][k]` for any `k` in range | Cannot reduce | — |

---

*End of DP Patterns Guide*
