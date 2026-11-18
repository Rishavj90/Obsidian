# Pushdown Automata (PDA)

## 1. Pushdown Automaton — Basics

### Definition
A PDA is a 7-tuple $M = (Q, \Sigma, \Gamma, \delta, q_0, Z_0, F)$ where:
- $Q$ — finite set of **states**
- $\Sigma$ — **input alphabet**
- $\Gamma$ — **stack alphabet**
- $\delta$ — transition function
- $q_0 \in Q$ — **start state**
- $Z_0 \in \Gamma$ — **initial stack symbol**
- $F \subseteq Q$ — **accepting states**

### Two Acceptance Modes
- **Final state**: input fully consumed and state $\in F$
- **Empty stack**: stack emptied (regardless of state)

> Both modes are **equivalent** in power.

### Why PDA? — Memory Matters
| Machine | Memory | Power |
|---|---|---|
| Finite Automaton | None | Regular languages |
| **PDA** | **One stack (LIFO)** | **Context-free languages** |
| Turing Machine | Infinite tape | Recursively enumerable |

```mermaid
flowchart LR
    A[Input tape: read-only, one-way] --> C[Finite Control]
    B[Stack: LIFO, push/pop] <--> C
    C --> D{Accept?}
```

---

## 2. Deterministic Pushdown Automaton (DPDA)

### Definition
A PDA is **deterministic** if for every state $q$, input symbol $a$ (or $\varepsilon$), and stack top $Z$, **at most one** transition is possible:

$$\delta(q, a, Z) \text{ has at most one element, and } \delta(q,\varepsilon,Z) \neq \emptyset \Rightarrow \delta(q,a,Z) = \emptyset$$

### Key Rules (Determinism Constraints)
- Exactly **one** move per configuration
- If an $\varepsilon$-move exists for $(q, Z)$, **no** input-consuming move is allowed for the same $(q, Z)$
- No choice between reading and not reading

### Transition Formats
- **Non-deterministic**: $\delta(q, a, Z) = \{(q_1, \gamma_1), (q_2, \gamma_2), \dots\}$
- **Deterministic**: $\delta(q, a, Z) = (q', \gamma)$ — single pair

### Example: $L = \{a^n b^n \mid n \ge 1\}$ (Deterministic)
- Push $a$'s; on first $b$, switch to popping; pop one $A$ per $b$; accept when stack empty.

| State | Input | Stack Top | Move |
|---|---|---|---|
| $q_0$ | $a$ | $Z_0$ | push $A$, stay $q_0$ |
| $q_0$ | $a$ | $A$ | push $A$, stay $q_0$ |
| $q_0$ | $b$ | $A$ | pop $A$, go $q_1$ |
| $q_1$ | $b$ | $A$ | pop $A$, stay $q_1$ |
| $q_1$ | $\varepsilon$ | $Z_0$ | accept (go $q_f$) |

### Example: $L = \{ww^R \mid w \in \{a,b\}^*\}$ (Non-deterministic!)
- Must **guess** the middle of the string $\Rightarrow$ not deterministic.
- This language is **context-free but not deterministic context-free**.

### DPDA vs NPDA — Critical Comparison

| Aspect | DPDA | NPDA |
|---|---|---|
| Transitions per config | At most 1 | Many allowed |
| Acceptance modes | Final state (empty-stack ≡ final state) | Both equivalent |
| Languages | **DCFL** (deterministic CFL) | **CFL** (all context-free) |
| Closure under union | ❌ Not closed | ✅ Closed |
| Closure under complement | ✅ Closed | ❌ Not closed |
| Closure under intersection | ✅ with regular | ✅ with regular |
| Recognizes $ww^R$? | ❌ No | ✅ Yes |
| Equivalent grammar | LR(1)-style / DPDA grammars | All CFGs |

> ⚠️ **Key theorem**: $\text{DCFL} \subsetneq \text{CFL}$. Every DCFL is a CFL, but not every CFL is deterministic.

```mermaid
flowchart TD
    CFL[Context-Free Languages] --> DCFL[Deterministic CFL]
    CFL --> ND[Inherently Non-deterministic CFL]
    DCFL --> EX1["aⁿbⁿ ✅"]
    ND --> EX2["wwᴿ ❌ needs guessing"]
    ND --> EX3["Palindromes over {a,b}"]
```

---

## 3. Equivalence of PDA and CFG

### The Big Theorem
> **A language $L$ is context-free $\iff$ there exists a PDA $M$ such that $L = L(M)$.**

Two directions to prove:
1. **CFG $\Rightarrow$ PDA**: Construct a PDA simulating leftmost derivations
2. **PDA $\Rightarrow$ CFG**: Construct a CFG simulating PDA moves

```mermaid
flowchart LR
    CFG[Context-Free Grammar G] -->|Construction 1| PDA[PDA M]
    PDA -->|Construction 2| CFG2[Context-Free Grammar G']
    CFG -.->|L G = L M| PDA
```

### 3.1 CFG → PDA Construction

**Idea**: Build a **non-deterministic** PDA that simulates a leftmost derivation using the stack.

**Algorithm (single-state, empty-stack acceptance):**
- States: $\{q_0\}$
- Stack alphabet: $\Gamma = V \cup \Sigma$ (non-terminals + terminals)
- Start: push $S$ onto stack
- Transitions:
  - **Expand**: For production $A \to \alpha$, add $\delta(q_0, \varepsilon, A) = \{(q_0, \alpha)\}$ (replace $A$ by $\alpha$ on stack)
  - **Match**: For terminal $a$, add $\delta(q_0, a, a) = \{(q_0, \varepsilon)\}$ (pop matching terminal)

### Flowchart of the Simulation
```mermaid
flowchart TD
    A[Start: push S] --> B{Stack top?}
    B -->|Nonterminal A| C[Guess production A → α]
    C --> D[Replace A with α on stack]
    D --> B
    B -->|Terminal a| E{Input symbol = a?}
    E -->|Yes| F[Pop a, advance input]
    F --> B
    E -->|No| G[Reject]
    B -->|Stack empty| H{Input consumed?}
    H -->|Yes| I[Accept]
    H -->|No| G
```

### Example
For $G: S \to aSb \mid \varepsilon$, PDA transitions:
- $\delta(q_0, \varepsilon, S) = \{(q_0, aSb), (q_0, \varepsilon)\}$
- $\delta(q_0, a, a) = \{(q_0, \varepsilon)\}$
- $\delta(q_0, b, b) = \{(q_0, \varepsilon)\}$

On input $aabb$: push $S$ → expand to $aSb$ → match $a$ → expand $S \to aSb$ → match $a$ → expand $S \to \varepsilon$ → match $b$ → match $b$ → accept.

### 3.2 PDA → CFG Construction

**Idea**: Create non-terminals $[q, A, p]$ meaning "from state $q$ with $A$ on top, reach state $p$ having popped $A$."

**Simplification first**: Convert PDA to **normal form** where:
- Single final state $q_f$, empty stack acceptance
- Every move either **pushes one** or **pops one** symbol

**Productions generated:**
1. **Push**: $\delta(q, a, Z) \ni (r, YZ)$ gives $[q, Z, s] \to a [r, Y, s]$ for all states $s$
2. **Pop**: $\delta(q, a, Z) \ni (r, \varepsilon)$ gives $[q, Z, r] \to a$
3. **Net-zero**: $[q, Z, s] \to [q, Z, r][r, Z, s]$ (split the computation)

**Start symbol**: $S \to [q_0, Z_0, q_f]$

### Correspondence Table
| CFG concept | PDA concept |
|---|---|
| Non-terminal $A$ | Stack symbol $A$ |
| Production $A \to \alpha$ | $\varepsilon$-move replacing $A$ by $\alpha$ |
| Terminal symbol | Input symbol to match |
| Leftmost derivation | Stack-based expansion |
| Derivation tree | Stack contents over time |

### Equivalence Diagram
```mermaid
flowchart TD
    subgraph Grammar Side
    G1[CFG G] --> LM[Leftmost derivations]
    end
    subgraph Automaton Side
    M1[PDA M] --> COMP[Configurations q, w, γ]
    end
    LM <-->|Bidirectional simulation| COMP
    G1 <-->|L G = L M| M1
```

---

## 4. Practical Takeaways

### Summary Table
| Concept | Key Result |
|---|---|
| NPDA | Exactly recognizes **all CFLs** |
| DPDA | Recognizes **DCFL $\subsetneq$ CFL** |
| CFG → PDA | Single-state NPDA via stack simulation of derivations |
| PDA → CFG | Non-terminals as $[q, A, p]$ triples |
| DCFL gap | $ww^R$, palindromes separate DCFL from CFL |
| Closure asymmetry | DCFL closed under complement; CFL not |

### When to Use What
- **Designing a parser**? Use DPDA (deterministic) — real compilers need determinism.
- **Proving language is CF**? Build any NPDA or CFG.
- **Proving language is NOT CF**? Pumping lemma for CFL.
- **Proving language is DCFL**? Give a DPDA directly.

---

## 5. Master Webchart

```mermaid
mindmap
  root((Pushdown Automata))
    PDA Basics
      7-tuple Q Σ Γ δ q₀ Z₀ F
      One LIFO stack
      Acceptance: final state or empty stack
      Equivalent to CFG
    Deterministic PDA
      At most one move per config
      No ε-move conflicts
      DCFL subset of CFL
      Closed under complement
      Not closed under union
    Non-deterministic PDA
      Multiple moves allowed
      All CFLs recognized
      Closed under union
      Not closed under complement
    CFG to PDA
      Single state construction
      Stack holds derivation
      ε-moves expand nonterminals
      Input moves match terminals
    PDA to CFG
      Normal form: push/pop one
      Triples q A p as nonterminals
      Push pop split productions
    Landmark Languages
      aⁿbⁿ deterministic
      wwᴿ non-deterministic
      Palindromes non-deterministic
```