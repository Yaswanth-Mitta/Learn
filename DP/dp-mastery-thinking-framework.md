# DP Mastery — Thinking Framework, Trees, Graphs & Advanced Patterns

> The missing piece. After reading the first two files, this teaches you HOW TO THINK when you see a brand-new DP problem you've never seen before — plus advanced patterns (tree DP, graph DP, probability DP, DP + data structures).

---

## Table of Contents

1. [The Universal Thinking Framework](#1-the-universal-thinking-framework)
2. [Deriving the Recurrence — Live Examples](#2-deriving-the-recurrence--live-examples)
3. [Choose vs Pick — Two Recursion Styles](#3-choose-vs-pick--two-recursion-styles)
4. [Subsequence vs Subarray vs Substring](#4-subsequence-vs-subarray-vs-substring)
5. [Counting DP — Combinations vs Permutations](#5-counting-dp--combinations-vs-permutations)
6. [DP on Trees](#6-dp-on-trees)
7. [DP on Graphs (DAG)](#7-dp-on-graphs-dag)
8. [Probability & Expected Value DP](#8-probability--expected-value-dp)
9. [DP + Prefix Sum](#9-dp--prefix-sum)
10. [DP + Monotonic Deque (Sliding Window)](#10-dp--monotonic-deque-sliding-window)
11. [Reconstructing the Solution (Not Just the Value)](#11-reconstructing-the-solution-not-just-the-value)
12. [Debugging DP](#12-debugging-dp)
13. [Final Mastery Checklist](#13-final-mastery-checklist)

---

## 1. The Universal Thinking Framework

When you see a new problem, apply these steps **in order**. Do not skip.

```mermaid
graph TD
    A["Step 1: Read problem carefully\nIdentify: optimize/count/feasibility?"] --> B
    B["Step 2: Imagine you're at one\ndecision point. What CHOICES exist?"] --> C
    C["Step 3: What info do I need\nto describe my position?\n→ These are your STATES"] --> D
    D["Step 4: For each choice,\nwhat smaller subproblem results?\n→ This gives the RECURRENCE"] --> E
    E["Step 5: When do I stop?\n→ BASE CASES"] --> F
    F["Step 6: Write recursion → memoize\n→ tabulate → space optimize"]
```

### The 6 Magic Questions

Whenever you're stuck, ask these in order:

1. **What is the problem asking?** (min / max / count / feasibility / actual answer)
2. **If I'm standing at one point in the problem, what decisions can I make?** (the choices = branches of recursion)
3. **What variables uniquely describe "where I am"?** (the states = function parameters)
4. **For each choice, what changes?** (gives the recurrence)
5. **When can I answer immediately without recursing?** (base cases)
6. **What's the very first call I make to solve the original problem?** (entry point)

### Quick Pattern Hints

| Problem says... | Often means |
|---|---|
| "min cost / max profit" | Optimization DP |
| "how many ways" | Counting DP — sum, not max |
| "is it possible" | Boolean DP — OR results |
| "longest / shortest" | Length DP — usually 1+ subproblem |
| "k of something" | Add k as extra state dimension |
| "modulo 1e9+7" | Counting DP — answer huge, take mod |
| "subarray" or "substring" | Contiguous — `dp[i]` = ending at `i` |
| "subsequence" | Non-contiguous — `dp[i]` = first `i` items |
| "at most / exactly k" | Add k to state |
| "tree" / "rooted at" | Tree DP |
| "two players" / "game" | Game theory DP, often `dp[i][j][turn]` |

---

## 2. Deriving the Recurrence — Live Examples

This section shows the **actual thought process** when seeing a problem for the first time.

### Example A: "Jump Game II" — Minimum Jumps to Reach End

> Given `nums[]`, you start at index 0. `nums[i]` = max jump length from `i`. Return min jumps to reach last index.

**Live thinking:**

```
Q: What does the problem want?         → Minimize (number of jumps)
Q: I'm at index i. What can I do?      → Jump to any index in (i, i + nums[i]]
Q: What describes my position?         → Just my current index i
Q: State: dp[i] = min jumps from i to end
Q: Recurrence?                         → dp[i] = 1 + min(dp[i+1], dp[i+2], ..., dp[i + nums[i]])
Q: Base case?                          → dp[n-1] = 0 (already at end)
Q: Fill order?                         → Right to left (dp[i] needs dp[i+1..])
Q: Entry?                              → dp[0]
```

```cpp
int jump(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, INT_MAX);
    dp[n - 1] = 0;
    
    for (int i = n - 2; i >= 0; i--) {
        int maxReach = min(i + nums[i], n - 1);
        for (int j = i + 1; j <= maxReach; j++) {
            if (dp[j] != INT_MAX) {
                dp[i] = min(dp[i], 1 + dp[j]);
            }
        }
    }
    return dp[0];
}
// Time: O(n²)
```

---

### Example B: "Perfect Squares" — Min squares summing to n

> Given n, return min number of perfect squares (1, 4, 9, 16, ...) that sum to n.

**Live thinking:**

```
Q: Want?                               → Min count
Q: I have "amount left" to fill. Choices? → Pick any square ≤ amount, subtract it
Q: State?                              → Just "amount left" → dp[amount]
Q: Recurrence?                         → dp[i] = min over k of (1 + dp[i - k*k]) for k*k ≤ i
Q: Base?                               → dp[0] = 0
Q: This is exactly Coin Change!         → Coins are {1, 4, 9, 16, ...}
```

```cpp
int numSquares(int n) {
    vector<int> dp(n + 1, INT_MAX);
    dp[0] = 0;
    for (int i = 1; i <= n; i++) {
        for (int k = 1; k * k <= i; k++) {
            dp[i] = min(dp[i], 1 + dp[i - k * k]);
        }
    }
    return dp[n];
}
```

**Lesson:** Many "new" problems are disguised versions of classics. After enough practice, "min squares summing to n" instantly maps to "min coins for amount n where coins = {1, 4, 9, ...}".

---

### Example C: "Largest Divisible Subset"

> Given nums, return largest subset where every pair (a, b) satisfies a % b == 0 or b % a == 0.

**Live thinking:**

```
Q: Want?                               → Largest subset (size + actual elements)
Q: Key insight?                         → If sorted, the condition reduces to:
                                          "each element divides the next bigger one"
                                          → This is LIS with a custom condition!
Q: State?                              → dp[i] = size of largest valid subset ENDING at i
Q: Recurrence?                         → dp[i] = max(dp[j] + 1) for j < i and nums[i] % nums[j] == 0
Q: Reconstruction?                     → Track parent[i] = index that gave best dp[i]
```

```cpp
vector<int> largestDivisibleSubset(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    int n = nums.size();
    vector<int> dp(n, 1), parent(n, -1);
    int bestIdx = 0;
    
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[i] % nums[j] == 0 && dp[j] + 1 > dp[i]) {
                dp[i] = dp[j] + 1;
                parent[i] = j;
            }
        }
        if (dp[i] > dp[bestIdx]) bestIdx = i;
    }
    
    // Reconstruct
    vector<int> result;
    for (int i = bestIdx; i != -1; i = parent[i]) {
        result.push_back(nums[i]);
    }
    reverse(result.begin(), result.end());
    return result;
}
```

**Lesson:** When a new problem looks scary, ask "is this LIS in disguise?" The trick is recognizing the underlying structure.

---

## 3. Choose vs Pick — Two Recursion Styles

There are two equivalent ways to write recursion for "subset" problems. Knowing both helps you write cleaner code.

### Style 1: "Take or Skip" (most common)

```cpp
// At each index, decide: take it or skip it
int solve(int i) {
    if (i == n) return 0;
    int skip = solve(i + 1);
    int take = val[i] + solve(i + 1);
    return max(skip, take);
}
```

### Style 2: "Pick One from Remaining"

```cpp
// At each step, pick which item to add next
int solve(int i) { // i = starting index
    if (i == n) return 0;
    int best = 0;
    for (int j = i; j < n; j++) {
        best = max(best, val[j] + solve(j + 1));
    }
    return best;
}
```

| Style | When to use |
|---|---|
| Take or Skip | Binary choice per item (knapsack, subset sum) |
| Pick One | Multi-choice per step (LIS variations, partition into groups, paint house) |

### Worked Example: Same Problem, Two Styles

**Problem:** Longest sub-sequence where each element is divisible by the previous.

**Style 1 — Take or Skip:**
```cpp
int solve(int i, int prev) { // include nums[i] or not
    if (i == n) return 0;
    int skip = solve(i + 1, prev);
    int take = 0;
    if (prev == -1 || nums[i] % nums[prev] == 0)
        take = 1 + solve(i + 1, i);
    return max(skip, take);
}
```

**Style 2 — Pick One:**
```cpp
int solve(int prev) { // pick next element after prev
    int best = 0;
    int start = (prev == -1) ? 0 : prev + 1;
    for (int i = start; i < n; i++) {
        if (prev == -1 || nums[i] % nums[prev] == 0)
            best = max(best, 1 + solve(i));
    }
    return best;
}
```

Both work. Pick whichever is more natural for the problem.

---

## 4. Subsequence vs Subarray vs Substring

This trips up beginners. Master this — it changes your recurrence completely.

| Term | Contiguous? | Example for [1,2,3,4] |
|---|---|---|
| Subarray | YES | [2,3], [1,2,3], not [1,3] |
| Substring | YES (strings) | "ab" from "abc", not "ac" |
| Subsequence | NO (order kept) | [1,3], [2,4], [1,2,4] |

### Critical Recurrence Difference

| Problem type | State definition | Why? |
|---|---|---|
| **Subsequence** (LCS, LIS) | `dp[i][j]` = answer using first i and first j items | Non-contiguous → freely skip |
| **Subarray** (Max sum, LCsubstring) | `dp[i][j]` = answer ENDING at index i (or i,j) | Contiguous → must extend or reset |

### Example: Longest Common Substring vs Subsequence

**Longest Common SUBSEQUENCE — characters can be far apart:**
```cpp
if (s1[i-1] == s2[j-1])
    dp[i][j] = 1 + dp[i-1][j-1];
else
    dp[i][j] = max(dp[i-1][j], dp[i][j-1]); // skip from either
```

**Longest Common SUBSTRING — must be contiguous, RESET on mismatch:**
```cpp
if (s1[i-1] == s2[j-1])
    dp[i][j] = 1 + dp[i-1][j-1];
else
    dp[i][j] = 0; // RESET — contiguous broken
ans = max(ans, dp[i][j]); // answer is max over ALL cells, not dp[m][n]
```

### Example: Maximum Subarray Sum (Kadane's algorithm = DP)

```cpp
// dp[i] = max subarray sum ENDING at index i
int maxSubArray(vector<int>& nums) {
    int dp = nums[0], ans = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        dp = max(nums[i], dp + nums[i]); // extend prev, or start fresh at i
        ans = max(ans, dp);
    }
    return ans;
}
// "extend or restart" — classic subarray DP pattern
```

---

## 5. Counting DP — Combinations vs Permutations

When the problem asks "how many ways," loop ORDER matters.

### Rule

| Want | Outer loop | Inner loop |
|---|---|---|
| **Combinations** (order doesn't matter) | items | amount/target |
| **Permutations** (order matters) | amount/target | items |

### Worked Example: Coin Change

**"How many COMBINATIONS to make amount?"** (LC 518)
```cpp
// {1,2}, amount 3 → [1,1,1] and [1,2] = 2 combinations
for (int coin : coins) {                  // OUTER
    for (int a = coin; a <= amount; a++) { // INNER
        dp[a] += dp[a - coin];
    }
}
```

**"How many PERMUTATIONS to make amount?"** (LC 377 - Combination Sum IV)
```cpp
// {1,2}, amount 3 → [1,1,1], [1,2], [2,1] = 3 permutations
for (int a = 1; a <= amount; a++) {       // OUTER
    for (int coin : coins) {              // INNER
        if (a >= coin) dp[a] += dp[a - coin];
    }
}
```

**Why does order matter?**

In the combinations version, by fixing the order coins are introduced, we ensure each combination is counted once with coins in ascending order — `[1,2]` is counted, but `[2,1]` is never generated because once we move past coin `1`'s loop iteration, we don't revisit it.

In the permutations version, for each amount we try every coin → `[1,2]` and `[2,1]` are both built up.

---

## 6. DP on Trees

Tree DP is essential and surprisingly common. The pattern: **compute DP for each subtree using post-order traversal** (children before parent).

### Universal Tree DP Template

```cpp
// dp[u] depends on dp[child1], dp[child2], ...
int dfs(int u, int parent) {
    int result = baseCase;
    for (int v : adj[u]) {
        if (v == parent) continue; // don't revisit parent (tree, not graph)
        int childAns = dfs(v, u);
        result = combine(result, childAns);
    }
    return result;
}
```

### Problem A: Diameter of a Tree

> Longest path between any two nodes.

**State:** `down[u]` = longest downward path from `u` to any leaf in its subtree.

**Recurrence:** For each node `u`, the diameter passing through `u` = sum of the top 2 longest downward paths from `u`'s children.

```cpp
int diameter = 0;

int dfs(int u, int parent, vector<vector<int>>& adj) {
    int max1 = 0, max2 = 0; // top two longest paths down
    
    for (int v : adj[u]) {
        if (v == parent) continue;
        int d = dfs(v, u, adj) + 1; // +1 for the edge u→v
        if (d > max1) { max2 = max1; max1 = d; }
        else if (d > max2) { max2 = d; }
    }
    
    diameter = max(diameter, max1 + max2); // path through u
    return max1; // return only deepest path going DOWN
}

int treeDiameter(int n, vector<vector<int>>& adj) {
    dfs(0, -1, adj);
    return diameter;
}
// Time: O(n), Space: O(n) recursion
```

### Problem B: House Robber III (LC 337) — Rob Binary Tree

> Can't rob two directly connected houses (parent-child).

**State:** Each node returns two values: `{robbed, notRobbed}`.

```cpp
pair<int, int> dfs(TreeNode* node) {
    if (!node) return {0, 0};
    
    auto [leftRob, leftSkip] = dfs(node->left);
    auto [rightRob, rightSkip] = dfs(node->right);
    
    // Rob this node → children must be skipped
    int rob = node->val + leftSkip + rightSkip;
    // Skip this node → children can choose freely (max of their two)
    int skip = max(leftRob, leftSkip) + max(rightRob, rightSkip);
    
    return {rob, skip};
}

int rob(TreeNode* root) {
    auto [r, s] = dfs(root);
    return max(r, s);
}
// Time: O(n), Space: O(h) recursion
```

**Lesson:** When the problem has a "take/skip" decision AND the structure is a tree, return a pair from each subtree representing both states.

### Problem C: Binary Tree Maximum Path Sum (LC 124)

> Path can start and end at any nodes (need not pass through root).

```cpp
int maxSum = INT_MIN;

int dfs(TreeNode* node) {
    if (!node) return 0;
    
    int left = max(0, dfs(node->left));   // ignore negative contributions
    int right = max(0, dfs(node->right));
    
    // Path passing THROUGH this node uses both branches
    maxSum = max(maxSum, node->val + left + right);
    
    // But to extend UPWARD, we can only use one branch
    return node->val + max(left, right);
}

int maxPathSum(TreeNode* root) {
    dfs(root);
    return maxSum;
}
```

### Tree DP Pattern: Rerooting (Advanced)

When you need to compute an answer for EVERY node as if it were the root:

```
Phase 1: Root at node 0, compute "down" values (standard tree DP)
Phase 2: Re-root — when moving root from u to neighbor v:
         - Subtract v's contribution from u's value
         - Add u's new (modified) value as v's child contribution
         - Recurse to v
```

This is O(n) total instead of O(n²) naive (running tree DP from every node).

---

## 7. DP on Graphs (DAG)

DP on graphs requires a **Directed Acyclic Graph** (DAG). If there are cycles, you can't have a fixed dependency order.

### Pattern: Longest/Shortest Path in DAG

```cpp
// Topological sort, then process in order
vector<int> topoOrder = topologicalSort(graph);
vector<int> dp(n, 0);

for (int u : topoOrder) {
    for (auto [v, weight] : graph[u]) {
        dp[v] = max(dp[v], dp[u] + weight); // relax edge
    }
}
```

### Problem: Longest Increasing Path in Matrix (LC 329)

> Find longest strictly increasing path in a 2D matrix (move in 4 directions).

**Insight:** This is a DAG — edges go only from smaller to larger values, so no cycles. Use memoized DFS.

```cpp
int memo[201][201];
int dirs[4][2] = {{-1,0},{1,0},{0,-1},{0,1}};

int dfs(vector<vector<int>>& mat, int i, int j) {
    if (memo[i][j] != 0) return memo[i][j];
    
    int best = 1; // path of length 1 (just this cell)
    for (auto& d : dirs) {
        int ni = i + d[0], nj = j + d[1];
        if (ni >= 0 && ni < mat.size() && nj >= 0 && nj < mat[0].size()
            && mat[ni][nj] > mat[i][j]) {
            best = max(best, 1 + dfs(mat, ni, nj));
        }
    }
    return memo[i][j] = best;
}

int longestIncreasingPath(vector<vector<int>>& matrix) {
    memset(memo, 0, sizeof(memo));
    int ans = 0;
    for (int i = 0; i < matrix.size(); i++)
        for (int j = 0; j < matrix[0].size(); j++)
            ans = max(ans, dfs(matrix, i, j));
    return ans;
}
// Time: O(m × n) — each cell computed once
```

### Problem: Count Paths in DAG

```cpp
// dp[v] = number of paths from source s to v
vector<int> topo = topologicalSort();
vector<int> dp(n, 0);
dp[s] = 1;

for (int u : topo) {
    for (int v : graph[u]) {
        dp[v] += dp[u]; // accumulate paths from all predecessors
    }
}
// dp[t] = number of paths from s to t
```

---

## 8. Probability & Expected Value DP

### Pattern

States are the same as normal DP, but the recurrence sums **probability × subproblem value**:

```cpp
dp[state] = sum over transitions of: probability(transition) × dp[next_state]
```

### Problem: Knight Probability (LC 688)

> A knight starts at `(r, c)` on an `n × n` board. It makes `k` moves uniformly at random. Probability it stays on the board.

**State:** `dp[k][r][c]` = probability of being on board at `(r, c)` after `k` moves.

```cpp
double knightProbability(int n, int k, int row, int col) {
    int dirs[8][2] = {{-2,-1},{-2,1},{-1,-2},{-1,2},{1,-2},{1,2},{2,-1},{2,1}};
    
    vector<vector<double>> dp(n, vector<double>(n, 0));
    dp[row][col] = 1.0; // start with probability 1 at starting cell
    
    for (int step = 0; step < k; step++) {
        vector<vector<double>> next(n, vector<double>(n, 0));
        for (int r = 0; r < n; r++) {
            for (int c = 0; c < n; c++) {
                if (dp[r][c] == 0) continue;
                for (auto& d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n) {
                        next[nr][nc] += dp[r][c] / 8.0; // 1/8 for each direction
                    }
                }
            }
        }
        dp = next;
    }
    
    double total = 0;
    for (auto& row : dp)
        for (double p : row) total += p;
    return total;
}
```

### Problem: Expected Number of Tosses to Get N Heads

```
Let E[n] = expected tosses to get n consecutive heads.
With probability 1/2: heads → continue toward goal
With probability 1/2: tails → reset

E[n] = 2 * E[n-1] + 2
       (derivation: E[n] = 1 + 0.5 * E[n-1] + 0.5 * (E[n-1] + 1 + E[n]) ... solve)
```

```cpp
double expectedTosses(int n) {
    vector<double> dp(n + 1, 0);
    for (int i = 1; i <= n; i++) {
        dp[i] = 2 * dp[i - 1] + 2;
    }
    return dp[n];
}
```

---

## 9. DP + Prefix Sum

When your recurrence involves a sum over a range, precompute a prefix sum to reduce O(n) per transition to O(1).

### Pattern

```cpp
// Without prefix sum:
// dp[i] = sum of dp[j] for j in [L, R]
// → O(R - L) per transition

// With prefix sum:
prefix[i] = dp[0] + dp[1] + ... + dp[i]
// Now: sum from L to R = prefix[R] - prefix[L-1]   in O(1)
```

### Problem: Number of Ways to Reach Position with k Steps

> Start at 0. Each step go +1 or -1. After k steps, how many ways to land at target `t`?

```cpp
// Naive DP — O(k²) transitions per step, O(k³) total
// With prefix sum — O(k²)

// Note: also closed form via binomial — but DP + prefix sum demonstrated below
```

### Problem: Partition Array for Maximum Sum (LC 1043)

> Partition array into subarrays of length ≤ k. Each subarray's elements become its max. Maximize sum.

**Naive O(n × k):**
```cpp
int maxSumAfterPartitioning(vector<int>& arr, int k) {
    int n = arr.size();
    vector<int> dp(n + 1, 0);
    
    for (int i = 1; i <= n; i++) {
        int maxVal = 0;
        for (int len = 1; len <= k && len <= i; len++) {
            maxVal = max(maxVal, arr[i - len]); // running max over window
            dp[i] = max(dp[i], dp[i - len] + maxVal * len);
        }
    }
    return dp[n];
}
// Time: O(n × k), Space: O(n)
```

---

## 10. DP + Monotonic Deque (Sliding Window)

When `dp[i] = min/max of dp[j]` for `j` in a **sliding window** of size `k`, use a monotonic deque for O(1) per transition.

### Problem: Jump Game VI (LC 1696)

> `nums[i]` is score at index i. From index i, you can jump to any i+1..i+k. Max score reaching last index.

**State:** `dp[i]` = max score reaching index `i`.

**Recurrence:** `dp[i] = nums[i] + max(dp[i-k], dp[i-k+1], ..., dp[i-1])`

Naive: O(n × k). With monotonic deque: O(n).

```cpp
int maxResult(vector<int>& nums, int k) {
    int n = nums.size();
    vector<int> dp(n);
    dp[0] = nums[0];
    
    deque<int> dq; // stores indices, values dp[idx] in DECREASING order
    dq.push_back(0);
    
    for (int i = 1; i < n; i++) {
        // Remove indices outside window [i-k, i-1]
        while (!dq.empty() && dq.front() < i - k) dq.pop_front();
        
        // Max is at the front
        dp[i] = nums[i] + dp[dq.front()];
        
        // Maintain decreasing order
        while (!dq.empty() && dp[dq.back()] <= dp[i]) dq.pop_back();
        dq.push_back(i);
    }
    return dp[n - 1];
}
// Time: O(n) — each index pushed/popped once
```

**Why monotonic deque?** The deque always has indices in decreasing order of `dp[]`. The front is always the maximum. As the window slides, we remove stale indices from the front and dominated indices from the back.

---

## 11. Reconstructing the Solution (Not Just the Value)

Most DP problems ask for the optimal **value**. But sometimes you need the actual **sequence/path**.

### Method 1: Parent Array

While building the DP table, record which choice was optimal.

```cpp
// LIS reconstruction
vector<int> longestIncreasingSubseq(vector<int>& nums) {
    int n = nums.size();
    vector<int> dp(n, 1), parent(n, -1);
    int bestIdx = 0;
    
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i] && dp[j] + 1 > dp[i]) {
                dp[i] = dp[j] + 1;
                parent[i] = j; // record the predecessor
            }
        }
        if (dp[i] > dp[bestIdx]) bestIdx = i;
    }
    
    // Trace back
    vector<int> result;
    for (int i = bestIdx; i != -1; i = parent[i]) {
        result.push_back(nums[i]);
    }
    reverse(result.begin(), result.end());
    return result;
}
```

### Method 2: Replay the DP

After filling the table, walk through it again and reconstruct by checking which transition was taken.

```cpp
// LCS reconstruction
string reconstructLCS(string& s1, string& s2, vector<vector<int>>& dp) {
    int i = s1.size(), j = s2.size();
    string result;
    while (i > 0 && j > 0) {
        if (s1[i-1] == s2[j-1]) {
            result += s1[i-1];
            i--; j--;
        } else if (dp[i-1][j] > dp[i][j-1]) {
            i--;
        } else {
            j--;
        }
    }
    reverse(result.begin(), result.end());
    return result;
}
```

---

## 12. Debugging DP

When your DP gives wrong answers, check these in order:

### Checklist

1. **Print the DP table** for a small input. Trace it manually.
2. **Test against brute-force recursion** for small inputs (n ≤ 10).
3. **Check base cases** — most bugs are here. Are you handling empty/zero?
4. **Check fill order** — am I reading values not yet computed?
5. **Check off-by-one** — `i-1` vs `i`, `<` vs `<=`, `0..n-1` vs `0..n`.
6. **Check overflow** — counting problems often overflow `int`; use `long long`.
7. **Check space optimization direction** — wrong direction silently gives wrong answers.

### Worked Debug Example

```cpp
// BUG: This gives wrong answer for some inputs
int dp[1001][1001];

int knapsack(int i, int w) {
    if (i == 0) return 0;
    if (dp[i][w]) return dp[i][w]; // BUG! What if real answer is 0?
    
    int skip = knapsack(i - 1, w);
    int take = 0;
    if (wt[i] <= w) take = val[i] + knapsack(i - 1, w - wt[i]);
    return dp[i][w] = max(skip, take);
}

// FIX: initialize to -1 (impossible answer), check != -1
memset(dp, -1, sizeof(dp));
if (dp[i][w] != -1) return dp[i][w];
```

### Sanity-Check Brute Force

Always keep a brute-force recursion handy:

```cpp
// Brute force - guaranteed correct
int bruteForce(int i, int w) {
    if (i == 0) return 0;
    int skip = bruteForce(i - 1, w);
    int take = 0;
    if (wt[i] <= w) take = val[i] + bruteForce(i - 1, w - wt[i]);
    return max(skip, take);
}

// Test: for small inputs, dpAnswer must equal bruteAnswer
for (int n = 1; n <= 10; n++) {
    auto input = randomInput(n);
    assert(myDPSolution(input) == bruteForce(input));
}
```

---

## 13. Final Mastery Checklist

Before claiming you can solve "any DP problem", verify you can do ALL of these from scratch:

### Easy (Should be instant)
- [ ] Climbing Stairs / Fibonacci
- [ ] House Robber
- [ ] Min/Max Path Sum in Grid
- [ ] Unique Paths
- [ ] Maximum Subarray (Kadane)

### Medium (Should take 10-20 min)
- [ ] 0/1 Knapsack
- [ ] Coin Change (min & count)
- [ ] Longest Common Subsequence
- [ ] Edit Distance
- [ ] Longest Increasing Subsequence (O(n²) and O(n log n))
- [ ] Word Break
- [ ] Decode Ways
- [ ] Partition Equal Subset Sum
- [ ] Target Sum
- [ ] Best Time to Buy/Sell Stock (all 6 variants)
- [ ] Longest Palindromic Subsequence
- [ ] Palindrome Partitioning II
- [ ] Jump Game II

### Hard (Should take 30-45 min)
- [ ] Burst Balloons
- [ ] Matrix Chain Multiplication
- [ ] Distinct Subsequences
- [ ] Regular Expression Matching
- [ ] Wildcard Matching
- [ ] Egg Drop
- [ ] Stone Game
- [ ] Minimum Cost to Cut a Stick
- [ ] Tree DP — House Robber III, Tree Diameter
- [ ] Bitmask DP — TSP

### Expert (Recognize the pattern)
- [ ] Probability DP — Knight Probability
- [ ] Game theory DP — Stone Game variants
- [ ] Digit DP — Count numbers with property
- [ ] DP on DAG — Longest Increasing Path
- [ ] DP + Monotonic Deque — Jump Game VI

### Process Checks

For ANY new problem you face, ask:
- [ ] Did I identify the pattern from the cheatsheet?
- [ ] Did I write recursion first, then memoize, then tabulate?
- [ ] Did I clearly identify states by asking "what changes"?
- [ ] Did I write down the recurrence in plain English BEFORE coding?
- [ ] Did I handle base cases explicitly?
- [ ] Did I verify fill order matches dependencies?
- [ ] Did I test on a small input by hand?

---

## Closing Thought

**DP is not memorization — it's a thinking framework.** The first two files give you the mechanics. This file gives you the mindset:

> **Stand at any decision point. Ask what choices you have. Ask what info uniquely describes your position. Write recursion. Cache. Iterate. Optimize.**

After mastering these three files, when you see a new DP problem, you should mentally:

1. **Categorize** — which of the 12 patterns is this?
2. **Define** — state, recurrence, base case
3. **Code** — recursion → memo → tabulation
4. **Optimize** — space, prefix sums, deques if needed
5. **Verify** — trace by hand on small input

That's the entire game. Practice 30-50 problems applying this framework, and you'll be able to solve any DP problem you encounter.

---

*End of DP Mastery Guide — You now have all the tools.*
