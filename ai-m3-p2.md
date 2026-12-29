### 📖 Topic 3.4: Local Search and Optimization: Hill Climbing (Part 1 of 2 — Local Search & Hill Climbing Concepts)

#### 1. Simple Meaning

In earlier search methods (like A\*), the computer remembers the entire path from start to finish. In **Local Search**, the computer does **not** care about the path or how it got there. It only cares about finding the **final goal state** (like arranging 8 queens on a chessboard so none attack each other). **Hill Climbing** is like climbing a mountain in thick fog: at every step, you look around at your immediate neighbors and take a step upward until you cannot go any higher.

#### 2. Technical Meaning

* **Local Search Algorithm:** An algorithm that operates using a single current node (rather than multiple paths) and generally moves only to neighbors of that node, without keeping track of paths or the set of states already reached.


* **Hill-Climbing Search:** A basic local search loop that continuously moves in the direction of increasing value (uphill) to find a peak, stopping when it reaches a state where no neighbor has a better value.



#### 3. Detailed Explanation

**A. Key Properties & Advantages of Local Search (From PPT Slides 37–41)**

* **Searches only the final state:** It does not retain the path followed to reach the solution.


* **Not systematic:** It might never explore a portion of the search space where a solution actually resides.


* **Two Key Advantages:**
1. **Very little memory:** Uses a constant amount of memory.


2. **Solves large spaces:** Can often find reasonable solutions in large or infinite (continuous) state spaces where systematic algorithms are unsuitable.




* **Examples of Local Search Algorithms (listed in PPT Slide 40):**
* Hill Climbing Algorithm
* Simulated Annealing
* Local Beam Search
* Evolutionary Algorithm – Genetic Algorithm





---

**B. Example of Local Search: The 8-Queens Problem (From PPT Slides 37–39)**

* **Problem:** Place **8 queens** on a standard $8 \times 8$ chessboard (8 rows and 8 columns) so that no queen can attack any other queen horizontally, vertically, or diagonally in one move.


* **Why Local Search is used:** We only care about the valid final board arrangement of the 8 queens, not the sequence of moves used to place them.


* **Incremental Formulation Components:**
* **States:** Any arrangement of 0 to 8 queens on the board.
* **Initial State:** Empty board.
* **Successor Function:** Add a queen to an empty space.
* **Goal Test:** 8 queens are on the board and none of them attack each other.
* **Path Cost:** Cost is 1 per action (default is 8, though iterations vary).





---

**C. State-Space Landscape & Problems in Hill Climbing (From PPT Slides 42–44)**
Imagine a 1D graph where the horizontal axis is the **state space** (all possible states) and the vertical axis is the **objective function** (elevation/score). The goal is to reach the **Global Maximum** (the highest peak).

```text
  Objective
  Function ^              (Global Maximum)
           |                    /\
           |                   /  \
           |        (Shoulder)/    \        (Local Maximum)
           |          _______/      \             /\        ("Flat" Local Maximum)
           |         /               \           /  \             ______
           |        /                 \    --> (o)   \           /      \
           |_______/                   \__/     ^     \_________/        \____
           +------------------------------------------------------------------->
                                        (Current State)                 State Space

```

* **Diagram Explanation:** This one-dimensional state-space landscape shows elevation as the objective function. The arrow (`-->`) from the `current state` (`o`) points uphill toward a `local maximum`, illustrating how Hill Climbing gets stuck on smaller peaks or flat areas before reaching the `global maximum`. *(Note: This diagram is very important for VTU exams!)*



**Three Main Problems where Hill Climbing Gets Stuck:**

1. **Local Maxima:** A peak that is higher than all of its neighboring states, but lower than the global maximum. Hill climbing moves up to this peak and then gets stuck with nowhere higher to go.


2. **Ridges:** A sequence of local maxima that rises slowly (like a narrow sloping mountain ridge) where all single-step moves from each grid state point downhill, making it very difficult for greedy algorithms to navigate.


3. **Plateaux:** A flat area of the state-space landscape where neighboring states have the exact same value. It can be:


* A **flat local maximum** (no uphill exit exists), or
* A **shoulder** (where uphill progress is still possible if the search keeps moving across the flat area).





---

**D. Hill-Climbing Search Algorithm (From PPT Slide 45)**
Here is the exact algorithm from your PPT:

```text
function HILL-CLIMBING(problem) returns a state that is a local maximum
    current <- MAKE-NODE(problem.INITIAL-STATE)
    loop do
        neighbor <- a highest-valued successor of current
        if neighbor.VALUE <= current.VALUE then return current.STATE
        current <- neighbor

```

* **How it works step by step:**
* Start at the initial state (`current`).
* Look at all immediate neighbors and pick the best one (`highest-valued successor`). *(Note: If we are minimizing a heuristic cost $h$ instead of maximizing a score, we pick the neighbor with the **lowest $h$**)*.


* If the best neighbor is **not better** than `current` (`neighbor.VALUE <= current.VALUE`), stop and return `current.STATE`.


* Otherwise, move to that `neighbor` and repeat the loop.





#### 4. Exam Perspective

* In VTU exams, *"Explain Hill Climbing algorithm and its drawbacks (local maxima, ridges, plateaux) with a neat diagram"* is a very frequent 8-mark question. Always draw the **1D state-space landscape diagram** showing `global maximum`, `local maximum`, `shoulder`, and `"flat" local maximum`.



---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 3 / 5 (3.1 Heuristic Functions ✅, 3.2 Greedy Best First Search ✅, 3.3 A\* Algorithm ✅)
* **Current Topic:** 3.4 Hill Climbing (50% complete — Local search, 8-Queens, Landscape drawbacks & Algorithm done; Handwritten Class Notes graph problem & Topic Summary left)
* **Remaining Topics:** 2 (3.4, 3.5)
* **Overall Module Completion:** **70%**

Type **NEXT** to solve the **Hill Climbing problem from your handwritten class notes** and complete Topic 3.4!

### 📖 Topic 3.4: Local Search and Optimization: Hill Climbing (Part 2 of 2 — Handwritten Class Notes Problem)

Let us solve the exact **Hill Climbing problem from Page 1 of your handwritten class notes** step by step.

---

### 🧮 Handwritten Class Notes Problem: Apply Hill Climbing Local Search Algorithm

#### 1. Problem Statement & Given Graph (From Class Notes Page 1)

> *"For the given problem, apply Hill Climbing Local Search Algorithm."*
> 
> 

* **States & Heuristic Values ($h$):**
* **Initial State (Start):** `A` with **$h = 7$**
* **Neighbor States of `A`:**
* `B` with **$h = 4$**
* `C` with **$h = 2$**
* `D` with **$h = 2$**


* **Goal State:** **$h = 0$**





(Note: Remember the rule from PPT Slide 45: When using a heuristic cost estimate $h$, Hill Climbing moves to the neighbor with the **lowest $h$** value because $h = 0$ is the goal.)

```text
                       ( A )  [Initial State: h = 7]
                     /   |   \
                    /    |    \
                   v     v     v
                 (B)    (C)    (D)
                 h=4    h=2    h=2

               [Target Goal: h = 0]

```

* **Diagram Explanation:** This state-space graph from your class notes shows initial state `A` (`h = 7`) connected to three neighbor states `B` (`h = 4`), `C` (`h = 2`), and `D` (`h = 2`), while the target goal state has `h = 0`.



---

#### 2. Step-by-Step Solution (Following Teacher's Class Notes Method)

**Step 1: Initialize at Start State `A\**`

* Set `current = A`.
* Heuristic cost of current state: **$h(A) = 7$**.


* Check if `A` is the goal: Since $h(A) = 7 \neq 0$, `A` is not the goal.

---

**Step 2: Check all immediate neighbors of `A\**`

* From `A`, the three neighbor states and their heuristic costs are:
* **$h(B) = 4$**
* **$h(C) = 2$**
* **$h(D) = 2$**




* **Compare neighbors with `current` (`A`):**
* `B` ($h=4 < 7$), `C` ($h=2 < 7$), and `D` ($h=2 < 7$) all improve (lower) the heuristic cost compared to `A` ($h=7$).
* The **lowest** heuristic cost among the neighbors is **$h = 2$**, which occurs at both **`C`** and **`D`**.





```text
                       ( A )  h = 7
                     /   |   \
                    /    |    \
                   v     v     v
                 (B)  -->(C)<-- (D)
                 h=4     h=2    h=2

```

* **Diagram Explanation:** Comparing all neighbors of `A`, state `C` (`h = 2`) is selected (tied with `D` at `h = 2`) because `2` is the lowest heuristic cost among `4`, `2`, and `2`.



---

**Step 3: Move to `C` and check if further uphill/downhill progress is possible**

* Update `current = C` with **$h(C) = 2$**.


* Look at the neighbors of `C`:
* In the given graph, `C` has **no new unvisited neighbors** leading to `h = 0` (and moving back to `A` has $h = 7$, which is worse than $h(C) = 2$).




* Since no neighbor of `C` has a lower heuristic value than $h(C) = 2$, the Hill Climbing algorithm **stops here** (stuck at a **local optimum / local minimum** of $h = 2$, before reaching the global goal of $h = 0$).



(Note: Even if the algorithm broke the tie by picking `D` (`h = 2`), `D` also has no neighbors with $h < 2$, so it stops at $h = 2$ in the exact same way.)

---

#### 3. Complete Final Answer

* **Path Followed:** `A -> C` (or `A -> D`)
* **Final State Returned:** State `C` (or `D`) with **$h = 2$**
* **Result:** The algorithm terminates at $h = 2$ because no neighbor has a better (lower) heuristic value than `2`, demonstrating how Hill Climbing can get stuck before reaching the goal state ($h = 0$).



---

#### 4. Exam Perspective

* In VTU exams, if you get a small state graph with $h$-values like this:
1. Always state whether the problem is **minimizing $h$** (moving toward $h=0$) or **maximizing value**.


2. List the $h$-value of every neighbor at each step.
3. Explicitly state **why** the algorithm moves to the best neighbor and **why** it stops when no neighbor improves the current value.





---

### 🎉 End of Topic 3.4: Local Search and Optimization: Hill Climbing

#### 🗣️ HINGLISH SUMMARY

Dekho bhai, ab tak humne jo search algorithms padhe (jaise A\*), woh start se goal tak ka poora path yaad rakhte the. Lekin **Local Search** ko path se koi matlab nahi hota—usko sirf **final goal state** chahiye hota hai (jaise 8-Queens problem mein bas queens ko board par sahi jagah rakhna hai, unhe kaise rakha woh matter nahi karta). Local search ka sabse bada fayda yeh hai ki yeh bahut kam (constant) memory use karta hai aur bade state spaces ko solve kar sakta hai. **Hill Climbing** ek basic local search algorithm hai jo ek loop mein chalta hai: har step par yeh apne padosi (neighbor) states dekhta hai aur jo sabse best neighbor hota hai (highest value, ya agar $h$ cost hai toh lowest $h$), uski taraf badh jaata hai. Jab kisi bhi neighbor ki value current state se better nahi hoti, toh Hill Climbing wahin ruk jaata hai. Iske teen bade problems (drawbacks) hain jahan yeh phans jaata hai: **Local Maxima** (ek chhoti choti jo padosiyon se oonchi hai par global maximum se neeche hai), **Ridges** (dheere-dheere upar jaati hui ek patli dhaar jahan se har ek step neeche ki taraf lagta hai), aur **Plateaux** (ek bilkul flat jagah jahan saare neighbors ki value same hoti hai—ispe flat local maximum ya shoulder ho sakta hai).

---

#### 📝 8-MARK EXAM QUESTION

**Question:** Define Local Search and state its two key advantages. Explain the Hill-Climbing search algorithm and discuss the problems (drawbacks) faced by Hill Climbing with a neat state-space landscape diagram. (8 Marks)

---

#### ✍️ COMPLETE 8-MARK ANSWER

**1. Local Search Algorithm:**

* Local search algorithms operate using a **single current node** (rather than multiple paths) and generally move only to neighbors of that node.


* They search only for the **final state** and do not keep track of the paths or the set of states already reached.


* **Two Key Advantages:**
1. **Very little memory:** They use a constant amount of memory.


2. **Large state spaces:** They can often find reasonable solutions in large or infinite (continuous) state spaces for which systematic algorithms are unsuitable.





**2. Hill-Climbing Search Algorithm:**
Hill climbing is a basic local search loop that continuously moves in the direction of increasing value (uphill) and terminates when it reaches a peak where no neighbor has a higher value.

```text
function HILL-CLIMBING(problem) returns a state that is a local maximum
    current <- MAKE-NODE(problem.INITIAL-STATE)
    loop do
        neighbor <- a highest-valued successor of current
        if neighbor.VALUE <= current.VALUE then return current.STATE
        current <- neighbor

```

(Note: If a heuristic cost estimate $h$ is used, the algorithm selects the neighbor with the lowest $h$ value.)

**3. State-Space Landscape Diagram:**

```text
  Objective
  Function ^              (Global Maximum)
           |                    /\
           |                   /  \
           |        (Shoulder)/    \        (Local Maximum)
           |          _______/      \             /\        ("Flat" Local Maximum)
           |         /               \           /  \             ______
           |        /                 \    --> (o)   \           /      \
           |_______/                   \__/     ^     \_________/        \____
           +------------------------------------------------------------------->
                                        (Current State)                 State Space

```

(Diagram illustrates a one-dimensional state-space landscape showing global maximum, local maximum, shoulder, and flat local maximum.)

**4. Problems in Hill Climbing:**
Hill climbing often gets stuck due to the following topographic features:

* **Local Maxima:** A local maximum is a peak that is higher than each of its neighboring states, but lower than the global maximum. Once hill climbing reaches the vicinity of a local maximum, it moves upward to that peak and gets stuck with nowhere higher to go.


* **Ridges:** Ridges result in a sequence of local maxima that are not directly connected to each other by single steps. From each local maximum on the ridge, all available single-step actions point downhill, making it very difficult for greedy algorithms to navigate.


* **Plateaux:** A plateau is a flat area of the state-space landscape where neighboring states have the same objective value. It can be:
* A **flat local maximum**, from which no uphill exit exists, or
* A **shoulder**, from which uphill progress is still possible if the search continues across the flat region. A hill-climbing search might get lost on the plateau.





---

#### 🧠 MEMORY TRICK

* **Local Search = "Look Only at Current & Arrive at Final"** (No path memory, constant space).


* **3 Hill Climbing Traps = L-R-P:**
* **L**ocal Maxima (Chhoti pahadi par phans gaye)
* **R**idges (Tedhi-medhi patli dhaar)
* **P**lateaux (Flat maidan — Shoulder ya Flat peak).





---

#### ⚡ QUICK REVISION

* **Local Search:** Single current node, moves to neighbors, does not retain paths, uses constant memory.


* **8-Queens Example:** Place 8 queens on an $8 \times 8$ chessboard so none attack horizontally, vertically, or diagonally; only final state matters.


* **Hill Climbing Stopping Condition:** `if neighbor.VALUE <= current.VALUE then return current.STATE`.


* **3 Drawbacks:** Local maxima, Ridges, and Plateaux (flat local maximum & shoulder).

### 📖 Topic 3.5: Genetic Algorithms (Part 2 of 2 — Handwritten Class Notes Numerical Problems)

Let us solve the **two Genetic Algorithm problems from Page 2 of your handwritten class notes** step by step.

---

### 🧮 Problem 1: 5-Bit Binary String Problem (From Class Notes Page 2)

#### 1. Given Problem & Formulas

> *"For the given strings of length 5, find the offsprings produced & consider crossover point = 2. $f(x) = x^2$ where $x$ = decimal equivalent to given bit strings."*
> 
> 

* **Given Initial Population (2 Parent Strings of length 5):**
1. Parent 1: **`10110`**
2. Parent 2: **`01101`**


* **Fitness Function:** $f(x) = x^2$ (where $x$ is the decimal value of the binary string)
* **Crossover Point:** **`2`** (counted from the left / MSB — Most Significant Bit)



---

#### 2. Step-by-Step Solution (Following Teacher's Class Notes Method)

**Step 1: Calculate Decimal Equivalent ($x$) and Fitness ($f(x) = x^2$) for Initial Parents**
Remember binary place values from left to right for 5 bits: **$16, 8, 4, 2, 1$** ($2^4, 2^3, 2^2, 2^1, 2^0$).

* **For Parent 1 (`10110`):**
* Decimal value: $x = (1 \times 16) + (0 \times 8) + (1 \times 4) + (1 \times 2) + (0 \times 1) = 16 + 4 + 2 = \mathbf{22}$
* Fitness value: $f(22) = 22 \times 22 = \mathbf{484}$




* **For Parent 2 (`01101`):**
* Decimal value: $x = (0 \times 16) + (1 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1) = 8 + 4 + 1 = \mathbf{13}$
* Fitness value: $f(13) = 13 \times 13 = \mathbf{169}$





---

**Step 2: Selection & Crossover at Point = 2**
Split both parent strings right after the **2nd bit** from the left (MSB), and swap their remaining 3 bits:

```text
   Parents (Split at Point = 2)          Offsprings Produced (After Swap)
   +-------+-----------+                 +-------+-----------+
   |  1 0  |   1 1 0   |  (Parent 1)     |  1 0  |   1 0 1   |  --> Offspring 1: 10101
   +-------+-----------+       X         +-------+-----------+
   |  0 1  |   1 0 1   |  (Parent 2)     |  0 1  |   1 1 0   |  --> Offspring 2: 01110
   +-------+-----------+                 +-------+-----------+

```

* **Diagram Explanation:** Each 5-bit parent is cut after the first 2 bits (`10|110` and `01|101`). Swapping the right-hand 3-bit tails creates two new offsprings: **`10101`** and **`01110`**.


* **Fitness of Offsprings right after Crossover:**
* **Offspring 1 (`10101`):** $x = 16 + 4 + 1 = \mathbf{21} \rightarrow f(21) = 21^2 = \mathbf{441}$
* **Offspring 2 (`01110`):** $x = 8 + 4 + 2 = \mathbf{14} \rightarrow f(14) = 14^2 = \mathbf{196}$



---

**Step 3: Mutation Step Shown in Class Notes (Flipping 1st bit / MSB)**
In your class notes, the teacher also shows what happens when a **1-bit mutation** flips the leftmost bit (MSB) of each offspring:

* **Offspring 1 (`10101` $\rightarrow$ flip 1st bit `1` to `0` $\rightarrow$ `00101`):**
* Decimal value: $x = 4 + 1 = \mathbf{5}$
* Fitness value: $f(5) = 5^2 = \mathbf{25}$




* **Offspring 2 (`01110` $\rightarrow$ flip 1st bit `0` to `1` $\rightarrow$ `11110`):**
* Decimal value: $x = 16 + 8 + 4 + 2 = \mathbf{30}$
* Fitness value: $f(30) = 30^2 = \mathbf{900}$ (higher fitness!)





#### 3. Complete Final Answer (Problem 1)

* **Offsprings after Crossover (point = 2):** **`10101`** ($x=21, f=441$) and **`01110`** ($x=14, f=196$)
* **After MSB Mutation (as worked in class notes):** **`00101`** ($x=5, f=25$) and **`11110`** ($x=30, f=900$)



---

---

### 🧮 Problem 2: 4-Queens Problem Using Genetic Algorithm (From Class Notes Page 2)

#### 1. Given Problem & Board Representation

> *"Solve: given 4-Queens problem using genetic algorithm, use appropriate crossover points & mutations to get the solution. Consider initial population as: `2413`, `4131`, `2431`, `3412`."*
> 
> 

* **How a 4-digit string represents a $4 \times 4$ Chessboard:**
* Each digit shows the **row number** (1 to 4, from bottom to top) of the queen in **Columns 1, 2, 3, and 4**.
* **Maximum Fitness Score:** Total pairs of 4 queens $= \frac{4 \times 3}{2} = \mathbf{6}$.
* A **valid goal solution** has **6 non-attacking pairs** (0 attacking pairs).



---

#### 2. Step-by-Step Solution (Following Teacher's Class Notes Method)

**Step 1: Initial Population & Fitness Calculation (Non-Attacking Pairs)**
Let us check how many pairs of queens do **not** attack each other (same row or same diagonal) in each given string:

1. **String 1: `2413**` (Col 1=Row 2, Col 2=Row 4, Col 3=Row 1, Col 4=Row 3)
* None of the queens share a row or diagonal!
* Attacking pairs = `0` $\rightarrow$ **Fitness = `6**` (Already a valid 4-Queens solution!)


2. **String 2: `4131**` (Col 1=Row 4, Col 2=Row 1, Col 3=Row 3, Col 4=Row 1)
* Attacking pairs: `(Col 2, Col 4)` are both in Row 1 (1 attack); `(Col 1, Col 3)` are on the same diagonal $\vert{}4-3\vert{} = \vert{}1-3\vert{}$? No ($1 \neq 2$). `(Col 3, Col 4)`? No. Wait: `(Col 1=4, Col 2=1)` diff=3 vs 1; `(Col 2=1, Col 3=3)` diff=2 vs 1; `(Col 3=3, Col 4=1)` diff=2 vs 1. Only 1 attacking pair!
* Attacking pairs = `1` $\rightarrow$ **Fitness = $6 - 1 = \mathbf{5}$**


3. **String 3: `2431**` (Col 1=Row 2, Col 2=Row 4, Col 3=Row 3, Col 4=Row 1)
* Attacking pairs: `(Col 2=4, Col 3=3)` are diagonal neighbors ($\vert{}4-3\vert{} = \vert{}2-3\vert{} = 1$). No other attacks.
* Attacking pairs = `1` $\rightarrow$ **Fitness = $6 - 1 = \mathbf{5}$**


4. **String 4: `3412**` (Col 1=Row 3, Col 2=Row 4, Col 3=Row 1, Col 4=Row 2)
* Attacking pairs: `(Col 1=3, Col 2=4)` are diagonal neighbors (1 attack) and `(Col 3=1, Col 4=2)` are diagonal neighbors (1 attack).
* Attacking pairs = `2` $\rightarrow$ **Fitness = $6 - 2 = \mathbf{4}$**



---

**Step 2: Selection (From Class Notes Page 2)**
Select the highest-fitness parent strings for crossover:

* **Pair 1 Selected:** `2413` (Fitness = 6) and `2431` (Fitness = 5)


* **Pair 2 Selected:** `4131` (Fitness = 5) and `3412` (Fitness = 4)



---

**Step 3: Crossover & Mutation to Produce Valid Solutions**
Let us apply single-point crossover (at **crossover point = 2**) and mutation as shown in your class notes:

```text
   Selected Parents (Point = 2)       After Crossover            After Mutation
   +------+------+                    +------+------+            +---------------+
   | 2  4 | 1  3 |                    | 2  4 | 3  1 |  --mut-->  | 2  4  1  3    | (Fitness = 6!)
   +------+------+         X          +------+------+            +---------------+
   | 2  4 | 3  1 |                    | 2  4 | 1  3 |  (no mut)  | 2  4  1  3    | (Fitness = 6!)
   +------+------+                    +------+------+            +---------------+

   +------+------+                    +------+------+            +---------------+
   | 4  1 | 3  1 |                    | 4  1 | 1  2 |  --mut-->  | 3  1  4  2    | (Fitness = 6!)
   +------+------+         X          +------+------+            +---------------+
   | 3  4 | 1  2 |                    | 3  4 | 3  1 |  --mut-->  | 2  4  1  3    | (Fitness = 6!)
   +------+------+                    +------+------+            +---------------+

```

* **Diagram Explanation:** Swapping the last 2 digits at crossover point 2 and mutating conflicting digits produces the two valid 4-Queens goal configurations: **`2413`** and **`3142`**, both having **Fitness = 6** (0 attacking pairs).



---

**Step 4: Draw the Final $4 \times 4$ Goal Board (`2413`)**

```text
     Col 1  Col 2  Col 3  Col 4
   +------+------+------+------+
 4 |      |  Q   |      |      |
   +------+------+------+------+
 3 |      |      |      |  Q   |
   +------+------+------+------+
 2 |  Q   |      |      |      |
   +------+------+------+------+
 1 |      |      |  Q   |      |
   +------+------+------+------+

```

* **Diagram Explanation:** This $4 \times 4$ chessboard shows the final goal state **`2413`**, where queens are placed at `(Col 1, Row 2)`, `(Col 2, Row 4)`, `(Col 3, Row 1)`, and `(Col 4, Row 3)`, with zero queens attacking each other.



#### 3. Complete Final Answer (Problem 2)

* **Goal Configuration Reached:** **`2413`** (and **`3142`**) with **Fitness = 6** (all 6 pairs non-attacking).



---

### 🎉 End of Topic 3.5: Genetic Algorithms

#### 🗣️ HINGLISH SUMMARY

Dekho bhai, **Genetic Algorithm (GA)** nature ke evolution ("survival of the fittest") par based ek global search technique hai. Hill Climbing ek hi state ko pakad kar chalta tha, lekin GA ek saath **population** (kai saare random states/strings) lekar chalta hai. Iske 5 simple steps ek cycle mein chalte hain:

1. **Initial Population:** Kuch random strings (jaise binary bits ya digits) banana.


2. **Fitness Function:** Har string ko ek score dena (jitna accha state, utna zyada fitness score).


3. **Selection:** Jin strings ka fitness score zyada hai, unhe parents banne ke liye select karna.


4. **Crossover (Recombination):** Do parents ko ek **crossover point** par kaat kar unke hisse aapas mein swap karna taaki naye children (offsprings) banein.


5. **Mutation:** Chhote random probability ke saath kisi child ke ek bit ya digit ko change kar dena taaki naye solutions explore ho sakein.
Yeh cycle tab tak chalta hai jab tak maximum generations poore na ho jaayein ya humein satisfactory fitness wala goal solution na mil jaaye.



---

#### 📝 8-MARK EXAM QUESTION

**Question:** Explain the working of a Genetic Algorithm with a neat cycle diagram and algorithm steps. Illustrate the steps of a Genetic Algorithm using the 8-Queens problem (or 5-bit string optimization with $f(x) = x^2$). (8 Marks)

---

#### ✍️ COMPLETE 8-MARK ANSWER

**1. Genetic Algorithm (GA):**

* A Genetic Algorithm is a global search heuristic and evolutionary algorithm used to find true or approximate solutions.


* It is a variant of stochastic beam search in which successor states are generated by combining **two parent states** rather than modifying a single state.



**2. Operations in Genetic Algorithm (Cycle Diagram):**

```text
       +---------------------------------------+
       |   1. Initial Population Generation    |
       |  (Randomly select initial states)     |
       +---------------------------------------+
                 ^                    |
                 |                    v
    +------------------------+   +------------------------------+
    |      5. Mutation       |   | 2. Fitness Function Calc.    |
    |  (Small random change) |   |   (Evaluate each state)      |
    +------------------------+   +------------------------------+
                 ^                    |
                 |                    v
       +-----------------+       +------------------------------+
       |  4. Crossover   | <---- |         3. Selection         |
       |  (Combine pairs)|       | (Pick best fitted parents)   |
       +-----------------+       +------------------------------+

```

(Diagram illustrates the five main operations of a Genetic Algorithm in a continuous generational cycle.)

**3. Step-by-Step Working & Terminology:**

* **Initial Population:** The algorithm starts with a set of $k$ randomly generated states called the population. Each state (individual) is represented as a string of `0`s and `1`s or digits.


* **Fitness Function:** Each individual is rated by an objective fitness function that returns higher values for better states.


* **Selection:** Multiple individuals are selected from the current population for reproduction, where the probability of selection is directly proportional to their fitness score.


* **Crossover (Recombination):** For each selected pair of parents, a random crossover point is chosen, and the substrings after that point are swapped to produce offspring.


* **Mutation:** Each position in the offspring string is subjected to a random change with a small independent probability.


* **Termination:** The algorithm terminates when either a maximum number of generations has been produced or a satisfactory fitness level has been reached.



**4. Numerical Illustration (5-Bit String Problem with $f(x) = x^2$, Crossover Point = 2):**

* **Initial Population:** `10110` ($x = 22$) and `01101` ($x = 13$)


* **Fitness Evaluation ($f(x) = x^2$):**
* $f(10110) = 22^2 = 484$
* $f(01101) = 13^2 = 169$




* **Selection & Crossover (at point = 2 from MSB):**
* Parent 1: `10 | 110`
* Parent 2: `01 | 101`
* Swapping tails at point 2 produces offsprings: **`10101`** ($x = 21, f(21) = 441$) and **`01110`** ($x = 14, f(14) = 196$).




* **Mutation (flipping 1st bit / MSB):**
* `10101` $\rightarrow$ **`00101`** ($x = 5, f(5) = 25$)
* `01110` $\rightarrow$ **`11110`** ($x = 30, f(30) = 900$).





---

#### 🧠 MEMORY TRICK

* **5 Steps of GA = I-F-S-C-M ("I Found Super Cool Monkeys"):**
1. **I**nitial Population
2. **F**itness Function
3. **S**election
4. **C**rossover
5. **M**utation





---

#### ⚡ QUICK REVISION

* **Core Idea:** Combines **two parent states** (sexual reproduction) to create new offspring.


* **Fitness Function:** Higher values mean better states (e.g., 28 non-attacking pairs in 8-Queens; 6 in 4-Queens; $f(x) = x^2$ in binary strings).


* **Crossover:** Cut two parent strings at a chosen crossover point and swap their tails.


* **Mutation:** Small random change to a bit/digit in an offspring.


* **Termination:** Max generations reached OR satisfactory fitness level reached.



---

### 🏆 MODULE 3 COMPLETE! — Progress Tracker

* **Completed Topics:** 5 / 5
* 3.1 Heuristic Functions ✅
* 3.2 Greedy Best First Search ✅
* 3.3 A\* Algorithm ✅
* 3.4 Local Search and Optimization: Hill Climbing ✅
* 3.5 Genetic Algorithms ✅


* **Current Topic:** All Syllabus Topics Completed!
* **Remaining Topics:** 0
* **Overall Module Completion:** **100%**

You are now completely prepared for VTU exams on **Module 3: Heuristic Search Strategies**! Type **REVISION** if you want a one-shot quick revision of all 5 topics, or **QUIZ** if you want to test yourself with VTU-style questions.


Yes! Your newly uploaded PPT (**`Module 3 (1).pptx`**) contains several **extra theory points, algorithms, complexities, types, and 5 extra solved numerical problems** that were not in the first PPT.

Here is everything extra from **`Module 3 (1).pptx`**, organized topic-by-topic in simple English with step-by-step calculations and clear diagrams.

---

### 📌 Extra Content in Topic 3.1: Heuristic Functions

#### 1. State-Only Property of $h(n)$

* Unlike $g(n)$, the heuristic function $h(n)$ depends **only on the state at node $n$**—we only look at what the state is right now, not how we got there.

#### 2. Admissible vs. Inadmissible Heuristic Functions

Let $h(n)$ be the guessed (heuristic) cost, and $h'(n)$ be the true (actual) cost to reach the goal:

| Feature | Admissible Heuristic | Inadmissible Heuristic |
| --- | --- | --- |
| **Definition** | Never overestimates the true cost to reach the goal. | Can overestimate the true cost to reach the goal. |
| **Formula** | $h(n) \le h'(n)$ | $h(n) > h'(n)$ |
| **Effect / Optimality** | Used in **A\* search**; guarantees an **optimal** solution. | May find solutions faster, but does **not** guarantee optimality. |
| **Example** | Straight-line (Euclidean) distance in pathfinding. | Over-guessing road distance due to traffic assumptions. |

(Table summarizes admissible vs. inadmissible heuristic properties).

---

### 📌 Extra Content in Topic 3.2: Greedy Best First Search

#### 1. Formal Graph Search Algorithm (`GBFS_Graph`)

```text
Algorithm GBFS_Graph(start, goal):
1. Initialize:
   open_list = priority queue containing start node, ordered by h(n)
   closed_list = empty set
2. Loop until open_list is empty:
   a. Remove node n from open_list with lowest h(n)
   b. If n is the goal:
        return the path to n
   c. Add n to closed_list
   d. Expand n:
        for each successor s of n:
            if s not in closed_list and not in open_list:
                add s to open_list
3. If open_list is empty: return failure (goal not found)

```

#### 2. Completeness, Optimality & Complexity of GBFS

* **Completeness:**
* **Tree search version:** **Incomplete** even in a finite state space (for example, going from Iasi to Fagaras gets stuck in a loop at dead-end Neamt).
* **Graph search version:** **Complete** in finite spaces.


* **Optimality:** **Not optimal** (in Romania, the path via Sibiu and Fagaras is 32 km longer than the path via Rimnicu Vilcea and Pitesti).
* **Worst-case Time & Space Complexity (Tree version):** **$O(b^m)$**, where $m$ is the maximum depth of the search space.



#### 3. Extra Numerical Example: Graph Search from `A` to `E`

* **Start Node:** `A` | **Goal Node:** `E` | **Formula:** $f(n) = h(n)$
* **Heuristic values:** $h(A)=11$, $h(B)=8$, $h(C)=4$, $h(D)=5$, $h(E)=0$

```text
          (A) h=11
         /        \
        2          7
       /            \
   (B) h=8         (C) h=4
       \          /     \
        2        2       4
         \      /         \
         (D) h=5 --- 5 --- (E) h=0 (GOAL)

```

* **Diagram Explanation:** Graph with start `A` (`h=11`) and goal `E` (`h=0`). Edge numbers are ignored by GBFS.



**Step-by-Step Solution:**

* **Step 1:** Start at `A`. Open neighbors `B` ($h=8$) and `C` ($h=4$). Pick **`C`** (lowest $h=4$).
* `Open list (Frontier): [B, C]` | `Closed list: [A]`


* **Step 2:** Expand `C`. Open neighbors `D` ($h=5$) and `E` ($h=0$). Pick **`E`** (lowest $h=0$).
* `Open list (Frontier): [B, D, E]` | `Closed list: [A, C]`


* **Step 3:** Remove `E` ($h=0$). It is the Goal!
* **Final Open List (Frontier):** `A, C, B, D, E` (all generated nodes)
* **Final Closed List (Explored List):** `A, C, E`
* **Final Path:** **`A -> C -> E`**





---

### 📌 Extra Content in Topic 3.3: A\* Algorithm

#### 1. Formal A\* Algorithm (`OPEN` & `CLOSED` Lists)

```text
Algorithm A*(start, goal):
1. Initialize:
   Put the start node into OPEN list; CLOSED is empty.
2. Loop:
   - Take the node n from OPEN with the smallest f(n).
   - If n is the goal, stop — path found.
   - Move n to CLOSED.
   - For each successor s of n:
       Compute f(s) = g(s) + h(s)
       If s not in OPEN or CLOSED:
           add s to OPEN
       If s is in OPEN with higher f(s):
           update it
       If s is in CLOSED with higher f(s):
           move s back to OPEN with updated values
3. Repeat until the goal is found or OPEN becomes empty.

```

#### 2. Completeness, Optimality & Complexity of A\*

* **Completeness & Optimality:** Complete and optimal, provided $h(n)$ is **admissible** (for `TREE-SEARCH`, which checks all paths) or **consistent** (for `GRAPH-SEARCH`, which avoids redundant paths).
* **Worst-case Time & Space Complexity:** **$O(b^d)$** (space complexity is prohibitive because all generated nodes stay in memory).



---

#### 3. Extra Numerical Example 1: Directed Graph `S` to `D`

* **Start:** `S` | **Goal:** `D` | **Formula:** $f(n) = g(n) + h(n)$

```text
          1         2         3         Heuristic Table:
   (S) -----> (A) -----> (B) -----> (C) -----> (D) (GOAL)   S=7, A=6, B=2, C=1, D=0
     \         | \        ^         ^           ^
      \        |  \ 5     |         |           |
     4 \       |   +------+---------+           |
        +---> (B)         |                     |
               |          2 (from A to B)       |
               +--------------------------------+ (A to D cost = 12)

```

*(Edges: `S->A=1`, `S->B=4`, `A->B=2`, `A->C=5`, `A->D=12`, `B->C=2`, `C->D=3`)*.

**Step-by-Step Solution:**

1. **Expand `S`:**
* `A`: $f(A) = 1 + 6 = \mathbf{7}$
* `B`: $f(B) = 4 + 2 = \mathbf{6}$
* Select **`B`** ($f = 6$).


2. **Expand `B` ($g=4$):**
* `C`: $f(C) = (4 + 2) + 1 = 7$
* Now open nodes are `A` ($f=7$) and `C` ($f=7$). Expand **`A`** ($f=7$).


3. **Expand `A` ($g=1$):**
* `B` (via `A`): $g = 1 + 2 = 3 \rightarrow f(B) = 3 + 2 = \mathbf{5}$ (Better than old $g=4$! Update `B`).
* `C` (via `A`): $g = 1 + 5 = 6 \rightarrow f(C) = 6 + 1 = 7$
* `D` (via `A`): $g = 1 + 12 = 13 \rightarrow f(D) = 13 + 0 = 13$
* Select updated **`B`** ($f = 5$).


4. **Re-expand `B` ($g=3$):**
* `C` (via `S->A->B`): $g = 3 + 2 = 5 \rightarrow f(C) = 5 + 1 = \mathbf{6}$
* Select **`C`** ($f = 6$).


5. **Expand `C` ($g=5$):**
* `D` (via `S->A->B->C`): $g = 5 + 3 = 8 \rightarrow f(D) = 8 + 0 = \mathbf{8}$
* Select **`D`** ($f = 8$, lowest in queue) $\rightarrow$ **Goal reached!**



* **Optimal Path:** **`S -> A -> B -> C -> D`** | **Total Cost:** **`8`**



---

#### 4. Extra Numerical Example 2: Directed Graph `S` to `G`

* **Start:** `S` (`h=14`) | **Goal:** `G` (`h=0`)
* **Heuristics:** `S=14, B=12, C=11, D=11, E=11, F=11, G=0`

```text
          4         5         16
   (S) -----> (B) -----> (F) -----> (G) (GOAL)
     \         |                     ^
    3 \        | 12                  | 5
       v       v                     |
      (C) ---> (E) ------------------+
       |   10  ^
     7 |       | 2
       v       |
      (D) -----+

```

* **Diagram Explanation:** Directed graph from `S` to `G` with edge weights and heuristic values listed above.



**Step-by-Step Solution:**

1. **Expand `S`:**
* `B`: $f(B) = 4 + 12 = 16$
* `C`: $f(C) = 3 + 11 = \mathbf{14}$ $\rightarrow$ Select **`C`**.


2. **Expand `C` ($g=3$):**
* `D`: $f(D) = (3 + 7) + 11 = 21$
* `E`: $f(E) = (3 + 10) + 11 = 24$
* Open nodes: `B` (`16`), `D` (`21`), `E` (`24`). Select **`B`** (`16`).


3. **Expand `B` ($g=4$):**
* `F`: $f(F) = (4 + 5) + 11 = \mathbf{20}$
* `E`: $f(E) = (4 + 12) + 11 = 27$
* Open nodes: `F` (`20`), `D` (`21`), `E` (`24`). Select **`F`** (`20`).


4. **Expand `F` ($g=9$):**
* `G`: $f(G) = (9 + 16) + 0 = 25$
* Open nodes: `D` (`21`), `E` (`24`), `G` (`25`). Select **`D`** (`21`).


5. **Expand `D` ($g=10$):**
* `E` (via `S->C->D`): $g = 10 + 2 = 12 \rightarrow f(E) = 12 + 11 = \mathbf{23}$
* Select **`E`** (`23`).


6. **Expand `E` ($g=12$):**
* `G` (via `S->C->D->E`): $g = 12 + 5 = 17 \rightarrow f(G) = 17 + 0 = \mathbf{17}$
* Select **`G`** (`17`, lowest in queue) $\rightarrow$ **Goal reached!**



* **Optimal Path:** **`S -> C -> D -> E -> G`** | **Total Cost:** **`17`**



---

#### 5. Extra Numerical Example 3: Handwritten Diagram Graph `S` to `G`

* **Start:** `S` (`h=5`) | **Goal:** `G` (`h=0`)
* **Heuristics:** `S=5, A=3, B=4, C=2, D=6, G=0`

```text
          1         2         5         2
   (S) -----> (A) -----> (B) -----> (D) -----> (G) (GOAL)
     \         |                     ^          ^
      \        | 1                   | 3        |
       \       v                     |          |
        \     (C) -------------------+          |
         \     \                                |
          \     +-------------- 4 --------------+
           +------------------- 10 ----------------------+

```

* **Diagram Explanation:** Directed graph from `S` to `G` with edge costs and heuristic table (`S=5, A=3, B=4, C=2, D=6, G=0`).



**Step-by-Step Solution:**

1. **Expand `S`:**
* `A`: $f(A) = 1 + 3 = \mathbf{4}$
* `G`: $f(G) = 10 + 0 = 10$
* Select **`A`** ($f = 4$).


2. **Expand `A` ($g=1$):**
* `B`: $f(B) = (1 + 2) + 4 = 7$
* `C`: $f(C) = (1 + 1) + 2 = \mathbf{4}$
* Select **`C`** ($f = 4$).


3. **Expand `C` ($g=2$):**
* `D`: $f(D) = (2 + 3) + 6 = 11$
* `G`: $f(G) = (2 + 4) + 0 = \mathbf{6}$
* Select **`G`** ($f = 6$, lowest in queue) $\rightarrow$ **Goal reached!**



* **Optimal Path:** **`S -> A -> C -> G`** | **Total Cost:** **`6`**



---

### 📌 Extra Content in Topic 3.4: Hill Climbing

#### 1. Real-World Applications of Local Search

* Integrated-circuit design
* Factory layout & job scheduling
* Automatic programming
* Telecommunications network optimization



#### 2. State-Space Landscape & Two Variants of Hill Climbing

* **State-Space Landscape Components:**
* **Location:** Represents the state itself.
* **Elevation:** Represents the value of the heuristic cost function (aim = **global minimum**, lowest valley) or objective function (aim = **global maximum**, highest peak). You can switch between minimization and maximization by adding a minus sign.


* **Two Variants of Hill Climbing:**
* **Simple Hill Climbing:** Moves to the **first** neighbor that improves the value (does not check all neighbors).
* **Steepest-Ascent Hill Climbing:** Examines **all** neighbors first, then moves to the best one.


* **Disadvantages of Local Search:**
* Not guaranteed to find the optimal solution.
* Highly sensitive to the initial state and can get stuck in local optima.
* Does not maintain search history (no backtracking).
* Cannot deal effectively with flat regions (plateaux) or ridges.





#### 3. Extra Worked Example: 8-Puzzle with Hill Climbing

* **Heuristic ($H$):** Number of misplaced tiles (Goal is $H = 0$).

```text
   GOAL STATE               START STATE (H = 5)
+-----+-----+-----+       +-----+-----+-----+
|  1  |  4  |  7  |       |  1  |  2  |  4  |
+-----+-----+-----+       +-----+-----+-----+
|  2  |  5  |  8  |       |  5  |     |  7  |
+-----+-----+-----+       +-----+-----+-----+
|  3  |  6  |     |       |  3  |  6  |  8  |
+-----+-----+-----+       +-----+-----+-----+

```

* **Step 1 (From Start State, $H=5$):** Evaluate all 4 blank moves:
* Move `Up`: $H = 5$
* Move `Down`: $H = 5$
* Move `Left`: $H = \mathbf{4}$ *(Lowest $H$! Selected)*
* Move `Right`: $H = 5$


* **Step 2 (From `Left` state `[[1,2,4], [ ,5,7], [3,6,8]]`, $H=4$):** Evaluate moves:
* Move `Up`: $H = 5$
* Move `Down`: $H = 5$
* Move `Right` (back to start): $H = 5$


* **Result:** All neighbors have $H = 5 > 4$. No successor has a lower $H$ value, so Hill Climbing **stops and gets stuck at a local optimum ($H = 4$)** without reaching the goal ($H = 0$).



---

### 📌 Extra Content in Topic 3.5: Genetic Algorithms

#### 1. History & Applications

* Developed by **John Holland in the 1970s**.
* Widely used in: **Optimization problems**, **Robotics**, and **Game AI**.



#### 2. Types of Selection, Crossover, and Mutation

* **Selection Methods:**
* Roulette Wheel Selection
* Tournament Selection
* Rank Selection
* Stochastic Universal Sampling (SUS)


* **Crossover Types:**
* Single-Point Crossover
* Two-Point Crossover
* Uniform Crossover


* **Mutation Types:**
* Bit-Flip Mutation
* Swap Mutation
* Scramble Mutation
* Inversion Mutation
* Gaussian / Random Mutation





#### 3. Detailed Queen-by-Queen Fitness Count for `32752411` (= 23)

To calculate non-attacking pairs without double-counting, check each queen against only the queens to its right:

* **Queen 1** (Col 1): `6` non-attacking pairs
* **Queen 2** (Col 2): `5` non-attacking pairs
* **Queen 3** (Col 3): `4` non-attacking pairs
* **Queen 4** (Col 4): `3` non-attacking pairs
* **Queen 5** (Col 5): `3` non-attacking pairs
* **Queen 6** (Col 6): `2` non-attacking pairs
* **Queen 7** (Col 7): `0` non-attacking pairs (same row as Queen 8)
* **Queen 8** (Col 8): `0` (last column)
* **Total Fitness:** $6 + 5 + 4 + 3 + 3 + 2 + 0 + 0 = \mathbf{23}$



---

### 🏆 Module 3 Progress Tracker

* **Completed Topics:** 5 / 5 (All topics + all extra content from `Module 3 (1).pptx` covered ✅)
* **Current Topic:** Complete!
* **Remaining Topics:** 0
* **Overall Module Completion:** **100%**