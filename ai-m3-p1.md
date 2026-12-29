### 📋 Where Your Syllabus Topics Are in the Notes & PPT

* **3.1 Heuristic Functions**
* **PPT:** Slides 2–5 (Meaning of $f(n)$ and $h(n)$) and Slides 24–26 (8-puzzle examples: $h_1$ and $h_2$).
* **Class Notes:** Page 1 (8-puzzle boxes showing $h$ values).
* **Missing Topics:** None.




* **3.2 Greedy Best First Search**
* **PPT:** Slides 6–17 (Meaning, $f(n) = h(n)$, Romania map problem, UCS vs. GBFS, Graph A to G, and Graph P to S).
* **Class Notes:** None *(The P to S problem is solved on PPT Slides 15–17)*.
* **Missing Topics:** None.




* **3.3 A* Algorithm**
* **PPT:** Slides 18–36 (Meaning, $f(n) = g(n) + h(n)$, Romania map steps, 8-puzzle problems, and Graphs A to G and A to J).
* **Class Notes:** None.
* **Missing Topics:** None.




* **3.4 Hill Climbing**
* **PPT:** Slides 37–45 (Local search, 8-Queens problem, hill-climbing problems like local maxima, ridges, plateaux, and algorithm).
* **Class Notes:** Page 1 (Graph problem with A, B, C, D and $h$ values).
* **Missing Topics:** None.




* **3.5 Genetic Algorithms**
* **PPT:** Slides 46–53 (Meaning, population, fitness, selection, crossover, mutation, and 8-Queens example).
* **Class Notes:** Page 2 (8-Queens board, 5-bit binary problem, and 4-Queens problem).
* **Missing Topics:** None *(Pages 3–8 in your notes are from Module 4, so we will skip them)*.





---

### 🗺️ Our Study Plan

1. **3.1 Heuristic Functions** (Basic meaning, $f(n)$ & $h(n)$, and 8-puzzle $h_1$ & $h_2$)
2. **3.2 Greedy Best First Search** (Rules and graph problems)
3. **3.3 A* Algorithm** (Rules, 8-puzzle, and graph problems)
4. **3.4 Hill Climbing** (Local search, problems, and class-note graph)
5. **3.5 Genetic Algorithms** (Steps and all 3 numerical problems)

---

### 📖 Topic 3.1: Heuristic Functions (Part 1 of 2)

#### 1. Simple Meaning

A **heuristic** is a smart guess or a hint. It gives extra clues to the computer. These clues help the computer guess which path reaches the goal faster, instead of checking every path blindly.

#### 2. Technical Meaning

* **Informed (Heuristic) Search:** A search method that uses extra clues (knowledge) about the problem.


* **Heuristic Function, $h(n)$:** The guessed cost of the cheapest path from the current node $n$ to the goal.


* **Evaluation Function, $f(n)$:** A cost score used to decide which node to open (expand) next. The node with the **smallest** $f(n)$ score is always opened first.



#### 3. Detailed Explanation

* **How the computer picks nodes:** The computer keeps a waiting list of nodes (called a **priority queue**). This list puts the smallest number at the front.


* In blind search (like Uniform-Cost Search), the computer sorts this list using **$g$** (the real cost spent so far).


* In heuristic search, the computer uses the exact same code, but it sorts the list using **$f$** instead of $g$.


* The formula we pick for $f$ decides which search method we are using. Most smart searches use $h(n)$ inside $f(n)$.


* **Two Strict Rules for $h(n)$:**
1. **Never Negative:** $h(n)$ depends on the problem, and its value is always zero or positive ($h(n) \ge 0$).


2. **Zero at the Goal:** If node $n$ is the goal, then **$h(n) = 0$**. This is because you have already reached the goal, so zero distance is left.





#### 4. Diagram (From PPT Slide 2)

```text
               ( A )
              /     \
             /       \
       --> ( B )     ( C )
           /   \     /   \
         (D)   (E) (F)   (G)

```

* **What this diagram shows:** Node `A` has already been opened into two child nodes, `B` and `C`. The arrow (`-->`) points to node `B` because `B` has a smaller $f(n)$ score than `C`, so the computer will open `B` next. *(This is a good basic tree to draw in your VTU exam when explaining how $f(n)$ picks the next node).*



#### 5. Simple Example (From PPT Slide 6)

Suppose you want to drive from **Arad** to **Bucharest** on a map of Romania.

* Here, the heuristic clue is the **straight-line distance ($h_{SLD}$)** from any city to Bucharest.


* For example, $h_{SLD}(\text{Arad}) = 366$ and $h_{SLD}(\text{Bucharest}) = 0$.


* You cannot find this straight-line distance just by looking at road lengths. It is an extra hint that tells the computer which city is closer to Bucharest.



#### 6. Exam Perspective

* In VTU exams, you often get a 2-mark or 4-mark question asking: *"Define Heuristic Function and Evaluation Function."*
* Write the clear meaning of $h(n)$ and $f(n)$, mention that the lowest $f(n)$ node is expanded first, and write the rule that **$h(n) = 0$ for a goal node**.



---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 0 / 5
* **Current Topic:** 3.1 Heuristic Functions (50% complete — Basics done; 8-puzzle heuristics $h_1$ & $h_2$ left)
* **Remaining Topics:** 4 (3.2, 3.3, 3.4, 3.5)
* **Overall Module Completion:** **10%**

Type **NEXT** when you are ready to learn the second half of **3.1 Heuristic Functions** (the 8-puzzle examples $h_1$ and $h_2$).

Got it! I will never tell you to open the PPT. I will draw every single diagram and write out every calculation step by step right here.

---

### 📖 Topic 3.1: Heuristic Functions (Part 2 of 2 — 8-Puzzle Heuristics)

#### 1. Simple Meaning

When solving a sliding tile puzzle (the **8-puzzle**), there are thousands of possible moves. To reach the goal fast without checking every move, we use two simple counting tricks ($h_1$ and $h_2$) to guess how close the board is to the goal.

#### 2. Technical Meaning

* **Admissible Heuristic:** A heuristic function that **never overestimates** (never guesses higher than) the true cost to reach the goal.


* **$h_1$ (Misplaced Tiles):** The total number of tiles that are not in their correct goal spot.


* **$h_2$ (Manhattan Distance / City Block Distance):** The sum of horizontal and vertical steps each tile must move to reach its goal spot.



#### 3. Detailed Explanation

* **Why we need heuristics in the 8-puzzle:**
* A random 8-puzzle takes about **22 steps** to solve.


* The **branching factor** (number of possible moves from a state) is about **3** (4 moves if the blank space is in the middle, 2 moves if in a corner, 3 moves if along an edge).


* A blind search to depth 22 checks about $3^{22} \approx 3.1 \times 10^{10}$ states (or 181,440 distinct states).


* Therefore, we need a good heuristic function that never overestimates the steps to the goal.




* **Why $h_1$ is admissible:** Any tile that is in the wrong place must be moved at least once.


* **Why $h_2$ is admissible:** Tiles cannot move diagonally. Every move can only bring one tile one step closer to its goal spot.



#### 4. Diagrams & Step-by-Step Working (From PPT Slides 24 & 26)

Here are the **Start State** and **Goal State** grids (the empty box `[ ]` is the blank space):

```text
   START STATE               GOAL STATE
+-----+-----+-----+       +-----+-----+-----+
|  7  |  2  |  4  |       |     |  1  |  2  |
+-----+-----+-----+       +-----+-----+-----+
|  5  |     |  6  |       |  3  |  4  |  5  |
+-----+-----+-----+       +-----+-----+-----+
|  8  |  3  |  1  |       |  6  |  7  |  8  |
+-----+-----+-----+       +-----+-----+-----+

```

* **Diagram Explanation:** The left grid shows the initial arrangement of numbered tiles `1` to `8` with the blank space in the center. The right grid shows the target goal arrangement where the blank space is in the top-left corner and numbers `1` to `8` are arranged in order. *(In VTU exams, always draw these 3x3 grids neatly to show how $h_1$ and $h_2$ are calculated).*



---

**Step-by-Step Calculation 1: Finding $h_1$ (Number of Misplaced Tiles)**
Compare each tile (1 to 8) in the **Start State** with its position in the **Goal State** (we do not count the blank space):

* Is tile **1** in its goal spot? No (it is at bottom-right instead of top-middle). -> **1**
* Is tile **2** in its goal spot? No (it is at top-middle instead of top-right). -> **1**
* Is tile **3** in its goal spot? No (it is at bottom-middle instead of middle-left). -> **1**
* Is tile **4** in its goal spot? No (it is at top-right instead of center). -> **1**
* Is tile **5** in its goal spot? No (it is at middle-left instead of middle-right). -> **1**
* Is tile **6** in its goal spot? No (it is at middle-right instead of bottom-left). -> **1**
* Is tile **7** in its goal spot? No (it is at top-left instead of bottom-middle). -> **1**
* Is tile **8** in its goal spot? No (it is at bottom-left instead of bottom-right). -> **1**

$$h_1 = 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = 8$$

---

**Step-by-Step Calculation 2: Finding $h_2$ (Manhattan Distance)**
Count how many horizontal (left/right) and vertical (up/down) steps each tile needs to reach its goal box:

* **Tile 1:** Moves 2 steps up + 1 step left = **3**
* **Tile 2:** Moves 0 steps up/down + 1 step right = **1**
* **Tile 3:** Moves 1 step up + 1 step left = **2**
* **Tile 4:** Moves 1 step down + 1 step left = **2**
* **Tile 5:** Moves 0 steps up/down + 2 steps right = **2**
* **Tile 6:** Moves 1 step down + 2 steps left = **3**
* **Tile 7:** Moves 2 steps down + 1 step right = **3**
* **Tile 8:** Moves 0 steps up/down + 2 steps right = **2**

$$h_2 = 3 + 1 + 2 + 2 + 2 + 3 + 3 + 2 = 18$$



#### 5. Exam Perspective

* VTU exams frequently ask: *"Explain heuristic functions with the 8-puzzle problem"* or give you a 3x3 puzzle grid and ask you to calculate $h_1$ and $h_2$.
* Always write the individual count for every single tile (1 through 8) before adding them up, just as shown above.

---

### 🎉 End of Topic 3.1: Heuristic Functions

#### 🗣️ HINGLISH SUMMARY

Dekho bhai, blind search (jaise BFS ya Uniform Cost Search) bina kisi hint ke saare raaste check karta hai, jisme bahut time lagta hai. Isliye hum **Heuristic Search (Informed Search)** use karte hain. Isme hum computer ko ek extra clue dete hain jisko **Heuristic Function $h(n)$** bolte hain. $h(n)$ bas ek smart guess hai ki current node $n$ se goal tak pahunchne mein kitna cost lagega. Iske do strict rules hain: $h(n)$ kabhi negative nahi ho sakta ($h(n) \ge 0$), aur agar tum goal par pahunch gaye ho toh $h(n) = 0$ hoga. Computer nodes ko **Evaluation Function $f(n)$** ke basis par priority queue mein lagata hai, aur jis node ka $f(n)$ sabse kam hota hai, usko sabse pehle open karta hai. 8-puzzle problem mein hum do famous admissible heuristics use karte hain (jo kabhi true cost se zyada guess nahi karte): pehla **$h_1$** (kitni tiles galat jagah par hain) aur doosra **$h_2$** ya **Manhattan Distance** (har tile ko apni sahi jagah jaane ke liye kitne horizontal aur vertical steps chalne padenge, unka total sum).

---

#### 📝 8-MARK EXAM QUESTION

**Question:** Define Heuristic Search, Evaluation Function $f(n)$, and Heuristic Function $h(n)$. Explain the two commonly used heuristic functions ($h_1$ and $h_2$) for solving the 8-puzzle problem with a neat diagram and step-by-step calculation. (8 Marks)

---

#### ✍️ COMPLETE 8-MARK ANSWER

**1. Heuristic (Informed) Search:**
Heuristic search is a search strategy that uses additional problem-specific knowledge beyond the basic problem definition to find solutions efficiently.

**2. Evaluation Function $f(n)$:**

* A node is selected for expansion based on an evaluation function, $f(n)$.


* It is constructed as a cost estimate, so the node with the **lowest** $f(n)$ value is expanded first.


* Its implementation is identical to Uniform-Cost Search, except $f$ is used instead of $g$ to order the priority queue.



**3. Heuristic Function $h(n)$:**

* Most best-first algorithms include a heuristic function $h(n)$ as a component of $f(n)$.


* $h(n)$ is defined as the **estimated cost of the cheapest path from the state at node $n$ to a goal state**.


* **Properties of $h(n)$:**
* It is an arbitrary, **non-negative** ($h(n) \ge 0$), problem-specific function.


* **Goal Constraint:** If $n$ is a goal node, then **$h(n) = 0$**.





**4. Heuristics for the 8-Puzzle Problem:**
For a randomly generated 8-puzzle, the average solution cost is about 22 steps and the branching factor is about 3 (4 moves when the blank is in the middle, 2 in a corner, and 3 along an edge). An exhaustive search checks about $3^{22} \approx 3.1 \times 10^{10}$ states. Thus, we use **admissible heuristics** (heuristics that never overestimate the true steps to the goal).

Consider the following Start State and Goal State:

```text
   START STATE               GOAL STATE
+-----+-----+-----+       +-----+-----+-----+
|  7  |  2  |  4  |       |     |  1  |  2  |
+-----+-----+-----+       +-----+-----+-----+
|  5  |     |  6  |       |  3  |  4  |  5  |
+-----+-----+-----+       +-----+-----+-----+
|  8  |  3  |  1  |       |  6  |  7  |  8  |
+-----+-----+-----+       +-----+-----+-----+

```

(Diagram shows the initial state and target goal state of the 8-puzzle).

Two commonly used heuristics are:

* **$h_1$ = The number of misplaced tiles:**
* Any tile out of place must be moved at least once, so $h_1$ is admissible.


* In the given Start State, all 8 tiles (1, 2, 3, 4, 5, 6, 7, 8) are out of their goal positions.


* Therefore, **$h_1 = 8$**.




* **$h_2$ = The sum of the distances of the tiles from their goal positions (Manhattan / City Block Distance):**
* Tiles cannot move diagonally, so we add the horizontal and vertical distances for each tile.


* Since any move only brings one tile one step closer to the goal, $h_2$ is admissible.


* Calculating individual distances for tiles 1 to 8 from Start State to Goal State:


* Tile 1: $2 + 1 = 3$
* Tile 2: $0 + 1 = 1$
* Tile 3: $1 + 1 = 2$
* Tile 4: $1 + 1 = 2$
* Tile 5: $0 + 2 = 2$
* Tile 6: $1 + 2 = 3$
* Tile 7: $2 + 1 = 3$
* Tile 8: $0 + 2 = 2$


* Total: **$h_2 = 3 + 1 + 2 + 2 + 2 + 3 + 3 + 2 = 18$**.





---

#### 🧠 MEMORY TRICK

* **$h(n)$ = "H" for Hint:** Goal par pahunch gaye toh Hint = **0** ($h(\text{goal}) = 0$).
* **$h_1$ vs $h_2$:**
* **$h_1$ = 1 check per tile** (Bas dekho galat jagah hai ya nahi — Misplaced tiles).
* **$h_2$ = 2 directions** (Horizontal + Vertical steps — Manhattan distance).



---

#### ⚡ QUICK REVISION

* **$h(n)$:** Estimated cost of cheapest path from node $n$ to goal; $h(n) \ge 0$; $h(\text{goal}) = 0$.


* **$f(n)$:** Evaluation function; node with **lowest** $f(n)$ is expanded first.


* **Admissible Heuristic:** Never overestimates the true cost to the goal.


* **8-Puzzle Stats:** Avg depth = 22, branching factor = 3.


* **$h_1$:** Number of misplaced tiles.


* **$h_2$:** Manhattan distance (city block distance) = sum of horizontal + vertical distances.



---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 1 / 5 (3.1 Heuristic Functions ✅)
* **Current Topic:** Ready to start **3.2 Greedy Best First Search**
* **Remaining Topics:** 4 (3.2, 3.3, 3.4, 3.5)
* **Overall Module Completion:** **20%**

Type **NEXT** when you are ready to start **Topic 3.2: Greedy Best First Search**!

### 📖 Topic 3.2: Greedy Best First Search (Part 1 of 3 — Concept, UCS vs. GBFS, and Romania Map Example)

#### 1. Simple Meaning

**Greedy Best-First Search (GBFS)** always picks the move that looks closest to the goal right now. It does not care how much distance it has already traveled. It only looks ahead at the guessed remaining distance to the goal.

#### 2. Technical Meaning

* **Greedy Best-First Search:** A search algorithm that tries to expand the node that is closest to the goal, hoping this will lead to a solution quickly.


* **Evaluation Function Formula:**

$$f(n) = h(n)$$



Here, $f(n)$ is the evaluation score and $h(n)$ is the heuristic value (guessed cost from node $n$ to the goal).



#### 3. Detailed Explanation: Uniform-Cost Search vs. Greedy Best-First Search

Your PPT compares **Uniform-Cost Search (UCS)** and **Greedy Best-First Search (GBFS)** using this example:

* **Given:** Node `A` has child nodes `B`, `C`, and `D` with costs `(10, 5, 7)`. After expanding `C`, we see nodes `E`, `F`, and `G` with costs `(40, 50, 60)`.



```text
               ( A )
             /   |   \
         10 /    | 5  \ 7
           v     v     v
         (B)    (C)    (D)
               / | \
           40 /  |  \ 60
             v   v50 v
           (E)  (F)  (G)

```

* **What this diagram shows:** Starting from root `A`, we have branches to `B` (cost 10), `C` (cost 5), and `D` (cost 7). Expanding `C` gives child nodes `E` (cost 40), `F` (cost 50), and `G` (cost 60).



**Which node is chosen next and why?**

* **In Uniform-Cost Search (UCS):**
* Nodes in the queue are expanded based on **minimum path cost** ($g(n)$).


* After expanding `C` (cost 5), the unexpanded nodes in the queue are `D` (7), `B` (10), `E` (40), `F` (50), and `G` (60).


* **Chosen node:** **`D`** (because 7 is the smallest cost).


* **Intuition:** UCS checks how far you are going from the **start node**. It keeps you closer to the start node.




* **In Greedy Best-First Search (GBFS):**
* Nodes in the queue are expanded based on the **minimum heuristic value $h(n)$**.


* If those numbers represent $h(n)$ values, the unexpanded nodes in the queue have $h$-values `D` (7), `B` (10), `E` (40), `F` (50), `G` (60).
* **Chosen node:** **`D`** (because 7 is the smallest $h(n)$ value).


* **Intuition:** GBFS checks how far you are from the **goal node**. It keeps you closer to the goal state.





---

#### 4. Step-by-Step Example: Route-Finding in Romania (From PPT Slides 6–10)

* **Initial State:** `Arad`


* **Goal State:** `Bucharest`


* **Heuristic Used:** Straight-line distance to Bucharest ($h_{SLD}$):


* `Arad = 366`, `Sibiu = 253`, `Timisoara = 329`, `Zerind = 374`, `Fagaras = 176`, `Oradea = 380`, `Rimnicu Vilcea = 193`, `Bucharest = 0`.





Let us trace every stage of the search tree step by step:

**Stage (a): Initial State**

```text
   --> ( Arad )
         366

```

* **Diagram Explanation:** The search begins at the initial state `Arad` with $h(\text{Arad}) = 366$. The arrow shows `Arad` is selected to expand.



**Stage (b): After expanding Arad**

```text
                  ( Arad )
                 /    |    \
                /     |     \
       --> ( Sibiu ) (Timisoara) (Zerind)
              253        329        374

```

* **Diagram Explanation:** Expanding `Arad` opens three neighbor cities: `Sibiu` (253), `Timisoara` (329), and `Zerind` (374). `Sibiu` has the lowest $h$-value (`253`), so the arrow selects `Sibiu` next.



**Stage (c): After expanding Sibiu**

```text
                       ( Arad )
                     /    |     \
                    /     |      \
               ( Sibiu ) (Timisoara) (Zerind)
              /  |   |  \    329        374
             /   |   |   \
        (Arad) -->(Fagaras) (Oradea) (Rimnicu Vilcea)
         366        176       380          193

```

* **Diagram Explanation:** Expanding `Sibiu` adds four nodes: `Arad` (366), `Fagaras` (176), `Oradea` (380), and `Rimnicu Vilcea` (193). Among all unexpanded nodes in the tree, `Fagaras` has the lowest $h$-value (`176`), so `Fagaras` is selected next.



**Stage (d): After expanding Fagaras**

```text
                       ( Arad )
                     /    |     \
                    /     |      \
               ( Sibiu ) (Timisoara) (Zerind)
              /  |   |  \    329        374
             /   |   |   \
        (Arad) (Fagaras) (Oradea) (Rimnicu Vilcea)
         366     /    \     380          193
                /      \
           (Sibiu) -->(Bucharest)
             253           0

```

* **Diagram Explanation:** Expanding `Fagaras` opens `Sibiu` (253) and `Bucharest` (0). `Bucharest` has the lowest $h$-value (`0`) and matches our goal state, so the search stops here.



**Final Solution Path:** `Arad -> Sibiu -> Fagaras -> Bucharest`.

* **Why is it called "Greedy"?**
The road path found through `Fagaras` is actually longer in real road distance than going through `Rimnicu Vilcea` and `Pitesti`. This happens because at every step, the algorithm greedily picks the city that looks closest to the goal without checking actual road costs.



#### 5. Exam Perspective

* In VTU exams, you may be asked to differentiate between **Uniform-Cost Search and Greedy Best-First Search**, or trace the **Romania map search tree** using $h_{SLD}$. Always draw each stage of the tree cleanly and circle or point an arrow to the node with the smallest $h(n)$ at every step.

---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 1 / 5 (3.1 Heuristic Functions ✅)
* **Current Topic:** 3.2 Greedy Best First Search (33% complete — Concept, UCS vs. GBFS & Romania example done; 2 Graph numerical problems left)
* **Remaining Topics:** 4 (3.2, 3.3, 3.4, 3.5)
* **Overall Module Completion:** **27%**

Type **NEXT** to solve the two graph problems for **Greedy Best First Search** step by step!

### 📖 Topic 3.2: Greedy Best First Search (Part 1 of 3 — Concept, UCS vs. GBFS, and Romania Map Example)

#### 1. Simple Meaning

**Greedy Best-First Search (GBFS)** always picks the move that looks closest to the goal right now. It does not care how much distance it has already traveled. It only looks ahead at the guessed remaining distance to the goal.

#### 2. Technical Meaning

* **Greedy Best-First Search:** A search algorithm that tries to expand the node that is closest to the goal, hoping this will lead to a solution quickly.


* **Evaluation Function Formula:**

$$f(n) = h(n)$$



Here, $f(n)$ is the evaluation score and $h(n)$ is the heuristic value (guessed cost from node $n$ to the goal).



#### 3. Detailed Explanation: Uniform-Cost Search vs. Greedy Best-First Search

Your PPT compares **Uniform-Cost Search (UCS)** and **Greedy Best-First Search (GBFS)** using this example:

* **Given:** Node `A` has child nodes `B`, `C`, and `D` with costs `(10, 5, 7)`. After expanding `C`, we see nodes `E`, `F`, and `G` with costs `(40, 50, 60)`.



```text
               ( A )
             /   |   \
         10 /    | 5  \ 7
           v     v     v
         (B)    (C)    (D)
               / | \
           40 /  |  \ 60
             v   v50 v
           (E)  (F)  (G)

```

* **What this diagram shows:** Starting from root `A`, we have branches to `B` (cost 10), `C` (cost 5), and `D` (cost 7). Expanding `C` gives child nodes `E` (cost 40), `F` (cost 50), and `G` (cost 60).



**Which node is chosen next and why?**

* **In Uniform-Cost Search (UCS):**
* Nodes in the queue are expanded based on **minimum path cost** ($g(n)$).


* After expanding `C` (cost 5), the unexpanded nodes in the queue are `D` (7), `B` (10), `E` (40), `F` (50), and `G` (60).


* **Chosen node:** **`D`** (because 7 is the smallest cost).


* **Intuition:** UCS checks how far you are going from the **start node**. It keeps you closer to the start node.




* **In Greedy Best-First Search (GBFS):**
* Nodes in the queue are expanded based on the **minimum heuristic value $h(n)$**.


* If those numbers represent $h(n)$ values, the unexpanded nodes in the queue have $h$-values `D` (7), `B` (10), `E` (40), `F` (50), `G` (60).
* **Chosen node:** **`D`** (because 7 is the smallest $h(n)$ value).


* **Intuition:** GBFS checks how far you are from the **goal node**. It keeps you closer to the goal state.





---

#### 4. Step-by-Step Example: Route-Finding in Romania (From PPT Slides 6–10)

* **Initial State:** `Arad`


* **Goal State:** `Bucharest`


* **Heuristic Used:** Straight-line distance to Bucharest ($h_{SLD}$):


* `Arad = 366`, `Sibiu = 253`, `Timisoara = 329`, `Zerind = 374`, `Fagaras = 176`, `Oradea = 380`, `Rimnicu Vilcea = 193`, `Bucharest = 0`.





Let us trace every stage of the search tree step by step:

**Stage (a): Initial State**

```text
   --> ( Arad )
         366

```

* **Diagram Explanation:** The search begins at the initial state `Arad` with $h(\text{Arad}) = 366$. The arrow shows `Arad` is selected to expand.



**Stage (b): After expanding Arad**

```text
                  ( Arad )
                 /    |    \
                /     |     \
       --> ( Sibiu ) (Timisoara) (Zerind)
              253        329        374

```

* **Diagram Explanation:** Expanding `Arad` opens three neighbor cities: `Sibiu` (253), `Timisoara` (329), and `Zerind` (374). `Sibiu` has the lowest $h$-value (`253`), so the arrow selects `Sibiu` next.



**Stage (c): After expanding Sibiu**

```text
                       ( Arad )
                     /    |     \
                    /     |      \
               ( Sibiu ) (Timisoara) (Zerind)
              /  |   |  \    329        374
             /   |   |   \
        (Arad) -->(Fagaras) (Oradea) (Rimnicu Vilcea)
         366        176       380          193

```

* **Diagram Explanation:** Expanding `Sibiu` adds four nodes: `Arad` (366), `Fagaras` (176), `Oradea` (380), and `Rimnicu Vilcea` (193). Among all unexpanded nodes in the tree, `Fagaras` has the lowest $h$-value (`176`), so `Fagaras` is selected next.



**Stage (d): After expanding Fagaras**

```text
                       ( Arad )
                     /    |     \
                    /     |      \
               ( Sibiu ) (Timisoara) (Zerind)
              /  |   |  \    329        374
             /   |   |   \
        (Arad) (Fagaras) (Oradea) (Rimnicu Vilcea)
         366     /    \     380          193
                /      \
           (Sibiu) -->(Bucharest)
             253           0

```

* **Diagram Explanation:** Expanding `Fagaras` opens `Sibiu` (253) and `Bucharest` (0). `Bucharest` has the lowest $h$-value (`0`) and matches our goal state, so the search stops here.



**Final Solution Path:** `Arad -> Sibiu -> Fagaras -> Bucharest`.

* **Why is it called "Greedy"?**
The road path found through `Fagaras` is actually longer in real road distance than going through `Rimnicu Vilcea` and `Pitesti`. This happens because at every step, the algorithm greedily picks the city that looks closest to the goal without checking actual road costs.



#### 5. Exam Perspective

* In VTU exams, you may be asked to differentiate between **Uniform-Cost Search and Greedy Best-First Search**, or trace the **Romania map search tree** using $h_{SLD}$. Always draw each stage of the tree cleanly and circle or point an arrow to the node with the smallest $h(n)$ at every step.

---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 1 / 5 (3.1 Heuristic Functions ✅)
* **Current Topic:** 3.2 Greedy Best First Search (33% complete — Concept, UCS vs. GBFS & Romania example done; 2 Graph numerical problems left)
* **Remaining Topics:** 4 (3.2, 3.3, 3.4, 3.5)
* **Overall Module Completion:** **27%**

Type **NEXT** to solve the two graph problems for **Greedy Best First Search** step by step!

### 📖 Topic 3.2: Greedy Best First Search (Part 2 of 2 — Numerical Graph Problems)

Let us solve both graph problems from your PPT step by step using very easy English.

---

### 🧮 Problem 1: Graph Search from Start `A` to Goal `G` (From PPT Slides 11–14)

#### 1. Given Problem Graph

* **Initial State (Start):** `A`
* **Goal State:** `G`
* **Evaluation Formula:** $f(n) = h(n)$
* **Heuristic values $h(n)$:** `A = 40`, `D = 35`, `C = 25`, `B = 32`, `F = 17`, `E = 19`, `H = 10`, `G = 0`.



```text
               (D) h=35 -------- (F) h=17
              /                 /        \
             /                 /          \
  Start -> (A) h=40 --- (C) h=25           (G) h=0 <- Goal
             \                 \          /
              \                 \        /
               (B) h=32 -------- (E) h=19 --- (H) h=10

```

* **Diagram Explanation:** This undirected graph shows nodes `A` through `G` with their heuristic values $h(n)$ written beside each node. We must travel from Start node `A` (`h=40`) to Goal node `G` (`h=0`).



---

#### 2. Step-by-Step Solution

**Step 1: Start at Node `A` and check its neighbors**

* From `A`, we can go to three neighbor nodes: `B`, `D`, and `C`.


* Calculate $f(n) = h(n)$ for each neighbor:
* $f(B) = h(B) = 32$
* $f(D) = h(D) = 35$
* $f(C) = h(C) = 25$




* **Why we select `C`:** Comparing `32`, `35`, and `25`, node **`C`** has the smallest value (`25`). So, we move from `A` to `C` (`A -> C`).



```text
               (D) 35 ---------- (F) 17
              /                 /      \
             /                 /        \
  Start -> (A) 40 ====> (C) 25           (G) 0 <- Goal
             \                 \        /
              \                 \      /
               (B) 32 ---------- (E) 19 --- (H) 10

```

* **Diagram Explanation:** The double arrow (`====>`) shows the first step chosen from `A` to `C` because `C` has the lowest $f(n) = 25$ among `A`'s neighbors.



---

**Step 2: Expand Node `C` and check its unvisited neighbors**

* From `C`, we can go to `F` and `E`.


* Calculate $f(n) = h(n)$ for these new neighbors:
* $f(F) = h(F) = 17$
* $f(E) = h(E) = 19$




* **Why we select `F`:** Comparing all unexpanded nodes (`B=32`, `D=35`, `F=17`, `E=19`), node **`F`** has the smallest value (`17`). So, we move from `C` to `F` (`C -> F`).



```text
               (D) 35 ---------- (F) 17
              /                 //     \
             /                 //       \
  Start -> (A) 40 ====> (C) 25           (G) 0 <- Goal
             \                 \        /
              \                 \      /
               (B) 32 ---------- (E) 19 --- (H) 10

```

* **Diagram Explanation:** The double line (`//`) from `C` to `F` shows that `F` (`f=17`) is expanded next over `E` (`f=19`) and the earlier nodes.



---

**Step 3: Expand Node `F` and check its neighbors**

* From `F`, we can go to `D` and `G`.


* Calculate $f(n) = h(n)$ for these neighbors:
* $f(D) = h(D) = 35$
* $f(G) = h(G) = 0$




* **Why we select `G`:** Comparing `35` and `0`, node **`G`** has the smallest value (`0`). Since `G` is our Goal State, the search stops here.



```text
               (D) 35 ---------- (F) 17
              /                 //     \\
             /                 //       \\
  Start -> (A) 40 ====> (C) 25           (G) 0 <- Goal
             \                 \        /
              \                 \      /
               (B) 32 ---------- (E) 19 --- (H) 10

```

* **Diagram Explanation:** The double line (`\\`) from `F` to `G` shows the final move reaching Goal node `G` (`f=0`).



#### 3. Complete Final Answer (Problem 1)

* **Final Path:** **`A -> C -> F -> G`**



---

---

### 🧮 Problem 2: Directed Graph Search from Start `P` to Goal `S` (From PPT Slides 15–17)

(Note: This is the exact problem and teacher's solving method shown in your PPT! Notice how the edge weights like 4, 3, 5 are **ignored** because Greedy Best-First Search only uses $f(n) = h(n)$.)

#### 1. Given Problem Graph

* **Initial State (Start):** `P` (`h = 10`)
* **Goal State:** `S` (`h = 0`)
* **Evaluation Formula:** $f(n) = h(n)$
* **Heuristic values $h(n)$ (written inside each node):** `P=10`, `A=11`, `C=6`, `R=8`, `M=9`, `U=4`, `E=3`, `L=9`, `N=6`, `S=0`.



```text
                Start -> [P | h=10] -------4-------> [R | h=8]
                         /        \                  ^       \
                        4          4                /         5
                       v            v              2           v
                [A | h=11]        [C | h=6] ------/        [E | h=3]
                    |              /     \                  /     \
                    3             6       3                5       1
                    v            v         v              v         v
                [M | h=9] <-----/        [U | h=4] <-----/    [S | h=0] <- Goal
                    |  \                  /     \                 ^
                    1   \-------5------->/       5               /
                    v                             v             6
                [L | h=9] -------2-------> [N | h=6] ----------/

```

* **Diagram Explanation:** This directed graph shows nodes `P` to `S` with arrows showing allowed directions, edge numbers showing road costs (which GBFS ignores), and `h=...` showing the heuristic value of each node.



---

#### 2. Step-by-Step Solution (Following Teacher's Exact Notation from Slide 16)

**1st Step: Start at `P` and explore its outgoing paths**

* From `P`, arrows point to `A`, `C`, and `R` (`P -> A`, `P -> C`, `P -> R`).


* Calculate $f(n) = h(n)$ for each child node:
* $f(A) = h(A) = 11$
* $f(C) = h(C) = 6$  $\checkmark$ *(least / $f(C)$ minimum)*
* $f(R) = h(R) = 8$




* **Why we select `C`:** Between `11`, `6`, and `8`, **`C`** has the minimum value (`6`).



```text
   Search Tree (Step 1):
              [P]
            /  |  \
           /   |   \
        [A]  >[C]<  [R]
       f=11   f=6   f=8

```

* **Diagram Explanation:** From root `P`, three branches open to `A` (11), `C` (6), and `R` (8). Node `C` is marked (`> <`) because it has the minimum $f$-value (`6`).



---

**2nd Step: Explore `C**`

* From `C`, arrows point to `M`, `U`, and `R` (`C -> M`, `C -> U`, `C -> R`).


* Calculate $f(n) = h(n)$ for these nodes:
* $f(M) = h(M) = 9$
* $f(U) = h(U) = 4$  $\checkmark$ *(least / $f(U)$ minimum)*
* $f(R) = h(R) = 8$




* **Why we select `U`:** Comparing all open nodes (`A=11`, `R=8`, `M=9`, `U=4`), **`U`** has the minimum value (`4`).



```text
   Search Tree (Step 2):
              [P]
            /  |  \
           /   |   \
        [A]   [C]   [R]
       f=11  / | \  f=8
            /  |  \
         [M] >[U]< [R]
         f=9  f=4  f=8

```

* **Diagram Explanation:** Expanding `C` opens `M` (9), `U` (4), and `R` (8). Node `U` is selected next because `4` is the lowest value in the entire tree.



---

**3rd Step: Expand `U**`

* From `U`, arrows point to `N` and `S` (`U -> N`, `U -> S`).


* Calculate $f(n) = h(n)$:
* $f(N) = h(N) = 6$
* $f(S) = h(S) = 0$  $\checkmark$ *(least / $f(S)$ minimum)*




* **Why we select `S`:** **`S`** has the minimum value (`0`) and is our Goal State. We stop the search here.



```text
   Search Tree (Step 3):
              [P]
            /  |  \
           /   |   \
        [A]   [C]   [R]
       f=11  / | \  f=8
            /  |  \
         [M]  [U]  [R]
         f=9  / \  f=8
             /   \
           [N]  >[S]< (GOAL)
           f=6   f=0

```

* **Diagram Explanation:** Expanding `U` opens `N` (6) and `S` (0). Node `S` (`f=0`) is the goal state, completing the search.



#### 3. Complete Final Answer (Problem 2)

* **Final Path:** **`P -> C -> U -> S`**



---

### 🎉 End of Topic 3.2: Greedy Best First Search

#### 🗣️ HINGLISH SUMMARY

Dekho bhai, **Greedy Best-First Search (GBFS)** ek aisa smart search hai jo har step par bas yeh dekhta hai ki **goal ke sabse kareeb kaunsa node hai**. Iska evaluation formula bahut simple hai: **$f(n) = h(n)$**. Matlab yeh peeche ka actual path cost ($g(n)$) bilkul ignore karta hai—chahe edges par kitne bhi numbers likhe hon, GBFS unhe nahi dekhta, sirf node ka $h(n)$ value check karta hai. Uniform-Cost Search (UCS) aur GBFS mein yahi main difference hai: UCS minimum path cost $g(n)$ dekh kar tumhe start node ke paas rakhta hai, jabki GBFS minimum heuristic $h(n)$ dekh kar tumhe goal node ke paas le jaata hai. Romania map mein Arad se Bucharest jaate waqt GBFS ne `Arad -> Sibiu -> Fagaras -> Bucharest` chuna kyunki har step par usne sabse chhota $h_{SLD}$ value pick kiya. Isliye isko "Greedy" (laalchi) kehte hain, kyunki yeh bina total road distance soche turant goal ke paas bhaagta hai.

---

#### 📝 8-MARK EXAM QUESTION

**Question:** Explain Greedy Best-First Search with its evaluation function. Differentiate between Uniform-Cost Search and Greedy Best-First Search. Trace the Greedy Best-First Search algorithm on the Romania map problem from Arad to Bucharest using straight-line distance ($h_{SLD}$). (8 Marks)

---

#### ✍️ COMPLETE 8-MARK ANSWER

**1. Greedy Best-First Search (GBFS):**

* Greedy Best-First Search is an informed search strategy that tries to expand the node that is closest to the goal, on the grounds that this is likely to lead to a solution quickly.


* It evaluates nodes by using just the heuristic function:



$$f(n) = h(n)$$



where $h(n)$ is the estimated cost of the cheapest path from node $n$ to the goal.


* At each step, it expands the node in the queue with the **lowest $h(n)$** value.



**2. Uniform-Cost Search vs. Greedy Best-First Search:**

| Feature | Uniform-Cost Search (UCS) | Greedy Best-First Search (GBFS) |
| --- | --- | --- |
| **Evaluation Criteria** | Expands nodes based on minimum path cost $g(n)$ in the queue. | Expands nodes based on minimum heuristic value $h(n)$ in the queue. |
| **Core Intuition** | Checks how far you are going from the **starting node** (path cost increases). | Checks how far you are from the **goal node**. |
| **Behavior** | Keeps the search closer to the **starting node**. | Keeps the search closer to the **goal state**. |

**3. Romania Route-Finding Example (Arad to Bucharest):**

* **Initial State:** Arad


* **Goal State:** Bucharest


* **Heuristic ($h_{SLD}$):** Straight-line distances to Bucharest: Arad = 366, Sibiu = 253, Timisoara = 329, Zerind = 374, Fagaras = 176, Oradea = 380, Rimnicu Vilcea = 193, Bucharest = 0.



**Step-by-Step Search Stages:**

* **(a) Initial State:** Start with Arad ($h = 366$).



```text
   --> (Arad: 366)

```

* **(b) After expanding Arad:** Children are Sibiu (253), Timisoara (329), and Zerind (374). Sibiu has the lowest $h$-value (`253`), so Sibiu is selected.



```text
              (Arad: 366)
             /     |     \
   -->(Sibiu: 253) (Timisoara: 329) (Zerind: 374)

```

* **(c) After expanding Sibiu:** Children are Arad (366), Fagaras (176), Oradea (380), and Rimnicu Vilcea (193). Fagaras has the lowest $h$-value (`176`), so Fagaras is selected.



```text
                     (Arad: 366)
                    /     |     \
             (Sibiu: 253) (Timisoara: 329) (Zerind: 374)
            /    |     |     \
    (Arad:366) -->(Fagaras:176) (Oradea:380) (Rimnicu Vilcea:193)

```

* **(d) After expanding Fagaras:** Children are Sibiu (253) and Bucharest (0). Bucharest has $h = 0$ and matches the goal state, so the search terminates.



```text
                     (Arad: 366)
                    /     |     \
             (Sibiu: 253) (Timisoara: 329) (Zerind: 374)
            /    |     |     \
    (Arad:366) (Fagaras:176) (Oradea:380) (Rimnicu Vilcea:193)
                /      \
         (Sibiu:253) -->(Bucharest:0)

```

(Diagram shows the four stages of Greedy Best-First Search reaching Bucharest via Sibiu and Fagaras).

* **Final Path:** `Arad -> Sibiu -> Fagaras -> Bucharest`.



---

#### 🧠 MEMORY TRICK

* **G**reedy = **G**oal-only! ($f(n) = h(n)$). It ignores past cost $g(n)$ and greedily jumps toward the smallest $h(n)$.
* **UCS vs GBFS:** **U**CS hugs the **U**ser/Start ($g(n)$); **G**BFS grabs the **G**oal ($h(n)$).

---

#### ⚡ QUICK REVISION

* **Formula:** $f(n) = h(n)$.


* **Selection Rule:** Always expand the unvisited node in the queue with the **lowest $h(n)$**.


* **Edge Weights:** Completely ignored during node selection.


* **Why "Greedy"?** At every step it tries to get as close to the goal as possible without considering actual path cost.



---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 2 / 5 (3.1 Heuristic Functions ✅, 3.2 Greedy Best First Search ✅)
* **Current Topic:** Ready to start **3.3 A* Algorithm**
* **Remaining Topics:** 3 (3.3, 3.4, 3.5)
* **Overall Module Completion:** **40%**

Type **NEXT** when you are ready to start **Topic 3.3: A* Algorithm**!
### 📖 Topic 3.3: A* Algorithm (Part 1 of 3 — Concept & Romania Map Example)

#### 1. Simple Meaning

**A\* (A-Star) Search** is the smartest and most popular path-finding method. Unlike Greedy Search (which only looks forward), A* looks at **both** the distance already traveled and the guessed distance left to the goal. Because it checks both, it always finds the shortest, cheapest path.

#### 2. Technical Meaning

* **A* Search Algorithm:** An informed best-first search algorithm used to find the optimal (cheapest) path from the initial state to the goal state.
* **Evaluation Function Formula:**

$$f(n) = g(n) + h(n)$$


* **Symbols Explained:**
* **$g(n)$:** The actual path cost from the initial (start) state to the current node $n$.
* **$h(n)$:** The estimated (guessed) cost from the state at node $n$ to a goal state.
* **$f(n)$:** The estimated total cost of the cheapest solution passing through node $n$.





#### 3. Detailed Explanation

* **How A* works:**
* The algorithm is identical to **Uniform-Cost Search**, except that A* orders the priority queue using **$g(n) + h(n)$** instead of just $g(n)$.
* At every step, A* expands the node with the **lowest $f(n)$** value.
* Because $h(n)$ is admissible (never overestimates), A* **always gives the optimal solution**.




* **A\* vs. AO\* (Important Note from PPT Slide 31):**
* **A*:** Always gives an optimal solution.
* **AO*:** Does not guarantee an optimal solution because it does not explore all paths once it gets a solution.





---

#### 4. Step-by-Step Example: Route-Finding in Romania (From PPT Slides 19–23)

* **Initial State:** `Arad`
* **Goal State:** `Bucharest`
* **Road Costs $g(n)$ (between connected cities):**
* `Arad` to `Sibiu` = `140`, `Arad` to `Timisoara` = `118`, `Arad` to `Zerind` = `75`
* `Sibiu` to `Arad` = `140`, `Sibiu` to `Fagaras` = `99`, `Sibiu` to `Oradea` = `151`, `Sibiu` to `Rimnicu Vilcea` = `80`
* `Rimnicu Vilcea` to `Craiova` = `146`, `Rimnicu Vilcea` to `Pitesti` = `97`, `Rimnicu Vilcea` to `Sibiu` = `80`
* `Fagaras` to `Sibiu` = `99`, `Fagaras` to `Bucharest` = `211`
* `Pitesti` to `Bucharest` = `101`, `Pitesti` to `Craiova` = `138`, `Pitesti` to `Rimnicu Vilcea` = `97`


* **Heuristic Values $h_{SLD}$ (straight-line distance to Bucharest):**
* `Arad = 366`, `Sibiu = 253`, `Timisoara = 329`, `Zerind = 374`, `Fagaras = 176`, `Oradea = 380`, `Rimnicu Vilcea = 193`, `Craiova = 160`, `Pitesti = 100`, `Bucharest = 0`.





Let us trace all **6 stages** of the A* search tree step by step:

**Stage (a): The initial state**

* Start at `Arad`: $g(\text{Arad}) = 0$, $h(\text{Arad}) = 366 \rightarrow f(\text{Arad}) = 0 + 366 = 366$.



```text
   --> ( Arad )
     366 = 0 + 366

```

* **Diagram Explanation:** The search starts at `Arad` with total score $f = 366$. The arrow (`-->`) shows `Arad` is selected to expand.



---

**Stage (b): After expanding Arad**

* Calculate $f(n) = g(n) + h(n)$ for each neighbor of `Arad`:
* **Sibiu:** $g = 140$, $h = 253 \rightarrow f = 140 + 253 = \mathbf{393}$
* **Timisoara:** $g = 118$, $h = 329 \rightarrow f = 118 + 329 = 447$
* **Zerind:** $g = 75$, $h = 374 \rightarrow f = 75 + 374 = 449$


* **Why we select `Sibiu`:** `393` is the lowest $f$-value.



```text
                    ( Arad )
                   /    |    \
                  /     |     \
       --> ( Sibiu ) (Timisoara) (Zerind)
         393=140+253 447=118+329 449=75+374

```

* **Diagram Explanation:** Expanding `Arad` adds `Sibiu` (393), `Timisoara` (447), and `Zerind` (449). `Sibiu` has the smallest $f$-value (`393`), so it is expanded next.



---

**Stage (c): After expanding Sibiu**

* Remember: $g(n)$ is the **total** cost from `Arad` (so add `140` to each step from `Sibiu`):
* **Arad:** $g = 140 + 140 = 280$, $h = 366 \rightarrow f = 280 + 366 = 646$
* **Fagaras:** $g = 140 + 99 = 239$, $h = 176 \rightarrow f = 239 + 176 = 415$
* **Oradea:** $g = 140 + 151 = 291$, $h = 380 \rightarrow f = 291 + 380 = 671$
* **Rimnicu Vilcea:** $g = 140 + 80 = 220$, $h = 193 \rightarrow f = 220 + 193 = \mathbf{413}$


* **Why we select `Rimnicu Vilcea`:** Comparing all open nodes (`447`, `449`, `646`, `415`, `671`, `413`), **`Rimnicu Vilcea`** has the lowest $f$-value (`413`).



```text
                        ( Arad )
                      /    |     \
                     /     |      \
                ( Sibiu ) (Timisoara) (Zerind)
               /  |   |  \  447=118+329 449=75+374
              /   |   |   \
          (Arad) (Fagaras) (Oradea) -->(Rimnicu Vilcea)
          646     415       671          413=220+193

```

* **Diagram Explanation:** Expanding `Sibiu` creates four new branches. `Rimnicu Vilcea` (`f = 413`) beats `Fagaras` (`f = 415`) by 2 points, so the arrow selects `Rimnicu Vilcea`.



---

**Stage (d): After expanding Rimnicu Vilcea**

* Total cost to reach `Rimnicu Vilcea` is $g = 220$. Add the next road costs:
* **Craiova:** $g = 220 + 146 = 366$, $h = 160 \rightarrow f = 366 + 160 = 526$
* **Pitesti:** $g = 220 + 97 = 317$, $h = 100 \rightarrow f = 317 + 100 = 417$
* **Sibiu:** $g = 220 + 80 = 300$, $h = 253 \rightarrow f = 300 + 253 = 553$


* **Why we select `Fagaras`:** Comparing all open nodes (`447`, `449`, `646`, `415`, `671`, `526`, `417`, `553`), **`Fagaras`** now has the lowest $f$-value (`415`).



```text
                        ( Arad )
                      /    |     \
                     /     |      \
                ( Sibiu ) (Timisoara) (Zerind)
               /  |   |  \    447        449
              /   |   |   \
          (Arad)-->(Fagaras) (Oradea) (Rimnicu Vilcea)
          646       415       671       /     |     \
                                       /      |      \
                                (Craiova) (Pitesti) (Sibiu)
                                   526       417      553

```

* **Diagram Explanation:** After expanding `Rimnicu Vilcea` into `Craiova` (526), `Pitesti` (417), and `Sibiu` (553), `Fagaras` (`f = 415`) is now the lowest open node in the tree and gets selected.



---

**Stage (e): After expanding Fagaras**

* Total cost to reach `Fagaras` is $g = 239$. Add the next road costs:
* **Sibiu:** $g = 239 + 99 = 338$, $h = 253 \rightarrow f = 338 + 253 = 591$
* **Bucharest:** $g = 239 + 211 = 450$, $h = 0 \rightarrow f = 450 + 0 = 450$


* **CRITICAL EXAM POINT:** Notice that `Bucharest` (the goal!) appears here with $f = 450$, **but A* does NOT stop yet!** Why? Because `Pitesti` has $f = 417$, which is lower than `450`. There might be a cheaper path through `Pitesti`, so A* refuses to settle for `450` and selects **`Pitesti`** (`417`).



```text
                        ( Arad )
                      /    |     \
                     /     |      \
                ( Sibiu ) (Timisoara) (Zerind)
               /  |   |  \    447        449
              /   |   |   \
          (Arad) (Fagaras) (Oradea) (Rimnicu Vilcea)
          646     /    \     671       /     |     \
                 /      \             /      |      \
            (Sibiu) (Bucharest) (Craiova) -->(Pitesti) (Sibiu)
              591    450=450+0     526       417=317+100 553

```

* **Diagram Explanation:** Expanding `Fagaras` discovers `Bucharest` with $f = 450$. However, `Pitesti` has a lower $f = 417$, so the arrow points to `Pitesti` instead of stopping at `Bucharest`.



---

**Stage (f): After expanding Pitesti**

* Total cost to reach `Pitesti` is $g = 317$. Add the next road costs:
* **Bucharest:** $g = 317 + 101 = 418$, $h = 0 \rightarrow f = 418 + 0 = \mathbf{418}$
* **Craiova:** $g = 317 + 138 = 455$, $h = 160 \rightarrow f = 455 + 160 = 615$
* **Rimnicu Vilcea:** $g = 317 + 97 = 414$, $h = 193 \rightarrow f = 414 + 193 = 607$


* **Why we select `Bucharest` (`418`):** Now `418` is the smallest $f$-value among all open nodes (including the earlier `Bucharest` of `450`). `Bucharest` is selected and the search finishes!



```text
                        ( Arad )
                      /    |     \
                     /     |      \
                ( Sibiu ) (Timisoara) (Zerind)
               /  |   |  \    447        449
              /   |   |   \
          (Arad) (Fagaras) (Oradea) (Rimnicu Vilcea)
          646     /    \     671       /     |     \
                 /      \             /      |      \
            (Sibiu) (Bucharest) (Craiova) (Pitesti) (Sibiu)
              591       450        526     /  |  \    553
                                          /   |   \
                              -->(Bucharest) (Craiova) (Rimnicu Vilcea)
                                  418=418+0     615         607

```

* **Diagram Explanation:** Expanding `Pitesti` finds a better path to `Bucharest` with $f = 418$. Since `418` is the lowest cost in the entire tree, `Bucharest` is selected as the goal.


* **Complete Final Answer:**
* **Optimal Path:** `Arad -> Sibiu -> Rimnicu Vilcea -> Pitesti -> Bucharest`
* **Total Path Cost:** **`418`** (cheaper than Greedy Search's path of `450`!).





#### 5. Exam Perspective

* VTU examiners love asking: *"Why didn't A* stop at stage (e) when Bucharest first appeared?"*
* Answer clearly: Because its $f$-cost (`450`) was higher than `Pitesti` (`417`), and A* always expands the lowest $f(n)$ node first to guarantee an optimal solution.



---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 2 / 5 (3.1 Heuristic Functions ✅, 3.2 Greedy Best First Search ✅)
* **Current Topic:** 3.3 A* Algorithm (33% complete — Concept & Romania example done; 8-Puzzle problems and Directed Graph problems left)
* **Remaining Topics:** 3 (3.3, 3.4, 3.5)
* **Overall Module Completion:** **47%**

Type **NEXT** to solve the two **8-Puzzle Numerical Problems** using A* step by step!

### 📖 Topic 3.3: A* Algorithm (Part 2 of 3 — 8-Puzzle Numerical Problems)

In your PPT, there are **two 8-puzzle problems** solved using A*. Let us solve both of them completely, step by step, drawing every single grid clearly.

---

### 🧩 Problem 1: 8-Puzzle Numerical Example (From PPT Slides 27–30)

#### 1. Given Problem & Formulas

* **Formula:** $f(n) = g(n) + h(n)$
* **$g(n)$:** Depth of the node (number of steps taken from the Initial State).
* **$h(n)$:** Number of misplaced tiles (tiles not in their final goal spot; do not count the blank space).



```text
   INITIAL STATE               FINAL STATE
+-----+-----+-----+       +-----+-----+-----+
|  2  |  8  |  3  |       |  1  |  2  |  3  |
+-----+-----+-----+       +-----+-----+-----+
|  1  |  6  |  4  |       |  8  |     |  4  |
+-----+-----+-----+       +-----+-----+-----+
|  7  |     |  5  |       |  7  |  6  |  5  |
+-----+-----+-----+       +-----+-----+-----+

```

* **Diagram Explanation:** The left grid is our Initial State with the blank space at the bottom-middle, and the right grid is our target Final State with the blank space in the center.



---

#### 2. Step-by-Step Solution

**Step 0: Evaluate Initial State (Depth $g = 0$)**

* Compare Initial State with Final State:
* Tiles in correct spot: `3`, `4`, `7`, `5` (4 tiles).
* Tiles in wrong spot (misplaced): `2`, `8`, `1`, `6` (4 tiles).


* Therefore: $g = 0$, $h = 4$, and **$f = 0 + 4 = 4$**.



---

**Step 1: Expand Initial State ($g = 1$)**
From the Initial State, the blank space (bottom-middle) has **3 possible moves**:

1. **Move Left** (tile `7` moves right into the blank)
2. **Move Up** (tile `6` moves down into the blank)
3. **Move Right** (tile `5` moves left into the blank)

```text
                  [ INITIAL STATE ]
                  | 2 | 8 | 3 |
                  | 1 | 6 | 4 |   g=0, h=4, f=4
                  | 7 |   | 5 |
                 /      |      \
       (Left)   /       | (Up)  \ (Right)
               v        v        v
     +---+---+---+  +---+---+---+  +---+---+---+
     | 2 | 8 | 3 |  | 2 | 8 | 3 |  | 2 | 8 | 3 |
     +---+---+---+  +---+---+---+  +---+---+---+
     | 1 | 6 | 4 |  | 1 |   | 4 |  | 1 | 6 | 4 |
     +---+---+---+  +---+---+---+  +---+---+---+
     |   | 7 | 5 |  | 7 | 6 | 5 |  | 7 | 5 |   |
     +---+---+---+  +---+---+---+  +---+---+---+
      g=1, h=5       g=1, h=3       g=1, h=5
      f=1+5=6      * f=1+3=4 *      f=1+5=6

```

* **Diagram Explanation:** Expanding the Initial State creates 3 child states at depth $g=1$. The middle child (moving blank **Up**) has $h=3$ (only tiles `2`, `8`, `1` are misplaced), giving the lowest score **$f = 4$**, so we select the middle state next.



---

**Step 2: Expand Selected Middle State ($g = 2$)**
From the selected middle state (blank in the center), moving the blank **Down** would just go back to the Initial State (which we avoid). So there are **3 valid moves**:

1. **Move Left** (tile `1` moves right)
2. **Move Up** (tile `8` moves down)
3. **Move Right** (tile `4` moves left)

```text
                    [ SELECTED ]
                    | 2 | 8 | 3 |
                    | 1 |   | 4 |   g=1, h=3, f=4
                    | 7 | 6 | 5 |
                   /      |      \
         (Left)   /       | (Up)  \ (Right)
                 v        v        v
       +---+---+---+  +---+---+---+  +---+---+---+
       | 2 | 8 | 3 |  | 2 |   | 3 |  | 2 | 8 | 3 |
       +---+---+---+  +---+---+---+  +---+---+---+
       |   | 1 | 4 |  | 1 | 8 | 4 |  | 1 | 4 |   |
       +---+---+---+  +---+---+---+  +---+---+---+
       | 7 | 6 | 5 |  | 7 | 6 | 5 |  | 7 | 6 | 5 |
       +---+---+---+  +---+---+---+  +---+---+---+
        g=2, h=3       g=2, h=3       g=2, h=4
      * f=2+3=5 *    * f=2+3=5 *      f=2+4=6

```

* **Diagram Explanation:** Expanding the middle state generates 3 new states at depth $g=2$. Both the Left child ($f=5$) and Up child ($f=5$) tie for the lowest score, so A* explores both branches at depth $g=3$.



---

**Step 3: Expand Both Tied States ($g = 3$)**

* From the **Left child** (`f=5`, blank at middle-left), avoiding moving right back to parent, we can move **Up** or **Down**.
* From the **Up child** (`f=5`, blank at top-middle), avoiding moving down back to parent, we can move **Left** or **Right**.



```text
         [ Left Child ]                    [ Up Child ]
         | 2 | 8 | 3 |                     | 2 |   | 3 |
         |   | 1 | 4 |  f=5                | 1 | 8 | 4 |  f=5
         | 7 | 6 | 5 |                     | 7 | 6 | 5 |
          /         \                       /         \
    (Up) /           \ (Down)        (Left)/           \ (Right)
        v             v                   v             v
  +---+---+---+ +---+---+---+       +---+---+---+ +---+---+---+
  |   | 8 | 3 | | 2 | 8 | 3 |       |   | 2 | 3 | | 2 | 3 |   |
  +---+---+---+ +---+---+---+       +---+---+---+ +---+---+---+
  | 2 | 1 | 4 | | 7 | 1 | 4 |       | 1 | 8 | 4 | | 1 | 8 | 4 |
  +---+---+---+ +---+---+---+       +---+---+---+ +---+---+---+
  | 7 | 6 | 5 | |   | 6 | 5 |       | 7 | 6 | 5 | | 7 | 6 | 5 |
  +---+---+---+ +---+---+---+       +---+---+---+ +---+---+---+
   g=3, h=3      g=3, h=4            g=3, h=2      g=3, h=4
   f=3+3=6       f=3+4=7           * f=3+2=5 *     f=3+4=7

```

* **Diagram Explanation:** At depth $g=3$, moving the blank **Left** from the Up Child puts tile `2` in its correct goal spot! Only tiles `1` and `8` remain misplaced ($h=2$), giving **$f = 3 + 2 = 5$**, which is the lowest score among all open nodes.



---

**Step 4: Expand Selected State ($g = 4$)**

* From the selected state (blank at top-left), moving **Right** goes back to the previous parent. So the only valid move is **Down** (tile `1` moves up).



```text
     +---+---+---+
     |   | 2 | 3 |
     +---+---+---+
     | 1 | 8 | 4 |   g=3, h=2, f=5
     +---+---+---+
     | 7 | 6 | 5 |
     +---+---+---+
           |
           | (Move Blank Down)
           v
     +---+---+---+
     | 1 | 2 | 3 |
     +---+---+---+
     |   | 8 | 4 |   g=4, h=1, * f=4+1=5 *
     +---+---+---+
     | 7 | 6 | 5 |
     +---+---+---+

```

* **Diagram Explanation:** Moving the blank **Down** puts tile `1` into its exact goal spot. Now only tile `8` is misplaced ($h=1$), giving **$f = 4 + 1 = 5$**.



---

**Step 5: Expand Selected State ($g = 5$)**

* From this state (blank at middle-left), moving **Up** goes back to the parent. So there are **2 valid moves**: **Right** or **Down**.



```text
          +---+---+---+
          | 1 | 2 | 3 |
          +---+---+---+
          |   | 8 | 4 |   g=4, h=1, f=5
          +---+---+---+
          | 7 | 6 | 5 |
          +---+---+---+
           /         \
   (Right)/           \ (Down)
         v             v
   +---+---+---+ +---+---+---+
   | 1 | 2 | 3 | | 1 | 2 | 3 |
   +---+---+---+ +---+---+---+
   | 8 |   | 4 | | 7 | 8 | 4 |
   +---+---+---+ +---+---+---+
   | 7 | 6 | 5 | |   | 6 | 5 |
   +---+---+---+ +---+---+---+
    g=5, h=0      g=5, h=2
  * f=5+0=5 *     f=5+2=7
  (FINAL STATE!)

```

* **Diagram Explanation:** Moving the blank **Right** places tile `8` in its goal position. Now zero tiles are misplaced ($h = 0$) and **$f = 5 + 0 = 5$**, matching the Final State!


* **Complete Final Answer (Problem 1):**
* **Sequence of Blank Moves:** `Up -> Up -> Left -> Down -> Right`
* **Total Path Cost (Depth):** **`5`**.





---

---

### 🧩 Problem 2: 8-Puzzle Numerical Example (From PPT Slides 31–32)

#### 1. Given Problem & Formulas

* **Formula:** $f(X) = g(X) + h(X)$
* **$g(X)$:** Depth of node $X$ in the search tree.
* **$h(X)$:** Number of tiles not in their goal position in state $X$.



```text
   START STATE                 GOAL STATE
+-----+-----+-----+         +-----+-----+-----+
|  3  |  7  |  6  |         |  5  |  3  |  6  |
+-----+-----+-----+         +-----+-----+-----+
|  5  |  1  |  2  |         |  7  |     |  2  |
+-----+-----+-----+         +-----+-----+-----+
|  4  |     |  8  |         |  4  |  1  |  8  |
+-----+-----+-----+         +-----+-----+-----+

```

* **Diagram Explanation:** The left grid shows the Start State (`[[3,7,6], [5,1,2], [4,0,8]]`) and the right grid shows the Goal State (`[[5,3,6], [7,0,2], [4,1,8]]`), where `0` represents the blank space.



---

#### 2. Complete Search Tree Solution (From PPT Slide 32)

Let us trace how the blank space moves (`up`, `down`, `left`, `right`) from Start to Goal:

* **Start State ($g=0$):** Misplaced tiles are `3, 7, 5, 1` ($h=4$). So **$f = 0 + 4 = 4$**.


* **Level 1 ($g=1$):** Move blank `up` ($f = 1+3 = 4$), `left` ($f = 1+5 = 6$), or `right` ($f = 1+5 = 6$). Select **`up`** ($f=4$).


* **Level 2 ($g=2$):** From `up`, move blank `up` ($f = 2+3 = 5$), `left` ($f = 2+3 = 5$), or `right` ($f = 2+4 = 6$). Following the PPT solution branch, expand **`up`** ($f=5$).


* **Level 3 ($g=3$):** Move blank `left` ($f = 3+2 = 5$) or `right` ($f = 3+4 = 7$). Select **`left`** ($f=5$).


* **Level 4 ($g=4$):** Move blank `down` ($f = 4+1 = 5$). Select **`down`** ($f=5$).


* **Level 5 ($g=5$):** Move blank `right` ($f = 5+0 = 5$). **Goal State reached!**



```text
                    START STATE (f = 0+4 = 4)
                         | 3 | 7 | 6 |
                         | 5 | 1 | 2 |
                         | 4 |   | 8 |
                        /      |      \
                (up)   /       | (left)\ (right)
                      v        v        v
                +---+---+---+ +---+---+---+ +---+---+---+
                | 3 | 7 | 6 | | 3 | 7 | 6 | | 3 | 7 | 6 |
                | 5 |   | 2 | | 5 | 1 | 2 | | 5 | 1 | 2 |
                | 4 | 1 | 8 | |   | 4 | 8 | | 4 | 8 |   |
                +---+---+---+ +---+---+---+ +---+---+---+
                 f = 1+3 = 4   f = 1+5 = 6   f = 1+5 = 6
                /     |     \
        (up)   /      |(left)\ (right)
              v       v       v
        +---+---+---+ +---+---+---+ +---+---+---+
        | 3 |   | 6 | | 3 | 7 | 6 | | 3 | 7 | 6 |
        | 5 | 7 | 2 | |   | 5 | 2 | | 3 | 2 |   |
        | 4 | 1 | 8 | | 4 | 1 | 8 | | 4 | 1 | 8 |
        +---+---+---+ +---+---+---+ +---+---+---+
         f = 2+3 = 5   f = 2+3 = 5   f = 2+4 = 6
          /         \
  (left) /           \ (right)
        v             v
  +---+---+---+ +---+---+---+
  |   | 3 | 6 | | 3 | 6 |   |
  | 5 | 7 | 2 | | 5 | 7 | 2 |
  | 4 | 1 | 8 | | 4 | 1 | 8 |
  +---+---+---+ +---+---+---+
   f = 3+2 = 5   f = 3+4 = 7
        |
        | (down)
        v
  +---+---+---+
  | 5 | 3 | 6 |
  |   | 7 | 2 |   f = 4+1 = 5
  | 4 | 1 | 8 |
  +---+---+---+
        |
        | (right)
        v
  +---+---+---+
  | 5 | 3 | 6 |
  | 7 |   | 2 |   f = 5+0 = 5  (GOAL STATE)
  | 4 | 1 | 8 |
  +---+---+---+

```

* **Diagram Explanation:** This complete search tree shows every state transition from the Start State (`f=4`) to the Goal State (`f=5`) by moving the blank space along the optimal sequence `up -> up -> left -> down -> right`.


* **Complete Final Answer (Problem 2):**
* **Optimal Move Sequence:** `up -> up -> left -> down -> right`
* **Total Path Cost:** **`5`**.





---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 2 / 5 (3.1 Heuristic Functions ✅, 3.2 Greedy Best First Search ✅)
* **Current Topic:** 3.3 A* Algorithm (67% complete — Concept, Romania & both 8-Puzzle problems done; 2 Directed Graph numerical problems left)
* **Remaining Topics:** 3 (3.3, 3.4, 3.5)
* **Overall Module Completion:** **53%**

Type **NEXT** to solve the two **Directed Graph Numerical Problems** for **A* Algorithm** and complete Topic 3.3!

### 📖 Topic 3.3: A* Algorithm (Part 3 of 3 — Directed & Undirected Graph Problems)

Let us solve the remaining **two graph problems** from your PPT step by step.

---

---

---
### 📖 Topic 3.3: A* Algorithm (Part 3 of 3 — Directed & Undirected Graph Problems)

Let us solve the remaining **two graph problems** from your PPT step by step.

---

### 🧮 Problem 1: Directed Graph Search from `A` to `G` (From PPT Slides 34–35)

#### 1. Given Problem & Heuristic Table

* **Start State:** `A`
* **Goal State:** `G`
* **Formula:** $f(n) = g(n) + h(n)$
* **Edge Costs $g(n)$** are written on the arrows, and **Heuristic Values $h(n)$** are given in the table below:

```text
          1         3         2
   (A) -----> (B) -----> (D) -----> (F)          Heuristic Table h(n):
     \         |           \         |           +------+------+
      \        | 2          \ 4      | 1         | Node | h(n) |
     4 \       v             v       v           +------+------+
        +---> (C) -----> (E) -----> (G) (GOAL)   |  A   |  5   |
                    5         3                  |  B   |  6   |
                                                 |  C   |  4   |
                                                 |  D   |  3   |
                                                 |  E   |  3   |
                                                 |  F   |  1   |
                                                 |  G   |  0   |
                                                 +------+------+

```

* **Diagram Explanation:** This directed graph shows one-way arrows with path costs between nodes `A` and `G`, alongside the table of heuristic values $h(n)$ for every node.



---

#### 2. Step-by-Step Solution (Following PPT Slide 35)

**Step 1: Start at `A` and expand its outgoing arrows**

* From `A`, arrows go to `B` (cost `1`) and `C` (cost `4`).
* Calculate $f(n) = g(n) + h(n)$:
* **For `B`:** $g(B) = 1$, $h(B) = 6 \rightarrow f(B) = 1 + 6 = \mathbf{7}$
* **For `C`:** $g(C) = 4$, $h(C) = 4 \rightarrow f(C) = 4 + 4 = 8$


* **Why we select `B`:** `7` is smaller than `8`, so we expand **`B`** next.



```text
   Search Tree (Step 1):
              ( A )
             /     \
       --> (B)     (C)
       f=1+6=7     f=4+4=8

```

* **Diagram Explanation:** Node `A` branches into `B` ($f=7$) and `C` ($f=8$). The arrow selects `B` because it has the lower $f$-value.



---

**Step 2: Expand `B**`

* From `B` ($g=1$), arrows go to `C` (cost `2`) and `D` (cost `3`).
* Calculate $f(n) = g(n) + h(n)$:
* **For `C` (via `B`):** $g(C) = 1 + 2 = 3$, $h(C) = 4 \rightarrow f(C) = 3 + 4 = 7$
* **For `D` (via `B`):** $g(D) = 1 + 3 = 4$, $h(D) = 3 \rightarrow f(D) = 4 + 3 = \mathbf{7}$


* **Why we select `D`:** Both `C` (via `B`) and `D` have $f = 7$. Following the PPT solution tree, we expand **`D`** ($f=7$).



```text
   Search Tree (Step 2):
              ( A )
             /     \
           (B)     (C) f=8
          /   \
        (C) -->(D)
      f=3+4=7  f=4+3=7

```

* **Diagram Explanation:** Expanding `B` generates `C` ($f=7$) and `D` ($f=7$). Node `D` is chosen next for expansion.



---

**Step 3: Expand `D**`

* From `D` ($g=4$), arrows go to `F` (cost `2`) and `G` (cost `4`).
* Calculate $f(n) = g(n) + h(n)$:
* **For `F`:** $g(F) = 4 + 2 = 6$, $h(F) = 1 \rightarrow f(F) = 6 + 1 = \mathbf{7}$
* **For `G`:** $g(G) = 4 + 4 = 8$, $h(G) = 0 \rightarrow f(G) = 8 + 0 = 8$


* **Why we select `F`:** `F` has $f = 7$, which is smaller than `G` ($f=8$). So A* does not stop at `G` ($f=8$) yet and expands **`F`**.



```text
   Search Tree (Step 3):
              ( A )
             /     \
           (B)     (C) f=8
          /   \
        (C)   (D)
        f=7  /   \
        --> (F)   (G)
         f=6+1=7  f=8+0=8

```

* **Diagram Explanation:** Expanding `D` opens `F` ($f=7$) and `G` ($f=8$). Node `F` is selected because `7` is smaller than `8`.



---

**Step 4: Expand `F**`

* From `F` ($g=6$), an arrow goes to `G` (cost `1`).
* Calculate $f(n) = g(n) + h(n)$:
* **For `G`:** $g(G) = 6 + 1 = 7$, $h(G) = 0 \rightarrow f(G) = 7 + 0 = \mathbf{7}$


* **Why we select `G`:** `G` has the lowest score ($f = 7$) and is our **Goal State**.



```text
   Search Tree (Step 4):
              ( A )
             /     \
           (B)     (C) f=8
          /   \
        (C)   (D)
        f=7  /   \
           (F)   (G) f=8
            |
        --> (G)
         f=7+0=7  (GOAL)

```

* **Diagram Explanation:** Expanding `F` reaches Goal node `G` with total cost $f = 7$, completing the search.



#### 3. Complete Final Answer (Problem 1)

* **Optimal Path:** **`A -> B -> D -> F -> G`**
* **Total Path Cost:** **`7`**



---

---

### 🧮 Problem 2: Undirected Graph Search from `A` to `J` (From PPT Slide 36)

#### 1. Given Problem

* **Start State:** `A` ($h = 10$)
* **Goal State:** `J` ($h = 0$, since it is the final goal state)
* **Edge numbers:** Distance $g$ between connected nodes.
* **Node numbers (`h=...`):** Heuristic values $h(n)$ for each node.



```text
               (A) h=10 --------- 3 --------- (F) h=6
              /                               /      \
             6                               1        7
            /                               /          \
       (B) h=8 --- 2 --- (D) h=7       (G) h=5        (H) h=3
         |              /   |             \            /
         3             1    8              3          2
         |            /     |               \        /
       (C) h=5 ------/      |                (I) h=1
         \                  |               /      \
          5                 |              5        3
           \                v             /          \
            +-----------> (E) h=3 <------+         (J) h=0 (GOAL)
                             \                       ^
                              \--------- 5 ---------/

```

* **Diagram Explanation:** This undirected graph shows nodes `A` through `J`, with edge distances written along the lines and heuristic values `h=...` beside each node.



---

#### 2. Step-by-Step Solution

**Step 1: Start at `A` ($g=0, h=10, f=10$)**

* Neighbors of `A` are `B` and `F`:
* **`B`:** $g = 6$, $h = 8 \rightarrow f(B) = 6 + 8 = 14$
* **`F`:** $g = 3$, $h = 6 \rightarrow f(F) = 3 + 6 = \mathbf{9}$


* **Selected Node:** **`F`** (lowest $f = 9$).

```text
   Search Tree (Step 1):
           (A) f=10
          /        \
     (B) f=14   -->(F) f=3+6=9

```

* **Diagram Explanation:** From `A`, node `F` ($f=9$) is selected over `B` ($f=14$) because `9` is smaller.

---

**Step 2: Expand `F` ($g=3$)**

* Unvisited neighbors of `F` are `G` and `H`:
* **`G`:** $g = 3 + 1 = 4$, $h = 5 \rightarrow f(G) = 4 + 5 = \mathbf{9}$
* **`H`:** $g = 3 + 7 = 10$, $h = 3 \rightarrow f(H) = 10 + 3 = 13$


* **Selected Node:** **`G`** (lowest among open nodes `B=14`, `G=9`, `H=13`).

```text
   Search Tree (Step 2):
           (A) f=10
          /        \
     (B) f=14      (F) f=9
                  /       \
            -->(G) f=9    (H) f=13

```

* **Diagram Explanation:** Expanding `F` opens `G` ($f=9$) and `H` ($f=13$). Node `G` is chosen next.

---

**Step 3: Expand `G` ($g=4$)**

* Unvisited neighbor of `G` is `I`:
* **`I`:** $g = 4 + 3 = 7$, $h = 1 \rightarrow f(I) = 7 + 1 = \mathbf{8}$


* **Selected Node:** **`I`** (lowest among open nodes `B=14`, `H=13`, `I=8`).

```text
   Search Tree (Step 3):
           (A) f=10
          /        \
     (B) f=14      (F) f=9
                  /       \
                (G) f=9   (H) f=13
                 |
             -->(I) f=7+1=8

```

* **Diagram Explanation:** Expanding `G` opens `I` with $f = 8$, which becomes the lowest open node in the tree.

---

**Step 4: Expand `I` ($g=7$)**

* Neighbors of `I` (excluding `G`) are `E`, `H`, and `J`:
* **`E`:** $g = 7 + 5 = 12$, $h = 3 \rightarrow f(E) = 12 + 3 = 15$
* **`H`:** $g = 7 + 2 = 9$, $h = 3 \rightarrow f(H) = 9 + 3 = 12$
* **`J`:** $g = 7 + 3 = 10$, $h = 0 \rightarrow f(J) = 10 + 0 = \mathbf{10}$


* **Selected Node:** Comparing all open nodes (`B=14`, `H=13`, `E=15`, `H=12`, `J=10`), **`J`** has the lowest value (`10`) and is our **Goal State**!

```text
   Search Tree (Step 4):
           (A) f=10
          /        \
     (B) f=14      (F) f=9
                  /       \
                (G) f=9   (H) f=13
                 |
                (I) f=8
              /  |   \
      (E) f=15 (H) f=12 -->(J) f=10+0=10 (GOAL)

```

* **Diagram Explanation:** Expanding `I` reaches Goal node `J` with $f = 10$, which is lower than every other open branch in the tree.

#### 3. Complete Final Answer (Problem 2)

* **Most Cost-Effective Path:** **`A -> F -> G -> I -> J`**
* **Total Path Cost:** **`10`** ($3 + 1 + 3 + 3 = 10$)

---

### 🎉 End of Topic 3.3: A* Algorithm

#### 🗣️ HINGLISH SUMMARY

Dekho bhai, **A\* (A-Star) Search** sabse smart aur popular path-finding algorithm hai kyunki yeh **hamesha optimal (sabse sasta aur best) path** deta hai. Greedy Search sirf aage ka guess ($h(n)$) dekhta tha, lekin A* **peeche ka real cost ($g(n)$) aur aage ka guessed cost ($h(n)$) dono ko jodta hai**. Iska formula hai: **$f(n) = g(n) + h(n)$**. Har step par A* queue mein se sabse chhote $f(n)$ wale node ko expand karta hai. Ek bahut important baat yaad rakhna: agar goal node queue mein aa bhi jaaye (jaise Romania map mein Bucharest $f=450$ par aaya tha), lekin kisi aur node ka $f(n)$ usse kam ho (jaise Pitesti $f=417$), toh A* goal par nahi rukta—woh pehle kam $f(n)$ wale node ko check karta hai taaki sabse sasta raasta pakka mile. Aur **A\* vs AO\*** mein yeh farak hai ki A\* hamesha optimal solution deta hai, jabki AO\* ek solution milne ke baad saare paths explore nahi karta isliye optimal solution ki guarantee nahi deta.

---

#### 📝 8-MARK EXAM QUESTION

**Question:** Explain the A* search algorithm with its evaluation function $f(n)$. Trace the working of A* algorithm on the given directed graph from start node `A` to goal node `G` and find the optimal path and total path cost. *(Include the graph from Problem 1 above).* (8 Marks)

---

#### ✍️ COMPLETE 8-MARK ANSWER

**1. A* Search Algorithm:**

* A* search is an informed best-first search algorithm used to find the optimal (cheapest) path from an initial state to a goal state.


* It is identical to Uniform-Cost Search, except that it orders the priority queue using $f(n) = g(n) + h(n)$ instead of $g(n)$ alone.


* Because it uses an admissible heuristic $h(n)$ (which never overestimates the cost to the goal), A* **always gives an optimal solution**.



**2. Evaluation Function:**


$$f(n) = g(n) + h(n)$$


where:

* **$g(n)$:** Actual cost from the initial state to the state at current node $n$.


* **$h(n)$:** Estimated cost of the cheapest path from the state at node $n$ to a goal state.


* **$f(n)$:** Estimated cost of the cheapest solution passing through node $n$.



**3. Given Graph & Heuristic Values:**

* **Start Node:** `A`, **Goal Node:** `G`
* **Heuristics:** $h(A)=5, h(B)=6, h(C)=4, h(D)=3, h(E)=3, h(F)=1, h(G)=0$.



```text
          1         3         2
   (A) -----> (B) -----> (D) -----> (F)
     \         |           \         |
      \        | 2          \ 4      | 1
     4 \       v             v       v
        +---> (C) -----> (E) -----> (G) (GOAL)
                    5         3

```

(Diagram shows the given directed graph with edge costs and start/goal nodes).

**4. Step-by-Step Working:**

* **Step 1 (Expand `A`):**
* $f(B) = g(B) + h(B) = 1 + 6 = 7$
* $f(C) = g(C) + h(C) = 4 + 4 = 8$
* Select **`B`** since $f(B) = 7$ is minimum.




* **Step 2 (Expand `B`):**
* $f(C) = g(C) + h(C) = (1 + 2) + 4 = 7$
* $f(D) = g(D) + h(D) = (1 + 3) + 3 = 7$
* Select **`D`** ($f(D) = 7$).




* **Step 3 (Expand `D`):**
* $f(F) = g(F) + h(F) = (4 + 2) + 1 = 7$
* $f(G) = g(G) + h(G) = (4 + 4) + 0 = 8$
* Select **`F`** since $f(F) = 7 < f(G) = 8$.




* **Step 4 (Expand `F`):**
* $f(G) = g(G) + h(G) = (6 + 1) + 0 = 7$
* Select **`G`** ($f(G) = 7$), which is the Goal State.





```text
   Final A* Search Tree:
              ( A )
             /     \
           (B)     (C) f=8
          /   \
        (C)   (D)
        f=7  /   \
           (F)   (G) f=8
            |
           (G) f=7  (GOAL)

```

*(Diagram shows the complete A* search tree reaching Goal `G` with minimal cost `7`).*

**5. Final Result:**

* **Optimal Path:** `A -> B -> D -> F -> G`
* **Optimal Path Cost:** `7`



---

#### 🧠 MEMORY TRICK

* **A* = All-Rounder!** ($f = g + h$). It checks **G**one distance ($g$) + **H**ope/Remaining distance ($h$).
* **A\* vs AO\*: A\*** = **A**lways optimal; **AO\*** = **A**lmost **O**ptimal (no guarantee).



---

#### ⚡ QUICK REVISION

* **Formula:** $f(n) = g(n) + h(n)$.


* **Selection Rule:** Always expand the open node with the **lowest $f(n)$**.


* **Goal Stopping Rule:** Stop only when the goal node has the **lowest $f(n)$** in the entire priority queue (do not stop early if another node has a smaller $f(n)$).


* **Optimality:** A* always gives an optimal solution; AO* does not guarantee an optimal solution.



---

### 📊 Module 3 Progress Tracker

* **Completed Topics:** 3 / 5 (3.1 Heuristic Functions ✅, 3.2 Greedy Best First Search ✅, 3.3 A* Algorithm ✅)
* **Current Topic:** Ready to start **3.4 Local Search and Optimization: Hill Climbing**
* **Remaining Topics:** 2 (3.4, 3.5)
* **Overall Module Completion:** **60%**

Type **NEXT** when you are ready to start **Topic 3.4: Local Search and Optimization: Hill Climbing**!
