## 5.6 Wumpus World Revisited *(Single Complete Chunk — from `Revision.docx`)*

### 1. Intuition (Simple Meaning)

In the 4×4 Wumpus World, an agent tries to explore squares safely without falling into a pit.
If a square has a **Breeze (B)**, at least one of its neighboring squares (up, down, left, right) has a pit.
Here, the agent visited `[1,1]`, `[1,2]`, and `[2,1]` and is safe there. It feels a **breeze** in both `[1,2]` and `[2,1]` — so it is **stuck** and cannot prove any unvisited square is 100% safe.
Instead of guessing blindly, the agent uses **probability** to calculate the chance of a pit in square **`[1,3]`**.

---

### 2. The Grid & The 4 Regions (Diagram)

```text
  4 | [1,4]  | [2,4]  | [3,4]  | [4,4]  |
    |--------+--------+--------+--------|
  3 | [1,3]? | [2,3]  | [3,3]  | [4,3]  |
    |--------+--------+--------+--------|
  2 | [1,2]B | [2,2]  | [3,2]  | [4,2]  |
    |   OK   |        |        |        |
    |--------+--------+--------+--------|
  1 | [1,1]  | [2,1]B | [3,1]  | [4,1]  |
    |   OK   |   OK   |        |        |
    +--------+--------+--------+--------+
        1        2        3        4

```

The agent knows `[1,1]`, `[1,2]`, and `[2,1]` are OK (no pit), and detects a breeze `B` at `[1,2]` and `[2,1]`.

To make the math easy, we divide all 16 squares into **4 groups**:

```text
+-----------------------------------+-----------------------------------+
| 1. KNOWN                          | 2. QUERY                          |
|    [1,1], [1,2], [2,1]            |    [1,3]                          |
|    (No pits here)                 |    (Square we are checking)       |
+-----------------------------------+-----------------------------------+
| 3. FRONTIER                       | 4. OTHER                          |
|    [2,2], [3,1]                   |    All remaining 10 squares       |
|    (Unvisited squares next to     |    (Do NOT affect the breeze at   |
|     our breeze observations)      |     [1,1], [1,2], or [2,1])       |
+-----------------------------------+-----------------------------------+

```

This grouping is the key trick: only **FRONTIER** squares and the **QUERY** square affect the breezes we already observed.

---

### 3. Technical Terms & Symbols (From Your Notes)

* **$P_{i,j}$:** True if square $[i, j]$ contains a pit; False otherwise.
* **$B_{i,j}$:** True if square $[i, j]$ has a breeze.
* **Observed breeze evidence ($b$):** $b = \neg b_{1,1} \land b_{1,2} \land b_{2,1}$ (no breeze at `[1,1]`, breeze at `[1,2]` and `[2,1]`).
* **Known safe squares ($known$):** $known = \neg p_{1,1} \land \neg p_{1,2} \land \neg p_{2,1}$ (no pits in `[1,1]`, `[1,2]`, `[2,1]`).
* **$unknown$:** All $P_{i,j}$ squares except `known` and the query `[1,3]` (so `unknown = frontier + other`).
* **$\alpha$ (normalization constant):** A scaling number used at the end so the probabilities add up to `1`.



---

### 4. Core Formulas

1. **Prior probability of a pit:** Every square has a pit independently with probability **$0.2$** (and no pit with probability **$0.8$**):

$$\mathbf{P}(P_{1,1}, \dots, P_{4,4}) = \prod_{i,j=1,1}^{4,4} \mathbf{P}(P_{i,j})$$



For a board with exactly $n$ pits: $P(P_{1,1}, \dots, P_{4,4}) = 0.2^n \times 0.8^{16-n}$.
2. **Full joint inference:**

$$\mathbf{P}(P_{1,3} \mid known, b) = \alpha \sum_{unknown} \mathbf{P}(P_{1,3}, unknown, known, b)$$


3. **Simplified formula using conditional independence (dropping `other`):**
Because the breeze evidence $b$ depends **only** on `known`, `P1,3`, and `frontier` — and `other` squares sum to $1$ — the formula shrinks to:

$$\mathbf{P}(P_{1,3} \mid known, b) = \alpha' \, \mathbf{P}(P_{1,3}) \sum_{frontier} \mathbf{P}(b \mid known, P_{1,3}, frontier) \, P(frontier)$$






*(Notice why this matters: instead of checking thousands of combinations across all 16 squares, we only check the tiny `frontier = {P2,2, P3,1}`.)*

---

### 5. Step-by-Step Numerical Calculation

**Goal:** Find $\mathbf{P}(P_{1,3} \mid known, b)$ — the probability that `[1,3]` has a pit (`true`) vs. does not have a pit (`false`).

#### Step A: Check the 5 Consistent Frontier Models

A model is **consistent** if it explains BOTH breezes:

* Breeze at `[1,2]` needs a pit in `[1,3]` **or** `[2,2]`.
* Breeze at `[2,1]` needs a pit in `[2,2]` **or** `[3,1]`.

**(a) Case 1: $P_{1,3} = \text{true}$ (pit in `[1,3]`)**
Now `[1,2]` already gets its breeze from `[1,3]`. We only need `[2,1]` to have a pit in `[2,2]` or `[3,1]`. That gives **3 valid models**:

| Model | `[2,2]` | `[3,1]` | $P(\text{frontier}) = P(P_{2,2}) \times P(P_{3,1})$ |
| --- | --- | --- | --- |
| 1 | Pit (`0.2`) | Pit (`0.2`) | $0.2 \times 0.2 = 0.04$ |
| 2 | Pit (`0.2`) | Safe (`0.8`) | $0.2 \times 0.8 = 0.16$ |
| 3 | Safe (`0.8`) | Pit (`0.2`) | $0.8 \times 0.2 = 0.16$ |

* Sum of consistent frontier models for $P_{1,3} = \text{true}$:

$$0.04 + 0.16 + 0.16 = 0.36$$


* Multiply by prior $P(P_{1,3} = \text{true}) = 0.2$:

$$0.2 \times 0.36 = 0.072$$



**(b) Case 2: $P_{1,3} = \text{false}$ (NO pit in `[1,3]`)**
Since `[1,3]` is empty, `[1,2]` **must** get its breeze from `[2,2]`. So `[2,2]` **must** be a pit (which automatically explains `[2,1]` too!). `[3,1]` can be either a pit or safe. That gives **2 valid models**:

| Model | `[2,2]` | `[3,1]` | $P(\text{frontier}) = P(P_{2,2}) \times P(P_{3,1})$ |
| --- | --- | --- | --- |
| 4 | Pit (`0.2`) | Pit (`0.2`) | $0.2 \times 0.2 = 0.04$ |
| 5 | Pit (`0.2`) | Safe (`0.8`) | $0.2 \times 0.8 = 0.16$ |

* Sum of consistent frontier models for $P_{1,3} = \text{false}$:

$$0.04 + 0.16 = 0.20$$


* Multiply by prior $P(P_{1,3} = \text{false}) = 0.8$:

$$0.8 \times 0.20 = 0.160$$



#### Step B: Normalize Using $\alpha'$

$$\mathbf{P}(P_{1,3} \mid known, b) = \alpha' \langle 0.072, \, 0.160 \rangle$$

* Find total sum: $0.072 + 0.160 = 0.232$
* Divide each value by `0.232`:
* For **true** (pit in `[1,3]`): $\frac{0.072}{0.232} \approx 0.31$ (**31%**)
* For **false** (no pit in `[1,3]`): $\frac{0.160}{0.232} \approx 0.69$ (**69%**)



**Final Answer:** $\mathbf{P}(P_{1,3} \mid known, b) \approx \langle 0.31, \, 0.69 \rangle$ — square `[1,3]` contains a pit with roughly **31%** probability.

---

### 6. Quick Summary of Extra Section in `Revision.docx` *(Outside Module 5)*

The end of `Revision.docx` also includes a brief search-algorithm revision note on **Variants of Hill Climbing** (goal node `I (0)`):

* **Steepest-Ascent Hill Climbing:** Evaluates all neighbors and picks the best one; follows `S → B → F` and **gets stuck** (local optimum).
* **Stochastic Hill Climbing:** Randomly chooses among neighboring states; can reach `S → C → G → I`.
* **Random-Restart Hill Climbing:** Restarts from different initial states (e.g., starting at `C`) to follow `C → G → I` and avoid getting stuck.



---

### 7. Complete Hinglish Summary & Mnemonic

> **Simple Hinglish Summary:** Jab Wumpus World me `[1,2]` aur `[2,1]` dono me Breeze (`B`) milti hai, to agent pakka safe square nahi dhoond sakta. Isliye hum board ko 4 hisso me baantte hain: **KNOWN**, **QUERY** (`[1,3]`), **FRONTIER** (`[2,2]`, `[3,1]`), aur **OTHER**. Conditional independence se **OTHER** cut ho jata hai (sum = 1). Phir sirf 5 valid models nikalte hain — 3 jab `[1,3]` me pit hai (`0.2 × 0.36 = 0.072`) aur 2 jab pit nahi hai (`0.8 × 0.20 = 0.160`). Dono ko total (`0.232`) se divide karo → **~31% pit, ~69% safe**.

* **Mnemonic for the 4 Regions:** **"Kya Qatl Frontier-ke Other-side hai?"** → **K**nown, **Q**uery, **F**rontier, **O**ther.

---

### 8. One Complete 8-Mark Exam-Ready Question & Answer

**Question:** In a 4×4 Wumpus World, the agent observes a breeze in `[1,2]` and `[2,1]` with no pit in `[1,1]`, `[1,2]`, `[2,1]`. Using probabilistic inference and conditional independence, calculate the probability that square `[1,3]` contains a pit (assume each square has an independent pit probability of 0.2). *(8 Marks)*

**Answer:**

1. **Define Variables:** Let $P_{i,j}$ be true if square $[i,j]$ has a pit, and $B_{i,j}$ be true if it is breezy.
* $known = \neg p_{1,1} \land \neg p_{1,2} \land \neg p_{2,1}$
* $b = \neg b_{1,1} \land b_{1,2} \land b_{2,1}$


2. **Partition Squares:** Divide the grid into **Known** (`[1,1]`, `[1,2]`, `[2,1]`), **Query** (`[1,3]`), **Frontier** (`[2,2]`, `[3,1]`), and **Other** (remaining 10 squares).
3. **Apply Independence & Conditional Independence:** Since pit probabilities are independent ($0.2$ each) and $b$ depends only on `known`, `P1,3`, and `frontier`, the `Other` variables sum to 1 and drop out:

$$\mathbf{P}(P_{1,3} \mid known, b) = \alpha' \, \mathbf{P}(P_{1,3}) \sum_{frontier} \mathbf{P}(b \mid known, P_{1,3}, frontier) \, P(frontier)$$


4. **Enumerate Consistent Frontier Models:**
* For $P_{1,3} = \text{true}$ (3 models): $(T,T)=0.04$, $(T,F)=0.16$, $(F,T)=0.16 \rightarrow$ sum $= 0.36$.
* For $P_{1,3} = \text{false}$ (2 models): $(T,T)=0.04$, $(T,F)=0.16 \rightarrow$ sum $= 0.20$.


5. **Compute & Normalize:**

$$\mathbf{P}(P_{1,3} \mid known, b) = \alpha' \langle 0.2(0.36), \, 0.8(0.20) \rangle = \alpha' \langle 0.072, \, 0.160 \rangle \approx \langle 0.31, \, 0.69 \rangle$$


6. **Conclusion:** There is roughly a **31%** probability that square `[1,3]` contains a pit.



---

### Module Progress

* **Completed Topics:** 4 / 6 (**5.1**, **5.2**, **5.5**, **5.6**)
* **Remaining Topics:** 2 (**5.3 Inference using Full Joint Distributions**, **5.4 Independence** — *not in uploaded files; ready to cover from textbook basics*)
* **Overall Completion:** **67%**

Reply **`NEXT`** to cover **5.3 Inference using Full Joint Distributions** (from standard textbook basics) or tell me if you want a quick **`5.4`** or **`QUIZ`**.


Here is your complete **Module 5 Revision Sheet** covering the topics we have finished so far (**5.1**, **5.2**, **5.5**, and **5.6**, plus the small extra section in `Revision.docx`).

---

## 1. Theory Points (One-Liner Easy Explanations)

### 5.1 Acting under Uncertainty

* **Uncertainty:** Not having enough clear, complete, or reliable info to know an outcome for sure.
* **Probabilistic Models:** AI tools that use probability numbers to measure doubt and make smarter decisions.
* **10 Sources of Uncertainty** *(Mnemonic: "Dost Mera Aaj, Exam Hall-me Ekdum Late, Ro Pada Class-me!")*:
* **Data:** Training data is noisy, missing, or wrong.
* **Model:** Model is too complex or its **parameters** (learned during training) / **hyperparameters** (set before training) are badly tuned.
* **Algorithmic:** Different algorithms give different answers for the same problem.
* **Environmental:** Sudden real-world changes (like rain or wind) disturb the AI.
* **Human:** Human behavior and preferences are unpredictable.
* **Ethical:** Hard to guarantee fairness, privacy, and zero bias.
* **Legal:** Laws and regulations can be unclear or ambiguous.
* **Reasoning:** Complex problems or limited data make AI logic unsure.
* **Perception:** Sensors or cameras get disturbed by noise, bad light, or blocks (*occlusions*).
* **Communication:** Language or vision inputs are ambiguous (like regional dialects).


* **10 Types of Uncertainty** *(Mnemonic: "Aaj Exam-me Pappu Darr-ke, Notes Padh Raha Akele Sabse Tez!")*:
* **Aleatoric:** Natural randomness in data (usually cannot be removed by adding more data).
* **Epistemic:** Lack of knowledge or data (can be reduced by adding more data).
* **Parameter:** Doubt about the exact parameter numbers inside a probability model.
* **Decision-Making:** Doubt about which action is best right now.
* **Natural Language Understanding (NLU):** Words having multiple meanings (*polysemy*).
* **Probabilistic Inference:** Doubt in the confidence level of the guessing method itself.
* **Reinforcement Learning (RL):** Doubt from unpredictable environments and exploration vs. exploitation.
* **Autonomous Systems:** Self-working machines facing dynamic traffic, obstacles, or people.
* **Safety-Critical Systems:** High-stakes tasks (like healthcare) where wrong guesses hurt safety.
* **Transfer Learning:** Using a model on a new domain that differs from its training data (*domain shift*).





### 5.2 Probability Notation

* **Probability $P(A)$:** A number between `0` (impossible) and `1` (certain) showing how likely an event is.
* **Unconditional (Prior) Probability $P(A)$:** Chance of $A$ happening with no extra condition given.
* **Joint Probability $P(A \cap B)$:** Chance that both $A$ and $B$ happen together.
* **Conditional Probability $P(A \mid B)$:** Chance of $A$ happening given that $B$ has already happened (shrinks the world to only $B$).



### 5.5 Bayes' Rule and its Use

* **Bayes' Rule:** A formula that updates your belief about an event when new evidence arrives.
* **Prior $P(A)$:** Your initial guess before seeing new evidence.
* **Likelihood $P(B \mid A)$:** Chance of seeing evidence $B$ if $A$ is true.
* **Evidence $P(B)$:** Total chance of seeing evidence $B$ across all cases.
* **Posterior $P(A \mid B)$:** Your updated guess after seeing evidence $B$.



### 5.6 Wumpus World Revisited

* **$P_{i,j}$ and $B_{i,j}$:** True if square $[i,j]$ has a pit ($P$) or breeze ($B$).
* **4 Grid Zones** *(Mnemonic: "Kya Qatl Frontier-ke Other-side hai?")*:
* **Known:** Safe visited squares with no pits (`[1,1]`, `[1,2]`, `[2,1]`).
* **Query:** The square we are testing (`[1,3]`).
* **Frontier:** Unvisited squares next to breeze clues (`[2,2]`, `[3,1]`).
* **Other:** Remaining squares that do not affect our current breeze clues.


* **Independent Pit Prior:** Every square has a pit independently with probability `0.2` (safe = `0.8`).
* **$\alpha$ (Normalization Constant):** Number used at the end so `true` + `false` probabilities add up to `1`.



---

## 2. Important Formula Sheet

| Topic | Formula | Quick Rule |
| --- | --- | --- |
| **Basic Probability** | $P(A) = \frac{\text{Favorable outcomes}}{\text{Total outcomes}}$ | Always between `0` and `1`.

 |
| **Conditional Probability** | $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$ | *"Bar ke Baad = Bottom"* ($P(B) > 0$).

 |
| **Bayes' Rule** | $P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}$ | *"Upar apna case, neeche total race"*.

 |
| **Total Probability** | $P(B) = P(B \mid A)P(A) + P(B \mid \neg A)P(\neg A)$ | Add every branch leading to evidence $B$.

 |
| **Pit Configuration** | $P(P_{1,1},\dots,P_{4,4}) = 0.2^n \times 0.8^{16-n}$ | For $n$ pits in a 4×4 grid.

 |
| **Wumpus Inference** | $\mathbf{P}(P_{1,3} \mid known, b) = \alpha' \mathbf{P}(P_{1,3}) \sum_{frontier} \mathbf{P}(b \mid known, P_{1,3}, frontier) P(frontier)$ | `Other` sums to `1` and drops out.

 |

---

## 3. Types of Questions in Your Material & How to Solve Them

### Type 1: Theory & Short-Note Questions *(5.1)*

* **Seen in:** `Module5-Part1.pdf` (Uncertainty definition, Sources, Types).
* **How to solve:**
1. Write a 2-line definition (insufficient/ambiguous info + probabilistic models).
2. List points using the two mnemonics above.
3. Give **one short India-based example** for each point (e.g., farm robot for environment, self-driving car for perception, medical AI for reasoning/safety).





### Type 2: Basic & Conditional Probability Numericals *(5.2)*

* **Seen in:** Coin toss & Student passing exam (`Module 5-Part 2.pdf`).
* **How to solve:**
1. Name events clearly (e.g., $A =$ passed, $B =$ studied well).
2. Write $P(B)$ and $P(A \cap B)$ as fractions or decimals.
3. Divide $P(A \cap B)$ by $P(B)$ — check that the event **after** `|` is in the denominator.





### Type 3: Standard Bayes' Rule Numericals *(5.5)*

* **Seen in:** Flu/Measles, Spam Filter, Airport Scanner, Bridge Collapse (`Module 5-Part 2.pdf`).
* **How to solve:**
1. Define event letters for the causes (e.g., $S$, $\neg S$) and the evidence (e.g., $F$).
2. List the given **priors** and **likelihoods**.
3. Calculate the **denominator** first by multiplying each cause with its likelihood and adding them up.
4. Put **only the asked cause's product** in the numerator and divide.
5. *(Watch out for `Example 5` in your PDF: it says `P(E|E2)` instead of `P(E|E1)` in the denominator by mistake, though the final answer `0.19` is right.)*





### Type 4: Direct Conditional "Trap" Question *(5.5)*

* **Seen in:** Bank Loan Applications (`Module 5-Part 2.pdf`, Example 2).
* **How to solve:**
1. Read the wording carefully before applying Bayes' Rule.
2. If the question already says *"Among the approved loans, 55% are Personal Loans"*, it has directly given you $P(P \mid A) = 0.55$.
3. Verify consistency ($55\% + 45\% = 100\%$) and write the answer directly—no Bayes' formula needed.





### Type 5: Wumpus World Pit Probability *(5.6)*

* **Seen in:** `Revision.docx` (`[1,2]` and `[2,1]` breezy $\rightarrow$ find pit chance in `[1,3]`).
* **How to solve:**
1. Define `known` ($\neg p_{1,1} \land \neg p_{1,2} \land \neg p_{2,1}$) and `b` ($\neg b_{1,1} \land b_{1,2} \land b_{2,1}$).
2. Split the 16 squares into **Known**, **Query** (`[1,3]`), **Frontier** (`[2,2]`, `[3,1]`), and **Other**.
3. Drop **Other** using conditional independence.
4. List all valid frontier models for **$P_{1,3} = \text{true}$** (3 models: sum = `0.36`, multiply by `0.2` = **`0.072`**).
5. List all valid frontier models for **$P_{1,3} = \text{false}$** (2 models: sum = `0.20`, multiply by `0.8` = **`0.160`**).
6. Normalize by dividing both by their total (`0.072 + 0.160 = 0.232`) $\rightarrow$ $\langle 0.31, 0.69 \rangle$ (about **31%** pit).





---

## 4. Extra Note Inside `Revision.docx` *(Outside Module 5)*

Your `Revision.docx` also ends with a short search-tree example (**Goal: `I` with heuristic `0`**) comparing three **Hill Climbing variants**:

* **Steepest-Ascent:** Picks the best neighbor every step $\rightarrow$ `S → B → F` (gets stuck).
* **Stochastic:** Picks a random neighbor $\rightarrow$ can reach `S → C → G → I`.
* **Random-Restart:** Restarts from a new node (e.g., `C`) $\rightarrow$ `C → G → I` (avoids local optima).



---

### Module Progress

* **Completed Topics:** 4 / 6 (**5.1**, **5.2**, **5.5**, **5.6**)
* **Remaining Topics:** 2 (**5.3 Inference using Full Joint Distributions**, **5.4 Independence**)
* **Overall Completion:** **67%**

Whenever you're ready, reply **`NEXT`** for **5.3** (textbook basics), **`5.4`**, or **`QUIZ`**.