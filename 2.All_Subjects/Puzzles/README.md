[⬅ Back to all notes](../../README.md)

> 📄 PDF version: [Puzzles.pdf](<Puzzles.pdf>)

> ➕ This README also contains extra sections not in the PDF: a **🧩 Visual Guide** (architecture diagrams) and **➕ Gaps Filled** (seniors' interview questions that were missing), at the end of the page.

# Puzzles

## A.1 How to approach a puzzle in an interview

1. **Restate the problem and clarify constraints** (what counts as a move? can I reuse? what is being minimized?).
2. **Think aloud**: say the brute-force idea, then look for structure. Interviewers score your reasoning.
3. **Common techniques:** divide into equal groups (**binary/ternary splitting**), **parity**, **symmetry**, **pigeonhole**, **invariants**, **working backwards**, **recursion/induction** (solve n = 1, 2, 3 first), **counting/expected value**, **encoding information** (binary representation), **the "trick" that something happens in parallel**.
4. **Verify** with a small case. **If you know the puzzle**, say so honestly, then still explain the solution clearly.
5. Don't panic if stuck: describe what you've ruled out and ask a clarifying question.

## A.2 Weighing and balance puzzles

**P1. 8 balls, one is heavier, find it with a balance scale in the minimum weighings (GfG "8 balls"). 2 weighings.**

- Split into groups **3 / 3 / 2**. Weigh 3 vs 3. If they balance, the heavy ball is in the remaining 2 → weigh those two (1 more weighing). If one side is heavier, take that group of 3 and weigh 1 vs 1: the heavier one is it, and if they balance the third is it.
- *General idea:* each weighing has 3 outcomes, so **k weighings distinguish up to 3^k balls** (9 balls in 2, 27 in 3). 8 balls need ceil(log₃ 8) = 2.

**P2. 12 coins, one is counterfeit (heavier or lighter, unknown), find it and say which, in 3 weighings.** Split 4/4/4. Weigh A vs B. *Balanced:* the fake is in C; weigh 3 coins of C against 3 known-good coins (from A/B) to learn heavier/lighter and narrow to 3, then one more weighing of 1 vs 1 finds it. *Unbalanced:* the fake is among the 8; note which side was heavy, then recombine coins (move some from the heavy and light sides, add good coins) so the second weighing's outcome splits the 8 candidates into groups of ≤ 3 that the third weighing resolves. (Information bound: 12 coins × 2 possibilities = 24 ≤ 3³ = 27.)

**P3. 25 horses, a track for 5 horses, no stopwatch: minimum races to find the 3 fastest (GfG "find the fastest 3 horses"). 7 races.**

1. Race the 25 horses in 5 groups of 5 (**5 races**); rank each group.
2. Race the **5 group winners** (**1 race**). Call the order A1 > B1 > C1 > D1 > E1 (each letter's group). Horses that cannot be in the top 3 are eliminated: D and E groups entirely, C2, C3, B3, A4, A5, etc.
3. The candidates for 2nd/3rd are: **A2, A3, B1, B2, C1**. Race those 5 (**1 race**); the first two (after A1 who is already fastest) complete the top 3.
- Total 5 + 1 + 1 = **7**.

**P4. Two ropes / 9 balls etc.**: the same ternary-splitting idea.

## A.3 Crossing and movement puzzles

**P5. Torch and bridge: 4 people take 1, 2, 5, 8 minutes; the bridge holds 2 at a time with one torch; minimum time to cross? (asked: answer 15).**

- 1 & 2 cross (**2**), 1 returns (**1**), **5 & 8 cross together (8)**, 2 returns (**2**), 1 & 2 cross (**2**) → **2 + 1 + 8 + 2 + 2 = 15**.
- *Principle:* send the two slowest together (so only one slow time is paid), and use the two fastest as shuttles. Compare with the greedy "fastest escorts everyone": 2 + 1 + 5 + 1 + 8 = 17.
- Classic version (1, 2, 5, 10): **17**.

**P6. River crossing: farmer with a fox, a goose and a bag of grain; the boat carries the farmer + one item.** Take the goose across; return alone; take the fox (or grain); **bring the goose back**; take the grain (or fox); return alone; take the goose. (7 crossings; the key move is bringing the goose back.)

**P7. Water jugs: measure exactly 4 L with a 3 L and a 5 L jug.** Fill the 5 L jug; pour into the 3 L jug (5 L now holds 2); empty the 3 L jug; pour the 2 L into it; fill the 5 L jug again; pour from it to top up the 3 L jug (needs 1 L) → the 5 L jug holds **4 L**. (Solvable iff the target is a multiple of gcd(3, 5) and ≤ the larger jug.)

**P8. Three ants on the corners of a triangle each pick a direction (clockwise or anticlockwise) at random and walk along the edges; probability that no two collide? (Qualcomm)** There are 2³ = 8 equally likely choices; no collision only if **all go clockwise or all anticlockwise** = 2 outcomes → **2/8 = 1/4**. (For n ants on a polygon: 2/2ⁿ = 1/2ⁿ⁻¹.)

**P9. Ants on a stick: n ants on a stick of length L walk at 1 unit/s in random directions; when two meet they reverse; when does the last ant fall off?** Treat collisions as ants *passing through each other* (indistinguishable): the answer is the **maximum over ants of the distance to the end they walk to ≤ L**; worst case time = **L**.

## A.4 Time, rope and bulb puzzles

**P10. Two ropes each burn in 60 minutes but unevenly; measure 45 minutes.** Light **rope 1 at both ends** and **rope 2 at one end** at t = 0. Rope 1 finishes at **30 min**; at that moment light the other end of rope 2 (30 min of burn left, now burning from both ends → **15 min**). Rope 2 ends at **45 min**.

**P11. Three switches outside a room, one bulb inside; you may enter once.** Turn switch 1 on for ~10 minutes, turn it off, turn switch 2 on, and enter: **bulb on → switch 2; bulb off but warm → switch 1; off and cold → switch 3**.

**P12. How many times do the hour and minute hands overlap in 12 hours? In 24? 11** in 12 hours (not 12: the 11:xx overlap coincides with 12:00), **22** in 24 hours. They overlap every 12/11 hours ≈ 65.45 min.

**P13. Angle between the hour and minute hands at H:M (Qualcomm coding/puzzle).** Hour hand moves **0.5° per minute** (30° per hour); minute hand **6° per minute**. **angle = |30·H − 5.5·M|**, then take `min(angle, 360 − angle)`. Example 3:15 → |90 − 82.5| = **7.5°**; 9:00 → 270 → **90°**.

```cpp
double clockAngle(int h, int m) { double a = fabs(30.0 * (h % 12) - 5.5 * m);
return min(a, 360 - a); }
```

## A.5 Doors, lockers and counting puzzles

**P14. 100 doors, 100 passes (pass k toggles every k-th door): which doors are open at the end? (GfG "100 doors")** A door is toggled once for every **divisor** of its number. It ends **open** iff the count of divisors is **odd**, which happens only for **perfect squares** (divisors pair up except the square root). Open doors: 1, 4, 9, ..., 100 → **10 doors**. (The "1000 lockers and 1000 students" version: **31** lockers, since 31² = 961.)

**P15. Knockout tournament with n players: how many matches?** Every match eliminates one player and only one remains: **n − 1**.

**P16. Chocolate bar of m × n squares: minimum breaks to separate all squares?** Each break increases the pieces by one: **mn − 1**.

**P17. n people shake hands with everyone once? n(n − 1)/2**.

**P18. Sum of 1 to 100?** Pair terms: 50 pairs of 101 = **5050** (n(n+1)/2).

**P19. Cutting a gold bar / 5 kg rod to pay a worker 1 kg each day for n days, with the freedom to take back what was given (asked at SAP/Qualcomm): minimum cuts?** Cut into pieces of sizes **1, 2, 4, ...** (powers of two) so that any number of days up to the total can be paid by exchanging pieces. With *k* cuts you get k+1 pieces covering up to **2^(k+1) − 1 = n**, so **cuts = ⌈log₂(n + 1)⌉ − 1**. For the 5 kg rod: pieces **1, 2, 2** (2 cuts) cover days 1–5 (day 3 = give 1 + 2, take nothing; day 4: give 2 + 2, take back... check: day 1: give 1; day 2: give 2, take 1; day 3: give 2+1; day 4: give 2+2, take 1; day 5: give 2+2+1). **Answer: 2 cuts.** For 7 days: 2 cuts (1, 2, 4). If pieces can't be taken back the answer is n − 1.

**P20. Cake into 8 equal pieces with 3 cuts.** Two perpendicular vertical cuts (4 pieces), then **one horizontal cut** through all of them (8).

## A.6 Eggs, buckets and optimization puzzles

**P21. 2 eggs, a 100-floor building: the minimum number of drops in the worst case to find the highest safe floor? (asked at SAP; the report says 19)**

- **Answer: 14.** Choose the first drop at floor **x**; if it breaks, test floors 1..x−1 one at a time with the second egg (x − 1 more drops); if not, jump up by **x − 1** next (so the worst case stays at x total), then x − 2, etc. We need `x + (x−1) + ... + 1 = x(x+1)/2 ≥ 100` → **x = 14** (14·15/2 = 105). Drop at 14, 27, 39, 50, 60, 69, 77, 84, 90, 95, 99, 100...
- **Note:** the figure **19** from the report corresponds to the **naive sqrt strategy** (drop at 10, 20, ..., 100, then up to 9 more: 10 + 9 = 19). It is *not* optimal; **14 is the correct minimum**. DP recurrence: `f(k eggs, n floors)`, with `dp[k][n] = 1 + min over x of max(dp[k-1][x-1], dp[k][n-x])`; with k eggs and m drops you can cover `Σ C(m, i)` floors.

**P22. 50 red and 50 blue balls, two buckets; pick a bucket at random, then a ball at random; how to arrange the balls to maximize the chance of drawing red? (MathWorks)** Put **1 red ball alone in bucket A** and **all remaining 49 red + 50 blue in bucket B**. P(red) = ½·1 + ½·(49/99) = **0.5 + 0.2475 ≈ 0.7475 (about 75%)**, far above the 50% of a naive split. (Reason: bucket A gives a certain red; bucket B still has nearly half red.)

**P23. 1000 bottles, one poisoned, 10 testers (or paper strips); find the poisoned bottle in one round.** Number the bottles in **binary (10 bits)**; tester *i* drinks every bottle whose *i*-th bit is 1; the set of testers who react spells the bottle's binary number (2¹⁰ = 1024 ≥ 1000).

**P24. 100 prisoners and hats (each sees the others' hats, black or white; guess your own; maximize survivors).** The first prisoner announces the **parity** of black hats he sees (say "black" for odd); every other prisoner can compute his own hat from that parity and the earlier answers. **99 certainly survive**, the first has a 50% chance.

**P25. Two guards (one always lies), two doors (one to heaven, one to hell), one question.** Ask either guard: **"What would the other guard say is the door to heaven?"** Then take the **opposite** door.

**P26. Find the height of a room given a rope of infinite length and your own height (Head Digital).** Use the rope with a **shadow/similar triangles** or a **hanging-pendulum/rope-and-measure** method: (a) hang the rope from the ceiling to the floor and measure the length against your height; (b) if the rope can't be hung, **measure shadows**: `room height / room shadow = your height / your shadow`; (c) use a **stack of known-height steps/people**. Show reasoning and state assumptions.

## A.7 Probability and expected-value puzzles

**P27. Monty Hall:** three doors, one prize; you pick door 1; the host (who knows) opens a goat door; switch? **Switch: win probability 2/3** (staying keeps the original 1/3; the host's action concentrates the remaining 2/3 on the other door).

**P28. A family has two children; at least one is a boy. Probability both are boys?** Possible sets: BB, BG, GB → **1/3**. (If "the *older* child is a boy" → 1/2.)

**P29. Expected number of coin tosses to get the first head?** E = 1 + ½·E → **2**. Expected rolls of a die to get a 6: **6**. Two consecutive heads: **6**. **Expected number of tosses for HH = 6; for HT = 4.**

**P30. Birthday paradox: how many people so that two share a birthday with probability ≥ 50%? 23** (P(no match) = ∏ (365 − i)/365 < 0.5).

**P31. Make a fair 7-sided die from a fair 5-sided one (rand7 from rand5).** `do { x = 5* (rand5()-1) + rand5(); } while (x > 21); return x % 7 + 1;` (x uniform on 1..25; reject 22..25; 21 = 3·7).

**P32. Pick a random point uniformly from a stream of unknown length (reservoir sampling).** Keep the i-th item with probability 1/i, replacing the current choice.

## A.8 Logic puzzles (liars, hats, sequences)

**P33. Truth-tellers and liars:** a handy rule: if A says "B is a liar" and B says "A is a truthful", test each assumption and look for the one consistent assignment. Always **assume one statement is true and check for contradiction**.

**P34. Missing number in a sequence / odd-one-out:** try differences, ratios, squares/cubes, alternating series, primes, digit sums.

**P35. Weighing with a balance and weights 1, 3, 9, 27: which items (1–40 kg) can you weigh?** All of them: **balanced ternary** (weights on both pans).

## A.9 Estimation (Fermi) puzzles

Ask assumptions, break into factors, state the arithmetic, sanity-check. *How many petrol stations in a city / piano tuners / tennis balls in a bus?* Example: city of 10 M people, 1 car per 5 people = 2 M cars; each refuels once a week = 2 M/7 ≈ 285 K fills/day; one station serves ~300 fills/day → **≈ 1,000 stations**.

## A.10 Puzzles your seniors were asked (summary)

| Company | Puzzle | Answer |
|---|---|---|
| Microsoft | Find the 3 fastest of 25 horses (5 tracks) | 7 races |
| NVIDIA | Circular pond, radius 10 m, island at the center, three 8 m sticks that can't be tied: build a walkable path (hint: geometric solution) | See the note below |
| Qualcomm | 3 ants and a triangle | 1/4 |
| Qualcomm | 100 doors | 10 open doors (perfect squares) |
| Qualcomm | Torch and bridge (1, 2, 5, 8 min) | 15 min |
| Qualcomm | Stick of length n cut to pay a worker over n days | ⌈log₂(n+1)⌉ − 1 cuts |
| Qualcomm | Angle between the hands | ** |
| SAP | 5 kg rod, 1 kg per day, minimum cuts | 2 cuts (1, 2, 2), with taking back pieces |
| SAP | Two eggs, 100 floors | 14 (the 19 in a report is the naive answer) |
| SAP | Monty Hall; "2 puzzles from GfG's top 20" | Switch: 2/3 |
| MathWorks | 50 red + 50 blue balls, 2 buckets | ≈ 75% (1 red alone in one bucket) |
| Head Digital | Room height with a rope and your own height | similar triangles/hanging the rope |
| Oracle/others | Probability and logic puzzles from GfG | see A.7–A.8 |
| Qualcomm, Google | Chessboard and misc. combinatorics | think aloud |

**Note on the NVIDIA "pond and three 8 m sticks" puzzle:** as reported, the statement is underspecified (can the sticks overlap, float, or rest on each other? how far is the island from the shore: 10 m?). In the interview, **clarify these constraints**, then reason with geometry: the straight distance from the shore to the center is 10 m, but each stick is only 8 m, so **no single stick spans it**; with overlapping sticks supported by one another (e.g., a triangle/cantilever arrangement) you can reach the island *only if* the sticks can rest on each other. Say what you assume, walk through the geometry (Pythagoras/triangle inequality), and show how the three sticks' combined 24 m could be arranged; **explaining your reasoning and constraints is what is scored**. I can't verify a single "official" solution from the report, so prepare the **method**, not a memorized trick.

---

## 🧩 Visual Guide: Puzzles as Pictures

### V.1 25 horses, 7 races: the elimination grid

```
 After race 6 (winners raced): A1 > B1 > C1 > D1 > E1   (rows = groups, sorted within each)
        rank: 1    2    3    4    5
   A:        A1   A2   A3   x    x        A1 is the fastest overall.
   B:        B1   B2   x    x    x        Candidates for 2nd and 3rd: A2, A3, B1, B2, C1
   C:        C1   x    x    x    x        (anything to the right of/below these has ≥ 3 faster horses)
   D:        x    x    x    x    x        Race 7: A2 A3 B1 B2 C1 -> top 2 are overall 2nd and 3rd
   E:        x    x    x    x    x
```

### V.2 Torch and bridge (1, 2, 5, 8): timeline

```
 Near side          crossing               Far side         time
 1 2 5 8   --- 1,2 cross -------------->   1 2              +2
 5 8 1     <-- 1 returns ----------------  2                +1
 1         --- 5,8 cross together ------>  2 5 8            +8
 1 2       <-- 2 returns ----------------  5 8              +2
           --- 1,2 cross -------------->   1 2 5 8          +2      total = 15
```

### V.3 Two eggs, 100 floors: decreasing steps

```
 drop egg 1 at: 14, 27, 39, 50, 60, 69, 77, 84, 90, 95, 99, 100
 steps:         14  13  12  11  10   9   8   7   6   5   4   1
 if it breaks at 39 -> egg 2 tries 28, 29, ..., 38 linearly: 3 + 11 = 14 drops worst case
 x(x+1)/2 ≥ 100 -> x = 14
```

### V.4 1000 bottles, 10 testers: binary labelling

```
 bottle 613 = 1001100101 (binary)  -> testers 0, 2, 5, 6, 9 drink from it
 tester:  9 8 7 6 5 4 3 2 1 0
 reacts:  1 0 0 1 1 0 0 1 0 1   -> read the bits -> bottle 613
```

### V.5 100 doors / 1000 lockers: divisor pairing

```
 door 12: divisors 1·12, 2·6, 3·4  -> 6 toggles (even) -> CLOSED
 door 16: divisors 1·16, 2·8, 4·4  -> 4 is paired with itself -> 5 toggles (odd) -> OPEN
 open = perfect squares: 1, 4, 9, ..., 961 -> 31 lockers out of 1000 (10 doors out of 100)
```

## ➕ Gaps Filled

- **Find the faulty weight plate (Shantanu, SAP):** if the faulty one is known to be heavier: ternary search with a balance (split into 3 groups; ⌈log₃ n⌉ weighings). With a scale that shows the actual weight and n stacks of plates (classic "coins from bags"): take 1 plate from stack 1, 2 from stack 2, …, n from stack n, weigh once; the excess over the expected weight divided by the error per plate gives the faulty stack number. With unknown heavier/lighter: the 12-coin method (P2).
- **5 kg rod and paying 1 kg per day without taking back:** cuts = n − 1 = 4. With taking back: 2 cuts (pieces 1, 2, 2) as in P19.
- **Probability puzzle approach (SAP probability round):** define the sample space, use symmetry or complementary counting (`P(at least one) = 1 − P(none)`), conditional probability tree diagrams, and expected value with linearity (`E[X+Y] = E[X] + E[Y]` even when dependent).
