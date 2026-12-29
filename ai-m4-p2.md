## Topic 4.5: First Order Logic — Representation, Syntax & Semantics (Complete Topic)

### 1. Why Do We Need First-Order Logic (FOL)?

* **Simple Meaning:** Propositional Logic (from Topic 4.3) is too weak because it treats every sentence as one big block (`P` or `Q`) and cannot look *inside* the sentence.
* **The Problem with PL:** Suppose we want to say *"All humans are mortal"* or *"Rahul eats orange biscuits"*. In Propositional Logic, you would need thousands of separate letters for every single person and object!
* **How FOL Solves It:** **First-Order Logic (also called First-Order Predicate Language)** breaks sentences into **Objects** (like `Rahul`, `Biscuits`), **Properties/Relations** (like `Eats`, `Color`), and **Quantifiers** ("All" or "Some").



---

### 2. Building Blocks of First-Order Logic (Syntax & Representation)

To write a sentence in First-Order Logic, we use **5 simple building blocks**:

| Building Block | Simple Meaning | Examples from PDF & Class Notes |
| --- | --- | --- |
| **1. Constants** | Specific, fixed names of objects or people. | `Rahul`, `Rama`, `Biscuits`, `Richard`, `John`, `cricket` |
| **2. Variables** | Placeholders (like $x, y$) that can stand for any object in a domain. | `x`, `y` |
| **3. Predicates** | Words that describe a **property** of an object or a **relation** between objects. They become `True` or `False` once we put values in the variables. | `boys(x)`, `like(x, cricket)`, `Crown(Richard)`, `OnHead(John, Richard)` |
| **4. Connectives** | The exact same 5 logical connectors from Propositional Logic. | $\wedge$ (AND), $\vee$ (OR), $\neg$ (NOT), $\rightarrow$ (IF-THEN), $\leftrightarrow$ (IFF) |
| **5. Quantifiers** | Words that tell **how many** objects satisfy a property. | **$\forall$** (*For all*) and **$\exists$** (*There exists / For some*) |

---

### 3. Atomic Structures & Semantics (From Class Notes Page 7 & PDF Page 10)

* **Atomic Structure (Syntax):** An atomic structure (atomic sentence) is the smallest complete statement in FOL. It is formed by writing a **predicate symbol** followed by a list of items (terms) inside parentheses `(...)`.


* *Formula:* `Predicate(item1, item2, ...)`


* **Semantics (Meaning / Truth Value):** A predicate statement with variables (like `boys(x)`) is **neither True nor False** until we plug in actual values for the variables. Once constants are placed inside, the atomic structure becomes `True` or `False` in the real world:


* `Crown(Richard)` $\rightarrow$ **True** *(Richard has a crown)*


* `OnHead(John, Richard)` $\rightarrow$ **True** *(The crown/object is on the head of John/Richard)*





---

### 4. The Two Quantifiers ($\forall$ and $\exists$) (From PDF Pages 10–11)

| Quantifier | Symbol | Meaning | General Form & Meaning |
| --- | --- | --- | --- |
| **Universal Quantifier** | **$\forall$** | *"For all"* or *"For every"* | **$\forall x \; P(x)$** — States that $P(x)$ is True for **every** $x$ in the domain. Usually paired with **$\rightarrow$** (IF-THEN). |
| **Existential Quantifier** | **$\exists$** | *"There exists"* or *"For some"* | **$\exists x \; P(x)$** — States that **at least one** $x$ in the domain makes $P(x)$ True. Usually paired with **$\wedge$** (AND). |

*(Note on Source Coverage: Your PDF and handwritten notes cover predicate language, variables, atomic structures, and quantifiers clearly, but do not include formal BNF syntax grammar trees or mathematical domain-interpretation models.)*

---

### End of Topic 4.5 — Exam & Revision Pack

#### HINGLISH SUMMARY

* **Propositional Logic ki kami:** PL poore sentence ko ek hi letter (`P`) maan leta hai, isliye hum *"All boys like cricket"* jaise general sentences nahi likh paate.


* **First-Order Logic (Predicate Logic):** Yeh sentence ko **Objects/Constants** (`Rahul`, `Richard`), **Variables** (`x, y`), aur **Predicates** (`like(x, cricket)`) mein todta hai.


* **Atomic Structure:** Ek predicate aur bracket ke andar likhe items ko atomic structure kehte hain, jaise `Crown(Richard)`. Jab tak variable `x` ko koi value nahi milti, predicate na True hota hai na False.


* **Do Quantifiers:**
1. **Universal ($\forall$):** Matlab **"Sabhi ke liye"** (*For all*). Iske saath hamesha **$\rightarrow$** lagta hai.


2. **Existential ($\exists$):** Matlab **"Kam se kam ek ke liye"** (*There exists / For some*). Iske saath hamesha **$\wedge$** lagta hai.





---

#### VTU 8-MARK EXAM QUESTION

**Q. Explain the limitations of Propositional Logic and show how First-Order Predicate Logic overcomes them. Define Predicates, Variables, Atomic Structures, and explain Universal and Existential Quantifiers with syntax and examples. (8 Marks)**

---

#### COMPLETE 8-MARK ANSWER

**1. Limitations of Propositional Logic & Need for FOL (2 Marks)**

* Propositional Logic (PL) treats entire declarative sentences as indivisible atomic propositions (`True` or `False`), which makes it impossible to represent objects, properties, relations, or general rules over a group of objects.


* **First-Order Logic (FOL / First-Order Predicate Language)** overcomes this by decomposing statements into objects, predicates, variables, and quantifiers.



**2. Predicates, Variables & Atomic Structures (3 Marks)**

* **Predicates:** Statements involving variables that express a property of an object or a relationship between objects. A predicate is neither true nor false until specific values are assigned to its variables.


* **Variables & Constants:** Constants denote specific objects (e.g., `Richard`, `cricket`), while variables ($x, y$) represent general objects in a domain.


* **Atomic Structures:** An atomic structure is formed from a predicate symbol optionally followed by a parenthesized list of terms/items.


* *Examples:* `Crown(Richard)` (True), `OnHead(John, Richard)` (True).




* **Logical Connectives:** FOL uses the same five connectives as PL: $\wedge, \vee, \neg, \rightarrow, \leftrightarrow$.



**3. Quantifiers in First-Order Logic (3 Marks)**
Quantifiers specify how many elements in a domain satisfy a given property:

1. **Universal Quantifier ($\forall$):**
* **Meaning:** *"For all"* or *"For every"*.


* **General Form:** $\forall x \; P(x)$ — States that $P(x)$ is true for every $x$ in the given domain.


* **Example:** *All boys like cricket* $\rightarrow$ $\forall x : \text{boys}(x) \rightarrow \text{like}(x, \text{cricket})$.




2. **Existential Quantifier ($\exists$):**
* **Meaning:** *"There exists"* or *"For some"*.


* **General Form:** $\exists x \; P(x)$ — Asserts that at least one element $x$ in the domain satisfies $P(x)$.


* **Example:** *Some boys like football* $\rightarrow$ $\exists x : \text{boys}(x) \wedge \text{like}(x, \text{football})$.





---

#### MEMORY TRICK & QUICK REVISION

* **Quantifier Pairing Rule (Never Forget!):**
* **$\forall$** (All) always pairs with **$\rightarrow$** (Arrow)


* **$\exists$** (Some) always pairs with **$\wedge$** (AND)




* **Symbol Hint:** Upside-down **A** ($\forall$) = **A**ll; Backward **E** ($\exists$) = **E**xists.



---

### Progress Tracker

* **Completed Topics:** 5 / 9 (**4.1**, **4.2**, **4.3**, **4.4**, **4.5 First Order Logic: Representation, Syntax & Semantics** — *Completed!*)
* **Current Topic:** Ready to start **4.6 Using First Order Logic**
* **Remaining Topics:** 4 topics
* **Overall Completion:** **56%**

Type **NEXT** whenever you are ready for **Topic 4.6: Using First Order Logic**!

## Topic 4.6: Using First Order Logic (Complete Topic)

### 1. Simple Meaning

In this topic, we learn how to **translate normal English sentences into First-Order Logic (FOL)** using predicates, constants, variables, connectives, and quantifiers ($\forall$ and $\exists$), and how to write **equivalent quantifier statements**.

---

### 2. Three Golden Rules for Translating English to FOL

Before looking at the examples, remember these 3 simple patterns from your PDF and class notes:

1. **"All / Every" ($\forall$)** always uses **Implication ($\rightarrow$)**:



$$\forall x : \text{Category}(x) \rightarrow \text{Property}(x)$$


2. **"Some / At least one" ($\exists$)** always uses **Conjunction ($\wedge$)**:



$$\exists x : \text{Category}(x) \wedge \text{Property}(x)$$


3. **"No / None"** uses **$\forall$** with a **negated ($\neg$)** conclusion:



$$\forall x : \text{Category}(x) \rightarrow \neg \text{Property}(x)$$



---

### 3. Solved English-to-FOL Translations (From PDF Pages 9, 11–12 & Class Notes Page 7)

#### Group A: Simple Statements Without Quantifiers (Specific Names)

| English Statement | First-Order Logic Representation | How It Works |
| --- | --- | --- |
| **1. Rahul did not scold Rama.** | $\neg \text{Scold}(\text{Rahul}, \text{Rama})$ | Negation ($\neg$) applied to relation `Scold` |
| **2. Rahul eats Orange Biscuits.** | $\text{Eat}(\text{Rahul}, \text{Biscuits}) \wedge \text{color}(\text{Biscuits}, \text{Orange})$ | Two facts joined by AND ($\wedge$) |
| **3. Rahul watches channel300 or channel400.** | $\text{Watches}(\text{Rahul}, \text{channel300}) \vee \text{Watches}(\text{Rahul}, \text{channel400})$ | Two choices joined by OR ($\vee$) |
| **4. If Rahul buys mobile then color is pink.** | $\text{Buys}(\text{Rahul}, \text{mobile}) \rightarrow \text{color}(\text{mobile}, \text{pink})$ | "If... then..." uses $\rightarrow$ |
| **5. Rahul becomes happy iff Rama eats biscuits.** | $\text{Becomes}(\text{Rahul}, \text{happy}) \leftrightarrow \text{eats}(\text{Rama}, \text{Biscuits})$ | "iff" (if and only if) uses $\leftrightarrow$ |

---

#### Group B: Statements Using Universal ($\forall$) and Existential ($\exists$) Quantifiers

| English Statement | First-Order Logic Representation | Step-by-Step Meaning |
| --- | --- | --- |
| **1. All boys like cricket.** | $\forall x : \text{boys}(x) \rightarrow \text{like}(x, \text{cricket})$ | For all $x$, if $x$ is a boy, then $x$ likes cricket. |
| **2. Some boys like football.** | $\exists x : \text{boys}(x) \wedge \text{like}(x, \text{football})$ | There exists an $x$ who is a boy AND likes football. |
| **3. Some girls hate football.** | $\exists x : \text{girls}(x) \wedge \text{hate}(x, \text{football})$ | There exists an $x$ who is a girl AND hates football. |
| **4. All girls like pink.** | $\forall x : \text{girls}(x) \rightarrow \text{like}(x, \text{pink})$ | For all $x$, if $x$ is a girl, then $x$ likes pink. |
| **5. All kings are persons.** | $\forall x : \text{kings}(x) \rightarrow \text{persons}(x)$ | For all $x$, if $x$ is a king, then $x$ is a person. |
| **6. Every person who buys policy is smart.** | $\forall x \forall y : \text{person}(x) \wedge \text{policy}(y) \wedge \text{buys}(x, y) \rightarrow \text{smart}(x)$ | If $x$ is a person, $y$ is a policy, and $x$ buys $y$, then $x$ is smart. |
| **7. No person buys expensive policy.** | $\forall x \forall y : \text{person}(x) \wedge \text{policy}(y) \wedge \text{expensive}(y) \rightarrow \neg \text{buys}(x, y)$ | If $x$ is a person and $y$ is an expensive policy, then $x$ does NOT buy $y$. |

---

### 4. Quantifier Equivalences: Connecting $\forall$ and $\exists$ (From Class Notes Page 7)

Your teacher highlighted how **"Everyone does X"** means the exact same thing as **"There is NO ONE who does NOT do X"**.

* **General Rule:**

$$\forall x \; P(x) \equiv \neg \exists x \; \neg P(x)$$


* **Solved Examples from Your Class Notes (Page 7):**
1. **Everyone likes fruit:**

$$\forall x \; \text{likes}(x, \text{fruit}) \equiv \neg \exists x \; \neg \text{likes}(x, \text{fruit})$$


2. **Everyone likes ice cream:**

$$\forall x \; \text{likes}(x, \text{icecream}) \equiv \neg \exists x \; \neg \text{likes}(x, \text{icecream})$$


3. **Everyone loves books:**

$$\forall x \; \text{loves}(x, \text{books}) \equiv \neg \exists x \; \neg \text{loves}(x, \text{books})$$








---

### End of Topic 4.6 — Exam & Revision Pack

#### HINGLISH SUMMARY

* **English se First-Order Logic (FOL) banane ke 3 golden rules:**
1. Agar sentence mein **"All / Every"** aaye toh **$\forall$** ke saath **$\rightarrow$** lagao.


2. Agar sentence mein **"Some"** aaye toh **$\exists$** ke saath **$\wedge$** lagao.


3. Agar sentence mein **"No / None"** aaye toh **$\forall$** lagakar last mein **$\neg$** (NOT) lagao.




* **Quantifier Equivalence (Class Notes Page 7):** *"Sabhi ko books pasand hain"* ($\forall x \; \text{loves}(x, \text{books})$) aur *"Aisa koi nahi hai jise books pasand na hon"* ($\neg \exists x \; \neg \text{loves}(x, \text{books})$) dono bilkul barabar ($\equiv$) hain.



---

#### VTU 8-MARK EXAM QUESTION

**Q. Explain how Universal ($\forall$) and Existential ($\exists$) quantifiers are used to represent English statements in First-Order Logic. Convert the following statements into FOL and write the equivalent quantifier expressions using negation: (8 Marks)**

1. All boys like cricket.
2. Some boys like football.
3. Every person who buys a policy is smart.
4. No person buys an expensive policy.
5. Everyone loves books (also write its equivalent form using $\exists$).

---

#### COMPLETE 8-MARK ANSWER

**1. Using Quantifiers in First-Order Logic (3 Marks)**

* **Universal Quantifier ($\forall$):** Used to represent general rules that apply to every object in a domain ("All", "Every"). It is combined with implication ($\rightarrow$): $\forall x : P(x) \rightarrow Q(x)$.


* **Existential Quantifier ($\exists$):** Used to assert that at least one object in the domain satisfies a condition ("Some", "There exists"). It is combined with conjunction ($\wedge$): $\exists x : P(x) \wedge Q(x)$.


* **Connection between $\forall$ and $\exists$:** Universal statements can be expressed using negated existential quantifiers: $\forall x \; P(x) \equiv \neg \exists x \; \neg P(x)$.



**2. First-Order Logic Representations (5 Marks)**

1. **All boys like cricket:**

$$\forall x : \text{boys}(x) \rightarrow \text{like}(x, \text{cricket})$$


2. **Some boys like football:**

$$\exists x : \text{boys}(x) \wedge \text{like}(x, \text{football})$$


3. **Every person who buys a policy is smart:**

$$\forall x \forall y : \text{person}(x) \wedge \text{policy}(y) \wedge \text{buys}(x, y) \rightarrow \text{smart}(x)$$


4. **No person buys an expensive policy:**

$$\forall x \forall y : \text{person}(x) \wedge \text{policy}(y) \wedge \text{expensive}(y) \rightarrow \neg \text{buys}(x, y)$$


5. **Everyone loves books:**
* Using $\forall$: $\forall x \; \text{loves}(x, \text{books})$
* Equivalent form using $\exists$: $\neg \exists x \; \neg \text{loves}(x, \text{books})$





---

#### MEMORY TRICK & QUICK REVISION

* **"ALL = Arrow ($\forall \dots \rightarrow$)"** | **"SOME = And ($\exists \dots \wedge$)"** | **"NO = Arrow + Not ($\forall \dots \rightarrow \neg$)"**.


* **Flip Rule:** To switch $\forall$ to $\exists$, put **$\neg$ before AND after** the quantifier ($\forall x \; P(x) \equiv \neg \exists x \; \neg P(x)$).



---

### Progress Tracker

* **Completed Topics:** 6 / 9 (**4.1**, **4.2**, **4.3**, **4.4**, **4.5**, **4.6 Using First Order Logic** — *Completed!*)
* **Current Topic:** Ready to start **4.7 Inference in First Order Logic: Propositional Versus First Order Inference**
* **Remaining Topics:** 3 topics
* **Overall Completion:** **67%**

Type **NEXT** whenever you are ready for **Topic 4.7**!

## Topic 4.7: Inference in First Order Logic — Propositional vs. First-Order Inference

### 1. Source Check & Transparency (Important!)

As required by your study rules, let us first look closely at what your three uploaded sources actually contain for Topic 4.7:

* **What IS in your sources:**
* **PDF Part 2 (Page 10):** Mentions that Propositional Logic has disadvantages that are overcome by Predicate Logic (First-Order Logic), because Predicate Logic uses variables and quantifiers ($\forall, \exists$).


* **PDF Part 2 (Pages 13 & 15):** Explains that **Unification** is the key component of all First-Order inference algorithms—without unification (matching variables to values), logic-based AI cannot derive new facts from known rules.


* **Handwritten Notes (Page 7):** Shows a First-Order Logic rule ($\forall x : \text{King}(x) \rightarrow \text{Person}(x)$) alongside specific facts (`Crown(Richard)`, `OnHead(John, Richard)`) and notes how First-Order inference requires matching variables ($x$) with specific constants (`Richard`, `John`).




* **What is MISSING from your sources:**
* A formal side-by-side comparison table or textbook explanation of **Propositionalization** (Universal Instantiation `UI` and Existential Instantiation `EI` rules) is **not present** in your PPT, PDF, or handwritten notes. *(We will strictly stick to what is covered in your sources without inventing outside textbook rules.)*



---

### 2. Core Concept (Based Strictly on Your Sources)

#### Simple Meaning

* **In Propositional Logic Inference:** Every fact is fixed with no variables (e.g., `Sunny`, `Dry Ground`). Inference rules like **Modus Ponens** match exact symbols directly.


* **In First-Order Logic Inference:** Rules contain **variables** and **quantifiers** (e.g., $\forall x : \text{King}(x) \rightarrow \text{Person}(x)$), while facts contain **specific constants** (e.g., `King(John)` or `Crown(Richard)`). Because `x` and `John` do not look identical at first glance, First-Order inference **must first find a variable substitution (Unification)** so the rule and the fact can match and produce a conclusion.



#### Side-by-Side Comparison (From PDF & Handwritten Notes)

| Feature | Propositional Inference | First-Order Inference |
| --- | --- | --- |
| **Basic Unit** | Fixed propositions (`True` / `False`), e.g., `Sunny`. | Predicates with objects & variables, e.g., `King(x)`, `Knows(John, x)`. |
| **Quantifiers** | None. | Uses Universal ($\forall$) and Existential ($\exists$) quantifiers. |
| **How Rules Match Facts** | Direct exact symbol matching (e.g., `Sunny` matches `Sunny -> Dry Ground`). | Requires **Unification** (substituting variables like `{x/John}`) to make expressions identical. |
| **Expressiveness** | Disadvantage: Cannot generalize across many objects. | Advantage: One rule with variables applies to many objects in a domain. |

---

### 3. Simple Example (Combining PDF Page 13 & Notes Page 7)

* **Propositional Inference:**
* Fact: `Sunny`
* Rule: `Sunny -> Dry Ground`
* Direct Match $\rightarrow$ Conclusion: `Dry Ground` (No variables involved).




* **First-Order Inference:**
* Fact: `King(John)`
* Rule: $\forall x : \text{King}(x) \rightarrow \text{Person}(x)$


* Step 1 (Variable Substitution): Replace $x$ with `John` ($\theta = \{x / \text{John}\}$).


* Step 2 (Modus Ponens): Now `King(John)` matches `King(John) -> Person(John)` $\rightarrow$ Conclusion: `Person(John)`.



---

### End of Topic 4.7 — Exam & Revision Pack

#### HINGLISH SUMMARY

* **Source Note:** Aapke PPT, PDF aur handwritten notes mein Propositional vs. First-Order Inference ka detailed textbook comparison (jaise *Propositionalization*, *Universal/Existential Instantiation*) missing hai; sirf basic difference aur **Unification** ka role diya gaya hai.
* **Main Difference:**
* **Propositional Inference** mein koi variables nahi hote (`Sunny -> Dry Ground`), isliye rules aur facts seedha match ho jaate hain.


* **First-Order Inference** mein rules mein **variables aur quantifiers ($\forall, \exists$)** hote hain (jaise $\forall x : \text{King}(x) \rightarrow \text{Person}(x)$), aur facts mein specific names (`John`, `Richard`). Isliye conclusion nikalne se pehle **Unification** (variable ko value se replace karna) zaroori hota hai.





---

#### VTU 8-MARK EXAM QUESTION

**Q. Explain the limitations of Propositional Logic inference and discuss how First-Order Logic inference differs from Propositional inference, highlighting the role of predicates, quantifiers, and unification with suitable examples. (8 Marks)**

---

#### COMPLETE 8-MARK ANSWER

**1. Limitations of Propositional Logic (2 Marks)**

* Propositional Logic (PL) represents knowledge only through indivisible propositions that are either `True` or `False`.


* It cannot represent internal object structures, relationships between objects, or general statements over a domain without writing separate propositions for every single object.



**2. Propositional Inference vs. First-Order Inference (4 Marks)**

* **Propositional Inference:** Operates on fixed propositional symbols without variables or quantifiers. Rules such as Modus Ponens apply directly when exact symbols match (e.g., given `Sunny` and `Sunny -> Dry Ground`, infer `Dry Ground`).


* **First-Order Inference:** Operates on First-Order Predicate Language containing constants, variables, predicates, and quantifiers ($\forall$ and $\exists$).


* Because rules contain variables (e.g., $\forall x : \text{King}(x) \rightarrow \text{Person}(x)$) while facts contain constants (e.g., `King(Richard)`), direct symbol matching is not possible.


* **Role of Unification:** Unification is the essential mechanism in First-Order inference that finds variable substitutions ($\theta$) to make two logical expressions identical so inference rules can derive new conclusions.





**3. Illustrative Example (2 Marks)**

* Given FOL rule: $\forall x : \text{King}(x) \rightarrow \text{Person}(x)$


* Given fact: `King(Richard)`
* By substituting $\theta = \{x / \text{Richard}\}$, the rule instantiates to `King(Richard) -> Person(Richard)`, allowing inference to derive `Person(Richard)`.



---

#### MEMORY TRICK & QUICK REVISION

* **PL vs. FOL Inference in 1 Line:** **PL** = Direct Symbol Match (`Sunny` = `Sunny`); **FOL** = Variable Match via **Unification** (`x` $\rightarrow$ `John`).



---

### Progress Tracker

* **Completed Topics:** 7 / 9 (**4.1**, **4.2**, **4.3**, **4.4**, **4.5**, **4.6**, **4.7 Propositional vs. First-Order Inference** — *Completed!*)
* **Current Topic:** Ready to start **4.8 Unification, Forward Chaining**
* **Remaining Topics:** 2 topics
* **Overall Completion:** **78%**

Type **NEXT** whenever you are ready for **Topic 4.8: Unification & Forward Chaining** (which is covered in complete detail in your PDF Part 2 with 5 solved examples)!

## Topic 4.8: Unification & Forward Chaining (Chunk 1 of 2 — Unification)

Let us divide Topic 4.8 into two crisp, easy chunks:

* **Chunk 1 (Now):** **Unification** (Meaning, 3 Rules, and all 3 Solved Examples from PDF Pages 13–15)
* **Chunk 2 (Next):** **Forward Chaining** (Meaning, Step-by-Step Process, both Solved Examples from PDF Pages 16–19, and Topic 4.8 Exam Pack)

---

### 1. Simple & Technical Meaning of Unification

* **Simple Meaning:** Think of unification as **"Find and Replace" for logic variables**. If you have two logical expressions that look slightly different because one has variables (like `x`, `y`) and the other has names (like `Jane`, `bill`), unification finds the exact replacement values to make both expressions **100% identical**.


* **Technical Meaning (PDF Page 13):** Unification is the process of finding substitutions ($\theta$) for variables that make two predicates or logical expressions identical.


* **Formula:**

$$\text{UNIFY}(p, q) = \theta \quad \text{where} \quad \text{Substitute}(\theta, p) = \text{Substitute}(\theta, q)$$



*(Read $\theta$ as "theta", which is the set of replacements like $\{x / \text{Jane}\}$)*.



---

### 2. Three Conditions (Rules) to Perform Unification (PDF Page 14)

Before unifying two expressions, check these **3 rules** in order:

1. **Same Predicate Name:** The predicate names (symbols) must be the same in both expressions (e.g., both must be `Knows`).


2. **Same Number of Arguments:** Both expressions must have the exact same count of items inside the brackets (e.g., 2 arguments each).


3. **No Conflicting/Similar Variables:** Unification fails if there are two similar/conflicting variables present in the same expression that cannot be consistently substituted.



---

### 3. Three Solved Examples from PDF Pages 14–15 (Step-by-Step)

#### Example 1: `UNIFY(Knows(John, x), Knows(John, Jane))`

1. **Check Predicate Name (Rule 1):** Both have `Knows` $\rightarrow$ **Matches!**
2. **Check Number of Arguments (Rule 2):** First has 2 (`John`, `x`), second has 2 (`John`, `Jane`) $\rightarrow$ **Matches!**
3. **Check Rule 3:** No similar/conflicting variables $\rightarrow$ **Satisfied!**
4. **Compare Arguments & Find Substitution ($\theta$):**
* 1st argument: `John` = `John` (already identical).
* 2nd argument: `x` vs `Jane` $\rightarrow$ Replace variable `x` with constant `Jane` (`x / Jane`).


5. **Final Substitution Set:** $\theta = \{x / \text{Jane}\}$
6. **Verification:** Both expressions become **`Knows(John, Jane)`** (Identical!).



---

#### Example 2: `UNIFY(Knows(John, x), Knows(y, bill))`

1. **Check Predicate & Arguments:** Both use `Knows` with 2 arguments $\rightarrow$ **Matches!**
2. **Compare Arguments & Find Substitution ($\theta$):**
* 1st argument: `John` vs `y` $\rightarrow$ Replace variable `y` with `John` (`y / John`).
* 2nd argument: `x` vs `bill` $\rightarrow$ Replace variable `x` with `bill` (`x / bill`).


3. **Final Substitution Set:** $\theta = \{x / \text{bill}, \; y / \text{John}\}$
4. **Verification:** Both expressions become **`Knows(John, bill)`** (Identical!).



---

#### Example 3: `UNIFY(Knows(John, x), Knows(y, mother(y)))`

1. **Check Predicate & Arguments:** Both use `Knows` with 2 arguments $\rightarrow$ **Matches!**
2. **Compare Arguments & Find Substitution ($\theta$):**
* 1st argument: `John` vs `y` $\rightarrow$ Replace `y` with `John` (`y / John`).
* 2nd argument: `x` vs `mother(y)` $\rightarrow$ Replace `x` with `mother(y)`. Since we just found `y = John`, `mother(y)` becomes **`mother(John)`** (`x / mother(John)`).


3. **Final Substitution Set:** $\theta = \{x / \text{mother(John)}, \; y / \text{John}\}$
4. **Verification:** Both expressions become **`Knows(John, mother(John))`** (Identical!).



---

### Progress Tracker

* **Completed Topics:** 7 / 9 (**4.1** to **4.7**)
* **Current Topic:** 4.8 Unification, Forward Chaining (Chunk 1 of 2 completed — *Next: Forward Chaining + 2 Solved Examples + Topic 4.8 Exam Pack*)
* **Remaining Topics:** 1 full topic (4.9) + second half of 4.8
* **Overall Completion:** **83%**

Type **NEXT** whenever you are ready for Chunk 2 of Topic 4.8 (**Forward Chaining**)!

## Topic 4.8: Unification & Forward Chaining (Chunk 2 of 2 — Forward Chaining)

### 1. Simple & Technical Meaning of Forward Chaining

* **Simple Meaning:** Forward Chaining is like climbing a ladder from the bottom up. You start with the **facts you already know**, apply **If-Then rules** to unlock new facts, and keep going forward until you reach your **goal** (or run out of new facts).


* **Technical Meaning (PDF Page 16):** Forward chaining is a fundamental inference method used in AI rule-based systems, expert systems, and knowledge-based agents. It starts with known facts and repeatedly applies inference rules (such as **Modus Ponens**) to derive new facts until a goal is reached or no more conclusions can be drawn.



```text
[ Known Facts ] ---> ( Match Rules & Apply Modus Ponens ) ---> [ Derive New Facts ]
       ^                                                                |
       |                                                                v
       +------------- ( Add to KB & Repeat Until Goal Reached ) <-------+

```

*Diagram Explanation:* This diagram shows the Forward Chaining cycle: known facts trigger matching rules via Modus Ponens to produce new facts, which are added back into the Knowledge Base until the target goal is proved.

---

### 2. Two Solved Examples from PDF Pages 16–19

#### Example 1: Can John Play Tennis? (PDF Pages 16–17)

* **Goal:** Decide if John can play tennis (`Play Tennis`).


* **Initial Rules & Facts:**
* **Rule $R_1$:** If it is sunny, then the ground is dry (`Sunny -> Dry Ground`)
* **Rule $R_2$:** If the ground is dry, then John can play tennis (`Dry Ground -> Play Tennis`)
* **Initial Known Fact:** `Sunny`





**Step-by-Step Working:**

1. **Start with Initial Knowledge Base:**

$$\text{Facts} = \{\text{Sunny}\}$$


2. **Check Rules & Apply Modus Ponens (Round 1):**
* Fact `Sunny` matches the left side of Rule $R_1$ (`Sunny -> Dry Ground`).
* **Infer new fact:** `Dry Ground`.
* **Update KB:** $\text{Facts} = \{\text{Sunny}, \; \text{Dry Ground}\}$.


3. **Check Rules & Apply Modus Ponens (Round 2):**
* New fact `Dry Ground` matches the left side of Rule $R_2$ (`Dry Ground -> Play Tennis`).
* **Infer new fact:** `Play Tennis`.
* **Update KB:** $\text{Facts} = \{\text{Sunny}, \; \text{Dry Ground}, \; \text{Play Tennis}\}$.


4. **Final Conclusion:** Goal reached! Forward chaining concludes that **John can play tennis**.



---

#### Example 2: Derive All Possible Conclusions (PDF Pages 18–19)

* **Goal:** Derive every possible conclusion from the Knowledge Base.


* **Initial Knowledge Base:**
* **$R_1$:** `Studies Hard -> Pass Exam` *(If a student studies hard, then they pass the exam)*
* **$R_2$:** `Pass Exam -> Graduate` *(If a student passes the exam, then they graduate)*
* **$R_3$:** `Graduate -> Get Job` *(If a student graduates, then they get a job)*
* **$R_4$:** `Studies Hard` *(Known fact: The student studies hard)*





**Step-by-Step Working:**

1. **Step 1 (Initial Fact):** $\text{Facts} = \{\text{Studies Hard}\}$
2. **Step 2 (Apply $R_1$ using Modus Ponens):**
* `Studies Hard` + (`Studies Hard -> Pass Exam`) $\implies$ **Infer:** `Pass Exam`
* Updated $\text{Facts} = \{\text{Studies Hard}, \; \text{Pass Exam}\}$


3. **Step 3 (Apply $R_2$ using Modus Ponens):**
* `Pass Exam` + (`Pass Exam -> Graduate`) $\implies$ **Infer:** `Graduate`
* Updated $\text{Facts} = \{\text{Studies Hard}, \; \text{Pass Exam}, \; \text{Graduate}\}$


4. **Step 4 (Apply $R_3$ using Modus Ponens):**
* `Graduate` + (`Graduate -> Get Job`) $\implies$ **Infer:** `Get Job`
* Updated $\text{Facts} = \{\text{Studies Hard}, \; \text{Pass Exam}, \; \text{Graduate}, \; \text{Get Job}\}$


5. **Final Derived Conclusions:**
1. The student studies hard *(given)*
2. The student passes the exam
3. The student graduates
4. The student gets a job





---

### End of Topic 4.8 — Exam & Revision Pack

#### HINGLISH SUMMARY

* **Unification (Chunk 1):** Do logic expressions ko identical banane ke liye variables ki sahi values ($\theta$) dhoondhne ko Unification kehte hain. Iske **3 rules** hain: (1) Predicate name same hona chahiye, (2) Arguments ki ginti same honi chahiye, aur (3) Same expression mein conflicting/similar variables nahi hone chahiye. Jaise `Knows(John, x)` aur `Knows(John, Jane)` mein $\theta = \{x / \text{Jane}\}$.


* **Forward Chaining (Chunk 2):** Yeh ek data-driven inference method hai jo **known facts se start hota hai** aur baar-baar **Modus Ponens** lagakar rules se naye facts nikalta rehta hai jab tak **goal na mil jaaye**. Jaise `Sunny` $\rightarrow$ `Dry Ground` $\rightarrow$ `Play Tennis`.



---

#### VTU 8-MARK EXAM QUESTION

**Q. Define Unification and state the conditions required for unification with a suitable example. Explain the Forward Chaining inference algorithm and trace its step-by-step execution on a rule-based knowledge base to derive conclusions. (8 Marks)**

---

#### COMPLETE 8-MARK ANSWER

**1. Unification & Conditions (4 Marks)**

* **Definition:** Unification is the process of making two logical expressions or predicates identical by finding suitable substitutions ($\theta$) for their variables:

$$\text{UNIFY}(p, q) = \theta \quad \text{where} \quad \text{Substitute}(\theta, p) = \text{Substitute}(\theta, q)$$





* **Conditions to Perform Unification:**
1. The predicate names (symbols) must be identical in both expressions.


2. The number of arguments in both expressions must be equal.


3. Unification fails if there are two similar/conflicting variables present in the same expression.




* **Example:** $\text{UNIFY}(\text{Knows}(\text{John}, x), \; \text{Knows}(y, \text{mother}(y)))$
* Predicate `Knows` matches and both have 2 arguments.


* Substituting $y / \text{John}$ and $x / \text{mother}(\text{John})$ gives $\theta = \{x / \text{mother}(\text{John}), \; y / \text{John}\}$, making both expressions $\text{Knows}(\text{John}, \text{mother}(\text{John}))$.





**2. Forward Chaining & Step-by-Step Trace (4 Marks)**

* **Definition:** Forward chaining starts with known facts in the Knowledge Base and repeatedly applies inference rules (Modus Ponens) to derive new facts until the goal is reached or no further conclusions can be drawn.


* **Worked Example (Goal: Decide if John can play tennis):**
* **Given KB:** $R_1: \text{Sunny} \rightarrow \text{Dry Ground}$, $R_2: \text{Dry Ground} \rightarrow \text{Play Tennis}$, and Fact: $\text{Sunny}$.


* **Step 1:** Initial $\text{Facts} = \{\text{Sunny}\}$.


* **Step 2:** Match $\text{Sunny}$ with $R_1$ and apply Modus Ponens to infer $\text{Dry Ground}$. Update $\text{Facts} = \{\text{Sunny}, \text{Dry Ground}\}$.


* **Step 3:** Match $\text{Dry Ground}$ with $R_2$ and apply Modus Ponens to infer $\text{Play Tennis}$. Update $\text{Facts} = \{\text{Sunny}, \text{Dry Ground}, \text{Play Tennis}\}$.


* **Result:** Goal reached; John can play tennis.





---

#### MEMORY TRICK & QUICK REVISION

* **Unification 3 Checks ("P-A-V"):** **P**redicate same $\rightarrow$ **A**rgument count same $\rightarrow$ **V**ariables don't conflict.


* **Forward Chaining Direction:** **Facts $\xrightarrow{\text{Modus Ponens}}$ Rules $\xrightarrow{\text{Repeat}}$ Goal**.



---

### Progress Tracker

* **Completed Topics:** 8 / 9 (**4.1**, **4.2**, **4.3**, **4.4**, **4.5**, **4.6**, **4.7**, **4.8 Unification & Forward Chaining** — *Completed!*)
* **Current Topic:** Ready to start the final topic: **4.9 Backward Chaining, Resolution**
* **Remaining Topics:** 1 topic (4.9)
* **Overall Completion:** **89%**

Type **NEXT** whenever you are ready for the final syllabus topic (**Topic 4.9: Backward Chaining & Resolution**)!

## Topic 4.9: Backward Chaining, Resolution

### 1. Source Check & Missing Material Alert (Very Important!)

Before we begin, here is an exact check of what is inside your three uploaded files for Topic 4.9:

* **What IS present in your sources:**
* **Resolution Theorem & Resolvent (Handwritten Notes Page 7):** Your teacher defines the Resolution theorem and explains what a **resolvent** is.


* **Resolution / Disjunctive Syllogism in Action (Handwritten Notes Pages 6 & 8):** Your teacher applies resolution steps inside the Wumpus World proofs to eliminate false possibilities and find the Wumpus ($W_{1,3}$) and Pit ($P_{3,1}$).




* **What is MISSING from all three sources:**
* **Backward Chaining:** Completely missing from the PPT, PDF Part 2 (which stops after Forward Chaining on Page 19), and your handwritten notes.
* **Full CNF Resolution Proofs:** Converting complex First-Order Logic sentences into Conjunctive Normal Form (CNF) and proving contradictions (empty clause $\square$) are not present in your uploaded files.



*(Following your strict study rules, I will teach everything available in your notes for Resolution clearly and will NOT invent outside textbook material for Backward Chaining. If you have another PDF or photo of your notes for Backward Chaining, feel free to share it!)*

---

### 2. Resolution Theorem & Resolvent (From Handwritten Notes Page 7)

#### Simple Meaning

Suppose you have two logical statements that contain **opposite (complementary) pieces**—for example, one statement says "A or B" ($A \vee B$) and another statement says "Not A" ($\neg A$). **Resolution** cancels out the opposite parts ($A$ and $\neg A$) and combines what is left over ($B$) into a brand-new true statement.

#### Teacher's Definition (Notes Page 7)

* **Resolution Theorem:** When we combine existing base statements using logical resolution to derive a new valid statement/proposition, that newly derived statement is called a **resolvent**.



```text
   Base Clause 1:   ( W_1,1  v  W_2,2  v  W_1,3 )
                              |
   Base Clause 2:         ~W_1,1        (Cancels out W_1,1)
                              |
                              v
   Intermediate Resolvent: ( W_2,2  v  W_1,3 )
                              |
   Base Clause 3:         ~W_2,2        (Cancels out W_2,2)
                              |
                              v
   Final Resolvent:          W_1,3      (Confirmed Wumpus location!)

```

*Diagram Explanation:* This diagram shows how Resolution works in your teacher's Wumpus World proof. Each negated literal ($\neg W_{1,1}$ and $\neg W_{2,2}$) cancels its matching positive literal in the disjunction, producing a simpler **resolvent** at each step until only $W_{1,3}$ remains.

---

### 3. Step-by-Step Resolution Problem from Your Class Notes (Pages 6 & 8)

Let us trace your teacher's exact resolution problem from **Page 8** of your handwritten notes:

#### Given Knowledge Base ($KB$):

1. From Stench in room $(1,2)$: $W_{1,1} \vee W_{2,2} \vee W_{1,3}$ *(The Wumpus is in $(1,1)$, $(2,2)$, or $(1,3)$)*


2. From safe start room $(1,1)$: $\neg W_{1,1}$ *(No Wumpus in $(1,1)$)*


3. From No Stench in room $(2,1)$: $\neg (W_{1,1} \vee W_{2,2} \vee W_{3,1})$



#### Step-by-Step Resolution Working:

* **Step 1 (Simplify No-Stench Rule using De Morgan's Law):**

$$\neg (W_{1,1} \vee W_{2,2} \vee W_{3,1}) \equiv \neg W_{1,1} \wedge \neg W_{2,2} \wedge \neg W_{3,1}$$



Using **And-Elimination**, we extract the individual fact: **$\neg W_{2,2}$** *(No Wumpus in $(2,2)$)*.


* **Step 2 (First Resolution / Disjunctive Syllogism):**
* Select Clause 1: $W_{1,1} \vee W_{2,2} \vee W_{1,3}$
* Select Clause 2: $\neg W_{1,1}$
* Complementary literals $W_{1,1}$ and $\neg W_{1,1}$ cancel out.
* **New Resolvent:** $W_{2,2} \vee W_{1,3}$




* **Step 3 (Second Resolution / Disjunctive Syllogism):**
* Select Resolvent: $W_{2,2} \vee W_{1,3}$
* Select Fact: $\neg W_{2,2}$
* Complementary literals $W_{2,2}$ and $\neg W_{2,2}$ cancel out.
* **Final Resolvent (Conclusion):** **$W_{1,3}$** *(The Wumpus is definitely in room $(1,3)$)*.





---

### End of Topic 4.9 (Available Source Content) — Exam & Revision Pack

#### HINGLISH SUMMARY

* **Source Alert:** Aapke teeno uploaded files (PPT, PDF aur handwritten notes) mein **Backward Chaining** aur **CNF Refutation Resolution** missing hain. Notes ke **Page 7** par sirf **Resolution Theorem** aur **Resolvent** ki definition di gayi hai, aur **Pages 6 & 8** par Wumpus World mein Resolution ka use dikhaya gaya hai.


* **Resolution Theorem (Easy Meaning):** Jab hum do logical statements ko milakar (opposite literals jaise $W_{1,1}$ aur $\neg W_{1,1}$ ko cancel karke) ek naya statement nikalte hain, toh us naye derived statement ko **Resolvent** kehte hain.



---

#### VTU 8-MARK EXAM QUESTION (Based on Available Source Material)

**Q. State the Resolution Theorem and define a Resolvent. Using the resolution inference rule, prove step by step how an agent determines the exact location of the Wumpus in a $4 \times 4$ Wumpus World given a Stench in $(1,2)$, no Stench in $(2,1)$, and a safe start square $(1,1)$. *(Note: In a full VTU paper, Backward Chaining is also frequently paired with Resolution—check your missing class notes for Backward Chaining.)* (8 Marks)**

---

#### COMPLETE 8-MARK ANSWER (Source-Grounded Portion)

**1. Resolution Theorem & Resolvent (2 Marks)**

* **Resolution Theorem:** Resolution is a logical inference rule that combines existing base statements containing complementary literals to derive a new valid logical statement.


* **Resolvent:** The new proposition or logical statement obtained after applying the resolution rule to parent statements is called a **resolvent**.



**2. Knowledge Base Formulation for Wumpus World (2 Marks)**

* $W_{i,j}$: Wumpus is in square $(i,j)$; $S_{i,j}$: Stench is perceived in square $(i,j)$.


* **Given Facts & Rules:**
1. $\neg W_{1,1}$ *(Start square $(1,1)$ is safe)*


2. $S_{1,2} \rightarrow (W_{1,1} \vee W_{2,2} \vee W_{1,3})$ and $S_{1,2}$ is True $\implies W_{1,1} \vee W_{2,2} \vee W_{1,3}$


3. $\neg S_{2,1}$ and $S_{2,1} \leftrightarrow (W_{1,1} \vee W_{2,2} \vee W_{3,1}) \implies \neg(W_{1,1} \vee W_{2,2} \vee W_{3,1})$





**3. Step-by-Step Resolution Proof (4 Marks)**

| Step | Declarative Statement | Justification |
| --- | --- | --- |
| 1 | $\neg W_{1,1}$ | Given in $KB$ |
| 2 | $W_{1,1} \vee W_{2,2} \vee W_{1,3}$ | Stench rule for $(1,2)$ |
| 3 | $\neg(W_{1,1} \vee W_{2,2} \vee W_{3,1})$ | No-stench percept at $(2,1)$ |
| 4 | $\neg W_{1,1} \wedge \neg W_{2,2} \wedge \neg W_{3,1}$ | De Morgan's Law on Step 3 |
| 5 | $\neg W_{2,2}$ | And-Elimination on Step 4 |
| 6 | $W_{2,2} \vee W_{1,3}$ | **Resolution** (Step 1 & Step 2; $W_{1,1}$ cancels $\neg W_{1,1}$) |
| 7 | **$W_{1,3}$** | **Resolution** (Step 5 & Step 6; $W_{2,2}$ cancels $\neg W_{2,2}$) |

**Conclusion:** The final resolvent $W_{1,3}$ confirms that the Wumpus is located in square $(1,3)$.

---

#### MEMORY TRICK & QUICK REVISION

* **Resolution Rule:** Opposite signs cancel out ($P \vee Q$ with $\neg P \implies Q$), and the leftover piece ($Q$) is the **Resolvent**.



---

### Progress Tracker

* **Completed Topics:** 8 / 9 (**4.1** through **4.8** fully completed)
* **Current Topic:** **4.9 Backward Chaining, Resolution** — *All available Resolution material from your notes is taught! Backward Chaining & CNF Resolution are missing from your uploaded sources and still require clarification/notes if needed for your exam.*
* **Remaining Topics:** 0 unvisited topics (only missing source content in 4.9)
* **Overall Completion:** **94%** *(8.5 / 9 topics covered from your provided files)*

What would you like to do next?

1. Share any remaining notes/images for **Backward Chaining** to reach **100%**, OR
2. Type **`REVISION`** for a complete Module 4 master cheat-sheet, OR
3. Type **`QUIZ`** to test yourself with VTU-style practice questions!

Got it! Here are the remaining parts of **Topic 4.9 (Backward Chaining & CNF Resolution)** explained simply, concisely, and straight to the point for your VTU exam.

---

## Topic 4.9 (Part 2): Backward Chaining & CNF Resolution

### 1. Backward Chaining (Goal-Driven Inference)

#### Simple & Technical Meaning

* **Simple Meaning:** Forward Chaining starts from **Facts** and climbs up to the **Goal**. **Backward Chaining** works in reverse—it starts from the **Goal (Question)** and works backward through the rules to check if the **Known Facts** support it.
* **Technical Meaning:** A **goal-driven** (top-down) inference method that starts with the query/goal, finds rules whose right-hand side (consequent) matches the goal, breaks the goal into smaller **subgoals**, and recursively checks if those subgoals match known facts in the Knowledge Base.

```text
[ Goal: Play Tennis? ]
         |  (Matches R2: Dry Ground -> Play Tennis)
         v
[ Subgoal: Dry Ground? ]
         |  (Matches R1: Sunny -> Dry Ground)
         v
[ Subgoal: Sunny? ] ---> YES! (Found in Known Facts -> Goal Proved!)

```

*Diagram Explanation:* Backward chaining starts at the top goal (`Play Tennis`), traces backward through matching rules (`R2` then `R1`) to create subgoals, and succeeds once it hits the known fact (`Sunny`).

#### Step-by-Step Solved Example

Using the same Knowledge Base from earlier:

* **Rules:** $R_1: \text{Sunny} \rightarrow \text{Dry Ground}$, $\quad R_2: \text{Dry Ground} \rightarrow \text{Play Tennis}$
* **Known Fact:** $\text{Sunny}$
* **Goal to Prove:** $\text{Play Tennis}$

1. **Start at Goal:** We want to prove `Play Tennis`. Is it already in Facts? No.
2. **Find Matching Rule:** Look for a rule ending with `Play Tennis` $\rightarrow$ Rule $R_2$ (`Dry Ground -> Play Tennis`).
3. **Create Subgoal 1:** To prove `Play Tennis`, we must first prove `Dry Ground`. Is `Dry Ground` in Facts? No.
4. **Find Matching Rule:** Look for a rule ending with `Dry Ground` $\rightarrow$ Rule $R_1$ (`Sunny -> Dry Ground`).
5. **Create Subgoal 2:** To prove `Dry Ground`, we must first prove `Sunny`.
6. **Check Known Facts:** Is `Sunny` in Facts? **Yes!**
7. **Conclusion:** Since `Sunny` is true, `Dry Ground` is true, so **Goal `Play Tennis` is PROVED**.

#### Forward vs. Backward Chaining (Quick Comparison)

| Feature | Forward Chaining | Backward Chaining |
| --- | --- | --- |
| **Direction** | **Data-driven** (Facts $\rightarrow$ Goal) | **Goal-driven** (Goal $\rightarrow$ Facts) |
| **Approach** | Bottom-up | Top-down |
| **Best Used When** | You want to find all possible conclusions from new data. | You want to verify one specific query/goal quickly. |

---

### 2. Resolution by Refutation (CNF Resolution)

#### Simple Meaning

To prove a statement $\alpha$ using **Resolution**, AI uses a clever trick called **Proof by Contradiction (Refutation)**:

1. Assume the **opposite** of what you want to prove ($\neg \alpha$) and add it to the Knowledge Base.
2. Convert all sentences into **CNF (Conjunctive Normal Form)**—which just means **OR clauses** connected by **AND** (e.g., $(A \vee B) \wedge (\neg B \vee C)$).
3. Keep canceling opposite literals ($B$ and $\neg B$) until you get an **Empty Clause ($\square$)** (a contradiction like $P$ and $\neg P$).
4. Getting $\square$ proves $\neg \alpha$ is impossible, so **$\alpha$ MUST be True!**

#### 4 Quick Steps to Convert Any Sentence to CNF

1. **Eliminate $\leftrightarrow$:** Replace $A \leftrightarrow B$ with $(A \rightarrow B) \wedge (B \rightarrow A)$.
2. **Eliminate $\rightarrow$:** Replace $A \rightarrow B$ with $\neg A \vee B$.
3. **Move $\neg$ Inward (De Morgan's Law):** $\neg(A \wedge B) \equiv \neg A \vee \neg B$ and $\neg(A \vee B) \equiv \neg A \wedge \neg B$.
4. **Distribute $\vee$ over $\wedge$:** $A \vee (B \wedge C) \equiv (A \vee B) \wedge (A \vee C)$.

#### Step-by-Step Solved Example

* **Given KB:**
1. $P \rightarrow Q$ *(If it rains, the road is wet)*
2. $P$ *(It rains)*


* **Goal to Prove:** $Q$ *(The road is wet)*

**Step-by-Step Working:**

1. **Negate the Goal:** Add **$\neg Q$** to the KB.
2. **Convert Everything to CNF Clauses:**
* Clause 1: $P \rightarrow Q \equiv \mathbf{\neg P \vee Q}$
* Clause 2: $\mathbf{P}$
* Clause 3 (Negated Goal): $\mathbf{\neg Q}$


3. **Apply Resolution Step-by-Step:**
* Resolve Clause 1 ($\neg P \vee Q$) and Clause 2 ($P$): $\neg P$ and $P$ cancel $\implies$ **Resolvent 1: $Q$**.
* Resolve Resolvent 1 ($Q$) and Clause 3 ($\neg Q$): $Q$ and $\neg Q$ cancel $\implies$ **Empty Clause ($\square$)**!


4. **Conclusion:** Since assuming $\neg Q$ created a contradiction ($\square$), **$Q$ is PROVED**.

---

### End of Topic 4.9 — Complete Exam & Revision Pack

#### HINGLISH SUMMARY

* **Backward Chaining:** Yeh **goal-driven** method hai jo **Goal se ulta chalta hai** aur rules check karte hue **Known Facts** tak pahunchta hai. Agar saare subgoals facts se match ho jayein, toh goal prove ho jaata hai.
* **Resolution by Refutation:** Kisi goal $\alpha$ ko prove karne ke liye uska ulta ($\neg \alpha$) KB mein daalte hain, saare sentences ko **CNF (OR clauses)** mein badalte hain, aur opposite literals ko cancel karte hain. Agar end mein **Empty Clause ($\square$)** aa jaaye, toh contradiction prove hota hai aur original goal True maana jaata hai.

---

#### VTU 8-MARK EXAM QUESTION

**Q. Explain Backward Chaining and compare it with Forward Chaining. Also explain the steps of Resolution by Refutation with a neat worked example. (8 Marks)**

---

#### COMPLETE 8-MARK ANSWER

**1. Backward Chaining & Comparison with Forward Chaining (4 Marks)**

* **Backward Chaining:** A goal-driven inference algorithm that starts from the target query (goal) and works backward through implication rules, breaking the goal into subgoals until they match known facts in the KB.
* **Comparison:**
* *Forward Chaining* is data-driven (bottom-up: Facts $\rightarrow$ Goal) and derives all possible conclusions.
* *Backward Chaining* is goal-driven (top-down: Goal $\rightarrow$ Facts) and checks only rules relevant to the specific goal.



**2. Resolution by Refutation Steps & Example (4 Marks)**

* **Steps:**
1. Negate the goal ($\neg \alpha$) and add it to the KB.
2. Convert all KB sentences and $\neg \alpha$ into **Conjunctive Normal Form (CNF)** (clauses connected by $\vee$).
3. Repeatedly apply the resolution rule ($\dfrac{A \vee B, \; \neg B \vee C}{A \vee C}$) to cancel complementary literals.
4. If the **Empty Clause ($\square$)** is derived, a contradiction is reached and $\alpha$ is proved.


* **Worked Example:** Prove $Q$ from $KB = \{P \rightarrow Q, \; P\}$.
* **CNF Clauses:** (1) $\neg P \vee Q$, (2) $P$, (3) $\neg Q$ *(negated goal)*.
* **Resolve (1) & (2):** $\neg P \vee Q$ with $P \implies Q$.
* **Resolve result with (3):** $Q$ with $\neg Q \implies \square$ *(Empty Clause)*.
* **Result:** Contradiction obtained; hence **$Q$ is proved**.



---

#### MEMORY TRICK & QUICK REVISION

* **Forward vs. Backward:** **F**orward = **F**acts first | **B**ackward = **B**ack from Goal.
* **Resolution 3-Word Formula:** **Negate $\rightarrow$ CNF $\rightarrow$ Cancel to $\square$**.

---

### Final Module 4 Progress Tracker

* **Completed Topics:** **9 / 9** (**4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9**)
* **Current Topic:** All topics completed!
* **Remaining Topics:** 0
* **Overall Module Completion:** **100%**

Congratulations on completing all of **AI Module 4**! Would you like a quick **1-page master revision sheet (`REVISION`)** or a **VTU practice quiz (`QUIZ`)**?

