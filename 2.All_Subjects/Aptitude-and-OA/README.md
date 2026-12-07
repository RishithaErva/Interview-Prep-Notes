[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Aptitude and Online Assessment (OA) Practice.pdf](<Aptitude and Online Assessment (OA) Practice.pdf>)

> 📘 It also has a **📘 Additions** section at the end covering the remaining concepts from the MCQ-practice notes.

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Aptitude and Online Assessment (OA) Practice

*Your seniors: **"Look at previous-year / other-college MCQs for the OA, since a lot is repeated"** (MathWorks); an OA score decided interview slot order at some companies (Meltwater); Flipkart's OA had **4 SQL questions + 1 coding question**; Oracle/Navi/Qualcomm start with an OA. Here are the typical sections with formulas and shortcuts.*

## E.1 OA strategy

- **Know the format:** sections, time per section, **negative marking**, whether you can go back, partial credit for coding (test cases passed). **Triage:** do the easy ones first, skip time sinks, return later. Aim for **accuracy first**, then speed.
- **Coding OA:** read constraints → choose complexity (DSA notes Unit 1.1); use **fast I/O**; handle edge cases (empty, one element, max size, overflow); **test with your own cases**; write the **brute force** first if time is short (partial credit), then optimize; keep code clean; don't spend 30 minutes on one problem; **plagiarism/proctoring** rules (no tab switching, no outside help, no AI tools where banned).
- **SQL OA:** joins, `GROUP BY/HAVING`, subqueries, window functions (`RANK`, `DENSE_RANK`, `LAG`), `NULL` handling, top-N per group: DBMS notes Unit 5.
- **MCQs:** eliminate options; for output questions, trace carefully (pointer precedence, integer promotion); manage time (about 1 minute per MCQ).

## E.2 Quantitative aptitude: formulas and shortcuts

| Topic | Key formulas / ideas |
|---|---|
| Percentages | x% of y = xy/100; percentage change = (new − old)/old × 100; successive changes a% then b%: a + b + ab/100; if A is x% more than B, B is 100x/(100+x)% less than A; fractions: 1/8 = 12.5%, 1/6 = 16.67%, 1/7 ≈ 14.28% |
| Profit & loss | Profit% = (SP − CP)/CP × 100; SP = CP(1 + p/100); markup/discount: SP = MP(1 − d/100); two successive discounts d₁, d₂: d₁ + d₂ − d₁d₂/100; same SP with p% profit and p% loss ⇒ loss = p²/100 % |
| Ratio & proportion | a:b = c:d ⇒ ad = bc; partnership: profit ∝ investment × time; alligation: mix prices C1 and C2 to get mean M: (C2 − M) : (M − C1) |
| Averages | Average = sum/count; adding a value x to n numbers changes the mean by (x − mean)/(n+1); weighted average; average of 1..n = (n+1)/2 |
| Time, speed, distance | d = s × t; km/h → m/s: × 5/18; average speed (equal distances) = 2ab/(a+b); relative speed: opposite directions add, same direction subtract; trains: time to cross a pole = L/s, a platform = (L + P)/s, another train = (L₁ + L₂)/(relative speed); boats: downstream = b + c, upstream = b − c, b = (d + u)/2 |
| Time & work | Work = rate × time; A in a days, B in b days: together ab/(a + b) days; efficiency method (assume total work = LCM of days); pipes and cisterns (inlet +, outlet −) |
| Simple & compound interest | SI = PRT/100; A = P(1 + R/100)ᵀ (annual compounding); half-yearly: R/2, 2T; CI − SI for 2 years = P(R/100)² |
| Number system | Divisibility rules (3, 9: digit sum; 11: alternating sum; 8: last 3 digits); HCF × LCM = product of two numbers; unit digit cycles (2: 2,4,8,6; 3: 3,9,7,1; 7: 7,9,3,1; 4: 4,6; 9: 9,1; 0,1,5,6 fixed); remainders: use modular arithmetic; trailing zeros of n! = ⌊n/5⌋ + ⌊n/25⌋ + …; number of divisors of N = ∏(eᵢ + 1) for N = ∏ pᵢ^eᵢ; sum of first n odd numbers = n² |
| Permutations & combinations | nPr = n!/(n−r)!, nCr = n!/(r!(n−r)!); arrangements of n objects with repeats: n!/(p!q!…); circular arrangements: (n−1)!; at least one problems via complement; selecting with restrictions |
| Probability | P(E) = favorable/total; P(A or B) = P(A) + P(B) − P(A∩B); independent: P(A∩B) = P(A)P(B); conditional P(A |
| Mensuration | Circle: area πr², circumference 2πr; triangle ½bh; cylinder volume πr²h; sphere 4/3πr³; cube surface 6a²; Pythagorean triples (3,4,5), (5,12,13), (8,15,17) |
| Series & AP/GP | AP: nth term a + (n−1)d, sum n/2 (2a + (n−1)d); GP: arⁿ⁻¹, sum a(rⁿ − 1)/(r − 1), infinite sum a/(1 − r) for |
| Clocks & calendars | Hands: see Puzzles P13; odd days: ordinary year has 1, leap year 2; century rules |

**Worked examples (do these by hand):**

1. A price rises 20% then falls 20%: net change = 20 − 20 − 400/100 = **−4%**.
2. A can finish a job in 12 days, B in 18: together 12×18/30 = **7.2 days**.
3. A train 150 m long passes a pole in 15 s: speed = 10 m/s = 36 km/h; to cross a 250 m platform: (150+250)/10 = **40 s**.
4. Average speed going 60 km/h and returning 40 km/h: 2·60·40/100 = **48 km/h**.
5. Compound interest on ₹10,000 at 10% for 2 years: 10000(1.1)² − 10000 = **₹2,100** (SI = ₹2,000; difference = 10000·(0.1)² = ₹100 ✓).
6. Number of ways to arrange the letters of "LEVEL": 5!/(2!·2!) = **30**.
7. Two dice sum to 8: outcomes (2,6),(3,5),(4,4),(5,3),(6,2) = 5/36.
8. Unit digit of 7²⁰²⁴: cycle length 4, 2024 mod 4 = 0 → the 4th term = **1**.
9. Mixing ₹60/kg and ₹90/kg rice to sell at a mean ₹70/kg cost: ratio (90 − 70):(70 − 60) = **2:1**.

## E.3 Logical reasoning

- **Number/letter series:** check differences, second differences, ratios, squares/cubes, primes, alternating patterns, letter positions (A=1…Z=26). Example: 2, 6, 12, 20, 30, ? → differences 4, 6, 8, 10 → **42**.
- **Coding–decoding:** letter shifts (+/− k), reversals, position values; find the rule from the example then apply.
- **Blood relations:** draw a family tree; "A is the brother of B's mother" → A is B's maternal uncle.
- **Direction sense:** draw it with coordinates; final distance by Pythagoras.
- **Seating arrangements (linear/circular):** place the definite information first, use cases for the rest; in circular arrangements "opposite/second to the right" positions use n/2 offsets.
- **Syllogisms:** Venn diagrams: "All A are B; some B are C ⇒ *no definite conclusion* about A and C."
- **Distribution/puzzle sets:** build a table of people × attributes; eliminate step by step.
- **Data interpretation:** read tables/graphs carefully, compute percentages and ratios, approximate when options are far apart.
- **Verbal/reading comprehension:** read the question first, skim for key sentences, watch for extreme words ("always", "never").

## E.4 CS fundamentals MCQs: typical patterns with quick answers

**OS**

1. Number of processes created by `fork(); fork();` ? **4.** Three forks: **8**.
2. FIFO with 3 frames on `1 2 3 4 1 2 5 1 2 3 4 5`: **9 faults**; with 4 frames: **10** (Belady's anomaly).
3. Which scheduling is optimal for average waiting time? **SJF/SRTF.**
4. Four necessary conditions for deadlock: **mutual exclusion, hold and wait, no preemption, circular wait.**
5. Paging with 4 KB pages: a 32-bit address has **20-bit page number + 12-bit offset**; page table entries = 2²⁰.
6. A semaphore initialized to 1 used for mutual exclusion is a **binary semaphore**; `wait` decrements, `signal` increments.

**DBMS** 7. `SELECT COUNT(*)` vs `COUNT(col)`: rows vs non-NULL values. 8. **BCNF** is stricter than **3NF**. 9. ACID: **A**tomicity, **C**onsistency, **I**solation, **D**urability. 10. A B+ tree's leaves are **linked** and hold all data pointers. 11. `WHERE` filters rows before grouping, `HAVING` after.

**Networks** 12. Hosts in `192.168.1.0/26`: **62**. 13. TCP three-way handshake: **SYN, SYN-ACK, ACK**. 14. DNS uses **UDP port 53** (TCP for large responses). 15. HTTPS port **443**; SSH **22**. 16. A router works at the **network layer**; a switch at the **data link layer**. 17. ARP maps **IP → MAC**.

**OOP / C / C++** 18. Output questions on `x & 1 == 0`, `*p++`, `sizeof` of arrays vs pointers, virtual functions and default arguments (C/C++ notes Units 3, 5; OOP notes Unit 7). 19. Constructor order: **base then derived**; destructor: reverse. 20. Static members are shared by all objects. 21. A pure virtual function makes a class **abstract**.

**DSA** 22. Binary search: **O(log n)**; heap build: **O(n)**; quicksort worst case **O(n²)**; merge sort stable; BFS uses a **queue**, DFS a **stack**; inorder of a BST is **sorted**; height of a balanced BST **O(log n)**; **number of edges in a tree** = V − 1; Dijkstra fails with **negative edges**; hash table average **O(1)**. 23. Recurrence `T(n) = 2T(n/2) + n` → **O(n log n)**; `T(n) = T(n/2) + 1` → **O(log n)**. 24. Infix to postfix: `a + b * c` → `abc*+`; evaluating postfix uses a **stack**.

**Architecture** 25. A k-stage pipeline with n instructions takes **k + n − 1** cycles. 26. Cache with 64 B blocks → **6 offset bits**. 27. Amdahl: f = 0.8 sped up 4× → **2.5×**.

## E.5 What to do the last week before an OA

1. Solve 2–3 **timed mixed sets** (aptitude + CS MCQs + 2 coding problems + 1–2 SQL queries). 2. Review **company-specific past papers** and your seniors' lists (MathWorks MCQs repeat). 3. Revise formulas (E.2) and the **recurring CS facts** (E.4). 4. Set up your environment: stable internet, charger, webcam permission, an allowed IDE/language. 5. During the OA: read every question fully, watch the clock, and **save partial solutions**.


# FINAL REVISION CHECKLIST (ALL PARTS)

- **Puzzles:** can I solve and *explain* 25 horses, torch & bridge, 2 eggs (14), 100 doors, 3 ants, ropes, jugs, Monty Hall, balls-in-buckets, the cut-rod payment?
- **COA:** can I do a cache address breakdown, AMAT, pipeline cycles, hazards, branch prediction (sorted array question), explain an interrupt step by step, memory-mapped I/O with `volatile`, and ARM basics?
- **ML/GenAI:** can I explain PCA, bias–variance, L1 vs L2, precision/recall/AUC, backprop, vanishing gradients, the sigmoid derivative, attention + transformer, BERT vs GPT, RAG and hallucination, MLOps drift?
- **Java/Python:** can I explain the JVM memory areas and GC, string pool, `HashMap` internals, `synchronized` vs `volatile`, Python's GIL, mutable defaults, generators and decorators?
- **Aptitude/OA:** formulas memorized, timed practice done.

*End of the Remaining Topics document: Puzzles, Computer Architecture, ML/GenAI, Java & Python, Aptitude/OA.*

---

## 🧩 Visual Guide: OA Formula Sheet

```
 PERCENT / PROFIT        successive changes a% then b%: net = a + b + ab/100
                         profit% = (SP − CP)/CP × 100 ; discount on MARKED price
 RATIO / MIXTURES        alligation: (dearer − mean) : (mean − cheaper) = cheap : dear
 TIME & WORK             A in a days, B in b days -> together ab/(a+b) days
                         pipes: filling +, leaking −
 TIME-SPEED-DISTANCE     relative speed: same direction (a − b), opposite (a + b)
                         average speed for equal distances = 2ab/(a + b)
                         train crossing pole: L/s ; crossing platform: (L + P)/s
 INTEREST                SI = PRT/100 ; CI: A = P(1 + r/100)^t ; CI − SI (2 yrs) = P(r/100)²
 PERMUTATION/COMBINATION nPr = n!/(n−r)! ; nCr = n!/(r!(n−r)!) ; circular arrangements (n−1)!
                         identical items: n!/(p! q! ...) ; stars & bars: C(n+k−1, k−1)
 PROBABILITY             P(A∪B) = P(A) + P(B) − P(A∩B) ; P(A|B) = P(A∩B)/P(B) ; Bayes
 NUMBER SYSTEM           HCF × LCM = a × b ; divisibility 3/9: digit sum ; 11: alternating sum
                         unit digit cycles of 2,3,7,8 repeat every 4
 CLOCKS                  angle = |30H − 5.5M| ; hands overlap every 720/11 min
 CALENDAR                odd days: normal year 1, leap year 2 ; 100 years 5, 400 years 0
```

## ➕ Gaps Filled

- **ML-flavoured OA (Atlassian Data Engineer):** ~4 medium SQL questions + 1 coding question on k-NN; practise writing k-NN/distance computations and SQL joins/aggregations/window functions under time limits (see DBMS notes and ML notes Unit 15).
- **MathWorks OA:** previous years' MCQs repeat (C/C++ output, OOP, pointers, MATLAB-style basics, aptitude): practise past papers.
- **Meltwater:** interview slots were ordered by OA score; a strong OA directly improves your interview odds.

---

## 📘 Complete Aptitude and Reasoning Guide (Pattern by Pattern)

*Added so that every aptitude topic from the MCQ-practice notes is covered here too. For each topic: the one-line idea, the patterns OAs repeat, a worked example, and traps. Practise each pattern with a timer (≈ 60–90 s per question).*

**General MCQ tactics:** read the last line (what is asked) first; estimate before calculating; use the options (plug in, eliminate by units digit/divisibility/range); skip anything taking > 2 minutes and return later; no negative marking → never leave blanks.

### A.1 Percentages

- **One-line idea:** a percentage is a fraction with denominator 100; most problems become multiplications by a **multiplier**.
- **Fractions ↔ percent (memorise):** 1/2 = 50%, 1/3 = 33.33%, 1/4 = 25%, 1/5 = 20%, 1/6 = 16.67%, 1/7 = 14.28%, 1/8 = 12.5%, 1/9 = 11.11%, 1/11 = 9.09%, 1/12 = 8.33%, 1/16 = 6.25%, 1/20 = 5%.
- **The multiplier method:** increase by r% → × (1 + r/100); decrease by r% → × (1 − r/100). 20% up then 10% down: 1.2 × 0.9 = 1.08 → net +8%. **x% of y = y% of x** (8% of 50 = 50% of 8 = 4). **Assume a convenient base (usually 100).**
- **Successive change:** net = a + b + ab/100 (use negative b for decreases). +10% and −10% → −1%.
- **Pattern C – price rises, consumption must fall (expenditure constant):** reduction in consumption = r/(100 + r) × 100%. Price up 25% → cut consumption by 25/125 = 20%. Price falls r% → consumption can rise by r/(100 − r) × 100%.
- **Pattern D – area/volume when lengths change:** each side +10% → area × 1.1² = +21%; volume +33.1%.
- **Pattern E – pass/fail marks:** "A scores 30% and fails by 15; B scores 40% and passes by 35" → 10% of max = 50 → max = 500; pass mark = 150 + 15 = 165.
- **Pattern F – chain percentages:** 40% of 60% of 50% of x = 0.4 × 0.6 × 0.5 = 12% of x.
- **Pattern G – population/depreciation (compounding):** P(1 ± r/100)ⁿ. Machine worth 10,000 depreciating 10% a year → after 2 years 8,100.
- **Pattern H – elections/votes:** "winner got 60% of valid votes and won by 800" → margin = 20% of valid = 800 → valid = 4000. Remember invalid votes are excluded from the base.
- **"A is what % more than B":** (A − B)/B × 100; "B is less than A by": (A − B)/A × 100. If A is 25% more than B, B is 20% less than A.
- **Traps:** the base changes after each step; percentage points ≠ percent (10% → 12% is +2 points, +20%).

### A.2 Ratio, proportion, average and alligation

- **Ratio basics:** a : b = ka : kb. **Proportion:** a : b = c : d ⇔ **a × d = b × c**. Dividing a quantity in ratio a : b → a/(a + b) and b/(a + b) of it.
- **Combining two ratios into a three-term ratio:** A:B = 2:3, B:C = 4:5 → make B equal: 8:12, 12:15 → **A:B:C = 8:12:15**.
- **Ratio after adding/removing a quantity:** set up (a·k + x)/(b·k + y) = new ratio and solve for k.
- **Ratio of ages / fixed-difference problems:** the age difference never changes; use it as the anchor.
- **Average:** sum/count. New member changes the average by d → his value = old average + n·d (n = new count). **Median and mode:** median = middle of sorted data (average of the two middles for even n); mode = most frequent.
- **Alligation (mixtures):** mixing cheap (c) and dear (d) to get mean price m: **ratio of quantities cheaper : dearer = (d − m) : (m − c)** (the **mean in the middle**). Example: rice at 20 and 35 per kg mixed to sell at 26 → (35 − 26) : (26 − 20) = 9 : 6 = 3 : 2. **Concentration version:** same rule with percentages (mixing 20% and 50% solutions to get 30% → (50 − 30) : (30 − 20) = 2 : 1).
- **Replacement (repeated removal):** a container with V litres of pure liquid; x litres removed and replaced with water n times → pure liquid left = V(1 − x/V)ⁿ. Example 1 (removal): 40 L milk, 4 L replaced 3 times → 40 × (0.9)³ = 29.16 L.
- **Profit using mixing:** find the cost price of the mixture with alligation, then compare to the selling price.
- **Traps:** add ratios only when they refer to the same whole; average speed is NOT the simple average of speeds.

### A.3 Time and work

- **One-line idea / the LCM (units) method:** let total work = LCM of the individual times; each person's rate = work/time. Use this almost always.
- **Example:** A does a job in 12 days, B in 18 days. Work = 36 units; A = 3/day, B = 2/day; together 5/day → 36/5 = 7.2 days.
- **Finding the second person's time:** A alone 10 days, A + B together 6 days → work 30; A = 3/day, A + B = 5/day → B = 2/day → B alone 15 days.
- **Efficiency:** "A is **twice as efficient** as B" → A takes half the time; time ∝ 1/efficiency.
- **Pattern A – together, one leaves/joins midway:** compute the work done in the joint phase, then the remainder by whoever continues.
- **Pattern B – alternate-day work:** compute work per 2-day cycle, take full cycles, then finish day by day (check whether the last partial day finishes it).
- **Pattern C – work and wages:** wages are shared in the ratio of work done (= rate × days worked).
- **Pattern D – men, days, hours (chain rule):** **M₁D₁H₁/W₁ = M₂D₂H₂/W₂**. 10 men build a wall in 8 days working 6 h/day → 15 men working 8 h/day need 10·8·6/(15·8) = 4 days.
- **Pipes and cisterns:** inlet = +rate, outlet/leak = −rate. Pipe fills in 6 h, leak empties in 12 h → net 1/6 − 1/12 = 1/12 → 12 h.
- **Traps:** add rates, never times; a leak works the whole time.

### A.4 Time, speed and distance

- **Unit conversion:** km/h → m/s **multiply by 5/18**; m/s → km/h **multiply by 18/5** (72 km/h = 20 m/s).
- **Proportionality (the quickest solver):** for a fixed distance, speed and time are **inversely** proportional. If speed becomes 4/5, time becomes 5/4: "late by 15 min at 4/5 speed" → 1/4 of the usual time = 15 min → **usual time = 60 min**.
- **Average speed for equal distances:** **avg = 2·s1·s2/(s1 + s2)** (40 and 60 km/h → 48 km/h).
- **Relative speed:** same direction a − b, opposite a + b. **Trains:** crossing a pole/person: length/speed; crossing a platform/another train: (L₁ + L₂)/relative speed.
- **Pattern A – late/early arrival at two speeds:** D/s₁ − D/s₂ = total time difference. At 40 km/h late by 12 min, at 60 km/h early by 12 min → D/40 − D/60 = 24/60 → D = 48 km.
- **Pattern B – meeting problems:** start together from A and B, D apart, towards each other: meet after D/(a + b). After meeting, times t₁ and t₂ to reach the ends → a/b = √(t₂/t₁).
- **Pattern D – change of speed midway:** split the journey into segments; total time = Σ dᵢ/sᵢ.
- **Pattern E – races and head starts:** "A beats B by 20 m in a 100 m race" → when A runs 100, B runs 80 → speed ratio 5 : 4. Head start / beat by time: convert using the loser's speed.
- **Boats & streams:** downstream **b + s**, upstream **b − s** → **b = (D + U)/2, s = (D − U)/2** (D, U = downstream/upstream speeds). Example 1: 24 km downstream in 2 h (12 km/h) and upstream in 3 h (8 km/h) → boat 10, stream 2. Example: d = 240 km type questions just apply time = d/speed per direction.
- **Circular tracks:** same direction meet every L/(a − b); opposite every L/(a + b); first meeting at the start point = LCM of individual lap times.
- **Traps:** convert units first; average speed ≠ mean of speeds.

### A.5 Permutations and combinations

- **Factorials:** 0! = 1, 5! = 120, 6! = 720, 7! = 5040. **Fundamental principle:** independent choices **multiply** (AND), mutually exclusive alternatives add (OR).
- **nPr = n!/(n − r)!** (order matters, arrangements); **nCr = n!/(r!(n − r)!)** (order doesn't matter, selections); nCr = nC(n−r).
- **Pattern A – arrangements with all distinct items:** n!. **Identical items:** n!/(p!q!…): **BANANA** = 6!/(3!2!) = 60; **MISSISSIPPI** = 11!/(4!4!2!) = 34650.
- **Pattern C – items that must stay together:** glue them into one block: (n − k + 1)! × k!. "6 people, 2 must sit together" → 5! × 2! = 240.
- **Pattern D – items that must NOT be together:** total − together = 720 − 240 = 480. For "no two vowels together", arrange consonants first and place vowels in the gaps.
- **Circular arrangements:** **(n − 1)!**; if clockwise = anticlockwise (necklace, garland) → (n − 1)!/2.
- **Pattern F – committees (selection):** "3 men and 2 women from 6 men and 5 women" = 6C3 × 5C2 = 200. **At least one of a type:** total − none (**at least one woman** = all committees − all-men committees). **Including a particular person:** fix them and choose the rest: (n−1)C(r−1). **Excluding a specific person:** (n−1)Cr.
- **Pattern G – forming numbers from digits:** handle **restricted positions first** (first digit ≠ 0; last digit even for even numbers). 4-digit numbers from 0–9 with **distinct** digits: 9 × 9 × 8 × 7 = 4536.
- **Pattern H – handshakes, diagonals, lines:** handshakes nC2; diagonals of an n-gon n(n − 3)/2; lines through n points (no 3 collinear) nC2; triangles nC3.
- **Distributing identical items (stars and bars):** r identical items into n boxes = (n + r − 1)C(r) = **(n + r − 1)C(n − 1)**; with each box ≥ 1: (r − 1)C(n − 1).
- **Pattern J – rank of a word in the dictionary:** for each position, count words starting with smaller unused letters × (remaining letters)! (divide by repeats), add 1 at the end. Rank of "CAT": letters A, C, T: words before C… starting with A: 2! = 2; then "CA?" → "CAT" is the first → rank 3.
- **Traps:** decide "order matters?" first; "at least" → use the complement.

### A.6 Probability

- **Definition and range:** P(E) = favourable / total equally likely outcomes, 0 ≤ P ≤ 1; **P(not E) = 1 − P(E)**.
- **Standard sample spaces (memorise):** 2 coins → 4 outcomes; 3 coins → 8; 2 dice → 36 (sum 7 has 6 ways, the most likely); **cards:** 52 = 4 suits × 13, 26 red/26 black, 12 face cards (J, Q, K), 4 aces.
- **Combining events:** **union (OR):** P(A ∪ B) = P(A) + P(B) − P(A ∩ B). **Intersection (AND), independent events:** P(A)·P(B). Conditional: P(A|B) = P(A ∩ B)/P(B).
- **Pattern B – drawing without replacement (two ways to compute):** bag with 5 red and 3 blue, draw 2, both red: combinations 5C2/8C2 = 10/28 = 5/14, or sequential 5/8 × 4/7 = 5/14. **With replacement:** (5/8)² = 25/64.
- **Pattern C – cards:** P(king or heart) = 4/52 + 13/52 − 1/52 = 16/52 = 4/13.
- **Pattern D – independent events:** A hits a target with probability 1/2, B with 1/3: P(target hit) = 1 − (1/2)(2/3) = 2/3.
- **At least one:** 1 − P(none). P(at least one six in 4 rolls) = 1 − (5/6)⁴ ≈ 0.518.
- **Pattern G – Bayes' theorem (defective items):** machines A, B produce 60% and 40% of items with 2% and 3% defective. P(from A | defective) = (0.6 × 0.02)/(0.6 × 0.02 + 0.4 × 0.03) = 0.012/0.024 = 1/2.
- **Odds:** odds in favour = favourable : unfavourable.
- **Traps:** "with" vs "without" replacement; mutually exclusive vs independent; don't double-count overlaps.

### A.7 Profit and loss, interest, ages

- **Profit/loss:** profit% = (SP − CP)/CP × 100 (always on CP); SP = CP × (1 + p/100).
- **2. Mark-up then discount:** marked price MP = CP(1 + m/100); SP = MP(1 − d/100). Mark up 40%, discount 20% → 1.4 × 0.8 = 1.12 → 12% profit.
- **Successive discounts** 20% and 10% = single discount 28%.
- **Same SP, x% profit on one and x% loss on the other** → always a loss of x²/100 %.
- **6. Dishonest shopkeeper (false weight):** sells at cost price but uses 900 g for 1 kg → gain = 100/900 = 11.11%. General: gain% = (true − false)/false × 100.
- **7. Finding the CP from two scenarios:** "selling at 1,100 gives 10% profit; at what price 20% profit?" → CP = 1000 → 1,200.
- **Simple interest:** SI = P·R·T/100. **Compound interest:** A = P(1 + R/100)ᵀ; half-yearly → R/2 and 2T. **CI − SI for 2 years = P(R/100)².** Example: ₹8,000 at 5% for 2 years compound → 8000 × 1.1025 = **₹8,820** (CI = 820, SI = 800, difference 20 = 8000 × 0.0025).
- **Equal instalments:** each instalment x paid at the end of each year at r% compound: principal = x/(1 + r) + x/(1 + r)² + … (present values).
- **Doubling rules:** SI doubles when R·T = 100; CI money doubles in ≈ 72/R years (rule of 72).
- **Ages:** age difference is constant; "n years ago" → subtract n from every person. Example: father is 3× son's age; in 10 years, 2× → 3s + 10 = 2(s + 10) → s = 10, father 30.
- **Traps:** profit% on CP, discount% on MP; don't apply percentages to the wrong base.

### A.8 Syllogisms and Venn diagrams

- **The four statement types:** **All A are B** (A is a subset of B), **No A is B** (disjoint), **Some A are B** (overlap exists), **Some A are not B**.
- **Converting statements:** "All A are B" → "Some B are A" (not "All B are A"); "No A is B" ⇔ **"No B is A"**; "Some A are B" ⇔ "Some B are A"; "Some A are not B" has no valid conversion.
- **Combining two statements (A–B and B–C → A–C):** All + All = All (All A are B, All B are C → All A are C); All + No = No (All A are B, No B is C → **No A is C**); Some + All = Some; Some + No = Some A are not C; All + Some = no definite conclusion; Some + Some = no conclusion; No + No = no conclusion.
- **Possibility statements ("Some A may be B"):** "possibility" follows unless a definite statement rules it out (e.g. "No A is B" kills "Some A being B is a possibility").
- **"Either I or II follows":** when I and II form a complementary pair (Some A are B / No A is B) about the same subjects, and neither follows definitely.
- **Method:** draw the minimal Venn diagram consistent with all statements; a conclusion follows only if it's true in **every** possible diagram (otherwise it **does not follow**).
- **Venn counting:** |A ∪ B| = |A| + |B| − |A ∩ B|; for three sets add |A∩B∩C| after subtracting the pairwise overlaps.

### A.9 Seating arrangements and puzzles

- **Universal method (use for every puzzle):** **read all clues once** → **draw the skeleton** (row/circle/table/grid) → **place definite clues first** → use **chain relative clues** ("P is second to the right of Q, who is next to R") → branch into cases when needed → **use negative clues last** to eliminate → verify every clue.
- **Orientation rules:** **row facing North:** a person's right is East (your right as you look at the diagram from behind them); **row facing South:** a person's right is West (your left on the diagram). **Circle facing the centre:** a person's left is clockwise and right is anticlockwise; **circle facing outward:** reversed (left anticlockwise, right clockwise). **Mixed facing circles:** handle each person's facing individually.
- **Types of puzzles:** Type 1 single row (5–8 people), Type 2 two parallel rows facing each other (each person faces someone in the other row), Type 3 circular, Type 4 square/rectangular table (corners vs middles of sides), Type 5 floors/days/months ordering, Type 6 attribute matching (person – colour – city: use a grid with ✓/✗).
- **Vocabulary that causes mistakes:** "immediate right" = adjacent; "second to the left" = skip one; "between" may or may not be immediate (read carefully); "opposite" in a circle of n = n/2 seats away.
- **Example:** six people A–F in a row facing North; B is at an end; E is second to the right of A; D is between E and C… Build the skeleton, place B, try both ends, test each chain; reject arrangements that break any clue.

### A.10 Data interpretation

- **One-line idea:** **careful reading + fast approximation**; most DI errors come from misreading units or the **axis scale**.
- **Formulas you will use again and again:** **% growth** = (new − old)/old × 100; **percentage difference between two quantities** = difference/base × 100; share = part/total × 100; average = total/count; CAGR = (end/start)^(1/n) − 1; **ratio of totals** = sum of one series / sum of the other.
- **Reading each chart type:** tables (pick the right row/column), bar charts (read heights against the axis), line charts (slopes = growth; **compare growth** by percentage, not absolute change), **pie charts** (sector angle = share × 360°; e.g. 25% ↔ 90°; to get values multiply the share by the total), **caselets (paragraph data)** (convert the paragraph into a table first).
- **Approximation tricks:** round to 2 significant figures, use fraction equivalents (12.5% = 1/8), compare by cross-multiplying instead of dividing, check option gaps before computing exactly.
- **Traps:** percentage points vs percentages; "in thousands/lakhs" units; growth relative to which year.

### A.11 Miscellaneous reasoning

- **Number series:** check in order: **constant difference** (AP), differences that themselves form a pattern (second differences), **constant ratio** (GP), squares/cubes ± k, primes, **Fibonacci type** (each term = sum of the previous two), alternating/interleaved series, n² + 1, n³ − n. Example: 2, 6, 12, 20, 30, ? → differences 4, 6, 8, 10 → 12 → 42.
- **Missing letters (alphabet series):** convert letters to positions (A = 1 … Z = 26; reverse Z = 1); EJOTY: E5, J10, O15, T20, Y25 (step 5). Opposite pairs: A–Z, B–Y, … (sum 27).
- **Coding–decoding:** find the shift (each letter +1: CAT → DBU), reversal, position-sum, or symbol substitution.
- **Blood relations:** draw a family tree (□ male, ○ female, = marriage, vertical line for parent–child). **Vocabulary:** maternal = mother's side; a **cousin** is the child of a parent's sibling; "only son of my grandfather" = my father (or uncle if specified). Example: "Pointing to a man, Riya says: he is the son of my mother's only brother" → he is her cousin.
- **Direction sense:** draw it; track **current facing** after each turn (right turn = clockwise 90°); final distance via Pythagoras. Shadow questions: sun rises in the east, so morning shadows fall to the west and evening shadows to the east.
- **Number properties:** prime factorization (**72 = 2³ · 3²**), number of factors = (3 + 1)(2 + 1) = 12; HCF × LCM = product of two numbers; divisibility rules (3/9 digit sum, 4 last two digits, 8 last three, 11 alternating sum); unit digits of powers cycle every 4.
- **Caution:** a pattern must explain **every** term; if two rules fit, prefer the simpler one.

### A.12 Calendar and clocks

**A. Clocks**

- **A.1 Base facts (derive everything from these):** the minute hand moves 6°/min, the hour hand 0.5°/min; relative speed 5.5°/min. **Position of each hand measured clockwise from 12:** minute hand = 6m, hour hand = **30h + 0.5m**.
- **Angle at h:m:** θ = |30h − 5.5m|; if θ > 180°, use 360° − θ. At 8:40: |240 − 220| = 20°.
- **A.3 Time when the hands make a given angle (time at angle):** between h and h+1, m = (2/11)(30h ± θ) minutes; **discard m ≥ 60** (that solution belongs to the next hour) and require 0 ≤ m < 60.
  - Coincide (θ = 0) between 5 and 6: m = (2/11)(150) = 27 3/11 → 5:27 3/11.
  - **A.3.2 Hands opposite / in a straight line (θ = 180°):** between 4 and 5: m = (2/11)(120 ± 180) → (2/11)(300) = 54 6/11 → 4:54 6/11 (the other root is negative).
  - **A.3.4 Hands at any other angle (e.g., 30°, 60°, 120°):** between 4 and 5 at 90°: m = (2/11)(120 ± 90) → 38 2/11 and 5 5/11 → **4:05 5/11 and 4:38 2/11**. Between 5 and 6 at 60°: m = (2/11)(150 ± 60) → 16 4/11 and 38 2/11 → **5:16 4/11 and 5:38 2/11**.
  - **A.3.5 "After how many minutes from now?" type:** time = (required change in angle)/5.5. At 10:00 the minute hand is at 0° and the hour hand at 300°, so the minute hand must gain 300° to coincide: 300/5.5 = 54 6/11 min → 10:54 6/11.
- **A.4 Counting how often things happen:** in 12 hours the hands coincide **11** times (every 720/11 = 65 5/11 min), are opposite 11 times, at right angles **22** times; in 24 hours: 22, 22, 44. **Why 11, not 12?** The hands meet once less than the number of hours because the hour hand also moves (the 11 o'clock and 12 o'clock coincidences merge).
- **Gaining/losing clocks:** a clock that gains x min per hour shows (60 + x) min for every 60 real minutes; scale accordingly. Interval between coincidences of a faulty clock compared with 65 5/11 min tells whether it gains or loses.
- **A.5 Mirror image & water image:** **mirror image of time T = 11:60 − T** (for times after 11:60 = 12:00, use 23:60 − T); e.g. 3:40 → 8:20. **Water image** (reflection top-to-bottom): **water image = 18:30 − T** (take the result on a 12-hour clock); e.g. 4:20 → 18:30 − 4:20 = 14:10 → 2:10.

**B. Calendar**

- **B.1 Vocabulary:** **odd days** = days beyond complete weeks (**remainder after dividing by 7**); **completed years** count only full years before the date; leap year = divisible by 4, except century years which must be divisible by 400 (2000 leap, 1900 not).
- **B.3 Odd days table (memorise):** ordinary year = 1 odd day, leap year = 2; 100 years = 5, 200 = 3, 300 = 1, 400 = 0. **Months (ordinary year)** odd days: Jan 3, Feb 0 (1 in leap year), Mar 3, Apr 2, May 3, Jun 2, Jul 3, Aug 3, Sep 2, Oct 3, Nov 2, Dec 3. Day codes: 0 Sunday, 1 Monday, … 6 Saturday.
- **B.4 Finding the day of any date – step by step:** odd days from completed centuries + remaining completed years (years + number of leap years) + completed months of the given year + the date → total mod 7 → day.
  - **Worked example 1 – 15 August 1947:** 1600 years → 0; 300 years → 1; 46 years (11 leap + 35 ordinary) → 22 + 35 = 57 → 1; Jan–Jul 1947 (not leap): 3+0+3+2+3+2+3 = 16 → 2; 15 → 1. Total 0 + 1 + 1 + 2 + 1 = 5 → **Friday**.
  - **Worked example 2 – 26 January 1950:** 1600 → 0; 300 → 1; 49 years (12 leap + 37 ordinary) = 24 + 37 = 61 → 5; 26 → 5. Total 11 → 4 → **Thursday**.
- **B.5 Shortcuts you will use more often:** the same date moves forward 1 day next year (2 if 29 Feb falls in between; **if there is no 29 Feb in between, by** one day). E.g. 2017 → 2023: 6 years containing 2020's leap day → +7 → same weekday. **B.5.4 Counting weekdays in a month:** a 31-day month has **5 occurrences** of the first three weekdays of the month. **B.5.5 Calendar repeat (same calendar in a different year):** an ordinary year repeats after the total odd days become a multiple of 7 (often 6 or 11 years; leap years after 28). **B.5.6 Number of Sundays in a year:** ordinary year 52 + 1 extra day (53 Sundays if the year starts on Sunday); leap year has 2 extra days.
- **Traps:** count only *completed* years and months; century leap rule; mirror vs water images.
