[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Data Structures and Algorithms - Complete Interview Notes.pdf](<Data Structures and Algorithms - Complete Interview Notes.pdf>)

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Data Structures and Algorithms: Complete Interview Notes

*Pattern-based DSA for Google, Microsoft, Apple, Oracle, Navi, FinBox, Flipkart, SAP, Qualcomm and MathWorks. DSA is the part where you must **write correct code under time pressure while talking**, so these notes teach the **pattern**, the **template code (C++)**, the **complexity**, and the **traps**, and then solve the **actual questions your seniors were asked**. The last units contain **PYQs with solutions** and **extra expected problems**.*

**How to use:** for every pattern, (1) read the idea, (2) **close the notes and code the template from memory**, (3) solve 3–5 problems of that pattern on LeetCode. Reading alone is not enough for DSA.

### Table of Contents

1. Complexity analysis and the interview framework; STL toolkit
2. Arrays and strings (two pointers, sliding window, prefix sums, matrix, KMP)
3. Binary search (including "search on the answer")
4. Linked lists
5. Stacks, queues, monotonic structures, heaps, LRU/LFU
6. Trees, BSTs, tries
7. Hashing, recursion and backtracking
8. Greedy, intervals and sweep line
9. Dynamic programming
10. Graphs (BFS, DFS, shortest paths, DSU, MST, topological sort)
11. Sorting, math, bit tricks, design problems
12. PYQs with solutions (company by company)
13. More expected problems and revision checklist

## UNIT 1: Complexity, the Interview Framework and the STL Toolkit

### 1.1 Time and space complexity

**Big-O** is an upper bound on growth as input size *n* → ∞ (ignore constants and lower-order terms). **Ω** = lower bound, **Θ** = tight bound. Always state **worst case** unless asked, and mention **average** if different (quicksort, hash tables).

| Complexity | Name | Example |
|---|---|---|
| O(1) | constant | array index, hash lookup (avg) |
| O(log n) | logarithmic | binary search, heap push/pop, balanced BST |
| O(n) | linear | scan, two pointers |
| O(n log n) | linearithmic | sorting, heap-based algorithms |
| O(n²) | quadratic | nested loops, simple DP over pairs |
| O(2ⁿ) | exponential | subsets, naive recursion |
| O(n!) | factorial | permutations |

**What input size tells you the intended complexity (use it to guess the solution):**

| n up to | Expected |
|---|---|
| ≤ 10–12 | O(n!) permutations / brute force |
| ≤ 20–25 | O(2ⁿ) subsets, bitmask |
| ≤ 500 | O(n³) |
| ≤ 5,000 | O(n²) |
| ≤ 10⁵–10⁶ | O(n log n) or O(n) |
| ≤ 10⁹–10¹⁸ | O(log n) / O(1) (binary search, math) |

**How to compute complexity of code:**

- Sequential blocks **add**; nested loops **multiply**.
- A loop that **halves/doubles** the variable is **log n**: `for (i = 1; i < n; i *= 2)`.
- `for i in 1..n: for j in i..n` → n(n+1)/2 = O(n²). `for i in 1..n: for j = i; j <= n; j += i` → harmonic sum = **O(n log n)**.
- **Recursion:** write the recurrence. `T(n) = 2T(n/2) + O(n)` → O(n log n) (merge sort); `T(n) = T(n/2) + O(1)` → O(log n); `T(n) = 2T(n-1)` → O(2ⁿ); `T(n) = T(n-1) + T(n-2)` → O(φⁿ) ≈ O(1.6ⁿ) (naive Fibonacci).
- **Master theorem:** `T(n) = aT(n/b) + O(n^d)`: if d > log_b a → O(n^d); if d = log_b a → O(n^d log n); if d < log_b a → O(n^(log_b a)).
- **Amortized analysis:** `vector::push_back` is O(1) amortized (occasional O(n) resize, spread over many pushes); `unordered_map` insert O(1) amortized; the two-pointer "each element enters and leaves once" argument gives O(n) for sliding windows and monotonic stacks.
- **Space:** count extra memory including the **recursion stack** (depth) and auxiliary structures. "In-place" means O(1) extra space (not counting the input).
- When there are several inputs, use separate variables: BFS on a graph is **O(V + E)**, not O(n).

### 1.2 The interview framework (what the seniors repeated)

1. **Clarify the problem:** restate it in your own words using the given example; ask about **input size, value ranges, negatives, duplicates, empty input, sorted or not, can the graph be disconnected, weights, overflow, in-place or extra space allowed**. State every assumption aloud (and in the shared doc at Google).
2. **Examples and edge cases:** write a small example and one tricky one (empty, single element, all equal, maximum size).
3. **Brute force first:** say it, give its complexity, then identify the bottleneck.
4. **Optimize:** name the pattern (sorting, hash map, two pointers, sliding window, binary search, heap, stack, BFS/DFS, DP, greedy). **Communicate all approaches you considered and justify the choice** (better time/space, better for repeated queries, simpler).

    *Note:* Google wants you to discuss approaches; **Qualcomm interviewers**

    **sometimes want the optimal solution upfront**: read the interviewer.
5. **Code cleanly:** meaningful names (`row`, `col` instead of `i`, `j` for matrices; `index` for arrays), consistent indentation, small helper functions; comments only where non-obvious. Write the function signature first.
6. **Dry-run** with your example (and an edge case) and fix bugs aloud; if you find a bug, **explain why it happened**.
7. **State time and space complexity** of each approach based on each component of the code, considering **all inputs** (n, m, k).
8. **Follow-ups:** think about **streaming/online input, weights, memory limits, parallelism, repeated queries**.
9. If you need time to think, **say so** instead of going silent. Always **ask the interviewer a relevant question** at the end.
10. **Google specifics:** the shared doc is evaluated by a committee: write assumptions, complexities and edge cases in it. A single "Strong Hire" round matters more than several "Hire" rounds.

**Common edge-case checklist:** empty/null, size 1, all duplicates, already sorted/reverse sorted, negative numbers/zeros, integer overflow (`long long`, avoid `a + b` in `(a+b)/2`: use `lo + (hi-lo)/2`), disconnected graph, cycles, self-loops, duplicates edges, `INT_MIN`.

### 1.3 C++ STL toolkit for interviews

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> v(n, 0);                 v.push_back(x); v.back(); v.pop_back();
sort(v.begin(), v.end());
string s;                             s.substr(pos, len); s.find("ab");
to_string(12); stoi("12");
unordered_map<int,int> m;             m[key]++; m.count(key); m.find(key) != m.end();   // average O(1)
map<int,int> ordered;                 // sorted by key, O(log n): lower_bound/upper_bound on keys
unordered_set<int> seen;  set<int> st;  multiset<int> ms;      // set supports lower_bound, erase(it)
stack<int> stk;  queue<int> q;  deque<int> dq;                 // deque: O(1) push/pop at both ends
priority_queue<int> maxHeap;                                   // MAX-heap by default
priority_queue<int, vector<int>, greater<int>> minHeap;        // MIN-heap
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq;   //
Dijkstra: {dist, node}

sort(v.begin(), v.end(), [](int a, int b){ return a > b; });  // custom comparator
auto it = lower_bound(v.begin(), v.end(), x);   // first element >= x (sorted range)
auto jt = upper_bound(v.begin(), v.end(), x);   // first element >  x
int c = count(v.begin(), v.end(), x);  int mx = *max_element(v.begin(), v.end());
int sum = accumulate(v.begin(), v.end(), 0);   // use 0LL for long long
reverse(v.begin(), v.end());  next_permutation(v.begin(), v.end());
iota(v.begin(), v.end(), 0);
vector<vector<int>> grid(rows, vector<int>(cols, 0));
const int INF = 1e9;   // careful: INF + INF overflows int; use long long or 1e9 with checks
```

**Complexities to remember:** `vector` access O(1), `push_back` O(1) amortized, `insert/erase` in the middle O(n); `map/set` O(log n); `unordered_*` O(1) average, O(n) worst; `priority_queue` push/pop O(log n), top O(1), **heapify (`make_heap`) O(n)**; `sort` O(n log n); `string +=` char amortized O(1) but `s = s + t` creates a copy.

## UNIT 2: Arrays and Strings

### 2.1 Pattern: two pointers

**Idea:** use two indices moving through the data (from both ends toward each other on a **sorted** array, or both forward as a **reader/writer**) to cut an O(n²) scan to O(n).

```cpp
// Two Sum on a SORTED array: return the indices (1-based) of a pair with the given sum
vector<int> twoSumSorted(vector<int>& a, int target) {
    int lo = 0, hi = (int)a.size() - 1;
    while (lo < hi) {
        int sum = a[lo] + a[hi];
        if (sum == target) return {lo + 1, hi + 1};
        if (sum < target) lo++; else hi--;
    }
    return {};
}

// 3Sum: all unique triplets summing to 0.  O(n^2) time, sort first.
vector<vector<int>> threeSum(vector<int>& a) {
    sort(a.begin(), a.end());
    vector<vector<int>> result;
    for (int i = 0; i + 2 < (int)a.size(); i++) {
        if (i > 0 && a[i] == a[i-1]) continue;               // skip duplicate anchors
        int lo = i + 1, hi = (int)a.size() - 1;
        while (lo < hi) {
            int sum = a[i] + a[lo] + a[hi];
            if (sum < 0) lo++;
            else if (sum > 0) hi--;
            else {
                result.push_back({a[i], a[lo], a[hi]});
                while (lo < hi && a[lo] == a[lo+1]) lo++;     // skip duplicates
                while (lo < hi && a[hi] == a[hi-1]) hi--;
                lo++; hi--;
            }
        }
    }
    return result;
}
// Reader/writer: remove duplicates in place from a sorted array (also: remove element, move zeroes)
int removeDuplicates(vector<int>& a) {
    if (a.empty()) return 0;
    int write = 1;
    for (int read = 1; read < (int)a.size(); read++)
        if (a[read] != a[write - 1]) a[write++] = a[read];
    return write;
}

// Move zeroes to the END (stable, one pass, O(1) space)           [NVIDIA]
void moveZeroes(vector<int>& a) {
    int write = 0;
    for (int read = 0; read < (int)a.size(); read++)
        if (a[read] != 0) swap(a[write++], a[read]);
}
// Variation: move zeroes to the BEGINNING: mirror it, scanning from the right.

// Dutch national flag: sort 0s, 1s, 2s in one pass
void sortColors(vector<int>& a) {
    int low = 0, mid = 0, high = (int)a.size() - 1;
    while (mid <= high) {
        if (a[mid] == 0) swap(a[low++], a[mid++]);
        else if (a[mid] == 1) mid++;
        else swap(a[mid], a[high--]);        // don't advance mid: the swapped value is unchecked
    }
}

// Container with most water
int maxArea(vector<int>& h) {
    int lo = 0, hi = (int)h.size() - 1, best = 0;
    while (lo < hi) {
        best = max(best, (hi - lo) * min(h[lo], h[hi]));
        if (h[lo] < h[hi]) lo++; else hi--;      // move the shorter wall:
```

### 2.2 Pattern: sliding window

**Idea:** maintain a window `[left, right]` over a sequence, expanding `right` and shrinking `left` while keeping a property. Each element enters and leaves once → **O(n)**.

**Fixed size k:** add the new element, remove the one leaving, update the answer. **Variable size:** expand `right`; `while` the window is invalid, advance `left`; update the best answer.

```cpp
// Longest substring WITHOUT repeating characters  [Google, Oracle, Microsoft]  O(n)
int lengthOfLongestSubstring(const string& s) {
    vector<int> last(256, -1);              // last index where each char appeared
    int best = 0, left = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        left = max(left, last[(unsigned char)s[right]] + 1);   // jump left past the previous occurrence
        last[(unsigned char)s[right]] = right;
        best = max(best, right - left + 1);
    }
    return best;
}

// Longest substring with at most k distinct characters   [Qualcomm]
int longestKDistinct(const string& s, int k) {
    unordered_map<char,int> count;
    int left = 0, best = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        count[s[right]]++;
        while ((int)count.size() > k) {                // invalid: shrink
            if (--count[s[left]] == 0) count.erase(s[left]);
            left++;
        }
        best = max(best, right - left + 1);
    }
    return best;
}

// Longest substring where all chars are the same after at most k changes [Oracle]
int characterReplacement(const string& s, int k) {
    int count[26] = {0}, left = 0, maxFreq = 0, best = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        maxFreq = max(maxFreq, ++count[s[right] - 'a']);
        while ((right - left + 1) - maxFreq > k) count[s[left++] - 'a']--;
// replacements needed > k
        best = max(best, right - left + 1);
    }
    return best;
}

// Minimum window substring containing all chars of t
string minWindow(const string& s, const string& t) {
    vector<int> need(128, 0); int missing = t.size();
    for (char c : t) need[c]++;
    int bestStart = 0, bestLen = INT_MAX, left = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        if (need[s[right]]-- > 0) missing--;
        while (missing == 0) {
            if (right - left + 1 < bestLen) { bestLen = right - left + 1;
bestStart = left; }
            if (++need[s[left++]] > 0) missing++;
        }
    }
    return bestLen == INT_MAX ? "" : s.substr(bestStart, bestLen);
}

// Fixed window: maximum sum of any k consecutive elements
long long maxSumK(const vector<int>& a, int k) {
    long long window = 0, best = LLONG_MIN;
    for (int i = 0; i < (int)a.size(); i++) {
        window += a[i];
        if (i >= k) window -= a[i - k];
```

### 2.3 Pattern: prefix sums and hashing

**Prefix sum:** `pre[i] = a[0] + ... + a[i-1]`; sum of `a[l..r]` = `pre[r+1] - pre[l]` in O(1). With a **hash map of prefix sums seen so far**, you can count/find subarrays with a given sum in O(n).

```cpp
// Number of subarrays with sum == k (works with negatives!)
int subarraySum(const vector<int>& a, int k) {
    unordered_map<long long,int> seen;  seen[0] = 1;
    long long prefix = 0; int count = 0;
    for (int x : a) {
        prefix += x;
        if (seen.count(prefix - k)) count += seen[prefix - k];
        seen[prefix]++;
    }
    return count;
}

// Maximum subarray sum (Kadane): O(n)
int maxSubArray(const vector<int>& a) {
    int best = a[0], cur = a[0];
    for (int i = 1; i < (int)a.size(); i++) {
        cur = max(a[i], cur + a[i]);         // extend or restart
        best = max(best, cur);
    }
    return best;
}

// Product of array except self (no division, O(1) extra space besides output)   [Apple]
vector<int> productExceptSelf(const vector<int>& a) {
    int n = a.size();
    vector<int> out(n, 1);
    for (int i = 1; i < n; i++) out[i] = out[i-1] * a[i-1];       // product of everything to the left
    int right = 1;
    for (int i = n - 1; i >= 0; i--) { out[i] *= right; right *= a[i]; }   // multiply by right products
    return out;
}

// Longest consecutive sequence in O(n) using a set   [Apple]
int longestConsecutive(const vector<int>& a) {
    unordered_set<int> s(a.begin(), a.end());
    int best = 0;
    for (int x : s) {
        if (s.count(x - 1)) continue;          // only start counting at the beginning of a run
        int len = 1;
        while (s.count(x + len)) len++;
        best = max(best, len);
```

### 2.4 In-place array manipulation

```cpp
// Rotate array right by k using three reversals: O(n) time, O(1) space
void rotate(vector<int>& a, int k) {
    int n = a.size(); k %= n;
    reverse(a.begin(), a.end());
    reverse(a.begin(), a.begin() + k);
    reverse(a.begin() + k, a.end());
}

// Next permutation (also: "next greater number with the same digits" 125324 -> 125342)  [Oracle]
void nextPermutation(vector<int>& a) {
    int i = (int)a.size() - 2;
    while (i >= 0 && a[i] >= a[i+1]) i--;               // 1) rightmost ascent a[i] < a[i+1]
    if (i >= 0) {
        int j = (int)a.size() - 1;
        while (a[j] <= a[i]) j--;                        // 2) rightmost element greater than a[i]
        swap(a[i], a[j]);                                // 3) swap
    }
    reverse(a.begin() + i + 1, a.end());                 // 4) reverse the suffix to the smallest order
}

// Largest element that is at least twice every other element; return its index or -1   [Google]
int dominantIndex(const vector<int>& a) {
    int best = -1, second = -1, idx = -1;
    for (int i = 0; i < (int)a.size(); i++) {
        if (best == -1 || a[i] > best) { second = best; best = a[i]; idx = i;
}
        else if (second == -1 || a[i] > second) second = a[i];
    }
    return (second == -1 || best >= 2 * second) ? idx : -1;      // only 2 comparisons per element, O(1) space
}
// Google follow-up: also check the 2nd largest exceeds twice all the rest -> track the top 3.

// Majority element (> n/2) with Boyer–Moore voting: O(n) time, O(1) space
int majorityElement(const vector<int>& a) {
    int candidate = 0, votes = 0;
    for (int x : a) { if (votes == 0) candidate = x; votes += (x == candidate) ? 1 : -1; }
```

### 2.5 Matrix problems

```cpp
// Spiral order traversal  [Microsoft]
vector<int> spiralOrder(const vector<vector<int>>& m) {
    vector<int> out;
    if (m.empty()) return out;
    int top = 0, bottom = (int)m.size() - 1, left = 0, right = (int)m[0].size() - 1;
    while (top <= bottom && left <= right) {
        for (int col = left; col <= right; col++) out.push_back(m[top][col]);
top++;
        for (int row = top; row <= bottom; row++) out.push_back(m[row]
[right]); right--;
        if (top <= bottom)  { for (int col = right; col >= left; col--)
out.push_back(m[bottom][col]); bottom--; }
        if (left <= right)  { for (int row = bottom; row >= top; row--)
out.push_back(m[row][left]);   left++; }
    }
    return out;
}

// Rotate matrix 90 degrees clockwise in place: transpose, then reverse every row   [Qualcomm]
void rotateMatrix(vector<vector<int>>& m) {
    int n = m.size();
    for (int row = 0; row < n; row++) for (int col = row + 1; col < n; col++)
swap(m[row][col], m[col][row]);
    for (auto& r : m) reverse(r.begin(), r.end());
}

// Print all diagonals (top-right to bottom-left anti-diagonals): cells with equal (row + col)   [Microsoft]
vector<vector<int>> diagonals(const vector<vector<int>>& m) {
    int rows = m.size(), cols = m[0].size();
    vector<vector<int>> out(rows + cols - 1);
    for (int row = 0; row < rows; row++)
        for (int col = 0; col < cols; col++) out[row + col].push_back(m[row]
[col]);
    return out;                                          // main-direction diagonals use (row - col + cols - 1)
}
// Print only the right diagonal starting at (n-1, 0) going up-right:  for (r
= n-1, c = 0; r >= 0 && c < n; r--, c++) print(m[r][c]);

// Valid Sudoku (rows, columns, 3x3 boxes each have no duplicates)  [Oracle]
bool isValidSudoku(const vector<vector<char>>& b) {
    int rowMask[9] = {0}, colMask[9] = {0}, boxMask[9] = {0};
    for (int row = 0; row < 9; row++) for (int col = 0; col < 9; col++) {
        if (b[row][col] == '.') continue;
        int bit = 1 << (b[row][col] - '1'), box = (row / 3) * 3 + col / 3;
        if ((rowMask[row] & bit) || (colMask[col] & bit) || (boxMask[box] &
bit)) return false;
        rowMask[row] |= bit; colMask[col] |= bit; boxMask[box] |= bit;
```

### 2.6 Strings

```cpp
// Reverse the words of a sentence (O(1) extra space: reverse whole string, then each word)   [Microsoft]
void reverseWords(string& s) {
    reverse(s.begin(), s.end());
    int n = s.size(), write = 0;
    for (int read = 0; read < n; read++) {
        if (s[read] == ' ') continue;
        if (write != 0) s[write++] = ' ';
        int start = write;
        while (read < n && s[read] != ' ') s[write++] = s[read++];
        reverse(s.begin() + start, s.begin() + write);
    }
    s.resize(write);
}

// Longest palindromic substring: expand around each center, O(n^2) time, O(1) space
string longestPalindrome(const string& s) {
    int bestStart = 0, bestLen = 0;
    auto expand = [&](int l, int r) {
        while (l >= 0 && r < (int)s.size() && s[l] == s[r]) { l--; r++; }
        if (r - l - 1 > bestLen) { bestLen = r - l - 1; bestStart = l + 1; }
    };
    for (int i = 0; i < (int)s.size(); i++) { expand(i, i); expand(i, i + 1);
}   // odd and even centers
    return s.substr(bestStart, bestLen);                  // Manacher's algorithm does it in O(n)
}

// Valid palindrome with at most ONE deletion   [Meltwater]
bool isPal(const string& s, int l, int r) { while (l < r) if (s[l++] != s[r-
-]) return false; return true; }
bool validPalindromeII(const string& s) {
    int l = 0, r = (int)s.size() - 1;
    while (l < r) {
        if (s[l] != s[r]) return isPal(s, l + 1, r) || isPal(s, l, r - 1);
// skip one on either side
        l++; r--;
    }
    return true;
}

// Anagram check: count letters (O(n), O(1) space for lowercase)   [Oracle]
bool isAnagram(const string& a, const string& b) {
    if (a.size() != b.size()) return false;
    int count[26] = {0};
    for (char c : a) count[c - 'a']++;
    for (char c : b) if (--count[c - 'a'] < 0) return false;
    return true;
}
// Group anagrams: key = sorted string (or 26-count signature) in an unordered_map<string, vector<string>>.

// KMP: find a pattern in a text in O(n + m). lps[i] = length of the longest proper prefix of p[0..i] that is also a suffix
vector<int> buildLps(const string& p) {
    vector<int> lps(p.size(), 0);
    for (int i = 1, len = 0; i < (int)p.size(); ) {
        if (p[i] == p[len]) lps[i++] = ++len;
        else if (len) len = lps[len - 1];                // fall back, don't advance i
        else lps[i++] = 0;
    }
    return lps;
}
int countOccurrences(const string& text, const string& p) {         // "how many times does a word occur in a file"
    vector<int> lps = buildLps(p);
    int count = 0;
    for (int i = 0, j = 0; i < (int)text.size(); ) {
        if (text[i] == p[j]) { i++; j++; if (j == (int)p.size()) { count++; j
= lps[j - 1]; } }
        else if (j) j = lps[j - 1];
```

**KMP online processing (Google follow-up):** keep only `j` (the current matched length) and feed characters one at a time: `while (j && c != p[j]) j = lps[j-1]; if (c == p[j]) j++; if (j == m) { report; j = lps[j-1]; }`. State is O(1) beyond the `lps` table, so the text can be a stream or a huge file read in chunks. **Rabin–Karp (rolling hash):** hash of a window updated in O(1); use for multiple-pattern or duplicate-substring problems (watch collisions: verify on match).

## UNIT 3: Binary Search

### 3.1 The reliable template

Binary search works whenever there is a **monotonic predicate** (false...false, true...true). Find the **first index where the predicate is true**.

```cpp
// first index in [lo, hi] where predicate(mid) is true; returns hi+1 if none
int lo = 0, hi = n;                       // search space [lo, hi), hi is a sentinel "not found"
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;         // avoids overflow
    if (predicate(mid)) hi = mid;         // mid might be the answer: keep it
    else lo = mid + 1;
}
return lo;
```

Standard forms: **exact match** `while (lo <= hi)` with `mid±1`; **lower_bound** (first `>= x`); **upper_bound** (first `> x`). When the "keep mid" branch moves `lo` (searching for the **last** true), use `mid = lo + (hi - lo + 1) / 2` to avoid an infinite loop.

```cpp
// First and last occurrence of x in a sorted array
int firstOccurrence(const vector<int>& a, int x) { return lower_bound(a.begin(), a.end(), x) - a.begin(); }   // check a[i]==x
int lastOccurrence (const vector<int>& a, int x) { return
upper_bound(a.begin(), a.end(), x) - a.begin() - 1; }

// Count of 0s in an array of all 1s followed by all 0s  [Microsoft]  O(log n)
int countZeros(const vector<int>& a) {
    int lo = 0, hi = a.size();
    while (lo < hi) { int mid = lo + (hi - lo) / 2; if (a[mid] == 0) hi = mid; else lo = mid + 1; }
    return a.size() - lo;                 // lo = index of the first 0
}

// Search in a rotated sorted array (distinct values)  [Oracle]
int searchRotated(const vector<int>& a, int target) {
    int lo = 0, hi = (int)a.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == target) return mid;
        if (a[lo] <= a[mid]) {                                   // left half is sorted
            if (a[lo] <= target && target < a[mid]) hi = mid - 1; else lo = mid + 1;
        } else {                                                 // right half is sorted
            if (a[mid] < target && target <= a[hi]) lo = mid + 1; else hi = mid - 1;
        }
    }
    return -1;
}
// Minimum in a rotated sorted array: while (lo<hi){mid; if (a[mid] > a[hi])
```

### 3.2 Binary search on the answer

When the question is *"find the minimum/maximum value X such that a condition holds"* and the condition is **monotonic in X**, binary search over X and write a `feasible(X)` check in O(n).

```cpp
// Koko eating bananas: minimum speed k to finish all piles within h hours [Navi, Flipkart, Oleria]
int minEatingSpeed(const vector<int>& piles, int h) {
    int lo = 1, hi = *max_element(piles.begin(), piles.end());
    while (lo < hi) {
        int speed = lo + (hi - lo) / 2;
        long long hours = 0;
        for (int p : piles) hours += (p + speed - 1) / speed;      // ceil(p / speed)
        if (hours <= h) hi = speed; else lo = speed + 1;
    }
    return lo;
}

// Split array into k subarrays minimizing the largest sum   [Harness]
int splitArray(const vector<int>& a, int k) {
    int lo = *max_element(a.begin(), a.end());                     // at least the biggest element
    int hi = accumulate(a.begin(), a.end(), 0);                    // at most the total
    while (lo < hi) {
        int limit = lo + (hi - lo) / 2, parts = 1; long long cur = 0;
        for (int x : a) { if (cur + x > limit) { parts++; cur = 0; } cur += x; }
        if (parts <= k) hi = limit; else lo = limit + 1;
    }
    return lo;
}

// Bucket of capacity D, each player contributes min(arr[i], x); find the largest x with total <= D   [Microsoft]
// arr = {1,4,7,35,30,200}, D = 30 -> x = 6 (1+4+6+6+6+6 = 29; x = 7 would give 33)
int maxContribution(const vector<int>& arr, long long D) {
    int lo = 0, hi = *max_element(arr.begin(), arr.end());
    while (lo < hi) {
        int x = lo + (hi - lo + 1) / 2;                            // upper mid because we keep lo = x
        long long total = 0;
        for (int v : arr) total += min(v, x);
        if (total <= D) lo = x; else hi = x - 1;                   // total is monotonic in x
    }
    return lo;                                                     // O(n log max)
}

// Gas station placement: add k stations to minimize the maximum gap (binary search on a real/integer gap)  [Head Digital]
bool canAchieve(const vector<int>& s, int k, double gap) {
    int need = 0;
    for (int i = 1; i < (int)s.size(); i++) need += (int)((s[i] - s[i-1]) /
gap);   // stations needed in each segment
    return need <= k;
```

**Recognize the pattern:** "minimize the maximum" or "maximize the minimum", "smallest capacity/speed/time such that...", "largest x such that...". Steps: define the search range, write `feasible`, decide which direction is monotonic, binary search.

### 3.3 K closest elements and position of x in a sorted array

```cpp
// k closest elements to x in a sorted array (ties: smaller value wins). Binary search the WINDOW START   [Navi]
vector<int> findClosestElements(const vector<int>& a, int k, int x) {
    int lo = 0, hi = (int)a.size() - k;            // window start in [0, n- k]
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (x - a[mid] > a[mid + k] - x) lo = mid + 1;   // the right side is closer: slide right
        else hi = mid;
    }
    return vector<int>(a.begin() + lo, a.begin() + lo + k);   // O(log(n-k) + k)
}
// Alternative: lower_bound for x, then expand two pointers outward k times (O(log n + k)); or a size-k heap (O(n log k)).

// Index of element x if the array were sorted (without sorting): count the elements smaller than x   [Oracle]
int indexInSorted(const vector<int>& a, int x) {
    int smaller = 0;
    for (int v : a) if (v < x) smaller++;
    return smaller;                                // O(n); the first position among equals. Distinct values: exact index
```

### 3.4 Other binary-search problems to know

- **Square root / nth root** (integer binary search); **peak element** (`if (a[mid] < a[mid+1]) lo = mid+1; else hi = mid`); **search in a 2D sorted matrix** (treat as a flattened array, or staircase search O(m+n)); **median of two sorted arrays** (binary search on the partition, O(log min(m,n))); **kth smallest in a sorted matrix** (binary search on value + count); **allocate books / painters partition / aggressive cows** (all "search on the answer").

*(Document continues: Unit 4 Linked Lists onward.)*

## UNIT 4: Linked Lists

### 4.1 Basics and the three tricks

```cpp
struct ListNode { int val; ListNode* next; ListNode(int v) : val(v), next(nullptr) {} };
```

- **Arrays vs linked lists:** array = O(1) random access, cache-friendly, O(n) insert/delete in the middle; list = O(1) insert/delete *given the node*, O(n) access/search, extra pointer memory, poor cache locality.
- **Trick 1: dummy (sentinel) head.** `ListNode dummy(0); dummy.next = head;` removes the special case of changing the head (deleting/inserting/merging at the front). Return `dummy.next`.
- **Trick 2: slow/fast pointers (tortoise and hare)**: middle, cycle detection, kth from end.
- **Trick 3: save `next` before you re-wire** (`ListNode* nxt = cur->next;`) or you lose the rest of the list.
- Always handle: empty list, single node, deleting the head or the tail, and null dereference (`fast && fast->next`).

### 4.2 Reversal and re-wiring

```cpp
// Reverse a list iteratively: O(n) time, O(1) space
ListNode* reverseList(ListNode* head) {
    ListNode *prev = nullptr, *cur = head;
    while (cur) {
        ListNode* nxt = cur->next;    // 1) save
        cur->next = prev;             // 2) re-point backwards
        prev = cur;                   // 3) advance prev
        cur = nxt;                    // 4) advance cur
    }
    return prev;                      // new head
}

// Recursive version: O(n) time, O(n) stack
ListNode* reverseRec(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode* newHead = reverseRec(head->next);
    head->next->next = head;          // the node after head now points back to head
    head->next = nullptr;
    return newHead;
}

// Reverse the sublist between positions left..right (1-based)   [MathWorks: LeetCode 92]
ListNode* reverseBetween(ListNode* head, int left, int right) {
    ListNode dummy(0); dummy.next = head;
    ListNode* before = &dummy;
    for (int i = 1; i < left; i++) before = before->next;          // node just before the sublist
    ListNode* cur = before->next;
    for (int i = 0; i < right - left; i++) {                       // pull the next node to the front of the sublist
        ListNode* moving = cur->next;
        cur->next = moving->next;
        moving->next = before->next;
        before->next = moving;
    }
    return dummy.next;
}

// Swap nodes in pairs   [Qualcomm: LeetCode 24]
ListNode* swapPairs(ListNode* head) {
    ListNode dummy(0); dummy.next = head;
    ListNode* prev = &dummy;
    while (prev->next && prev->next->next) {
        ListNode *a = prev->next, *b = a->next;
        a->next = b->next;  b->next = a;  prev->next = b;           // swap a and b
        prev = a;
```

### 4.3 Slow/fast pointers

```cpp
// Middle node (second middle for even length)
ListNode* middleNode(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next;
}
    return slow;
}

// Detect a cycle (Floyd) and find where it starts   [Sanchit/Mathworks, TCS]
ListNode* detectCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next; fast = fast->next->next;
        if (slow == fast) {                       // they met inside the cycle
            ListNode* start = head;
            while (start != slow) { start = start->next; slow = slow->next; }
// move both one step
            return start;                         // cycle entry
        }
    }
    return nullptr;                               // no cycle
```

**Why Floyd's algorithm works (the proof they ask for):** let *a* = distance from head to the cycle start, *c* = cycle length, and suppose the pointers meet *b* steps past the cycle start. Slow has moved a + b; fast has moved 2(a + b). Fast has made some number of extra laps: 2(a+b) − (a+b) = k·c ⇒ **a + b = k·c** ⇒ **a = k·c − b**. So a pointer starting at the head and a pointer starting at the meeting point (b steps into the cycle), each moving one step at a time, travel *a* and (kc − b) steps respectively and **meet exactly at the cycle start**. **Time O(n), space O(1)** (versus a hash set: O(n) space). **Why do they meet at all?** Once both are in the cycle, the gap between them shrinks by 1 each step (fast gains 1), so it hits 0 within c steps; it can never "jump over" the slow pointer. The cycle length = count steps from the meeting node until you return to it.

```cpp
// Find the duplicate number in an array of n+1 values in [1,n] (array as linked list i -> a[i])   [Sanchit]
int findDuplicate(const vector<int>& a) {
    int slow = a[0], fast = a[0];
    do { slow = a[slow]; fast = a[a[fast]]; } while (slow != fast);
    slow = a[0];
    while (slow != fast) { slow = a[slow]; fast = a[fast]; }
    return slow;                                  // O(n) time, O(1) space, array unmodified
}
// Remove the n-th node from the END (n may exceed the length: return unchanged)  [Qualcomm]
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode dummy(0); dummy.next = head;
    ListNode *fast = &dummy, *slow = &dummy;
    for (int i = 0; i < n; i++) { fast = fast->next; if (!fast) return head;
}   // n > length
    while (fast->next) { fast = fast->next; slow = slow->next; }
// keep an n-node gap
    ListNode* del = slow->next; slow->next = del->next; delete del;
    return dummy.next;
}
// Fractional node (find the n/k-th node): compute the length once, or use a pointer moving every k steps   [MathWorks]
```

### 4.4 Merge, intersection, palindrome, copy with random pointer

```cpp
// Merge two sorted lists   [Qualcomm: LeetCode 21]
ListNode* mergeTwo(ListNode* a, ListNode* b) {
    ListNode dummy(0), *tail = &dummy;
    while (a && b) {
        if (a->val <= b->val) { tail->next = a; a = a->next; } else { tail-
>next = b; b = b->next; }
        tail = tail->next;
    }
    tail->next = a ? a : b;
    return dummy.next;
}

// Intersection of two lists (Y-shape): two pointers swap heads at the end -> they meet at the intersection   [Oracle]
ListNode* getIntersection(ListNode* a, ListNode* b) {
    ListNode *p = a, *q = b;
    while (p != q) { p = p ? p->next : b; q = q ? q->next : a; }    // both walk lenA + lenB steps
    return p;                                                       // intersection node, or nullptr
}

// Palindrome list: find the middle, reverse the second half, compare;
(restore if required)
bool isPalindrome(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next;
}
    ListNode* second = reverseList(slow);
    for (ListNode *p = head, *q = second; q; p = p->next, q = q->next) if (p-
>val != q->val) return false;
    return true;
}

// Sort a list in O(n log n) time, O(log n) stack: merge sort
ListNode* sortList(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode *slow = head, *fast = head->next;
    while (fast && fast->next) { slow = slow->next; fast = fast->next->next;
}
    ListNode* right = slow->next; slow->next = nullptr;             // cut in the middle
    return mergeTwo(sortList(head), sortList(right));
}

// Copy a list with random pointers   [Oracle: LeetCode 138]  O(n) time, O(1) extra space (interleaving)
struct RNode { int val; RNode *next, *random; RNode(int v) : val(v), next(nullptr), random(nullptr) {} };
RNode* copyRandomList(RNode* head) {
    if (!head) return nullptr;
    for (RNode* p = head; p; p = p->next->next) { RNode* c = new RNode(p- >val); c->next = p->next; p->next = c; }   // A A' B B'
    for (RNode* p = head; p; p = p->next->next) if (p->random) p->next-
>random = p->random->next;                 // copy random links
    RNode* newHead = head->next;
    for (RNode* p = head; p; p = p->next) {
// separate the lists
        RNode* c = p->next; p->next = c->next; if (c->next) c->next = c-
>next->next;
    }
```

**Delete a node when only that node is given** and **middle of a doubly linked list**: see the C/C++ notes Unit 13.2–13.3.

## UNIT 5: Stacks, Queues, Monotonic Structures, Heaps, LRU/LFU

### 5.1 Stack patterns

**Stack = LIFO.** Use it for matching/nesting (brackets, expression parsing), "undo", DFS, and *"nearest greater/smaller element"* problems (monotonic stack).

```cpp
// Valid parentheses with three bracket types
bool isValid(const string& s) {
    stack<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') st.push(c);
        else {
            if (st.empty()) return false;
            char open = st.top(); st.pop();
            if ((c == ')' && open != '(') || (c == ']' && open != '[') || (c
== '}' && open != '{')) return false;
        }
    }
    return st.empty();
}
// One bracket type: O(1) space with a counter that must never go negative and must end at 0   [Apple]
bool balanced(const string& s) { int open = 0; for (char c : s) { open += (c
== '(') ? 1 : -1; if (open < 0) return false; } return open == 0; }

// Longest valid parentheses substring   [Oracle]: stack of indices with a base marker
int longestValidParentheses(const string& s) {
    stack<int> st; st.push(-1); int best = 0;
    for (int i = 0; i < (int)s.size(); i++) {
        if (s[i] == '(') st.push(i);
        else {
            st.pop();
            if (st.empty()) st.push(i);                    // new base: unmatched ')'
            else best = max(best, i - st.top());
        }
    }
    return best;
}

// Decode string: "3[a2[c]]" -> "accaccacc"   [SAP: LeetCode 394] and "expand 2(3{})" -> "({}{}{})({}{}{})"
string decodeString(const string& s) {
    stack<int> counts; stack<string> parts;
    string cur; int num = 0;
    for (char c : s) {
        if (isdigit(c)) num = num * 10 + (c - '0');
        else if (c == '[') { counts.push(num); parts.push(cur); num = 0;
cur.clear(); }
        else if (c == ']') {
            string repeated;
            for (int i = 0; i < counts.top(); i++) repeated += cur;
            counts.pop();
            cur = parts.top() + repeated; parts.pop();
        } else cur += c;
    }
    return cur;
}
```

#### Min stack, max stack, and kth-max stack [SAP, MathWorks]

```cpp
// O(1) push/pop/top/getMin/getMax: store (value, minSoFar, maxSoFar) per entry (see C++ notes Unit 13.4)
// Stack with kth-largest query: keep a multiset alongside the stack
class KthMaxStack {
    stack<int> st; multiset<int> all;
public:
    void push(int x) { st.push(x); all.insert(x); }                 // O(log n)
    void pop()       { all.erase(all.find(st.top())); st.pop(); }   // O(log n)  (erase ONE copy)
    int kthMax(int k) { auto it = all.rbegin(); advance(it, k - 1); return *it; }   // O(k); use an order-statistic tree for O(log n)
};
// popAll(k): remove every occurrence of k from the stack (Oracle) -> pop into a temp stack skipping k, then push back: O(n)
```

### 5.2 Monotonic stack: next greater / smaller element

**Idea:** keep a stack of indices whose values are in monotonic order. When a new element **breaks** the order, pop and *resolve* the popped elements (their answer is the new element). Each index is pushed and popped once → **O(n)**.

```cpp
// Next greater element to the right for each element (-1 if none) [Flipkart, MathWorks]
vector<int> nextGreater(const vector<int>& a) {
    int n = a.size(); vector<int> ans(n, -1); stack<int> st;          // st holds indices with decreasing values
    for (int i = 0; i < n; i++) {
        while (!st.empty() && a[st.top()] < a[i]) { ans[st.top()] = a[i];
st.pop(); }
        st.push(i);
    }
    return ans;
}
// CIRCULAR array (Next Greater Element II): iterate i from 0 to 2n-1 using a[i % n], push only while i < n.

// Daily temperatures: days until a warmer day
vector<int> dailyTemperatures(const vector<int>& t) {
    int n = t.size(); vector<int> ans(n, 0); stack<int> st;
    for (int i = 0; i < n; i++) {
        while (!st.empty() && t[st.top()] < t[i]) { ans[st.top()] = i -
st.top(); st.pop(); }
        st.push(i);
    }
    return ans;
}

// Largest rectangle in a histogram   [Qualcomm, Typeface, FinBox]
int largestRectangle(vector<int> h) {
    h.push_back(0);                                   // sentinel flushes the stack
    stack<int> st; int best = 0;
    for (int i = 0; i < (int)h.size(); i++) {
        while (!st.empty() && h[st.top()] >= h[i]) {
            int height = h[st.top()]; st.pop();
            int left = st.empty() ? -1 : st.top();    // previous smaller bar
            best = max(best, height * (i - left - 1));// width between previous smaller and current (next smaller)
        }
        st.push(i);
    }
    return best;
}
// Typeface variant: histograms on BOTH sides of a baseline (y = 0).  Clarify first: can a rectangle span the baseline?
//  - If each side is independent: answer = max(largestRectangle(positiveHeights), largestRectangle(absolute negative heights)).
//  - If a rectangle may cross the baseline over columns that have bars on
both sides, its height = min(pos over range) + min(neg over range);
//    handle with a stack on the combined "lower envelope" using sums, or divide and conquer: O(n log n).

// Trapping rain water: two pointers, O(n) time, O(1) space
int trap(const vector<int>& h) {
    int lo = 0, hi = (int)h.size() - 1, leftMax = 0, rightMax = 0, water = 0;
    while (lo < hi) {
        if (h[lo] < h[hi]) { leftMax = max(leftMax, h[lo]); water += leftMax
- h[lo]; lo++; }
        else               { rightMax = max(rightMax, h[hi]); water += rightMax - h[hi]; hi--; }
```

### 5.3 Queues, deques, and the sliding window maximum

```cpp
// Sliding window maximum with a monotonic DEQUE of indices (values decreasing): O(n)
vector<int> maxSlidingWindow(const vector<int>& a, int k) {
    deque<int> dq; vector<int> out;
    for (int i = 0; i < (int)a.size(); i++) {
        while (!dq.empty() && dq.front() <= i - k) dq.pop_front();        // drop indices outside the window
        while (!dq.empty() && a[dq.back()] <= a[i]) dq.pop_back();        // smaller values can never be the max
        dq.push_back(i);
        if (i >= k - 1) out.push_back(a[dq.front()]);
    }
    return out;
}

// Queue with two stacks: amortized O(1) pop.  (Stack with two queues: C++ notes 13.5)
class MyQueue {
    stack<int> in, out;
    void move() { if (out.empty()) while (!in.empty()) { out.push(in.top());
in.pop(); } }
public:
    void push(int x) { in.push(x); }
    int pop()  { move(); int v = out.top(); out.pop(); return v; }
    int peek() { move(); return out.top(); }
};

// Stream with entries that expire in arrival order (e.g. "store objects for a while, delete in arrival order")   [Apple]
```

Most "BFS" uses a queue; **circular buffer** = fixed-size queue; **priority queue** = heap (next section).

### 5.4 Heaps and priority queues

**Binary heap** = complete binary tree stored in an array; **min-heap**: every parent ≤ children. Index math: parent `(i-1)/2`, children `2i+1`, `2i+2`.

- **push:** append at the end, **sift up** (swap with the parent while smaller): O(log n).
- **pop min:** swap root with the last, remove last, **sift down** (swap with the *smaller* child): O(log n). Each level costs **2 comparisons** (child vs child, then child vs node), so deleting the root costs about **2·log₂ n comparisons**.
- **Delete an arbitrary element:** find it (O(n) unless you keep a position map), replace it with the last element, remove the last, then **sift up or down** as needed: O(log n) after finding.
- **Build heap from an array: O(n)** (not n log n): sift down from the last internal node `n/2 - 1` to 0; most nodes are near the leaves and move very little (sum of heights = O(n)).
- **Heap sort:** build a max-heap, then repeatedly swap root with the end and sift down: O(n log n), in place, not stable.
- `priority_queue` has no decrease-key/delete: use *lazy deletion* (skip outdated entries when popped) or a `set`.

```cpp
// Kth largest element: min-heap of size k, O(n log k) time, O(k) space [Oracle]   (alternative: quickselect, O(n) average)
int findKthLargest(const vector<int>& a, int k) {
    priority_queue<int, vector<int>, greater<int>> heap;
    for (int x : a) { heap.push(x); if ((int)heap.size() > k) heap.pop(); }
    return heap.top();
}

// Minimum cost to connect ropes: always join the two shortest (Huffman-style greedy)   [Qualcomm]
long long connectRopes(const vector<int>& ropes) {
    priority_queue<long long, vector<long long>, greater<long long>>
heap(ropes.begin(), ropes.end());
    long long cost = 0;
    while (heap.size() > 1) {
        long long x = heap.top(); heap.pop();
        long long y = heap.top(); heap.pop();
        cost += x + y; heap.push(x + y);
    }
    return cost;
}

// Merge k sorted lists with a min-heap of (value, list): O(N log k)
ListNode* mergeKLists(vector<ListNode*>& lists) {
    auto cmp = [](ListNode* a, ListNode* b) { return a->val > b->val; };
    priority_queue<ListNode*, vector<ListNode*>, decltype(cmp)> heap(cmp);
    for (ListNode* l : lists) if (l) heap.push(l);
    ListNode dummy(0), *tail = &dummy;
    while (!heap.empty()) {
        ListNode* node = heap.top(); heap.pop();
        tail->next = node; tail = node;
        if (node->next) heap.push(node->next);
    }
    return dummy.next;
}

// Top K frequent elements: count with a map, keep a min-heap of size k on frequency: O(n log k)
// Median of a data stream: max-heap for the lower half + min-heap for the upper half; balance sizes (differ by <= 1):
class MedianFinder {
    priority_queue<int> low; priority_queue<int, vector<int>, greater<int>>
high;
public:
    void add(int x) {
        low.push(x); high.push(low.top()); low.pop();             // route through low so ordering stays valid
        if (high.size() > low.size()) { low.push(high.top()); high.pop(); }
    }
    double median() { return low.size() > high.size() ? low.top() :
(low.top() + high.top()) / 2.0; }
```

### 5.5 LRU and LFU cache (very commonly asked)

#### LRU (Least Recently Used): O(1) get and put

**Idea:** a **doubly linked list** keeps usage order (front = most recent) and a **hash map** gives O(1) access to nodes.

```cpp
class LRUCache {
    int capacity;
    list<pair<int,int>> order;                                           // front = most recently used
    unordered_map<int, list<pair<int,int>>::iterator> where;             // key -> position in the list
public:
    LRUCache(int cap) : capacity(cap) {}
    int get(int key) {
        auto it = where.find(key);
        if (it == where.end()) return -1;
        order.splice(order.begin(), order, it->second);                  // move node to the front in O(1)
        return it->second->second;
    }
    void put(int key, int value) {
        auto it = where.find(key);
        if (it != where.end()) { it->second->second = value;
order.splice(order.begin(), order, it->second); return; }
        if ((int)order.size() == capacity) { where.erase(order.back().first);
order.pop_back(); }   // evict LRU
        order.emplace_front(key, value);
        where[key] = order.begin();
    }
};
```

**LRU without a doubly linked list** (SAP follow-up). Options: (1) **timestamp + ordered set**: `unordered_map<key, {value, time}>` and `set<pair<time, key>>`; the smallest time is the LRU; update = erase + insert in the set: **O(log n)**. (2) **Lazy queue:** push `(key, version)` on every access into a queue and store the latest version per key; when evicting, pop from the front and skip stale entries: **amortized O(1)** but extra memory. (3) Use `std::list` or an *intrusive* array-based linked list (indices in vectors, `prev[]/next[]`) to avoid pointers, which is still a DLL conceptually.

#### LFU (Least Frequently Used): O(1)

**Idea:** group keys by frequency; each frequency has an LRU-ordered list; track `minFreq`; evict from the `minFreq` list's tail (least recent among least frequent).

```cpp
class LFUCache {
    int capacity, minFreq = 0;
    unordered_map<int, pair<int,int>> kv;                                 //
key -> {value, freq}
    unordered_map<int, list<int>> freqList;                               // freq -> keys (front = most recent)
    unordered_map<int, list<int>::iterator> pos;                          // key -> iterator in its freq list
    void touch(int key) {
        int f = kv[key].second;
        freqList[f].erase(pos[key]);
        if (freqList[f].empty()) { freqList.erase(f); if (minFreq == f)
minFreq++; }
        kv[key].second = f + 1;
        freqList[f + 1].push_front(key); pos[key] = freqList[f + 1].begin();
    }
public:
    LFUCache(int cap) : capacity(cap) {}
    int get(int key) { if (!kv.count(key)) return -1; touch(key); return
kv[key].first; }
    void put(int key, int value) {
        if (capacity == 0) return;
        if (kv.count(key)) { kv[key].first = value; touch(key); return; }
        if ((int)kv.size() == capacity) {                                  // evict: least frequent, least recent
            int victim = freqList[minFreq].back();
            freqList[minFreq].pop_back(); if (freqList[minFreq].empty())
freqList.erase(minFreq);
            kv.erase(victim); pos.erase(victim);
        }
        kv[key] = {value, 1}; minFreq = 1;
        freqList[1].push_front(key); pos[key] = freqList[1].begin();
    }
};
```

Expiring map / TTL cache and the other design problems are in Unit 11.

*(Document continues: Unit 6 Trees onward.)*

## UNIT 6: Trees, BSTs, Tries

### 6.1 Terminology and traversals

```cpp
struct TreeNode { int val; TreeNode *left, *right; TreeNode(int v) : val(v), left(nullptr), right(nullptr) {} };
```

- **Height** of a node = edges on the longest path down to a leaf (leaf = 0; height of an empty tree is −1 or 0 depending on the definition: state yours). **Depth** = distance from the root. **Level** = depth + 1.
- **Full** (0 or 2 children everywhere), **complete** (all levels full except possibly the last, filled left to right: heaps), **perfect** (all leaves at the same depth), **balanced** (heights of subtrees differ by ≤ 1 everywhere), **degenerate** (a linked list: height n).
- **BST:** left subtree < node < right subtree for *every* node (not just the children). In-order traversal of a BST is **sorted**.
- Binary tree with *n* nodes: height between log₂(n) and n. Max nodes at height *h*: 2^(h+1) − 1.

| Traversal | Order | Use |
|---|---|---|
| Inorder | Left, Node, Right | sorted order of a BST |
| Preorder | Node, Left, Right | copy/serialize a tree, prefix expression |
| Postorder | Left, Right, Node | delete a tree, postfix expression, compute from children (heights, DP) |
| Level order (BFS) | level by level | shortest depth, views, zigzag |

```cpp
void inorder(TreeNode* r, vector<int>& out) { if (!r) return; inorder(r-
>left, out); out.push_back(r->val); inorder(r->right, out); }

// Iterative inorder with an explicit stack: O(n) time, O(h) space
vector<int> inorderIter(TreeNode* root) {
    vector<int> out; stack<TreeNode*> st; TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push(cur); cur = cur->left; }       // go as far left as possible
        cur = st.top(); st.pop();
        out.push_back(cur->val);
        cur = cur->right;
    }
    return out;
}
// Iterative preorder: push root; pop node, visit, push right then left.
// Iterative postorder: do a modified preorder (node, RIGHT, left) into a vector and reverse it.
// Morris traversal: inorder in O(n) time and O(1) space by temporarily threading predecessor->right = current.

// Level order, one vector per level (use the queue size to delimit levels)
vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> levels; if (!root) return levels;
    queue<TreeNode*> q; q.push(root);
    while (!q.empty()) {
        int width = q.size(); vector<int> level;
        for (int i = 0; i < width; i++) {
            TreeNode* node = q.front(); q.pop();
            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        levels.push_back(level);
    }
    return levels;            // bottom-up level order (Qualcomm):
```

### 6.2 Views of a binary tree (Oracle, Microsoft)

```cpp
// Right view (last node of each level) / left view (first node of each level): level-order, record one node per level

// Top view and vertical order: assign each node a horizontal distance (column): root = 0, left child = col-1, right child = col+1.
// TOP VIEW = the first node seen in BFS order for each column   [Oracle]
vector<int> topView(TreeNode* root) {
    map<int,int> firstAtColumn;                          // ordered by column
    queue<pair<TreeNode*,int>> q; if (root) q.push({root, 0});
    while (!q.empty()) {
        auto [node, col] = q.front(); q.pop();
        if (!firstAtColumn.count(col)) firstAtColumn[col] = node->val;   // BFS reaches the upper node first
        if (node->left)  q.push({node->left,  col - 1});
        if (node->right) q.push({node->right, col + 1});
    }
    vector<int> out; for (auto& [col, v] : firstAtColumn) out.push_back(v);
    return out;                                          // bottom view: overwrite instead of keeping the first
}

// Print the nodes of each column in REVERSE order (bottom-to-top within a column)   [Oracle: unordered_map<int, deque<int>>]
map<int, deque<int>> columnsReversed(TreeNode* root) {
    map<int, deque<int>> cols;
    queue<pair<TreeNode*,int>> q; if (root) q.push({root, 0});
    while (!q.empty()) {
        auto [node, col] = q.front(); q.pop();
        cols[col].push_front(node->val);                 // push_front gives reverse order in O(1) (deque)
        if (node->left)  q.push({node->left,  col - 1});
        if (node->right) q.push({node->right, col + 1});
    }
    return cols;                                         // O(n log w) with
```

### 6.3 Recursion patterns on trees

Most tree problems = **"solve left, solve right, combine at the node"** (postorder), or pass information **down** as parameters (preorder).

```cpp
int height(TreeNode* r) { return r ? 1 + max(height(r->left), height(r-
>right)) : 0; }

// Diameter (longest path in edges between any two nodes): compute the height and update the answer at each node: O(n)
int diameterOfTree(TreeNode* root) {
    int best = 0;
    function<int(TreeNode*)> depth = [&](TreeNode* n) {
        if (!n) return 0;
        int l = depth(n->left), r = depth(n->right);
        best = max(best, l + r);                         // path passing through n
        return 1 + max(l, r);
    };
    depth(root); return best;
}

// Balanced check in O(n): return -1 if unbalanced, else the height
int checkHeight(TreeNode* n) {
    if (!n) return 0;
    int l = checkHeight(n->left); if (l < 0) return -1;
    int r = checkHeight(n->right); if (r < 0) return -1;
    return abs(l - r) > 1 ? -1 : 1 + max(l, r);
}

// Are two trees mirror images? (recursive).  ITERATIVE version with a stack/queue of node pairs   [Microsoft]
bool isMirror(TreeNode* a, TreeNode* b) {
    if (!a && !b) return true;
    if (!a || !b || a->val != b->val) return false;
    return isMirror(a->left, b->right) && isMirror(a->right, b->left);
}
bool isMirrorIter(TreeNode* a, TreeNode* b) {
    stack<pair<TreeNode*,TreeNode*>> st; st.push({a, b});
    while (!st.empty()) {
        auto [x, y] = st.top(); st.pop();
        if (!x && !y) continue;
        if (!x || !y || x->val != y->val) return false;
        st.push({x->left, y->right}); st.push({x->right, y->left});
    }
    return true;
}

// Maximum path sum (any node to any node)
int maxPathSum(TreeNode* root) {
    int best = INT_MIN;
    function<int(TreeNode*)> gain = [&](TreeNode* n) {
        if (!n) return 0;
        int l = max(0, gain(n->left)), r = max(0, gain(n->right));     // ignore negative branches
        best = max(best, n->val + l + r);
```

### 6.4 Lowest Common Ancestor (LCA)

```cpp
// LCA in a binary tree (nodes p and q exist): O(n)   [MathWorks: "LCA with edge cases"]
TreeNode* lca(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* l = lca(root->left, p, q);
    TreeNode* r = lca(root->right, p, q);
    return (l && r) ? root : (l ? l : r);                // if found in both subtrees, this node is the split point
}
// LCA in a BST: walk down: while ((p->val < cur->val) == (q->val < cur- >val)) cur = p->val < cur->val ? cur->left : cur->right;  -> O(h)
```

**Edge cases to mention:** a node is its own ancestor (`p` is an ancestor of `q`), one or both nodes missing (check existence with a second pass or a counter), duplicate values, a single-node tree.

**LCA in an n-ary tree / custom topology (Apple, "O(H) solution")**: store each node's **parent pointer and depth**. Lift the deeper node up until depths are equal, then lift both together until they meet: **O(H)** time, O(1) extra space. With only child pointers, do one DFS to record parent/depth (O(n)) or return a tuple (found-count, lca) recursively. For many queries: **binary lifting** (O(n log n) preprocessing, O(log n) per query) or **Euler tour + RMQ**.

### 6.5 Constructing trees and traversal conversions

```cpp
// Build a tree from PREORDER + INORDER (distinct values): the first preorder element is the root; locate it in inorder to split left/right
TreeNode* build(const vector<int>& pre, int& pi, const vector<int>& in, int
lo, int hi, unordered_map<int,int>& idx) {
    if (lo > hi) return nullptr;
    TreeNode* root = new TreeNode(pre[pi++]);
    int mid = idx[root->val];
    root->left  = build(pre, pi, in, lo, mid - 1, idx);     // left subtree first (preorder consumes left before right)
    root->right = build(pre, pi, in, mid + 1, hi, idx);
    return root;                                            // O(n) with the index map
}
// POSTORDER from preorder + inorder (Apple): build the tree as above, then print it in postorder.
//   (Direct approach: postorder(pre, in) = postorder(left part) + postorder(right part) + root, using the same split.)
// Preorder + postorder does NOT uniquely define a tree unless it is full. Inorder is always required for a general tree.
// Sorted array -> height-balanced BST: pick the middle as root and recurse on both halves.
// PREFIX/POSTFIX expression -> evaluate with a stack (postfix: scan left to right; prefix: scan right to left): operands push, operators pop two.
```

### 6.6 Binary search trees

```cpp
TreeNode* insert(TreeNode* root, int key) {
    if (!root) return new TreeNode(key);
    if (key < root->val) root->left = insert(root->left, key); else root-
>right = insert(root->right, key);
    return root;
}
TreeNode* minNode(TreeNode* r) { while (r->left) r = r->left; return r; }
TreeNode* erase(TreeNode* root, int key) {              // O(h)
    if (!root) return nullptr;
    if (key < root->val) root->left = erase(root->left, key);
    else if (key > root->val) root->right = erase(root->right, key);
    else {
        if (!root->left)  { TreeNode* t = root->right; delete root; return t;
}    // 0 or 1 child
        if (!root->right) { TreeNode* t = root->left;  delete root; return t;
}
        TreeNode* succ = minNode(root->right);          // two children: copy the inorder successor, delete it
        root->val = succ->val;
        root->right = erase(root->right, succ->val);
    }
    return root;
}

// Validate a BST: pass the allowed (low, high) range down (NOT just compare with children)   [SAP]
bool isValidBST(TreeNode* n, long long low = LLONG_MIN, long long high = LLONG_MAX) {
    if (!n) return true;
    if (n->val <= low || n->val >= high) return false;
    return isValidBST(n->left, low, n->val) && isValidBST(n->right, n->val, high);
}

// Kth smallest in a BST: inorder with a counter, stop early: O(h + k)
```

**N elements closest to a target K in a BST (Flipkart)**: maintain **two stacks**: one for the path to predecessors (values ≤ K, iterating in descending order) and one for successors (values > K, ascending). Repeatedly take the closer of the two tops, advance that iterator (O(h) amortized per step). Total **O(h + N)**. Simpler: inorder traversal with a sliding window of size N (O(n)), or a max-heap of size N keyed by `|val - K|`.

```cpp
// Largest BST subtree inside a binary tree, in ONE traversal, O(n)
[Oracle]
struct Info { bool isBST; int size, minV, maxV; };
Info largestBST(TreeNode* n, int& bestSize, TreeNode*& bestRoot) {
    if (!n) return {true, 0, INT_MAX, INT_MIN};
    Info l = largestBST(n->left, bestSize, bestRoot), r = largestBST(n-
>right, bestSize, bestRoot);
    if (l.isBST && r.isBST && l.maxV < n->val && n->val < r.minV) {
// this subtree is a BST
        int size = l.size + r.size + 1;
        if (size > bestSize) { bestSize = size; bestRoot = n; }
        return {true, size, min(l.minV, n->val), max(r.maxV, n->val)};
    }
    return {false, max(l.size, r.size), 0, 0};
}
// Then "delete" that subtree: DFS again and set the parent's child pointer (or the root) to nullptr where child == bestRoot (free the nodes in postorder).

// Convert a binary tree to a BST keeping the SHAPE: inorder values -> sort - > write back inorder: O(n log n), O(n) extra.
//   Without O(n) extra: flatten to a list (Morris/right-pointer flattening), merge-sort the list in place, rebuild a balanced BST from the sorted list
```

### 6.7 Tree DP: "cut edges so that every leaf is disconnected from the root with minimum total weight" [Google]

For a weighted tree: for node *v*, `dp[v]` = minimum cost to disconnect **all leaves in v's subtree from v**. A leaf cannot be "cut away from itself", so the only way is to cut the edge above it: `dp[leaf] = INF`. For an internal node: each child edge (v, c) either is cut (cost `w(v,c)`) or kept and then the problem recurses into the child (cost `dp[c]`): `dp[v] = Σ over children c of min(w(v,c), dp[c])`. Answer = `dp[root]`. O(n).

```cpp
long long minCut(int v, int parent, const vector<vector<pair<int,int>>>& g) {
    bool isLeaf = true; long long total = 0;
    for (auto [c, w] : g[v]) {
        if (c == parent) continue;
        isLeaf = false;
        total += min<long long>(w, minCut(c, v, g));
    }
    return isLeaf ? LLONG_MAX / 4 : total;               // a leaf can only be separated by cutting the edge above it
}
```

### 6.8 Balanced trees (know the ideas)

- **AVL tree:** BST where every node's **balance factor** (height(left) − height(right)) ∈ {−1, 0, 1}. After an insert/delete, fix with **rotations**: **LL** → single right rotation; **RR** → single left rotation; **LR** → left rotation on the left child then right rotation; **RL** → the mirror. Height ≤ 1.44 log₂ n; search/insert/delete O(log n) (at most one rebalancing for insert).
- **Red–black tree:** colors with rules (root black, red nodes have black children, equal black height on all paths) → height ≤ 2 log₂(n+1); fewer rotations than AVL on updates (used by `std::map`, Java `TreeMap`); AVL is stricter/faster for lookups.
- **B / B+ trees:** multiway, disk-oriented: see the DBMS notes Unit 8.4.
- **Segment tree / Fenwick tree:** range queries with point/range updates (Unit 11).
- **Heap:** complete binary tree in an array (Unit 5.4).

### 6.9 Trie (prefix tree)

A tree where each edge is a character; a path from the root spells a prefix. **Insert/search/startsWith in O(L)** (L = word length), independent of the number of words. Uses: autocomplete, spell checkers, longest common prefix, word search in a grid, IP routing (binary trie), max XOR pair (binary trie of bits).

```cpp
struct Trie {
    struct Node { Node* next[26] = {}; bool end = false; } *root = new
Node();
    void insert(const string& w) { Node* p = root; for (char c : w) { if (!p- >next[c-'a']) p->next[c-'a'] = new Node(); p = p->next[c-'a']; } p->end = true; }
    Node* find(const string& s) { Node* p = root; for (char c : s) { p = p-
>next[c-'a']; if (!p) return nullptr; } return p; }
    bool search(const string& w)     { Node* n = find(w); return n && n->end;
}
    bool startsWith(const string& s) { return find(s) != nullptr; }
};
// Space: O(total characters * alphabet) worst case; use unordered_map children for big alphabets.
// Word Ladder II (Oleria) wanted Trie/BFS with pattern buckets like "h*t" -> see graphs (Unit 10).
```

*(Document continues: Unit 7 Hashing and Backtracking onward.)*

## UNIT 7: Hashing, Recursion and Backtracking

### 7.1 Hashing patterns

A hash map/set gives **O(1) average** insert/lookup. Reach for it when the brute force is *"for each element, search for a partner/complement/duplicate"* (O(n²) → O(n)).

| Pattern | Key idea | Example |
|---|---|---|
| Complement lookup | store seen values; look up target - x | Two Sum |
| Frequency map | count occurrences | anagrams, majority, first unique character, top-K frequent |
| Canonical key | map equivalent items to the same key | group anagrams (sorted string), isomorphic strings |
| Prefix-sum map | store prefix sums/first index | subarray sum = k, longest subarray with sum 0 |
| Set membership | O(1) "have I seen it?" | duplicates, longest consecutive sequence (Unit 2.3), cycle detection |
| Index map | value → position | build tree from traversals, LRU |

```cpp
// Two Sum (unsorted): O(n) time, O(n) space
vector<int> twoSum(const vector<int>& a, int target) {
    unordered_map<int,int> indexOf;                      // value -> index
    for (int i = 0; i < (int)a.size(); i++) {
        auto it = indexOf.find(target - a[i]);
        if (it != indexOf.end()) return {it->second, i};
        indexOf[a[i]] = i;
    }
    return {};
}
// Longest subarray with sum 0 / equal 0s and 1s: store the FIRST index of each prefix sum; length = i - firstIndex[prefix].
// First non-repeating character: count frequencies in one pass, then scan again.
// Group anagrams: unordered_map<string, vector<string>> keyed by the sorted word.
```

**Hash table internals and worst cases** (collisions, load factor, resizing, treeified buckets): DBMS notes Unit 8.5. In C++ an `unordered_map` with a custom key needs a hash function (`struct H { size_t operator()(const pair<int,int>& p) const { return p.first * 1000003ULL ^ p.second; } };`). Anti-hash tests can degrade to O(n): prefer a randomized hash if the platform is adversarial.

### 7.2 Backtracking: the template

**Backtracking** = systematic **DFS over the space of choices**: *choose → explore → un-choose*. **Prune** branches that can't lead to a solution. Use it for generating all subsets/permutations/combinations or solving constraint problems (N-Queens, Sudoku). Complexity is exponential/factorial, so confirm `n` is small (≤ 20 for 2ⁿ, ≤ 10–12 for n!).

```
void backtrack(state, choices) {
    if (isSolution(state)) { record(state); return; }
    for (choice in choices(state)) {
        if (!valid(choice)) continue;          // prune
        apply(choice);                         // choose
        backtrack(state, ...);                 // explore
        undo(choice);                          // un-choose (restore state)
    }
}
```

```cpp
// Subsets (power set): each element is either included or not.  O(2^n * n) void subsets(const vector<int>& a, int index, vector<int>& cur, vector<vector<int>>& out) {
    if (index == (int)a.size()) { out.push_back(cur); return; }
    subsets(a, index + 1, cur, out);                     // exclude
    cur.push_back(a[index]);
    subsets(a, index + 1, cur, out);                     // include
    cur.pop_back();                                      // un-choose
}
// With duplicates: sort first and skip `if (i > start && a[i] == a[i-1]) continue;` in the "loop over start..n" formulation.

// Permutations: O(n! * n)
void permute(vector<int>& a, int start, vector<vector<int>>& out) {
    if (start == (int)a.size()) { out.push_back(a); return; }
    for (int i = start; i < (int)a.size(); i++) {
        swap(a[start], a[i]);                            // choose a[i] for position `start`
        permute(a, start + 1, out);
        swap(a[start], a[i]);                            // undo
    }
}
// With duplicates: sort + used[] array + skip `i > 0 && a[i]==a[i-1] && !used[i-1]`.

// Combination sum: all combinations (each number reusable) that add up to target   [Oracle: "all combinations that sum to 220"]
void combinationSum(const vector<int>& a, int start, int remaining, vector<int>& cur, vector<vector<int>>& out) {
    if (remaining == 0) { out.push_back(cur); return; }
    for (int i = start; i < (int)a.size() && a[i] <= remaining; i++) {   // `a` sorted => prune when a[i] > remaining
        cur.push_back(a[i]);
        combinationSum(a, i, remaining - a[i], cur, out);               // i (not i+1): reuse allowed; use i+1 for single use
        cur.pop_back();
    }
}
// Single use + duplicates in the input: sort, recurse with i+1, and skip
duplicates at the same depth: if (i > start && a[i] == a[i-1]) continue;

// Generate valid parentheses of n pairs: only add '(' if open < n, ')' if close < open.   Count = Catalan(n)
void gen(int open, int close, int n, string& cur, vector<string>& out) {
    if ((int)cur.size() == 2 * n) { out.push_back(cur); return; }
    if (open < n)   { cur += '('; gen(open + 1, close, n, cur, out);
cur.pop_back(); }
    if (close < open) { cur += ')'; gen(open, close + 1, n, cur, out);
cur.pop_back(); }
}

// Word search in a grid (DFS with in-place visited marking)
[Kashif/Oracle]
bool exist(vector<vector<char>>& board, const string& word) {
    int rows = board.size(), cols = board[0].size();
    function<bool(int,int,int)> dfs = [&](int row, int col, int pos) {
        if (pos == (int)word.size()) return true;
        if (row < 0 || col < 0 || row >= rows || col >= cols || board[row]
[col] != word[pos]) return false;
        char saved = board[row][col]; board[row][col] = '#';
// mark visited
        bool found = dfs(row+1,col,pos+1) || dfs(row-1,col,pos+1) || dfs(row,col+1,pos+1) || dfs(row,col-1,pos+1);
        board[row][col] = saved;
// un-choose
        return found;
    };
    for (int row = 0; row < rows; row++) for (int col = 0; col < cols; col++)
if (dfs(row, col, 0)) return true;
    return false;
}

// N-Queens: count solutions with column / diagonal bitmasks
int solveNQueens(int n, int row = 0, int cols = 0, int d1 = 0, int d2 = 0) {
    if (row == n) return 1;
    int count = 0;
    for (int c = 0; c < n; c++) {
        if ((cols >> c & 1) || (d1 >> (row + c) & 1) || (d2 >> (row - c + n -
1) & 1)) continue;
        count += solveNQueens(n, row + 1, cols | 1 << c, d1 | 1 << (row + c), d2 | 1 << (row - c + n - 1));
    }
    return count;
}

// Sudoku solver: try digits 1..9 in each empty cell, pruning with row/col/box bitmasks   [Oracle]
bool solveSudoku(vector<vector<char>>& b, int rowM[9], int colM[9], int
boxM[9]) {
    for (int r = 0; r < 9; r++) for (int c = 0; c < 9; c++) {
        if (b[r][c] != '.') continue;
        for (int d = 0; d < 9; d++) {
            int bit = 1 << d, bx = r / 3 * 3 + c / 3;
            if ((rowM[r] | colM[c] | boxM[bx]) & bit) continue;
            b[r][c] = '1' + d; rowM[r] |= bit; colM[c] |= bit; boxM[bx] |= bit;     // choose
            if (solveSudoku(b, rowM, colM, boxM)) return true;
            b[r][c] = '.'; rowM[r] ^= bit; colM[c] ^= bit; boxM[bx] ^= bit;
// un-choose
        }
        return false;                                    // no digit fits this cell: backtrack
    }
    return true;                                         // no empty cell left
}

// Permutation Sequence: the k-th permutation of 1..n WITHOUT generating all (factorial number system)   [Microsoft]  O(n^2)
string getPermutation(int n, int k) {
    vector<int> fact(n + 1, 1); for (int i = 1; i <= n; i++) fact[i] = fact[i-1] * i;
    string digits, result; for (int i = 1; i <= n; i++) digits += char('0' + i);
    k--;                                                 // 0-based
    for (int i = n; i >= 1; i--) {
```

**Brute force over a matrix with path reconstruction (Google, "exponential time backtracking, no optimizations"):** DFS from the start trying every move, return the best score; to **reconstruct the optimum path from its score**, run the search again (or store the best path when a better score is found); or walk forward from the start, at each step picking the neighbor whose remaining best score equals `score − gain`. Say clearly that it is O(4^(rows·cols)) in the worst case and then offer the DP/memoization improvement.

## UNIT 8: Greedy, Intervals and Sweep Line

### 8.1 Greedy

**Greedy:** make the locally best choice at each step and never reconsider. It works only when the problem has the **greedy-choice property** and **optimal substructure**. **How to justify (say it in the interview):** an **exchange argument**: any optimal solution can be transformed, step by step, into the greedy one without getting worse. If you can't justify it, consider DP.

```cpp
// Jump Game: can you reach the last index?  maxReach greedy, O(n)
bool canJump(const vector<int>& a) {
    int maxReach = 0;
    for (int i = 0; i < (int)a.size(); i++) {
        if (i > maxReach) return false;
        maxReach = max(maxReach, i + a[i]);
    }
    return true;
}
// Jump Game II: minimum jumps. Greedy BFS-by-levels: O(n), O(1)   [Navi: discussed recursion -> memo -> tabulation -> greedy]
int jump(const vector<int>& a) {
    int jumps = 0, currentEnd = 0, farthest = 0;
    for (int i = 0; i + 1 < (int)a.size(); i++) {
        farthest = max(farthest, i + a[i]);
        if (i == currentEnd) { jumps++; currentEnd = farthest; }       // must jump now: take the best reachable
    }
    return jumps;
}
// (DP version: dp[i] = min over j < i with j + a[j] >= i of dp[j] + 1: O(n^2).)

// Gas station (circular tour): start index so that you can complete the loop O(n)
int canCompleteCircuit(const vector<int>& gas, const vector<int>& cost) {
    int total = 0, tank = 0, start = 0;
    for (int i = 0; i < (int)gas.size(); i++) {
        total += gas[i] - cost[i]; tank += gas[i] - cost[i];
        if (tank < 0) { start = i + 1; tank = 0; }       // cannot start anywhere in [start, i]
    }
    return total >= 0 ? start : -1;
}

// Buy and sell stock II (unlimited transactions): sum every positive difference
int maxProfit(const vector<int>& p) { int profit = 0; for (int i = 1; i <
(int)p.size(); i++) profit += max(0, p[i] - p[i-1]); return profit; }

// Minimum refueling stops (Microsoft: LeetCode 871): greedy with a max-heap of passed stations' fuel   O(n log n)
int minRefuelStops(int target, int startFuel, const vector<vector<int>>&
stations) {
    priority_queue<int> fuels; int stops = 0, reach = startFuel, i = 0;
    while (reach < target) {
        while (i < (int)stations.size() && stations[i][0] <= reach)
fuels.push(stations[i++][1]);   // stations we could have refuelled at
        if (fuels.empty()) return -1;
        reach += fuels.top(); fuels.pop(); stops++;      // refuel at the best one only when forced
    }
    return stops;
}
```

### 8.2 Intervals: sort first

Almost every interval problem starts with **sorting by start** (or by end, for selection problems), then a single sweep.

```cpp
// Merge overlapping intervals   [Microsoft, Google]
vector<pair<int,int>> mergeIntervals(vector<pair<int,int>> v) {
    sort(v.begin(), v.end());
    vector<pair<int,int>> out;
    for (auto& [s, e] : v) {
        if (!out.empty() && s <= out.back().second) out.back().second = max(out.back().second, e);   // overlap (touching counts if <=)
        else out.push_back({s, e});
    }
    return out;                                          // O(n log n)
}

// Insert an interval into a sorted, non-overlapping list: add all before, merge all overlapping, add all after (O(n))
// Intersection of two sorted interval lists: two pointers; overlap = [max(starts), min(ends)]; advance the one that ends first.
// Non-overlapping intervals (minimum removals): sort by END, keep the earliest-ending, count conflicts.

// Meeting Rooms I: any overlap?  sort by start; if next.start < prev.end -> overlap.
// Meeting Rooms II: minimum rooms = max simultaneous meetings. Two equivalent ways, O(n log n):
int minMeetingRooms(vector<pair<int,int>> m) {
    sort(m.begin(), m.end());
    priority_queue<int, vector<int>, greater<int>> endTimes;           // earliest-ending ongoing meeting on top
    for (auto& [s, e] : m) {
        if (!endTimes.empty() && endTimes.top() <= s) endTimes.pop();  // reuse that room
        endTimes.push(e);
    }
```

### 8.3 Sweep line and difference arrays

**Idea:** convert each interval `[start, end]` into two **events** (`+1` at start, `−1` just after end), sort the events by time, sweep and maintain a running count. For small integer time ranges use a **difference array** instead of sorting.

```cpp
// Number of cars in a garage at each time instant (entry and exit both INCLUSIVE; tickets unsorted)   [Google]
// n = 5, tickets = [(1,3),(2,4)]  ->  [0,1,2,2,1]
vector<int> carsAtEachTime(int n, const vector<pair<int,int>>& tickets) {
    vector<int> diff(n + 2, 0), result(n, 0);
    for (auto [in, out] : tickets) { diff[in]++; diff[out + 1]--; }   // +1 when entering, -1 right AFTER leaving (inclusive end)
    int running = 0;
    for (int t = 0; t < n; t++) { running += diff[t]; result[t] = running; }
    return result;                                       // O(n + tickets), no sorting: the hint result[i+1] = result[i] + entry - exit
}
// Follow-up: what is the peak? max of the running count; at which times? Keep a list of times where running == peak.
// If times are huge (1e9) or real numbers: sort the 2k events instead: events (time, +1/-1), process -1 after +1 for inclusive ends.

// Hours where at least P people are available (Google: meeting slot where everybody is free)
// people[i] = list of free intervals [start, end) in hours; answer: all maximal intervals where >= P people are free
vector<pair<int,int>> slotsWithAtLeastP(const vector<vector<pair<int,int>>>&
people, int P) {
    vector<pair<int,int>> events;                        // (time, delta)
    for (auto& free : people) for (auto [s, e] : free) { events.push_back({s, +1}); events.push_back({e, -1}); }
    sort(events.begin(), events.end());                  // at equal time -1 sorts before +1: half-open intervals handled correctly
    vector<pair<int,int>> out; int count = 0, begin = -1;
    for (size_t i = 0; i < events.size(); ) {
        int t = events[i].first;
        while (i < events.size() && events[i].first == t) count += events[i++].second;   // apply every event at time t
        if (count >= P && begin < 0) begin = t;          // enough people become free
        if (count < P && begin >= 0) { out.push_back({begin, t}); begin = -1;
}
    }
    return out;                                          // P = number of people gives "everybody is free"
}

// Meetings with "Do Not Schedule" blocks: merge the meetings, then SUBTRACT the (merged) DNS blocks   [Google]
// meeting (10,50), DNS (30,40) -> [(10,30),(40,50)];  multiple and overlapping DNS blocks are merged first
vector<pair<int,int>> scheduleAroundBlocked(const vector<pair<int,int>>&
meetings, const vector<pair<int,int>>& dns) {
    auto meet = mergeIntervals(meetings);
    auto block = mergeIntervals(dns);                    // overlapping DNS blocks become disjoint
    vector<pair<int,int>> out; size_t j = 0;
    for (auto [s, e] : meet) {
        int cur = s;
        while (j < block.size() && block[j].second <= s) j++;            // blocks entirely before this meeting never matter again
        for (size_t k = j; k < block.size() && block[k].first < e; k++) {
            if (block[k].first > cur) out.push_back({cur, block[k].first});
// free piece before the block
            cur = max(cur, block[k].second);                              // continue after the block
        }
        if (cur < e) out.push_back({cur, e});
    }
    return out;                                          // O(n log n + m log m)
}

// Triples from three SORTED arrays with all pairwise |difference| <= d  (max - min <= d)   [Google phone screen]
// a = [1,5,5], b = [3,4,5], c = [6,6,8], d = 1 -> 4 (tuples (5,5,6) x 4)
// Idea: count each triple by its MINIMUM element x (ties broken by array id so nothing is counted twice):
// every other element must lie in [x, x+d]; then ALL pairs are within d automatically.
long long countTriples(const vector<int>& a, const vector<int>& b, const
vector<int>& c, int d) {
    const vector<int>* arr[3] = {&a, &b, &c};
    auto cnt = [&](const vector<int>& v, long long lo, long long hi) {
// number of elements in [lo, hi]
        return upper_bound(v.begin(), v.end(), hi) - lower_bound(v.begin(), v.end(), lo);
    };
    long long total = 0;
    for (int id = 0; id < 3; id++) for (int x : *arr[id]) {
        long long product = 1;
        for (int other = 0; other < 3; other++) {
            if (other == id) continue;
            // arrays before `id` must be strictly greater than x (x is the minimum by (value, id)); later arrays may equal x
            long long lo = (other < id) ? (long long)x + 1 : x;
            product *= cnt(*arr[other], lo, (long long)x + d);
        }
        total += product;
    }
```

**Interval patterns to recognize:** "merge/insert/remove" → sort + sweep; "minimum number of rooms/platforms/arrows/removals" → heap or sort by end; "overlap count at a time" → sweep line/difference array; "subtract/intersect two interval lists" → two pointers on sorted lists. **Google loves intervals, sweep line and graphs** (seniors' advice).

*(Document continues: Unit 9 Dynamic Programming onward.)*

## UNIT 9: Dynamic Programming

### 9.1 What is DP and when to use it

**Dynamic programming** solves a problem by breaking it into **overlapping subproblems**, solving each **once**, and storing the result. It applies when the problem has (1) **optimal substructure** (the optimal answer is built from optimal answers of subproblems) and (2) **overlapping subproblems** (naive recursion recomputes the same states, e.g. Fibonacci is O(2ⁿ) but with memoization O(n)).

**Signals:** "count the number of ways", "minimum/maximum cost/length/profit", "is it possible to...", choices at every step with small state, constraints around n ≤ 1000–5000 (O(n²)) or n × W ≤ 10⁶–10⁷.

### 9.2 The five-step framework (say this out loud)

1. **Define the state:** what does `dp[i]` / `dp[i][j]` *mean* (in words)?
2. **Recurrence (transition):** how does the state follow from smaller states? (Often: *choices* at this step.)
3. **Base cases.**
4. **Order of computation** (so dependencies are ready) or recursion + memo.
5. **Answer** location (`dp[n]`, max over `dp[i]`, `dp[n][m]`) and **space optimization** (rolling array if `dp[i]` only needs `dp[i-1]`).

**Top-down (memoization)** = recursion + cache; easy to write, computes only reachable states, recursion depth risk. **Bottom-up (tabulation)** = iterative table; no stack overflow, easier to optimize space. **Interview storytelling (Navi, Apple):** *brute-force recursion → identify repeated subproblems → add memoization → convert to tabulation → optimize space → mention a greedy/closed-form alternative if one exists.*

**Reconstructing the solution (not just its value; Google follow-up):** store a **parent/choice** array alongside `dp`, or walk backwards from the answer re-checking which transition produced it.

### 9.3 1-D DP

```cpp
// Climbing stairs (1 or 2 steps): ways(n) = ways(n-1) + ways(n-2) [Flipkart: and variations (1,2,3 steps; k steps)]
int climbStairs(int n) { int a = 1, b = 1; for (int i = 2; i <= n; i++) { int c = a + b; a = b; b = c; } return b; }   // O(n) time, O(1) space

// Min cost climbing stairs: cost[i] to leave step i; start at index 0 or 1;
reach the top   [Qualcomm GenAI]
int minCostClimbingStairs(const vector<int>& cost) {
    int n = cost.size(), prev2 = 0, prev1 = 0;                       // cost to stand on steps i-2, i-1
    for (int i = 2; i <= n; i++) {
        int cur = min(prev1 + cost[i-1], prev2 + cost[i-2]);
        prev2 = prev1; prev1 = cur;
    }
    return prev1;
}

// House Robber: can't rob adjacent houses. dp[i] = max(dp[i-1], dp[i-2] + a[i]) -> O(1) space   [Flipkart, Qualcomm]
int rob(const vector<int>& a) {
    int take = 0, skip = 0;                                          // best if we rob / don't rob the previous house
    for (int x : a) { int newTake = skip + x; skip = max(skip, take); take = newTake; }
    return max(take, skip);
}
// House Robber II (circular): max(rob(a[0..n-2]), rob(a[1..n-1])).  III (tree): return pair {rob, skip} from each node.

// Coin change: fewest coins to make `amount` (unbounded).  Beware INT_MAX + 1 overflow!   [Apple]
int coinChange(const vector<int>& coins, int amount) {
    const int INF = amount + 1;                                      // safe sentinel (no overflow)
    vector<int> dp(amount + 1, INF); dp[0] = 0;
    for (int a = 1; a <= amount; a++)
        for (int c : coins) if (c <= a) dp[a] = min(dp[a], dp[a - c] + 1);
    return dp[amount] >= INF ? -1 : dp[amount];                      // O(amount * coins)
}
// Number of WAYS (combinations, order doesn't matter): loop coins on the OUTSIDE, amounts ascending inside.
int coinWays(const vector<int>& coins, int amount) {
    vector<long long> dp(amount + 1, 0); dp[0] = 1;
    for (int c : coins) for (int a = c; a <= amount; a++) dp[a] += dp[a - c];
    return dp[amount];                                               // amounts outside, coins inside would count ORDERED sequences
}
// Apple walk-through: (1) recursive solve(amount) trying each coin, (2) memoize on amount, (3) tabulate. Say the tabulation exists even if you stop at memo.

// Longest Increasing Subsequence: O(n log n) with the "tails" array (patience sorting)
int lengthOfLIS(const vector<int>& a) {
    vector<int> tails;                                               // tails[k] = smallest tail of an increasing subsequence of length k+1
    for (int x : a) {
        auto it = lower_bound(tails.begin(), tails.end(), x);        // strictly increasing: lower_bound; non-decreasing: upper_bound
        if (it == tails.end()) tails.push_back(x); else *it = x;
    }
    return tails.size();                                             // (the O(n^2) DP: dp[i] = 1 + max dp[j] for j < i, a[j] < a[i])
}

// Word break: can s be split into dictionary words?  dp[i] = prefix of length i is breakable   [Navi]
bool wordBreak(const string& s, const vector<string>& dict) {
    unordered_set<string> words(dict.begin(), dict.end());
    int n = s.size(); vector<bool> dp(n + 1, false); dp[0] = true;
    for (int i = 1; i <= n; i++)
        for (int j = 0; j < i && !dp[i]; j++)
            if (dp[j] && words.count(s.substr(j, i - j))) dp[i] = true;
    return dp[n];                                                    // O(n^2 * L) with substr cost; use a trie or max word length to prune
}

// Decode ways ("12" -> AB or L): dp[i] = (valid single digit ? dp[i-1]) + (valid pair ? dp[i-2])
int numDecodings(const string& s) {
    int n = s.size(); vector<long long> dp(n + 1, 0); dp[0] = 1; dp[1] = s[0]
!= '0';
    for (int i = 2; i <= n; i++) {
```

### 9.4 Knapsack family

**0/1 knapsack:** each item used at most once. `dp[w]` = best value with capacity `w`. **Iterate capacity in DECREASING order** so an item isn't reused.

```cpp
int knapsack01(const vector<int>& wt, const vector<int>& val, int W) {
    vector<int> dp(W + 1, 0);
    for (size_t i = 0; i < wt.size(); i++)
        for (int w = W; w >= wt[i]; w--)                             // DOWNWARD: 0/1.   UPWARD would be unbounded (reuse allowed)
            dp[w] = max(dp[w], dp[w - wt[i]] + val[i]);
    return dp[W];                                                    // O(n * W) time, O(W) space
}
// Subset sum / partition equal subset sum: same loop with bool (or bitset<10001> bits; bits |= bits << x;)
bool canPartition(const vector<int>& a) {
    int total = accumulate(a.begin(), a.end(), 0); if (total % 2) return
false;
    vector<bool> dp(total / 2 + 1, false); dp[0] = true;
    for (int x : a) for (int s = total / 2; s >= x; s--) dp[s] = dp[s] || dp[s - x];
    return dp[total / 2];
}
```

**Unbounded knapsack / coin change** loops capacity ascending. **Meet-in-the-middle** for subset sum when n ≤ 40.

### 9.5 2-D DP: grids and strings

```cpp
// Unique paths in an m x n grid (right/down moves); with obstacles: dp = 0 on blocked cells.   O(mn), O(n) space
int uniquePaths(int m, int n) {
    vector<int> dp(n, 1);
    for (int row = 1; row < m; row++) for (int col = 1; col < n; col++)
dp[col] += dp[col - 1];
    return dp[n - 1];
}
// Minimum path sum: dp[r][c] = grid[r][c] + min(dp[r-1][c], dp[r][c-1]).

// Longest Common Subsequence: dp[i][j] = LCS of a[0..i) and b[0..j)
int lcs(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++)
        dp[i][j] = (a[i-1] == b[j-1]) ? dp[i-1][j-1] + 1 : max(dp[i-1][j], dp[i][j-1]);
    return dp[n][m];                                                 // O(nm); rolling rows -> O(min(n,m)) space
}
// Longest palindromic subsequence = LCS(s, reverse(s)).  Longest common SUBSTRING: dp = (equal) ? dp[i-1][j-1]+1 : 0, track the max.

// Edit distance (insert / delete / replace): dp[i][j] = min edits to turn a[0..i) into b[0..j)
int editDistance(const string& a, const string& b) {
    int n = a.size(), m = b.size();
    vector<vector<int>> dp(n + 1, vector<int>(m + 1, 0));
    for (int i = 0; i <= n; i++) dp[i][0] = i;                       // delete all
    for (int j = 0; j <= m; j++) dp[0][j] = j;                       // insert all
    for (int i = 1; i <= n; i++) for (int j = 1; j <= m; j++)
        dp[i][j] = (a[i-1] == b[j-1]) ? dp[i-1][j-1]
                                       : 1 + min({dp[i-1][j-1] /*replace*/, dp[i-1][j] /*delete*/, dp[i][j-1] /*insert*/});
```

### 9.6 Stock buy/sell series (state-machine DP)

Think of **states** (holding a stock or not, transactions used) and transitions per day.

```cpp
// At most k transactions   [Navi hard: "similar to stocks with k transactions but more conditions -> needed 3 states, did it with 3-D DP"]
int maxProfitK(int k, const vector<int>& prices) {
    int n = prices.size();
    if (k >= n / 2) { int p = 0; for (int i = 1; i < n; i++) p += max(0, prices[i] - prices[i-1]); return p; }   // unlimited
    vector<int> hold(k + 1, INT_MIN), cash(k + 1, 0);                // hold[t]: best balance while holding after t buys; cash[t]: not holding after t sells
    for (int price : prices)
        for (int t = 1; t <= k; t++) {
            cash[t] = max(cash[t], hold[t] + price);                 // sell today
            hold[t] = max(hold[t], cash[t - 1] - price);             // buy today
        }
    return cash[k];                                                  // O(nk); k = 2 is "Stock III"
}
// Cooldown: states {hold, sold (cooldown), rest}.  Transaction fee: subtract fee on sell.
// For "more conditions" (cooldown, fee, max holding days): define dp[day] [transactions][state], list transitions for every state, base cases, then roll dimensions.
```

### 9.7 Interval DP and game DP

```cpp
// Predict the Winner: players alternately take from either end; dp[i][j] = best (my score - opponent score) on a[i..j]   [SAP]
long long bestDifference(const vector<int>& a) {
    int n = a.size(); vector<vector<long long>> dp(n, vector<long long>(n, 0));
    for (int i = 0; i < n; i++) dp[i][i] = a[i];
    for (int len = 2; len <= n; len++)
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            dp[i][j] = max(a[i] - dp[i+1][j], a[j] - dp[i][j-1]);    // take left or right; the opponent then plays optimally
        }
    return dp[0][n-1];                                               // player 1 wins (or ties) iff >= 0
}
// SAP variation: the MAXIMUM SUM player 1 can get:  total = sum(a);  player1 = (total + dp[0][n-1]) / 2.
```

**Other interval DPs:** matrix-chain multiplication, burst balloons, palindrome partitioning, optimal BST (state = a range `[i, j]`, split point `k`, O(n³)).

### 9.8 DP on trees, bitmasks, digits

- **Tree DP:** compute `dp[node]` from children (house robber III, tree diameter, the "cut leaves" problem in Unit 6.7, minimum increments to equalize all root→leaf path sums: at each node, the best child path sum is the max; add `(max - childSum)` increments for each smaller child).
- **Bitmask DP:** state = subset of items as a bitmask: **TSP** `dp[mask][last]` O(2ⁿ·n²), assignment problems, "visit all nodes". Works for n ≤ 20.
- **Digit DP:** count numbers ≤ N with a digit property: state = (position, tight flag, extra state).

### 9.9 DP pitfalls and checklist

- Wrong **loop order** (0/1 vs unbounded knapsack; combinations vs permutations in coin change).
- **Initialization** (INF without overflow, base case row/col), **index shifting** (using `n + 1` sized tables).
- Forgetting the **answer may be anywhere** (e.g., max over all `dp[i]` in LIS-like problems).
- Memoization with **huge state** → use hash maps; recursion depth → convert to iterative.
- Always state **time and space** (`states × transitions`) and the space optimization.

*(Document continues: Unit 10 Graphs onward.)*

## UNIT 10: Graphs

Google's favourite topic (with intervals and sweep line). **A graph problem often hides in a grid, a set of dependencies, a network, or a state space** (board positions, word transformations). Learn to *model* first.

### 10.1 Representations

```cpp
int n = 6;                                              // vertices 0..n-1
vector<vector<int>> g(n);                               // adjacency list: O(V + E) memory (use for sparse graphs)
g[u].push_back(v); g[v].push_back(u);                   // undirected: add both directions
vector<vector<pair<int,int>>> wg(n);                    // weighted: wg[u].push_back({v, w})
// adjacency matrix: vector<vector<int>> m(n, vector<int>(n)); O(V^2) memory, O(1) edge test (dense graphs, Floyd-Warshall)
// edge list: vector<array<int,3>> edges; (Kruskal, Bellman-Ford)
```

- **Grid as a graph:** cell `(row, col)` has neighbors via direction arrays `dr[] = {-1,1,0,0}`, `dc[] = {0,0,-1,1}` (add 4 diagonals for 8-direction movement). Never build the explicit graph.
- **Terminology:** directed/undirected, weighted, degree, path, cycle, connected component, DAG (directed acyclic graph), tree = connected acyclic graph with V−1 edges.
- **Complexity:** BFS/DFS **O(V + E)**.

### 10.2 BFS and DFS

**BFS (queue)** explores level by level → gives the **shortest path in an unweighted graph**. **DFS (stack/recursion)** goes deep → connectivity, cycle detection, topological order, backtracking.

```cpp
// BFS shortest distances from `src` in an unweighted graph; also stores parents to rebuild the path
vector<int> bfs(const vector<vector<int>>& g, int src, vector<int>& parent) {
    int n = g.size(); vector<int> dist(n, -1); parent.assign(n, -1);
    queue<int> q; dist[src] = 0; q.push(src);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        for (int v : g[u]) if (dist[v] == -1) { dist[v] = dist[u] + 1;
parent[v] = u; q.push(v); }   // mark when PUSHING
    }
    return dist;                                         // dist == -1 means unreachable (disconnected components!)
}
// Path to t: follow parent[] from t back to src, then reverse.

// DFS (recursive); count connected components
void dfs(int u, const vector<vector<int>>& g, vector<bool>& seen) {
    seen[u] = true;
    for (int v : g[u]) if (!seen[v]) dfs(v, g, seen);
}
int components(const vector<vector<int>>& g) { vector<bool> seen(g.size(), false); int c = 0; for (int i = 0; i < (int)g.size(); i++) if (!seen[i]) {
dfs(i, g, seen); c++; } return c; }
// Deep recursion (1e5+) can overflow the stack: use an explicit stack.

// Number of islands (grid DFS/BFS)   [Qualcomm, Addverb, Oleria]
int numIslands(vector<vector<char>>& grid) {
    int rows = grid.size(), cols = grid[0].size(), count = 0;
    function<void(int,int)> sink = [&](int r, int c) {
        if (r < 0 || c < 0 || r >= rows || c >= cols || grid[r][c] != '1')
return;
        grid[r][c] = '0';                                // mark visited by sinking the land
        sink(r+1,c); sink(r-1,c); sink(r,c+1); sink(r,c-1);
    };
    for (int r = 0; r < rows; r++) for (int c = 0; c < cols; c++) if (grid[r]
[c] == '1') { count++; sink(r, c); }
```

### 10.3 BFS on grids and state spaces

```cpp
// Shortest path in a grid with obstacles, 8-direction movement   [Google: "minimum steps to reach the bottom corner"]
int shortestPath8(const vector<vector<int>>& grid) {          // 0 = free, 1 = blocked
    int rows = grid.size(), cols = grid[0].size();
    if (grid[0][0] || grid[rows-1][cols-1]) return -1;
    vector<vector<int>> dist(rows, vector<int>(cols, -1));
queue<pair<int,int>> q;
    dist[0][0] = 1; q.push({0, 0});                      // counts cells; use 0 to count steps
    while (!q.empty()) {
        auto [r, c] = q.front(); q.pop();
        if (r == rows - 1 && c == cols - 1) return dist[r][c];
        for (int dr = -1; dr <= 1; dr++) for (int dc = -1; dc <= 1; dc++) {
            int nr = r + dr, nc = c + dc;
            if ((dr || dc) && nr >= 0 && nc >= 0 && nr < rows && nc < cols && !grid[nr][nc] && dist[nr][nc] == -1) {
                dist[nr][nc] = dist[r][c] + 1; q.push({nr, nc});
            }
        }
    }
    return -1;
}
// Right/down only, blocked cells: reachability and step count = (rows - 1) + (cols - 1) whenever a path exists (every path has the same length); count paths with DP.
```

#### Multi-source BFS: start the queue with ALL sources at distance 0

The BFS wave expands from every source simultaneously, so `dist[x]` = distance to the **nearest** source. Use it for "nearest X", rotting oranges, walls and gates, ghosts, and **"farthest from all existing centers"**.

```cpp
// Place a new data center at the city that is as far as possible from all existing ones   [Google]
// Follow-ups: edge weights -> Dijkstra with all centers as sources; all
equally-farthest cities -> collect every city with the max distance;
// disconnected components: a component with NO data center is infinitely far -> ask the interviewer how to treat it.
vector<int> farthestCities(int n, const vector<vector<int>>& g, const
vector<int>& centers) {
    vector<int> dist(n, -1); queue<int> q;
    for (int c : centers) { dist[c] = 0; q.push(c); }    // multi-source BFS
    while (!q.empty()) { int u = q.front(); q.pop(); for (int v : g[u]) if
(dist[v] == -1) { dist[v] = dist[u] + 1; q.push(v); } }
    int best = 0; vector<int> cities;
    for (int v = 0; v < n; v++) {
        int d = dist[v] == -1 ? INT_MAX : dist[v];       // unreachable from every center = farthest (decide with the interviewer)
        if (d > best) { best = d; cities = {v}; } else if (d == best)
cities.push_back(v);
    }
    return cities;                                       // O(V + E);
weighted: multi-source Dijkstra O((V+E) log V)
}

// Man vs ghosts in a grid: ghosts move one step in 4 directions each second like the man   [Google: Sriya, Harshita]
//  (a) STATIONARY ghosts: ordinary BFS that treats ghost cells as walls;
rebuild the path from parents.
//  (b) MOVING ghosts at the same speed: ghosts expand like a BFS wave. Cell x is dangerous at time t if ghostDist[x] <= t
//      (a ghost can be there). Run multi-source BFS from all ghosts for ghostDist[], then BFS for the man where he may enter a
//      cell at time t+1 only if t + 1 < ghostDist[cell]. In an OPEN grid where he starts at a corner and the target is the opposite corner,
//      a ghost can always get to the target first, so it is impossible (the
```

**Word Ladder / state-space BFS** (Oleria): each word is a node; edges connect words differing in one letter. Build buckets keyed by wildcard patterns (`h*t`) so neighbors are found in O(L) instead of O(26L·|dict|). **Snakes and Ladders** (Oracle): nodes 1..100, edges to 1–6 steps ahead, with `jump[square]` redirecting snakes/ladders; BFS gives the **minimum dice rolls**. **Bishop on a chessboard** (NVIDIA): different square colors → impossible; same square → 0; same diagonal → 1; otherwise 2 (BFS over moves also works for obstacles). **Bus routes** (SAP): nodes = stops (or routes); BFS where one "edge" is a bus ride:

```cpp
bool canReach(const vector<vector<int>>& routes, int src, int dst) {      // can we get from stop src to stop dst?
    if (src == dst) return true;
    unordered_map<int, vector<int>> routesAt;                             // stop -> routes passing through it
    for (int r = 0; r < (int)routes.size(); r++) for (int stop : routes[r])
routesAt[stop].push_back(r);
    unordered_set<int> seenStops{src}, seenRoutes; queue<int> q; q.push(src);
    while (!q.empty()) {
        int stop = q.front(); q.pop();
        for (int r : routesAt[stop]) {
            if (!seenRoutes.insert(r).second) continue;                   // each bus route is boarded once
            for (int next : routes[r]) {
                if (next == dst) return true;
                if (seenStops.insert(next).second) q.push(next);
            }
        }
    }
    return false;                                                         // levels of this BFS = number of buses taken
}
```

### 10.4 Cycle detection and topological sort

```cpp
// Undirected graph cycle: DFS passing the parent (a visited neighbor that is not the parent => cycle), or DSU (edge joins two nodes already connected)
// Directed graph cycle: DFS with 3 colors (0 = new, 1 = on current path, 2 = done): reaching color 1 => back edge => cycle

// Topological sort (Kahn's algorithm, BFS on indegrees). Also detects cycles: if fewer than n nodes are output, there is a cycle.
vector<int> topoSort(int n, const vector<vector<int>>& g) {
    vector<int> indeg(n, 0), order; queue<int> q;
    for (int u = 0; u < n; u++) for (int v : g[u]) indeg[v]++;
    for (int u = 0; u < n; u++) if (indeg[u] == 0) q.push(u);
    while (!q.empty()) {
        int u = q.front(); q.pop(); order.push_back(u);
        for (int v : g[u]) if (--indeg[v] == 0) q.push(v);
    }
    return (int)order.size() == n ? order : vector<int>{};           // empty => cycle (e.g. impossible course schedule)
}
// DFS version: push u AFTER visiting all its children; reverse the finishing order.
// Uses: course schedule, build order, alien dictionary, longest path in a
```

### 10.5 Shortest paths

| Algorithm | Handles | Complexity |
|---|---|---|
| BFS | unweighted | O(V + E) |
| 0-1 BFS (deque) | weights 0 or 1 | O(V + E) |
| Dijkstra | non-negative weights | O((V + E) log V) with a heap |
| Bellman–Ford | negative weights, detects negative cycles | O(VE) |
| Floyd–Warshall | all pairs, negatives (no negative cycles) | O(V³) |

```cpp
// Dijkstra: always settle the closest unsettled vertex. Never use with negative edges.
vector<long long> dijkstra(const vector<vector<pair<int,int>>>& g, int src) {
    const long long INF = LLONG_MAX / 4;
    vector<long long> dist(g.size(), INF);
    priority_queue<pair<long long,int>, vector<pair<long long,int>>, greater<>> pq;
    dist[src] = 0; pq.push({0, src});
    while (!pq.empty()) {
        auto [d, u] = pq.top(); pq.pop();
        if (d > dist[u]) continue;                       // stale entry (lazy deletion)
        for (auto [v, w] : g[u])
            if (dist[u] + w < dist[v]) { dist[v] = dist[u] + w;
pq.push({dist[v], v}); }
    }
    return dist;
}
// Why it works: when u is popped, no shorter path exists because all other candidates are >= d and edges are non-negative.

// Bellman-Ford: relax every edge V-1 times; a further improvement on the V- th pass => negative cycle
bool bellmanFord(int n, const vector<array<int,3>>& edges, int src, vector<long long>& dist) {
    dist.assign(n, LLONG_MAX / 4); dist[src] = 0;
    for (int i = 0; i < n - 1; i++) for (auto [u, v, w] : edges) if (dist[u]
+ w < dist[v]) dist[v] = dist[u] + w;
    for (auto [u, v, w] : edges) if (dist[u] + w < dist[v]) return false;
// negative cycle reachable
    return true;
```

**Variations and modelling (Google):**

- **Faulty nodes, can't visit** (is B reachable from A?): BFS that skips faulty nodes. **Minimum number of edges:** BFS distance. **Faulty nodes can be repaired for cost C each, minimum total cost:** shortest path with **node weights** (0 for healthy nodes, C for faulty, charged when entering the node): Dijkstra on `cost[v] = faulty[v] ? C : 0` (or 0-1 BFS when C is 1). **Repair costs C but travelling is free:** the same, but the edge cost is 0 (only the count of faulty nodes on the path matters).
- **Alice and Bob must reach a common destination D, minimizing the number of UNIQUE edges used (shared hops count once):** the cheapest meeting structure is two paths that **merge at some node X and continue together to D**: cost(D) = min over X of `dA[X] + dB[X] + dX[D]` (three BFS runs: from A, from B, and from D). If D may be chosen freely, the best is any node on a shortest A–B path with cost `dist(A, B)` (Alice and Bob simply meet each other); if D is fixed/not on that path, use the three-BFS formula (a Steiner tree with 3 terminals).
- **Routers with a common transmission range r (message hops between routers within Euclidean distance r):** is the destination reachable? Build edges for `dist² <= r²` (compare squared distances) and BFS/DSU. **Smallest r that works** ("optimal transmission rate"): **binary search on r** with a BFS feasibility check, or a **minimax path** = Dijkstra where the path cost is the **maximum edge** (or Kruskal on edges sorted by length until source and destination become connected; the last edge added is the answer). **"Each router sends only to its closest router"**: every router has one outgoing pointer (functional graph): follow `next[]` from the source until you hit the destination or revisit a node.
- **0-1 BFS:** `deque`; push front for weight-0 edges, back for weight-1 edges.

### 10.6 Union–Find (Disjoint Set Union, DSU)

Maintains a partition of elements into sets with **`find`** (which set?) and **`unite`** (merge sets) in **near-constant amortized time O(α(n))** using **path compression** and **union by size/rank**.

```cpp
struct DSU {
    vector<int> parent, sz; int components;
    DSU(int n) : parent(n), sz(n, 1), components(n) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) { return parent[x] == x ? x : parent[x] = find(parent[x]); }      // path compression
    bool unite(int a, int b) {
        a = find(a); b = find(b);
        if (a == b) return false;                         // already connected (a cycle if this was an edge)
        if (sz[a] < sz[b]) swap(a, b);
        parent[b] = a; sz[a] += sz[b]; components--;      // attach the smaller tree under the bigger
        return true;
    }
};
```

**Uses:** connected components with **dynamic edge additions**, cycle detection in undirected graphs, **Kruskal's MST**, accounts merge, number of provinces, grid problems with merging ("islands II"), equivalence relations, offline connectivity. (FinBox: a hard problem solved with DSU, then space optimization based on constraints.)

### 10.7 Minimum spanning tree (MST)

A spanning tree of a connected weighted undirected graph with minimum total weight (V−1 edges). **Cut property:** the lightest edge crossing any cut belongs to some MST. **Cycle property:** the heaviest edge on a cycle is not needed.

```cpp
// Kruskal: sort edges by weight, add an edge if it joins two different components (DSU). O(E log E)
long long kruskal(int n, vector<array<int,3>> edges) {            // each
edge {w, u, v}
    sort(edges.begin(), edges.end());
    DSU dsu(n); long long total = 0;
    for (auto [w, u, v] : edges) if (dsu.unite(u, v)) total += w;
    return total;                                                 // disconnected graph => minimum spanning FOREST (components > 1)
}
// Prim: grow a tree from any vertex, repeatedly add the cheapest edge leaving the tree (priority queue): O(E log V); good for dense graphs.
```

### 10.8 Other graph topics to recognize

- **Bipartite check:** BFS/DFS 2-coloring; fails on an odd cycle.
- **Bridges and articulation points:** DFS with discovery time and low-link values (`low[v] > disc[u]` ⇒ edge (u, v) is a bridge).
- **Strongly connected components:** Kosaraju (two DFS passes, one on the transposed graph) or Tarjan (single DFS with a stack).
- **Eulerian path:** all degrees even (circuit) or exactly two odd (path) → Hierholzer. **Hamiltonian path:** NP-hard (bitmask DP).
- **Clone graph:** DFS/BFS with a `map<Node*, Node*>`. **Graph valid tree:** `edges == n - 1` and connected (DSU or DFS).
- **Implicit graphs:** puzzles (sliding tiles), knight moves, "minimum operations to transform A into B": BFS over states.

*(Document continues: Unit 11 Sorting, Math, Bit Tricks, Design Problems; then PYQs.)*

## UNIT 11: Sorting, Math, Advanced Structures and Design Problems

### 11.1 Sorting algorithms

| Algorithm | Best | Average | Worst | Space | Stable | Notes |
|---|---|---|---|---|---|---|
| Bubble / Insertion / Selection | O(n) / O(n) / O(n²) | O(n²) | O(n²) | O(1) | B, I yes; S no | Insertion is great for small or nearly-sorted input |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Linked lists, external sorting, counting inversions |
| Quick sort | O(n log n) | O(n log n) | O(n²) | O(log n) stack | No | Fastest in practice; random pivot avoids the worst case |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | In place, guaranteed bound, poor cache behaviour |
| Counting / Radix / Bucket | O(n + k) | O(n + k) | O(n + k) | O(n + k) | Yes | Non-comparison; integers in a small range |
| std::sort |  | introsort (quick + heap + insertion) | O(n log n) | O(log n) | No | std::stable_sort is stable |

**Lower bound:** any comparison sort needs Ω(n log n) comparisons. **Stable** = equal keys keep their original order (important when sorting by several keys in turn).

```cpp
// Merge sort (also the basis for counting inversions: count when an element from the right half is taken first)
void mergeSort(vector<int>& a, int lo, int hi, vector<int>& tmp) {
    if (hi - lo <= 1) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(a, lo, mid, tmp); mergeSort(a, mid, hi, tmp);
    merge(a.begin() + lo, a.begin() + mid, a.begin() + mid, a.begin() + hi, tmp.begin() + lo);   // stable merge
    copy(tmp.begin() + lo, tmp.begin() + hi, a.begin() + lo);
}

// Quicksort with a random pivot and Lomuto partition (average O(n log n));
3-way partition handles many duplicates
int partition(vector<int>& a, int lo, int hi) {
    swap(a[lo + rand() % (hi - lo + 1)], a[hi]);         // random pivot
    int pivot = a[hi], i = lo;
    for (int j = lo; j < hi; j++) if (a[j] < pivot) swap(a[i++], a[j]);
    swap(a[i], a[hi]);
    return i;
}
void quickSort(vector<int>& a, int lo, int hi) {
    if (lo >= hi) return;
    int p = partition(a, lo, hi);
    quickSort(a, lo, p - 1); quickSort(a, p + 1, hi);   // recurse on the smaller part first to bound the stack depth to O(log n)
}
// Quickselect (k-th smallest) = the same partition, recurse into ONE side
```

**Custom comparators:** must define a **strict weak ordering** (irreflexive, transitive); using `<=` in a comparator can crash `std::sort`. Sort by multiple keys: `[](auto& a, auto& b){ return tie(a.x, b.y) < tie(b.x, a.y); }`.

#### External sorting (FinBox: "huge unsorted array on HDD, little RAM")

1. **Run generation:** read chunks that fit in RAM (size M), sort each in memory, write each sorted **run** to disk: `N/M` runs.
2. **K-way merge:** read the first block of each run into an input buffer and merge with a **min-heap** of size k, writing the output through an output buffer. With `k ≈ M/B - 1` (B = block size) a **single merge pass** is possible; otherwise merge in several passes.
3. **Cost** is dominated by disk I/O: about `2N/B · (1 + log_{M/B}(N/M))` block transfers. Use **sequential** I/O and **large buffers**; tune `M` and `B`. This is the same idea as the DBMS "external merge sort".

### 11.2 Math toolkit

```cpp
long long gcd(long long a, long long b) { return b ? gcd(b, a % b) : a; }
// Euclid, O(log min(a,b))
long long lcm(long long a, long long b) { return a / gcd(a, b) * b; }
// divide first to avoid overflow

bool isPrime(long long n) {
// O(sqrt n)   [Head Digital]
    if (n < 2) return false;
    for (long long i = 2; i * i <= n; i++) if (n % i == 0) return false;
// i <= n/i avoids overflow for huge n
    return true;
}
vector<bool> sieve(int n) {
// all primes <= n in O(n log log n)
    vector<bool> prime(n + 1, true); prime[0] = prime[1] = false;
    for (long long i = 2; i * i <= n; i++) if (prime[i]) for (long long j = i
* i; j <= n; j += i) prime[j] = false;
    return prime;
}

const long long MOD = 1e9 + 7;
long long power(long long base, long long exp, long long mod = MOD) {
// fast exponentiation, O(log exp)
    long long result = 1; base %= mod;
    while (exp) { if (exp & 1) result = result * base % mod; base = base *
base % mod; exp >>= 1; }
    return result;
}
// Modular inverse (mod is prime): power(a, mod - 2).  nCr mod p: precompute factorials and inverse factorials.
// Modular arithmetic: (a + b) % m, (a * b) % m are safe step by step;
subtraction: ((a - b) % m + m) % m.

// Perfect squares (fewest squares summing to n): DP  dp[i] = 1 + min dp[i - j*j]   O(n sqrt n)   [Apple: LeetCode 279]
int numSquares(int n) {
    vector<int> dp(n + 1, INT_MAX); dp[0] = 0;
    for (int i = 1; i <= n; i++) for (int j = 1; j * j <= i; j++) dp[i] = min(dp[i], dp[i - j * j] + 1);
    return dp[n];                                        // (Lagrange: the answer is always <= 4)
}

// Josephus problem: n people in a circle, every k-th is eliminated; who survives?   [SAP]  O(n) recurrence (0-indexed)
int josephus(int n, int k) { int survivor = 0; for (int i = 2; i <= n; i++)
survivor = (survivor + k) % i; return survivor; }
// Simulation with a list/queue is O(nk); a Fenwick/segment tree or order- statistic structure gives O(n log n); k = 2: 2*(n - 2^floor(log2 n)) + 1 (1- indexed)

// Bulbs behind a series of n switches where each second the first switch
```

**Other quick facts:** number of trailing zeros of n! = Σ floor(n/5^i); digits of n = floor(log10 n) + 1; check overflow before `a * b` (use `__int128` or `a > LLONG_MAX / b`); reverse an integer: check `INT_MAX/10` before multiplying; random number generator from scratch:

**LCG** `x = (a·x + c) mod m` (`a = 1103515245, c = 12345, m = 2³¹`), **reservoir sampling** to pick uniformly from a stream (keep the i-th item with probability 1/i); **Fisher– Yates shuffle** for uniform permutations.

### 11.3 Range-query structures

**Fenwick tree (Binary Indexed Tree):** prefix sums with point updates, O(log n), tiny code.

```cpp
struct Fenwick {
    vector<long long> t; int n;
    Fenwick(int n) : t(n + 1, 0), n(n) {}
    void add(int i, long long delta) { for (i++; i <= n; i += i & -i) t[i] += delta; }          // 0-indexed point update
    long long prefix(int i) { long long s = 0; for (i++; i > 0; i -= i & -i) s += t[i]; return s; }   // sum of [0..i]
    long long range(int l, int r) { return prefix(r) - (l ? prefix(l - 1) :
0); }
};
```

**Segment tree:** range sum/min/max/gcd with point or lazy range updates, O(log n) each.

```cpp
struct SegTree {                                         // iterative, range sum with point update
    int n; vector<long long> t;
    SegTree(const vector<int>& a) : n(a.size()), t(2 * a.size()) {
        for (int i = 0; i < n; i++) t[n + i] = a[i];
        for (int i = n - 1; i > 0; i--) t[i] = t[2 * i] + t[2 * i + 1];
    }
    void update(int i, int v) { for (t[i += n] = v; i > 1; i >>= 1) t[i >> 1]
= t[i] + t[i ^ 1]; }
    long long query(int l, int r) {                      // [l, r)
        long long s = 0;
        for (l += n, r += n; l < r; l >>= 1, r >>= 1) { if (l & 1) s += t[l++]; if (r & 1) s += t[--r]; }
        return s;
    }
};
```

**Sparse table:** O(1) range-min on static arrays after O(n log n) build. Use these for "k-th rank", counting smaller elements to the right, inversions, calendar booking, online rank queries (MathWorks: `getFirstRank / getLastRank / getNthRank` → keep scores in a sorted structure or a Fenwick tree over score values, then answer by prefix counts).

### 11.4 Data-structure design problems

**Pattern:** list the operations and the required complexity, then choose the data structure that makes the hardest operation cheap (hash map for lookup, heap/ordered set for min/expiry, linked list/deque for order, array + swap-with-last for O(1) deletion).

```cpp
// Insert / delete / getRandom in O(1) average   [SAP: "CRUD in O(1) and a random element"]
class RandomizedSet {
    vector<int> items; unordered_map<int,int> pos;       // value -> index in items
public:
    bool insert(int v) { if (pos.count(v)) return false; pos[v] = items.size(); items.push_back(v); return true; }
    bool erase(int v) {
        auto it = pos.find(v); if (it == pos.end()) return false;
        int last = items.back(); items[it->second] = last; pos[last] = it-
>second;   // move the last element into the hole
        items.pop_back(); pos.erase(v); return true;
    }
    int getRandom() { return items[rand() % items.size()]; }
};

// Expiring map: put(key, value, ttl), get(key) returns the value only if not expired.   [SAP]
// Lazy expiry on get + a min-heap of (expiry, key, version) to purge in the background. Thread-safe with a mutex (or sharded locks for throughput).
class ExpiringMap {
    struct Entry { int value; long long expiresAt; };
    unordered_map<int, Entry> data;
    priority_queue<tuple<long long,int,long long>, vector<tuple<long
long,int,long long>>, greater<>> heap;   // (expiry, key, expiry-at-insert)
    mutex m;
    void purge(long long now) {
        while (!heap.empty() && get<0>(heap.top()) <= now) {
            auto [exp, key, stamp] = heap.top(); heap.pop();
            auto it = data.find(key);
            if (it != data.end() && it->second.expiresAt == stamp)
data.erase(it);   // ignore stale heap entries (key was overwritten)
        }
    }
public:
    void put(int key, int value, long long ttl, long long now) {
        lock_guard<mutex> g(m); purge(now);
        data[key] = {value, now + ttl}; heap.push({now + ttl, key, now + ttl});
    }
    optional<int> get(int key, long long now) {
        lock_guard<mutex> g(m);
        auto it = data.find(key);
        if (it == data.end() || it->second.expiresAt <= now) return nullopt;
// lazy expiry check
        return it->second.value;
    }
};
// High throughput / limited memory: shard the map by hash(key) with one lock per shard, run purge in a background thread, bound the heap size,
// store timestamps as 64-bit ints, and use a timing wheel when all TTLs are similar (O(1) expiry).

// Sliding-window rate limiter: per-user queue of timestamps (premium 50 per window, normal 20)   [Typeface]
class RateLimiter {
    unordered_map<string, deque<long long>> hits; long long windowMs; mutex
m;
public:
    RateLimiter(long long w) : windowMs(w) {}
    bool allow(const string& user, int limit, long long nowMs) {
        lock_guard<mutex> g(m);
        auto& q = hits[user];
        while (!q.empty() && nowMs - q.front() >= windowMs) q.pop_front();
// drop timestamps outside the window
        if ((int)q.size() >= limit) return false;
        q.push_back(nowMs); return true;
// O(1) amortized
    }
};
// Token bucket: tokens refill at rate r up to capacity B; a request spends 1 token (allows bursts, O(1) memory per user).

// Time-based key-value store: set(key, value, t) with increasing t; get(key, t) = value at the latest time <= t
//   map<string, vector<pair<int,string>>> + upper_bound on the timestamp: O(log n).
// Hit counter (hits in the last 5 minutes): deque of timestamps or a circular array of 300 buckets.
// Autocomplete: trie + top-k per node (or DFS + heap).   Twitter feed: k-way
```

*(Document continues: Unit 12 PYQs with solutions, Unit 13 expected problems and the revision checklist.)*

## UNIT 12: Previous-Year Questions With Solutions (Company by Company)

*Each entry: **the problem** → **idea** → **complexity** → where the full code is (Unit.section). For problems solved earlier in these notes only a pointer is given; novel ones have code here. **Practise saying the approach in 60 seconds, then code it.***

### GOOGLE (3 rounds of 45 min DSA + 15 min Googliness)

**G1. Android Unlock Patterns (LeetCode 351).** Count patterns of length m..n on a 3×3 keypad where a move between two keys that pass over a third requires that key already visited. **Backtracking** with a `skip[a][b]` table (e.g. `skip[1][3] = 2`, `skip[1][9] = 5`); DFS from each key with a visited array; **symmetry** reduces work: count from key 1 ×4 (corners), key 2 ×4 (edges), key 5 ×1. O(9!) worst case. (Unit 7.2)

**G2. Similar movies:** *n movies with ratings; pairs of "similar" movies (similarity is transitive); for a query movie return the k highest-rated similar movies (excluding itself).* Similarity classes = **connected components**: build them with **DSU** (or DFS), and for each component keep its movies **sorted by rating descending** (built once, O(n log n)). Query: `find(movie)` → component list → walk the first k+1 entries skipping the query movie: O(α(n) + k). If similarity pairs arrive online, keep per-component max-heaps or merge sorted lists (small-to-large). Clarify: ties, k larger than the component, query movie not present.

**G3. Farthest data center** (multi-source BFS; weights → Dijkstra; all equally-farthest cities; disconnected components). (Unit 10.3)

**G4. Faulty nodes / reachability / min cost / repair cost C / Alice and Bob unique edges.** (Unit 10.5)

**G5. Distinct-element "k-window" of two lists** *(window of a list = distinct elements among its first K elements; modify list2 so the K-windows of both lists share no element; optimize space; variation: n lists and a distance d so that a list's K-window shares nothing with any of the previous d lists).*

```cpp
vector<int> separateWindows(const vector<int>& l1, vector<int> l2, int k) {
    unordered_set<int> forbidden(l1.begin(), l1.begin() + min<int>(k, l1.size()));   // values in list1's window
    unordered_map<int,int> replacement;                  // original conflicting value -> fresh value (same value maps consistently)
    unordered_set<int> inWindow2;                        // values already placed in list2's window
    int fresh = 1;
    auto nextFresh = [&]() { while (forbidden.count(fresh) || inWindow2.count(fresh)) fresh++; return fresh++; };
    for (int i = 0; i < min<int>(k, l2.size()); i++) inWindow2.insert(l2[i]);
    for (int i = 0; i < min<int>(k, l2.size()); i++)
        if (forbidden.count(l2[i])) {
            if (!replacement.count(l2[i])) replacement[l2[i]] = nextFresh();
            l2[i] = replacement[l2[i]];                  // modify in place (space-optimized): O(k) extra
        }
    return l2;                                           // O(k) time and space (only the first k elements matter)
}
// n lists with distance d: keep a COUNT map of values currently in the windows of the previous d lists (add the new list's window, remove the one that
// falls out of distance d). For each new list, replace conflicting values with fresh ones (fresh values must also avoid the new list's own values).
// Space: O(d*k) for the sliding window of counts. State the clarifications: may values repeat inside a window? Do you minimise the number of changes?
```

**G6. Ghost grid, matrix reach, 8-direction BFS, moving ghosts.** (Unit 10.3) For "right/down only with blocked cells": reachability by DP/BFS; **steps = rows + cols − 2** edges (every path has the same length).

**G7. Meetings with Do-Not-Schedule blocks; multiple overlapping DNS blocks; hours with at least P people free; car garage counts; triples from three sorted arrays.** (Unit 8.3)

**G8. Routers with a transmission range:** *A(0,0), B(0,7), C(0,17), D(11,0), range 10: can the signal reach D?* Edges when distance ≤ 10: A–B = 7 ✓, B–C = 10 ✓, but A–D = 11, B–D = √170 ≈ 13.04, C–D ≈ 20.2 are > 10, so **D is unreachable → false**. Follow-ups: closest-router-only forwarding (follow `next[]` pointers), minimum hops (BFS), best common rate (binary search/minimax, Dijkstra). (Unit 10.5)

**G9. Weighted tree: cut edges so that every leaf is separated from the root with minimum total weight.** (Unit 6.7) **G10. Exponential backtracking on a matrix + reconstruct the optimal path from its score; rearrange an N×M array so no subarray has duplicates; KMP modifications and online KMP.** Backtracking + reconstruction: Unit 7.2. Rearrangement: clarify what "subarray" means (rows/columns/neighbors). For *no repeated value in any row or column*, a necessary condition is that every value occurs at most min(N, M) times; place values grouped by frequency along **generalized diagonals** (cell (r, (r + shift) mod M)) or fall back to backtracking with pruning; for *no equal neighbors*, use the **reorganize-string heap method** (always place the most frequent remaining value that differs from the left/up neighbors). KMP online: Unit 2.6.

**G11. Large number index; second-largest follow-up; parking-lot count; API with `startQuery` / `continueQuery`; stock profit with FIFO; meeting slots; ≥ P people.**

- *Large number:* Unit 2.4 (`dominantIndex`). Follow-up: track the top **three** values.
- *Parking lot:* Unit 8.3 (difference array / sweep line).
- *Paginated API, return every photo with relevancy > 0.9, then the top-k:*

```cpp
vector<string> fetchRelevant(Query q, double threshold) {
    vector<string> result;
    QueryResponse r = startQuery(q);
    while (true) {
        for (int i = 0; i < r.num_photos; i++) if (r.relevancy[i] >
threshold) result.push_back(r.photoIds[i]);
        if (r.continueToken.empty()) break;              // the API signals the end with a null/empty token
        r = continueQuery(r.continueToken);              // fetch the next page
    }
    return result;                                       // O(total photos);
handle errors/retries and an empty first page
}
// Top-k by relevancy: keep a MIN-heap of size k keyed on relevancy while paging: O(N log k) time, O(k) memory (never store all pages).
```

- *Stock transactions with FIFO lots:* per symbol keep a **queue of lots (qty, price)**; a sell consumes lots from the front and realizes `qty * (sellPrice - lotPrice)`:

```cpp
struct Lot { long long qty; double price; };
unordered_map<string, deque<Lot>> lots; double realized = 0;
void buy(const string& sym, long long q, double p) { lots[sym].push_back({q, p}); }
void sell(const string& sym, long long q, double p) {
    auto& dq = lots[sym];
    while (q > 0 && !dq.empty()) {
        long long take = min(q, dq.front().qty);
        realized += take * (p - dq.front().price);
        dq.front().qty -= take; q -= take;
        if (dq.front().qty == 0) dq.pop_front();
    }                                                    // if q > 0 here: selling more than owned -> reject/short; ask
}
// Example: buy G 100@7, buy G 200@8, buy A 50@6, sell G 60@5 (-120), sell G 50@9 (+80 +10)  => realized = -30
```

Ask clarifying questions first (fees, short selling, precision: use integers for cents).

**Googliness:** prepare STAR stories for disagreement, prioritizing multiple projects, urgent help requests, accomplished/not accomplished ambitions, feedback, missed deadlines.

### MICROSOFT

- **Merge intervals** (8.2); **count zeros in a sorted 1s-then-0s array** → binary search for the first 0 (3.1); follow-up system design (chess board classes).
- **Bucket with capacity D** → binary search on x (3.2); **Spiral matrix** (2.5); **two mirror trees, iterative** (6.3).
- **Puzzle: 25 horses, 5 per race, find the 3 fastest** → **7 races**; **Permutation Sequence** (7.2); OS/CN questions.
- **Minimum number of strings to form the target (like Word Break, minimize count):** `dp[0] = 0; dp[i] = min(dp[j] + 1)` over `j < i` where `target.substr(j, i - j)` is in the set; O(n² · L) in 30 min. Count-ways version: sum instead of min.
- **Print the diagonals of a matrix** (2.5). **Minimum refueling stops** (8.1). **Rotate array; reverse words in a string** in optimised form, no brute force (2.4, 2.6). **Project explanation + 1 DSA** rounds.

### APPLE

- **Longest palindrome from letter frequencies (array of 26):** `length = Σ (count / 2) * 2 + (any count is odd ? 1 : 0)`. To *print one palindrome*: build the left half with `count/2` of each letter, put one odd letter in the middle, mirror the left half. O(26 + n).

    **Longest consecutive sequence** (2.3); **product of array except self** (2.3). Explain

    ordered vs unordered containers (red-black tree vs hash).
- **Task scheduling system (design + code):** two queues: **priority tasks** are executed first, always preempting; **regular tasks** keep FIFO order. `submit(task)`: if priority → `priorityQ.push`, else `regularQ.push`; the CPU loop: `if (!priorityQ.empty()) run(priorityQ.pop()) else if (!regularQ.empty()) run(regularQ.pop())`. If a regular task is running when a priority task arrives, **preempt** it (save remaining time and put it back at the *front* of the regular queue). Discuss thread safety (mutex + condition variable), starvation of regular tasks, aging.
- **Pseudo-code TC/SC questions; tree traversal conversions (pre+in → post), prefix/postfix expression questions; Perfect Squares** (6.5, 11.2); **bulb switches** (11.2); **LCA in an n-ary custom topology in O(H); balance parentheses with O(1) space** (6.4, 5.1); **stack implementation variations (LC 155, LC 1381: Design a Stack With Increment Operation: keep `inc[i]` lazily and apply on pop), coin change** (9.3).

### ORACLE

- **Top view of a binary tree; print each column in reverse order** (6.2); **longest substring without repeating characters and variations** (2.2); **intersection of two linked lists; copy list with random pointer** (4.4).
- **Replace 6→3 and 3→6 in a big number:** treat the number as a *string* and swap in one pass (O(n)); **count occurrences of a word in a large file** → stream the file in chunks with **KMP** (carry the automaton state `j` across chunk boundaries) or a rolling hash; **pyramid of numbers `1 / 1 2 / 1 2 3 ...` and the median of odd-length rows**: row *i* is `1..i`, so for odd *i* the median is `(i + 1) / 2`: no need to build the pyramid.
- **Stack with `popAll(k)`; index of an element in the sorted array; next greater number (next permutation); LRU/Singleton** (5.1, 3.3, 2.4, 5.5).
- **Sudoku validity/solver; heap deletion and number of comparisons; stock buy/sell I and II** (2.5, 7.2, 5.4, 8.1; for "at most one transaction" track `minPrice` and `best = max(best, price - minPrice)`).
- **Rotated array search; longest valid parentheses; word frequency in best/worst complexity; merge sort; all combinations summing to a target** (3.1, 5.1, 2.6, 11.1, 7.2).
- **Reverse a list of words with no loops and no storing the whole input:** use **recursion for input**: `read()` reads one word, recurses to read the next, and **prints on the way back** (so the output is reversed); pass the previous word's length down to decide whether to reverse the *current* word; reverse a word recursively: `rev(s) = rev(s.substr(1)) + s[0]`, base case length ≤ 1. Dry-run the call stack.
- **Largest BST subtree and deleting it** (6.6); **anagram check; sum of salaries of all employees under a manager:** build `children[manager]` lists, then **DFS/BFS** from the given manager summing salaries (include the entire hierarchy, not just direct reports; iterative to avoid deep recursion; DSU is possible but unnecessary).
- **Kth largest (heap), right diagonal from (n−1, 0), even/odd without arithmetic (`x & 1`)** (5.4, 2.5, C/C++ notes 9.3); **first/last occurrence of x in a sorted array; "count-and-say" style next number (113225 → "12 3 1 2 2 5 1"); singleton; random number generator** (3.1, 11.2).
- **Koko bananas; min swaps to group all 1s in a circular binary array:** `ones = total 1s`; slide a window of length `ones` over the array concatenated with itself (or use modulo indexing), find the **maximum number of 1s in a window**; answer = `ones - maxOnes`. O(n). (3.2)

### QUALCOMM

- **Level-order from the leaves up** (6.1); **delete the k-th node from the end** (4.3); **3 ants on a triangle puzzle** (probability they don't collide = 2/8 = 1/4); **set bits i..j; count pairs sharing a digit** (C/C++ notes 9.5, 9.10).
- **Stock II & III, remove nth from end, connect ropes, next higher number with same set bits, reverse binary representation** (9.6, 4.3, 5.4, C/C++ 9.7–9.8).
- **Rotate matrix; pairwise swap; merge sorted lists; 2D array with `new`; set/clear/toggle bits; swap bits** (2.5, 4.2, 4.4, C/C++ Units 6, 9).
- **Longest substring with k unique characters** (2.2); **left view of a tree; level order from the bottom; stack from 2 queues; largest rectangle in a histogram** (6.2, 6.1, C++ 13.5, 5.2).
- **Number of islands; min cost climbing stairs; house robber in O(1) space; Library Management LLD** (10.2, 9.3, OOP Unit 13). **Search in rotated array; implement hashing from scratch (chaining → open addressing → cuckoo); implement a mutex** (3.1, DBMS 8.5, OS 6).
- **Print diagonals / doubly linked list tasks** (2.5, C++ 13.3).

### NAVI

- **Jump Game, Jump Game II** (8.1) tell the recursion → memo → tabulation → greedy story. **K closest elements; lower bound of x** (3.3).
- **Minimum total increments so every root-to-leaf path has equal score:** post-order DFS; for each node compute the maximum child path sum `best`; every child with a smaller path sum needs `best - childPath` increments (applied on the child's edge/node); return `val + best`. O(n).

```cpp
long long balance(TreeNode* n, long long& increments) {
    if (!n) return 0;
    if (!n->left && !n->right) return n->val;
    long long l = n->left ? balance(n->left, increments) : -1, r = n->right ?
balance(n->right, increments) : -1;
    long long best = max(l, r);
    if (l >= 0) increments += best - l;                  // raise the weaker side up to the stronger one (increments can be any value)
    if (r >= 0) increments += best - r;
    return n->val + best;
}
```

- **Word break** (9.3); **Avoid Flood in the City (LC 1488):** greedy with a set of dry days: when it rains on a full lake again, use the **earliest dry day after its previous rain** (binary search in a `set<int>` of dry days) for that lake. O(n log n).
- **2D prefix sums:** `pre[r+1][c+1] = a[r][c] + pre[r][c+1] + pre[r+1][c] - pre[r][c]`; rectangle sum `(r1,c1)-(r2,c2)` = `pre[r2+1][c2+1] - pre[r1][c2+1] - pre[r2+1][c1] + pre[r1][c1]`; early termination/micro-optimizations in matrix scans.
- **Maximum palindromic substring; Manacher's algorithm** (2.6). **Best team with no conflicts (LC 1626, basketball):** sort players by `(age, score)`; then it is the **maximum-sum non-decreasing subsequence** of scores: `dp[i] = score[i] + max dp[j]` for `j < i` with `score[j] <= score[i]`; O(n²).
- **Stocks with k transactions + extra conditions** (9.6); **binary search on the answer (Koko-like)** (3.2).

### FLIPKART

- **Next Greater Element II; House Robber** (5.2, 9.3); **Maximum Sum Combinations (top K sums of `a[i] + b[j]`):** sort both descending; max-heap seeded with `(a[0] + b[0], 0, 0)`; pop and push `(i+1, j)` and `(i, j+1)` with a visited set: O(K log K). Arrays of different sizes just change the bounds. **Koko** (3.2).
- **BST: N elements closest to K** (6.6); **routers on a plane with range k** (10.5); **min-heap questions; Climbing Stairs and variations** (5.4, 9.3).

### SAP LABS

- **Valid BST; reverse a sentence word by word** (6.6, 2.6); **replace elements by their rank** (sort a copy, map value → rank by position among distinct values: O(n log n)); **max subarray; reverse a linked list** (2.3, 4.2).
- **Predict the Winner variation (max sum of player 1); find the cycle start and prove it; LRU without a DLL; stack with kth max; expand "2(3{})"; LFU; Josephus** (9.7, 4.3, 5.5, 5.1, 11.2).
- **Buses reachability** (10.3); **Min/Max stack; decode string (LC 394); implement `getMin/getMax`** (5.1); **Expiring map, scheduling algorithm, thread-safe design** (11.4).

### FINBOX

- **Monotonic stack (medium) + hard with DSU + space optimization by constraints** (5.2, 10.6). **Triplets in a sorted array forming a geometric progression:**

```cpp
long long countGPTriplets(const vector<long long>& a) {          // i < j < k with a[j]^2 == a[i]*a[k]; duplicates allowed
    unordered_map<long long,long long> right;                  // counts of values at indices > j
    for (long long x : a) right[x]++;
    long long count = 0;
    for (size_t j = 0; j < a.size(); j++) {
        right[a[j]]--;                                          // a[j] becomes the middle: remove it from the right side
        for (size_t i = 0; i < j; i++)
            if (a[i] != 0 && a[j] % a[i] == 0) count += right[a[j] / a[i] *
a[j]];   // ratio r = a[j]/a[i]; need a[j]*r on the right
    }
    return count;                                               // O(n^2)
}
```

- **An array with exactly two elements out of place: find and swap them to sort it:** scan once; `first` = index of the first descent's larger element, `second` = index of the last descent's smaller element; swap. O(n):

```cpp
void fixSwapped(vector<int>& a) {
    int first = -1, second = -1;
    for (int i = 0; i + 1 < (int)a.size(); i++) if (a[i] > a[i+1]) { if
(first < 0) first = i; second = i + 1; }
    if (first >= 0) swap(a[first], a[second]);
}
```

- **Resource manager that is fail-proof** (design: allocation tracking, idempotent release, timeouts/leases, locking, persistence); **sort a huge array with small RAM** (external merge sort, 11.1); **LRU/design problems on paper** (5.5, 11.4).

### TYPEFACE, MATHWORKS, NVIDIA, OTHERS

- **Number to English words (123 → "One Hundred Twenty Three"):** recursion on chunks of three digits with arrays for ones, teens, tens and the scales (Thousand, Million, Billion); handle 0, hyphens, spaces. **Rate limiter** (11.4); **HTML tags with text:** parse with a **stack** into a tree (each tag a node), then DFS: report a tag whose subtree contains text; treat nested content of a text-bearing ancestor as text (hint from the interviewer: think of a tree); **largest rectangle on a positive/negative histogram** (5.2); **git diff = longest common subsequence of lines** (Myers/LCS); **justify text:** greedy line packing, distribute spaces (left-biased), last line left-justified; **Nine Men's Morris win condition** (check the 16 mill lines; or DFS on the board graph).
- **MathWorks:** reverse a list iteratively and recursively, reverse between indices, set matrix zeroes (use the first row/column as markers: O(1) space), linked-list class in Python, min/max stack with private data, quickselect, student-rank class (`getFirstRank / getLastRank / getNthRank`), next greater element, factorial, fractional node, binary tree → BST, LCA with edge cases, find the duplicate in an array (Floyd), stack with a warning threshold via the **Strategy pattern**.
- **NVIDIA:** move zeroes (1 pass, O(1)), delete a node given its pointer, middle of a DLL, bishop moves, `atoi`, `printf`, deadlock program (C/C++ notes 13, 10).
- **Harness:** split array into k subarrays minimizing the maximum sum (3.2). **Oleria:** word ladder, merge k lists, islands, make all 1s contiguous, Koko, circular swaps. **Meltwater:** valid palindrome II (2.6), design a graph class with `addNode(id)`, `addEdge(a, b, label)`, `removeEdge`, `removeNode` (adjacency map `unordered_map<int, unordered_map<int,string>>`; removing a node deletes all incident edges).

*(Document continues: Unit 13 expected problems, pattern cheat-sheet and study plan.)*

## UNIT 13: More Expected Problems, Pattern Cheat Sheet and Study Plan

### 13.1 Pattern recognition: "when I see X, I think Y"

| Signal in the problem | Think | Unit |
|---|---|---|
| Sorted array, pair/triplet with a sum | Two pointers | 2.1 |
| Longest/shortest substring/subarray with a constraint, contiguous | Sliding window | 2.2 |
| Subarray sum equals k, counts of subarrays | Prefix sum + hash map | 2.3 |
| Sorted data, or "minimum X such that feasible" | Binary search (on the answer) | 3 |
| Cycle, middle, k-th from end in a list | Slow/fast pointers, dummy head | 4 |
| Nearest greater/smaller, histogram, nested brackets | Monotonic stack / stack | 5 |
| k-th largest, top-k, merge k sorted, running median, scheduling by earliest | Heap | 5.4 |
| Cache with eviction | Hash map + doubly linked list (LRU) | 5.5 |
| Prefix search, dictionary of words | Trie | 6.9 |
| Hierarchy, ancestors, paths | Tree recursion (postorder), LCA | 6 |
| All subsets/permutations/combinations, constraint puzzles | Backtracking | 7.2 |
| Min/max/count ways with choices, overlapping subproblems | DP | 9 |
| Intervals, overlapping events, rooms | Sort + sweep line / heap | 8 |
| Shortest path, unweighted | BFS | 10 |
| Shortest path, weights | Dijkstra (0-1 BFS, Bellman-Ford for negatives) | 10.5 |
| Dependencies, ordering, prerequisites | Topological sort | 10.4 |
| Connectivity with merging, grouping | DSU | 10.6 |
| Nearest/farthest from several sources | Multi-source BFS | 10.3 |
| Min cost to connect everything | MST (Kruskal/Prim) | 10.7 |
| Locally best choice provable by exchange | Greedy | 8.1 |
| Range queries with updates | Fenwick / segment tree | 11.3 |
| n ≤ 20, subsets | Bitmask / meet in the middle | 9.8 |
| Design a structure with required operation costs | Combine hash map + list/heap/set | 5.5, 11.4 |
| Huge input, limited memory | Streaming, heap of size k, external sort, hashing/sketches | 11.1 |

### 13.2 Classic expected problems (practise each; one-line approach)

**Arrays and strings**

- **First Missing Positive:** cyclic placement `while (1 <= a[i] <= n && a[a[i]-1] != a[i]) swap(a[i], a[a[i]-1])`, then the first index with `a[i] != i+1`: O(n), O(1).
- **Find all duplicates in an array of 1..n:** for each `x`, flip the sign of `a[|x|-1]`; a value already negative is a duplicate. O(n), O(1).
- **Subarray product less than k:** sliding window with a running product. **Longest subarray with sum ≤ k (positives):** window. **Max consecutive ones III:** window with at most k zeros.
- **Trapping rain water** (5.2), **container with most water** (2.1), **merge two sorted arrays in place** (fill from the back), **sort colors** (2.1), **set matrix zeroes** (first row/column as markers), **search a 2D sorted matrix** (staircase from the top-right: O(m+n)).
- **Minimum size subarray sum ≥ target** (window); **longest repeating substring/permutation in string** (window with counts); **string compression, valid anagram, isomorphic strings, longest common prefix** (sort or column scan).
- **Median of two sorted arrays:** binary search on the partition of the smaller array, O(log min(m, n)).
- **Kth smallest in a sorted matrix:** binary search on value + count ≤ mid per row (staircase), or a min-heap with k pops.

**Linked lists, stacks, heaps**

- **Reorder list (L0→Ln→L1...):** middle + reverse second half + interleave. **Add two numbers (lists):** digit-wise with carry. **Remove duplicates from a sorted list. Flatten a multilevel list. Rotate list by k** (make it circular, cut at `n - k % n`).
- **Min stack, queue using stacks, evaluate reverse Polish notation, basic calculator** (stack of operands/operators), **remove k digits** (monotonic stack), **asteroid collision**, **online stock span**.
- **Top K frequent elements, K closest points to origin (max-heap of size k), reorganize string (heap by frequency), task scheduler (max-heap + cooldown queue), find median from a data stream** (5.4), **sliding window median** (two multisets).

**Trees and graphs**

- **Serialize/deserialize a binary tree** (preorder with null markers), **flatten a tree to a linked list**, **path sum I/II/III** (prefix-sum map on the path), **binary tree right-side view**, **zigzag level order**, **kth smallest in a BST** (inorder), **lowest common ancestor of a BST**, **recover BST (two swapped nodes):** inorder with `prev`, record the two violations.
- **Clone graph** (hash map old→new), **course schedule I/II** (topological sort), **number of provinces/connected components** (DSU/DFS), **rotting oranges** (multi-source BFS), **pacific-atlantic water flow** (BFS from both coasts), **surrounded regions** (DFS from the border), **word ladder**, **network delay time** (Dijkstra), **cheapest flights within k stops** (Bellman-Ford with k+1 rounds or BFS/Dijkstra with the stops in the state), **min cost to connect all points** (MST), **accounts merge** (DSU on emails), **redundant connection** (DSU), **is graph bipartite**, **alien dictionary** (topological sort of letter constraints), **shortest path visiting all nodes** (BFS over (node, mask)).

**DP and backtracking**

- **Longest palindromic subsequence, partition equal subset sum (9.4), target sum (count subsets with a given difference), coin change II (9.3), min path sum, unique paths with obstacles, maximal square (`dp = 1 + min(up, left, diag)`), longest increasing path in a matrix (memoized DFS), burst balloons (interval DP), regular expression / wildcard matching (2-D DP), interleaving string, distinct subsequences, maximum product subarray (track max and min), best time to buy/sell with cooldown (9.6).**
- **Subsets II, permutations II, combination sum II, palindrome partitioning, restore IP addresses, letter combinations of a phone number, generate parentheses** (7.2), **word search II (trie + DFS)**.

**Bits and math**

- **Single number** (XOR all), **single number II/III**, **count bits** (`dp[i] = dp[i>>1] + (i&1)`), **reverse bits**, **power of two/four**, **missing number**, **sum of two integers without `+`** (loop: `carry = (a & b) << 1; a ^= b; b = carry`), **pow(x, n)** (fast exponentiation, handle negative n and `INT_MIN`), **happy number** (Floyd cycle), **count primes** (sieve), **excel sheet column number**, **integer to roman**.

### 13.3 Complexity quick reference (say these without thinking)

| Structure / algorithm | Time |
|---|---|
| Array access / append (amortized) / insert middle | O(1) / O(1) / O(n) |
| Hash map/set insert, find, erase | O(1) avg, O(n) worst |
| BST/ map / set operations (balanced) | O(log n) |
| Heap push / pop / peek / build | O(log n) / O(log n) / O(1) / O(n) |
| Binary search | O(log n) |
| Sort | O(n log n) |
| BFS / DFS | O(V + E) |
| Dijkstra (heap) / Bellman-Ford / Floyd | O((V+E) log V) / O(VE) / O(V³) |
| DSU (compress + rank) | ≈ O(1) amortized |
| Trie insert/search | O(L) |
| Subsets / permutations | O(2ⁿ) / O(n!) |
| LCS / edit distance / knapsack | O(nm) / O(nm) / O(nW) |

### 13.4 Study plan (adapt to the weeks you have before placements)

**Weeks 1–2: foundations.** Arrays/strings, two pointers, sliding window, prefix sums, hash maps, binary search, linked lists, stacks/queues. **Daily:** 3 problems (easy → medium), code each from scratch **without an IDE** (notepad), write complexity. **Weeks 3–4: structures.** Trees/BST/trie, heaps, recursion/backtracking, greedy and intervals, then graphs (BFS/DFS/Dijkstra/topological/DSU). 3–4 problems/day, **always dry-run an example**. **Weeks 5–6: DP and mixed.** DP families (1-D, knapsack, strings, grids, stocks, intervals), then **timed mixed sets**: 2 mediums in 45 minutes talking aloud. Re-solve every problem you got wrong. **Last week:** this document's Unit 12 (your seniors' real questions), company-tagged problems, LLD/system design problems (see the OOP and DBMS notes), behavioral stories, **mock interviews** with a friend (they should interrupt you with edge cases and follow-ups).

**Habits that separate offers from rejections (from your seniors):**

1. **Clarify first, state assumptions, give examples.** 2. **Talk through every approach**, with trade-offs, before coding. 3. **Name variables well, indent cleanly, write compilable code on the first try** (practise on paper/Notepad; turn off autocomplete and AI tools while practising). 4. **Test your own code** with a normal case and an edge case before the interviewer asks. 5. **Complexity of every approach, including space**; optimize space when it costs nothing (in-place, two pointers). 6. **Handle follow-ups** (weights, streaming, memory limit, concurrency). 7. **Stay calm when stuck:** say what you're thinking, ask for a hint, simplify the problem. 8. **Ask good questions at the end.** 9. **Don't over-attach to one company**: hiring is partly a numbers game; prepare broadly.

### 13.5 Final revision checklist

- Can I write from memory: binary search (3 variants), sliding window, two pointers, DFS/BFS (grid and graph), Dijkstra, DSU, topological sort, trie, LRU, heap k-th largest, merge intervals, reverse list, cycle detection, tree traversals (recursive + iterative), LCA, backtracking template, knapsack, LCS, coin change, LIS, KMP, quickselect?
- Can I state complexities and edge cases for each?
- Have I solved the **actual questions in Unit 12** without looking?
- Can I explain *why* each algorithm is correct (Floyd's cycle proof, Dijkstra's invariant, greedy exchange argument, amortized analysis)?

*End of the Data Structures and Algorithms notes, PYQs and expected problems.*

---

## 🧩 Visual Guide: Patterns and Data Structures as Pictures

### V.1 Which pattern? A decision flowchart

```
Read constraints first:  n ≤ 20 -> 2^n backtracking/bitmask | n ≤ 500 -> O(n³) | n ≤ 5000 -> O(n²)
                         n ≤ 1e6 -> O(n log n) / O(n)       | n ≥ 1e9 -> O(log n) / math

Input is ...
 ├─ sorted array / "find min x such that feasible(x)"  ──> BINARY SEARCH (on index or on answer)
 ├─ contiguous subarray/substring with a condition       ──> SLIDING WINDOW (variable) / PREFIX SUM + hashmap
 ├─ pairs/triplets in sorted data, in-place rearrange    ──> TWO POINTERS
 ├─ "next greater/smaller", spans, histograms            ──> MONOTONIC STACK
 ├─ top-k / k-th / merge k sorted / running median       ──> HEAP
 ├─ intervals / meetings / cars in parking at time t     ──> SORT + SWEEP LINE (events +1/-1) / difference array
 ├─ tree                                                 ──> DFS (return info up) / BFS (levels, views)
 ├─ grid / graph, shortest path unweighted               ──> BFS (multi-source for "nearest of many")
 │        weighted ≥ 0 -> DIJKSTRA ; negative -> Bellman-Ford ; all pairs -> Floyd-Warshall
 ├─ connectivity / groups / "similar items" merging      ──> UNION-FIND (DSU)
 ├─ dependencies / ordering                              ──> TOPOLOGICAL SORT (Kahn's BFS)
 ├─ choices + overlapping subproblems + optimal value    ──> DP (recursion -> memo -> table -> space-opt)
 ├─ all combinations / permutations / boards             ──> BACKTRACKING
 ├─ prefixes / dictionary of words                       ──> TRIE
 └─ string matching / repeated pattern                   ──> KMP / Z-function / rolling hash
```

### V.2 Core structures

```
BINARY HEAP (array)          index i: children 2i+1, 2i+2 ; parent (i-1)/2
        [90]                 array: [90, 70, 80, 30, 50, 60]
       /    \                push: append at end, SIFT UP      O(log n)  (height = log n)
    [70]    [80]             pop : move last to root, SIFT DOWN O(log n)
    /  \    /                build-heap from array: O(n)  (most nodes are near the bottom)
 [30][50][60]                delete arbitrary index: swap with last, sift up OR down

HASH TABLE (chaining)                         OPEN ADDRESSING (linear probing)
bucket = hash(key) % m                        [ k1 | k5 | k2 | -- | k7 | -- ]
[0] -> (k1,v) -> (k9,v)                       collision -> try next slot (i+1, i+4 (quadratic),
[1] -> null                                   i + h2(k) (double hashing)); deletion uses tombstones
[2] -> (k2,v)                                 load factor α = n/m ; rehash (double m) when α > 0.75
avg O(1), worst O(n) when all keys collide -> Java 8 HashMap turns long chains into red-black trees
(O(log n) worst); cuckoo hashing gives O(1) worst-case lookup (two tables, two hash functions)

LRU CACHE                    head <-> [k3] <-> [k1] <-> [k7] <-> tail     + unordered_map<key, node*>
                             most recent                least recent      get/put O(1): move node to head,
                                                                           evict from tail when full
(without a DLL, as SAP asked: keep a timestamp per key in a hashmap + an ordered set/min-heap of
 (lastUsed, key) with lazy deletion -> O(log n); or Python OrderedDict / Java LinkedHashMap)

UNION-FIND              parent: [0,0,1,3,3]      find(x): follow parents to the root, PATH COMPRESSION
  0      3                                       union(a,b): attach smaller tree under larger (BY RANK/SIZE)
  |      |               amortized ≈ O(α(n)) ≈ O(1) per op
  1      4
  |
  2
```

### V.3 Tree traversals on one tree

```
            1           Preorder  (root L R): 1 2 4 5 3 6
          /   \         Inorder   (L root R): 4 2 5 1 3 6   (sorted order for a BST)
         2     3        Postorder (L R root): 4 5 2 6 3 1
        / \     \       Level order (BFS)   : 1 | 2 3 | 4 5 6   (bottom-up: reverse the levels)
       4   5     6      Left view: 1 2 4 ;  Right view: 1 3 6 ;  Top view: 4 2 1 3 6
```
**Build postorder from preorder + inorder (Apple):** the first preorder element is the root; find it in inorder: left part = left subtree, right part = right subtree; recurse (left, right) then output the root. With a hashmap of inorder positions: O(n).

### V.4 BFS vs DFS on a grid, and multi-source BFS

```
 S . . #          BFS from S explores in "rings" of equal distance -> shortest path in steps
 . # . .          queue: (r,c,dist); mark visited WHEN PUSHING (not when popping)
 . . . G          DFS goes deep first -> reachability, connected components, backtracking paths

 MULTI-SOURCE BFS ("city farthest from all data centres", "ghosts that move"):
 push ALL sources with dist 0 at once -> dist[v] = distance to the NEAREST source.
 Farthest city = max dist[v]. Moving ghosts: BFS ghosts first to get ghostTime[cell];
 the man may enter a cell only if his arrival time < ghostTime[cell].
```

### V.5 DP: from recursion tree to table (Navi asked to draw the recursion tree)

```
 fib(5)                              memo: each state computed once -> O(n)
 ├─ fib(4)                           table: dp[0]=0, dp[1]=1, dp[i]=dp[i-1]+dp[i-2]
 │  ├─ fib(3)  <-- repeated          space-optimized: keep only two variables
 │  │  ├─ fib(2) ...
 │  └─ fib(2)  <-- repeated
 └─ fib(3)     <-- repeated
 Recipe: define STATE -> write TRANSITION -> BASE cases -> ORDER of filling -> ANSWER cell
 Present it as: brute recursion -> memoized -> tabulated -> space-optimized (unless the interviewer
 wants optimal directly: Qualcomm/Microsoft seniors said they did).
```

### V.6 Sliding window and sweep line

```
 Longest substring without repeating chars:  "a b c a b c b b"
                                              L     R           expand R; while window invalid
                                                                 (char repeated) move L; track max
 Sweep line (cars in parking lot / meeting rooms):
 events: (entry t, +1), (exit t+1, -1)  -> sort -> running sum = cars present at each time
 time:  1  2  3  4  5
 delta +1 +1 -1  0 -1     prefix: 1 2 1 1 0
```

## ➕ Gaps Filled: Seniors' Questions

### G.1 Minimum pieces to form a string from a set (Microsoft, Mansi)

```cpp
// dp[i] = min pieces to build s[0..i); dp[0] = 0; O(n * L * len) with a set, or use a trie
int minPieces(const std::string& s, const std::vector<std::string>& parts) {
    const int INF = 1e9; int n = s.size();
    std::vector<int> dp(n + 1, INF); dp[0] = 0;
    for (int i = 0; i < n; ++i) if (dp[i] < INF)
        for (const auto& p : parts)
            if (s.compare(i, p.size(), p) == 0) dp[i + p.size()] = std::min(dp[i + p.size()], dp[i] + 1);
    return dp[n] >= INF ? -1 : dp[n];
}
// count the number of ways instead: dp[i + |p|] += dp[i]  (Word Break II style)
```

### G.2 Rat in a maze (Mathworks)

```cpp
// all paths from (0,0) to (n-1,n-1) moving D, L, R, U through cells == 1
void solve(int r, int c, std::vector<std::vector<int>>& g, std::string& path,
           std::vector<std::string>& out) {
    int n = g.size();
    if (r == n - 1 && c == n - 1) { out.push_back(path); return; }
    static const int dr[] = {1, 0, 0, -1}, dc[] = {0, -1, 1, 0};
    static const char mv[] = {'D', 'L', 'R', 'U'};
    g[r][c] = 0;                                     // mark visited
    for (int k = 0; k < 4; ++k) {
        int nr = r + dr[k], nc = c + dc[k];
        if (nr >= 0 && nc >= 0 && nr < n && nc < n && g[nr][nc] == 1) {
            path.push_back(mv[k]); solve(nr, nc, g, path, out); path.pop_back();
        }
    }
    g[r][c] = 1;                                     // unmark (backtrack)
}
// call only if g[0][0] == 1. Time O(4^(n²)) worst case; only "can I reach?" -> BFS O(n²).
```

### G.3 Dot product of two vectors (Mathworks: "explain every line")

```cpp
double dot(const std::vector<double>& a, const std::vector<double>& b) {
    if (a.size() != b.size()) throw std::invalid_argument("size mismatch");   // validate input
    double sum = 0.0;                    // double accumulator to limit rounding error
    for (size_t i = 0; i < a.size(); ++i) sum += a[i] * b[i];   // multiply-accumulate
    return sum;                          // O(n) time, O(1) extra space
}
// std::inner_product(a.begin(), a.end(), b.begin(), 0.0) does the same.
// Sparse vectors: store (index, value) pairs and merge with two pointers.
```

### G.4 Is there a line of three on a Nine Men's Morris board / a line in a graph board (Typeface)

Model each board position as a node; precompute the list of **mills** (triples of positions that form a straight line: 16 on a standard board). After a move at position p, check only the mills containing p: `all three owned by the same player`. For a general board graph with 10⁵ nodes, run a **directional DFS**: from the placed node, walk in each line direction (e.g. "left" and "right" edge labels) counting consecutive same-colour stones; a line exists if `count(dir) + count(opposite) + 1 ≥ k`. O(k) per move instead of scanning the board.

### G.5 Element with all smaller elements before it and all greater after it (Qualcomm, Sai Kiran)

```cpp
int findPivot(const std::vector<int>& a) {
    int n = a.size(); if (n < 3) return -1;
    std::vector<int> rightMin(n); rightMin[n - 1] = a[n - 1];
    for (int i = n - 2; i >= 0; --i) rightMin[i] = std::min(rightMin[i + 1], a[i]);
    int leftMax = a[0];
    for (int i = 1; i < n - 1; ++i) {
        if (a[i] > leftMax && a[i] < rightMin[i + 1]) return i;   // strictly greater than all before
        leftMax = std::max(leftMax, a[i]);                        // and smaller than all after
    }
    return -1;
}   // O(n) time, O(n) space
```

### G.6 Second largest element: best and worst case (Oracle)

Single pass keeping `first` and `second` (`if (x > first) {second = first; first = x;} else if (x > second) second = x;`): best case **n − 1** comparisons (increasing array: every element beats `first`, so the second check never runs), worst case **2n − 3** (decreasing array: every element fails the first check and needs the second). Optimal: a tournament (knockout) finds the max in n − 1 comparisons, then the second largest is the best of the ~log₂ n elements that lost directly to the winner: **n + ⌈log₂ n⌉ − 2** comparisons.

### G.7 Max of two numbers without relational operators (Qualcomm)

`int k = ((a - b) >> 31) & 1; return a - k * (a - b);` (k = 1 when a < b; beware overflow of `a - b` for extreme values; use `long long`). Without subtraction overflow: `((long long)a - b)`.

### G.8 Implementing `atoi` with error handling (NVIDIA)

```cpp
int myAtoi(const std::string& s) {
    size_t i = 0, n = s.size();
    while (i < n && s[i] == ' ') ++i;                       // skip leading spaces
    int sign = 1;
    if (i < n && (s[i] == '+' || s[i] == '-')) sign = (s[i++] == '-') ? -1 : 1;
    long long val = 0;
    while (i < n && isdigit((unsigned char)s[i])) {
        val = val * 10 + (s[i++] - '0');
        if (val * sign > INT_MAX) return INT_MAX;           // clamp on overflow
        if (val * sign < INT_MIN) return INT_MIN;
    }
    return (int)(val * sign);                               // stops at first non-digit; "" -> 0
}
```

### G.9 Bishop moves between two squares (NVIDIA)

If `(r1 + c1) % 2 != (r2 + c2) % 2` → **impossible** (different colours, return -1). If same square → 0. If `|r1 − r2| == |c1 − c2|` (same diagonal) → **1**. Otherwise → **2** (go via an intersection of their diagonals; on an 8×8 board one always exists for same-coloured squares).
