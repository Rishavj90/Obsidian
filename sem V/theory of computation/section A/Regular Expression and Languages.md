# Regular Expressions and Regular Languages

## 1. Regular Expressions

### Definition
A **regular expression (regex)** over alphabet $\Sigma$ is defined recursively:
- $\emptyset$ — empty language
- $\varepsilon$ — empty string
- $a \in \Sigma$ — singleton language $\{a\}$
- If $r_1, r_2$ are regexes: $r_1 + r_2$ (union), $r_1 r_2$ (concatenation), $r_1^*$ (Kleene star)

### Operator Precedence
$$r_1^* \succ r_1 r_2 \succ r_1 + r_2$$

### Examples
| Regex | Language |
|---|---|
| $a^*$ | $\{\varepsilon, a, aa, aaa, \dots\}$ |
| $(a+b)^*$ | All strings over $\{a,b\}$ |
| $a(a+b)^*b$ | Strings starting with $a$, ending with $b$ |
| $(aa)^*$ | Even-length strings of $a$ |
| $0^*10^*$ | Binary strings with exactly one $1$ |

### Algebraic Identities

| Identity | Rule |
|---|---|
| Union | $r + s = s + r$ |
| Associativity | $(r+s)+t = r+(s+t)$ |
| Distributivity | $r(s+t) = rs + rt$ |
| Identity | $r\varepsilon = \varepsilon r = r$ |
| Annihilator | $r\emptyset = \emptyset r = \emptyset$ |
| Idempotent | $r + r = r$ |
| Star | $(r^*)^* = r^*$ |
| Unfolding | $r^* = \varepsilon + rr^*$ |
| Arden's lemma | $r = s + rt \Rightarrow r = st^*$ |

```mermaid
flowchart TD
    A[Regex r] --> B[Thompson Construction]
    B --> C[ε-NFA]
    C --> D[Subset Construction]
    D --> E[DFA]
    E --> F[Minimization]
    F --> G[Minimal DFA]
    G --> H[State Elimination]
    H --> A
```

---

## 2. Finite Automata and Regular Expressions

### The Fundamental Theorem
> **A language is regular $\iff$ it is described by a regular expression $\iff$ it is accepted by a finite automaton.**

$$\text{Regex} \equiv \text{ε-NFA} \equiv \text{NFA} \equiv \text{DFA}$$

### Equivalence Chain

```mermaid
flowchart TD
    R[Regular Expression] -->|Thompson| E[ε-NFA]
    E -->|Remove ε| N[NFA]
    N -->|Subset Construction| D[DFA]
    D -->|State Elimination| R
    D -->|Minimize| M[Minimal DFA]
    M --> D
```

### 2.1 Regex → ε-NFA (Thompson's Construction)

Each regex operator has a fixed NFA gadget:

| Regex | Construction |
|---|---|
| $\emptyset$ | Two states, no path |
| $\varepsilon$ | Two states, ε-transition |
| $a$ | Two states, transition on $a$ |
| $r_1 + r_2$ | New start → ε-split to both; both → ε-merge |
| $r_1 r_2$ | Connect accept of $r_1$ to start of $r_2$ |
| $r^*$ | Loop back with ε; bypass with ε |

**Key property**: Resulting ε-NFA has **exactly one** accept state, no transitions into start, no transitions out of accept.

### Example
Regex $r = (a+b)^*abb$ — Thompson NFA:

```mermaid
flowchart LR
    S((start)) -->|ε| A1(( ))
    A1 -->|ε| A2(( ))
    A1 -->|ε| B1(( ))
    A2 -->|a| A3(( ))
    B1 -->|b| B2(( ))
    A3 -->|ε| C((loop))
    B2 -->|ε| C
    C -->|ε| A1
    C -->|ε| D(( ))
    D -->|a| E(( ))
    E -->|b| F(( ))
    F -->|b| G(((accept)))
```

### 2.2 ε-NFA → DFA (Subset Construction)

**Key idea**: A DFA state = a **set** of NFA states.

- **Start**: $\varepsilon\text{-closure}(\{q_0\})$
- **Transition**: $\delta_D(S, a) = \varepsilon\text{-closure}\left(\bigcup_{q \in S} \delta_N(q,a)\right)$
- **Accept**: Any DFA state containing an NFA accept state

**Complexity**: Up to $2^n$ DFA states from $n$ NFA states.

### 2.3 DFA → Regex (State Elimination)

**Algorithm:**
1. Add new start $q_s$ and accept $q_f$ with ε-transitions
2. Repeatedly eliminate an intermediate state $q$, adding regex-labeled edges between neighbors
3. When only $q_s, q_f$ remain, the edge label is the regex

**Elimination formula**: When removing $q$ with self-loop $R$, in-edge $P$, out-edge $Q$:
$$\text{new edge} = P \, R^* \, Q$$

### Example
DFA for strings ending in $ab$ over $\{a,b\}$:
$$r = (a+b)^*ab$$

### Comparison Table

| Conversion | Method | Result Size |
|---|---|---|
| Regex → ε-NFA | Thompson | $O(r)$ states |
| ε-NFA → NFA | ε-closure removal | Same states |
| NFA → DFA | Subset construction | Up to $2^n$ states |
| DFA → Regex | State elimination | $O(n^2)$ length worst case |

---

## 3. Properties of Regular Languages

### Characterizations
A language $L$ is regular iff **any** of the following holds:
1. $L = L(r)$ for some regex $r$
2. $L = L(M)$ for some DFA $M$
3. $L = L(M)$ for some NFA $M$
4. $L$ is recognized by a finite monoid / Myhill–Nerode equivalence has finite index
5. $L$ is definable in Monadic Second-Order logic (MSO)

### Key Structural Property — Myhill–Nerode
Define $x \sim_L y$ iff for all $z \in \Sigma^*$: $xz \in L \iff yz \in L$.

> $L$ is regular $\iff$ $\sim_L$ has **finitely many** equivalence classes. The number of classes = number of states in minimal DFA.

### Summary of Properties

| Property | Statement |
|---|---|
| Finite memory | Only bounded information needed |
| Finite index | Myhill–Nerode classes finite |
| Star-free check | Aperiodic monoid criterion |
| Decidable | Membership, emptiness, equivalence all decidable |

---

## 4. Pumping Lemma for Regular Languages

### Statement
If $L$ is regular, then there exists a pumping length $p \ge 1$ such that **every** $w \in L$ with $|w| \ge p$ can be written as:
$$w = xyz$$
satisfying:
1. $|y| \ge 1$ (pump non-trivially)
2. $|xy| \le p$ (pump within first $p$ symbols)
3. $xy^k z \in L$ for all $k \ge 0$

### Intuition
In a DFA with $p$ states, any string of length $\ge p$ revisits a state (pigeonhole). The loop between repeated states can be pumped.

```mermaid
flowchart LR
    Q0((q0)) -->|x| Q1((qi))
    Q1 -->|y| Q1
    Q1 -->|z| Qf(((qf)))
```

### Proof Idea
- DFA has $p$ states
- Path for $w$ has $p+1$ states → some state repeats
- Repeated segment = $y$ (pumpable loop)

---

## 5. Applications of Pumping Lemma

### Purpose
Used to prove a language is **NOT regular** (contrapositive). It **cannot** prove regularity.

### Standard Proof Template
1. **Assume** $L$ is regular with pumping length $p$
2. **Choose** a specific string $w \in L$ with $|w| \ge p$ (cleverly!)
3. **Show** for **every** valid split $w = xyz$, there exists $k$ with $xy^kz \notin L$
4. **Contradiction** → $L$ is not regular

### Worked Example 1: $L = \{a^n b^n \mid n \ge 0\}$

- Assume regular with pumping length $p$
- Choose $w = a^p b^p$ (length $2p \ge p$)
- Any split $w = xyz$ with $|xy| \le p$ means $y = a^j$ for some $j \ge 1$
- Pump down: $xy^0z = a^{p-j}b^p \notin L$ (unequal counts)
- **Contradiction** → $L$ is not regular ∎

### Worked Example 2: $L = \{a^{n^2} \mid n \ge 0\}$

- Choose $w = a^{p^2}$
- $y = a^j$, $1 \le j \le p$
- $xy^2z = a^{p^2+j}$; need check: is $p^2 + j$ a perfect square?
- Since $p^2 < p^2 + j \le p^2 + p < (p+1)^2$, not a square
- **Contradiction** → not regular ∎

### Worked Example 3: $L = \{w \mid \#a(w) = \#b(w)\}$

- Choose $w = a^p b^p$
- $y = a^j$ with $j \ge 1$
- $xy^0z = a^{p-j}b^p$: counts unequal
- **Contradiction** → not regular ∎

### Pumping Lemma Checklist
```mermaid
flowchart TD
    A[Want to prove L NOT regular] --> B[Assume L regular, pumping length p]
    B --> C[Pick clever w ∈ L, length ≥ p]
    C --> D[Consider ALL splits w=xyz satisfying conditions]
    D --> E[Find k with xy^k z ∉ L]
    E --> F{Works for all splits?}
    F -->|Yes| G[Contradiction → L not regular]
    F -->|No, found a split that pumps| H[Try different w]
    H --> C
```

### Common Pitfalls
| Mistake | Fix |
|---|---|
| Proving with **one** split | Must handle **all** valid splits |
| Choosing $w$ too short | Must have $|w| \ge p$ |
| Choosing non-general $w$ | Pick $w$ adversarially based on $p$ |
| Concluding regularity | PL only proves **non**-regularity |

### Generalized Pumping Lemma
For language families with limited memory $k$, there exists $p$ such that $w = x_0 y_1 x_1 y_2 \cdots y_k x_k$ with at least $k+1$ pumpable blocks. For regular languages $k=1$; for CFLs $k=2$ (two pumpable regions with length constraints).

---

## 6. Closure Properties of Regular Languages

### Closed Under (Boolean / Regular Operations)

| Operation | Notation | Result |
|---|---|---|
| Union | $L_1 \cup L_2$ | Regular |
| Intersection | $L_1 \cap L_2$ | Regular |
| Complement | $\overline{L}$ | Regular |
| Difference | $L_1 \setminus L_2$ | Regular |
| Concatenation | $L_1 L_2$ | Regular |
| Kleene star | $L^*$ | Regular |
| Kleene plus | $L^+$ | Regular |
| Reversal | $L^R$ | Regular |
| Homomorphism | $h(L)$ | Regular |
| Inverse homomorphism | $h^{-1}(L)$ | Regular |
| Quotient | $L_1 / L_2$ | Regular |

### NOT Closed Under

| Operation | Counterexample |
|---|---|
| Infinite union | $\bigcup a^n b^n$ — each $\{a^n b^n\}$ finite, union not regular |
| Infinite intersection | Similarly breaks |

> **Key asymmetry**: Regular languages are closed under **all Boolean operations** — unusual among language classes!

### Closure Proof Techniques

| Operation | Proof Method |
|---|---|
| Union | Product construction / regex $r_1 + r_2$ |
| Intersection | Product construction (accept both) |
| Complement | Swap accept/non-accept in DFA |
| Concatenation | ε-NFA with ε from accept₁ to start₂ |
| Kleene star | ε-NFA loopback |
| Reversal | Reverse all edges, swap start/accept |
| Homomorphism | Apply $h$ to each regex symbol |
| Inverse homomorphism | Modified DFA on $h(a)$-transitions |

### Product Construction (Union / Intersection)
Given DFAs $M_1 = (Q_1, \Sigma, \delta_1, q_1, F_1)$, $M_2 = (Q_2, \Sigma, \delta_2, q_2, F_2)$:

$$M = (Q_1 \times Q_2, \Sigma, \delta, (q_1,q_2), F)$$
$$\delta((p,q), a) = (\delta_1(p,a), \delta_2(q,a))$$

- **Union**: $F = \{(p,q) \mid p \in F_1 \text{ or } q \in F_2\}$
- **Intersection**: $F = \{(p,q) \mid p \in F_1 \text{ and } q \in F_2\}$

### Closure Decision Diagram
```mermaid
flowchart LR
    A[Regular Languages] --> B[Closed under]
    A --> C[NOT closed under]
    B --> D[Union]
    B --> E[Intersection]
    B --> F[Complement]
    B --> G[Concatenation]
    B --> H[Star, Reversal]
    B --> I[Homomorphism]
    C --> J[Infinite union]
    C --> K[Infinite intersection]
```

### Application: Proving Non-Regularity via Closure
To show $L$ is not regular:
1. Assume $L$ regular
2. Apply closure operations to reach a known non-regular language $L'$
3. Contradiction

**Example**: $L = \{w \mid \#a(w) = \#b(w)\}$ — intersect with $a^*b^*$:
$$L \cap a^*b^* = \{a^n b^n\}$$ — known non-regular. Since regular ∩ regular = regular, if $L$ were regular then $\{a^n b^n\}$ would be regular. Contradiction.

---

## 7. Minimization of Finite Automata

### Goal
Find the **unique** minimal DFA (up to isomorphism) accepting a given language.

### Why Minimize?
- Fewer states → efficient storage
- Canonical form → test language equivalence
- Reveals structural properties

### The Myhill–Nerode Theorem
> The minimal DFA for a regular language $L$ is **unique** and has exactly as many states as $\sim_L$ has equivalence classes.

$$q \sim_L p \iff \forall z: \delta^*(q,z) \in F \leftrightarrow \delta^*(p,z) \in F$$

### Hopcroft's Partition Refinement Algorithm

**Steps:**
1. **Remove unreachable states** from DFA
2. **Initial partition**: $\{F, Q \setminus F\}$ (accept vs non-accept)
3. **Refine**: Split each block if states behave differently under some symbol
4. **Repeat** until no block splits
5. **Merge** states in each block

### Algorithm Flowchart
```mermaid
flowchart TD
    A[DFA M] --> B[Remove unreachable states]
    B --> C[Partition: F vs Q∖F]
    C --> D{Any block splittable?}
    D -->|Yes| E[Split block by transition behavior]
    E --> D
    D -->|No| F[Merge blocks → minimal DFA]
```

### Example: Minimize the DFA

DFA over $\{a,b\}$ with states $\{A,B,C,D,E,F\}$ accepting even $a$'s and odd $b$'s.

**Initial partition**: Accept $\{C, F\}$, Non-accept $\{A, B, D, E\}$

**Refinement on $a$:** Look at where each goes:
- $A \to B$ (non-accept), $B \to C$ (accept), $D \to B$, $E \to B$
- Refine non-accept into $\{A,D,E\}$ and $\{B\}$

**Continue refinement** on $b$ until no splits. Final minimal DFA has states corresponding to:
- even $a$, even $b$ (accept)
- even $a$, odd $b$
- odd $a$, even $b$
- odd $a$, odd $b$ (accept)

### Table-Filling Algorithm (Alternative)

1. Draw $n \times n$ table, initially unmarked
2. **Mark** pairs $(p, q)$ where one is accept, other is not
3. **Repeat**: Mark $(p,q)$ if $(\delta(p,a), \delta(q,a))$ is marked for some $a$
4. **Stop** when no change
5. Unmarked pairs → merge

### Table-Filling Flowchart
```mermaid
flowchart TD
    A[All state pairs] --> B[Mark accept/non-accept pairs]
    B --> C{Any unmarked pair<br/>with marked successors?}
    C -->|Yes| D[Mark that pair]
    D --> C
    C -->|No| E[Unmarked pairs → merge]
    E --> F[Minimal DFA]
```

### Complexity Comparison

| Algorithm | Time Complexity | Notes |
|---|---|---|
| Table-filling (Moore) | $O(n^2 \cdot \Sigma)$ | Simple, easy to implement |
| Hopcroft | $O(n \log n \cdot \Sigma)$ | Optimal, uses partition refinement |
| Brzozowski | Exponential worst-case | Elegant: reverse→determinize→reverse→determinize |

### Equivalence Testing via Minimization
Two DFAs $M_1, M_2$ are equivalent iff their minimal DFAs are **isomorphic** (structurally identical). This makes language equivalence **decidable** in polynomial time.

### Key Facts
- Minimal DFA is **unique** for a language
- Minimal DFA has **at most** $2^n$ states (worst case from $n$ NFA states)
- Removing unreachable states is **mandatory** before merging
- Non-minimal DFA: multiple correct states but redundant computation

---

## 8. Master Webchart

```mermaid
mindmap
  root((Regular Expressions & Languages))
    Regular Expressions
      Recursive definition
        ∅ ε a
        Union + Concat + Star
      Algebraic identities
        Arden's lemma
        Star properties
      Operator precedence
    Finite Automata ↔ Regex
      Thompson construction
        Regex → ε-NFA
        O r states
      Subset construction
        NFA → DFA
        Up to 2^n states
      State elimination
        DFA → Regex
        Arden's method
      Equivalence chain
    Properties
      Myhill-Nerode theorem
        Finite index
        Unique minimal DFA
      Finite memory
      All decision problems decidable
    Pumping Lemma
      Statement
        w = xyz
        |y| ≥ 1, |xy| ≤ p
        xy^k z ∈ L
      Usage: prove NOT regular
      Template
        Assume regular
        Choose clever w
        All splits fail
        Contradiction
      Examples
        a^n b^n
        a^n²
        Equal counts
    Closure Properties
      Closed
        Union intersection complement
        Concatenation star plus
        Reversal homomorphism
        Inverse homomorphism
        Quotient
      Not closed
        Infinite union
        Infinite intersection
      Product construction
        Union: F1 OR F2
        Intersection: F1 AND F2
    Minimization
      Myhill-Nerode classes
      Hopcroft algorithm
        O n log n
        Partition refinement
      Table-filling
        O n²
        Mark distinguishability
      Remove unreachable first
      Minimal DFA unique
      Equivalence testing
```