# 🔥 LeetCode Mastery Handbook — Enhanced Edition
## Pattern-Driven Preparation for FAANG-Level Interviews
### ~115 High-Fidelity Problems | 27 Core Patterns | Deep Intuition + Recognition Drills

---

> **Philosophy:** *Don't memorize solutions — internalize patterns. Every unseen problem is a composition of patterns you've already mastered. True mastery means you can reconstruct any solution from first principles.*

---

## 📋 Table of Contents

1. [How to Use This Handbook](#how-to-use)
2. [Pattern Recognition Master Framework](#recognition-framework)
3. [Learning Path & Dependency Graph](#learning-path)
4. [Pattern 1: Arrays & Basics](#arrays)
5. [Pattern 2: Sliding Window](#sliding-window)
6. [Pattern 3: Two Pointers](#two-pointers)
7. [Pattern 4: Prefix Sum & Difference Arrays](#prefix-sum)
8. [Pattern 5: Hashing — Maps & Sets](#hashing)
9. [Pattern 6: Binary Search](#binary-search)
10. [Pattern 7: Stack & Monotonic Stack](#stack)
11. [Pattern 8: Queue & Monotonic Queue](#queue)
12. [Pattern 9: Linked List Patterns](#linked-list)
13. [Pattern 10: Trees — DFS & BFS](#trees)
14. [Pattern 11: Binary Search Trees](#bst)
15. [Pattern 12: Heaps & Priority Queues](#heaps)
16. [Pattern 13: Intervals & Sweep Line](#intervals)
17. [Pattern 14: Greedy Algorithms](#greedy)
18. [Pattern 15: Backtracking](#backtracking)
19. [Pattern 16: Graphs — BFS & DFS](#graphs-bfs-dfs)
20. [Pattern 17: Graphs — Topological Sort](#topo-sort)
21. [Pattern 18: Graphs — Union Find](#union-find)
22. [Pattern 19: Graphs — Shortest Path](#shortest-path)
23. [Pattern 20: Dynamic Programming — 1D](#dp-1d)
24. [Pattern 21: Dynamic Programming — 2D](#dp-2d)
25. [Pattern 22: DP — Knapsack](#dp-knapsack)
26. [Pattern 23: DP — LIS & Subsequences](#dp-lis)
27. [Pattern 24: Bit Manipulation](#bits)
28. [Pattern 25: Trie](#trie)
29. [Pattern 26: Advanced — Segment Tree & Fenwick Tree](#advanced)
30. [Pattern 27: Design Patterns](#design)
31. [Algorithm Templates Reference](#templates)
32. [Interview Simulation — 20 Unlabeled Problems](#simulation)
33. [Quick Reference Table — All Problems](#quick-ref)

---

## 1. How to Use This Handbook {#how-to-use}

### The Right Study Loop

Most candidates fail not from lack of knowledge, but because they cannot **recognize which pattern to apply**. This handbook trains that meta-skill above everything else.

**For each problem, follow this exact sequence:**
1. **Attempt cold** — Read and try for 10–15 minutes without hints
2. **Read the Intuition** — Understand the *why*, not just the *what*
3. **Study Pattern Mapping** — Internalize the recognition signals
4. **Read solution line by line** — Every line should be explainable
5. **Close the book, re-implement from scratch**
6. **Review Pitfalls and Variations**
7. **Complete the Pattern Recognition Drill at the end of each section**

### Problem Entry Format

| Field | What it tells you |
|---|---|
| **Difficulty Badge** | Easy / Medium / Hard |
| **Pattern Tags** | Which patterns are active |
| **📌 Problem Statement** | What is actually being asked |
| **🧠 Intuition Building** | Brute force → key observation → optimal approach |
| **🎯 Pattern Mapping** | What signals in the problem trigger this pattern |
| **⚙️ Approach** | Step-by-step breakdown before code |
| **💻 Implementation** | Clean, commented Python |
| **⏱ Complexity** | Time and Space, with reasoning |
| **🔁 Variations** | How the problem extends or connects |
| **🚨 Pitfalls** | The mistakes that cost candidates points |

---

## 2. Pattern Recognition Master Framework {#recognition-framework}

### Signal → Pattern Mapping

When you read a problem statement, scan for these triggers:

| Signal in Problem | Primary Pattern | Secondary Pattern |
|---|---|---|
| "Subarray/substring with property X" | Sliding Window | Prefix Sum |
| "Range sum queries, repeated" | Prefix Sum | Segment Tree |
| "Sorted array, find target/boundary" | Binary Search | Two Pointers |
| "Minimize maximum / maximize minimum" | Binary Search on Answer | Greedy |
| "Two elements satisfying a condition" | Two Pointers / Hashing | — |
| "Contiguous subarray with sum = K" | Prefix Sum + Hashing | Sliding Window |
| "Next greater / next smaller element" | Monotonic Stack | — |
| "K largest / K smallest elements" | Heap | Quickselect |
| "Shortest path, unweighted graph" | BFS | — |
| "Shortest path, weighted non-negative" | Dijkstra (Heap + BFS) | — |
| "All combinations / permutations" | Backtracking | — |
| "Optimal substructure, overlapping subproblems" | Dynamic Programming | — |
| "Greedy choice at each step" | Greedy | — |
| "Cycle detection in linked list" | Fast/Slow Pointers | — |
| "Detect cycle in directed graph" | DFS with colors | Union Find |
| "Connected components" | Union Find | BFS/DFS |
| "Task ordering with dependencies" | Topological Sort | — |
| "Prefix word matching, autocomplete" | Trie | — |
| "Balanced parentheses, matching pairs" | Stack | — |
| "Maximum in sliding window of size k" | Monotonic Deque | — |
| "Level-order, layer-by-layer" | BFS with Queue | — |
| "Count number of ways" | DP | Backtracking + Memo |
| "Bits, XOR, check power of 2" | Bit Manipulation | — |
| "Range point updates" | Fenwick/Segment Tree | — |
| "O(1) get and put with eviction" | LRU (DLL + HashMap) | — |
| "Find median from stream" | Two Heaps | — |

### The 5-Question Framework

When you see a new problem, ask these in order:

1. **What is the brute force?** — Understand the problem fully before optimizing
2. **What properties of the input can I exploit?** — Sorted? Contiguous? Graph-structured? Bounded?
3. **What data structure naturally fits?** — Map frequency? Stack for pending? Queue for BFS?
4. **Can I reformulate the search space?** — Binary search on answer? DP state? Complement lookup?
5. **What is the bottleneck, and how do I beat it?** — O(n²) → try hashing/sorting/two-pointers

---

## 3. Learning Path & Dependency Graph {#learning-path}

```
Arrays & Basics
    ├─► Hashing ──────────────────────────────────────── LRU Design
    ├─► Prefix Sum ───────────────────────────────────── DP (1D)
    ├─► Two Pointers
    │       └─► Sliding Window
    └─► Binary Search ───────────────────────────────── Binary Search on Answer

Linked List
    └─► (builds pointer intuition for Trees)

Stack / Monotonic Stack
    └─► Monotonic Queue (deque)

Heaps
    └─► Merge K Lists, Dijkstra, Median Stream

Trees (DFS / BFS)
    ├─► BST
    ├─► Backtracking (DFS + state exploration)
    └─► Graphs (BFS/DFS generalized)
            ├─► Topological Sort
            ├─► Union Find
            └─► Shortest Path (Dijkstra / Bellman-Ford)

Intervals ───────────────────────────────────────────── Sweep Line
Greedy ──────────────────────────────────────────────── (intuition for some DP)

DP (1D) ─────────────────────────────────────────────── DP (2D)
                                                              ├─► Knapsack
                                                              ├─► LIS / Subsequences
                                                              └─► Interval DP

Trie ────────────────────────────────────────────────── Trie + Backtracking
Segment Tree / Fenwick Tree ─────────────────────────── Range queries with updates
```

### Recommended Study Schedule

| Phase | Weeks | Patterns |
|---|---|---|
| **Phase 1 — Foundations** | 1–2 | Arrays, Hashing, Two Pointers, Sliding Window, Prefix Sum, Binary Search |
| **Phase 2 — Linear Structures** | 3–4 | Linked List, Stack, Queue, Intervals, Greedy, Trees (DFS/BFS) |
| **Phase 3 — Trees & Graphs** | 5–6 | BST, Heaps, Graph Traversal, Topological Sort, Union Find, Shortest Path |
| **Phase 4 — Advanced** | 7–8 | Backtracking, DP (1D→2D→Knapsack→LIS), Bit Manipulation, Trie, Segment Tree |
| **Phase 5 — Integration** | 9–10 | Design Problems, Mixed-pattern simulation, timed unlabeled practice |

---

## 4. Pattern 1: Arrays & Basics {#arrays}

**Pattern Overview:** Arrays are the foundation of everything. Master these core techniques: index manipulation, sorting as preprocessing, in-place modification, and hash map augmentation.

**When to Use:** Direct element access, frequency counting, cyclic sort, prefix/suffix product.

**Common Pitfalls:** Off-by-one on boundaries, mutating while iterating, empty array edge cases, integer overflow when summing large values.

**Connects to:** Hashing (augment arrays with maps), Two Pointers (sorted arrays), Prefix Sum (cumulative transforms), Binary Search (search within sorted arrays).

---

### Problem 1.1 — Contains Duplicate
**LeetCode #217 | Difficulty: Easy | Patterns: Hashing, Array**

**📌 Problem Statement:** Given an integer array `nums`, return `true` if any value appears at least twice.

**🧠 Intuition Building:**
- *Brute force:* Compare every pair. O(n²) — too slow.
- *Sorting:* Sort, scan adjacent elements. O(n log n), O(1) space.
- *Optimal:* Hash set provides O(1) "have I seen this?" lookups. Single pass O(n).
- The insight: we only care about *existence*, not frequency. A set is the exact right structure.

**🎯 Pattern Mapping:** "Check if any element appears more than once" → hash set membership check in a single pass.

```python
def containsDuplicate(nums: list[int]) -> bool:
    seen = set()
    for num in nums:
        if num in seen:
            return True   # early exit — faster than one-liner in practice
        seen.add(num)
    return False

# One-liner (interview acceptable):
# return len(set(nums)) != len(nums)
```

**⏱ Complexity:** Time O(n), Space O(n). Early return makes explicit loop faster in practice.

**🔁 Variations:** Sort first for O(1) space (O(n log n) time); bit manipulation for bounded integer ranges.

**🚨 Pitfalls:** The one-liner always builds the full set; the explicit loop exits early on the first duplicate.

---

### Problem 1.2 — Best Time to Buy and Sell Stock
**LeetCode #121 | Difficulty: Easy | Patterns: Arrays, Greedy**

**📌 Problem Statement:** Given daily prices, find the maximum profit from exactly one buy-sell transaction. Must buy before you sell. Return 0 if no profit is possible.

**🧠 Intuition Building:**
- *Brute force:* Try all (buy day, sell day) pairs where buy < sell. O(n²).
- *Key observation:* If I'm selling on day `i`, I want to have bought at the cheapest price seen before day `i`. Scan left to right, maintaining the running minimum price.
- *Optimal:* For each day, compute `price - min_so_far`. Track the global maximum of these profits.

**🎯 Pattern Mapping:** "Best single transaction" → one-pass scan tracking running minimum.

```python
def maxProfit(prices: list[int]) -> int:
    min_price = float('inf')
    max_profit = 0

    for price in prices:
        if price < min_price:
            min_price = price                   # found cheaper buy day
        elif price - min_price > max_profit:
            max_profit = price - min_price       # found better profit

    return max_profit
```

**⏱ Complexity:** Time O(n), Space O(1).

**🔁 Variations:**
- Multiple transactions (#122): Greedy — sum all upward differences
- At most K transactions (#188): DP with state
- With cooldown (#309): DP state machine
- With fee (#714): DP

**🚨 Pitfalls:** Never sell before buying. Initializing `max_profit = -inf` is wrong when no profitable transaction exists (return 0 in that case).

---

### Problem 1.3 — Product of Array Except Self
**LeetCode #238 | Difficulty: Medium | Patterns: Arrays, Prefix Product**

**📌 Problem Statement:** Return an array where `result[i]` is the product of all elements **except** `nums[i]`. No division allowed. O(n) time, O(1) extra space.

**🧠 Intuition Building:**
- *Brute force:* For each i, multiply all others. O(n²).
- *Division trick:* Total product / element[i]. Fails if any element is 0 (two zeros → total is 0 for both).
- *Key insight:* `result[i] = (product of all elements left of i) × (product of all elements right of i)`.
- *Space optimization:* Use the output array for left products, then a running suffix variable for right products — no extra array needed.

**🎯 Pattern Mapping:** "Product of all except self, no division" → prefix/suffix product in two passes.

**⚙️ Approach:**
1. Left pass: `result[i]` = product of `nums[0..i-1]` (start prefix at 1)
2. Right pass: multiply `result[i]` by product of `nums[i+1..n-1]` using a running suffix

```python
def productExceptSelf(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n

    # Left pass: result[i] = product of nums[0..i-1]
    prefix = 1
    for i in range(n):
        result[i] = prefix
        prefix *= nums[i]

    # Right pass: multiply result[i] by product of nums[i+1..n-1]
    suffix = 1
    for i in range(n - 1, -1, -1):
        result[i] *= suffix
        suffix *= nums[i]

    return result
```

**⏱ Complexity:** Time O(n), Space O(1) extra (output array excluded by convention).

**🚨 Pitfalls:** The "no division" constraint is the forcing function — it eliminates the naive O(n) shortcut. Off-by-one: `left[i]` must *exclude* `nums[i]` itself (start prefix at 1, update after assigning).

---

### Problem 1.4 — Find Minimum in Rotated Sorted Array
**LeetCode #153 | Difficulty: Medium | Patterns: Binary Search, Array**

**📌 Problem Statement:** A sorted array with no duplicates was rotated at an unknown pivot. Find the minimum element in O(log n).

**🧠 Intuition Building:**
- *Brute force:* Linear scan. O(n). Too slow per constraint.
- *Key property:* At any `mid`, at least one half of the array is sorted. Compare `nums[mid]` with `nums[right]`:
  - `nums[mid] > nums[right]`: minimum is in the **right** half (the left half is entirely sorted and doesn't contain the min, since nums[right] < nums[mid] means the inflection point is to the right of mid)
  - `nums[mid] <= nums[right]`: minimum is in the **left** half (including mid itself)

**🎯 Pattern Mapping:** "Find the inflection point in a rotated sorted array" → binary search comparing mid to right.

```python
def findMin(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1

    while left < right:
        mid = left + (right - left) // 2
        if nums[mid] > nums[right]:
            left = mid + 1    # min is in right half
        else:
            right = mid       # mid could be the min; don't exclude it
    
    return nums[left]
```

**⏱ Complexity:** Time O(log n), Space O(1).

**🔁 Variations:** With duplicates (#154) — `nums[mid] == nums[right]` breaks the invariant; handle by `right -= 1`. Worst case degrades to O(n).

**🚨 Pitfalls:** Using `right = mid - 1` loses the minimum when mid is the answer. The loop termination condition `left < right` (not `<=`) ensures `left == right` at the end.

---

### Problem 1.5 — Longest Consecutive Sequence
**LeetCode #128 | Difficulty: Medium | Patterns: Hashing, Arrays**

**📌 Problem Statement:** Given an unsorted array, find the length of the longest consecutive elements sequence. Must run in O(n).

**🧠 Intuition Building:**
- *Sorting:* Sort and scan for consecutive runs. O(n log n) — doesn't meet the requirement.
- *O(n) insight:* Put all numbers in a hash set. A number `n` is the **start** of a sequence only if `n-1` is NOT in the set. When we find a start, count how long the chain extends.
- *Why O(n)?* Each number is "visited" at most twice across all inner while loops — once as a potential start check, once during chain counting.

**🎯 Pattern Mapping:** "Longest consecutive sequence in O(n)" → hash set + only start counting from sequence beginnings.

```python
def longestConsecutive(nums: list[int]) -> int:
    num_set = set(nums)
    best = 0

    for num in num_set:           # iterate set, not nums (avoids duplicate starts)
        if num - 1 not in num_set:    # this is a sequence start
            current = num
            streak = 1
            while current + 1 in num_set:
                current += 1
                streak += 1
            best = max(best, streak)
    
    return best
```

**⏱ Complexity:** Time O(n) — each element visited at most twice. Space O(n).

**🚨 Pitfalls:** Iterating over `num_set` (not `nums`) avoids reprocessing duplicates. The `num - 1 not in num_set` guard is the critical O(n) gate — without it, every element starts a count, giving O(n²).

---

### Problem 1.6 — Rotate Array
**LeetCode #189 | Difficulty: Medium | Patterns: Arrays, In-place**

**📌 Problem Statement:** Rotate array to the right by `k` steps in-place using O(1) extra space.

**🧠 Intuition Building:**
- *Extra array:* New position of element `i` is `(i + k) % n`. O(n) space — doesn't meet constraint.
- *Reversal trick:* Three reversals achieve the rotation in-place:
  1. Reverse entire array
  2. Reverse first `k` elements
  3. Reverse last `n-k` elements
- *Proof:* Original `[1,2,3,4,5]`, k=2. After full reverse: `[5,4,3,2,1]`. Reverse first 2: `[4,5,3,2,1]`. Reverse last 3: `[4,5,1,2,3]`. ✓

```python
def rotate(nums: list[int], k: int) -> None:
    n = len(nums)
    k %= n    # normalize: handle k >= n

    def reverse(l, r):
        while l < r:
            nums[l], nums[r] = nums[r], nums[l]
            l += 1; r -= 1

    reverse(0, n - 1)      # reverse entire array
    reverse(0, k - 1)      # reverse first k elements
    reverse(k, n - 1)      # reverse last n-k elements
```

**⏱ Complexity:** Time O(n), Space O(1).

**🚨 Pitfalls:** Not normalizing `k %= n` when k ≥ n causes index errors. The problem modifies in-place — don't return a new array.

---

### 📈 Difficulty Progression — Arrays

| Level | What makes it harder | Representative Problems |
|---|---|---|
| Easy | Single-pass scan, obvious data structure choice | Contains Duplicate, Best Time |
| Medium | Non-obvious transformation forcing function (no-division constraint, O(n) requirement), binary search depth in variant inputs | Product Except Self, Longest Consecutive, Rotate, Find Min |
| Hard | Combines multiple array techniques with advanced patterns (binary search on rotated, multi-pass with careful invariants) | See Binary Search section |

---

### 🎯 Pattern Recognition Drill — Arrays

For each scenario, name the pattern before reading the hint:

1. *"Given an array, check if any two elements are within distance k of each other and within value t."*
   → **Sliding window + sorted set (bucket sort variant of Contains Duplicate III)**

2. *"Return the maximum product of any contiguous subarray."*
   → **DP with two running values: max-so-far and min-so-far (negatives can flip signs)**

3. *"Find all unique quadruplets that sum to target."*
   → **Reduction: sort + fix two, two-pointer on the rest (generalized kSum)**

4. *"Find the missing number in [0, n] given n distinct numbers."*
   → **XOR all indices with all values (pairs cancel), or expected sum minus actual sum**

5. *"In-place remove all instances of val, return new length."*
   → **Two pointers: write pointer advances only when we keep the element**

---

## 5. Pattern 2: Sliding Window {#sliding-window}

**Pattern Overview:** Maintain a contiguous window that expands right and contracts left based on a constraint. Avoids recomputing overlapping regions from scratch.

**Two variants:**
- **Fixed-size window:** Size k given. Slide one step at a time: add right element, remove left element.
- **Variable-size window:** Expand right until constraint violated, contract left until satisfied again.

**When to Use:**
- "Longest/shortest subarray/substring satisfying property X"
- "Subarray of size K with max/min/sum property"
- "Minimum window containing all of set Y"

**Common Pitfalls:** Using `if` instead of `while` to shrink (shrink as much as needed), off-by-one in window size (`right - left + 1`), not cleaning up frequency maps when shrinking.

**Connects to:** Two Pointers (window boundaries are two pointers), Hashing (frequency maps inside window), Monotonic Queue (O(1) max/min in window).

---

### Problem 2.1 — Longest Substring Without Repeating Characters
**LeetCode #3 | Difficulty: Medium | Patterns: Sliding Window, Hashing**

**📌 Problem Statement:** Find the length of the longest substring with all unique characters.

**🧠 Intuition Building:**
- *Brute force:* Check every substring for uniqueness. O(n³).
- *Key observation:* If `s[l..r]` has no repeats and we add `s[r+1]`, we only need to check whether `s[r+1]` appears in `[l..r]`. If it does at position `p`, move `l` to `p+1`.
- *Optimization:* Use a hash map storing the most recent index of each character. Jump `l` directly to `p+1` instead of advancing one-by-one.

**🎯 Pattern Mapping:** "Longest substring with all unique chars" → variable-size sliding window + character index map (jump on duplicate, don't creep).

```python
def lengthOfLongestSubstring(s: str) -> int:
    char_index = {}   # char -> most recent index seen
    left = 0
    best = 0

    for right, char in enumerate(s):
        if char in char_index and char_index[char] >= left:
            # Duplicate within current window: jump left past it
            left = char_index[char] + 1
        char_index[char] = right
        best = max(best, right - left + 1)
    
    return best
```

**⏱ Complexity:** Time O(n) — each character visited at most twice. Space O(min(n, alphabet_size)).

**🔁 Variations:**
- At most k distinct characters (#340): shrink when `len(char_count) > k`
- At most 2 distinct (#159): same approach, k=2

**🚨 Pitfalls:** The `char_index[char] >= left` check is critical — if a character was seen before but is now outside the current window, don't move `left` backward.

---

### Problem 2.2 — Longest Repeating Character Replacement
**LeetCode #424 | Difficulty: Medium | Patterns: Sliding Window**

**📌 Problem Statement:** You can replace at most k characters. Find the longest substring you can make with all the same character.

**🧠 Intuition Building:**
- *Key invariant:* A window of size `w` is valid if `w - max_freq_in_window ≤ k`. The non-dominant characters are the ones we'd replace.
- *Critical insight:* `max_freq` never needs to decrease. We're searching for the longest possible window, so we only grow the window when `max_freq` increases. If the window becomes invalid, we slide (move left by 1) rather than shrink drastically.
- *Why this works:* We want the maximum window we ever saw that was valid — once we find it, we keep that size and slide until we find something bigger.

```python
def characterReplacement(s: str, k: int) -> int:
    count = {}
    left = 0
    max_freq = 0
    best = 0

    for right, char in enumerate(s):
        count[char] = count.get(char, 0) + 1
        max_freq = max(max_freq, count[char])

        # Window invalid: characters to replace > k
        if (right - left + 1) - max_freq > k:
            count[s[left]] -= 1
            left += 1    # slide: window size never shrinks, only slides

        best = max(best, right - left + 1)
    
    return best
```

**⏱ Complexity:** Time O(n), Space O(26) = O(1).

**🚨 Pitfalls:** `max_freq` can be "stale" after shrinking — that's intentional. A stale `max_freq` just means the current window needs to find a new dominant char to grow again, which is correct behavior.

---

### Problem 2.3 — Minimum Window Substring
**LeetCode #76 | Difficulty: Hard | Patterns: Sliding Window, Hashing**

**📌 Problem Statement:** Find the minimum window in `s` that contains all characters of `t` (including duplicates). Return `""` if impossible.

**🧠 Intuition Building:**
- *Brute force:* Try all windows, check each. O(n²|t|).
- *Template insight:* This is the canonical variable-size window with frequency tracking:
  1. `need` = required character frequencies from `t`
  2. `have` = current window frequencies
  3. `formed` = number of unique chars in `t` currently satisfied (count in window ≥ required)
  4. Expand right until `formed == required`. Shrink left while still valid, recording minimum window along the way.
- The `formed` counter is the key — it tells us when we have a valid window without comparing all characters every step.

**🎯 Pattern Mapping:** "Minimum window containing all of t" → expand-until-valid, shrink-while-valid with `formed` counter.

```python
from collections import Counter

def minWindow(s: str, t: str) -> str:
    if not t or not s:
        return ""

    need = Counter(t)          # required frequencies
    have = {}                  # current window frequencies
    required = len(need)       # distinct chars to satisfy
    formed = 0                 # currently satisfied distinct chars

    left = 0
    best = (float('inf'), 0, 0)   # (length, left, right)

    for right, char in enumerate(s):
        have[char] = have.get(char, 0) + 1
        if char in need and have[char] == need[char]:
            formed += 1       # this char's requirement just fully met

        while formed == required:   # valid window: try to shrink
            if right - left + 1 < best[0]:
                best = (right - left + 1, left, right)
            left_char = s[left]
            have[left_char] -= 1
            if left_char in need and have[left_char] < need[left_char]:
                formed -= 1   # shrinking broke this char's requirement
            left += 1

    return "" if best[0] == float('inf') else s[best[1]:best[2] + 1]
```

**⏱ Complexity:** Time O(|s| + |t|), Space O(|s| + |t|).

**🚨 Pitfalls:** `formed` counts unique chars *fully* satisfied (not total characters). Check `have[char] == need[char]` exactly (not >=) to avoid double-counting when incrementing `formed`.

---

### Problem 2.4 — Sliding Window Maximum
**LeetCode #239 | Difficulty: Hard | Patterns: Sliding Window, Monotonic Deque**

**📌 Problem Statement:** Given an array and window size `k`, return the maximum of each window as it slides across. O(n) required.

**🧠 Intuition Building:**
- *Brute force:* For each window, scan k elements. O(n·k).
- *Heap with lazy deletion:* O(n log n). Simpler but not optimal.
- *Monotonic deque:* Maintain a deque of indices in **decreasing order** of their values:
  - New element from right: remove all smaller elements from back (they can never be the max while this larger element is in the window)
  - Remove from front if that index has fallen outside the window
  - Front of deque = current window maximum
- Each element pushed and popped at most once → O(n) total amortized.

```python
from collections import deque

def maxSlidingWindow(nums: list[int], k: int) -> list[int]:
    dq = deque()   # stores indices; their values are decreasing
    result = []

    for i, num in enumerate(nums):
        # Remove out-of-window indices from front
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Maintain decreasing order: remove smaller elements from back
        while dq and nums[dq[-1]] < num:
            dq.pop()

        dq.append(i)

        if i >= k - 1:
            result.append(nums[dq[0]])   # front = max of current window

    return result
```

**⏱ Complexity:** Time O(n), Space O(k).

**🚨 Pitfalls:** Store **indices** (not values) in the deque — needed for the boundary check. Both removal loops are `while` (not `if`), since multiple elements may need removal.

---

### Problem 2.5 — Permutation in String
**LeetCode #567 | Difficulty: Medium | Patterns: Sliding Window, Hashing**

**📌 Problem Statement:** Return `true` if `s2` contains a permutation of `s1` as a contiguous substring.

**🧠 Intuition Building:**
- A permutation of `s1` is any anagram. Check if any window of length `len(s1)` in `s2` has the same character frequencies as `s1`.
- Fixed-size sliding window: as window slides, update frequency count in O(1) by removing leftmost character and adding new rightmost character.

```python
from collections import Counter

def checkInclusion(s1: str, s2: str) -> bool:
    if len(s1) > len(s2):
        return False

    need = Counter(s1)
    window = Counter(s2[:len(s1)])

    if window == need:
        return True

    for i in range(len(s1), len(s2)):
        new_char = s2[i]
        old_char = s2[i - len(s1)]

        window[new_char] += 1
        window[old_char] -= 1
        if window[old_char] == 0:
            del window[old_char]

        if window == need:
            return True

    return False
```

**⏱ Complexity:** Time O(|s1| + |s2|), Space O(1) (only 26 possible chars).

**🚨 Pitfalls:** Deleting zero-count keys from the counter ensures correct equality comparison. An alternative is to maintain a `matches` counter (count of chars where window frequency == need frequency) to avoid full dict comparison each step.

---

### Problem 2.6 — Minimum Size Subarray Sum
**LeetCode #209 | Difficulty: Medium | Patterns: Sliding Window**

**📌 Problem Statement:** Given a positive array and target, find the minimum length subarray with sum ≥ target. Return 0 if impossible.

**🧠 Intuition Building:**
- *Works with positive numbers only:* Adding an element increases the sum, removing decreases it — this monotonic property enables sliding window.
- Expand right, and as soon as sum ≥ target, record window size then shrink left as much as possible while maintaining sum ≥ target.

```python
def minSubArrayLen(target: int, nums: list[int]) -> int:
    left = 0
    current_sum = 0
    best = float('inf')

    for right, num in enumerate(nums):
        current_sum += num
        while current_sum >= target:
            best = min(best, right - left + 1)
            current_sum -= nums[left]
            left += 1

    return 0 if best == float('inf') else best
```

**⏱ Complexity:** Time O(n), Space O(1).

**🔁 Variations:** With negative numbers (use prefix sum + binary search or monotonic deque — LeetCode #862).

---

### 📈 Difficulty Progression — Sliding Window

| Level | Complexity driver | Representative Problem |
|---|---|---|
| Easy | Fixed window, simple addition/removal | Max Average Subarray, Min Size Subarray Sum |
| Medium | Variable window + character frequency map + jumping left pointer | Longest Substring, Char Replacement, Permutation |
| Hard | Two frequency maps + `formed` counter; or monotonic deque for O(n) window max | Min Window Substring, Sliding Window Maximum |

---

### 🎯 Pattern Recognition Drill — Sliding Window

1. *"Count subarrays with exactly k odd numbers."*
   → **Reframe: exactly k = at-most-k minus at-most-(k-1). Helper function with variable window.**

2. *"Find the maximum average subarray of length k."*
   → **Fixed-size sliding window — maintain running sum, slide by removing left and adding right.**

3. *"Longest subarray with 1s after deleting one element."*
   → **Sliding window allowing one 0 — equivalent to Char Replacement with k=1 and two-character alphabet.**

4. *"Minimum window subsequence (not substring) of s containing t."*
   → **NOT sliding window — subsequence ≠ substring. Use two-pointer DP or greedy scan.**

---

## 6. Pattern 3: Two Pointers {#two-pointers}

**Pattern Overview:** Two indices move through the data in a coordinated manner. Three primary configurations:
- **Toward each other:** Sorted pair/triple sum problems (opposite ends)
- **Same direction, different speed:** Fast/slow for cycle detection, nth from end
- **Left/right boundary logic:** Trapping rain water, Dutch flag partitioning

**When to Use:** Sorted arrays (pair/triple sums), palindrome checking, removing duplicates in-place, cycle detection.

**Common Pitfalls:** Forgetting to sort first, not skipping duplicates in kSum problems, pointer crossing without proper loop termination.

**Connects to:** Sliding Window (two pointers as window boundaries), Binary Search (exploits sorted order), Linked Lists (fast/slow pointer technique).

---

### Problem 3.1 — Valid Palindrome
**LeetCode #125 | Difficulty: Easy | Patterns: Two Pointers**

**📌 Problem Statement:** Return `true` if a string is a palindrome after removing non-alphanumeric characters and converting to lowercase.

```python
def isPalindrome(s: str) -> bool:
    left, right = 0, len(s) - 1

    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1

    return True
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 3.2 — Two Sum II — Input Array Is Sorted
**LeetCode #167 | Difficulty: Medium | Patterns: Two Pointers**

**📌 Problem Statement:** Find two numbers in a **sorted** array that add to target. Return 1-indexed positions.

**🧠 Intuition Building:**
- Sorted array enables two-pointer: if `nums[l] + nums[r] < target`, move `l` right (need larger sum). If too large, move `r` left. If equal, done.
- This is why hashing (O(n) space) isn't needed here — sorting gives us the structure to use O(1) space.

```python
def twoSum(numbers: list[int], target: int) -> list[int]:
    left, right = 0, len(numbers) - 1

    while left < right:
        s = numbers[left] + numbers[right]
        if s == target:
            return [left + 1, right + 1]   # 1-indexed
        elif s < target:
            left += 1
        else:
            right -= 1

    return []
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 3.3 — 3Sum
**LeetCode #15 | Difficulty: Medium | Patterns: Two Pointers, Sorting**

**📌 Problem Statement:** Find all unique triplets in the array summing to zero.

**🧠 Intuition Building:**
- *Brute force:* Try all triples. O(n³).
- *Reduction:* Sort first. For each element `nums[i]`, find pairs summing to `-nums[i]` in the rest using two pointers. O(n²) total.
- *Deduplication:* Skip `nums[i]` if same as `nums[i-1]`. After finding a triplet, skip duplicate left and right values too.

**🎯 Pattern Mapping:** "k-Sum with unique results on unsorted array" → sort + fix (k-2) elements + two pointers on the rest.

```python
def threeSum(nums: list[int]) -> list[list[int]]:
    nums.sort()
    result = []

    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue   # skip duplicate fixed element

        left, right = i + 1, len(nums) - 1
        target = -nums[i]

        while left < right:
            s = nums[left] + nums[right]
            if s == target:
                result.append([nums[i], nums[left], nums[right]])
                while left < right and nums[left] == nums[left + 1]:
                    left += 1   # skip left duplicates
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1  # skip right duplicates
                left += 1
                right -= 1
            elif s < target:
                left += 1
            else:
                right -= 1

    return result
```

**⏱ Complexity:** Time O(n²), Space O(1) excluding output.

**🚨 Pitfalls:** Duplicate skipping needed at all three levels (i, left, right). Moving `left += 1` *after* the inner while loop avoids infinite loop on the last element.

---

### Problem 3.4 — Container With Most Water
**LeetCode #11 | Difficulty: Medium | Patterns: Two Pointers, Greedy**

**📌 Problem Statement:** Given heights at n positions, find two positions forming a container holding maximum water.

**🧠 Intuition Building:**
- Area = `min(h[l], h[r]) × (r - l)`.
- *Greedy correctness:* Start with widest container (both ends). Moving the **taller** pointer inward can only decrease width while min height stays the same or drops → never better. Moving the **shorter** pointer sacrifices width but gives a chance to increase the limiting height.
- *Proof:* At any state, the current area is `min(h[l], h[r]) × (r - l)`. If we move the taller pointer, min height ≤ current min, and width decreases → area can only be worse. So we must move the shorter pointer.

```python
def maxArea(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    max_water = 0

    while left < right:
        water = min(height[left], height[right]) * (right - left)
        max_water = max(max_water, water)
        if height[left] < height[right]:
            left += 1    # move shorter pointer
        else:
            right -= 1

    return max_water
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 3.5 — Trapping Rain Water
**LeetCode #42 | Difficulty: Hard | Patterns: Two Pointers, Arrays**

**📌 Problem Statement:** Given bar heights, compute total water trapped between bars after rain.

**🧠 Intuition Building:**
- Water at position `i` = `min(max_left[i], max_right[i]) - height[i]` — bounded by the shorter wall on either side.
- *DP approach:* Precompute `left_max[]` and `right_max[]` arrays. O(n) space.
- *Two-pointer optimization:* Instead of precomputing, process whichever side has the smaller maximum. When `left_max ≤ right_max`, the water at `left` is fully determined by `left_max` (we know the right is at least as tall, so left_max is the bottleneck). This eliminates the O(n) space precomputation.

**🎯 Pattern Mapping:** "Water at each position depends on both sides' maximums" → two-pointer from both ends, process the side with smaller known max.

```python
def trap(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    left_max = right_max = 0
    water = 0

    while left < right:
        if height[left] <= height[right]:
            if height[left] >= left_max:
                left_max = height[left]   # new left boundary, no water here
            else:
                water += left_max - height[left]   # trapped water
            left += 1
        else:
            if height[right] >= right_max:
                right_max = height[right]
            else:
                water += right_max - height[right]
            right -= 1

    return water
```

**⏱ Complexity:** Time O(n), Space O(1).

**🔁 Variations:** Monotonic stack approach (processes horizontal puddles); 3D version (#407) uses min-heap BFS from boundaries.

**🚨 Pitfalls:** The correctness of the two-pointer approach relies on: when we process from the side with the smaller max, we have *certainty* about what the water level is — the other side is guaranteed to be at least as high.

---

### Problem 3.6 — Remove Nth Node From End of List
**LeetCode #19 | Difficulty: Medium | Patterns: Two Pointers, Linked List**

**📌 Problem Statement:** Remove the nth node from the end of a linked list in one pass. Return the head.

**🧠 Intuition Building:**
- Two pointers with a gap of exactly `n+1` nodes. When fast pointer reaches null, slow pointer is at the node just before the one to delete.

```python
def removeNthFromEnd(head, n: int):
    dummy = ListNode(0)
    dummy.next = head
    fast = slow = dummy

    # Create a gap of n+1 between fast and slow
    for _ in range(n + 1):
        fast = fast.next

    while fast:
        fast = fast.next
        slow = slow.next

    slow.next = slow.next.next   # delete nth from end
    return dummy.next
```

**⏱ Complexity:** Time O(L), Space O(1). Single pass.

**🚨 Pitfalls:** Using a dummy node handles deleting the head cleanly. The gap must be `n+1` (not `n`) so slow lands before the node to delete.

---

### 📈 Difficulty Progression — Two Pointers

| Level | What makes it harder |
|---|---|
| Easy | Single pair, no deduplication (Valid Palindrome, Two Sum II) |
| Medium | Sorting + deduplication at multiple levels (3Sum), or greedy correctness proof (Container With Most Water) |
| Hard | Two-pointer replaces O(n) precomputed arrays with correctness proof (Trapping Rain Water) |

---

### 🎯 Pattern Recognition Drill — Two Pointers

1. *"Given a sorted array, remove duplicates in-place and return new length."*
   → **Write pointer (slow) only advances when current is new. Fast pointer scans ahead.**

2. *"Check if a string is a palindrome allowing at most one deletion."*
   → **Two pointers from both ends; on mismatch, try skipping left char or right char and check if remainder is palindrome.**

3. *"Sort an array with only 0s, 1s, and 2s in-place."*
   → **Dutch National Flag: three pointers (low, mid, high). Swap 0s to front, 2s to back.**

4. *"Find the maximum sum of a fixed-length subarray."*
   → **This is actually sliding window (fixed size), not two-pointer — but both use left/right indices.**

## 7. Pattern 4: Prefix Sum & Difference Arrays {#prefix-sum}

**Pattern Overview:** A prefix sum array `P[i] = nums[0] + ... + nums[i-1]` transforms range queries into O(1): `sum(l, r) = P[r+1] - P[l]`. Difference arrays enable O(1) range updates.

**When to Use:**
- Repeated range sum queries
- "Number of subarrays with sum = K" (hash map of prefix sums)
- "Subarray sum divisible by K" (modular arithmetic on prefix sums)
- "Range update + point query" (difference arrays)

**Common Pitfalls:** Off-by-one in prefix sum definition (`P[0] = 0` sentinel simplifies all off-by-one issues), not initializing `{0: 1}` in hash map variants, modular arithmetic for negative numbers.

**Connects to:** DP (prefix sums accelerate DP transitions), Hashing (pair prefix sums with maps for subarray counting).

---

### Problem 4.1 — Range Sum Query — Immutable
**LeetCode #303 | Difficulty: Easy | Patterns: Prefix Sum**

**📌 Problem Statement:** Implement a class that answers sum queries `sumRange(l, r)` in O(1) after O(n) preprocessing.

```python
class NumArray:
    def __init__(self, nums: list[int]):
        n = len(nums)
        self.prefix = [0] * (n + 1)    # prefix[0] = 0 sentinel
        for i, num in enumerate(nums):
            self.prefix[i + 1] = self.prefix[i] + num

    def sumRange(self, left: int, right: int) -> int:
        return self.prefix[right + 1] - self.prefix[left]
```

**⏱ Complexity:** Build O(n), Query O(1), Space O(n).

**🔁 Variations:** Mutable range sum → Fenwick Tree or Segment Tree. 2D range sum → 2D prefix sum with inclusion-exclusion.

---

### Problem 4.2 — Subarray Sum Equals K
**LeetCode #560 | Difficulty: Medium | Patterns: Prefix Sum, Hashing**

**📌 Problem Statement:** Count the number of contiguous subarrays with sum equal to k. Array can contain negative numbers.

**🧠 Intuition Building:**
- `sum(i, j) = prefix[j] - prefix[i-1] = k` → we need `prefix[i-1] = prefix[j] - k`.
- As we compute each prefix sum, check how many *previous* prefix sums equal `current_prefix - k`. Store prefix sum counts in a hash map.
- Works with negatives (unlike sliding window, which requires non-negative sums for monotonicity).

**🎯 Pattern Mapping:** "Count subarrays with sum = K, can have negatives" → prefix sum + hash map counting.

```python
from collections import defaultdict

def subarraySum(nums: list[int], k: int) -> int:
    count = defaultdict(int)
    count[0] = 1    # empty prefix has sum 0: one way to form any subarray from start

    prefix = 0
    result = 0

    for num in nums:
        prefix += num
        result += count[prefix - k]   # how many prior prefixes allow sum k ending here
        count[prefix] += 1

    return result
```

**⏱ Complexity:** Time O(n), Space O(n).

**🚨 Pitfalls:** `count[0] = 1` is **critical** — without it, subarrays starting from index 0 are missed entirely (they have `prefix[i] = k` but no prior prefix of 0 to match against).

---

### Problem 4.3 — Contiguous Array
**LeetCode #525 | Difficulty: Medium | Patterns: Prefix Sum, Hashing**

**📌 Problem Statement:** Find the maximum length subarray with equal number of 0s and 1s.

**🧠 Intuition Building:**
- Replace 0s with -1s. Now "equal 0s and 1s" ↔ "subarray sum = 0".
- Use prefix sum + hash map: when we see the same prefix sum again, the subarray between the two indices has sum 0.
- Store only the **first** occurrence of each prefix sum — maximizes subarray length.

```python
def findMaxLength(nums: list[int]) -> int:
    first_seen = {0: -1}   # prefix_sum -> first index where it occurred
    prefix = 0
    best = 0

    for i, num in enumerate(nums):
        prefix += 1 if num == 1 else -1

        if prefix in first_seen:
            best = max(best, i - first_seen[prefix])
        else:
            first_seen[prefix] = i    # only store first occurrence

    return best
```

**⏱ Complexity:** Time O(n), Space O(n).

---

### Problem 4.4 — Subarray Sums Divisible by K
**LeetCode #974 | Difficulty: Medium | Patterns: Prefix Sum, Hashing, Modular Arithmetic**

**📌 Problem Statement:** Count subarrays whose sum is divisible by k.

**🧠 Intuition Building:**
- `sum(i, j) % k == 0` ↔ `prefix[j] % k == prefix[i] % k`.
- Count pairs of indices with equal remainders. As we scan, for each new prefix sum, add the count of previous prefixes with the same remainder.

```python
from collections import defaultdict

def subarraysDivByK(nums: list[int], k: int) -> int:
    remainder_count = defaultdict(int)
    remainder_count[0] = 1

    prefix = 0
    result = 0

    for num in nums:
        prefix = (prefix + num) % k
        if prefix < 0:
            prefix += k    # ensure non-negative remainder (matters in Java/C++; Python handles it)
        result += remainder_count[prefix]
        remainder_count[prefix] += 1

    return result
```

**⏱ Complexity:** Time O(n), Space O(k).

---

### Problem 4.5 — Continuous Subarray Sum
**LeetCode #523 | Difficulty: Medium | Patterns: Prefix Sum, Hashing**

**📌 Problem Statement:** Check if any subarray of length ≥ 2 has a sum that is a multiple of k.

**🧠 Intuition Building:**
- Same modular insight: `prefix[j] % k == prefix[i] % k` → subarray (i, j] sum divisible by k.
- Key difference from #974: need length ≥ 2, so gap `j - i > 1`. Store only the **first** occurrence of each remainder (to maximize the gap).

```python
def checkSubarraySum(nums: list[int], k: int) -> bool:
    seen = {0: -1}    # remainder -> first index
    prefix = 0

    for i, num in enumerate(nums):
        prefix += num
        if k != 0:
            prefix %= k
        if prefix in seen:
            if i - seen[prefix] > 1:   # length ≥ 2
                return True
        else:
            seen[prefix] = i    # only store first occurrence

    return False
```

**⏱ Complexity:** Time O(n), Space O(min(n, k)).

**🚨 Pitfalls:** Store only the **first** occurrence — if we update on every visit, we'd miss longer subarrays. Need gap `> 1` (not ≥ 1) for length at least 2.

---

### Problem 4.6 — Product of Array Except Self *(also Pattern 1.3 — prefix/suffix product)*

---

### 🎯 Pattern Recognition Drill — Prefix Sum

1. *"Given a 2D matrix, answer rectangle sum queries efficiently."*
   → **2D prefix sum: `prefix[i][j]` = sum of top-left rectangle. Query with inclusion-exclusion of 4 corners.**

2. *"Count subarrays with sum in range [lower, upper]."*
   → **Prefix sum + merge sort (count inversions), or sorted container with binary search.**

3. *"Range update: add v to all elements l..r; then answer point queries."*
   → **Difference array: `diff[l] += v, diff[r+1] -= v`. Prefix sum of diff gives actual values.**

4. *"Find longest subarray with at most k distinct elements."*
   → **Sliding window (not prefix sum) — maintain frequency map, shrink when distinct count exceeds k.**

---

## 8. Pattern 5: Hashing — Maps & Sets {#hashing}

**Pattern Overview:** Hash maps and sets provide O(1) average-case lookup, insertion, deletion. They convert "have I seen X?" into a constant-time operation and reduce many O(n²) problems to O(n).

**Core use cases:** Frequency counting (`Counter`/`defaultdict`), complement lookup (Two Sum), grouping by canonical key, existence checking.

**When to Use:** Track "seen" elements, reduce O(n²) brute force via lookup, group elements by derived property.

**Common Pitfalls:** Using mutable objects as dict keys (must be hashable), overcounting distinct vs total, assuming insertion order (Python 3.7+ preserves it, but don't rely on it for correctness).

**Connects to:** Sliding Window (frequency maps inside windows), Prefix Sum (hash map of prefix sums), Graphs (adjacency lists as hash maps).

---

### Problem 5.1 — Two Sum
**LeetCode #1 | Difficulty: Easy | Patterns: Hashing, Arrays**

**📌 Problem Statement:** Return indices of the two numbers summing to target. Each input has exactly one solution. Cannot use same element twice.

**🧠 Intuition Building:**
- *Brute force:* Check all pairs. O(n²).
- *Insight:* For each `x`, the needed complement `target - x` is deterministic. Store seen values in a map. Check for complement before storing current element.
- *Order matters:* Check complement THEN store. If we stored first, we might match an element with itself.

```python
def twoSum(nums: list[int], target: int) -> list[int]:
    seen = {}    # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []    # guaranteed to have a solution per problem statement
```

**⏱ Complexity:** Time O(n), Space O(n).

**🚨 Pitfalls:** Store index, not value. Checking before storing ensures we don't use the same element twice.

---

### Problem 5.2 — Group Anagrams
**LeetCode #49 | Difficulty: Medium | Patterns: Hashing, Sorting**

**📌 Problem Statement:** Group strings that are anagrams of each other. Return the groups in any order.

**🧠 Intuition Building:**
- Need a **canonical form** shared by all anagrams of a word. Two approaches:
  - Sorted string: `"eat"`, `"tea"`, `"ate"` → all sort to `"aet"`. O(m log m) per string.
  - Character frequency tuple: 26-element count array. O(m) per string — strictly better for long strings.
- Use the canonical form as the hash map key to group anagrams.

```python
from collections import defaultdict

def groupAnagrams(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)

    for s in strs:
        # Approach 1: sorted string key (simpler)
        key = tuple(sorted(s))
        # Approach 2: frequency key (faster for long strings)
        # count = [0] * 26
        # for c in s: count[ord(c) - ord('a')] += 1
        # key = tuple(count)
        groups[key].append(s)

    return list(groups.values())
```

**⏱ Complexity:** Time O(N·m log m), Space O(N·m) where N = number of strings, m = average length.

---

### Problem 5.3 — Top K Frequent Elements
**LeetCode #347 | Difficulty: Medium | Patterns: Hashing, Heap, Bucket Sort**

**📌 Problem Statement:** Return the k most frequent elements. Multiple optimal approaches exist.

**🧠 Intuition Building:**
- Count frequencies with hash map.
- Then extract top-k:
  - **Heap:** Min-heap of size k, maintaining the k largest frequencies. O(n log k).
  - **Bucket sort:** Frequency can be at most n. Create n+1 buckets indexed by frequency. Scan from high to low. O(n).

```python
def topKFrequent(nums: list[int], k: int) -> list[int]:
    count = {}
    for num in nums:
        count[num] = count.get(num, 0) + 1

    # Bucket sort approach: O(n)
    buckets = [[] for _ in range(len(nums) + 1)]
    for num, freq in count.items():
        buckets[freq].append(num)

    result = []
    for freq in range(len(buckets) - 1, 0, -1):
        for num in buckets[freq]:
            result.append(num)
            if len(result) == k:
                return result
    return result
```

**⏱ Complexity (Bucket Sort):** Time O(n), Space O(n).

---

### Problem 5.4 — Longest Consecutive Sequence *(see Problem 1.5)*

---

### Problem 5.5 — Valid Sudoku
**LeetCode #36 | Difficulty: Medium | Patterns: Hashing**

**📌 Problem Statement:** Determine if a 9×9 Sudoku board is valid (no repeats in any row, column, or 3×3 box).

**🧠 Intuition Building:**
- Use three arrays of hash sets: `rows[9]`, `cols[9]`, `boxes[9]`.
- For cell `(r, c)`, the 3×3 box index is `(r // 3) * 3 + (c // 3)`.
- For each filled cell, check all three sets. If conflict → return False. Otherwise, add to all three.

```python
def isValidSudoku(board: list[list[str]]) -> bool:
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]

    for r in range(9):
        for c in range(9):
            val = board[r][c]
            if val == '.':
                continue
            box_idx = (r // 3) * 3 + (c // 3)
            if val in rows[r] or val in cols[c] or val in boxes[box_idx]:
                return False
            rows[r].add(val)
            cols[c].add(val)
            boxes[box_idx].add(val)

    return True
```

**⏱ Complexity:** Time O(81) = O(1), Space O(1) (fixed 9×9 board).

---

### 🎯 Pattern Recognition Drill — Hashing

1. *"Count pairs with difference exactly k."*
   → **For each x, check if x+k is in set. Handle k=0 separately (need at least two occurrences).**

2. *"Find the longest subarray where all elements are distinct."*
   → **Sliding window + hash set (variant of Longest Substring Without Repeating Characters).**

3. *"Isomorphic strings: check if chars of s can be mapped bijectively to chars of t."*
   → **Two hash maps: s→t and t→s. Must check both directions (bijection, not just injection).**

4. *"Given a list of words and a pattern, find words matching the pattern structure."*
   → **Hash map from pattern char to word char and reverse. Same bijection check as isomorphic strings.**

---

## 9. Pattern 6: Binary Search {#binary-search}

**Pattern Overview:** Binary search reduces O(n) to O(log n) by exploiting **monotonicity** — the answer space has a clear "too small" / "too large" boundary.

**Two major variants:**
1. **Classic:** Search for a specific value in a sorted array
2. **Search on answer space:** Binary search on possible answer values, checking feasibility of each

**Universal template (find leftmost valid answer):**
```python
left, right = lo, hi          # inclusive bounds
while left < right:            # terminates with left == right == answer
    mid = left + (right - left) // 2
    if feasible(mid):
        right = mid            # valid — try smaller/leftward
    else:
        left = mid + 1         # invalid — move right
# left == right == answer
```

**When to Use:** Sorted array lookup, "minimum X such that condition holds," "maximum X such that condition holds," monotonically changing feasibility function.

**Common Pitfalls:** Infinite loop from `left = mid` without upper-biased mid, wrong termination (`<=` vs `<`), not verifying the feasibility function is monotonic before applying.

---

### Problem 6.1 — Binary Search
**LeetCode #704 | Difficulty: Easy | Patterns: Binary Search**

**📌 Problem Statement:** Given a sorted array and a target, return the index of target or -1 if not found.

```python
def search(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = left + (right - left) // 2    # avoids overflow
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

**🔁 Variations:** First/last occurrence — use the universal template with `feasible(mid) = nums[mid] >= target`.

---

### Problem 6.2 — Search in Rotated Sorted Array
**LeetCode #33 | Difficulty: Medium | Patterns: Binary Search**

**📌 Problem Statement:** Search for target in a sorted array that was rotated at an unknown pivot. Distinct values. O(log n) required.

**🧠 Intuition Building:**
- Even after rotation, at any `mid`, **at least one half is always sorted**.
- Determine which half is sorted (compare `nums[left]` with `nums[mid]`). Check if target falls in the sorted half. If yes, narrow to that half. If no, go to the other.

**🎯 Pattern Mapping:** "Search in rotated sorted array" → binary search using the "one half is always sorted" invariant.

```python
def search(nums: list[int], target: int) -> int:
    left, right = 0, len(nums) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if nums[mid] == target:
            return mid

        if nums[left] <= nums[mid]:    # left half is sorted
            if nums[left] <= target < nums[mid]:
                right = mid - 1        # target in sorted left half
            else:
                left = mid + 1         # target in right half
        else:                          # right half is sorted
            if nums[mid] < target <= nums[right]:
                left = mid + 1         # target in sorted right half
            else:
                right = mid - 1        # target in left half

    return -1
```

**⏱ Complexity:** Time O(log n), Space O(1).

**🔁 Variations:** With duplicates (#81) — `nums[left] == nums[mid]` breaks the invariant. Handle by `left += 1`. Worst case degrades to O(n).

---

### Problem 6.3 — Find Minimum in Rotated Sorted Array *(see Problem 1.4)*

---

### Problem 6.4 — Find Peak Element
**LeetCode #162 | Difficulty: Medium | Patterns: Binary Search**

**📌 Problem Statement:** Find a peak element (greater than both neighbors). Array boundaries are -infinity. O(log n) required.

**🧠 Intuition Building:**
- We don't search for a specific value — we search for a position with a **property**.
- If `nums[mid] > nums[mid+1]`: we're in a descending region — a peak exists at or to the left of mid (including mid).
- If `nums[mid] < nums[mid+1]`: we're in an ascending region — a peak exists to the right.

```python
def findPeakElement(nums: list[int]) -> int:
    left, right = 0, len(nums) - 1
    while left < right:
        mid = left + (right - left) // 2
        if nums[mid] > nums[mid + 1]:
            right = mid        # peak is at mid or to the left
        else:
            left = mid + 1     # peak is to the right
    return left
```

**⏱ Complexity:** Time O(log n), Space O(1).

**🚨 Pitfalls:** Using `left <= right` causes infinite loop when `left = right`. Must use `left < right` so the loop terminates with `left == right == peak`.

---

### Problem 6.5 — Koko Eating Bananas (Binary Search on Answer)
**LeetCode #875 | Difficulty: Medium | Patterns: Binary Search on Answer**

**📌 Problem Statement:** Koko can eat k bananas per hour from a pile (one pile per hour). Find the minimum eating speed k to finish all piles within h hours.

**🧠 Intuition Building:**
- The answer k lies in `[1, max(piles)]`.
- For a given speed k, total hours = `sum(ceil(pile/k))`. This is **monotonically decreasing** in k (faster = fewer hours).
- Binary search for the minimum k where `total_hours ≤ h`.
- *Paradigm shift:* We're not searching the input. We're searching the **space of possible answers**. Any "minimize X subject to condition" problem with a monotonic feasibility check → suspect binary search on answer.

**🎯 Pattern Mapping:** "Minimize X such that condition(X) holds" → binary search on the answer, define feasibility check.

```python
import math

def minEatingSpeed(piles: list[int], h: int) -> int:
    def can_finish(speed):
        return sum(math.ceil(pile / speed) for pile in piles) <= h

    left, right = 1, max(piles)
    while left < right:
        mid = left + (right - left) // 2
        if can_finish(mid):
            right = mid        # valid speed, try smaller
        else:
            left = mid + 1     # too slow, need faster
    return left
```

**⏱ Complexity:** Time O(n log(max_pile)), Space O(1).

**🔁 Same paradigm — identify feasibility function and binary search range:**
- Capacity to Ship Packages in D Days (#1011)
- Split Array Largest Sum (#410)
- Minimum Days to Make m Bouquets (#1482)
- Find Smallest Divisor Given a Threshold (#1283)

---

### Problem 6.6 — Median of Two Sorted Arrays
**LeetCode #4 | Difficulty: Hard | Patterns: Binary Search**

**📌 Problem Statement:** Find the median of two sorted arrays in O(log min(m, n)).

**🧠 Intuition Building:**
- Binary search on how many elements of the smaller array are on the "left" side of the combined partition.
- For a valid partition: `max(left_A, left_B) ≤ min(right_A, right_B)`.
- Binary search on `p1` (partition of smaller array). `p2 = (m + n + 1) // 2 - p1`.

```python
def findMedianSortedArrays(nums1: list[int], nums2: list[int]) -> float:
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1   # ensure nums1 is smaller

    m, n = len(nums1), len(nums2)
    left, right = 0, m

    while left <= right:
        p1 = (left + right) // 2
        p2 = (m + n + 1) // 2 - p1

        max_left1 = float('-inf') if p1 == 0 else nums1[p1 - 1]
        min_right1 = float('inf') if p1 == m else nums1[p1]
        max_left2 = float('-inf') if p2 == 0 else nums2[p2 - 1]
        min_right2 = float('inf') if p2 == n else nums2[p2]

        if max_left1 <= min_right2 and max_left2 <= min_right1:
            if (m + n) % 2 == 0:
                return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2
            return float(max(max_left1, max_left2))
        elif max_left1 > min_right2:
            right = p1 - 1
        else:
            left = p1 + 1

    return 0.0
```

**⏱ Complexity:** Time O(log min(m, n)), Space O(1).

**🚨 Pitfalls:** Incorrect `p2` formula; forgetting ±inf sentinels for edge partitions; not always binary searching on the smaller array.

---

### 📈 Difficulty Progression — Binary Search

| Level | What makes it harder |
|---|---|
| Easy | Classic sorted array search (704) |
| Medium | One non-obvious invariant (rotated array, peak finding); or paradigm shift to answer space search (Koko) |
| Hard | Partition logic across two arrays with multiple edge cases (Median of Two Sorted Arrays) |

---

### 🎯 Pattern Recognition Drill — Binary Search

1. *"Find the leftmost position where inserting target keeps the array sorted."*
   → **Lower bound: find first index where `nums[i] >= target`. Standard `bisect_left`.**

2. *"Minimize the maximum distance between any k of n given positions."*
   → **Binary search on the answer (the distance). Feasibility: can we choose k positions with all gaps ≥ mid?**

3. *"Find the first bad version in a version sequence 1..n."*
   → **Classic binary search on answer space: `check(mid)` = is version mid bad? Find leftmost True.**

4. *"There are n piles of coins. Each pile has k coins and each coin has a cost. Minimize total cost buying exactly m coins."*
   → **Binary search on cost threshold. Feasibility: can we buy at least m coins with coins costing ≤ mid?**

---

## 10. Pattern 7: Stack & Monotonic Stack {#stack}

**Pattern Overview:** Stacks (LIFO) handle computations that depend on future elements. The **monotonic stack** maintains sorted order, enabling O(1) amortized access to nearest greater/smaller elements.

**Classic stack:** Balanced parentheses, expression evaluation, iterative DFS simulation.

**Monotonic stack use cases:**
- Next/Previous Greater/Smaller Element
- Largest rectangle in histogram
- Stock span problem
- Trapping Rain Water (alternative approach)

**Key insight:** When processing element `x`, pop all elements that `x` "dominates" — they can never be the answer for any future query.

**When to Use:** "For each element, find the next/previous greater/smaller element," "largest area/rectangle" problems.

**Common Pitfalls:** Forgetting the sentinel (append 0 at end of histogram), confusing increasing vs decreasing stack, not processing remaining elements after the main loop.

---

### Problem 7.1 — Valid Parentheses
**LeetCode #20 | Difficulty: Easy | Patterns: Stack**

**📌 Problem Statement:** Determine if a string of brackets is valid (each opener has a matching closer in the correct order).

```python
def isValid(s: str) -> bool:
    stack = []
    matching = {')': '(', '}': '{', ']': '['}

    for char in s:
        if char in '([{':
            stack.append(char)
        elif char in ')]}':
            if not stack or stack[-1] != matching[char]:
                return False
            stack.pop()

    return len(stack) == 0
```

**⏱ Complexity:** Time O(n), Space O(n).

**🔁 Variations:** Minimum add to make valid (#921), Longest valid parentheses (#32).

---

### Problem 7.2 — Min Stack
**LeetCode #155 | Difficulty: Medium | Patterns: Stack, Design**

**📌 Problem Statement:** Design a stack supporting push, pop, top, and `getMin()` — all in O(1).

**🧠 Intuition Building:**
- A second "min stack" runs in parallel. `min_stack[i]` = minimum among all elements in `stack[0..i]`. When we push to main stack, push the new running min to min stack. When we pop, pop both.

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        current_min = min(val, self.min_stack[-1] if self.min_stack else val)
        self.min_stack.append(current_min)

    def pop(self) -> None:
        self.stack.pop()
        self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def getMin(self) -> int:
        return self.min_stack[-1]
```

**⏱ Complexity:** All operations O(1), Space O(n).

---

### Problem 7.3 — Daily Temperatures
**LeetCode #739 | Difficulty: Medium | Patterns: Monotonic Stack**

**📌 Problem Statement:** For each day, find the number of days until a warmer temperature. Return 0 if no warmer day exists.

**🧠 Intuition Building:**
- For each day, we want the **next day with higher temperature** — the classic "Next Greater Element" problem.
- Maintain a **decreasing** monotonic stack of indices. When we encounter a warmer temperature at index `i`, it's the answer for everything we pop from the stack.
- Each element is pushed and popped at most once → O(n) total.

**🎯 Pattern Mapping:** "For each element, find next element greater than it" → decreasing monotonic stack.

```python
def dailyTemperatures(temperatures: list[int]) -> list[int]:
    n = len(temperatures)
    result = [0] * n
    stack = []    # indices with decreasing temperatures

    for i, temp in enumerate(temperatures):
        while stack and temperatures[stack[-1]] < temp:
            j = stack.pop()
            result[j] = i - j    # days until warmer
        stack.append(i)

    return result
    # Remaining indices in stack: no warmer future day → stays 0
```

**⏱ Complexity:** Time O(n), Space O(n).

**🔁 Variations:** Next Greater Element I/II (#496, #503), Stock Span Problem, Online Stock Span (#901).

---

### Problem 7.4 — Largest Rectangle in Histogram
**LeetCode #84 | Difficulty: Hard | Patterns: Monotonic Stack**

**📌 Problem Statement:** Find the area of the largest rectangle that can be formed in a histogram.

**🧠 Intuition Building:**
- For each bar, the widest rectangle it can be part of extends left and right until a **shorter bar** is encountered. The monotonic stack gives us this range efficiently.
- **Increasing monotonic stack:** when bar `i` causes bar `j` (stack top) to pop because `heights[i] < heights[j]`:
  - Height of rectangle = `heights[j]`
  - Right boundary = `i` (exclusive) — bar `i` is shorter, so it stops the extension
  - Left boundary = new stack top + 1 (exclusive) — the element below `j` in the stack is shorter
  - Width = `right - left_boundary`
- Append sentinel `0` to force-flush all remaining bars at the end.

```python
def largestRectangleArea(heights: list[int]) -> int:
    stack = []    # increasing stack of indices
    max_area = 0
    heights = heights + [0]    # sentinel forces remaining bars to be processed

    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] >= h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)

    return max_area
```

**⏱ Complexity:** Time O(n), Space O(n).

**🔁 Variations:** Maximal Rectangle (#85) — apply this to each row of a 2D matrix, treating cumulative heights as histograms.

---

### Problem 7.5 — Car Fleet
**LeetCode #853 | Difficulty: Medium | Patterns: Stack, Sorting**

**📌 Problem Statement:** Cars at different positions and speeds all drive toward a target. Faster cars can't pass slower ones — they merge into fleets. Count the number of fleets arriving.

**🧠 Intuition Building:**
- Sort by position descending (closest to target first). Compute each car's time to reach target.
- Process in order. If a car's time ≤ the leading car's time (stack top), it catches up and merges (don't push). Otherwise, it's a new fleet (push).

```python
def carFleet(target: int, position: list[int], speed: list[int]) -> int:
    pairs = sorted(zip(position, speed), reverse=True)
    stack = []    # time to reach target for each fleet's lead car

    for pos, spd in pairs:
        time = (target - pos) / spd
        if not stack or time > stack[-1]:
            stack.append(time)    # new distinct fleet
        # else: this car catches up, same fleet, don't push

    return len(stack)
```

**⏱ Complexity:** Time O(n log n), Space O(n).

---

### Problem 7.6 — Evaluate Reverse Polish Notation
**LeetCode #150 | Difficulty: Medium | Patterns: Stack**

**📌 Problem Statement:** Evaluate a mathematical expression in Reverse Polish Notation (postfix notation).

```python
def evalRPN(tokens: list[str]) -> int:
    stack = []
    ops = {'+', '-', '*', '/'}

    for token in tokens:
        if token in ops:
            b, a = stack.pop(), stack.pop()    # b is second operand
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(int(a / b))    # truncate toward zero
        else:
            stack.append(int(token))

    return stack[0]
```

**⏱ Complexity:** Time O(n), Space O(n).

**🚨 Pitfalls:** Division truncates toward zero — `int(a / b)` not `a // b` (Python's `//` floors, which differs for negatives: `-7 // 2 = -4` but `int(-7/2) = -3`).

---

### 📈 Difficulty Progression — Stack

| Level | What makes it harder |
|---|---|
| Easy | Direct LIFO application (Valid Parentheses, RPN evaluation) |
| Medium | Parallel tracking (Min Stack), greedy sorting + stack logic (Car Fleet), next-greater pattern (Daily Temperatures) |
| Hard | Computing variable-width rectangles as you pop — index arithmetic requiring careful reasoning (Histogram) |

---

### 🎯 Pattern Recognition Drill — Stack

1. *"Remove k digits from a number to make the smallest possible number."*
   → **Monotonic increasing stack: pop larger digits when smaller arrives. Keep first n-k digits.**

2. *"Given a string, remove all adjacent duplicate characters repeatedly until stable."*
   → **Stack: push char if different from top; pop (remove both) if same as top.**

3. *"Decode a string like '3[a2[bc]]' → 'abcbcabcbcabcbc'."*
   → **Two stacks: one for repeat counts, one for accumulated strings. Push on '[', pop and repeat on ']'.**

4. *"Find the previous greater element for each position in an array."*
   → **Decreasing monotonic stack — process left to right. For each element, stack top is the previous greater.**

---

## 11. Pattern 8: Queue & Monotonic Queue {#queue}

**Pattern Overview:** Queues (FIFO) are fundamental for BFS and level-order processing. The **monotonic deque** extends this to O(1) amortized range maximum/minimum queries.

**When to Use:**
- BFS traversal (shortest path in unweighted graphs/grids, level-order)
- Maximum/minimum in a sliding window of size k (monotonic deque)
- Processing events in arrival order

**Connects to:** BFS (queue is the core data structure), Sliding Window (monotonic deque is the O(n) solution for window max/min — see Problem 2.4).

---

### Problem 8.1 — Number of Recent Calls
**LeetCode #933 | Difficulty: Easy | Patterns: Queue**

**📌 Problem Statement:** Count requests arriving in the last 3000ms. Requests always arrive in increasing order of time.

```python
from collections import deque

class RecentCounter:
    def __init__(self):
        self.q = deque()

    def ping(self, t: int) -> int:
        self.q.append(t)
        while self.q[0] < t - 3000:
            self.q.popleft()    # remove requests outside 3000ms window
        return len(self.q)
```

**⏱ Complexity:** Amortized O(1) per ping.

---

### Problem 8.2 — Walls and Gates (Multi-source BFS)
**LeetCode #286 | Difficulty: Medium | Patterns: BFS, Queue**

**📌 Problem Statement:** Fill each empty room with the distance to its nearest gate. Gates = 0, walls = -1, empty = INF.

**🧠 Intuition Building:**
- Multi-source BFS from **all** gates simultaneously. Each BFS level adds 1 to the distance.
- Far more efficient than running BFS from each room separately — fills all rooms in one O(m·n) pass.

```python
from collections import deque

def wallsAndGates(rooms: list[list[int]]) -> None:
    if not rooms: return
    R, C = len(rooms), len(rooms[0])
    INF = float('inf')

    q = deque()
    for r in range(R):
        for c in range(C):
            if rooms[r][c] == 0:
                q.append((r, c))    # initialize with all gates

    while q:
        r, c = q.popleft()
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < R and 0 <= nc < C and rooms[nr][nc] == INF:
                rooms[nr][nc] = rooms[r][c] + 1
                q.append((nr, nc))
```

---

### Problem 8.3 — Shortest Subarray with Sum at Least K
**LeetCode #862 | Difficulty: Hard | Patterns: Prefix Sum, Monotonic Deque**

**📌 Problem Statement:** Return the length of the shortest non-empty subarray with sum ≥ k. Array may contain negative numbers.

**🧠 Intuition Building:**
- With positive-only numbers, sliding window works. With negatives, it fails (removing an element from left might increase or decrease the sum unpredictably).
- Transform to prefix sums. Find minimum `j - i` with `prefix[j] - prefix[i] >= k`.
- Use a monotonically **increasing** deque of prefix sum indices:
  - For each new `prefix[j]`, pop from front while `prefix[j] - prefix[front] >= k` (found a valid subarray, take the shortest by popping front).
  - Maintain increasing order by popping from back while `prefix[j] <= prefix[back]` (back is useless now — j is both smaller in value AND later in position, so it dominates back).

```python
from collections import deque

def shortestSubarray(nums: list[int], k: int) -> int:
    n = len(nums)
    prefix = [0] * (n + 1)
    for i in range(n):
        prefix[i + 1] = prefix[i] + nums[i]

    result = float('inf')
    dq = deque()    # increasing deque of prefix sum indices

    for i, p in enumerate(prefix):
        # Pop from front: valid subarrays found (take shortest)
        while dq and p - prefix[dq[0]] >= k:
            result = min(result, i - dq.popleft())

        # Maintain increasing order: pop useless back elements
        while dq and p <= prefix[dq[-1]]:
            dq.pop()

        dq.append(i)

    return result if result != float('inf') else -1
```

**⏱ Complexity:** Time O(n), Space O(n).

**🚨 Pitfalls:** Cannot use simple sliding window with negatives. The deque combines prefix sum with a two-pointer-like approach through the monotonicity property.

---

### 🎯 Pattern Recognition Drill — Queue & Deque

1. *"Find the first non-repeating character in a stream."*
   → **Queue of non-repeating chars + frequency map. Pop from front when frequency > 1.**

2. *"Given a binary tree, find the rightmost node at each level."*
   → **BFS level-order — take the last node's value at each level.**

3. *"Sliding window minimum (not maximum)."*
   → **Monotonic deque storing increasing values (vs decreasing for maximum). Same algorithm, flipped comparison.**

---

## 12. Pattern 9: Linked List Patterns {#linked-list}

**Pattern Overview:** Linked lists test pointer manipulation. Key techniques: fast/slow two pointers, reversal in-place, dummy head node (eliminates head edge cases), merge sorted lists.

**When to Use:** Cycle detection, finding middle, nth from end, palindrome check, LRU Cache implementation.

**Common Pitfalls:** Losing node reference (always save `next` before overwriting it), off-by-one in fast/slow pointer gap, not handling empty list or single node.

---

### Problem 9.1 — Reverse Linked List
**LeetCode #206 | Difficulty: Easy | Patterns: Linked List**

**📌 Problem Statement:** Reverse a singly linked list. Return the new head.

```python
def reverseList(head):
    prev = None
    curr = head
    while curr:
        next_node = curr.next    # save before overwrite — critical
        curr.next = prev         # reverse pointer
        prev = curr
        curr = next_node
    return prev    # new head

# Recursive (elegant but O(n) stack space):
def reverseListRecursive(head):
    if not head or not head.next:
        return head
    new_head = reverseListRecursive(head.next)
    head.next.next = head    # make next node point back to head
    head.next = None         # break original forward link
    return new_head
```

**⏱ Complexity:** Time O(n), Space O(1) iterative / O(n) recursive.

**🔁 Variations:** Reverse between positions m and n (#92), Reverse in k-groups (#25).

---

### Problem 9.2 — Merge Two Sorted Lists
**LeetCode #21 | Difficulty: Easy | Patterns: Linked List, Two Pointers**

**📌 Problem Statement:** Merge two sorted linked lists into one sorted list.

```python
def mergeTwoLists(list1, list2):
    dummy = ListNode(0)    # dummy head eliminates edge cases
    curr = dummy

    while list1 and list2:
        if list1.val <= list2.val:
            curr.next = list1
            list1 = list1.next
        else:
            curr.next = list2
            list2 = list2.next
        curr = curr.next

    curr.next = list1 or list2    # attach remaining (one or both may be None)
    return dummy.next
```

**⏱ Complexity:** Time O(m + n), Space O(1).

---

### Problem 9.3 — Linked List Cycle Detection
**LeetCode #141, #142 | Difficulty: Easy/Medium | Patterns: Two Pointers (Floyd's)**

**📌 Problem Statement:** Detect if a linked list has a cycle. If so, return the start node of the cycle.

**🧠 Intuition Building (Floyd's Algorithm):**
- Fast (2 steps) and slow (1 step) pointers. If cycle exists, they eventually meet inside the cycle.
- **Finding cycle start:** After they meet at point `M`, reset one pointer to head. Both advance at speed 1. They meet at the cycle start.
- *Why:* Let cycle start be at distance `c` from head, meeting point be at distance `d` from cycle start, cycle length be `L`. Slow traveled `c + d`, fast traveled `c + d + L`. Since fast = 2×slow: `c + d + L = 2(c + d)` → `c = L - d`. So from head to cycle start = `c` steps = from meeting point to cycle start = `L - d` steps.

```python
def detectCycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:         # they've met inside the cycle
            slow = head          # reset one pointer to head
            while slow != fast:
                slow = slow.next
                fast = fast.next
            return slow          # they meet exactly at cycle start
    return None
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 9.4 — Merge K Sorted Lists
**LeetCode #23 | Difficulty: Hard | Patterns: Linked List, Heap**

**📌 Problem Statement:** Merge k sorted linked lists into one sorted list efficiently.

**🧠 Intuition Building:**
- Naive pairwise merge: O(kN) where N = total nodes. Too slow for large k.
- Min-heap of size k: always extract the globally minimum node, push its successor. O(N log k).

```python
import heapq

def mergeKLists(lists):
    dummy = ListNode(0)
    curr = dummy
    heap = []

    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))

    while heap:
        val, i, node = heapq.heappop(heap)
        curr.next = node
        curr = curr.next
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))

    return dummy.next
```

**Note:** `i` (list index) is a tiebreaker since `ListNode` objects are not directly comparable.

**⏱ Complexity:** Time O(N log k), Space O(k).

---

### Problem 9.5 — LRU Cache
**LeetCode #146 | Difficulty: Medium | Patterns: Linked List, HashMap, Design**

**📌 Problem Statement:** Design an O(1) LRU Cache with get and put operations.

**🧠 Intuition Building:**
- Need O(1) lookup by key → Hash map (key → node).
- Need O(1) "mark as most recently used" → Doubly linked list (move node to tail).
- Need O(1) eviction of least recently used → Remove head (LRU end).
- Sentinel head and tail nodes eliminate all edge cases in pointer manipulation.

```python
class Node:
    def __init__(self, key=0, val=0):
        self.key = key; self.val = val
        self.prev = self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {}    # key -> node
        self.head = Node(); self.tail = Node()    # LRU end ... MRU end
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _insert(self, node):    # insert before tail (MRU end)
        prev = self.tail.prev
        prev.next = node; node.prev = prev
        node.next = self.tail; self.tail.prev = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node); self._insert(node)    # move to MRU
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self._insert(node)
        self.cache[key] = node
        if len(self.cache) > self.cap:
            lru = self.head.next    # node just after sentinel head = LRU
            self._remove(lru)
            del self.cache[lru.key]
```

**⏱ Complexity:** O(1) get/put, Space O(capacity).

---

### 🎯 Pattern Recognition Drill — Linked List

1. *"Find the middle of a linked list in one pass without knowing length."*
   → **Fast/slow pointers: when fast reaches end, slow is at the middle.**

2. *"Check if a linked list is a palindrome in O(1) space."*
   → **Find middle + reverse second half + compare element by element + restore.**

3. *"Reorder list: L0→L1→...→Ln becomes L0→Ln→L1→Ln-1→..."*
   → **Find middle, reverse second half, merge two halves by alternating.**

4. *"Given a sorted linked list, remove duplicates keeping only distinct numbers."*
   → **Dummy head + track previous distinct node; skip all nodes with the duplicate value.**

---

## 13. Pattern 10: Trees — DFS & BFS {#trees}

**Pattern Overview:** Trees are recursively defined. Most problems decompose naturally into subproblems on left/right subtrees.

**Key recursion patterns:**
- **Post-order (children first):** Max depth, path sum, diameter, balance check — need child values before computing current node's answer
- **Pre-order (node first):** Serialize, path-from-root problems — process current node before recursing
- **In-order (left, node, right):** BST sorted-order operations

**When DFS vs BFS:**
- **DFS:** Depth-related (max depth, path sum), when recursion feels natural
- **BFS:** Level-order, shortest path in unweighted tree, "closest" problems

**Common Pitfalls:** Not handling `None`, confusing node value vs height, needing to return multiple values from recursion (use tuples or nonlocal), global variable accumulation vs return value propagation.

---

### Problem 10.1 — Maximum Depth of Binary Tree
**LeetCode #104 | Difficulty: Easy | Patterns: DFS, Trees**

**📌 Problem Statement:** Find the maximum depth (number of nodes from root to farthest leaf).

```python
def maxDepth(root) -> int:
    if not root:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))

# BFS alternative — count levels:
from collections import deque
def maxDepth_bfs(root) -> int:
    if not root: return 0
    q, depth = deque([root]), 0
    while q:
        for _ in range(len(q)):
            node = q.popleft()
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        depth += 1
    return depth
```

---

### Problem 10.2 — Diameter of Binary Tree
**LeetCode #543 | Difficulty: Easy | Patterns: DFS, Trees**

**📌 Problem Statement:** Find the length of the longest path between any two nodes (path doesn't need to pass through the root).

**🧠 Intuition Building:**
- The diameter **through** any node = left subtree height + right subtree height.
- We compute this for every node and track the global maximum with `nonlocal`.
- The function returns **height** to its parent, but updates **diameter** as a side effect.
- This "dual purpose" recursion pattern is essential to understand.

```python
def diameterOfBinaryTree(root) -> int:
    best = 0

    def height(node) -> int:
        nonlocal best
        if not node:
            return 0
        lh = height(node.left)
        rh = height(node.right)
        best = max(best, lh + rh)    # diameter through this node
        return 1 + max(lh, rh)       # height returned to parent

    height(root)
    return best
```

---

### Problem 10.3 — Binary Tree Level Order Traversal
**LeetCode #102 | Difficulty: Medium | Patterns: BFS, Trees**

**📌 Problem Statement:** Return the values of each level of a binary tree as a list of lists.

```python
from collections import deque

def levelOrder(root) -> list[list[int]]:
    if not root:
        return []
    result = []
    q = deque([root])

    while q:
        level_size = len(q)    # snapshot: process exactly this many nodes
        level = []
        for _ in range(level_size):
            node = q.popleft()
            level.append(node.val)
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        result.append(level)

    return result
```

**🔁 Variations:** Right Side View (#199 — last element of each level), Zigzag Level Order (#103 — alternate direction), Average of Levels (#637), Connect Next Right Pointers (#116).

---

### Problem 10.4 — Lowest Common Ancestor of Binary Tree
**LeetCode #236 | Difficulty: Medium | Patterns: DFS, Trees**

**📌 Problem Statement:** Find the lowest common ancestor (LCA) of two nodes p and q in a binary tree.

**🧠 Intuition Building:**
- If current node is null, p, or q → return it.
- Recurse on both subtrees. If both return non-null → current node is the LCA (p and q are in different subtrees).
- If only one returns non-null → both p and q are in that subtree; propagate upward.
- *Why this works:* When we return the node itself if it equals p or q, we're signaling to ancestors that we "found" one of the targets. If an ancestor sees signals from both sides, it's the LCA.

```python
def lowestCommonAncestor(root, p, q):
    if not root or root == p or root == q:
        return root
    left = lowestCommonAncestor(root.left, p, q)
    right = lowestCommonAncestor(root.right, p, q)
    if left and right:
        return root       # p and q split across subtrees
    return left or right  # both in the same subtree
```

**⏱ Complexity:** Time O(n), Space O(h).

---

### Problem 10.5 — Binary Tree Maximum Path Sum
**LeetCode #124 | Difficulty: Hard | Patterns: DFS, Trees**

**📌 Problem Statement:** Find the maximum path sum. A path can start and end at any node and doesn't need to pass through the root.

**🧠 Intuition Building:**
- Two quantities per node — this is the key insight:
  1. **Max gain returned to parent:** Best single-arm path from this node upward (only extends in one direction). Used by parent for its own calculation.
  2. **Max path through this node:** `left_gain + node.val + right_gain` (can extend both arms). Used for global max update.
- Negative gains are ignored: `max(gain, 0)` — never extend a path through a negative-sum subtree.

```python
def maxPathSum(root) -> int:
    global_max = float('-inf')

    def max_gain(node) -> int:
        nonlocal global_max
        if not node:
            return 0
        left_gain = max(max_gain(node.left), 0)     # ignore negative arms
        right_gain = max(max_gain(node.right), 0)
        global_max = max(global_max, node.val + left_gain + right_gain)
        return node.val + max(left_gain, right_gain)  # single-arm max to parent

    max_gain(root)
    return global_max
```

**⏱ Complexity:** Time O(n), Space O(h).

---

### Problem 10.6 — Serialize and Deserialize Binary Tree
**LeetCode #297 | Difficulty: Hard | Patterns: DFS, Trees, Design**

**📌 Problem Statement:** Design serialize/deserialize functions that can handle any binary tree (not just BST).

**🧠 Intuition Building:**
- Pre-order DFS with explicit null markers (`'N'`) uniquely encodes any binary tree.
- Deserialization uses the same pre-order traversal, consuming tokens with an iterator.
- The `iter()` call is essential — it maintains position across recursive calls.

```python
class Codec:
    def serialize(self, root) -> str:
        result = []
        def dfs(node):
            if not node:
                result.append('N'); return
            result.append(str(node.val))
            dfs(node.left); dfs(node.right)
        dfs(root)
        return ','.join(result)

    def deserialize(self, data: str):
        vals = iter(data.split(','))    # iter maintains position across recursive calls
        def dfs():
            val = next(vals)
            if val == 'N': return None
            node = TreeNode(int(val))
            node.left = dfs(); node.right = dfs()
            return node
        return dfs()
```

**🚨 Pitfalls:** Without `iter()`, you'd need to pass index by reference across recursive calls. Using `iter()` elegantly solves this.

---

### 📈 Difficulty Progression — Trees

| Level | What makes it harder |
|---|---|
| Easy | Single-property DFS where the return value is what you want (max depth, diameter height) |
| Medium | BFS with level-size snapshots; multi-case LCA reasoning; two-pointer on tree structure |
| Hard | Dual-purpose recursion (returning one thing, computing another — Max Path Sum); stateful design (Serialize/Deserialize) |

---

### 🎯 Pattern Recognition Drill — Trees

1. *"Check if a binary tree is height-balanced."*
   → **Post-order DFS returning (height, is_balanced). Return (-1, False) to short-circuit on unbalanced subtrees.**

2. *"Find all root-to-leaf paths with a target sum."*
   → **Pre-order DFS with path accumulation. When at leaf and remaining == 0, record path. Backtrack after recursion.**

3. *"Count nodes in a complete binary tree efficiently."*
   → **Binary search on last level. Left-path height vs right-path height tells if last level is full. O(log²n).**

4. *"Given two trees, check if one is a subtree of the other."*
   → **DFS: for each node in the larger tree, check if the smaller tree matches the subtree rooted there. Use serialize-and-compare or recursive isSameTree.**

## 14. Pattern 11: Binary Search Trees {#bst}

**Pattern Overview:** BST property: `left subtree < node < right subtree` at every node. Enables O(h) search, insert, delete. In-order traversal yields sorted sequence. Average O(log n), worst O(n) for skewed trees.

**When to Use:** Ordered operations (kth smallest, range queries, successor/predecessor), converting sorted structures to BST.

**Common Pitfalls:** Assuming balanced (could be skewed), not propagating min/max bounds in validation, boundary conditions in delete.

---

### Problem 11.1 — Validate Binary Search Tree
**LeetCode #98 | Difficulty: Medium | Patterns: BST, DFS**

**📌 Problem Statement:** Determine if a binary tree is a valid BST.

**🧠 Intuition Building:**
- *Wrong approach:* Check only that left child < node < right child. Fails for nodes deeper in the tree — a node in the right subtree of root must be > root, not just > its own parent.
- *Correct:* Pass valid range `(min_val, max_val)` recursively. Every node's value must be strictly inside this range. Left recursion tightens the upper bound; right recursion tightens the lower bound.

```python
def isValidBST(root) -> bool:
    def validate(node, min_val, max_val):
        if not node:
            return True
        if not (min_val < node.val < max_val):
            return False
        return (validate(node.left, min_val, node.val) and
                validate(node.right, node.val, max_val))
    return validate(root, float('-inf'), float('inf'))
```

**⏱ Complexity:** Time O(n), Space O(h).

---

### Problem 11.2 — Kth Smallest Element in BST
**LeetCode #230 | Difficulty: Medium | Patterns: BST, In-order Traversal**

**📌 Problem Statement:** Find the kth smallest element in a BST (k is 1-indexed).

**🧠 Intuition Building:**
- In-order traversal of BST gives elements in sorted ascending order.
- The kth element visited during in-order traversal is the kth smallest.
- Iterative in-order enables early termination — don't process the whole tree.

```python
def kthSmallest(root, k: int) -> int:
    stack = []
    curr = root
    count = 0

    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left    # go as far left as possible
        curr = stack.pop()
        count += 1
        if count == k:
            return curr.val
        curr = curr.right

    return -1
```

**⏱ Complexity:** Time O(h + k), Space O(h).

**🔁 Variations:** Optimize for frequent queries — augment each node with subtree size for O(h) queries without traversal.

---

### Problem 11.3 — Lowest Common Ancestor of BST
**LeetCode #235 | Difficulty: Medium | Patterns: BST**

**📌 Problem Statement:** Find the LCA of nodes p and q in a BST.

**🧠 Intuition Building:**
- BST property enables direct navigation — no full traversal needed.
- If both p and q are smaller than root → LCA is in left subtree.
- If both are greater → LCA is in right subtree.
- Otherwise (root is between them, or equals one of them) → root is the LCA.

```python
def lowestCommonAncestor(root, p, q):
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root    # root is between p and q, or equals one of them
```

**⏱ Complexity:** Time O(h), Space O(1) iterative.

---

### Problem 11.4 — Insert into Binary Search Tree
**LeetCode #701 | Difficulty: Medium | Patterns: BST**

**📌 Problem Statement:** Insert a value into a BST and return the root. The value doesn't exist in the BST.

```python
def insertIntoBST(root, val: int):
    if not root:
        return TreeNode(val)
    if val < root.val:
        root.left = insertIntoBST(root.left, val)
    else:
        root.right = insertIntoBST(root.right, val)
    return root
```

**🔁 Variations:** Delete from BST (#450) — three cases: leaf (remove directly), one child (replace with child), two children (replace value with in-order successor, then delete successor).

---

### Problem 11.5 — Convert Sorted Array to BST
**LeetCode #108 | Difficulty: Easy | Patterns: BST, Divide and Conquer**

**📌 Problem Statement:** Convert a sorted array to a height-balanced BST.

**🧠 Intuition Building:**
- Pick the middle element as root (ensures balance). Recursively build left subtree from left half, right subtree from right half.

```python
def sortedArrayToBST(nums: list[int]):
    if not nums:
        return None
    mid = len(nums) // 2
    root = TreeNode(nums[mid])
    root.left = sortedArrayToBST(nums[:mid])
    root.right = sortedArrayToBST(nums[mid + 1:])
    return root
```

**⏱ Complexity:** Time O(n), Space O(log n) recursion stack.

---

### 🎯 Pattern Recognition Drill — BST

1. *"Find the in-order successor of a node in a BST."*
   → **If right child exists: go to leftmost node in right subtree. Else: last ancestor where we went left.**

2. *"Given a BST and range [low, high], sum all values within range."*
   → **BST pruning: skip left subtree if root.val <= low, skip right if root.val >= high.**

3. *"Recover a BST where exactly two nodes were swapped by mistake."*
   → **In-order traversal to find the two violations (where prev > curr). Swap their values.**

---

## 15. Pattern 12: Heaps & Priority Queues {#heaps}

**Pattern Overview:** Heaps provide O(1) access to min/max and O(log n) insert/extract. Python's `heapq` is a **min-heap**; negate values to simulate max-heap.

**When to Use:** Top-K problems, merging sorted streams, median in a data stream, task scheduling, Dijkstra's algorithm.

**Common Pitfalls:** Forgetting to negate for max-heap, lazy deletion (leaving stale entries — check validity when popping), heap comparison errors for tuples with non-comparable objects.

---

### Problem 12.1 — Kth Largest Element in Array
**LeetCode #215 | Difficulty: Medium | Patterns: Heap, Quickselect**

**📌 Problem Statement:** Find the kth largest element in an unsorted array.

**🧠 Intuition Building:**
- *Sorting:* O(n log n). Works but suboptimal.
- *Min-heap of size k:* Maintain only the k largest elements seen. Heap top = kth largest. O(n log k).
- *Quickselect:* Partition like QuickSort. Recurse only on the half containing kth element. O(n) average, O(n²) worst.

```python
import heapq

def findKthLargest(nums: list[int], k: int) -> int:
    heap = []
    for num in nums:
        heapq.heappush(heap, num)
        if len(heap) > k:
            heapq.heappop(heap)    # evict smallest; heap now has exactly k largest
    return heap[0]    # smallest of the k largest = kth largest
```

**⏱ Complexity:** Time O(n log k), Space O(k).

---

### Problem 12.2 — K Closest Points to Origin
**LeetCode #973 | Difficulty: Medium | Patterns: Heap**

**📌 Problem Statement:** Find the k closest points to the origin. Use squared Euclidean distance (no sqrt needed).

```python
import heapq

def kClosest(points: list[list[int]], k: int) -> list[list[int]]:
    heap = []    # max-heap of size k (negate distance)
    for x, y in points:
        dist = x * x + y * y
        heapq.heappush(heap, (-dist, x, y))
        if len(heap) > k:
            heapq.heappop(heap)    # evict farthest point
    return [[x, y] for _, x, y in heap]
```

**⏱ Complexity:** Time O(n log k), Space O(k).

---

### Problem 12.3 — Find Median from Data Stream
**LeetCode #295 | Difficulty: Hard | Patterns: Two Heaps, Design**

**📌 Problem Statement:** Design a data structure supporting addNum and findMedian, both efficiently.

**🧠 Intuition Building:**
- Two heaps: **max-heap** (negated in Python) for the lower half, **min-heap** for the upper half.
- Invariant: every element in lower half ≤ every element in upper half. Sizes differ by at most 1.
- Median: if equal sizes → average of two tops; if lower half larger → lower half top.
- *Why heaps?* We need O(1) access to the largest element of the lower half and smallest of the upper half — exactly what heap tops provide.

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []    # max-heap (negated) — lower half
        self.large = []    # min-heap — upper half

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)    # always push to lower half first

        # Ensure max of lower ≤ min of upper
        if self.large and -self.small[0] > self.large[0]:
            heapq.heappush(self.large, -heapq.heappop(self.small))

        # Balance sizes: lower can be at most 1 larger
        if len(self.small) > len(self.large) + 1:
            heapq.heappush(self.large, -heapq.heappop(self.small))
        elif len(self.large) > len(self.small):
            heapq.heappush(self.small, -heapq.heappop(self.large))

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2
```

**⏱ Complexity:** Add O(log n), Find O(1).

---

### Problem 12.4 — Task Scheduler
**LeetCode #621 | Difficulty: Medium | Patterns: Heap, Greedy**

**📌 Problem Statement:** Schedule tasks with cooldown period n between same-type tasks. Minimize total time (can insert idle cycles).

**🧠 Intuition Building:**
- Greedy: always schedule the most frequent remaining task. If that task is in cooldown, insert idle.
- Use max-heap for frequency. Use a cooldown queue tracking (remaining_count, available_at_time).

```python
import heapq
from collections import Counter, deque

def leastInterval(tasks: list[str], n: int) -> int:
    count = Counter(tasks)
    max_heap = [-c for c in count.values()]
    heapq.heapify(max_heap)

    cooldown_q = deque()    # (negative_count, available_at_time)
    time = 0

    while max_heap or cooldown_q:
        time += 1
        if max_heap:
            freq = heapq.heappop(max_heap) + 1    # run this task (freq is negative)
            if freq < 0:
                cooldown_q.append((freq, time + n))

        if cooldown_q and cooldown_q[0][1] == time:
            heapq.heappush(max_heap, cooldown_q.popleft()[0])

    return time
```

**⏱ Complexity:** Time O(N log N), Space O(N).

---

### Problem 12.5 — Meeting Rooms II
**LeetCode #253 | Difficulty: Medium | Patterns: Heap, Intervals**

**📌 Problem Statement:** Find the minimum number of meeting rooms required for all meetings.

**🧠 Intuition Building:**
- Sort meetings by start time. Process each meeting:
  - If the earliest-ending ongoing meeting finishes before this one starts → reuse that room (pop min end, push new end).
  - Otherwise → allocate a new room (just push new end).
- Min-heap of end times efficiently tracks when each room becomes free.

```python
import heapq

def minMeetingRooms(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda x: x[0])
    heap = []    # min-heap of end times (one entry per active room)

    for start, end in intervals:
        if heap and heap[0] <= start:
            heapq.heapreplace(heap, end)    # reuse room: replace earliest end
        else:
            heapq.heappush(heap, end)       # new room needed

    return len(heap)
```

**⏱ Complexity:** Time O(n log n), Space O(n).

---

### 🎯 Pattern Recognition Drill — Heaps

1. *"Merge k sorted arrays."*
   → **Min-heap initialized with first element of each array (value, array_idx, element_idx). Pop min, push next from same array. O(N log k).**

2. *"Find the kth smallest element in a sorted matrix."*
   → **Min-heap expanding from top-left (BFS-like). Pop k times. O(k log k).**

3. *"Reorganize a string so no two adjacent characters are the same."*
   → **Max-heap of (frequency, char). Alternate: pop most frequent, append, decrement, push back. Fail if top > ceil(n/2).**

---

## 16. Pattern 13: Intervals & Sweep Line {#intervals}

**Pattern Overview:** Interval problems involve ranges `[start, end]`. Core operations: merge overlapping intervals, find gaps, count simultaneous overlaps at any point.

**When to Use:** Calendar problems, scheduling, range coverage, meeting rooms.

**Common Pitfalls:** Not sorting by start time first, off-by-one for boundary conditions (open vs closed intervals), adjacent intervals treated as overlapping or non-overlapping incorrectly.

---

### Problem 13.1 — Merge Intervals
**LeetCode #56 | Difficulty: Medium | Patterns: Intervals, Sorting**

**📌 Problem Statement:** Merge all overlapping intervals.

```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]

    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)    # extend
        else:
            merged.append([start, end])                # new interval

    return merged
```

**⏱ Complexity:** Time O(n log n), Space O(n).

---

### Problem 13.2 — Insert Interval
**LeetCode #57 | Difficulty: Medium | Patterns: Intervals**

**📌 Problem Statement:** Insert a new interval into a sorted non-overlapping list, merging as needed.

**🧠 Intuition Building:** Three phases: add all intervals ending before new starts, merge all overlapping, add all remaining.

```python
def insert(intervals: list[list[int]], new: list[int]) -> list[list[int]]:
    result = []
    i = 0

    # Phase 1: all intervals ending before new starts
    while i < len(intervals) and intervals[i][1] < new[0]:
        result.append(intervals[i]); i += 1

    # Phase 2: merge all overlapping
    while i < len(intervals) and intervals[i][0] <= new[1]:
        new[0] = min(new[0], intervals[i][0])
        new[1] = max(new[1], intervals[i][1])
        i += 1
    result.append(new)

    # Phase 3: remaining
    while i < len(intervals):
        result.append(intervals[i]); i += 1

    return result
```

**⏱ Complexity:** Time O(n), Space O(n).

---

### Problem 13.3 — Non-Overlapping Intervals
**LeetCode #435 | Difficulty: Medium | Patterns: Intervals, Greedy**

**📌 Problem Statement:** Find the minimum number of intervals to remove to make the rest non-overlapping.

**🧠 Intuition Building:**
- Greedy Activity Selection: sort by **end time**. Keep the interval that ends earliest (leaves most room for future intervals). On overlap, remove the interval that ends later — that's the current one (since we sorted by end).

```python
def eraseOverlapIntervals(intervals: list[list[int]]) -> int:
    intervals.sort(key=lambda x: x[1])    # sort by end time
    removed = 0
    prev_end = float('-inf')

    for start, end in intervals:
        if start >= prev_end:
            prev_end = end    # keep this interval
        else:
            removed += 1      # overlap: remove current (ends later due to sort)

    return removed
```

**⏱ Complexity:** Time O(n log n), Space O(1).

---

### Problem 13.4 — Minimum Arrows to Burst Balloons
**LeetCode #452 | Difficulty: Medium | Patterns: Intervals, Greedy**

**📌 Problem Statement:** Find the minimum number of vertical arrows to burst all balloons (intervals on a number line).

**🧠 Intuition Building:**
- Sort by end. Shoot at the end of the first unbursted balloon. All balloons overlapping this position are also burst.
- Structurally identical to counting non-overlapping intervals — each "group" needs exactly one arrow.

```python
def findMinArrowShots(points: list[list[int]]) -> int:
    points.sort(key=lambda x: x[1])
    arrows = 1
    arrow_pos = points[0][1]

    for start, end in points[1:]:
        if start > arrow_pos:       # balloon not burst by current arrow
            arrows += 1
            arrow_pos = end         # shoot at this balloon's end
    
    return arrows
```

**⏱ Complexity:** Time O(n log n), Space O(1).

---

### Problem 13.5 — Meeting Rooms II *(see Problem 12.5 — heap-based approach)*

---

### 🎯 Pattern Recognition Drill — Intervals

1. *"Check if a person can attend all meetings."*
   → **Sort by start. Check if any start < previous end (conflict). O(n log n).**

2. *"Find the total covered length after merging intervals."*
   → **Merge all intervals, sum (end - start) for each merged interval.**

3. *"Count maximum simultaneous overlapping intervals (e.g., maximum concurrent meetings)."*
   → **Events approach: for each interval, create a +1 event at start and -1 at end. Sort events. Scan and track running max.**

---

## 17. Pattern 14: Greedy Algorithms {#greedy}

**Pattern Overview:** Make the locally optimal choice at each step, claiming it leads to the globally optimal solution. The challenge is **proving** the greedy choice is correct — this is what separates greedy from arbitrary heuristics.

**When to Use:** Interval scheduling, jump games, gas station, minimum platforms, Huffman coding.

**Greedy vs DP distinction:** If making the greedy choice doesn't negatively affect subproblems (no "recombination" needed) → Greedy. If the optimal choice at each step depends on future states → DP.

---

### Problem 14.1 — Jump Game
**LeetCode #55 | Difficulty: Medium | Patterns: Greedy**

**📌 Problem Statement:** Can you reach the last index? `nums[i]` is the max jump from position i.

**🧠 Intuition Building:**
- Track the furthest index reachable at any point. If current position exceeds max_reach → unreachable.

```python
def canJump(nums: list[int]) -> bool:
    max_reach = 0
    for i, jump in enumerate(nums):
        if i > max_reach:
            return False        # stuck — can't reach position i
        max_reach = max(max_reach, i + jump)
    return True
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 14.2 — Jump Game II
**LeetCode #45 | Difficulty: Medium | Patterns: Greedy**

**📌 Problem Statement:** Find the minimum number of jumps to reach the last index.

**🧠 Intuition Building:**
- BFS-style greedy: treat each "jump" as a BFS level. For the current level's range, find the maximum reachable position. When we exhaust the current level, take one more jump.

```python
def jump(nums: list[int]) -> int:
    jumps = 0
    current_end = 0    # end of current jump's range
    farthest = 0       # farthest reachable within current range

    for i in range(len(nums) - 1):    # don't need to jump from last position
        farthest = max(farthest, i + nums[i])
        if i == current_end:          # current jump range exhausted
            jumps += 1
            current_end = farthest

    return jumps
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 14.3 — Gas Station
**LeetCode #134 | Difficulty: Medium | Patterns: Greedy**

**📌 Problem Statement:** Find the starting gas station to complete a circuit. Return -1 if impossible.

**🧠 Intuition Building:**
- If total gas < total cost, no solution exists.
- Otherwise, exactly one valid starting point exists. Greedy: if the tank goes negative at station `f`, reset the start to `f+1`.
- *Why?* If starting at `s` makes tank go negative at `f`, any station `s'` between `s` and `f` also fails — it would skip the initial positive segment from `s` to `s'` and still face the same deficit at `f`.

```python
def canCompleteCircuit(gas: list[int], cost: list[int]) -> int:
    if sum(gas) < sum(cost):
        return -1

    tank = 0
    start = 0
    for i in range(len(gas)):
        tank += gas[i] - cost[i]
        if tank < 0:
            tank = 0
            start = i + 1    # restart from next station

    return start
```

**⏱ Complexity:** Time O(n), Space O(1).

---

### Problem 14.4 — Partition Labels
**LeetCode #763 | Difficulty: Medium | Patterns: Greedy**

**📌 Problem Statement:** Partition a string into maximum number of parts where each character appears in at most one part. Return part sizes.

**🧠 Intuition Building:**
- For each character, record its last occurrence. Greedily extend the current partition boundary to the last occurrence of every character seen. When current index reaches the boundary, close the partition.

```python
def partitionLabels(s: str) -> list[int]:
    last = {c: i for i, c in enumerate(s)}    # last occurrence of each char

    result = []
    start = end = 0

    for i, c in enumerate(s):
        end = max(end, last[c])       # extend to last occurrence of c
        if i == end:                  # reached partition boundary
            result.append(end - start + 1)
            start = i + 1

    return result
```

**⏱ Complexity:** Time O(n), Space O(1) (26 chars).

---

### Problem 14.5 — Hand of Straights
**LeetCode #846 | Difficulty: Medium | Patterns: Greedy, Hashing**

**📌 Problem Statement:** Can the hand be rearranged into groups of W consecutive cards?

```python
from collections import Counter

def isNStraightHand(hand: list[int], groupSize: int) -> bool:
    if len(hand) % groupSize != 0:
        return False

    count = Counter(hand)

    for card in sorted(count):       # process from smallest card
        if count[card] > 0:
            freq = count[card]
            for i in range(groupSize):
                if count[card + i] < freq:
                    return False     # can't complete the group
                count[card + i] -= freq

    return True
```

**⏱ Complexity:** Time O(n log n), Space O(n).

---

### 🎯 Pattern Recognition Drill — Greedy

1. *"Assign cookies to children: each child needs minimum size, each cookie satisfies at most one child. Maximize fed children."*
   → **Sort both. Two pointers: give smallest sufficient cookie to each child.**

2. *"Given intervals, find minimum number of points that 'stab' all intervals."*
   → **Activity Selection: sort by end. Shoot at first interval's end. Count shots.**

3. *"Minimum number of platforms needed for trains (given arrival and departure times)."*
   → **Events approach, or sort arrivals and departures, two-pointer scan. Same as Meeting Rooms II.**

---

## 18. Pattern 15: Backtracking {#backtracking}

**Pattern Overview:** Backtracking explores all candidate solutions, pruning paths that cannot lead to valid answers. It's DFS on a **decision tree** where choices are made and undone.

**Universal template:**
```python
def backtrack(state, choices):
    if is_complete(state):
        result.append(state[:])   # deep copy
        return
    for choice in choices:
        if is_valid(state, choice):
            apply(state, choice)
            backtrack(state, next_choices)
            undo(state, choice)    # backtrack: undo the choice
```

**When to Use:** Generate all subsets/permutations/combinations, constraint satisfaction (N-Queens, Sudoku), path finding with constraints on visited nodes.

**Common Pitfalls:** Not deep-copying when adding to results, forgetting to undo choices (every apply must have a matching undo), insufficient pruning causing TLE.

---

### Problem 15.1 — Subsets
**LeetCode #78 | Difficulty: Medium | Patterns: Backtracking**

**📌 Problem Statement:** Return all possible subsets (the power set) of a set of distinct integers.

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []

    def backtrack(start, current):
        result.append(current[:])    # every intermediate state is a valid subset
        for i in range(start, len(nums)):
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()            # undo

    backtrack(0, [])
    return result
```

**⏱ Complexity:** Time O(n × 2ⁿ) — 2ⁿ subsets, each copied in O(n). Space O(n) recursion depth.

---

### Problem 15.2 — Combination Sum
**LeetCode #39 | Difficulty: Medium | Patterns: Backtracking**

**📌 Problem Statement:** Find all combinations summing to target. Numbers can be reused unlimited times.

```python
def combinationSum(candidates: list[int], target: int) -> list[list[int]]:
    result = []
    candidates.sort()

    def backtrack(start, current, remaining):
        if remaining == 0:
            result.append(current[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > remaining:
                break    # sorted: larger candidates can't help
            current.append(candidates[i])
            backtrack(i, current, remaining - candidates[i])    # i not i+1 (allow reuse)
            current.pop()

    backtrack(0, [], target)
    return result
```

**⏱ Complexity:** Time O(n^(t/m)) where t = target, m = minimum candidate. Space O(t/m) recursion depth.

---

### Problem 15.3 — Permutations
**LeetCode #46 | Difficulty: Medium | Patterns: Backtracking**

**📌 Problem Statement:** Return all possible permutations of distinct integers.

```python
def permute(nums: list[int]) -> list[list[int]]:
    result = []
    used = [False] * len(nums)

    def backtrack(current):
        if len(current) == len(nums):
            result.append(current[:])
            return
        for i, num in enumerate(nums):
            if not used[i]:
                used[i] = True
                current.append(num)
                backtrack(current)
                current.pop()
                used[i] = False

    backtrack([])
    return result
```

**⏱ Complexity:** Time O(n!), Space O(n).

---

### Problem 15.4 — Word Search
**LeetCode #79 | Difficulty: Medium | Patterns: Backtracking, DFS**

**📌 Problem Statement:** Given a 2D board, find if a word exists by following adjacent cells (no revisiting).

```python
def exist(board: list[list[str]], word: str) -> bool:
    rows, cols = len(board), len(board[0])

    def dfs(r, c, idx):
        if idx == len(word):
            return True
        if r < 0 or r >= rows or c < 0 or c >= cols or board[r][c] != word[idx]:
            return False

        temp = board[r][c]
        board[r][c] = '#'    # mark as visited in-place

        found = (dfs(r+1, c, idx+1) or dfs(r-1, c, idx+1) or
                 dfs(r, c+1, idx+1) or dfs(r, c-1, idx+1))

        board[r][c] = temp   # restore (backtrack)
        return found

    for r in range(rows):
        for c in range(cols):
            if dfs(r, c, 0):
                return True
    return False
```

**⏱ Complexity:** Time O(m·n·4^L) where L = word length, Space O(L) recursion.

---

### Problem 15.5 — N-Queens
**LeetCode #51 | Difficulty: Hard | Patterns: Backtracking**

**📌 Problem Statement:** Place n queens on n×n board so no two attack each other. Return all solutions as board representations.

**🧠 Intuition Building:**
- One queen per row. Track occupied: columns, diagonals (top-left to bottom-right: `r - c` constant), anti-diagonals (top-right to bottom-left: `r + c` constant).
- Using sets for O(1) conflict checking dramatically speeds up over checking the board.

```python
def solveNQueens(n: int) -> list[list[str]]:
    result = []
    cols = set()
    diag1 = set()    # r - c
    diag2 = set()    # r + c

    board = [['.'] * n for _ in range(n)]

    def backtrack(row):
        if row == n:
            result.append([''.join(r) for r in board])
            return
        for col in range(n):
            if col in cols or (row - col) in diag1 or (row + col) in diag2:
                continue
            cols.add(col); diag1.add(row - col); diag2.add(row + col)
            board[row][col] = 'Q'
            backtrack(row + 1)
            board[row][col] = '.'
            cols.remove(col); diag1.remove(row - col); diag2.remove(row + col)

    backtrack(0)
    return result
```

**⏱ Complexity:** Time O(n!), Space O(n²).

---

### 📈 Difficulty Progression — Backtracking

| Level | Complexity driver |
|---|---|
| Medium | Simple decision tree: include/exclude each element (Subsets), choose/skip candidates (Combination Sum) |
| Medium | All orderings with used-array tracking (Permutations), grid traversal with in-place marking (Word Search) |
| Hard | Complex multi-dimensional constraint tracking (N-Queens), heavy pruning required to avoid TLE |

---

### 🎯 Pattern Recognition Drill — Backtracking

1. *"Generate all valid IP addresses from a string of digits."*
   → **Backtracking with exactly 4 segments, each 1-3 digits, 0-255, no leading zeros.**

2. *"Find all paths from root to leaf with target sum."*
   → **Pre-order DFS with path tracking. Add to path, recurse, pop (backtrack).**

3. *"Generate all valid combinations of n pairs of parentheses."*
   → **Track open and close counts. Add '(' if open < n; add ')' if close < open. Complete when close == n.**

---

## 19. Pattern 16: Graphs — BFS & DFS {#graphs-bfs-dfs}

**Pattern Overview:** Graphs generalize trees. BFS finds shortest paths in unweighted graphs. DFS explores deep paths, detects cycles, finds connected components.

**Key rule: Always maintain a `visited` set** to avoid infinite loops in cyclic graphs.

**Cycle detection in directed graphs:** Use 3-state coloring (0=unvisited, 1=in-progress, 2=done). A back edge (edge to in-progress node) = cycle.

**When to Use:**
- Connected components, island counting → DFS or BFS
- Shortest path in unweighted graph/grid → BFS
- Cycle detection → DFS with state coloring

---

### Problem 16.1 — Number of Islands
**LeetCode #200 | Difficulty: Medium | Patterns: Graph DFS/BFS**

**📌 Problem Statement:** Count the number of islands in a 2D grid ('1' = land, '0' = water).

```python
def numIslands(grid: list[list[str]]) -> int:
    if not grid: return 0
    rows, cols = len(grid), len(grid[0])

    def dfs(r, c):
        if r < 0 or c < 0 or r >= rows or c >= cols or grid[r][c] != '1':
            return
        grid[r][c] = '0'    # mark visited by sinking (modifying input)
        dfs(r+1, c); dfs(r-1, c); dfs(r, c+1); dfs(r, c-1)

    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1

    return count
```

**⏱ Complexity:** Time O(m·n), Space O(m·n) for recursion stack.

**🔁 Variations:** Max Area of Island (#695), Surrounded Regions (#130), Pacific Atlantic Water Flow (#417).

---

### Problem 16.2 — Pacific Atlantic Water Flow
**LeetCode #417 | Difficulty: Medium | Patterns: Graph BFS/DFS**

**📌 Problem Statement:** Find cells where water can flow to both the Pacific (top/left borders) and Atlantic (bottom/right borders) oceans.

**🧠 Intuition Building:**
- Instead of simulating flow from each cell (expensive: would try all n² cells), reverse the direction: BFS **from** each ocean's border cells **inward**, only moving to cells with equal or higher elevation.
- Cells reachable from both oceans = the answer.

```python
from collections import deque

def pacificAtlantic(heights: list[list[int]]) -> list[list[int]]:
    if not heights: return []
    R, C = len(heights), len(heights[0])

    def bfs(starts):
        visited = set(starts)
        q = deque(starts)
        while q:
            r, c = q.popleft()
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                nr, nc = r + dr, c + dc
                if 0 <= nr < R and 0 <= nc < C and (nr,nc) not in visited and heights[nr][nc] >= heights[r][c]:
                    visited.add((nr, nc))
                    q.append((nr, nc))
        return visited

    pacific_starts = [(0, c) for c in range(C)] + [(r, 0) for r in range(1, R)]
    atlantic_starts = [(R-1, c) for c in range(C)] + [(r, C-1) for r in range(R-1)]

    return list(bfs(pacific_starts) & bfs(atlantic_starts))
```

---

### Problem 16.3 — Rotting Oranges
**LeetCode #994 | Difficulty: Medium | Patterns: Multi-source BFS**

**📌 Problem Statement:** Each minute, fresh oranges adjacent to rotten ones become rotten. Return minimum time to rot all, or -1 if impossible.

```python
from collections import deque

def orangesRotting(grid: list[list[int]]) -> int:
    R, C = len(grid), len(grid[0])
    q = deque()
    fresh = 0

    for r in range(R):
        for c in range(C):
            if grid[r][c] == 2:
                q.append((r, c, 0))
            elif grid[r][c] == 1:
                fresh += 1

    time = 0
    while q:
        r, c, t = q.popleft()
        time = max(time, t)
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < R and 0 <= nc < C and grid[nr][nc] == 1:
                grid[nr][nc] = 2
                fresh -= 1
                q.append((nr, nc, t + 1))

    return time if fresh == 0 else -1
```

---

### Problem 16.4 — Course Schedule (Cycle Detection)
**LeetCode #207 | Difficulty: Medium | Patterns: Topological Sort, DFS Cycle Detection**

```python
from collections import deque

def canFinish(numCourses: int, prerequisites: list[list[int]]) -> bool:
    graph = [[] for _ in range(numCourses)]
    in_degree = [0] * numCourses
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    q = deque([i for i in range(numCourses) if in_degree[i] == 0])
    processed = 0
    while q:
        node = q.popleft()
        processed += 1
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                q.append(neighbor)

    return processed == numCourses
```

---

### Problem 16.5 — Word Ladder
**LeetCode #127 | Difficulty: Hard | Patterns: BFS, Graph**

**📌 Problem Statement:** Find the minimum transformation steps from beginWord to endWord, changing one letter at a time, using only dictionary words.

```python
from collections import deque

def ladderLength(beginWord: str, endWord: str, wordList: list[str]) -> int:
    word_set = set(wordList)
    if endWord not in word_set: return 0

    q = deque([(beginWord, 1)])
    visited = {beginWord}

    while q:
        word, steps = q.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                new_word = word[:i] + c + word[i+1:]
                if new_word == endWord: return steps + 1
                if new_word in word_set and new_word not in visited:
                    visited.add(new_word)
                    q.append((new_word, steps + 1))
    return 0
```

**⏱ Complexity:** Time O(M²·N) where M = word length, N = wordList size.

---

### 🎯 Pattern Recognition Drill — Graph BFS/DFS

1. *"Find shortest path in unweighted grid with obstacles."*
   → **BFS from source. First time you reach destination = shortest path. Mark visited immediately on enqueue (not dequeue) to avoid re-adding.**

2. *"Count connected components in undirected graph."*
   → **DFS/BFS from each unvisited node, mark all reachable nodes visited. Count DFS/BFS calls.**

3. *"Given a directed graph, find all nodes from which you can reach a 'terminal' node."*
   → **Reverse all edges. BFS/DFS from all terminal nodes on the reversed graph.**

---

## 20. Pattern 17: Graphs — Topological Sort {#topo-sort}

**Pattern Overview:** Topological sort orders vertices in a DAG such that for every edge u→v, u comes before v. Only possible if no cycle exists.

**Two algorithms:**
1. **Kahn's (BFS):** Start with in-degree-0 nodes. Process them, reduce neighbors' in-degrees. Cycle detected if fewer than n nodes processed.
2. **DFS post-order:** Add node to result after all successors processed. Reverse gives topo order. Cycle = back edge (node in visiting state).

---

### Problem 17.1 — Course Schedule (see Problem 16.4)

### Problem 17.2 — Course Schedule II
**LeetCode #210 | Difficulty: Medium | Patterns: Topological Sort, DFS**

**📌 Problem Statement:** Return a valid course ordering, or empty if impossible.

```python
def findOrder(numCourses: int, prerequisites: list[list[int]]) -> list[int]:
    graph = [[] for _ in range(numCourses)]
    for course, prereq in prerequisites:
        graph[prereq].append(course)

    state = [0] * numCourses    # 0=unvisited, 1=visiting, 2=done
    order = []

    def dfs(node) -> bool:
        if state[node] == 1: return False    # cycle detected
        if state[node] == 2: return True     # already processed
        state[node] = 1
        for neighbor in graph[node]:
            if not dfs(neighbor): return False
        state[node] = 2
        order.append(node)    # post-order: append after all successors
        return True

    for i in range(numCourses):
        if not dfs(i): return []

    return order[::-1]    # reverse post-order = topological order
```

---

### Problem 17.3 — Alien Dictionary
**LeetCode #269 | Difficulty: Hard | Patterns: Topological Sort, Graph Building**

**📌 Problem Statement:** Words from an alien language are given in sorted order. Recover the character ordering.

```python
from collections import defaultdict, deque

def alienOrder(words: list[str]) -> str:
    in_degree = {c: 0 for word in words for c in word}
    graph = defaultdict(set)

    for i in range(len(words) - 1):
        w1, w2 = words[i], words[i+1]
        min_len = min(len(w1), len(w2))
        if len(w1) > len(w2) and w1[:min_len] == w2[:min_len]:
            return ""    # invalid: longer word is prefix of shorter
        for j in range(min_len):
            if w1[j] != w2[j]:
                if w2[j] not in graph[w1[j]]:
                    graph[w1[j]].add(w2[j])
                    in_degree[w2[j]] += 1
                break

    q = deque([c for c in in_degree if in_degree[c] == 0])
    result = []
    while q:
        c = q.popleft()
        result.append(c)
        for neighbor in graph[c]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                q.append(neighbor)

    return ''.join(result) if len(result) == len(in_degree) else ""
```

---

## 21. Pattern 18: Graphs — Union Find {#union-find}

**Pattern Overview:** Union-Find (DSU) tracks connected components with near-O(1) operations via path compression + union by rank.

**Template:**
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])    # path compression
        return self.parent[x]

    def union(self, x, y) -> bool:
        px, py = self.find(x), self.find(y)
        if px == py: return False    # already connected
        if self.rank[px] < self.rank[py]: px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]: self.rank[px] += 1
        return True
```

---

### Problem 18.1 — Number of Provinces
**LeetCode #547 | Difficulty: Medium | Patterns: Union Find**

**📌 Problem Statement:** Count connected components in a graph given as an adjacency matrix.

```python
def findCircleNum(isConnected: list[list[int]]) -> int:
    n = len(isConnected)
    uf = UnionFind(n)
    components = n

    for i in range(n):
        for j in range(i + 1, n):
            if isConnected[i][j] and uf.union(i, j):
                components -= 1

    return components
```

---

### Problem 18.2 — Redundant Connection
**LeetCode #684 | Difficulty: Medium | Patterns: Union Find**

**📌 Problem Statement:** Find the edge that creates a cycle when added to a tree.

```python
def findRedundantConnection(edges: list[list[int]]) -> list[int]:
    uf = UnionFind(len(edges) + 1)
    for u, v in edges:
        if not uf.union(u, v):
            return [u, v]    # this edge connects already-connected nodes
    return []
```

---

### Problem 18.3 — Accounts Merge
**LeetCode #721 | Difficulty: Medium | Patterns: Union Find, Hashing**

**📌 Problem Statement:** Merge accounts sharing common emails.

```python
from collections import defaultdict

def accountsMerge(accounts: list[list[str]]) -> list[list[str]]:
    uf = UnionFind(len(accounts))
    email_to_id = {}

    for i, account in enumerate(accounts):
        for email in account[1:]:
            if email in email_to_id:
                uf.union(i, email_to_id[email])
            else:
                email_to_id[email] = i

    id_to_emails = defaultdict(set)
    for email, i in email_to_id.items():
        id_to_emails[uf.find(i)].add(email)

    result = []
    for i, emails in id_to_emails.items():
        result.append([accounts[i][0]] + sorted(emails))
    return result
```

---

## 22. Pattern 19: Graphs — Shortest Path {#shortest-path}

**Pattern Overview:**
- **BFS:** Unweighted graphs — O(V + E)
- **Dijkstra:** Weighted non-negative edges — O((V + E) log V)
- **Bellman-Ford:** Weighted with negative edges — O(VE)

---

### Problem 19.1 — Network Delay Time (Dijkstra)
**LeetCode #743 | Difficulty: Medium | Patterns: Dijkstra, Heap**

```python
import heapq
from collections import defaultdict

def networkDelayTime(times: list[list[int]], n: int, k: int) -> int:
    graph = defaultdict(list)
    for u, v, w in times:
        graph[u].append((v, w))

    dist = [float('inf')] * (n + 1)
    dist[k] = 0
    heap = [(0, k)]

    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]: continue    # stale entry
        for neighbor, w in graph[node]:
            if d + w < dist[neighbor]:
                dist[neighbor] = d + w
                heapq.heappush(heap, (dist[neighbor], neighbor))

    max_dist = max(dist[1:])
    return max_dist if max_dist < float('inf') else -1
```

---

### Problem 19.2 — Cheapest Flights Within K Stops (Bellman-Ford)
**LeetCode #787 | Difficulty: Medium | Patterns: Bellman-Ford, DP**

```python
def findCheapestPrice(n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
    dist = [float('inf')] * n
    dist[src] = 0

    for _ in range(k + 1):
        new_dist = dist[:]    # snapshot prevents using updates from this iteration
        for u, v, w in flights:
            if dist[u] != float('inf') and dist[u] + w < new_dist[v]:
                new_dist[v] = dist[u] + w
        dist = new_dist

    return dist[dst] if dist[dst] != float('inf') else -1
```

**⏱ Complexity:** Time O(k·E), Space O(V).

---

### 🎯 Pattern Recognition Drill — Shortest Path

1. *"Shortest path in a grid where each cell has a cost."*
   → **Dijkstra: treat each cell as a node, edges to 4 neighbors with their costs.**

2. *"Find shortest path that visits all required nodes."*
   → **Bitmask DP + BFS/Dijkstra. State = (current_node, visited_mask).**

3. *"Does a path from source to destination exist with edge weights ≤ limit?"*
   → **BFS/DFS ignoring edges with weight > limit. Or binary search on limit + connectivity check.**

---

## 23. Pattern 20: Dynamic Programming — 1D {#dp-1d}

**Pattern Overview:** Build solutions bottom-up. `dp[i]` depends on previously computed states. Eliminates redundant recursive computation.

**DP identification:** Optimal substructure + overlapping subproblems.

**Top-down vs bottom-up:** Both work; bottom-up (tabulation) is usually more space-efficient and avoids recursion overhead.

---

### Problem 20.1 — Climbing Stairs
**LeetCode #70 | Difficulty: Easy | Patterns: DP, Fibonacci**

**📌 Problem Statement:** Count distinct ways to climb n stairs, taking 1 or 2 steps at a time.

```python
def climbStairs(n: int) -> int:
    if n <= 2: return n
    a, b = 1, 2
    for _ in range(3, n + 1):
        a, b = b, a + b
    return b
```

**🧠 Intuition:** `dp[n] = dp[n-1] + dp[n-2]` — arrived from n-1 (1-step) or n-2 (2-step). Identical to Fibonacci.

---

### Problem 20.2 — House Robber
**LeetCode #198 | Difficulty: Medium | Patterns: DP**

**📌 Problem Statement:** Rob maximum money without robbing adjacent houses.

```python
def rob(nums: list[int]) -> int:
    prev2 = prev1 = 0
    for num in nums:
        curr = max(prev1, prev2 + num)    # rob current + prev2, or skip
        prev2, prev1 = prev1, curr
    return prev1
```

**🔁 Variations:** House Robber II (#213 — circular), House Robber III (#337 — binary tree).

---

### Problem 20.3 — Coin Change
**LeetCode #322 | Difficulty: Medium | Patterns: DP, Unbounded Knapsack**

**📌 Problem Statement:** Fewest coins to make amount. Unlimited coins per denomination.

```python
def coinChange(coins: list[int], amount: int) -> int:
    dp = [amount + 1] * (amount + 1)    # impossible sentinel
    dp[0] = 0

    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i:
                dp[i] = min(dp[i], dp[i - coin] + 1)

    return dp[amount] if dp[amount] <= amount else -1
```

**⏱ Complexity:** Time O(amount × len(coins)), Space O(amount).

---

### Problem 20.4 — Word Break
**LeetCode #139 | Difficulty: Medium | Patterns: DP**

**📌 Problem Statement:** Can the string be segmented into dictionary words?

```python
def wordBreak(s: str, wordDict: list[str]) -> bool:
    word_set = set(wordDict)
    dp = [False] * (len(s) + 1)
    dp[0] = True    # empty prefix: always segmentable

    for i in range(1, len(s) + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break

    return dp[-1]
```

---

### Problem 20.5 — Decode Ways
**LeetCode #91 | Difficulty: Medium | Patterns: DP**

**📌 Problem Statement:** Count ways to decode a digit string where 1='A', 2='B', ..., 26='Z'.

```python
def numDecodings(s: str) -> int:
    n = len(s)
    dp = [0] * (n + 1)
    dp[0] = 1    # empty string: 1 way
    dp[1] = 1 if s[0] != '0' else 0

    for i in range(2, n + 1):
        one = int(s[i-1])
        two = int(s[i-2:i])
        if one != 0:
            dp[i] += dp[i - 1]
        if 10 <= two <= 26:
            dp[i] += dp[i - 2]

    return dp[n]
```

**🚨 Pitfalls:** `'06'` = 6 is valid as a single digit but NOT as a two-digit decode (06 ≠ 6). Only 10-26 for two-digit decoding.

---

### 🎯 Pattern Recognition Drill — DP 1D

1. *"Max sum with no two adjacent elements, circular arrangement."*
   → **House Robber II: solve twice — exclude first element OR last element. Take max.**

2. *"Count number of ways to express n as ordered sum of integers from set S."*
   → **Unbounded knapsack (permutation count). `dp[i] = sum(dp[i-s] for s in S if s <= i)`. Outer loop: amounts.**

3. *"Minimum cost to reach the end of an array, can jump up to k steps."*
   → **`dp[i] = min(dp[i-j] for j in 1..k) + cost[i]`. Use sliding window min to optimize O(n²) to O(n).**

---

## 24. Pattern 21: Dynamic Programming — 2D {#dp-2d}

---

### Problem 21.1 — Longest Common Subsequence
**LeetCode #1143 | Difficulty: Medium | Patterns: DP 2D**

**📌 Problem Statement:** Find the length of the longest common subsequence of two strings.

```python
def longestCommonSubsequence(text1: str, text2: str) -> int:
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    return dp[m][n]
```

**⏱ Complexity:** Time O(mn), Space O(mn). Optimize to O(min(m,n)) with rolling array.

---

### Problem 21.2 — Edit Distance
**LeetCode #72 | Difficulty: Hard | Patterns: DP 2D**

**📌 Problem Statement:** Minimum operations (insert, delete, replace) to convert word1 to word2.

```python
def minDistance(word1: str, word2: str) -> int:
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for i in range(m + 1): dp[i][0] = i    # delete i chars
    for j in range(n + 1): dp[0][j] = j    # insert j chars

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])

    return dp[m][n]
```

---

### Problem 21.3 — Unique Paths
**LeetCode #62 | Difficulty: Medium | Patterns: DP 2D**

```python
def uniquePaths(m: int, n: int) -> int:
    dp = [[1] * n for _ in range(m)]
    for r in range(1, m):
        for c in range(1, n):
            dp[r][c] = dp[r-1][c] + dp[r][c-1]
    return dp[m-1][n-1]
```

---

### Problem 21.4 — Maximal Square
**LeetCode #221 | Difficulty: Medium | Patterns: DP 2D**

**📌 Problem Statement:** Find the largest square of 1s in a binary matrix. Return its area.

**🧠 Intuition Building:** `dp[r][c]` = side of largest square with bottom-right at `(r, c)`. If `matrix[r][c] == '1'`: `dp[r][c] = 1 + min(dp[r-1][c], dp[r][c-1], dp[r-1][c-1])`. The min of three neighbors is the bottleneck.

```python
def maximalSquare(matrix: list[list[str]]) -> int:
    R, C = len(matrix), len(matrix[0])
    dp = [[0] * C for _ in range(R)]
    max_side = 0

    for r in range(R):
        for c in range(C):
            if matrix[r][c] == '1':
                if r == 0 or c == 0:
                    dp[r][c] = 1
                else:
                    dp[r][c] = 1 + min(dp[r-1][c], dp[r][c-1], dp[r-1][c-1])
                max_side = max(max_side, dp[r][c])

    return max_side * max_side
```

---

## 25. Pattern 22: DP — Knapsack {#dp-knapsack}

**Two variants:**
- **0/1 Knapsack:** Each item used at most once → iterate capacity **backwards**
- **Unbounded Knapsack:** Items can be reused → iterate capacity **forwards**

---

### Problem 22.1 — Partition Equal Subset Sum (0/1 Knapsack)
**LeetCode #416 | Difficulty: Medium | Patterns: DP, Knapsack**

**📌 Problem Statement:** Can the array be split into two subsets with equal sum?

```python
def canPartition(nums: list[int]) -> bool:
    total = sum(nums)
    if total % 2 != 0: return False
    target = total // 2

    dp = [False] * (target + 1)
    dp[0] = True

    for num in nums:
        for j in range(target, num - 1, -1):    # backwards: 0/1 knapsack
            dp[j] = dp[j] or dp[j - num]

    return dp[target]
```

---

### Problem 22.2 — Coin Change II (Unbounded — Count Ways)
**LeetCode #518 | Difficulty: Medium | Patterns: DP, Unbounded Knapsack**

**📌 Problem Statement:** Count combinations of coins that make the amount. Coins can be reused.

```python
def change(amount: int, coins: list[int]) -> int:
    dp = [0] * (amount + 1)
    dp[0] = 1

    for coin in coins:
        for j in range(coin, amount + 1):    # forwards: allows reuse
            dp[j] += dp[j - coin]

    return dp[amount]
```

**🚨 Pitfalls:** Outer loop must be over coins (not amounts) to count combinations, not permutations.

---

### Problem 22.3 — Target Sum (0/1 Knapsack — Count Ways)
**LeetCode #494 | Difficulty: Medium | Patterns: DP, Knapsack**

**📌 Problem Statement:** Assign + or - to each number. Count ways to reach the target sum.

**🧠 Intuition:** Let P = set of positives, N = set of negatives. `P - N = target, P + N = total` → `P = (total + target) / 2`. Count subsets summing to P.

```python
def findTargetSumWays(nums: list[int], target: int) -> int:
    total = sum(nums)
    if (total + target) % 2 != 0 or abs(target) > total:
        return 0

    s = (total + target) // 2
    dp = [0] * (s + 1)
    dp[0] = 1

    for num in nums:
        for j in range(s, num - 1, -1):    # backwards: 0/1
            dp[j] += dp[j - num]

    return dp[s]
```

---

### Problem 22.4 — Ones and Zeroes (2D Knapsack)
**LeetCode #474 | Difficulty: Medium | Patterns: DP, 2D Knapsack**

```python
def findMaxForm(strs: list[str], m: int, n: int) -> int:
    dp = [[0] * (n + 1) for _ in range(m + 1)]

    for s in strs:
        zeros, ones = s.count('0'), s.count('1')
        for i in range(m, zeros - 1, -1):
            for j in range(n, ones - 1, -1):
                dp[i][j] = max(dp[i][j], dp[i - zeros][j - ones] + 1)

    return dp[m][n]
```

---

## 26. Pattern 23: DP — LIS & Subsequences {#dp-lis}

---

### Problem 23.1 — Longest Increasing Subsequence
**LeetCode #300 | Difficulty: Medium | Patterns: DP, Binary Search**

**📌 Problem Statement:** Find the length of the longest strictly increasing subsequence. O(n log n) required.

**🧠 Intuition Building:**
- *DP O(n²):* `dp[i]` = LIS ending at index i. For each j < i, if `nums[j] < nums[i]`, extend.
- *Binary search O(n log n):* Maintain `tails` array where `tails[i]` = smallest tail of all IS of length i+1. For each number, binary search for its position in `tails`. Replace if found (keep smallest possible tail); extend if beyond.

```python
import bisect

def lengthOfLIS(nums: list[int]) -> int:
    tails = []

    for num in nums:
        pos = bisect.bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)     # new longest subsequence
        else:
            tails[pos] = num      # replace: keep smallest possible tail

    return len(tails)
```

**⏱ Complexity:** Time O(n log n), Space O(n).

---

### Problem 23.2 — Russian Doll Envelopes
**LeetCode #354 | Difficulty: Hard | Patterns: DP, Binary Search, Sorting**

**📌 Problem Statement:** 2D LIS — find maximum nested envelopes (w1 < w2 AND h1 < h2).

**🧠 Intuition Building:**
- Sort by width ascending, then height **descending** for equal widths.
- Run LIS on heights. The descending height for equal widths prevents selecting two envelopes of the same width.

```python
def maxEnvelopes(envelopes: list[list[int]]) -> int:
    envelopes.sort(key=lambda x: (x[0], -x[1]))
    heights = [e[1] for e in envelopes]
    tails = []
    for h in heights:
        pos = bisect.bisect_left(tails, h)
        if pos == len(tails):
            tails.append(h)
        else:
            tails[pos] = h
    return len(tails)
```

---

### Problem 23.3 — Longest Common Subsequence *(see Problem 21.1)*

---

## 27. Pattern 24: Bit Manipulation {#bits}

**Key operations:**
- `x & (x-1)`: clears the lowest set bit (count set bits, check power of 2)
- `x & (-x)`: isolates the lowest set bit (Fenwick Tree operations)
- `x ^ x = 0`, `x ^ 0 = x`: XOR cancellation (find single element)
- `x >> k`: divide by 2^k; `x << k`: multiply by 2^k

---

### Problem 24.1 — Single Number
**LeetCode #136 | Difficulty: Easy | Patterns: Bit Manipulation**

**📌 Problem Statement:** Every element appears twice except one. Find it in O(n) time, O(1) space.

```python
def singleNumber(nums: list[int]) -> int:
    result = 0
    for num in nums:
        result ^= num    # pairs cancel (x ^ x = 0); single survives
    return result
```

---

### Problem 24.2 — Number of 1 Bits
**LeetCode #191 | Difficulty: Easy | Patterns: Bit Manipulation**

```python
def hammingWeight(n: int) -> int:
    count = 0
    while n:
        n &= n - 1    # clear lowest set bit
        count += 1
    return count
```

---

### Problem 24.3 — Counting Bits
**LeetCode #338 | Difficulty: Easy | Patterns: Bit Manipulation, DP**

**📌 Problem Statement:** Return array of bit counts for 0 to n.

```python
def countBits(n: int) -> list[int]:
    dp = [0] * (n + 1)
    for i in range(1, n + 1):
        dp[i] = dp[i >> 1] + (i & 1)    # right shift + last bit
    return dp
```

---

### Problem 24.4 — Reverse Bits
**LeetCode #190 | Difficulty: Easy | Patterns: Bit Manipulation**

```python
def reverseBits(n: int) -> int:
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result
```

---

### Problem 24.5 — Missing Number
**LeetCode #268 | Difficulty: Easy | Patterns: Bit Manipulation, Math**

```python
def missingNumber(nums: list[int]) -> int:
    result = len(nums)
    for i, num in enumerate(nums):
        result ^= i ^ num    # XOR all expected and actual; missing number remains
    return result
    # Alternative: return len(nums) * (len(nums) + 1) // 2 - sum(nums)
```

---

## 28. Pattern 25: Trie {#trie}

**Pattern Overview:** A Trie stores strings character-by-character for O(m) insert/search (m = string length). Ideal for prefix matching, autocomplete, dictionary operations.

---

### Problem 25.1 — Implement Trie
**LeetCode #208 | Difficulty: Medium | Patterns: Trie, Design**

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self.root
        for char in word:
            if char not in node.children: return False
            node = node.children[char]
        return node.is_end    # must end at a word boundary

    def startsWith(self, prefix: str) -> bool:
        node = self.root
        for char in prefix:
            if char not in node.children: return False
            node = node.children[char]
        return True            # any node is valid for prefix
```

---

### Problem 25.2 — Word Search II
**LeetCode #212 | Difficulty: Hard | Patterns: Trie, Backtracking**

**📌 Problem Statement:** Find all words from the dictionary that exist in the board.

**🧠 Intuition Building:**
- Build a Trie from all words. DFS from each cell, traversing the Trie simultaneously. Prune DFS when no Trie child exists for the current character.
- Prune Trie nodes after finding a word (optimization to avoid re-finding).

```python
def findWords(board: list[list[str]], words: list[str]) -> list[str]:
    trie = Trie()
    for word in words:
        trie.insert(word)

    R, C = len(board), len(board[0])
    result = set()

    def dfs(r, c, node, path):
        if node.is_end:
            result.add(path)
        if r < 0 or r >= R or c < 0 or c >= C or board[r][c] not in node.children:
            return
        char = board[r][c]
        board[r][c] = '#'
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            dfs(r+dr, c+dc, node.children[char], path + char)
        board[r][c] = char

    for r in range(R):
        for c in range(C):
            dfs(r, c, trie.root, "")

    return list(result)
```

---

### Problem 25.3 — Design Add and Search Words Data Structure
**LeetCode #211 | Difficulty: Medium | Patterns: Trie, DFS**

**📌 Problem Statement:** Implement addWord and search where '.' in search matches any character.

```python
class WordDictionary:
    def __init__(self):
        self.root = TrieNode()

    def addWord(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        def dfs(node, idx):
            if idx == len(word): return node.is_end
            char = word[idx]
            if char == '.':
                return any(dfs(child, idx + 1) for child in node.children.values())
            if char not in node.children: return False
            return dfs(node.children[char], idx + 1)
        return dfs(self.root, 0)
```

---

## 29. Pattern 26: Advanced — Segment Tree & Fenwick Tree {#advanced}

---

### Problem 26.1 — Range Sum Query — Mutable (Fenwick Tree)
**LeetCode #307 | Difficulty: Medium | Patterns: Fenwick Tree**

**📌 Problem Statement:** Support point updates and range sum queries, both efficiently.

**Fenwick Tree (BIT) key operations:**
- `i += i & (-i)`: move to parent (for updates)
- `i -= i & (-i)`: move to sibling (for prefix queries, clear lowest set bit)

```python
class NumArray:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (self.n + 1)
        self.nums = nums[:]
        for i, num in enumerate(nums):
            self._update_tree(i + 1, num)

    def _update_tree(self, i, delta):
        while i <= self.n:
            self.tree[i] += delta
            i += i & (-i)

    def _prefix_sum(self, i) -> int:
        s = 0
        while i > 0:
            s += self.tree[i]
            i -= i & (-i)
        return s

    def update(self, index: int, val: int) -> None:
        delta = val - self.nums[index]
        self.nums[index] = val
        self._update_tree(index + 1, delta)

    def sumRange(self, left: int, right: int) -> int:
        return self._prefix_sum(right + 1) - self._prefix_sum(left)
```

**⏱ Complexity:** Update and Query both O(log n).

---

## 30. Pattern 27: Design Patterns {#design}

---

### Problem 27.1 — LRU Cache *(see Problem 9.5)*

---

### Problem 27.2 — LFU Cache
**LeetCode #460 | Difficulty: Hard | Patterns: Design, HashMap, OrderedDict**

**📌 Problem Statement:** Design an O(1) LFU Cache — evicts least frequently used, breaking ties by recency.

```python
from collections import defaultdict, OrderedDict

class LFUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.key_val = {}
        self.key_freq = {}
        self.freq_keys = defaultdict(OrderedDict)    # freq -> {key: None} (ordered = LRU within freq)
        self.min_freq = 0

    def _update(self, key):
        freq = self.key_freq[key]
        del self.freq_keys[freq][key]
        if not self.freq_keys[freq]:
            del self.freq_keys[freq]
            if self.min_freq == freq:
                self.min_freq += 1
        self.key_freq[key] = freq + 1
        self.freq_keys[freq + 1][key] = None

    def get(self, key: int) -> int:
        if key not in self.key_val: return -1
        self._update(key)
        return self.key_val[key]

    def put(self, key: int, value: int) -> None:
        if self.cap <= 0: return
        if key in self.key_val:
            self.key_val[key] = value
            self._update(key)
        else:
            if len(self.key_val) >= self.cap:
                evict_key, _ = self.freq_keys[self.min_freq].popitem(last=False)
                del self.key_val[evict_key]
                del self.key_freq[evict_key]
            self.key_val[key] = value
            self.key_freq[key] = 1
            self.freq_keys[1][key] = None
            self.min_freq = 1
```

---

### Problem 27.3 — Design Twitter
**LeetCode #355 | Difficulty: Medium | Patterns: Design, Heap, Hashing**

**📌 Problem Statement:** Implement postTweet, getNewsFeed (10 most recent), follow, unfollow.

```python
import heapq
from collections import defaultdict

class Twitter:
    def __init__(self):
        self.time = 0
        self.tweets = defaultdict(list)
        self.following = defaultdict(set)

    def postTweet(self, userId: int, tweetId: int) -> None:
        self.tweets[userId].append((self.time, tweetId))
        self.time -= 1    # negative for max-heap simulation

    def getNewsFeed(self, userId: int) -> list[int]:
        users = self.following[userId] | {userId}
        heap = []
        for uid in users:
            if self.tweets[uid]:
                t, tid = self.tweets[uid][-1]
                heapq.heappush(heap, (t, tid, uid, len(self.tweets[uid]) - 1))

        result = []
        while heap and len(result) < 10:
            t, tid, uid, idx = heapq.heappop(heap)
            result.append(tid)
            if idx > 0:
                nt, ntid = self.tweets[uid][idx - 1]
                heapq.heappush(heap, (nt, ntid, uid, idx - 1))

        return result

    def follow(self, followerId: int, followeeId: int) -> None:
        self.following[followerId].add(followeeId)

    def unfollow(self, followerId: int, followeeId: int) -> None:
        self.following[followerId].discard(followeeId)
```

---

## 31. Algorithm Templates Reference {#templates}

### Binary Search — Find Leftmost Valid
```python
def binary_search(lo, hi, feasible):
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if feasible(mid): hi = mid
        else: lo = mid + 1
    return lo
```

### BFS — Shortest Path
```python
from collections import deque
def bfs(start, is_goal, neighbors):
    visited = {start}
    q = deque([(start, 0)])
    while q:
        node, dist = q.popleft()
        if is_goal(node): return dist
        for nb in neighbors(node):
            if nb not in visited:
                visited.add(nb)
                q.append((nb, dist + 1))
    return -1
```

### DFS Backtracking
```python
def backtrack(state, choices):
    if is_complete(state):
        results.append(state[:])
        return
    for choice in choices:
        if is_valid(state, choice):
            apply(state, choice)
            backtrack(state, next_choices(choice))
            undo(state, choice)
```

### Union-Find with Path Compression + Union by Rank
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    def union(self, x, y) -> bool:
        px, py = self.find(x), self.find(y)
        if px == py: return False
        if self.rank[px] < self.rank[py]: px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]: self.rank[px] += 1
        return True
```

### Dijkstra
```python
import heapq
def dijkstra(graph, start, n):
    dist = [float('inf')] * n
    dist[start] = 0
    heap = [(0, start)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]: continue
        for nb, w in graph[node]:
            if d + w < dist[nb]:
                dist[nb] = d + w
                heapq.heappush(heap, (dist[nb], nb))
    return dist
```

### 0/1 Knapsack Template
```python
# Each item used at most once
dp = [0] * (capacity + 1)
for weight, value in items:
    for j in range(capacity, weight - 1, -1):  # backwards
        dp[j] = max(dp[j], dp[j - weight] + value)
```

### Trie
```python
class Trie:
    def __init__(self): self.children = {}; self.is_end = False
    def insert(self, word):
        node = self
        for c in word:
            if c not in node.children: node.children[c] = Trie()
            node = node.children[c]
        node.is_end = True
    def search(self, word):
        node = self
        for c in word:
            if c not in node.children: return False
            node = node.children[c]
        return node.is_end
```

---

## 32. Interview Simulation — 20 Unlabeled Problems {#simulation}

Attempt each without looking at pattern labels. After attempting, identify the pattern.

1. Find the contiguous subarray with maximum sum.
2. Given a binary tree, count paths (not necessarily from root) summing to a target.
3. Design a data structure returning the median of a number stream.
4. Find the minimum characters to delete to make a string a palindrome.
5. Find the starting gas station for a complete circuit around a circle.
6. Find the minimum cost to connect all points on a 2D plane.
7. Find the shortest window in string S containing all words from a list.
8. Check if there exist three indices i < j < k with `nums[i] < nums[j] < nums[k]`.
9. Find two numbers adding to target in an unsorted array. Return indices.
10. Design a cache evicting the least frequently used item on overflow.
11. Check if a binary tree is height-balanced (no subtree height difference > 1).
12. Count ways to tile a 2×n board with 1×2 dominoes.
13. Serialize and deserialize a binary tree to/from a string.
14. Count unique paths in a grid with obstacles from top-left to bottom-right.
15. Find the longest palindromic substring.
16. Find all strongly connected components in a directed graph.
17. Given n non-overlapping intervals on a number line, find the maximum number of intervals you can select such that no two overlap.
18. Design a system supporting real-time score updates and top-k queries.
19. Find the minimum number of intervals to remove to make the rest non-overlapping.
20. Count distinct islands in a grid (two islands are distinct if their shapes differ).

---

## 33. Quick Reference Table {#quick-ref}

| # | Problem | Difficulty | Pattern | LC # |
|---|---|---|---|---|
| 1.1 | Contains Duplicate | Easy | Hashing | 217 |
| 1.2 | Best Time to Buy/Sell Stock | Easy | Greedy | 121 |
| 1.3 | Product of Array Except Self | Medium | Prefix Product | 238 |
| 1.4 | Find Minimum in Rotated Array | Medium | Binary Search | 153 |
| 1.5 | Longest Consecutive Sequence | Medium | Hashing | 128 |
| 1.6 | Rotate Array | Medium | Array In-place | 189 |
| 2.1 | Longest Substring Without Repeating | Medium | Sliding Window | 3 |
| 2.2 | Longest Repeating Char Replacement | Medium | Sliding Window | 424 |
| 2.3 | Minimum Window Substring | Hard | Sliding Window | 76 |
| 2.4 | Sliding Window Maximum | Hard | Monotonic Deque | 239 |
| 2.5 | Permutation in String | Medium | Sliding Window | 567 |
| 2.6 | Minimum Size Subarray Sum | Medium | Sliding Window | 209 |
| 3.1 | Valid Palindrome | Easy | Two Pointers | 125 |
| 3.2 | Two Sum II | Medium | Two Pointers | 167 |
| 3.3 | 3Sum | Medium | Two Pointers + Sort | 15 |
| 3.4 | Container With Most Water | Medium | Two Pointers | 11 |
| 3.5 | Trapping Rain Water | Hard | Two Pointers | 42 |
| 3.6 | Remove Nth From End | Medium | Two Pointers | 19 |
| 4.1 | Range Sum Query Immutable | Easy | Prefix Sum | 303 |
| 4.2 | Subarray Sum Equals K | Medium | Prefix Sum + Hash | 560 |
| 4.3 | Contiguous Array | Medium | Prefix Sum + Hash | 525 |
| 4.4 | Subarray Sums Divisible by K | Medium | Prefix Sum | 974 |
| 4.5 | Continuous Subarray Sum | Medium | Prefix Sum | 523 |
| 5.1 | Two Sum | Easy | Hashing | 1 |
| 5.2 | Group Anagrams | Medium | Hashing | 49 |
| 5.3 | Top K Frequent Elements | Medium | Hashing + Bucket | 347 |
| 5.4 | Valid Sudoku | Medium | Hashing | 36 |
| 6.1 | Binary Search | Easy | Binary Search | 704 |
| 6.2 | Search in Rotated Sorted Array | Medium | Binary Search | 33 |
| 6.3 | Find Minimum in Rotated Array | Medium | Binary Search | 153 |
| 6.4 | Find Peak Element | Medium | Binary Search | 162 |
| 6.5 | Koko Eating Bananas | Medium | Binary Search on Answer | 875 |
| 6.6 | Median of Two Sorted Arrays | Hard | Binary Search | 4 |
| 7.1 | Valid Parentheses | Easy | Stack | 20 |
| 7.2 | Min Stack | Medium | Stack + Design | 155 |
| 7.3 | Daily Temperatures | Medium | Monotonic Stack | 739 |
| 7.4 | Largest Rectangle in Histogram | Hard | Monotonic Stack | 84 |
| 7.5 | Car Fleet | Medium | Stack + Sort | 853 |
| 7.6 | Evaluate Reverse Polish Notation | Medium | Stack | 150 |
| 8.1 | Number of Recent Calls | Easy | Queue | 933 |
| 8.2 | Walls and Gates | Medium | Multi-source BFS | 286 |
| 8.3 | Shortest Subarray with Sum ≥ K | Hard | Prefix Sum + Deque | 862 |
| 9.1 | Reverse Linked List | Easy | Linked List | 206 |
| 9.2 | Merge Two Sorted Lists | Easy | Linked List | 21 |
| 9.3 | Linked List Cycle Detection | Med | Floyd's Algorithm | 141/142 |
| 9.4 | Merge K Sorted Lists | Hard | Heap | 23 |
| 9.5 | LRU Cache | Medium | DLL + HashMap | 146 |
| 10.1 | Maximum Depth Binary Tree | Easy | DFS | 104 |
| 10.2 | Diameter of Binary Tree | Easy | DFS | 543 |
| 10.3 | Level Order Traversal | Medium | BFS | 102 |
| 10.4 | Lowest Common Ancestor | Medium | DFS | 236 |
| 10.5 | Binary Tree Maximum Path Sum | Hard | DFS | 124 |
| 10.6 | Serialize/Deserialize Binary Tree | Hard | DFS + Design | 297 |
| 11.1 | Validate BST | Medium | BST + DFS | 98 |
| 11.2 | Kth Smallest in BST | Medium | BST Inorder | 230 |
| 11.3 | LCA of BST | Medium | BST | 235 |
| 11.4 | Insert into BST | Medium | BST | 701 |
| 11.5 | Sorted Array to BST | Easy | BST + D&C | 108 |
| 12.1 | Kth Largest Element | Medium | Heap | 215 |
| 12.2 | K Closest Points to Origin | Medium | Heap | 973 |
| 12.3 | Find Median from Stream | Hard | Two Heaps | 295 |
| 12.4 | Task Scheduler | Medium | Heap + Greedy | 621 |
| 12.5 | Meeting Rooms II | Medium | Heap + Intervals | 253 |
| 13.1 | Merge Intervals | Medium | Intervals + Sort | 56 |
| 13.2 | Insert Interval | Medium | Intervals | 57 |
| 13.3 | Non-Overlapping Intervals | Medium | Intervals + Greedy | 435 |
| 13.4 | Min Arrows Burst Balloons | Medium | Intervals + Greedy | 452 |
| 14.1 | Jump Game | Medium | Greedy | 55 |
| 14.2 | Jump Game II | Medium | Greedy (BFS) | 45 |
| 14.3 | Gas Station | Medium | Greedy | 134 |
| 14.4 | Partition Labels | Medium | Greedy | 763 |
| 14.5 | Hand of Straights | Medium | Greedy + Hashing | 846 |
| 15.1 | Subsets | Medium | Backtracking | 78 |
| 15.2 | Combination Sum | Medium | Backtracking | 39 |
| 15.3 | Permutations | Medium | Backtracking | 46 |
| 15.4 | Word Search | Medium | Backtracking + DFS | 79 |
| 15.5 | N-Queens | Hard | Backtracking | 51 |
| 16.1 | Number of Islands | Medium | Graph DFS | 200 |
| 16.2 | Pacific Atlantic Water Flow | Medium | Multi-source BFS | 417 |
| 16.3 | Rotting Oranges | Medium | Multi-source BFS | 994 |
| 16.4 | Course Schedule | Medium | Topo Sort (Kahn's) | 207 |
| 16.5 | Word Ladder | Hard | BFS | 127 |
| 17.1 | Course Schedule II | Medium | Topo Sort (DFS) | 210 |
| 17.2 | Alien Dictionary | Hard | Topo Sort | 269 |
| 18.1 | Number of Provinces | Medium | Union Find | 547 |
| 18.2 | Redundant Connection | Medium | Union Find | 684 |
| 18.3 | Accounts Merge | Medium | Union Find | 721 |
| 19.1 | Network Delay Time | Medium | Dijkstra | 743 |
| 19.2 | Cheapest Flights Within K Stops | Medium | Bellman-Ford | 787 |
| 19.3 | Word Ladder | Hard | BFS | 127 |
| 20.1 | Climbing Stairs | Easy | DP 1D | 70 |
| 20.2 | House Robber | Medium | DP 1D | 198 |
| 20.3 | Coin Change | Medium | DP + Knapsack | 322 |
| 20.4 | Word Break | Medium | DP 1D | 139 |
| 20.5 | Decode Ways | Medium | DP 1D | 91 |
| 21.1 | Longest Common Subsequence | Medium | DP 2D | 1143 |
| 21.2 | Edit Distance | Hard | DP 2D | 72 |
| 21.3 | Unique Paths | Medium | DP 2D | 62 |
| 21.4 | Maximal Square | Medium | DP 2D | 221 |
| 22.1 | Partition Equal Subset Sum | Medium | 0/1 Knapsack | 416 |
| 22.2 | Coin Change II | Medium | Unbounded Knapsack | 518 |
| 22.3 | Target Sum | Medium | 0/1 Knapsack Count | 494 |
| 22.4 | Ones and Zeroes | Medium | 2D Knapsack | 474 |
| 23.1 | Longest Increasing Subsequence | Medium | LIS + Binary Search | 300 |
| 23.2 | Russian Doll Envelopes | Hard | 2D LIS | 354 |
| 24.1 | Single Number | Easy | XOR | 136 |
| 24.2 | Number of 1 Bits | Easy | Bit Manipulation | 191 |
| 24.3 | Counting Bits | Easy | Bit DP | 338 |
| 24.4 | Reverse Bits | Easy | Bit Manipulation | 190 |
| 24.5 | Missing Number | Easy | XOR / Math | 268 |
| 25.1 | Implement Trie | Medium | Trie | 208 |
| 25.2 | Word Search II | Hard | Trie + Backtracking | 212 |
| 25.3 | Add and Search Words | Medium | Trie + DFS | 211 |
| 26.1 | Range Sum Query Mutable | Medium | Fenwick Tree | 307 |
| 27.1 | LRU Cache | Medium | DLL + HashMap | 146 |
| 27.2 | LFU Cache | Hard | HashMap + OrderedDict | 460 |
| 27.3 | Design Twitter | Medium | Heap + HashMap | 355 |

---

*End of Handbook — 115 problems across 27 patterns. Study one section per day. Revisit the Pattern Recognition Framework whenever a problem stumps you. The drills at the end of each section are more valuable than re-reading solved problems.*
