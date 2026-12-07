# DSA Coding Questions From the Placement Question Bank

Questions, one example and the code for all 163 DSA questions in the question bank (asked by seniors + likely questions), written in C++ in the same style as my other solutions.

## Contents

**[Part 1 – Arrays, Strings and Searching](#part-1--arrays-strings-and-searching)**

1. [Koko Eating Bananas (Navi, Oleria, Flipkart)](#koko-eating-bananas-navi-oleria-flipkart)
2. [Find K Closest Elements (Navi)](#find-k-closest-elements-navi)
3. [Search in Rotated Sorted Array (Qualcomm, Oracle)](#search-in-rotated-sorted-array-qualcomm-oracle)
4. [First and Last Occurrence in a Sorted Array (Oracle)](#first-and-last-occurrence-in-a-sorted-array-oracle)
5. [Kth Largest Element (Min-Heap) (Oracle)](#kth-largest-element-min-heap-oracle)
6. [Kth Smallest Element Using Quickselect (MathWorks)](#kth-smallest-element-using-quickselect-mathworks)
7. [Move Zeroes to the Beginning, One Pass, O(1) Space (Nvidia)](#move-zeroes-to-the-beginning-one-pass-o1-space-nvidia)
8. [Sort an Array of Only 1, 2 and 3 (Atlassian)](#sort-an-array-of-only-1-2-and-3-atlassian)
9. [Large Number: Greater Than Twice All Others (Google)](#large-number-greater-than-twice-all-others-google)
10. [Longest Palindromic Substring (Navi)](#longest-palindromic-substring-navi)
11. [Valid Palindrome With At Most One Deletion (Meltwater)](#valid-palindrome-with-at-most-one-deletion-meltwater)
12. [Longest Substring Without Repeating Characters (Oracle, Qualcomm)](#longest-substring-without-repeating-characters-oracle-qualcomm)
13. [Longest Substring With K Unique Characters (Qualcomm)](#longest-substring-with-k-unique-characters-qualcomm)
14. [Longest Repeating Character Replacement (Oracle)](#longest-repeating-character-replacement-oracle)
15. [Rotate Array (Microsoft)](#rotate-array-microsoft)
16. [Reverse Words in a String (Microsoft)](#reverse-words-in-a-string-microsoft)
17. [Split Array Into K Subarrays Minimizing the Largest Sum (Harness)](#split-array-into-k-subarrays-minimizing-the-largest-sum-harness)
18. [Count 0s in a Sorted 1s-then-0s Array (Microsoft)](#count-0s-in-a-sorted-1s-then-0s-array-microsoft)
19. [String to Integer (atoi) With Error Handling (Nvidia)](#string-to-integer-atoi-with-error-handling-nvidia)
20. [Integer to English Words (Typeface)](#integer-to-english-words-typeface)
21. [Valid Anagram (Oracle)](#valid-anagram-oracle)
22. [Replace 6 With 3 and 3 With 6 in a Big Number (Oracle)](#replace-6-with-3-and-3-with-6-in-a-big-number-oracle)
23. [Next Greater Number With the Same Digits (Next Permutation) (Oracle)](#next-greater-number-with-the-same-digits-next-permutation-oracle)
24. [Look-and-Say: Next Term of the Series (Oracle)](#look-and-say-next-term-of-the-series-oracle)
25. [Index of k in the Sorted Form of an Unsorted Array (Oracle)](#index-of-k-in-the-sorted-form-of-an-unsorted-array-oracle)
26. [Two Elements Out of Place in a Sorted Array (FinBox)](#two-elements-out-of-place-in-a-sorted-array-finbox)
27. [Count Pairs Sharing at Least One Digit (Qualcomm)](#count-pairs-sharing-at-least-one-digit-qualcomm)
28. [Maximum Sum Combinations (Flipkart)](#maximum-sum-combinations-flipkart)
29. [Replace Elements by Their Rank (SAP)](#replace-elements-by-their-rank-sap)
30. [Maximum x for Bucket Utilization (Microsoft)](#maximum-x-for-bucket-utilization-microsoft)
31. [Count Triplets From 3 Sorted Arrays Within Distance d (Google)](#count-triplets-from-3-sorted-arrays-within-distance-d-google)
32. [Permutation Sequence (Microsoft)](#permutation-sequence-microsoft)

**[Part 2 – Matrix, Grid and Linked Lists](#part-2--matrix-grid-and-linked-lists)**

33. [Rotate Matrix by 90° Clockwise (Qualcomm)](#rotate-matrix-by-90-clockwise-qualcomm)
34. [Set Matrix Zeroes, LeetCode 73 (MathWorks)](#set-matrix-zeroes-leetcode-73-mathworks)
35. [Spiral Matrix (Microsoft)](#spiral-matrix-microsoft)
36. [Print the Diagonals of a Matrix (Microsoft, Oracle)](#print-the-diagonals-of-a-matrix-microsoft-oracle)
37. [2D Prefix Sum: Sub-Rectangle Sum Queries (Navi)](#2d-prefix-sum-sub-rectangle-sum-queries-navi)
38. [Number of Islands (Qualcomm, Addverb, Oleria)](#number-of-islands-qualcomm-addverb-oleria)
39. [Word Search (Oracle)](#word-search-oracle)
40. [Valid Sudoku (Oracle)](#valid-sudoku-oracle)
41. [Sudoku Solver (Oracle)](#sudoku-solver-oracle)
42. [Rat in a Maze (MathWorks)](#rat-in-a-maze-mathworks)
43. [Grid With Ghosts: Stationary, Then Moving Ghosts (Google)](#grid-with-ghosts-stationary-then-moving-ghosts-google)
44. [Bishop Moves on a Chessboard (Nvidia)](#bishop-moves-on-a-chessboard-nvidia)
45. [Reverse a Linked List: Iterative and Recursive (MathWorks)](#reverse-a-linked-list-iterative-and-recursive-mathworks)
46. [Reverse Linked List II: Between Positions left and right, #92 (MathWorks)](#reverse-linked-list-ii-between-positions-left-and-right-92-mathworks)
47. [Swap Nodes in Pairs, #24 (Qualcomm)](#swap-nodes-in-pairs-24-qualcomm)
48. [Merge Two Sorted Lists, #21 (Qualcomm)](#merge-two-sorted-lists-21-qualcomm)
49. [Remove Nth Node From the End, When N May Exceed the Length (Qualcomm)](#remove-nth-node-from-the-end-when-n-may-exceed-the-length-qualcomm)
50. [Linked List Cycle: Detect and Find the Start (TCS, SAP, MathWorks)](#linked-list-cycle-detect-and-find-the-start-tcs-sap-mathworks)
51. [Find the Duplicate Number (MathWorks)](#find-the-duplicate-number-mathworks)
52. [Intersection of Two Linked Lists (Oracle)](#intersection-of-two-linked-lists-oracle)
53. [Copy List With Random Pointer (Oracle)](#copy-list-with-random-pointer-oracle)
54. [Delete a Node Given Only a Pointer to It (Nvidia)](#delete-a-node-given-only-a-pointer-to-it-nvidia)
55. [Fractional (n/k)-th Node (MathWorks)](#fractional-nk-th-node-mathworks)
56. [Middle of a Doubly Linked List (Nvidia)](#middle-of-a-doubly-linked-list-nvidia)
57. [Linked List Class With Constructor and Reverse (MathWorks)](#linked-list-class-with-constructor-and-reverse-mathworks)

**[Part 3 – Stacks, Queues, Heaps and Trees](#part-3--stacks-queues-heaps-and-trees)**

58. [Min Stack: getMin in O(1) (MathWorks, SAP)](#min-stack-getmin-in-o1-mathworks-sap)
59. [Stack With getMin and getMax in O(1) (SAP)](#stack-with-getmin-and-getmax-in-o1-sap)
60. [Stack With popAllK (Remove Every Occurrence of k) (Oracle)](#stack-with-popallk-remove-every-occurrence-of-k-oracle)
61. [Max Stack: kth Maximum Element in a Stack (SAP)](#max-stack-kth-maximum-element-in-a-stack-sap)
62. [Implement Stack Using Queues (Qualcomm)](#implement-stack-using-queues-qualcomm)
63. [Largest Rectangle in a Histogram With a Negative Side (Typeface)](#largest-rectangle-in-a-histogram-with-a-negative-side-typeface)
64. [Next Greater Element I (MathWorks)](#next-greater-element-i-mathworks)
65. [Next Greater Element II (Circular Array) (Flipkart)](#next-greater-element-ii-circular-array-flipkart)
66. [Balanced Parentheses in O(1) Space (Apple)](#balanced-parentheses-in-o1-space-apple)
67. [Longest Valid Parentheses (Oracle)](#longest-valid-parentheses-oracle)
68. [Decode String / Expand 2(3{}) (SAP)](#decode-string--expand-23-sap)
69. [Connect N Ropes With Minimum Cost (Qualcomm)](#connect-n-ropes-with-minimum-cost-qualcomm)
70. [Max-Heap: Delete an Element (Oracle)](#max-heap-delete-an-element-oracle)
71. [Merge K Sorted Lists (Oleria)](#merge-k-sorted-lists-oleria)
72. [Left View and Top View of a Binary Tree (Qualcomm, Oracle)](#left-view-and-top-view-of-a-binary-tree-qualcomm-oracle)
73. [Level Order Traversal From Leaf to Root (Qualcomm)](#level-order-traversal-from-leaf-to-root-qualcomm)
74. [Print Each Column of a Binary Tree in Reverse Order (Oracle)](#print-each-column-of-a-binary-tree-in-reverse-order-oracle)
75. [Lowest Common Ancestor of a Binary Tree (MathWorks, Apple)](#lowest-common-ancestor-of-a-binary-tree-mathworks-apple)
76. [Validate Binary Search Tree (SAP)](#validate-binary-search-tree-sap)
77. [Convert a Binary Tree to a BST Keeping Its Structure (MathWorks)](#convert-a-binary-tree-to-a-bst-keeping-its-structure-mathworks)
78. [Largest BST Subtree, Then Delete It (Oracle)](#largest-bst-subtree-then-delete-it-oracle)
79. [Postorder From Preorder and Inorder (Apple)](#postorder-from-preorder-and-inorder-apple)
80. [N Closest Elements to K in a BST (Flipkart)](#n-closest-elements-to-k-in-a-bst-flipkart)
81. [Two Mirror Trees, Iterative (Microsoft)](#two-mirror-trees-iterative-microsoft)

**[Part 4 – Graphs](#part-4--graphs)**

82. [Word Ladder II (Oleria)](#word-ladder-ii-oleria)
83. [Reachability With Faulty Nodes, Then Minimum Repair Cost (Google)](#reachability-with-faulty-nodes-then-minimum-repair-cost-google)
84. [Alice and Bob Meeting With Minimum Unique Edges (Google)](#alice-and-bob-meeting-with-minimum-unique-edges-google)
85. [Router Network: Reachability, Min Hops and Optimal Transmission Rate (Google, Flipkart)](#router-network-reachability-min-hops-and-optimal-transmission-rate-google-flipkart)
86. [Farthest City From All Data Centres (Google)](#farthest-city-from-all-data-centres-google)
87. [Bus Routes: Can You Reach the Destination? (SAP)](#bus-routes-can-you-reach-the-destination-sap)
88. [Snakes and Ladders: Minimum Dice Throws (Oracle)](#snakes-and-ladders-minimum-dice-throws-oracle)
89. [Employee–Manager Hierarchy: Total Salary Under a Manager (Oracle)](#employeemanager-hierarchy-total-salary-under-a-manager-oracle)
90. [Graph Class With Add/Remove Node and Labelled Edges (Meltwater)](#graph-class-with-addremove-node-and-labelled-edges-meltwater)
91. [Minimum-Weight Cuts Separating All Leaves From the Root (Google)](#minimum-weight-cuts-separating-all-leaves-from-the-root-google)
92. [Line Check on a Board Graph With 10^5 Nodes (Typeface)](#line-check-on-a-board-graph-with-105-nodes-typeface)

**[Part 5 – DP, Greedy, Intervals and Sliding Windows](#part-5--dp-greedy-intervals-and-sliding-windows)**

93. [Best Time to Buy and Sell Stock (One Transaction) (Oracle)](#best-time-to-buy-and-sell-stock-one-transaction-oracle)
94. [Best Time to Buy and Sell Stock II (Unlimited Transactions) (Qualcomm, Oracle)](#best-time-to-buy-and-sell-stock-ii-unlimited-transactions-qualcomm-oracle)
95. [Best Time to Buy and Sell Stock III and IV (At Most 2 / K Transactions) (Qualcomm, Navi)](#best-time-to-buy-and-sell-stock-iii-and-iv-at-most-2--k-transactions-qualcomm-navi)
96. [Jump Game I (Navi)](#jump-game-i-navi)
97. [Jump Game II: Recursion → Memo → Tabulation → Greedy (Navi)](#jump-game-ii-recursion--memo--tabulation--greedy-navi)
98. [House Robber in O(1) Space (Qualcomm)](#house-robber-in-o1-space-qualcomm)
99. [Min Cost Climbing Stairs (Qualcomm)](#min-cost-climbing-stairs-qualcomm)
100. [Coin Change (Apple)](#coin-change-apple)
101. [Word Break (Navi)](#word-break-navi)
102. [Perfect Squares (Apple)](#perfect-squares-apple)
103. [Predict the Winner: Maximum Score of Player 1 (SAP)](#predict-the-winner-maximum-score-of-player-1-sap)
104. [Avoid Flood in the City (Navi)](#avoid-flood-in-the-city-navi)
105. [Minimum Increments to Make All Root-to-Leaf Path Sums Equal (Navi)](#minimum-increments-to-make-all-root-to-leaf-path-sums-equal-navi)
106. [Best Basketball Team With Age and Score Constraints (Navi)](#best-basketball-team-with-age-and-score-constraints-navi)
107. [Minimum Pieces to Form a String From a Set of Strings (Microsoft)](#minimum-pieces-to-form-a-string-from-a-set-of-strings-microsoft)
108. [Josephus Problem (SAP)](#josephus-problem-sap)
109. [Merge Intervals (Google, Microsoft)](#merge-intervals-google-microsoft)
110. [Merge Meetings With Do-Not-Schedule Blocks (Google)](#merge-meetings-with-do-not-schedule-blocks-google)
111. [Cars in the Garage at Each Time Instant (Google)](#cars-in-the-garage-at-each-time-instant-google)
112. [Meeting Slots Where Everyone Is Free / At Least P People Free (Google)](#meeting-slots-where-everyone-is-free--at-least-p-people-free-google)
113. [Minimum Window With Sum K (TCS)](#minimum-window-with-sum-k-tcs)
114. [Circular Binary Array: Minimum Swaps to Group All 1s (Oleria)](#circular-binary-array-minimum-swaps-to-group-all-1s-oleria)
115. [Meeting Rooms: Minimum Rooms Required (CloudPhysician)](#meeting-rooms-minimum-rooms-required-cloudphysician)

**[Part 6 – Hashing, Data-Structure Design and Bit Manipulation](#part-6--hashing-data-structure-design-and-bit-manipulation)**

116. [Hash Table From Scratch With Chaining (Qualcomm, Oracle)](#hash-table-from-scratch-with-chaining-qualcomm-oracle)
117. [Cuckoo Hashing: O(1) Worst-Case Lookup (Qualcomm, Oracle)](#cuckoo-hashing-o1-worst-case-lookup-qualcomm-oracle)
118. [Random Number Generator From Scratch (Oracle)](#random-number-generator-from-scratch-oracle)
119. [Insert, Delete and GetRandom in O(1) (SAP)](#insert-delete-and-getrandom-in-o1-sap)
120. [LRU Cache (SAP)](#lru-cache-sap)
121. [LRU Cache Without a Doubly Linked List (SAP)](#lru-cache-without-a-doubly-linked-list-sap)
122. [LFU Cache (SAP)](#lfu-cache-sap)
123. [Expiring Map: put(key, value, ttl) and get(key) (SAP)](#expiring-map-putkey-value-ttl-and-getkey-sap)
124. [Stream Storing Items for a Fixed Time (Apple)](#stream-storing-items-for-a-fixed-time-apple)
125. [Rate Limiter With Premium and Normal Users (Typeface)](#rate-limiter-with-premium-and-normal-users-typeface)
126. [Photo Query API With Continue Tokens, Then Top K (Google)](#photo-query-api-with-continue-tokens-then-top-k-google)
127. [FIFO Stock Profit and Loss (Google)](#fifo-stock-profit-and-loss-google)
128. [Merge Sort (Oracle)](#merge-sort-oracle)
129. [KMP Pattern Matching (Offline and Online) (Google, Oracle)](#kmp-pattern-matching-offline-and-online-google-oracle)
130. [Word Frequency in a Large File (Oracle)](#word-frequency-in-a-large-file-oracle)
131. [External Sort of a Huge Array With Small RAM (FinBox)](#external-sort-of-a-huge-array-with-small-ram-finbox)
132. [Longest Consecutive Sequence (Apple)](#longest-consecutive-sequence-apple)
133. [Product of Array Except Self (Apple)](#product-of-array-except-self-apple)
134. [Bit Manipulation Set (Qualcomm, Nvidia, Oracle)](#bit-manipulation-set-qualcomm-nvidia-oracle)

**[Part 7 – Likely Questions (Not Asked Yet)](#part-7--likely-questions-not-asked-yet)**

135. [Median of a Data Stream (Two Heaps)](#median-of-a-data-stream-two-heaps)
136. [Median of Two Sorted Arrays in O(log n)](#median-of-two-sorted-arrays-in-olog-n)
137. [Trapping Rain Water](#trapping-rain-water)
138. [Maximum Subarray (Kadane) and Maximum Product Subarray](#maximum-subarray-kadane-and-maximum-product-subarray)
139. [3Sum and 4Sum](#3sum-and-4sum)
140. [Subarray Sum Equals K](#subarray-sum-equals-k)
141. [Longest Increasing Subsequence in O(n log n)](#longest-increasing-subsequence-in-on-log-n)
142. [Edit Distance](#edit-distance)
143. [0/1 Knapsack and Unbounded Knapsack](#01-knapsack-and-unbounded-knapsack)
144. [Longest Common Subsequence and Print It](#longest-common-subsequence-and-print-it)
145. [Partition Equal Subset Sum](#partition-equal-subset-sum)
146. [Course Schedule (Topological Sort, Cycle Detection)](#course-schedule-topological-sort-cycle-detection)
147. [Clone Graph](#clone-graph)
148. [Dijkstra on a Grid: Path With Minimum Effort](#dijkstra-on-a-grid-path-with-minimum-effort)
149. [Minimum Spanning Tree: Kruskal (With DSU) and Prim](#minimum-spanning-tree-kruskal-with-dsu-and-prim)
150. [Serialize and Deserialize a Binary Tree](#serialize-and-deserialize-a-binary-tree)
151. [Diameter of a Binary Tree and Maximum Path Sum](#diameter-of-a-binary-tree-and-maximum-path-sum)
152. [Validate / Iterate a BST Without Recursion](#validate--iterate-a-bst-without-recursion)
153. [Top K Frequent Elements (Heap vs Bucket)](#top-k-frequent-elements-heap-vs-bucket)
154. [Sliding Window Maximum (Monotonic Deque)](#sliding-window-maximum-monotonic-deque)
155. [Minimum Window Substring](#minimum-window-substring)
156. [Insert Interval](#insert-interval)
157. [Trie: Insert, Search, Prefix and Autocomplete](#trie-insert-search-prefix-and-autocomplete)
158. [Detect and Remove a Cycle in a Linked List](#detect-and-remove-a-cycle-in-a-linked-list)
159. [Reverse Nodes in k-Group](#reverse-nodes-in-k-group)
160. [Flatten a Multilevel Doubly Linked List](#flatten-a-multilevel-doubly-linked-list)
161. [First Missing Positive in O(1) Space](#first-missing-positive-in-o1-space)
162. [Boyer–Moore Majority Element](#boyermoore-majority-element)
163. [Bit Tricks: Count Set Bits, Power of Two, Single Number, Two Non-Repeating Numbers](#bit-tricks-count-set-bits-power-of-two-single-number-two-non-repeating-numbers)

---

## Part 1 – Arrays, Strings and Searching

### Koko Eating Bananas (Navi, Oleria, Flipkart)

**Question.** `piles[i]` is the number of bananas in pile i. Koko eats k bananas per hour from one pile (if the pile has fewer than k, she finishes it and waits for the next hour). Return the minimum k so she finishes all piles within h hours.

**Example.** piles = [3,6,7,11], h = 8 → **4**

```cpp
class Solution {
public:
    bool canFinish(vector<int>& piles, int k, int h){
        long long hours = 0;
        for(int p : piles){
            hours += (p + k - 1) / k;
        }
        return hours <= h;
    }
    int minEatingSpeed(vector<int>& piles, int h) {
        int low = 1, high = *max_element(piles.begin(),piles.end());
        while(low<=high){
            int mid = low + (high-low)/2;
            if(canFinish(piles, mid, h)){
                high = mid - 1;
            }else{
                low = mid + 1;
            }
        }
        return low;
    }
};
```

### Find K Closest Elements (Navi)

**Question.** Given a sorted array, k and x, return the k elements closest to x in sorted order (on a tie, the smaller element wins). Also find the lower bound of x (first index with value ≥ x).

**Example.** arr = [1,2,3,4,5], k = 4, x = 3 → **[1,2,3,4]**, lower bound of 3 = index **2**

```cpp
class Solution {
public:
    int lowerBound(vector<int>& arr, int x){
        int low = 0, high = arr.size()-1, ans = arr.size();
        while(low<=high){
            int mid = low + (high-low)/2;
            if(arr[mid] >= x){
                ans = mid;
                high = mid - 1;
            }else{
                low = mid + 1;
            }
        }
        return ans;
    }
    vector<int> findClosestElements(vector<int>& arr, int k, int x) {
        int low = 0, high = arr.size()-k;
        while(low<high){
            int mid = low + (high-low)/2;
            if(x - arr[mid] > arr[mid+k] - x) low = mid + 1;
            else high = mid;
        }
        return vector<int>(arr.begin()+low, arr.begin()+low+k);
    }
};
```

### Search in Rotated Sorted Array (Qualcomm, Oracle)

**Question.** A sorted array of distinct integers is rotated at an unknown pivot. Return the index of target, or −1, in O(log n).

**Example.** nums = [4,5,6,7,0,1,2], target = 0 → **4**

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int low = 0, high = nums.size()-1;
        while(low<=high){
            int mid = low + (high-low)/2;
            if(nums[mid] == target) return mid;
            if(nums[low] <= nums[mid]){
                if(nums[low] <= target && target < nums[mid]) high = mid - 1;
                else low = mid + 1;
            }else{
                if(nums[mid] < target && target <= nums[high]) low = mid + 1;
                else high = mid - 1;
            }
        }
        return -1;
    }
};
```

### First and Last Occurrence in a Sorted Array (Oracle)

**Question.** Return the first and last index of target in a sorted array, or [−1, −1] if it is not present.

**Example.** nums = [5,7,7,8,8,10], target = 8 → **[3,4]**

```cpp
class Solution {
public:
    int findPos(vector<int>& nums, int target, bool first){
        int low = 0, high = nums.size()-1, ans = -1;
        while(low<=high){
            int mid = low + (high-low)/2;
            if(nums[mid] == target){
                ans = mid;
                if(first) high = mid - 1;
                else low = mid + 1;
            }else if(nums[mid] < target){
                low = mid + 1;
            }else{
                high = mid - 1;
            }
        }
        return ans;
    }
    vector<int> searchRange(vector<int>& nums, int target) {
        return {findPos(nums, target, true), findPos(nums, target, false)};
    }
};
```

### Kth Largest Element (Min-Heap) (Oracle)

**Question.** Find the kth largest element in an unsorted array.

**Example.** nums = [3,2,1,5,6,4], k = 2 → **5**

```cpp
class Solution {
public:
    int findKthLargest(vector<int>& nums, int k) {
        priority_queue<int, vector<int>, greater<int>> pq;
        for(int x : nums){
            pq.push(x);
            if(pq.size() > k) pq.pop();
        }
        return pq.top();
    }
};
```

### Kth Smallest Element Using Quickselect (MathWorks)

**Question.** Find the kth smallest element in an unsorted array in average O(n) using quickselect.

**Example.** nums = [7,10,4,3,20,15], k = 3 → **7**

```cpp
class Solution {
public:
    int partition(vector<int>& nums, int low, int high){
        int pivot = nums[high];
        int i = low;
        for(int j=low;j<high;j++){
            if(nums[j] < pivot){
                swap(nums[i], nums[j]);
                i++;
            }
        }
        swap(nums[i], nums[high]);
        return i;
    }
    int kthSmallest(vector<int>& nums, int k) {
        int low = 0, high = nums.size()-1;
        while(low<=high){
            int r = low + rand() % (high-low+1);
            swap(nums[r], nums[high]);
            int p = partition(nums, low, high);
            if(p == k-1) return nums[p];
            if(p < k-1) low = p + 1;
            else high = p - 1;
        }
        return -1;
    }
};
```

### Move Zeroes to the Beginning, One Pass, O(1) Space (Nvidia)

**Question.** Move all zeroes to the beginning of the array in one pass and O(1) space, keeping the order of the non-zero elements.

**Example.** [1,0,2,0,3] → **[0,0,1,2,3]**

```cpp
class Solution {
public:
    void moveZeroesToFront(vector<int>& nums) {
        int n=nums.size();
        int j = n-1;
        for(int i=n-1;i>=0;i--){
            if(nums[i] != 0){
                swap(nums[i], nums[j]);
                j--;
            }
        }
    }
};
```

### Sort an Array of Only 1, 2 and 3 (Atlassian)

**Question.** Sort an array containing only the values 1, 2 and 3 in one pass and in place.

**Example.** [3,1,2,3,1] → **[1,1,2,3,3]**

```cpp
class Solution {
public:
    void sortArray(vector<int>& nums) {
        int low = 0, mid = 0, high = nums.size()-1;
        while(mid<=high){
            if(nums[mid] == 1){
                swap(nums[low], nums[mid]);
                low++;
                mid++;
            }else if(nums[mid] == 2){
                mid++;
            }else{
                swap(nums[mid], nums[high]);
                high--;
            }
        }
    }
};
```

### Large Number: Greater Than Twice All Others (Google)

**Question.** Return the index of the largest element if it is at least twice every other element, else −1. Follow-up: also return the index of the 2nd largest if it is at least twice every remaining element (and the largest qualifies), else −1.

**Example.** [2,9,1,19] → largest at **3** (19 ≥ 2·9); follow-up: 9 ≥ 2·2 → **1**

```cpp
class Solution {
public:
    vector<int> largeNumber(vector<int>& nums) {
        int n=nums.size();
        int first = -1, second = -1, third = -1;
        for(int i=0;i<n;i++){
            if(first == -1 || nums[i] > nums[first]){
                third = second;
                second = first;
                first = i;
            }else if(second == -1 || nums[i] > nums[second]){
                third = second;
                second = i;
            }else if(third == -1 || nums[i] > nums[third]){
                third = i;
            }
        }
        int ans1 = -1, ans2 = -1;
        if(second == -1 || 1LL*nums[first] >= 2LL*nums[second]) ans1 = first;
        if(ans1 != -1 && second != -1){
            if(third == -1 || 1LL*nums[second] >= 2LL*nums[third]) ans2 = second;
        }
        return {ans1, ans2};
    }
};
```

### Longest Palindromic Substring (Navi)

**Question.** Return the longest palindromic substring of s. (Expand around every centre; Manacher's algorithm does it in O(n).)

**Example.** s = "babad" → **"bab"** (or "aba")

```cpp
class Solution {
public:
    string longestPalindrome(string s) {
        int n=s.size();
        int start = 0, maxLen = 0;
        for(int i=0;i<n;i++){
            for(int k=0;k<2;k++){
                int l = i, r = i + k;
                while(l>=0 && r<n && s[l]==s[r]){
                    l--;
                    r++;
                }
                if(r-l-1 > maxLen){
                    maxLen = r-l-1;
                    start = l+1;
                }
            }
        }
        return s.substr(start, maxLen);
    }
};
```

### Valid Palindrome With At Most One Deletion (Meltwater)

**Question.** Return true if s can become a palindrome after deleting at most one character.

**Example.** s = "abca" → **true** (delete 'c')

```cpp
class Solution {
public:
    bool isPal(string& s, int l, int r){
        while(l<r){
            if(s[l] != s[r]) return false;
            l++;
            r--;
        }
        return true;
    }
    bool validPalindrome(string s) {
        int l = 0, r = s.size()-1;
        while(l<r){
            if(s[l] != s[r]){
                return isPal(s, l+1, r) || isPal(s, l, r-1);
            }
            l++;
            r--;
        }
        return true;
    }
};
```

### Longest Substring Without Repeating Characters (Oracle, Qualcomm)

**Question.** Return the length of the longest substring that has no repeating characters.

**Example.** s = "abcabcbb" → **3** ("abc")

```cpp
class Solution {
public:
    int lengthOfLongestSubstring(string s) {
        vector<int> last(256,-1);
        int ans = 0, left = 0;
        for(int i=0;i<s.size();i++){
            if(last[s[i]] >= left) left = last[s[i]] + 1;
            last[s[i]] = i;
            ans = max(ans, i-left+1);
        }
        return ans;
    }
};
```

### Longest Substring With K Unique Characters (Qualcomm)

**Question.** Return the length of the longest substring that has exactly k distinct characters (−1 if none).

**Example.** s = "aabacbebebe", k = 3 → **7** ("cbebebe")

```cpp
class Solution {
public:
    int longestKSubstr(string s, int k) {
        unordered_map<char,int> mp;
        int ans = -1, left = 0;
        for(int i=0;i<s.size();i++){
            mp[s[i]]++;
            while(mp.size() > k){
                mp[s[left]]--;
                if(mp[s[left]] == 0) mp.erase(s[left]);
                left++;
            }
            if(mp.size() == k) ans = max(ans, i-left+1);
        }
        return ans;
    }
};
```

### Longest Repeating Character Replacement (Oracle)

**Question.** You can change at most k characters of s. Return the length of the longest substring containing the same letter you can get.

**Example.** s = "AABABBA", k = 1 → **4**

```cpp
class Solution {
public:
    int characterReplacement(string s, int k) {
        vector<int> cnt(26,0);
        int maxFreq = 0, left = 0, ans = 0;
        for(int i=0;i<s.size();i++){
            cnt[s[i]-'A']++;
            maxFreq = max(maxFreq, cnt[s[i]-'A']);
            while(i-left+1-maxFreq > k){
                cnt[s[left]-'A']--;
                left++;
            }
            ans = max(ans, i-left+1);
        }
        return ans;
    }
};
```

### Rotate Array (Microsoft)

**Question.** Rotate the array to the right by k steps, in place.

**Example.** nums = [1,2,3,4,5,6,7], k = 3 → **[5,6,7,1,2,3,4]**

```cpp
class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        int n=nums.size();
        k = k % n;
        reverse(nums.begin(),nums.end());
        reverse(nums.begin(),nums.begin()+k);
        reverse(nums.begin()+k,nums.end());
    }
};
```

### Reverse Words in a String (Microsoft)

**Question.** Reverse the order of words in s. Remove leading/trailing spaces and keep a single space between words.

**Example.** s = "  the sky  is blue " → **"blue is sky the"**

```cpp
class Solution {
public:
    string reverseWords(string s) {
        reverse(s.begin(),s.end());
        int n=s.size();
        int idx = 0;
        for(int i=0;i<n;i++){
            if(s[i] == ' ') continue;
            if(idx != 0) s[idx++] = ' ';
            int start = idx;
            while(i<n && s[i] != ' '){
                s[idx++] = s[i++];
            }
            reverse(s.begin()+start, s.begin()+idx);
        }
        s.resize(idx);
        return s;
    }
};
```

### Split Array Into K Subarrays Minimizing the Largest Sum (Harness)

**Question.** Split nums into k non-empty contiguous subarrays so that the largest subarray sum is minimized. Return that minimum largest sum.

**Example.** nums = [7,2,5,10,8], k = 2 → **18** ([7,2,5] and [10,8])

```cpp
class Solution {
public:
    bool canSplit(int mid, vector<int>& nums, int k){
        int splits = 1;
        int sum = 0;
        for(int num : nums){
            if(sum+num > mid){
                splits++;
                sum = num;
            }else{
                sum += num;
            }
        }
        if(splits > k) return false;
        return true;
    }
    int splitArray(vector<int>& nums, int k) {
        int low = *max_element(nums.begin(),nums.end());
        int high = accumulate(nums.begin(),nums.end(),0);
        while(low<=high){
            int mid = low + (high-low)/2;
            if(canSplit(mid, nums, k)){
                high = mid - 1;
            }else{
                low = mid + 1;
            }
        }
        return low;
    }
};
```

### Count 0s in a Sorted 1s-then-0s Array (Microsoft)

**Question.** An array has all 1s first followed by all 0s. Count the number of 0s.

**Example.** [1,1,1,1,0,0] → **2**; [1,0,0,0,0] → **4**

```cpp
class Solution {
public:
    int countZeroes(vector<int>& arr) {
        int n=arr.size();
        int low = 0, high = n-1, first = n;
        while(low<=high){
            int mid = low + (high-low)/2;
            if(arr[mid] == 0){
                first = mid;
                high = mid - 1;
            }else{
                low = mid + 1;
            }
        }
        return n - first;
    }
};
```

### String to Integer (atoi) With Error Handling (Nvidia)

**Question.** Convert a string to a 32-bit integer: skip leading spaces, read an optional sign, read digits until a non-digit, and clamp to [INT_MIN, INT_MAX] on overflow. Return 0 if there are no digits.

**Example.** s = "   -42abc" → **−42**; s = "99999999999" → **2147483647**

```cpp
class Solution {
public:
    int myAtoi(string s) {
        int n=s.size();
        int i = 0;
        while(i<n && s[i]==' ') i++;
        int sign = 1;
        if(i<n && (s[i]=='+' || s[i]=='-')){
            if(s[i]=='-') sign = -1;
            i++;
        }
        long long ans = 0;
        while(i<n && isdigit(s[i])){
            ans = ans*10 + (s[i]-'0');
            if(sign*ans > INT_MAX) return INT_MAX;
            if(sign*ans < INT_MIN) return INT_MIN;
            i++;
        }
        return sign*ans;
    }
};
```

### Integer to English Words (Typeface)

**Question.** Convert a non-negative integer to its English words representation.

**Example.** 123 → **"One Hundred Twenty Three"**

```cpp
class Solution {
public:
    vector<string> ones = {"","One","Two","Three","Four","Five","Six","Seven","Eight","Nine","Ten",
        "Eleven","Twelve","Thirteen","Fourteen","Fifteen","Sixteen","Seventeen","Eighteen","Nineteen"};
    vector<string> tens = {"","","Twenty","Thirty","Forty","Fifty","Sixty","Seventy","Eighty","Ninety"};
    string helper(int n){
        string ans = "";
        if(n >= 100){
            ans += ones[n/100] + " Hundred";
            n = n % 100;
            if(n) ans += " ";
        }
        if(n >= 20){
            ans += tens[n/10];
            n = n % 10;
            if(n) ans += " " + ones[n];
        }else if(n > 0){
            ans += ones[n];
        }
        return ans;
    }
    string numberToWords(int num) {
        if(num == 0) return "Zero";
        vector<int> values = {1000000000, 1000000, 1000, 1};
        vector<string> names = {"Billion", "Million", "Thousand", ""};
        string ans = "";
        for(int i=0;i<4;i++){
            if(num >= values[i]){
                if(ans != "") ans += " ";
                ans += helper(num/values[i]);
                if(names[i] != "") ans += " " + names[i];
                num = num % values[i];
            }
        }
        return ans;
    }
};
```

### Valid Anagram (Oracle)

**Question.** Return true if t is an anagram of s.

**Example.** s = "listen", t = "silent" → **true**

```cpp
class Solution {
public:
    bool isAnagram(string s, string t) {
        if(s.size() != t.size()) return false;
        vector<int> temp(26,0);
        for(int i=0;i<s.size();i++){
            temp[s[i]-'a']++;
            temp[t[i]-'a']--;
        }
        for(int i=0;i<26;i++){
            if(temp[i] != 0) return false;
        }
        return true;
    }
};
```

### Replace 6 With 3 and 3 With 6 in a Big Number (Oracle)

**Question.** Given a very large number as a string, replace every digit 6 with 3 and every 3 with 6.

**Example.** "1365326" → **"1635623"**

```cpp
class Solution {
public:
    string swapDigits(string num) {
        for(int i=0;i<num.size();i++){
            if(num[i] == '6') num[i] = '3';
            else if(num[i] == '3') num[i] = '6';
        }
        return num;
    }
};
```

### Next Greater Number With the Same Digits (Next Permutation) (Oracle)

**Question.** Rearrange the digits to form the next greater number (next lexicographic permutation). If it does not exist, return the smallest arrangement.

**Example.** 125324 → **125342**

```cpp
class Solution {
public:
    void nextPermutation(vector<int>& nums) {
        int n=nums.size();
        int idx = -1;
        for(int i=n-2;i>=0;i--){
            if(nums[i] < nums[i+1]){
                idx = i;
                break;
            }
        }
        if(idx == -1){
            reverse(nums.begin(),nums.end());
            return;
        }
        for(int i=n-1;i>idx;i--){
            if(nums[i] > nums[idx]){
                swap(nums[i], nums[idx]);
                break;
            }
        }
        reverse(nums.begin()+idx+1,nums.end());
    }
};
```

### Look-and-Say: Next Term of the Series (Oracle)

**Question.** Given a term of the look-and-say series, return the next term (read groups of equal digits as "count, digit").

**Example.** "1211" → **"111221"**

```cpp
class Solution {
public:
    string nextTerm(string s) {
        int n=s.size();
        string ans = "";
        int i = 0;
        while(i<n){
            int j = i;
            while(j<n && s[j]==s[i]) j++;
            ans += to_string(j-i);
            ans += s[i];
            i = j;
        }
        return ans;
    }
};
```

### Index of k in the Sorted Form of an Unsorted Array (Oracle)

**Question.** Without sorting, return the index element k would have if the array were sorted (−1 if k is absent).

**Example.** [10,4,7,1,9], k = 7 → **2**

```cpp
class Solution {
public:
    int sortedIndex(vector<int>& arr, int k) {
        int cnt = 0;
        bool found = false;
        for(int x : arr){
            if(x < k) cnt++;
            if(x == k) found = true;
        }
        if(!found) return -1;
        return cnt;
    }
};
```

### Two Elements Out of Place in a Sorted Array (FinBox)

**Question.** Exactly two elements of an ascending array were swapped. Find their indices and swap them back.

**Example.** [1,5,3,4,2,6] → indices **1 and 4** → [1,2,3,4,5,6]

```cpp
class Solution {
public:
    vector<int> fixArray(vector<int>& arr) {
        int n=arr.size();
        int first = -1, second = -1;
        for(int i=0;i<n-1;i++){
            if(arr[i] > arr[i+1]){
                if(first == -1){
                    first = i;
                    second = i+1;
                }else{
                    second = i+1;
                }
            }
        }
        if(first != -1) swap(arr[first], arr[second]);
        return {first, second};
    }
};
```

### Count Pairs Sharing at Least One Digit (Qualcomm)

**Question.** Count pairs (i < j) such that arr[i] and arr[j] have at least one decimal digit in common.

**Example.** [12,23,45,51] → **3** (12-23, 12-51, 45-51)

```cpp
class Solution {
public:
    long long countPairs(vector<int>& arr) {
        vector<long long> cnt(1024,0);
        for(int x : arr){
            int mask = 0;
            if(x == 0) mask = 1;
            while(x > 0){
                mask |= (1 << (x%10));
                x = x/10;
            }
            cnt[mask]++;
        }
        long long ans = 0;
        for(int i=1;i<1024;i++){
            if(cnt[i] == 0) continue;
            ans += cnt[i]*(cnt[i]-1)/2;
            for(int j=i+1;j<1024;j++){
                if(cnt[j] && (i & j)) ans += cnt[i]*cnt[j];
            }
        }
        return ans;
    }
};
```

### Maximum Sum Combinations (Flipkart)

**Question.** Given arrays A and B (sizes can differ), return the K largest sums A[i] + B[j].

**Example.** A = [3,2], B = [1,4], K = 2 → **[7,6]**

```cpp
class Solution {
public:
    vector<int> maxCombinations(vector<int>& A, vector<int>& B, int K) {
        sort(A.rbegin(),A.rend());
        sort(B.rbegin(),B.rend());
        priority_queue<pair<int,pair<int,int>>> pq;
        set<pair<int,int>> vis;
        pq.push({A[0]+B[0], {0,0}});
        vis.insert({0,0});
        vector<int> ans;
        while(ans.size() < K && !pq.empty()){
            auto it = pq.top();
            pq.pop();
            ans.push_back(it.first);
            int i = it.second.first, j = it.second.second;
            if(i+1 < A.size() && !vis.count({i+1,j})){
                pq.push({A[i+1]+B[j], {i+1,j}});
                vis.insert({i+1,j});
            }
            if(j+1 < B.size() && !vis.count({i,j+1})){
                pq.push({A[i]+B[j+1], {i,j+1}});
                vis.insert({i,j+1});
            }
        }
        return ans;
    }
};
```

### Replace Elements by Their Rank (SAP)

**Question.** Replace every element by its rank (smallest = 1; equal elements get the same rank).

**Example.** [20,15,26,2,98,6] → **[4,3,5,1,6,2]**

```cpp
class Solution {
public:
    vector<int> replaceWithRank(vector<int>& arr) {
        vector<int> temp = arr;
        sort(temp.begin(),temp.end());
        unordered_map<int,int> rank;
        int r = 1;
        for(int x : temp){
            if(rank.find(x) == rank.end()){
                rank[x] = r;
                r++;
            }
        }
        vector<int> ans;
        for(int x : arr){
            ans.push_back(rank[x]);
        }
        return ans;
    }
};
```

### Maximum x for Bucket Utilization (Microsoft)

**Question.** A bucket has capacity D. Player i has arr[i] balls and contributes min(arr[i], x) balls. Find the maximum x such that the total contribution does not exceed D.

**Example.** D = 30, arr = [1,4,7,35,30,200] → **6** (1+4+6+6+6+6 = 29)

```cpp
class Solution {
public:
    long long total(vector<int>& arr, int x){
        long long sum = 0;
        for(int a : arr){
            sum += min(a, x);
        }
        return sum;
    }
    int maxContribution(vector<int>& arr, int D) {
        int low = 0, high = *max_element(arr.begin(),arr.end());
        int ans = 0;
        while(low<=high){
            int mid = low + (high-low)/2;
            if(total(arr, mid) <= D){
                ans = mid;
                low = mid + 1;
            }else{
                high = mid - 1;
            }
        }
        return ans;
    }
};
```

### Count Triplets From 3 Sorted Arrays Within Distance d (Google)

**Question.** Given sorted arrays a, b, c and d, count triplets (i, j, k) with |a[i]−b[j]| ≤ d, |b[j]−c[k]| ≤ d and |a[i]−c[k]| ≤ d.

**Example.** a = [1,5,5], b = [3,4,5], c = [6,6,8], d = 1 → **4**

```cpp
class Solution {
public:
    long long cnt(vector<int>& v, long long low, long long high, bool strict){
        auto l = strict ? upper_bound(v.begin(),v.end(),low) : lower_bound(v.begin(),v.end(),low);
        auto r = upper_bound(v.begin(),v.end(),high);
        if(r < l) return 0;
        return r - l;
    }
    long long countTriplets(vector<int>& a, vector<int>& b, vector<int>& c, int d) {
        long long ans = 0;
        for(int x : a){
            ans += cnt(b, x, 1LL*x+d, false) * cnt(c, x, 1LL*x+d, false);
        }
        for(int x : b){
            ans += cnt(a, x, 1LL*x+d, true) * cnt(c, x, 1LL*x+d, false);
        }
        for(int x : c){
            ans += cnt(a, x, 1LL*x+d, true) * cnt(b, x, 1LL*x+d, true);
        }
        return ans;
    }
};
```

### Permutation Sequence (Microsoft)

**Question.** Return the kth permutation (1-indexed, in lexicographic order) of the numbers 1..n.

**Example.** n = 3, k = 3 → **"213"**

```cpp
class Solution {
public:
    string getPermutation(int n, int k) {
        vector<int> fact(n,1);
        for(int i=1;i<n;i++){
            fact[i] = fact[i-1]*i;
        }
        vector<int> nums;
        for(int i=1;i<=n;i++){
            nums.push_back(i);
        }
        string ans = "";
        k--;
        for(int i=n-1;i>=0;i--){
            int idx = k/fact[i];
            ans += to_string(nums[idx]);
            nums.erase(nums.begin()+idx);
            k = k % fact[i];
        }
        return ans;
    }
};
```
## Part 2 – Matrix, Grid and Linked Lists

### Rotate Matrix by 90° Clockwise (Qualcomm)

**Question.** Rotate an n×n matrix by 90° clockwise in place.

**Example.** [[1,2,3],[4,5,6],[7,8,9]] → **[[7,4,1],[8,5,2],[9,6,3]]**

```cpp
class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        int n=matrix.size();
        for(int i=0;i<n;i++){
            for(int j=i+1;j<n;j++){
                swap(matrix[i][j], matrix[j][i]);
            }
        }
        for(int i=0;i<n;i++){
            reverse(matrix[i].begin(),matrix[i].end());
        }
    }
};
```

### Set Matrix Zeroes, LeetCode 73 (MathWorks)

**Question.** If an element is 0, set its entire row and column to 0. Do it in place with O(1) extra space.

**Example.** [[1,1,1],[1,0,1],[1,1,1]] → **[[1,0,1],[0,0,0],[1,0,1]]**

```cpp
class Solution {
public:
    void setZeroes(vector<vector<int>>& matrix) {
        int n=matrix.size(), m=matrix[0].size();
        bool firstRow = false, firstCol = false;
        for(int j=0;j<m;j++) if(matrix[0][j]==0) firstRow = true;
        for(int i=0;i<n;i++) if(matrix[i][0]==0) firstCol = true;
        for(int i=1;i<n;i++){
            for(int j=1;j<m;j++){
                if(matrix[i][j]==0){
                    matrix[i][0] = 0;
                    matrix[0][j] = 0;
                }
            }
        }
        for(int i=1;i<n;i++){
            for(int j=1;j<m;j++){
                if(matrix[i][0]==0 || matrix[0][j]==0) matrix[i][j] = 0;
            }
        }
        if(firstRow) for(int j=0;j<m;j++) matrix[0][j] = 0;
        if(firstCol) for(int i=0;i<n;i++) matrix[i][0] = 0;
    }
};
```

### Spiral Matrix (Microsoft)

**Question.** Return all elements of an m×n matrix in spiral order.

**Example.** [[1,2,3],[4,5,6],[7,8,9]] → **[1,2,3,6,9,8,7,4,5]**

```cpp
class Solution {
public:
    vector<int> spiralOrder(vector<vector<int>>& matrix) {
        vector<int> ans;
        int top = 0, bottom = matrix.size()-1;
        int left = 0, right = matrix[0].size()-1;
        while(top<=bottom && left<=right){
            for(int j=left;j<=right;j++) ans.push_back(matrix[top][j]);
            top++;
            for(int i=top;i<=bottom;i++) ans.push_back(matrix[i][right]);
            right--;
            if(top<=bottom){
                for(int j=right;j>=left;j--) ans.push_back(matrix[bottom][j]);
                bottom--;
            }
            if(left<=right){
                for(int i=bottom;i>=top;i--) ans.push_back(matrix[i][left]);
                left++;
            }
        }
        return ans;
    }
};
```

### Print the Diagonals of a Matrix (Microsoft, Oracle)

**Question.** (a) Print every anti-diagonal of the matrix. (b) Print the diagonal starting at (n−1, 0) going up to (0, n−1).

**Example.** [[1,2,3],[4,5,6],[7,8,9]] → (a) **1 | 2 4 | 3 5 7 | 6 8 | 9**   (b) **7 5 3**

```cpp
class Solution {
public:
    void printDiagonals(vector<vector<int>>& matrix) {
        int n=matrix.size(), m=matrix[0].size();
        for(int d=0;d<n+m-1;d++){
            for(int i=0;i<n;i++){
                int j = d-i;
                if(j>=0 && j<m) cout<<matrix[i][j]<<" ";
            }
            cout<<endl;
        }
    }
    void printRightDiagonal(vector<vector<int>>& matrix) {
        int n=matrix.size();
        int i = n-1, j = 0;
        while(i>=0 && j<n){
            cout<<matrix[i][j]<<" ";
            i--;
            j++;
        }
        cout<<endl;
    }
};
```

### 2D Prefix Sum: Sub-Rectangle Sum Queries (Navi)

**Question.** Preprocess a matrix so that the sum of any sub-rectangle (r1,c1)–(r2,c2) can be returned in O(1).

**Example.** matrix = [[1,2],[3,4]], sumRegion(0,0,1,1) → **10**, sumRegion(1,0,1,1) → **7**

```cpp
class NumMatrix {
public:
    vector<vector<int>> pre;
    NumMatrix(vector<vector<int>>& matrix) {
        int n=matrix.size(), m=matrix[0].size();
        pre.assign(n+1, vector<int>(m+1,0));
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                pre[i][j] = matrix[i-1][j-1] + pre[i-1][j] + pre[i][j-1] - pre[i-1][j-1];
            }
        }
    }
    int sumRegion(int r1, int c1, int r2, int c2) {
        return pre[r2+1][c2+1] - pre[r1][c2+1] - pre[r2+1][c1] + pre[r1][c1];
    }
};
```

### Number of Islands (Qualcomm, Addverb, Oleria)

**Question.** Given a grid of '1' (land) and '0' (water), count the islands (land connected horizontally/vertically).

**Example.** ["11000","11000","00100","00011"] → **3**

```cpp
class Solution {
public:
    void dfs(vector<vector<char>>& grid, int i, int j){
        int n=grid.size(), m=grid[0].size();
        if(i<0 || j<0 || i>=n || j>=m || grid[i][j]!='1') return;
        grid[i][j] = '0';
        dfs(grid, i+1, j);
        dfs(grid, i-1, j);
        dfs(grid, i, j+1);
        dfs(grid, i, j-1);
    }
    int numIslands(vector<vector<char>>& grid) {
        int n=grid.size(), m=grid[0].size();
        int cnt = 0;
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                if(grid[i][j]=='1'){
                    cnt++;
                    dfs(grid, i, j);
                }
            }
        }
        return cnt;
    }
};
```

### Word Search (Oracle)

**Question.** Return true if word exists in the grid as a path of horizontally/vertically adjacent cells (each cell used once).

**Example.** board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED" → **true**

```cpp
class Solution {
public:
    bool dfs(vector<vector<char>>& board, string& word, int idx, int i, int j){
        if(idx == word.size()) return true;
        int n=board.size(), m=board[0].size();
        if(i<0 || j<0 || i>=n || j>=m || board[i][j]!=word[idx]) return false;
        char temp = board[i][j];
        board[i][j] = '#';
        bool found = dfs(board, word, idx+1, i+1, j) || dfs(board, word, idx+1, i-1, j) ||
                     dfs(board, word, idx+1, i, j+1) || dfs(board, word, idx+1, i, j-1);
        board[i][j] = temp;
        return found;
    }
    bool exist(vector<vector<char>>& board, string word) {
        for(int i=0;i<board.size();i++){
            for(int j=0;j<board[0].size();j++){
                if(dfs(board, word, 0, i, j)) return true;
            }
        }
        return false;
    }
};
```

### Valid Sudoku (Oracle)

**Question.** Check whether a 9×9 board is valid: each row, column and 3×3 box contains each digit 1–9 at most once ('.' = empty).

**Example.** A fully filled correct sudoku → **true**; a board with two 5s in the first row → **false**

```cpp
class Solution {
public:
    bool isValidSudoku(vector<vector<char>>& board) {
        vector<vector<bool>> row(9, vector<bool>(9,false));
        vector<vector<bool>> col(9, vector<bool>(9,false));
        vector<vector<bool>> box(9, vector<bool>(9,false));
        for(int i=0;i<9;i++){
            for(int j=0;j<9;j++){
                if(board[i][j]=='.') continue;
                int d = board[i][j]-'1';
                int b = (i/3)*3 + j/3;
                if(row[i][d] || col[j][d] || box[b][d]) return false;
                row[i][d] = col[j][d] = box[b][d] = true;
            }
        }
        return true;
    }
};
```

### Sudoku Solver (Oracle)

**Question.** Fill the empty cells ('.') of a 9×9 sudoku so that every row, column and 3×3 box contains 1–9 exactly once.

**Example.** A standard puzzle with 51 empty cells → **the unique completed grid**

```cpp
class Solution {
public:
    bool isSafe(vector<vector<char>>& board, int r, int c, char ch){
        for(int i=0;i<9;i++){
            if(board[r][i]==ch) return false;
            if(board[i][c]==ch) return false;
            if(board[3*(r/3)+i/3][3*(c/3)+i%3]==ch) return false;
        }
        return true;
    }
    bool solve(vector<vector<char>>& board){
        for(int i=0;i<9;i++){
            for(int j=0;j<9;j++){
                if(board[i][j]=='.'){
                    for(char ch='1';ch<='9';ch++){
                        if(isSafe(board, i, j, ch)){
                            board[i][j] = ch;
                            if(solve(board)) return true;
                            board[i][j] = '.';
                        }
                    }
                    return false;
                }
            }
        }
        return true;
    }
    void solveSudoku(vector<vector<char>>& board) {
        solve(board);
    }
};
```

### Rat in a Maze (MathWorks)

**Question.** In an n×n grid of 1 (open) and 0 (blocked), find all paths from (0,0) to (n−1,n−1) moving D, L, R, U without revisiting cells. Return them in lexicographic order.

**Example.** [[1,0,0,0],[1,1,0,1],[1,1,0,0],[0,1,1,1]] → **["DDRDRR","DRDDRR"]**

```cpp
class Solution {
public:
    void solve(int i, int j, vector<vector<int>>& m, int n, string path, vector<string>& ans, vector<vector<int>>& vis){
        if(i==n-1 && j==n-1){
            ans.push_back(path);
            return;
        }
        int di[] = {1, 0, 0, -1};
        int dj[] = {0, -1, 1, 0};
        string dir = "DLRU";
        for(int k=0;k<4;k++){
            int ni = i+di[k], nj = j+dj[k];
            if(ni>=0 && nj>=0 && ni<n && nj<n && !vis[ni][nj] && m[ni][nj]==1){
                vis[i][j] = 1;
                solve(ni, nj, m, n, path+dir[k], ans, vis);
                vis[i][j] = 0;
            }
        }
    }
    vector<string> findPath(vector<vector<int>>& m) {
        int n=m.size();
        vector<string> ans;
        vector<vector<int>> vis(n, vector<int>(n,0));
        if(m[0][0]==1) solve(0, 0, m, n, "", ans, vis);
        return ans;
    }
};
```

### Grid With Ghosts: Stationary, Then Moving Ghosts (Google)

**Question.** A man moves in 4 directions from S to E on a grid. (a) Ghost cells are blocked: return the shortest path length. (b) Ghosts also move one step per turn: the man can enter a cell only if he reaches it strictly before every ghost (multi-source BFS from all ghosts first).

**Example.** 3×3 grid, S = (0,0), E = (2,2), one stationary ghost at (1,1) → **4**

```cpp
class Solution {
public:
    int shortestPath(vector<string>& grid, int sr, int sc, int er, int ec, bool ghostsMove) {
        int n=grid.size(), m=grid[0].size();
        int dr[] = {1,-1,0,0};
        int dc[] = {0,0,1,-1};
        vector<vector<int>> ghost(n, vector<int>(m,INT_MAX));
        queue<pair<int,int>> q;
        for(int i=0;i<n;i++){
            for(int j=0;j<m;j++){
                if(grid[i][j]=='G'){
                    ghost[i][j] = 0;
                    q.push({i,j});
                }
            }
        }
        while(ghostsMove && !q.empty()){
            auto it = q.front();
            q.pop();
            for(int k=0;k<4;k++){
                int nr = it.first+dr[k], nc = it.second+dc[k];
                if(nr>=0 && nc>=0 && nr<n && nc<m && ghost[nr][nc]==INT_MAX){
                    ghost[nr][nc] = ghost[it.first][it.second]+1;
                    q.push({nr,nc});
                }
            }
        }
        vector<vector<int>> dist(n, vector<int>(m,-1));
        q.push({sr,sc});
        dist[sr][sc] = 0;
        while(!q.empty()){
            auto it = q.front();
            q.pop();
            int r = it.first, c = it.second;
            if(r==er && c==ec) return dist[r][c];
            for(int k=0;k<4;k++){
                int nr = r+dr[k], nc = c+dc[k];
                if(nr<0 || nc<0 || nr>=n || nc>=m || dist[nr][nc]!=-1 || grid[nr][nc]=='G') continue;
                if(ghostsMove && dist[r][c]+1 >= ghost[nr][nc]) continue;
                dist[nr][nc] = dist[r][c]+1;
                q.push({nr,nc});
            }
        }
        return -1;
    }
};
```

### Bishop Moves on a Chessboard (Nvidia)

**Question.** Return the minimum number of moves a bishop needs to go from (r1, c1) to (r2, c2) on an empty chessboard, or −1 if impossible.

**Example.** (0,0) → (2,2): **1**; (0,0) → (0,2): **2**; (0,0) → (0,1): **−1**

```cpp
class Solution {
public:
    int bishopMoves(int r1, int c1, int r2, int c2) {
        if(r1==r2 && c1==c2) return 0;
        if((r1+c1)%2 != (r2+c2)%2) return -1;
        if(abs(r1-r2) == abs(c1-c2)) return 1;
        return 2;
    }
};
```

### Reverse a Linked List: Iterative and Recursive (MathWorks)

**Question.** Reverse a singly linked list, both iteratively and recursively.

**Example.** 1→2→3→4→5 → **5→4→3→2→1**

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* prev = NULL;
        ListNode* curr = head;
        while(curr != NULL){
            ListNode* next = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next;
        }
        return prev;
    }
    ListNode* reverseListRecursive(ListNode* head) {
        if(head == NULL || head->next == NULL) return head;
        ListNode* newHead = reverseListRecursive(head->next);
        head->next->next = head;
        head->next = NULL;
        return newHead;
    }
};
```

### Reverse Linked List II: Between Positions left and right, #92 (MathWorks)

**Question.** Reverse the nodes from position left to position right (1-indexed) and return the list.

**Example.** 1→2→3→4→5, left = 2, right = 4 → **1→4→3→2→5**

```cpp
class Solution {
public:
    ListNode* reverseBetween(ListNode* head, int left, int right) {
        ListNode* dummy = new ListNode(0);
        dummy->next = head;
        ListNode* prev = dummy;
        for(int i=1;i<left;i++) prev = prev->next;
        ListNode* curr = prev->next;
        for(int i=0;i<right-left;i++){
            ListNode* next = curr->next;
            curr->next = next->next;
            next->next = prev->next;
            prev->next = next;
        }
        return dummy->next;
    }
};
```

### Swap Nodes in Pairs, #24 (Qualcomm)

**Question.** Swap every two adjacent nodes of a linked list (swap nodes, not values).

**Example.** 1→2→3→4 → **2→1→4→3**

```cpp
class Solution {
public:
    ListNode* swapPairs(ListNode* head) {
        ListNode* dummy = new ListNode(0);
        dummy->next = head;
        ListNode* prev = dummy;
        while(prev->next != NULL && prev->next->next != NULL){
            ListNode* a = prev->next;
            ListNode* b = a->next;
            a->next = b->next;
            b->next = a;
            prev->next = b;
            prev = a;
        }
        return dummy->next;
    }
};
```

### Merge Two Sorted Lists, #21 (Qualcomm)

**Question.** Merge two sorted linked lists into one sorted list.

**Example.** 1→2→4 and 1→3→4 → **1→1→2→3→4→4**

```cpp
class Solution {
public:
    ListNode* mergeTwoLists(ListNode* list1, ListNode* list2) {
        ListNode* dummy = new ListNode(0);
        ListNode* temp = dummy;
        while(list1 != NULL && list2 != NULL){
            if(list1->val <= list2->val){
                temp->next = list1;
                list1 = list1->next;
            }else{
                temp->next = list2;
                list2 = list2->next;
            }
            temp = temp->next;
        }
        if(list1 != NULL) temp->next = list1;
        else temp->next = list2;
        return dummy->next;
    }
};
```

### Remove Nth Node From the End, When N May Exceed the Length (Qualcomm)

**Question.** Remove the nth node from the end in one pass. If n is larger than the length, return the list unchanged.

**Example.** 1→2→3→4→5, n = 2 → **1→2→3→5**; n = 9 → **unchanged**

```cpp
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        ListNode* dummy = new ListNode(0);
        dummy->next = head;
        ListNode* fast = dummy;
        ListNode* slow = dummy;
        for(int i=0;i<=n;i++){
            if(fast == NULL) return head;
            fast = fast->next;
        }
        while(fast != NULL){
            fast = fast->next;
            slow = slow->next;
        }
        ListNode* del = slow->next;
        slow->next = del->next;
        delete del;
        return dummy->next;
    }
};
```

### Linked List Cycle: Detect and Find the Start (TCS, SAP, MathWorks)

**Question.** Detect whether a linked list has a cycle and return the node where the cycle begins (NULL if no cycle). Be ready to prove why it works: if head→start = a and start→meeting point = b, then 2(a+b) = a+b+kL, so a = kL − b; walking a steps from head and from the meeting point lands both pointers on the start.

**Example.** 3→2→0→−4→(back to 2) → **node 2**

```cpp
class Solution {
public:
    ListNode *detectCycle(ListNode *head) {
        ListNode* slow = head;
        ListNode* fast = head;
        while(fast != NULL && fast->next != NULL){
            slow = slow->next;
            fast = fast->next->next;
            if(slow == fast){
                ListNode* temp = head;
                while(temp != slow){
                    temp = temp->next;
                    slow = slow->next;
                }
                return temp;
            }
        }
        return NULL;
    }
};
```

### Find the Duplicate Number (MathWorks)

**Question.** nums has n + 1 integers in [1, n] with one repeated value. Find it without modifying the array and using O(1) extra space.

**Example.** [1,3,4,2,2] → **2**

```cpp
class Solution {
public:
    int findDuplicate(vector<int>& nums) {
        int slow = nums[0];
        int fast = nums[0];
        do{
            slow = nums[slow];
            fast = nums[nums[fast]];
        }while(slow != fast);
        slow = nums[0];
        while(slow != fast){
            slow = nums[slow];
            fast = nums[fast];
        }
        return slow;
    }
};
```

### Intersection of Two Linked Lists (Oracle)

**Question.** Return the node where two singly linked lists intersect, or NULL.

**Example.** A: 4→1→8→4→5, B: 5→6→1→8→4→5 (sharing 8→4→5) → **node 8**

```cpp
class Solution {
public:
    ListNode *getIntersectionNode(ListNode *headA, ListNode *headB) {
        ListNode* a = headA;
        ListNode* b = headB;
        while(a != b){
            if(a == NULL) a = headB;
            else a = a->next;
            if(b == NULL) b = headA;
            else b = b->next;
        }
        return a;
    }
};
```

### Copy List With Random Pointer (Oracle)

**Question.** Each node has a next and a random pointer. Return a deep copy of the list.

**Example.** [[7,null],[13,0],[11,4],[10,2],[1,0]] → **a new list with the same values and random links**

```cpp
class Solution {
public:
    Node* copyRandomList(Node* head) {
        if(head == NULL) return NULL;
        Node* temp = head;
        while(temp != NULL){
            Node* copy = new Node(temp->val);
            copy->next = temp->next;
            temp->next = copy;
            temp = copy->next;
        }
        temp = head;
        while(temp != NULL){
            if(temp->random != NULL) temp->next->random = temp->random->next;
            temp = temp->next->next;
        }
        Node* newHead = head->next;
        temp = head;
        while(temp != NULL){
            Node* copy = temp->next;
            temp->next = copy->next;
            if(copy->next != NULL) copy->next = copy->next->next;
            temp = temp->next;
        }
        return newHead;
    }
};
```

### Delete a Node Given Only a Pointer to It (Nvidia)

**Question.** Delete a given node (not the tail) from a singly linked list when you have no access to the head.

**Example.** 4→5→1→9, node = 5 → **4→1→9**

```cpp
class Solution {
public:
    void deleteNode(ListNode* node) {
        ListNode* next = node->next;
        node->val = next->val;
        node->next = next->next;
        delete next;
    }
};
```

### Fractional (n/k)-th Node (MathWorks)

**Question.** Given a linked list of unknown length n and an integer k, return the ceil(n/k)-th node in one pass.

**Example.** 1→2→3→4→5→6→7, k = 3 → ceil(7/3) = 3 → **node 3**

```cpp
class Solution {
public:
    ListNode* fractionalNode(ListNode* head, int k) {
        ListNode* ans = NULL;
        int i = 0;
        ListNode* temp = head;
        while(temp != NULL){
            if(i % k == 0){
                if(ans == NULL) ans = head;
                else ans = ans->next;
            }
            i++;
            temp = temp->next;
        }
        return ans;
    }
};
```

### Middle of a Doubly Linked List (Nvidia)

**Question.** Return the middle node of a doubly linked list (for even length, the second middle).

**Example.** 1⇄2⇄3⇄4⇄5 → **3**; 1⇄2⇄3⇄4 → **3**

```cpp
class Solution {
public:
    Node* middleNode(Node* head) {
        Node* slow = head;
        Node* fast = head;
        while(fast != NULL && fast->next != NULL){
            slow = slow->next;
            fast = fast->next->next;
        }
        return slow;
    }
};
```

### Linked List Class With Constructor and Reverse (MathWorks)

**Question.** Implement a linked list class whose constructor takes a list of values, with methods to reverse and print the list.

**Example.** LinkedList l({1,2,3}); l.reverse(); l.print() → **3 2 1**

```cpp
class Node {
public:
    int val;
    Node* next;
    Node(int v){
        val = v;
        next = NULL;
    }
};
class LinkedList {
public:
    Node* head;
    LinkedList(vector<int> values){
        head = NULL;
        for(int i=values.size()-1;i>=0;i--){
            Node* node = new Node(values[i]);
            node->next = head;
            head = node;
        }
    }
    void reverse(){
        Node* prev = NULL;
        Node* curr = head;
        while(curr != NULL){
            Node* next = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next;
        }
        head = prev;
    }
    void print(){
        Node* temp = head;
        while(temp != NULL){
            cout<<temp->val<<" ";
            temp = temp->next;
        }
        cout<<endl;
    }
    ~LinkedList(){
        while(head != NULL){
            Node* next = head->next;
            delete head;
            head = next;
        }
    }
};
```
## Part 3 – Stacks, Queues, Heaps and Trees

### Min Stack: getMin in O(1) (MathWorks, SAP)

**Question.** Design a stack supporting push, pop, top and getMin, all in O(1).

**Example.** push(−2), push(0), push(−3), getMin() → **−3**, pop(), top() → **0**, getMin() → **−2**

```cpp
class MinStack {
public:
    stack<pair<int,int>> st;
    MinStack() {}
    void push(int val) {
        if(st.empty()) st.push({val,val});
        else st.push({val, min(val, st.top().second)});
    }
    void pop() {
        st.pop();
    }
    int top() {
        return st.top().first;
    }
    int getMin() {
        return st.top().second;
    }
};
```

### Stack With getMin and getMax in O(1) (SAP)

**Question.** Implement a stack class with push, pop, getMin and getMax, each in O(1).

**Example.** push(3), push(7), push(1) → getMin() = **1**, getMax() = **7**; pop() → getMin() = **3**

```cpp
class MinMaxStack {
public:
    stack<vector<int>> st;
    void push(int x) {
        if(st.empty()){
            st.push({x, x, x});
        }else{
            st.push({x, min(x, st.top()[1]), max(x, st.top()[2])});
        }
    }
    void pop() {
        if(!st.empty()) st.pop();
    }
    int top() {
        return st.top()[0];
    }
    int getMin() {
        return st.top()[1];
    }
    int getMax() {
        return st.top()[2];
    }
};
```

### Stack With popAllK (Remove Every Occurrence of k) (Oracle)

**Question.** Implement a stack (push, pop, peek) using an array, plus popAllK(k) which removes every occurrence of k from the stack while keeping the order of the other elements.

**Example.** push 1,5,2,5,3 then popAllK(5) → stack (bottom→top) **1,2,3**

```cpp
class MyStack {
public:
    vector<int> arr;
    void push(int x) {
        arr.push_back(x);
    }
    int pop() {
        if(arr.empty()) return -1;
        int x = arr.back();
        arr.pop_back();
        return x;
    }
    int peek() {
        if(arr.empty()) return -1;
        return arr.back();
    }
    void popAllK(int k) {
        int j = 0;
        for(int i=0;i<arr.size();i++){
            if(arr[i] != k){
                arr[j] = arr[i];
                j++;
            }
        }
        arr.resize(j);
    }
};
```

### Max Stack: kth Maximum Element in a Stack (SAP)

**Question.** Implement a stack with push and pop plus maxK(k) that returns the kth largest element currently in the stack.

**Example.** push 4, 9, 2, 7 → maxK(2) = **7**; pop() → maxK(2) = **4**

```cpp
class MaxStack {
public:
    stack<int> st;
    multiset<int> ms;
    void push(int x) {
        st.push(x);
        ms.insert(x);
    }
    int pop() {
        int x = st.top();
        st.pop();
        ms.erase(ms.find(x));
        return x;
    }
    int maxK(int k) {
        if(k > ms.size()) return -1;
        auto it = ms.rbegin();
        advance(it, k-1);
        return *it;
    }
};
```

### Implement Stack Using Queues (Qualcomm)

**Question.** Implement a LIFO stack using only queue operations (push, pop, top, empty).

**Example.** push(1), push(2), top() → **2**, pop() → **2**, empty() → **false**

```cpp
class MyStack {
public:
    queue<int> q;
    MyStack() {}
    void push(int x) {
        q.push(x);
        for(int i=0;i<q.size()-1;i++){
            q.push(q.front());
            q.pop();
        }
    }
    int pop() {
        int x = q.front();
        q.pop();
        return x;
    }
    int top() {
        return q.front();
    }
    bool empty() {
        return q.empty();
    }
};
```

### Largest Rectangle in a Histogram With a Negative Side (Typeface)

**Question.** Variation of Largest Rectangle in Histogram: bars can be positive (above y = 0) or negative (below y = 0). A rectangle must stay on one side of the axis. Return the largest rectangle area.

**Example.** heights = [2,1,-3,-4,-2,5,6] → **10** (positive side: bars 5,6 give 2×5 = 10; negative side best is bars −3,−4 giving 2×3 = 6)

```cpp
class Solution {
public:
    long long largestRectangleArea(vector<long long>& h) {
        int n=h.size();
        stack<int> st;
        long long ans = 0;
        for(int i=0;i<=n;i++){
            long long curr = (i==n) ? 0 : h[i];
            while(!st.empty() && h[st.top()] >= curr){
                long long height = h[st.top()];
                st.pop();
                int width = st.empty() ? i : i-st.top()-1;
                ans = max(ans, height*width);
            }
            st.push(i);
        }
        return ans;
    }
    long long largestArea(vector<int>& heights) {
        int n=heights.size();
        vector<long long> pos(n), neg(n);
        for(int i=0;i<n;i++){
            pos[i] = max(0, heights[i]);
            neg[i] = max(0, -heights[i]);
        }
        return max(largestRectangleArea(pos), largestRectangleArea(neg));
    }
};
```

### Next Greater Element I (MathWorks)

**Question.** For each element of nums1 (a subset of nums2), find the next greater element to its right in nums2, or −1.

**Example.** nums1 = [4,1,2], nums2 = [1,3,4,2] → **[−1,3,−1]**

```cpp
class Solution {
public:
    vector<int> nextGreaterElement(vector<int>& nums1, vector<int>& nums2) {
        unordered_map<int,int> mp;
        stack<int> st;
        for(int i=nums2.size()-1;i>=0;i--){
            while(!st.empty() && st.top() <= nums2[i]) st.pop();
            if(st.empty()) mp[nums2[i]] = -1;
            else mp[nums2[i]] = st.top();
            st.push(nums2[i]);
        }
        vector<int> ans;
        for(int x : nums1) ans.push_back(mp[x]);
        return ans;
    }
};
```

### Next Greater Element II (Circular Array) (Flipkart)

**Question.** For each element of a circular array, return the next greater element (searching circularly), or −1.

**Example.** nums = [1,2,1] → **[2,−1,2]**

```cpp
class Solution {
public:
    vector<int> nextGreaterElements(vector<int>& nums) {
        int n=nums.size();
        vector<int> ans(n,-1);
        stack<int> st;
        for(int i=2*n-1;i>=0;i--){
            while(!st.empty() && st.top() <= nums[i%n]) st.pop();
            if(i<n && !st.empty()) ans[i] = st.top();
            st.push(nums[i%n]);
        }
        return ans;
    }
};
```

### Balanced Parentheses in O(1) Space (Apple)

**Question.** Check whether a string of only '(' and ')' is balanced using O(1) extra space. (For multiple bracket types a stack is needed.)

**Example.** "(()())" → **true**; "())(" → **false**

```cpp
class Solution {
public:
    bool isBalanced(string s) {
        int cnt = 0;
        for(int i=0;i<s.size();i++){
            if(s[i]=='(') cnt++;
            else cnt--;
            if(cnt < 0) return false;
        }
        return cnt == 0;
    }
};
```

### Longest Valid Parentheses (Oracle)

**Question.** Return the length of the longest valid (well-formed) parentheses substring.

**Example.** s = ")()())" → **4**

```cpp
class Solution {
public:
    int longestValidParentheses(string s) {
        stack<int> st;
        st.push(-1);
        int ans = 0;
        for(int i=0;i<s.size();i++){
            if(s[i]=='('){
                st.push(i);
            }else{
                st.pop();
                if(st.empty()) st.push(i);
                else ans = max(ans, i-st.top());
            }
        }
        return ans;
    }
};
```

### Decode String / Expand 2(3{}) (SAP)

**Question.** Expand an encoded string where k[...] (or k(...)) means the content is repeated k times; groups can be nested.

**Example.** "3[a2[c]]" → **"accaccacc"**; "2(3{})" → **"({}{}{})({}{}{})"** (brackets kept as in the SAP version)

```cpp
class Solution {
public:
    string decodeString(string s) {
        stack<int> counts;
        stack<string> strs;
        string curr = "";
        int num = 0;
        for(char c : s){
            if(isdigit(c)){
                num = num*10 + (c-'0');
            }else if(c=='['){
                counts.push(num);
                strs.push(curr);
                num = 0;
                curr = "";
            }else if(c==']'){
                int k = counts.top();
                counts.pop();
                string temp = strs.top();
                strs.pop();
                for(int i=0;i<k;i++) temp += curr;
                curr = temp;
            }else{
                curr += c;
            }
        }
        return curr;
    }
};
// SAP variant "2(3{})": the repeat count applies to the following character group;
// expand "3{}" -> "{}{}{}", wrap it as "(" + ... + ")" and repeat it 2 times.
```

### Connect N Ropes With Minimum Cost (Qualcomm)

**Question.** Connecting two ropes costs the sum of their lengths. Connect all ropes into one with minimum total cost.

**Example.** [4,3,2,6] → **29**

```cpp
class Solution {
public:
    long long minCost(vector<long long>& arr) {
        priority_queue<long long, vector<long long>, greater<long long>> pq(arr.begin(),arr.end());
        long long ans = 0;
        while(pq.size() > 1){
            long long a = pq.top(); pq.pop();
            long long b = pq.top(); pq.pop();
            ans += a+b;
            pq.push(a+b);
        }
        return ans;
    }
};
```

### Max-Heap: Delete an Element (Oracle)

**Question.** Implement deletion of the element at index i from an array-based max-heap. (Deleting the root takes about 2·log₂n comparisons while sifting down: two per level.)

**Example.** heap = [50,30,40,10,20], delete index 0 → **[40,30,20,10]**

```cpp
class MaxHeap {
public:
    vector<int> heap;
    void siftUp(int i){
        while(i>0 && heap[(i-1)/2] < heap[i]){
            swap(heap[(i-1)/2], heap[i]);
            i = (i-1)/2;
        }
    }
    void siftDown(int i){
        int n=heap.size();
        while(true){
            int largest = i;
            int l = 2*i+1, r = 2*i+2;
            if(l<n && heap[l] > heap[largest]) largest = l;
            if(r<n && heap[r] > heap[largest]) largest = r;
            if(largest == i) break;
            swap(heap[i], heap[largest]);
            i = largest;
        }
    }
    void push(int x){
        heap.push_back(x);
        siftUp(heap.size()-1);
    }
    void deleteAt(int i){
        heap[i] = heap.back();
        heap.pop_back();
        if(i < heap.size()){
            siftUp(i);
            siftDown(i);
        }
    }
};
```

### Merge K Sorted Lists (Oleria)

**Question.** Merge k sorted linked lists into one sorted list.

**Example.** [[1,4,5],[1,3,4],[2,6]] → **1→1→2→3→4→4→5→6**

```cpp
class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        priority_queue<pair<int,ListNode*>, vector<pair<int,ListNode*>>, greater<pair<int,ListNode*>>> pq;
        for(ListNode* l : lists){
            if(l != NULL) pq.push({l->val, l});
        }
        ListNode* dummy = new ListNode(0);
        ListNode* temp = dummy;
        while(!pq.empty()){
            ListNode* node = pq.top().second;
            pq.pop();
            temp->next = node;
            temp = temp->next;
            if(node->next != NULL) pq.push({node->next->val, node->next});
        }
        return dummy->next;
    }
};
```

### Left View and Top View of a Binary Tree (Qualcomm, Oracle)

**Question.** (a) Left view: the first node of every level. (b) Top view: nodes visible from above, from leftmost to rightmost column.

**Example.** Tree 1(2(4,5),3(,6)) → left view **[1,2,4]**, top view **[4,2,1,3,6]**

```cpp
class Solution {
public:
    vector<int> leftView(TreeNode* root) {
        vector<int> ans;
        if(root == NULL) return ans;
        queue<TreeNode*> q;
        q.push(root);
        while(!q.empty()){
            int sz = q.size();
            for(int i=0;i<sz;i++){
                TreeNode* node = q.front();
                q.pop();
                if(i == 0) ans.push_back(node->val);
                if(node->left) q.push(node->left);
                if(node->right) q.push(node->right);
            }
        }
        return ans;
    }
    vector<int> topView(TreeNode* root) {
        vector<int> ans;
        if(root == NULL) return ans;
        map<int,int> mp;
        queue<pair<TreeNode*,int>> q;
        q.push({root,0});
        while(!q.empty()){
            auto it = q.front();
            q.pop();
            TreeNode* node = it.first;
            int col = it.second;
            if(mp.find(col) == mp.end()) mp[col] = node->val;
            if(node->left) q.push({node->left, col-1});
            if(node->right) q.push({node->right, col+1});
        }
        for(auto it : mp) ans.push_back(it.second);
        return ans;
    }
};
```

### Level Order Traversal From Leaf to Root (Qualcomm)

**Question.** Return the level order traversal from the bottom level up to the root.

**Example.** 3(9, 20(15,7)) → **[[15,7],[9,20],[3]]**

```cpp
class Solution {
public:
    vector<vector<int>> levelOrderBottom(TreeNode* root) {
        vector<vector<int>> ans;
        if(root == NULL) return ans;
        queue<TreeNode*> q;
        q.push(root);
        while(!q.empty()){
            int sz = q.size();
            vector<int> level;
            for(int i=0;i<sz;i++){
                TreeNode* node = q.front();
                q.pop();
                level.push_back(node->val);
                if(node->left) q.push(node->left);
                if(node->right) q.push(node->right);
            }
            ans.push_back(level);
        }
        reverse(ans.begin(),ans.end());
        return ans;
    }
};
```

### Print Each Column of a Binary Tree in Reverse Order (Oracle)

**Question.** Group nodes by vertical column (root = 0, left = −1, right = +1) and print each column bottom-up.

**Example.** 1(2(4,5),3(6,7)) → columns −2: **4**, −1: **2**, 0: **6 5 1**, 1: **3**, 2: **7**

```cpp
class Solution {
public:
    void printColumnsReverse(TreeNode* root) {
        if(root == NULL) return;
        map<int, deque<int>> mp;
        queue<pair<TreeNode*,int>> q;
        q.push({root,0});
        while(!q.empty()){
            auto it = q.front();
            q.pop();
            mp[it.second].push_front(it.first->val);
            if(it.first->left) q.push({it.first->left, it.second-1});
            if(it.first->right) q.push({it.first->right, it.second+1});
        }
        for(auto it : mp){
            for(int x : it.second) cout<<x<<" ";
            cout<<endl;
        }
    }
};
```

### Lowest Common Ancestor of a Binary Tree (MathWorks, Apple)

**Question.** Return the lowest common ancestor of nodes p and q. (Apple's n-ary version is the same idea with a loop over children.)

**Example.** Tree 3(5(6,2(7,4)),1(0,8)), p = 5, q = 4 → **5**

```cpp
class Solution {
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        if(root == NULL || root == p || root == q) return root;
        TreeNode* left = lowestCommonAncestor(root->left, p, q);
        TreeNode* right = lowestCommonAncestor(root->right, p, q);
        if(left != NULL && right != NULL) return root;
        if(left != NULL) return left;
        return right;
    }
};
```

### Validate Binary Search Tree (SAP)

**Question.** Check whether a binary tree is a valid BST (left subtree < node < right subtree, recursively).

**Example.** 2(1,3) → **true**; 5(1,4(3,6)) → **false**

```cpp
class Solution {
public:
    bool check(TreeNode* root, long long low, long long high){
        if(root == NULL) return true;
        if(root->val <= low || root->val >= high) return false;
        return check(root->left, low, root->val) && check(root->right, root->val, high);
    }
    bool isValidBST(TreeNode* root) {
        return check(root, LLONG_MIN, LLONG_MAX);
    }
};
```

### Convert a Binary Tree to a BST Keeping Its Structure (MathWorks)

**Question.** Convert a binary tree into a BST with the same shape (change only the values).

**Example.** 10(2(8,4),7) → **8(4(2,7),10)**

```cpp
class Solution {
public:
    void inorder(TreeNode* root, vector<int>& vals){
        if(root == NULL) return;
        inorder(root->left, vals);
        vals.push_back(root->val);
        inorder(root->right, vals);
    }
    void fill(TreeNode* root, vector<int>& vals, int& idx){
        if(root == NULL) return;
        fill(root->left, vals, idx);
        root->val = vals[idx++];
        fill(root->right, vals, idx);
    }
    void binaryTreeToBST(TreeNode* root) {
        vector<int> vals;
        inorder(root, vals);
        sort(vals.begin(),vals.end());
        int idx = 0;
        fill(root, vals, idx);
    }
};
```

### Largest BST Subtree, Then Delete It (Oracle)

**Question.** Find the largest subtree that is a BST in one traversal (O(n)), then delete that subtree from the tree.

**Example.** 10(5(1,8),15(,7)) → largest BST is **5(1,8)** (size 3); after deletion the tree is 10(,15(,7))

```cpp
class Solution {
public:
    TreeNode* best = NULL;
    int bestSize = 0;
    vector<int> solve(TreeNode* root){
        if(root == NULL) return {1, 0, INT_MAX, INT_MIN};
        vector<int> l = solve(root->left);
        vector<int> r = solve(root->right);
        if(l[0] && r[0] && l[3] < root->val && root->val < r[2]){
            int size = l[1]+r[1]+1;
            if(size > bestSize){
                bestSize = size;
                best = root;
            }
            return {1, size, min(l[2], root->val), max(r[3], root->val)};
        }
        return {0, 0, 0, 0};
    }
    TreeNode* removeLargestBST(TreeNode* root) {
        solve(root);
        if(best == root) return NULL;
        queue<TreeNode*> q;
        q.push(root);
        while(!q.empty()){
            TreeNode* node = q.front();
            q.pop();
            if(node->left == best){ node->left = NULL; break; }
            if(node->right == best){ node->right = NULL; break; }
            if(node->left) q.push(node->left);
            if(node->right) q.push(node->right);
        }
        return root;
    }
};
```

### Postorder From Preorder and Inorder (Apple)

**Question.** Given the preorder and inorder traversals of a binary tree (distinct values), return its postorder without building the tree.

**Example.** pre = [1,2,4,5,3,6], in = [4,2,5,1,3,6] → **[4,5,2,6,3,1]**

```cpp
class Solution {
public:
    unordered_map<int,int> pos;
    int preIdx = 0;
    void build(vector<int>& pre, int l, int r, vector<int>& post){
        if(l > r) return;
        int root = pre[preIdx++];
        int mid = pos[root];
        build(pre, l, mid-1, post);
        build(pre, mid+1, r, post);
        post.push_back(root);
    }
    vector<int> postOrder(vector<int>& pre, vector<int>& in) {
        for(int i=0;i<in.size();i++) pos[in[i]] = i;
        vector<int> post;
        build(pre, 0, in.size()-1, post);
        return post;
    }
};
```

### N Closest Elements to K in a BST (Flipkart)

**Question.** Return the n values in a BST closest to k (k may or may not be present).

**Example.** BST with values [10,15,20,22,25,30], n = 2, k = 21 → **[20,22]**

```cpp
class Solution {
public:
    void inorder(TreeNode* root, vector<int>& vals){
        if(root == NULL) return;
        inorder(root->left, vals);
        vals.push_back(root->val);
        inorder(root->right, vals);
    }
    vector<int> closestN(TreeNode* root, int n, int k) {
        vector<int> vals;
        inorder(root, vals);
        int low = 0, high = vals.size()-1;
        while(high-low+1 > n){
            if(abs(vals[low]-k) > abs(vals[high]-k)) low++;
            else high--;
        }
        return vector<int>(vals.begin()+low, vals.begin()+high+1);
    }
};
```

### Two Mirror Trees, Iterative (Microsoft)

**Question.** Check whether two binary trees are mirror images of each other, without recursion.

**Example.** 1(2,3) and 1(3,2) → **true**

```cpp
class Solution {
public:
    bool areMirror(TreeNode* a, TreeNode* b) {
        stack<TreeNode*> s1, s2;
        while(true){
            while(a != NULL && b != NULL){
                if(a->val != b->val) return false;
                s1.push(a);
                s2.push(b);
                a = a->left;
                b = b->right;
            }
            if(!(a == NULL && b == NULL)) return false;
            if(s1.empty() && s2.empty()) break;
            a = s1.top(); s1.pop();
            b = s2.top(); s2.pop();
            a = a->right;
            b = b->left;
        }
        return true;
    }
};
```
## Part 4 – Graphs

### Word Ladder II (Oleria)

**Question.** Return all shortest transformation sequences from beginWord to endWord, changing one letter at a time, where every intermediate word is in wordList.

**Example.** begin = "hit", end = "cog", list = ["hot","dot","dog","lot","log","cog"] → **[["hit","hot","dot","dog","cog"],["hit","hot","lot","log","cog"]]**

```cpp
class Solution {
public:
    void dfs(string word, string& beginWord, unordered_map<string,vector<string>>& parents,
             vector<string>& path, vector<vector<string>>& ans){
        if(word == beginWord){
            vector<string> temp = path;
            reverse(temp.begin(),temp.end());
            ans.push_back(temp);
            return;
        }
        for(string p : parents[word]){
            path.push_back(p);
            dfs(p, beginWord, parents, path, ans);
            path.pop_back();
        }
    }
    vector<vector<string>> findLadders(string beginWord, string endWord, vector<string>& wordList) {
        unordered_set<string> st(wordList.begin(),wordList.end());
        vector<vector<string>> ans;
        if(st.find(endWord) == st.end()) return ans;
        unordered_map<string,vector<string>> parents;
        unordered_set<string> level = {beginWord};
        st.erase(beginWord);
        bool found = false;
        while(!level.empty() && !found){
            for(string w : level) st.erase(w);
            unordered_set<string> next;
            for(string w : level){
                string temp = w;
                for(int i=0;i<temp.size();i++){
                    char orig = temp[i];
                    for(char c='a';c<='z';c++){
                        temp[i] = c;
                        if(st.find(temp) != st.end()){
                            next.insert(temp);
                            parents[temp].push_back(w);
                            if(temp == endWord) found = true;
                        }
                    }
                    temp[i] = orig;
                }
            }
            level = next;
        }
        if(!found) return ans;
        vector<string> path = {endWord};
        dfs(endWord, beginWord, parents, path, ans);
        return ans;
    }
};
```

### Reachability With Faulty Nodes, Then Minimum Repair Cost (Google)

**Question.** An undirected graph has some faulty nodes that cannot be visited. (a) Can you reach B from A? (b) Each edge costs 1: what is the minimum cost path? (c) A faulty node can be repaired for cost C: minimum total cost (edges + repairs)?

**Example.** 0-1-2-3 in a line, node 2 faulty, A = 0, B = 3, C = 5 → (a) **false**, (c) **3 + 5 = 8**

```cpp
class Solution {
public:
    long long minCost(int n, vector<vector<int>>& edges, vector<bool>& faulty, int A, int B, int C) {
        vector<vector<int>> adj(n);
        for(auto& e : edges){
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        vector<long long> dist(n, LLONG_MAX);
        priority_queue<pair<long long,int>, vector<pair<long long,int>>, greater<pair<long long,int>>> pq;
        dist[A] = faulty[A] ? C : 0;
        pq.push({dist[A], A});
        while(!pq.empty()){
            auto it = pq.top();
            pq.pop();
            long long d = it.first;
            int u = it.second;
            if(d > dist[u]) continue;
            for(int v : adj[u]){
                long long w = 1 + (faulty[v] ? C : 0);
                if(d + w < dist[v]){
                    dist[v] = d + w;
                    pq.push({dist[v], v});
                }
            }
        }
        return dist[B] == LLONG_MAX ? -1 : dist[B];
    }
};
// (a) is the same search with C = infinity (or a BFS that skips faulty nodes);
// (b) is a BFS that skips faulty nodes: unit edge costs.
```

### Alice and Bob Meeting With Minimum Unique Edges (Google)

**Question.** In an undirected graph, Alice is at A and Bob at B. Both must reach destination D. Minimize the number of distinct edges used (shared edges count once).

**Example.** A–X, B–X, X–Y, Y–D → **4** (A→X, B→X, then X→Y→D together)

```cpp
class Solution {
public:
    vector<int> bfs(int src, vector<vector<int>>& adj){
        vector<int> dist(adj.size(), INT_MAX);
        queue<int> q;
        q.push(src);
        dist[src] = 0;
        while(!q.empty()){
            int u = q.front();
            q.pop();
            for(int v : adj[u]){
                if(dist[v] == INT_MAX){
                    dist[v] = dist[u]+1;
                    q.push(v);
                }
            }
        }
        return dist;
    }
    int minUniqueEdges(int n, vector<vector<int>>& edges, int A, int B, int D) {
        vector<vector<int>> adj(n);
        for(auto& e : edges){
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        vector<int> da = bfs(A, adj), db = bfs(B, adj), dd = bfs(D, adj);
        int ans = INT_MAX;
        for(int m=0;m<n;m++){
            if(da[m]==INT_MAX || db[m]==INT_MAX || dd[m]==INT_MAX) continue;
            ans = min(ans, da[m] + db[m] + dd[m]);
        }
        return ans;
    }
};
```

### Router Network: Reachability, Min Hops and Optimal Transmission Rate (Google, Flipkart)

**Question.** Routers are points on a 2D plane; a router can send to another within distance k. (a) Can the source reach the destination? (b) Minimum hops? (c) If all routers share one transmission range, what is the minimum range that connects source to destination (minimize the longest edge on the path, a Dijkstra variant)?

**Example.** source (0,0), destination (4,4), routers [(2,2)], k = 3 → **true**, **2 hops**; minimum range = **2.83**

```cpp
class Solution {
public:
    double dist(vector<int>& a, vector<int>& b){
        return sqrt(1.0*(a[0]-b[0])*(a[0]-b[0]) + 1.0*(a[1]-b[1])*(a[1]-b[1]));
    }
    int minHops(vector<vector<int>>& pts, int src, int dst, double k) {
        int n=pts.size();
        vector<int> hops(n,-1);
        queue<int> q;
        q.push(src);
        hops[src] = 0;
        while(!q.empty()){
            int u = q.front();
            q.pop();
            if(u == dst) return hops[u];
            for(int v=0;v<n;v++){
                if(hops[v]==-1 && dist(pts[u], pts[v]) <= k){
                    hops[v] = hops[u]+1;
                    q.push(v);
                }
            }
        }
        return -1;
    }
    double minRange(vector<vector<int>>& pts, int src, int dst) {
        int n=pts.size();
        vector<double> best(n, 1e18);
        priority_queue<pair<double,int>, vector<pair<double,int>>, greater<pair<double,int>>> pq;
        best[src] = 0;
        pq.push({0, src});
        while(!pq.empty()){
            auto it = pq.top();
            pq.pop();
            int u = it.second;
            if(it.first > best[u]) continue;
            if(u == dst) return best[u];
            for(int v=0;v<n;v++){
                double w = max(best[u], dist(pts[u], pts[v]));
                if(w < best[v]){
                    best[v] = w;
                    pq.push({w, v});
                }
            }
        }
        return -1;
    }
};
// (a) reachability: minHops(...) != -1. "Send only to the closest router": follow one edge per node.
```

### Farthest City From All Data Centres (Google)

**Question.** Cities form an undirected graph; some cities already have data centres. Choose the city whose distance to its nearest data centre is maximum (return all such cities for ties). Follow-up: weighted edges → use Dijkstra with all data centres as sources.

**Example.** path 0-1-2-3-4, data centres at {0} → **city 4** (distance 4)

```cpp
class Solution {
public:
    vector<int> farthestCities(int n, vector<vector<int>>& edges, vector<int>& centers) {
        vector<vector<int>> adj(n);
        for(auto& e : edges){
            adj[e[0]].push_back(e[1]);
            adj[e[1]].push_back(e[0]);
        }
        vector<int> dist(n,-1);
        queue<int> q;
        for(int c : centers){
            dist[c] = 0;
            q.push(c);
        }
        while(!q.empty()){
            int u = q.front();
            q.pop();
            for(int v : adj[u]){
                if(dist[v]==-1){
                    dist[v] = dist[u]+1;
                    q.push(v);
                }
            }
        }
        int maxi = *max_element(dist.begin(),dist.end());
        vector<int> ans;
        for(int i=0;i<n;i++){
            if(dist[i]==maxi) ans.push_back(i);
        }
        return ans;
    }
};
// Cities unreachable from every centre keep dist = -1 (disconnected graph: ask the interviewer).
```

### Bus Routes: Can You Reach the Destination? (SAP)

**Question.** routes[i] lists the stops of bus i. Starting at stop source, can you reach target by changing buses? (Return the minimum number of buses.)

**Example.** routes = [[1,2,7],[3,6,7]], source = 1, target = 6 → **2**

```cpp
class Solution {
public:
    int numBusesToDestination(vector<vector<int>>& routes, int source, int target) {
        if(source == target) return 0;
        unordered_map<int,vector<int>> stopToBus;
        for(int i=0;i<routes.size();i++){
            for(int s : routes[i]) stopToBus[s].push_back(i);
        }
        vector<bool> usedBus(routes.size(), false);
        unordered_set<int> seen = {source};
        queue<pair<int,int>> q;
        q.push({source, 0});
        while(!q.empty()){
            auto it = q.front();
            q.pop();
            int stop = it.first, buses = it.second;
            for(int b : stopToBus[stop]){
                if(usedBus[b]) continue;
                usedBus[b] = true;
                for(int next : routes[b]){
                    if(next == target) return buses+1;
                    if(seen.count(next) == 0){
                        seen.insert(next);
                        q.push({next, buses+1});
                    }
                }
            }
        }
        return -1;
    }
};
```

### Snakes and Ladders: Minimum Dice Throws (Oracle)

**Question.** A board has cells 1..N with snakes and ladders (jump[i] = destination of a snake/ladder starting at i, else −1). Find the minimum number of dice throws to reach cell N from cell 1.

**Example.** N = 30; ladders 3→22, 5→8, 11→26, 20→29; snakes 27→1, 21→9, 17→4, 19→7 → **3**

```cpp
class Solution {
public:
    int minThrows(int N, vector<int>& jump) {
        vector<int> dist(N+1,-1);
        queue<int> q;
        q.push(1);
        dist[1] = 0;
        while(!q.empty()){
            int u = q.front();
            q.pop();
            if(u == N) return dist[u];
            for(int d=1;d<=6 && u+d<=N;d++){
                int v = u+d;
                if(jump[v] != -1) v = jump[v];
                if(dist[v]==-1){
                    dist[v] = dist[u]+1;
                    q.push(v);
                }
            }
        }
        return -1;
    }
};
```

### Employee–Manager Hierarchy: Total Salary Under a Manager (Oracle)

**Question.** Given employees (emp_id, manager_id, salary) and a manager id, return the total salary of everyone under that manager at any depth.

**Example.** (1,−,100), (2,1,50), (3,2,30), (4,1,20); manager 1 → **100** (50 + 30 + 20)

```cpp
class Solution {
public:
    long long dfs(int u, unordered_map<int,vector<int>>& reports, unordered_map<int,int>& salary){
        long long sum = 0;
        for(int v : reports[u]){
            sum += salary[v] + dfs(v, reports, salary);
        }
        return sum;
    }
    long long totalSalary(vector<vector<int>>& emps, int managerId) {
        unordered_map<int,vector<int>> reports;
        unordered_map<int,int> salary;
        for(auto& e : emps){
            salary[e[0]] = e[2];
            reports[e[1]].push_back(e[0]);
        }
        return dfs(managerId, reports, salary);
    }
};
```

### Graph Class With Add/Remove Node and Labelled Edges (Meltwater)

**Question.** Implement a graph class: add_node, add_edge(u, v, relation) (e.g. "knows"), remove_edge, remove_node and get neighbours.

**Example.** add_edge(1,2,"knows"), add_edge(1,3,"likes") → neighbours(1) = **{2:"knows", 3:"likes"}**; remove_node(2) → **{3:"likes"}**

```cpp
class Graph {
public:
    unordered_map<int, unordered_map<int,string>> adj;
    void addNode(int u){
        if(adj.find(u) == adj.end()) adj[u] = {};
    }
    void addEdge(int u, int v, string relation){
        addNode(u);
        addNode(v);
        adj[u][v] = relation;
    }
    void removeEdge(int u, int v){
        if(adj.find(u) != adj.end()) adj[u].erase(v);
    }
    void removeNode(int u){
        adj.erase(u);
        for(auto& it : adj) it.second.erase(u);
    }
    vector<pair<int,string>> neighbours(int u){
        vector<pair<int,string>> ans;
        for(auto it : adj[u]) ans.push_back({it.first, it.second});
        return ans;
    }
};
```

### Minimum-Weight Cuts Separating All Leaves From the Root (Google)

**Question.** A weighted tree is rooted at node 0. Cutting an edge costs its weight. Find the minimum total cost so that no leaf stays connected to the root.

**Example.** 0–1 (w = 3), 1–2 (w = 1), 1–3 (w = 5) → **3** (cut the edge 0–1)

```cpp
class Solution {
public:
    long long dfs(int u, int parent, vector<vector<pair<int,int>>>& adj){
        long long sum = 0;
        bool leaf = true;
        for(auto it : adj[u]){
            int v = it.first, w = it.second;
            if(v == parent) continue;
            leaf = false;
            sum += min((long long)w, dfs(v, u, adj));
        }
        if(leaf) return LLONG_MAX / 4;
        return sum;
    }
    long long minCut(int n, vector<vector<int>>& edges) {
        vector<vector<pair<int,int>>> adj(n);
        for(auto& e : edges){
            adj[e[0]].push_back({e[1], e[2]});
            adj[e[1]].push_back({e[0], e[2]});
        }
        return dfs(0, -1, adj);
    }
};
```

### Line Check on a Board Graph With 10^5 Nodes (Typeface)

**Question.** A board is a graph where each node has neighbours in labelled directions (e.g. "left/right", "up/down"). After placing a piece on node p, check whether there is a line of k same-coloured pieces through p in any direction.

**Example.** k = 3, pieces at nodes a–p–b along one direction → **true**

```cpp
class Solution {
public:
    int countDir(int u, int dir, int color, vector<vector<int>>& nbr, vector<int>& owner){
        int cnt = 0;
        int v = nbr[u][dir];
        while(v != -1 && owner[v] == color){
            cnt++;
            v = nbr[v][dir];
        }
        return cnt;
    }
    bool hasLine(int p, int k, vector<vector<int>>& nbr, vector<int>& owner, vector<pair<int,int>>& opposite) {
        int color = owner[p];
        for(auto it : opposite){
            int total = 1 + countDir(p, it.first, color, nbr, owner) + countDir(p, it.second, color, nbr, owner);
            if(total >= k) return true;
        }
        return false;
    }
};
// nbr[u][d] = neighbour of u in direction d (or -1); opposite = pairs of opposite directions.
// Only the lines through the new piece are checked: O(k * directions) per move instead of the whole board.
```
## Part 5 – DP, Greedy, Intervals and Sliding Windows

### Best Time to Buy and Sell Stock (One Transaction) (Oracle)

**Question.** prices[i] is the price on day i. Buy once and sell once later; return the maximum profit.

**Example.** [7,1,5,3,6,4] → **5** (buy at 1, sell at 6)

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int mini = INT_MAX, ans = 0;
        for(int p : prices){
            mini = min(mini, p);
            ans = max(ans, p-mini);
        }
        return ans;
    }
};
```

### Best Time to Buy and Sell Stock II (Unlimited Transactions) (Qualcomm, Oracle)

**Question.** You may buy and sell as many times as you like (hold at most one share). Return the maximum profit.

**Example.** [7,1,5,3,6,4] → **7** (1→5 and 3→6)

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int ans = 0;
        for(int i=1;i<prices.size();i++){
            if(prices[i] > prices[i-1]) ans += prices[i]-prices[i-1];
        }
        return ans;
    }
};
```

### Best Time to Buy and Sell Stock III and IV (At Most 2 / K Transactions) (Qualcomm, Navi)

**Question.** Return the maximum profit with at most k transactions (k = 2 for Stock III).

**Example.** k = 2, prices = [3,3,5,0,0,3,1,4] → **6**

```cpp
class Solution {
public:
    int maxProfit(int k, vector<int>& prices) {
        int n=prices.size();
        vector<vector<int>> ahead(2, vector<int>(k+1,0));
        vector<vector<int>> curr(2, vector<int>(k+1,0));
        for(int i=n-1;i>=0;i--){
            for(int buy=0;buy<=1;buy++){
                for(int cap=1;cap<=k;cap++){
                    if(buy){
                        curr[buy][cap] = max(-prices[i] + ahead[0][cap], ahead[1][cap]);
                    }else{
                        curr[buy][cap] = max(prices[i] + ahead[1][cap-1], ahead[0][cap]);
                    }
                }
            }
            ahead = curr;
        }
        return ahead[1][k];
    }
};
```

### Jump Game I (Navi)

**Question.** nums[i] is the maximum jump length from index i. Can you reach the last index from index 0?

**Example.** [2,3,1,1,4] → **true**; [3,2,1,0,4] → **false**

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int maxReach = 0;
        for(int i=0;i<nums.size();i++){
            if(i > maxReach) return false;
            maxReach = max(maxReach, i+nums[i]);
        }
        return true;
    }
};
```

### Jump Game II: Recursion → Memo → Tabulation → Greedy (Navi)

**Question.** Return the minimum number of jumps to reach the last index (it is always reachable).

**Example.** [2,3,1,1,4] → **2** (0 → 1 → 4)

```cpp
class Solution {
public:
    int solve(int i, vector<int>& nums, vector<int>& dp){
        int n=nums.size();
        if(i >= n-1) return 0;
        if(dp[i] != -1) return dp[i];
        int ans = 1e9;
        for(int j=1;j<=nums[i];j++){
            ans = min(ans, 1 + solve(i+j, nums, dp));
        }
        return dp[i] = ans;
    }
    int jumpMemo(vector<int>& nums) {
        vector<int> dp(nums.size(),-1);
        return solve(0, nums, dp);
    }
    int jump(vector<int>& nums) {
        int n=nums.size();
        int jumps = 0, end = 0, farthest = 0;
        for(int i=0;i<n-1;i++){
            farthest = max(farthest, i+nums[i]);
            if(i == end){
                jumps++;
                end = farthest;
            }
        }
        return jumps;
    }
};
```

### House Robber in O(1) Space (Qualcomm)

**Question.** You cannot rob two adjacent houses. Return the maximum amount you can rob, using O(1) space.

**Example.** [2,7,9,3,1] → **12** (2 + 9 + 1)

```cpp
class Solution {
public:
    int rob(vector<int>& nums) {
        int prev2 = 0, prev = 0;
        for(int x : nums){
            int curr = max(prev, prev2 + x);
            prev2 = prev;
            prev = curr;
        }
        return prev;
    }
};
```

### Min Cost Climbing Stairs (Qualcomm)

**Question.** cost[i] is the cost of step i. You can climb 1 or 2 steps and start at index 0 or 1. Return the minimum cost to reach the top.

**Example.** cost = [10,15,20] → **15**

```cpp
class Solution {
public:
    int minCostClimbingStairs(vector<int>& cost) {
        int n=cost.size();
        int prev2 = 0, prev = 0;
        for(int i=2;i<=n;i++){
            int curr = min(prev + cost[i-1], prev2 + cost[i-2]);
            prev2 = prev;
            prev = curr;
        }
        return prev;
    }
};
```

### Coin Change (Apple)

**Question.** Return the fewest coins needed to make amount (unlimited coins of each type), or −1.

**Example.** coins = [1,2,5], amount = 11 → **3** (5 + 5 + 1)

```cpp
class Solution {
public:
    int coinChange(vector<int>& coins, int amount) {
        vector<int> dp(amount+1, 1e9);
        dp[0] = 0;
        for(int i=1;i<=amount;i++){
            for(int c : coins){
                if(c <= i) dp[i] = min(dp[i], dp[i-c]+1);
            }
        }
        if(dp[amount] >= 1e9) return -1;
        return dp[amount];
    }
};
```

### Word Break (Navi)

**Question.** Can s be segmented into a sequence of dictionary words?

**Example.** s = "leetcode", wordDict = ["leet","code"] → **true**

```cpp
class Solution {
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> st(wordDict.begin(),wordDict.end());
        int n=s.size();
        vector<bool> dp(n+1,false);
        dp[0] = true;
        for(int i=1;i<=n;i++){
            for(int j=0;j<i;j++){
                if(dp[j] && st.find(s.substr(j,i-j)) != st.end()){
                    dp[i] = true;
                    break;
                }
            }
        }
        return dp[n];
    }
};
```

### Perfect Squares (Apple)

**Question.** Return the least number of perfect square numbers that sum to n.

**Example.** n = 12 → **3** (4 + 4 + 4)

```cpp
class Solution {
public:
    int numSquares(int n) {
        vector<int> dp(n+1, INT_MAX);
        dp[0] = 0;
        for(int i=1;i<=n;i++){
            for(int j=1;j*j<=i;j++){
                dp[i] = min(dp[i], dp[i-j*j]+1);
            }
        }
        return dp[n];
    }
};
```

### Predict the Winner: Maximum Score of Player 1 (SAP)

**Question.** Two players alternately take a number from either end of the array, both playing optimally. Return the maximum total Player 1 can collect (SAP variant of Predict the Winner).

**Example.** [1,5,233,7] → **234** (player 1 takes 1, then 233; player 2 gets 5 + 7 = 12)

```cpp
class Solution {
public:
    int maxScorePlayer1(vector<int>& nums) {
        int n=nums.size();
        vector<vector<int>> dp(n, vector<int>(n,0));
        for(int i=0;i<n;i++) dp[i][i] = nums[i];
        for(int len=2;len<=n;len++){
            for(int i=0;i+len-1<n;i++){
                int j = i+len-1;
                dp[i][j] = max(nums[i] - dp[i+1][j], nums[j] - dp[i][j-1]);
            }
        }
        int total = accumulate(nums.begin(),nums.end(),0);
        return (total + dp[0][n-1]) / 2;
    }
};
// dp[i][j] = (current player's score - opponent's score) on nums[i..j].
// Original Predict the Winner: return dp[0][n-1] >= 0.
```

### Avoid Flood in the City (Navi)

**Question.** rains[i] > 0 means lake rains[i] gets full on day i (flood if already full). rains[i] == 0 means you may dry one lake. Return the drying plan (−1 on rain days) or [] if a flood is unavoidable.

**Example.** rains = [1,2,0,0,2,1] → **[−1,−1,2,1,−1,−1]**

```cpp
class Solution {
public:
    vector<int> avoidFlood(vector<int>& rains) {
        int n=rains.size();
        vector<int> ans(n,1);
        unordered_map<int,int> full;
        set<int> dryDays;
        for(int i=0;i<n;i++){
            if(rains[i] == 0){
                dryDays.insert(i);
            }else{
                ans[i] = -1;
                int lake = rains[i];
                if(full.find(lake) != full.end()){
                    auto it = dryDays.upper_bound(full[lake]);
                    if(it == dryDays.end()) return {};
                    ans[*it] = lake;
                    dryDays.erase(it);
                }
                full[lake] = i;
            }
        }
        return ans;
    }
};
```

### Minimum Increments to Make All Root-to-Leaf Path Sums Equal (Navi)

**Question.** Each node of a binary tree has a cost. You can increase any node's cost. Return the minimum total increment so that every root-to-leaf path has the same sum.

**Example.** perfect tree n = 7, cost = [1,5,2,2,3,3,1] → **6**

```cpp
class Solution {
public:
    int ans = 0;
    int solve(int i, int n, vector<int>& cost){
        if(i >= n) return 0;
        int l = solve(2*i+1, n, cost);
        int r = solve(2*i+2, n, cost);
        ans += abs(l-r);
        return cost[i] + max(l, r);
    }
    int minIncrements(int n, vector<int>& cost) {
        solve(0, n, cost);
        return ans;
    }
};
```

### Best Basketball Team With Age and Score Constraints (Navi)

**Question.** Pick players to maximize total score, but a younger player may not have a strictly higher score than an older player in the team.

**Example.** scores = [4,5,6,5], ages = [2,1,2,1] → **16**

```cpp
class Solution {
public:
    int bestTeamScore(vector<int>& scores, vector<int>& ages) {
        int n=scores.size();
        vector<pair<int,int>> players;
        for(int i=0;i<n;i++) players.push_back({ages[i], scores[i]});
        sort(players.begin(),players.end());
        vector<int> dp(n,0);
        int ans = 0;
        for(int i=0;i<n;i++){
            dp[i] = players[i].second;
            for(int j=0;j<i;j++){
                if(players[j].second <= players[i].second){
                    dp[i] = max(dp[i], dp[j] + players[i].second);
                }
            }
            ans = max(ans, dp[i]);
        }
        return ans;
    }
};
```

### Minimum Pieces to Form a String From a Set of Strings (Microsoft)

**Question.** Given a target string (digits) and a set of strings, return the minimum number of strings (reuse allowed) whose concatenation forms the target, or −1. Counting the number of ways uses the same DP with addition.

**Example.** target = "123123", set = ["1","12","3","123"] → **2** ("123" + "123")

```cpp
class Solution {
public:
    int minPieces(string target, vector<string>& parts) {
        int n=target.size();
        vector<int> dp(n+1, 1e9);
        dp[0] = 0;
        for(int i=0;i<n;i++){
            if(dp[i] == 1e9) continue;
            for(string& p : parts){
                if(target.compare(i, p.size(), p) == 0){
                    dp[i+p.size()] = min(dp[i+p.size()], dp[i]+1);
                }
            }
        }
        if(dp[n] == 1e9) return -1;
        return dp[n];
    }
};
```

### Josephus Problem (SAP)

**Question.** n people in a circle; every kth person is eliminated. Return the position (1-indexed) of the survivor. (The CSES version prints the full removal order using an ordered set.)

**Example.** n = 5, k = 2 → **3**

```cpp
class Solution {
public:
    int josephus(int n, int k) {
        int ans = 0;
        for(int i=2;i<=n;i++){
            ans = (ans + k) % i;
        }
        return ans + 1;
    }
};
```

### Merge Intervals (Google, Microsoft)

**Question.** Merge all overlapping intervals.

**Example.** [[1,3],[2,6],[8,10],[15,18]] → **[[1,6],[8,10],[15,18]]**

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(),intervals.end());
        vector<vector<int>> ans;
        for(auto& it : intervals){
            if(ans.empty() || ans.back()[1] < it[0]){
                ans.push_back(it);
            }else{
                ans.back()[1] = max(ans.back()[1], it[1]);
            }
        }
        return ans;
    }
};
```

### Merge Meetings With Do-Not-Schedule Blocks (Google)

**Question.** Merge overlapping meetings, then remove the parts that fall inside do-not-schedule (DNS) blocks (which may overlap each other).

**Example.** meetings = [(10,50)], dns = [(30,40)] → **[(10,30),(40,50)]**

```cpp
class Solution {
public:
    vector<vector<int>> mergeIntervals(vector<vector<int>> v){
        sort(v.begin(),v.end());
        vector<vector<int>> ans;
        for(auto& it : v){
            if(ans.empty() || ans.back()[1] < it[0]) ans.push_back(it);
            else ans.back()[1] = max(ans.back()[1], it[1]);
        }
        return ans;
    }
    vector<vector<int>> schedule(vector<vector<int>>& meetings, vector<vector<int>>& dns) {
        vector<vector<int>> m = mergeIntervals(meetings);
        vector<vector<int>> d = mergeIntervals(dns);
        vector<vector<int>> ans;
        int j = 0;
        for(auto& it : m){
            int start = it[0], end = it[1];
            while(j < d.size() && d[j][1] <= start) j++;
            int k = j;
            while(k < d.size() && d[k][0] < end){
                if(d[k][0] > start) ans.push_back({start, d[k][0]});
                start = max(start, d[k][1]);
                k++;
            }
            if(start < end) ans.push_back({start, end});
        }
        return ans;
    }
};
```

### Cars in the Garage at Each Time Instant (Google)

**Question.** n time instants and an unsorted list of tickets [entry, exit] (both inclusive). Return the number of cars in the garage at every time 0..n−1.

**Example.** n = 5, tickets = [[0,2],[1,3],[2,2]] → **[1,2,3,1,0]**

```cpp
class Solution {
public:
    vector<int> carsAtEachTime(int n, vector<vector<int>>& tickets) {
        vector<int> diff(n+1,0);
        for(auto& t : tickets){
            diff[t[0]]++;
            diff[t[1]+1]--;
        }
        vector<int> ans(n);
        int curr = 0;
        for(int i=0;i<n;i++){
            curr += diff[i];
            ans[i] = curr;
        }
        return ans;
    }
};
```

### Meeting Slots Where Everyone Is Free / At Least P People Free (Google)

**Question.** Each person has a list of busy intervals within working hours [0, H). Return the hours where everyone is free; follow-up: hours where at least P people are free.

**Example.** H = 8, busy = [[[1,3]], [[2,4],[6,7]]], P = 2 → **[0,4,5,7]**

```cpp
class Solution {
public:
    vector<int> freeHours(int H, vector<vector<vector<int>>>& busy, int P) {
        vector<int> busyCnt(H+1,0);
        for(auto& person : busy){
            for(auto& b : person){
                busyCnt[b[0]]++;
                busyCnt[b[1]]--;
            }
        }
        int people = busy.size();
        vector<int> ans;
        int curr = 0;
        for(int h=0;h<H;h++){
            curr += busyCnt[h];
            if(people - curr >= P) ans.push_back(h);
        }
        return ans;
    }
};
// Everyone free: call with P = number of people.
```

### Minimum Window With Sum K (TCS)

**Question.** Return the length of the shortest subarray whose sum equals k (array of non-negative numbers), or −1.

**Example.** [1,2,3,4,5], k = 9 → **2** ([4,5])

```cpp
class Solution {
public:
    int minWindowSumK(vector<int>& arr, int k) {
        int n=arr.size();
        int left = 0, sum = 0, ans = INT_MAX;
        for(int right=0;right<n;right++){
            sum += arr[right];
            while(sum > k && left <= right){
                sum -= arr[left];
                left++;
            }
            if(sum == k) ans = min(ans, right-left+1);
        }
        if(ans == INT_MAX) return -1;
        return ans;
    }
};
// With negative numbers: use a prefix-sum hashmap storing the last index of each prefix sum.
```

### Circular Binary Array: Minimum Swaps to Group All 1s (Oleria)

**Question.** In a circular binary array, return the minimum swaps needed to group all 1s together.

**Example.** [0,1,1,1,0,0,1,1,0] → **2**

```cpp
class Solution {
public:
    int minSwaps(vector<int>& nums) {
        int n=nums.size();
        int ones = 0;
        for(int x : nums) ones += x;
        if(ones == 0) return 0;
        int curr = 0;
        for(int i=0;i<ones;i++) curr += nums[i];
        int maxOnes = curr;
        for(int i=ones;i<n+ones;i++){
            curr += nums[i%n] - nums[(i-ones)%n];
            maxOnes = max(maxOnes, curr);
        }
        return ones - maxOnes;
    }
};
```

### Meeting Rooms: Minimum Rooms Required (CloudPhysician)

**Question.** Given meeting intervals [start, end), return the minimum number of rooms required.

**Example.** [[0,30],[5,10],[15,20]] → **2**

```cpp
class Solution {
public:
    int minMeetingRooms(vector<vector<int>>& intervals) {
        vector<int> start, end;
        for(auto& it : intervals){
            start.push_back(it[0]);
            end.push_back(it[1]);
        }
        sort(start.begin(),start.end());
        sort(end.begin(),end.end());
        int rooms = 0, ans = 0, j = 0;
        for(int i=0;i<start.size();i++){
            while(j < end.size() && end[j] <= start[i]){
                rooms--;
                j++;
            }
            rooms++;
            ans = max(ans, rooms);
        }
        return ans;
    }
};
```
## Part 6 – Hashing, Data-Structure Design and Bit Manipulation

### Hash Table From Scratch With Chaining (Qualcomm, Oracle)

**Question.** Implement a hash map with put, get and remove in average O(1) using separate chaining, with resizing when the load factor gets high.

**Example.** put(1,10), put(2,20), get(1) → **10**, remove(2), get(2) → **−1**

```cpp
class MyHashMap {
public:
    vector<list<pair<int,int>>> table;
    int sz = 0;
    MyHashMap() {
        table.resize(16);
    }
    int hashKey(int key){
        return (key % (int)table.size() + table.size()) % table.size();
    }
    void rehash(){
        vector<list<pair<int,int>>> old = table;
        table.assign(old.size()*2, {});
        sz = 0;
        for(auto& bucket : old){
            for(auto& it : bucket) put(it.first, it.second);
        }
    }
    void put(int key, int value) {
        int h = hashKey(key);
        for(auto& it : table[h]){
            if(it.first == key){
                it.second = value;
                return;
            }
        }
        table[h].push_back({key,value});
        sz++;
        if(sz > 0.75*table.size()) rehash();
    }
    int get(int key) {
        int h = hashKey(key);
        for(auto& it : table[h]){
            if(it.first == key) return it.second;
        }
        return -1;
    }
    void remove(int key) {
        int h = hashKey(key);
        for(auto it = table[h].begin(); it != table[h].end(); it++){
            if(it->first == key){
                table[h].erase(it);
                sz--;
                return;
            }
        }
    }
};
```

### Cuckoo Hashing: O(1) Worst-Case Lookup (Qualcomm, Oracle)

**Question.** Implement a hash set where lookup checks at most two slots: two tables with two hash functions; inserting kicks out ("cuckoos") the occupant to its other table, rehashing if a cycle is detected.

**Example.** insert 20, 50, 53, 75 → **contains(53) = true** by checking only table1[h1(53)] and table2[h2(53)]

```cpp
class CuckooHash {
public:
    int cap;
    vector<int> t1, t2;
    CuckooHash(int c){
        cap = c;
        t1.assign(cap, INT_MIN);
        t2.assign(cap, INT_MIN);
    }
    int h1(int key){ return ((key % cap) + cap) % cap; }
    int h2(int key){ return (((key / cap) % cap) + cap) % cap; }
    bool contains(int key){
        return t1[h1(key)] == key || t2[h2(key)] == key;
    }
    bool insert(int key){
        if(contains(key)) return true;
        int curr = key;
        for(int i=0;i<2*cap;i++){
            swap(curr, t1[h1(curr)]);
            if(curr == INT_MIN) return true;
            swap(curr, t2[h2(curr)]);
            if(curr == INT_MIN) return true;
        }
        rehash(curr);
        return true;
    }
    void rehash(int pending){
        vector<int> all;
        for(int x : t1) if(x != INT_MIN) all.push_back(x);
        for(int x : t2) if(x != INT_MIN) all.push_back(x);
        all.push_back(pending);
        cap = cap*2 + 1;
        t1.assign(cap, INT_MIN);
        t2.assign(cap, INT_MIN);
        for(int x : all) insert(x);
    }
};
```

### Random Number Generator From Scratch (Oracle)

**Question.** Implement a pseudo-random number generator without library random functions, returning integers in [low, high].

**Example.** seed = 42 → a reproducible sequence such as **next(1, 6)** values in 1..6

```cpp
class RandomGen {
public:
    unsigned long long state;
    RandomGen(unsigned long long seed){
        state = seed;
    }
    unsigned long long nextRaw(){
        state = state * 6364136223846793005ULL + 1442695040888963407ULL;
        return state >> 33;
    }
    int next(int low, int high){
        return low + nextRaw() % (high - low + 1);
    }
};
// Linear congruential generator: x(n+1) = (a * x(n) + c) mod 2^64.
// Seed from the clock for different runs; for cryptography use a CSPRNG instead.
```

### Insert, Delete and GetRandom in O(1) (SAP)

**Question.** Design a set with insert, remove and getRandom (uniformly random element), all in average O(1).

**Example.** insert(1), insert(2), remove(1), getRandom() → **2**

```cpp
class RandomizedSet {
public:
    vector<int> nums;
    unordered_map<int,int> pos;
    bool insert(int val) {
        if(pos.find(val) != pos.end()) return false;
        nums.push_back(val);
        pos[val] = nums.size()-1;
        return true;
    }
    bool remove(int val) {
        if(pos.find(val) == pos.end()) return false;
        int idx = pos[val];
        int last = nums.back();
        nums[idx] = last;
        pos[last] = idx;
        nums.pop_back();
        pos.erase(val);
        return true;
    }
    int getRandom() {
        return nums[rand() % nums.size()];
    }
};
```

### LRU Cache (SAP)

**Question.** Design an LRU cache with get and put in O(1); evict the least recently used key when full.

**Example.** capacity 2: put(1,1), put(2,2), get(1) → **1**, put(3,3) evicts 2, get(2) → **−1**

```cpp
class LRUCache {
public:
    int cap;
    list<pair<int,int>> dll;
    unordered_map<int, list<pair<int,int>>::iterator> mp;
    LRUCache(int capacity) {
        cap = capacity;
    }
    int get(int key) {
        if(mp.find(key) == mp.end()) return -1;
        dll.splice(dll.begin(), dll, mp[key]);
        return mp[key]->second;
    }
    void put(int key, int value) {
        if(mp.find(key) != mp.end()){
            mp[key]->second = value;
            dll.splice(dll.begin(), dll, mp[key]);
            return;
        }
        if(dll.size() == cap){
            mp.erase(dll.back().first);
            dll.pop_back();
        }
        dll.push_front({key,value});
        mp[key] = dll.begin();
    }
};
```

### LRU Cache Without a Doubly Linked List (SAP)

**Question.** Implement the LRU cache without a doubly linked list.

**Example.** Same operations as above → **same results**

```cpp
class LRUCache {
public:
    int cap, timer = 0;
    unordered_map<int,pair<int,int>> mp;
    set<pair<int,int>> st;
    LRUCache(int capacity) {
        cap = capacity;
    }
    int get(int key) {
        if(mp.find(key) == mp.end()) return -1;
        st.erase({mp[key].second, key});
        mp[key].second = ++timer;
        st.insert({timer, key});
        return mp[key].first;
    }
    void put(int key, int value) {
        if(mp.find(key) != mp.end()){
            st.erase({mp[key].second, key});
        }else if(mp.size() == cap){
            auto oldest = *st.begin();
            st.erase(st.begin());
            mp.erase(oldest.second);
        }
        mp[key] = {value, ++timer};
        st.insert({timer, key});
    }
};
// mp: key -> (value, last used time); st ordered by time. O(log n) per operation.
```

### LFU Cache (SAP)

**Question.** Design an LFU cache: evict the least frequently used key; on ties, the least recently used among them. get and put in O(1).

**Example.** capacity 2: put(1,1), put(2,2), get(1), put(3,3) evicts **2**; get(2) → **−1**

```cpp
class LFUCache {
public:
    int cap, minFreq = 0;
    unordered_map<int,pair<int,int>> keyVal;
    unordered_map<int,list<int>> freqList;
    unordered_map<int,list<int>::iterator> pos;
    LFUCache(int capacity) {
        cap = capacity;
    }
    void touch(int key){
        int f = keyVal[key].second;
        freqList[f].erase(pos[key]);
        if(freqList[f].empty() && minFreq == f) minFreq++;
        keyVal[key].second++;
        freqList[f+1].push_front(key);
        pos[key] = freqList[f+1].begin();
    }
    int get(int key) {
        if(keyVal.find(key) == keyVal.end()) return -1;
        touch(key);
        return keyVal[key].first;
    }
    void put(int key, int value) {
        if(cap == 0) return;
        if(keyVal.find(key) != keyVal.end()){
            keyVal[key].first = value;
            touch(key);
            return;
        }
        if(keyVal.size() == cap){
            int evict = freqList[minFreq].back();
            freqList[minFreq].pop_back();
            keyVal.erase(evict);
            pos.erase(evict);
        }
        keyVal[key] = {value, 1};
        freqList[1].push_front(key);
        pos[key] = freqList[1].begin();
        minFreq = 1;
    }
};
```

### Expiring Map: put(key, value, ttl) and get(key) (SAP)

**Question.** Design a map whose entries expire after a given time. Support put(key, value, duration) and get(key) at time now (return −1 if missing or expired).

**Example.** put(1, 100, 5) at t = 0 → get(1) at t = 3 → **100**; at t = 6 → **−1**

```cpp
class ExpiringMap {
public:
    unordered_map<int,pair<int,long long>> mp;
    priority_queue<pair<long long,int>, vector<pair<long long,int>>, greater<pair<long long,int>>> pq;
    void cleanup(long long now){
        while(!pq.empty() && pq.top().first <= now){
            int key = pq.top().second;
            long long t = pq.top().first;
            pq.pop();
            if(mp.find(key) != mp.end() && mp[key].second == t) mp.erase(key);
        }
    }
    void put(int key, int value, long long duration, long long now) {
        cleanup(now);
        mp[key] = {value, now + duration};
        pq.push({now + duration, key});
    }
    int get(int key, long long now) {
        cleanup(now);
        if(mp.find(key) == mp.end()) return -1;
        return mp[key].first;
    }
};
// Thread-safe version (SAP follow-up): guard put/get/cleanup with a mutex,
// or shard the map into N parts each with its own mutex for high throughput.
```

### Stream Storing Items for a Fixed Time (Apple)

**Question.** Store a stream of incoming objects; each object must be kept for T seconds and then deleted, in order of arrival. Return the number of live objects at time now.

**Example.** T = 10; add at t = 1, 5, 12 → count(13) = **2** (the item from t = 1 expired)

```cpp
class TimedStream {
public:
    deque<pair<long long,int>> dq;
    long long T;
    TimedStream(long long t){
        T = t;
    }
    void add(int item, long long now){
        dq.push_back({now, item});
    }
    int count(long long now){
        while(!dq.empty() && dq.front().first + T <= now) dq.pop_front();
        return dq.size();
    }
};
```

### Rate Limiter With Premium and Normal Users (Typeface)

**Question.** Allow at most limit[type] requests per user in any sliding window of W seconds (e.g. premium 50, normal 20). Return whether a request is allowed.

**Example.** normal limit 2 per 10 s: requests at t = 1, 2, 3 → **true, true, false**; at t = 12 → **true**

```cpp
class RateLimiter {
public:
    unordered_map<string,queue<long long>> mp;
    unordered_map<string,int> limit;
    long long W;
    RateLimiter(long long window){
        W = window;
        limit["premium"] = 50;
        limit["normal"] = 20;
    }
    bool allow(string userId, string type, long long now){
        queue<long long>& q = mp[userId];
        while(!q.empty() && q.front() <= now - W) q.pop();
        if(q.size() >= limit[type]) return false;
        q.push(now);
        return true;
    }
};
```

### Photo Query API With Continue Tokens, Then Top K (Google)

**Question.** API: startQuery(query) and continueQuery(token) each return a page {photoIds, relevancy, continueToken} (token is empty at the end). Return all photo ids with relevancy ≥ 0.9; follow-up: the top K most relevant.

**Example.** pages [("a",0.95),("b",0.5)] → [("c",0.91)] → **["a","c"]**; top 1 → **["a"]**

```cpp
class Solution {
public:
    vector<string> relevantPhotos(string query) {
        vector<string> ans;
        QueryResponse res = startQuery(query);
        while(true){
            for(int i=0;i<res.num_photos;i++){
                if(res.relevancy[i] >= 0.9) ans.push_back(res.photoIds[i]);
            }
            if(res.continueToken == "") break;
            res = continueQuery(res.continueToken);
        }
        return ans;
    }
    vector<string> topK(string query, int k) {
        priority_queue<pair<double,string>, vector<pair<double,string>>, greater<pair<double,string>>> pq;
        QueryResponse res = startQuery(query);
        while(true){
            for(int i=0;i<res.num_photos;i++){
                pq.push({res.relevancy[i], res.photoIds[i]});
                if(pq.size() > k) pq.pop();
            }
            if(res.continueToken == "") break;
            res = continueQuery(res.continueToken);
        }
        vector<string> ans;
        while(!pq.empty()){
            ans.push_back(pq.top().second);
            pq.pop();
        }
        reverse(ans.begin(),ans.end());
        return ans;
    }
};
```

### FIFO Stock Profit and Loss (Google)

**Question.** Process transactions (symbol, shares, price, BUY/SELL) in date order. Shares are sold in FIFO order of purchase. Return the total profit or loss.

**Example.** google: buy 100 @7, buy 200 @8, sell 60 @5, sell 50 @9 → 60·(5−7) + 40·(9−7) + 10·(9−8) = **−30**

```cpp
class Solution {
public:
    long long totalProfit(vector<tuple<string,int,int,string>>& txns) {
        unordered_map<string, deque<pair<int,int>>> lots;
        long long profit = 0;
        for(auto& t : txns){
            string sym = get<0>(t);
            int qty = get<1>(t), price = get<2>(t);
            string type = get<3>(t);
            if(type == "buy"){
                lots[sym].push_back({qty, price});
            }else{
                while(qty > 0 && !lots[sym].empty()){
                    auto& lot = lots[sym].front();
                    int used = min(qty, lot.first);
                    profit += 1LL*used*(price - lot.second);
                    lot.first -= used;
                    qty -= used;
                    if(lot.first == 0) lots[sym].pop_front();
                }
            }
        }
        return profit;
    }
};
```

### Merge Sort (Oracle)

**Question.** Sort an array using merge sort.

**Example.** [5,2,4,6,1,3] → **[1,2,3,4,5,6]**

```cpp
class Solution {
public:
    void merge(vector<int>& arr, int low, int mid, int high){
        vector<int> temp;
        int i = low, j = mid+1;
        while(i<=mid && j<=high){
            if(arr[i] <= arr[j]) temp.push_back(arr[i++]);
            else temp.push_back(arr[j++]);
        }
        while(i<=mid) temp.push_back(arr[i++]);
        while(j<=high) temp.push_back(arr[j++]);
        for(int k=low;k<=high;k++) arr[k] = temp[k-low];
    }
    void mergeSort(vector<int>& arr, int low, int high){
        if(low >= high) return;
        int mid = low + (high-low)/2;
        mergeSort(arr, low, mid);
        mergeSort(arr, mid+1, high);
        merge(arr, low, mid, high);
    }
};
```

### KMP Pattern Matching (Offline and Online) (Google, Oracle)

**Question.** Find all occurrences of pattern p in text t in O(n + m). Online follow-up: characters of the text arrive one by one; report a match as soon as it ends.

**Example.** t = "ababcabab", p = "abab" → **[0,5]**

```cpp
class Solution {
public:
    vector<int> buildLPS(string& p){
        int m=p.size();
        vector<int> lps(m,0);
        int len = 0;
        for(int i=1;i<m;i++){
            while(len > 0 && p[i] != p[len]) len = lps[len-1];
            if(p[i] == p[len]) len++;
            lps[i] = len;
        }
        return lps;
    }
    vector<int> kmp(string t, string p) {
        vector<int> lps = buildLPS(p);
        vector<int> ans;
        int j = 0;
        for(int i=0;i<t.size();i++){
            while(j > 0 && t[i] != p[j]) j = lps[j-1];
            if(t[i] == p[j]) j++;
            if(j == p.size()){
                ans.push_back(i-p.size()+1);
                j = lps[j-1];
            }
        }
        return ans;
    }
};
// Online: keep j and lps as state; for every new character run the loop body once.
```

### Word Frequency in a Large File (Oracle)

**Question.** Count how many times a given word (or every word) appears in a very large text file.

**Example.** file "the cat and the dog", word "the" → **2**

```cpp
class Solution {
public:
    unordered_map<string,long long> wordFreq(string path) {
        unordered_map<string,long long> freq;
        ifstream file(path);
        string word;
        while(file >> word){
            string clean = "";
            for(char c : word){
                if(isalnum(c)) clean += tolower(c);
            }
            if(clean != "") freq[clean]++;
        }
        return freq;
    }
};
// Streams the file word by word, so memory depends on distinct words, not file size.
// One pattern only: KMP over the stream. Too many distinct words: hash words into
// k temporary files and count each file separately (map-reduce style).
```

### External Sort of a Huge Array With Small RAM (FinBox)

**Question.** Sort an array stored on disk that is far bigger than RAM.

**Example.** 100 GB file, 1 GB RAM → **100 sorted runs, then a 100-way merge**

```cpp
class Solution {
public:
    void externalSort(string input, string output, int chunkSize) {
        ifstream in(input);
        vector<string> runs;
        vector<int> buf;
        int x;
        while(true){
            buf.clear();
            while(buf.size() < chunkSize && in >> x) buf.push_back(x);
            if(buf.empty()) break;
            sort(buf.begin(),buf.end());
            string name = "run" + to_string(runs.size()) + ".txt";
            ofstream out(name);
            for(int v : buf) out << v << "\n";
            runs.push_back(name);
        }
        vector<ifstream> files;
        for(string& r : runs) files.emplace_back(r);
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
        for(int i=0;i<files.size();i++){
            if(files[i] >> x) pq.push({x, i});
        }
        ofstream out(output);
        while(!pq.empty()){
            auto it = pq.top();
            pq.pop();
            out << it.first << "\n";
            if(files[it.second] >> x) pq.push({x, it.second});
        }
    }
};
```

### Longest Consecutive Sequence (Apple)

**Question.** Return the length of the longest run of consecutive integers in an unsorted array, in O(n).

**Example.** [100,4,200,1,3,2] → **4** (1,2,3,4)

```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> st(nums.begin(),nums.end());
        int ans = 0;
        for(int x : st){
            if(st.find(x-1) == st.end()){
                int curr = x, len = 1;
                while(st.find(curr+1) != st.end()){
                    curr++;
                    len++;
                }
                ans = max(ans, len);
            }
        }
        return ans;
    }
};
```

### Product of Array Except Self (Apple)

**Question.** Return an array where ans[i] is the product of all elements except nums[i], without division, in O(n).

**Example.** [1,2,3,4] → **[24,12,8,6]**

```cpp
class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n=nums.size();
        vector<int> ans(n,1);
        int prefix = 1;
        for(int i=0;i<n;i++){
            ans[i] = prefix;
            prefix *= nums[i];
        }
        int suffix = 1;
        for(int i=n-1;i>=0;i--){
            ans[i] *= suffix;
            suffix *= nums[i];
        }
        return ans;
    }
};
```

### Bit Manipulation Set (Qualcomm, Nvidia, Oracle)

**Question.** Implement: set/clear/toggle bit p; clear the pth bit using only a macro; swap bits at positions p and q; set all bits in range [i, j]; next higher number with the same number of set bits; reverse the significant bits; greater of two numbers without relational operators; swap without a temp; even/odd without division, modulo, addition or subtraction.

**Example.** n = 13 (1101): toggle bit 1 → **15**; reverse bits → **11** (1011); next same popcount → **14** (1110); setRange(0b100000, 1, 3) → **46**

```cpp
#define CLEAR_BIT(n, p) ((n) &= ~(1 << (p)))

class Solution {
public:
    int setBit(int n, int p){ return n | (1 << p); }
    int clearBit(int n, int p){ return n & ~(1 << p); }
    int toggleBit(int n, int p){ return n ^ (1 << p); }
    int swapBits(int n, int p, int q){
        if(((n >> p) & 1) != ((n >> q) & 1)){
            n ^= (1 << p) | (1 << q);
        }
        return n;
    }
    int setRange(int n, int i, int j){
        int mask = ((1 << (j-i+1)) - 1) << i;
        return n | mask;
    }
    unsigned nextSamePopcount(unsigned x){
        unsigned smallest = x & -x;
        unsigned ripple = x + smallest;
        unsigned ones = x ^ ripple;
        ones = (ones >> 2) / smallest;
        return ripple | ones;
    }
    int reverseBits(int n){
        int ans = 0;
        while(n > 0){
            ans = (ans << 1) | (n & 1);
            n = n >> 1;
        }
        return ans;
    }
    int maxWithoutCompare(int a, int b){
        long long diff = 1LL*a - b;
        int k = (diff >> 63) & 1;
        return a - k*diff;
    }
    void swapNoTemp(int& a, int& b){
        if(&a == &b) return;
        a = a ^ b;
        b = a ^ b;
        a = a ^ b;
    }
    bool isEven(int n){
        return (n & 1) == 0;
    }
};
```
## Part 7 – Likely Questions (Not Asked Yet)

### Median of a Data Stream (Two Heaps)

**Question.** Support addNum(x) and findMedian() over a stream of integers.

**Example.** add 1, add 2 → median **1.5**; add 3 → median **2**

```cpp
class MedianFinder {
public:
    priority_queue<int> left;
    priority_queue<int, vector<int>, greater<int>> right;
    void addNum(int num) {
        left.push(num);
        right.push(left.top());
        left.pop();
        if(right.size() > left.size()){
            left.push(right.top());
            right.pop();
        }
    }
    double findMedian() {
        if(left.size() > right.size()) return left.top();
        return (left.top() + right.top()) / 2.0;
    }
};
```

### Median of Two Sorted Arrays in O(log n)

**Question.** Return the median of two sorted arrays in O(log(min(m, n))).

**Example.** nums1 = [1,3], nums2 = [2] → **2.0**

```cpp
class Solution {
public:
    double findMedianSortedArrays(vector<int>& a, vector<int>& b) {
        if(a.size() > b.size()) return findMedianSortedArrays(b, a);
        int n1=a.size(), n2=b.size();
        int low = 0, high = n1;
        int half = (n1+n2+1)/2;
        while(low<=high){
            int cut1 = low + (high-low)/2;
            int cut2 = half - cut1;
            int l1 = cut1==0 ? INT_MIN : a[cut1-1];
            int l2 = cut2==0 ? INT_MIN : b[cut2-1];
            int r1 = cut1==n1 ? INT_MAX : a[cut1];
            int r2 = cut2==n2 ? INT_MAX : b[cut2];
            if(l1 <= r2 && l2 <= r1){
                if((n1+n2) % 2) return max(l1, l2);
                return (max(l1, l2) + min(r1, r2)) / 2.0;
            }else if(l1 > r2){
                high = cut1 - 1;
            }else{
                low = cut1 + 1;
            }
        }
        return 0.0;
    }
};
```

### Trapping Rain Water

**Question.** Given bar heights, compute how much water is trapped after raining.

**Example.** [0,1,0,2,1,0,1,3,2,1,2,1] → **6**

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int l = 0, r = height.size()-1;
        int leftMax = 0, rightMax = 0, ans = 0;
        while(l<r){
            if(height[l] < height[r]){
                leftMax = max(leftMax, height[l]);
                ans += leftMax - height[l];
                l++;
            }else{
                rightMax = max(rightMax, height[r]);
                ans += rightMax - height[r];
                r--;
            }
        }
        return ans;
    }
};
```

### Maximum Subarray (Kadane) and Maximum Product Subarray

**Question.** (a) Maximum sum of a contiguous subarray. (b) Maximum product of a contiguous subarray.

**Example.** (a) [−2,1,−3,4,−1,2,1,−5,4] → **6**; (b) [2,3,−2,4] → **6**

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int sum = 0, ans = INT_MIN;
        for(int x : nums){
            sum += x;
            ans = max(ans, sum);
            if(sum < 0) sum = 0;
        }
        return ans;
    }
    int maxProduct(vector<int>& nums) {
        int maxi = nums[0], mini = nums[0], ans = nums[0];
        for(int i=1;i<nums.size();i++){
            if(nums[i] < 0) swap(maxi, mini);
            maxi = max(nums[i], maxi*nums[i]);
            mini = min(nums[i], mini*nums[i]);
            ans = max(ans, maxi);
        }
        return ans;
    }
};
```

### 3Sum and 4Sum

**Question.** Return all unique triplets summing to 0 (3Sum) and all unique quadruplets summing to target (4Sum).

**Example.** 3Sum [−1,0,1,2,−1,−4] → **[[−1,−1,2],[−1,0,1]]**

```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        sort(nums.begin(),nums.end());
        int n=nums.size();
        vector<vector<int>> ans;
        for(int i=0;i<n;i++){
            if(i>0 && nums[i]==nums[i-1]) continue;
            int j = i+1, k = n-1;
            while(j<k){
                int sum = nums[i]+nums[j]+nums[k];
                if(sum < 0) j++;
                else if(sum > 0) k--;
                else{
                    ans.push_back({nums[i],nums[j],nums[k]});
                    j++;
                    k--;
                    while(j<k && nums[j]==nums[j-1]) j++;
                    while(j<k && nums[k]==nums[k+1]) k--;
                }
            }
        }
        return ans;
    }
    vector<vector<int>> fourSum(vector<int>& nums, int target) {
        sort(nums.begin(),nums.end());
        int n=nums.size();
        vector<vector<int>> ans;
        for(int i=0;i<n;i++){
            if(i>0 && nums[i]==nums[i-1]) continue;
            for(int j=i+1;j<n;j++){
                if(j>i+1 && nums[j]==nums[j-1]) continue;
                int k = j+1, l = n-1;
                while(k<l){
                    long long sum = 1LL*nums[i]+nums[j]+nums[k]+nums[l];
                    if(sum < target) k++;
                    else if(sum > target) l--;
                    else{
                        ans.push_back({nums[i],nums[j],nums[k],nums[l]});
                        k++;
                        l--;
                        while(k<l && nums[k]==nums[k-1]) k++;
                        while(k<l && nums[l]==nums[l+1]) l--;
                    }
                }
            }
        }
        return ans;
    }
};
```

### Subarray Sum Equals K

**Question.** Count subarrays whose sum equals k (numbers can be negative).

**Example.** [1,1,1], k = 2 → **2**

```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        unordered_map<int,int> mp;
        mp[0] = 1;
        int sum = 0, cnt = 0;
        for(int x : nums){
            sum += x;
            if(mp.find(sum-k) != mp.end()) cnt += mp[sum-k];
            mp[sum]++;
        }
        return cnt;
    }
};
```

### Longest Increasing Subsequence in O(n log n)

**Question.** Return the length of the longest strictly increasing subsequence.

**Example.** [10,9,2,5,3,7,101,18] → **4** (2,3,7,101)

```cpp
class Solution {
public:
    int lengthOfLIS(vector<int>& nums) {
        vector<int> temp;
        for(int x : nums){
            auto it = lower_bound(temp.begin(),temp.end(),x);
            if(it == temp.end()) temp.push_back(x);
            else *it = x;
        }
        return temp.size();
    }
};
```

### Edit Distance

**Question.** Return the minimum number of insert, delete and replace operations to convert word1 into word2.

**Example.** "horse" → "ros" → **3**

```cpp
class Solution {
public:
    int minDistance(string word1, string word2) {
        int n=word1.size(), m=word2.size();
        vector<vector<int>> dp(n+1, vector<int>(m+1,0));
        for(int i=0;i<=n;i++) dp[i][0] = i;
        for(int j=0;j<=m;j++) dp[0][j] = j;
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                if(word1[i-1]==word2[j-1]) dp[i][j] = dp[i-1][j-1];
                else dp[i][j] = 1 + min({dp[i-1][j], dp[i][j-1], dp[i-1][j-1]});
            }
        }
        return dp[n][m];
    }
};
```

### 0/1 Knapsack and Unbounded Knapsack

**Question.** Maximize value within capacity W: (a) each item at most once; (b) items can be taken any number of times.

**Example.** wt = [1,3,4,5], val = [1,4,5,7], W = 7 → (a) **9** (3 + 4), (b) **9**

```cpp
class Solution {
public:
    int knapsack01(vector<int>& wt, vector<int>& val, int W) {
        vector<int> dp(W+1,0);
        for(int i=0;i<wt.size();i++){
            for(int w=W;w>=wt[i];w--){
                dp[w] = max(dp[w], val[i] + dp[w-wt[i]]);
            }
        }
        return dp[W];
    }
    int unboundedKnapsack(vector<int>& wt, vector<int>& val, int W) {
        vector<int> dp(W+1,0);
        for(int i=0;i<wt.size();i++){
            for(int w=wt[i];w<=W;w++){
                dp[w] = max(dp[w], val[i] + dp[w-wt[i]]);
            }
        }
        return dp[W];
    }
};
```

### Longest Common Subsequence and Print It

**Question.** Return the length of the LCS of two strings and one LCS string.

**Example.** "abcde", "ace" → **3, "ace"**

```cpp
class Solution {
public:
    string lcs(string a, string b) {
        int n=a.size(), m=b.size();
        vector<vector<int>> dp(n+1, vector<int>(m+1,0));
        for(int i=1;i<=n;i++){
            for(int j=1;j<=m;j++){
                if(a[i-1]==b[j-1]) dp[i][j] = 1 + dp[i-1][j-1];
                else dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
            }
        }
        string ans = "";
        int i = n, j = m;
        while(i>0 && j>0){
            if(a[i-1]==b[j-1]){
                ans += a[i-1];
                i--;
                j--;
            }else if(dp[i-1][j] > dp[i][j-1]){
                i--;
            }else{
                j--;
            }
        }
        reverse(ans.begin(),ans.end());
        return ans;
    }
};
```

### Partition Equal Subset Sum

**Question.** Can the array be split into two subsets with equal sums?

**Example.** [1,5,11,5] → **true** ([1,5,5] and [11])

```cpp
class Solution {
public:
    bool canPartition(vector<int>& nums) {
        int total = accumulate(nums.begin(),nums.end(),0);
        if(total % 2) return false;
        int target = total/2;
        vector<bool> dp(target+1,false);
        dp[0] = true;
        for(int x : nums){
            for(int s=target;s>=x;s--){
                dp[s] = dp[s] || dp[s-x];
            }
        }
        return dp[target];
    }
};
```

### Course Schedule (Topological Sort, Cycle Detection)

**Question.** numCourses and prerequisites [a, b] (b before a). Can all courses be finished? Return a valid order (empty if there is a cycle).

**Example.** n = 4, pre = [[1,0],[2,0],[3,1],[3,2]] → **[0,1,2,3]**

```cpp
class Solution {
public:
    vector<int> findOrder(int numCourses, vector<vector<int>>& prerequisites) {
        vector<vector<int>> adj(numCourses);
        vector<int> indeg(numCourses,0);
        for(auto& p : prerequisites){
            adj[p[1]].push_back(p[0]);
            indeg[p[0]]++;
        }
        queue<int> q;
        for(int i=0;i<numCourses;i++){
            if(indeg[i]==0) q.push(i);
        }
        vector<int> order;
        while(!q.empty()){
            int u = q.front();
            q.pop();
            order.push_back(u);
            for(int v : adj[u]){
                indeg[v]--;
                if(indeg[v]==0) q.push(v);
            }
        }
        if(order.size() != numCourses) return {};
        return order;
    }
};
```

### Clone Graph

**Question.** Return a deep copy of a connected undirected graph given one node.

**Example.** adjacency [[2,4],[1,3],[2,4],[1,3]] → **an identical new graph**

```cpp
class Solution {
public:
    unordered_map<Node*,Node*> mp;
    Node* cloneGraph(Node* node) {
        if(node == NULL) return NULL;
        if(mp.find(node) != mp.end()) return mp[node];
        Node* copy = new Node(node->val);
        mp[node] = copy;
        for(Node* nb : node->neighbors){
            copy->neighbors.push_back(cloneGraph(nb));
        }
        return copy;
    }
};
```

### Dijkstra on a Grid: Path With Minimum Effort

**Question.** Effort of a path = the maximum absolute height difference between consecutive cells. Return the minimum effort from top-left to bottom-right.

**Example.** [[1,2,2],[3,8,2],[5,3,5]] → **2**

```cpp
class Solution {
public:
    int minimumEffortPath(vector<vector<int>>& heights) {
        int n=heights.size(), m=heights[0].size();
        vector<vector<int>> dist(n, vector<int>(m,INT_MAX));
        priority_queue<pair<int,pair<int,int>>, vector<pair<int,pair<int,int>>>, greater<pair<int,pair<int,int>>>> pq;
        dist[0][0] = 0;
        pq.push({0,{0,0}});
        int dr[] = {1,-1,0,0};
        int dc[] = {0,0,1,-1};
        while(!pq.empty()){
            auto it = pq.top();
            pq.pop();
            int d = it.first, r = it.second.first, c = it.second.second;
            if(r==n-1 && c==m-1) return d;
            if(d > dist[r][c]) continue;
            for(int k=0;k<4;k++){
                int nr = r+dr[k], nc = c+dc[k];
                if(nr>=0 && nc>=0 && nr<n && nc<m){
                    int nd = max(d, abs(heights[nr][nc]-heights[r][c]));
                    if(nd < dist[nr][nc]){
                        dist[nr][nc] = nd;
                        pq.push({nd,{nr,nc}});
                    }
                }
            }
        }
        return 0;
    }
};
```

### Minimum Spanning Tree: Kruskal (With DSU) and Prim

**Question.** Return the total weight of a minimum spanning tree. Kruskal sorts edges and joins components with a DSU (good for sparse graphs / edge lists); Prim grows the tree with a min-heap (good for dense graphs / adjacency lists).

**Example.** V = 4, edges (0-1,10), (0-2,6), (0-3,5), (1-3,15), (2-3,4) → **19**

```cpp
class DSU {
public:
    vector<int> parent, sz;
    DSU(int n){
        parent.resize(n);
        sz.assign(n,1);
        for(int i=0;i<n;i++) parent[i] = i;
    }
    int find(int x){
        if(parent[x] == x) return x;
        return parent[x] = find(parent[x]);
    }
    bool unite(int a, int b){
        a = find(a);
        b = find(b);
        if(a == b) return false;
        if(sz[a] < sz[b]) swap(a, b);
        parent[b] = a;
        sz[a] += sz[b];
        return true;
    }
};
class Solution {
public:
    int kruskal(int V, vector<vector<int>>& edges) {
        sort(edges.begin(),edges.end(),[](vector<int>& a, vector<int>& b){
            return a[2] < b[2];
        });
        DSU dsu(V);
        int ans = 0;
        for(auto& e : edges){
            if(dsu.unite(e[0], e[1])) ans += e[2];
        }
        return ans;
    }
    int prim(int V, vector<vector<pair<int,int>>>& adj) {
        vector<bool> vis(V,false);
        priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
        pq.push({0,0});
        int ans = 0;
        while(!pq.empty()){
            auto it = pq.top();
            pq.pop();
            int w = it.first, u = it.second;
            if(vis[u]) continue;
            vis[u] = true;
            ans += w;
            for(auto nb : adj[u]){
                if(!vis[nb.first]) pq.push({nb.second, nb.first});
            }
        }
        return ans;
    }
};
```

### Serialize and Deserialize a Binary Tree

**Question.** Convert a binary tree to a string and back.

**Example.** 1(2, 3(4,5)) → **"1,2,#,#,3,4,#,#,5,#,#"** → the same tree

```cpp
class Codec {
public:
    string serialize(TreeNode* root) {
        if(root == NULL) return "#";
        return to_string(root->val) + "," + serialize(root->left) + "," + serialize(root->right);
    }
    TreeNode* build(stringstream& ss){
        string val;
        getline(ss, val, ',');
        if(val == "#") return NULL;
        TreeNode* node = new TreeNode(stoi(val));
        node->left = build(ss);
        node->right = build(ss);
        return node;
    }
    TreeNode* deserialize(string data) {
        stringstream ss(data);
        return build(ss);
    }
};
```

### Diameter of a Binary Tree and Maximum Path Sum

**Question.** (a) Length (in edges) of the longest path between any two nodes. (b) Maximum sum of any path (values can be negative).

**Example.** (a) 1(2(4,5),3) → **3**; (b) −10(9, 20(15,7)) → **42**

```cpp
class Solution {
public:
    int diameter = 0, maxSum = INT_MIN;
    int height(TreeNode* root){
        if(root == NULL) return 0;
        int l = height(root->left);
        int r = height(root->right);
        diameter = max(diameter, l+r);
        return 1 + max(l, r);
    }
    int gain(TreeNode* root){
        if(root == NULL) return 0;
        int l = max(0, gain(root->left));
        int r = max(0, gain(root->right));
        maxSum = max(maxSum, root->val + l + r);
        return root->val + max(l, r);
    }
    int diameterOfBinaryTree(TreeNode* root) {
        height(root);
        return diameter;
    }
    int maxPathSum(TreeNode* root) {
        gain(root);
        return maxSum;
    }
};
```

### Validate / Iterate a BST Without Recursion

**Question.** Check whether a tree is a valid BST using an iterative inorder traversal (values must be strictly increasing).

**Example.** 2(1,3) → **true**; 5(1,4(3,6)) → **false**

```cpp
class Solution {
public:
    bool isValidBST(TreeNode* root) {
        stack<TreeNode*> st;
        TreeNode* curr = root;
        TreeNode* prev = NULL;
        while(curr != NULL || !st.empty()){
            while(curr != NULL){
                st.push(curr);
                curr = curr->left;
            }
            curr = st.top();
            st.pop();
            if(prev != NULL && prev->val >= curr->val) return false;
            prev = curr;
            curr = curr->right;
        }
        return true;
    }
};
```

### Top K Frequent Elements (Heap vs Bucket)

**Question.** Return the k most frequent elements.

**Example.** [1,1,1,2,2,3], k = 2 → **[1,2]**

```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int,int> freq;
        for(int x : nums) freq[x]++;
        int n=nums.size();
        vector<vector<int>> bucket(n+1);
        for(auto it : freq) bucket[it.second].push_back(it.first);
        vector<int> ans;
        for(int f=n;f>=1 && ans.size()<k;f--){
            for(int x : bucket[f]){
                ans.push_back(x);
                if(ans.size()==k) break;
            }
        }
        return ans;
    }
};
// Heap version: min-heap of (freq, value) of size k -> O(n log k). Bucket version is O(n).
```

### Sliding Window Maximum (Monotonic Deque)

**Question.** Return the maximum of every window of size k.

**Example.** [1,3,−1,−3,5,3,6,7], k = 3 → **[3,3,5,5,6,7]**

```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        deque<int> dq;
        vector<int> ans;
        for(int i=0;i<nums.size();i++){
            if(!dq.empty() && dq.front() <= i-k) dq.pop_front();
            while(!dq.empty() && nums[dq.back()] <= nums[i]) dq.pop_back();
            dq.push_back(i);
            if(i >= k-1) ans.push_back(nums[dq.front()]);
        }
        return ans;
    }
};
```

### Minimum Window Substring

**Question.** Return the smallest substring of s containing every character of t (with multiplicity).

**Example.** s = "ADOBECODEBANC", t = "ABC" → **"BANC"**

```cpp
class Solution {
public:
    string minWindow(string s, string t) {
        vector<int> need(128,0);
        for(char c : t) need[c]++;
        int required = t.size();
        int left = 0, start = 0, minLen = INT_MAX;
        for(int right=0;right<s.size();right++){
            if(need[s[right]] > 0) required--;
            need[s[right]]--;
            while(required == 0){
                if(right-left+1 < minLen){
                    minLen = right-left+1;
                    start = left;
                }
                need[s[left]]++;
                if(need[s[left]] > 0) required++;
                left++;
            }
        }
        if(minLen == INT_MAX) return "";
        return s.substr(start, minLen);
    }
};
```

### Insert Interval

**Question.** Insert a new interval into a sorted list of non-overlapping intervals and merge if necessary. (Merge Intervals is in Part 5.)

**Example.** [[1,3],[6,9]], new = [2,5] → **[[1,5],[6,9]]**

```cpp
class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        vector<vector<int>> ans;
        int i = 0, n=intervals.size();
        while(i<n && intervals[i][1] < newInterval[0]) ans.push_back(intervals[i++]);
        while(i<n && intervals[i][0] <= newInterval[1]){
            newInterval[0] = min(newInterval[0], intervals[i][0]);
            newInterval[1] = max(newInterval[1], intervals[i][1]);
            i++;
        }
        ans.push_back(newInterval);
        while(i<n) ans.push_back(intervals[i++]);
        return ans;
    }
};
```

### Trie: Insert, Search, Prefix and Autocomplete

**Question.** Implement a trie with insert, search, startsWith, and autocomplete(prefix) that returns all words with that prefix. (Word Search II = DFS on the grid while walking the trie.)

**Example.** insert "apple", "app", "apt" → search("app") **true**, autocomplete("ap") → **["app","apple","apt"]**

```cpp
class Trie {
public:
    struct Node {
        Node* child[26] = {NULL};
        bool end = false;
    };
    Node* root = new Node();
    void insert(string word) {
        Node* curr = root;
        for(char c : word){
            if(curr->child[c-'a'] == NULL) curr->child[c-'a'] = new Node();
            curr = curr->child[c-'a'];
        }
        curr->end = true;
    }
    Node* walk(string s){
        Node* curr = root;
        for(char c : s){
            if(curr->child[c-'a'] == NULL) return NULL;
            curr = curr->child[c-'a'];
        }
        return curr;
    }
    bool search(string word) {
        Node* node = walk(word);
        return node != NULL && node->end;
    }
    bool startsWith(string prefix) {
        return walk(prefix) != NULL;
    }
    void collect(Node* node, string& curr, vector<string>& ans){
        if(node->end) ans.push_back(curr);
        for(int i=0;i<26;i++){
            if(node->child[i]){
                curr.push_back('a'+i);
                collect(node->child[i], curr, ans);
                curr.pop_back();
            }
        }
    }
    vector<string> autocomplete(string prefix) {
        vector<string> ans;
        Node* node = walk(prefix);
        if(node == NULL) return ans;
        collect(node, prefix, ans);
        return ans;
    }
};
```

### Detect and Remove a Cycle in a Linked List

**Question.** If the list has a cycle, remove it (make the last node of the cycle point to NULL).

**Example.** 1→2→3→4→5→(back to 3) → **1→2→3→4→5**

```cpp
class Solution {
public:
    void removeLoop(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;
        while(fast != NULL && fast->next != NULL){
            slow = slow->next;
            fast = fast->next->next;
            if(slow == fast) break;
        }
        if(fast == NULL || fast->next == NULL) return;
        slow = head;
        if(slow == fast){
            while(fast->next != slow) fast = fast->next;
        }else{
            while(slow->next != fast->next){
                slow = slow->next;
                fast = fast->next;
            }
        }
        fast->next = NULL;
    }
};
```

### Reverse Nodes in k-Group

**Question.** Reverse the list k nodes at a time; leftover nodes (fewer than k) stay as they are.

**Example.** 1→2→3→4→5, k = 2 → **2→1→4→3→5**

```cpp
class Solution {
public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        ListNode* temp = head;
        for(int i=0;i<k;i++){
            if(temp == NULL) return head;
            temp = temp->next;
        }
        ListNode* prev = NULL;
        ListNode* curr = head;
        for(int i=0;i<k;i++){
            ListNode* next = curr->next;
            curr->next = prev;
            prev = curr;
            curr = next;
        }
        head->next = reverseKGroup(curr, k);
        return prev;
    }
};
```

### Flatten a Multilevel Doubly Linked List

**Question.** Nodes have next, prev and child pointers. Flatten so that child lists appear right after their parent node.

**Example.** 1⇄2⇄3 with 2 having child 7⇄8 → **1⇄2⇄7⇄8⇄3**

```cpp
class Solution {
public:
    Node* flatten(Node* head) {
        Node* curr = head;
        while(curr != NULL){
            if(curr->child != NULL){
                Node* next = curr->next;
                Node* child = curr->child;
                curr->next = child;
                child->prev = curr;
                curr->child = NULL;
                Node* tail = child;
                while(tail->next != NULL) tail = tail->next;
                tail->next = next;
                if(next != NULL) next->prev = tail;
            }
            curr = curr->next;
        }
        return head;
    }
};
```

### First Missing Positive in O(1) Space

**Question.** Return the smallest missing positive integer in O(n) time and O(1) extra space.

**Example.** [3,4,−1,1] → **2**

```cpp
class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int n=nums.size();
        for(int i=0;i<n;i++){
            while(nums[i] > 0 && nums[i] <= n && nums[nums[i]-1] != nums[i]){
                swap(nums[i], nums[nums[i]-1]);
            }
        }
        for(int i=0;i<n;i++){
            if(nums[i] != i+1) return i+1;
        }
        return n+1;
    }
};
```

### Boyer–Moore Majority Element

**Question.** Return the element that appears more than n/2 times (guaranteed to exist), using O(1) space.

**Example.** [2,2,1,1,1,2,2] → **2**

```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        int candidate = 0, cnt = 0;
        for(int x : nums){
            if(cnt == 0) candidate = x;
            if(x == candidate) cnt++;
            else cnt--;
        }
        return candidate;
    }
};
```

### Bit Tricks: Count Set Bits, Power of Two, Single Number, Two Non-Repeating Numbers

**Question.** (a) Count set bits (Brian Kernighan). (b) Is n a power of two? (c) Every number appears twice except one: find it. (d) Every number appears twice except two: find both.

**Example.** (a) 13 → **3**; (b) 16 → **true**; (c) [4,1,2,1,2] → **4**; (d) [1,2,1,3,2,5] → **[3,5]**

```cpp
class Solution {
public:
    int countSetBits(int n){
        int cnt = 0;
        while(n){
            n = n & (n-1);
            cnt++;
        }
        return cnt;
    }
    bool isPowerOfTwo(int n){
        return n > 0 && (n & (n-1)) == 0;
    }
    int singleNumber(vector<int>& nums){
        int ans = 0;
        for(int x : nums) ans ^= x;
        return ans;
    }
    vector<int> twoSingleNumbers(vector<int>& nums){
        long long xr = 0;
        for(int x : nums) xr ^= x;
        long long bit = xr & (-xr);
        int a = 0, b = 0;
        for(int x : nums){
            if(x & bit) a ^= x;
            else b ^= x;
        }
        if(a > b) swap(a, b);
        return {a, b};
    }
};
```
