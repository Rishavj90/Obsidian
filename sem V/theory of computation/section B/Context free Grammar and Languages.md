# Context-Free Grammars and Languages

## 1. Context-Free Grammar (CFG)

### Definition
A CFG is a 4-tuple $G = (V, \Sigma, P, S)$ where:
- $V$ — finite set of **variables** (non-terminals)
- $\Sigma$ — finite set of **terminals**, with $V \cap \Sigma = \emptyset$
- $P$ — finite set of **productions** of the form $A \to \alpha$, where $A \in V$ and $\alpha \in (V \cup \Sigma)^*$
- $S \in V$ — **start symbol**

### Key Points
- Every production has a **single non-terminal** on the left
- Right side can be any string of terminals/non-terminals (including $\varepsilon$)
- More powerful than regular grammars; less powerful than context-sensitive grammars

### Example
$$G = (\{S\}, \{a,b\}, \{S \to aSb \mid \varepsilon\}, S)$$
Generates $L = \{a^n b^n \mid n \ge 0\}$

### Language Class Hierarchy
| Grammar Type | Language Class | Recognizer |
|---|---|---|
| Type 3 (Regular) | Regular | Finite Automaton |
| **Type 2 (Context-Free)** | **Context-Free** | **Pushdown Automaton** |
| Type 1 (Context-Sensitive) | Context-Sensitive | Linear-Bounded Automaton |
| Type 0 (Unrestricted) | Recursively Enumerable | Turing Machine |

```mermaid
flowchart TD
    A[Type 0: Unrestricted] --> B[Type 1: Context-Sensitive]
    B --> C[Type 2: Context-Free]
    C --> D[Type 3: Regular]
    C -.->|Recognized by| E[Pushdown Automaton]
    D -.->|Recognized by| F[Finite Automaton]
```

---

## 2. Context-Free Languages (CFL)

### Definition
A language $L$ is **context-free** if there exists a CFG $G$ such that $L = L(G)$.

### Key Properties
- **Closed under**: union, concatenation, Kleene star, homomorphism, intersection with regular languages
- **NOT closed under**: intersection, complement
- Membership problem decidable: $O(n^3)$ via CYK algorithm

### Derivation Example
For $G: S \to aSb \mid \varepsilon$, string $aabb$:

$$S \Rightarrow aSb \Rightarrow aaSbb \Rightarrow aabb$$

- **Leftmost derivation**: always expand the leftmost non-terminal
- **Rightmost derivation**: always expand the rightmost non-terminal

---

## 3. Parse Trees

### Definition
A **parse tree** is an ordered tree representing a derivation:
- **Root** = start symbol $S$
- **Internal nodes** = non-terminals (application of productions)
- **Leaves** = terminals (left to right = derived string)
- **Yield** = concatenation of leaves

### Structure Rules
- For production $A \to X_1 X_2 \cdots X_k$, node $A$ has children $X_1, \dots, X_k$
- If $A \to \varepsilon$, node $A$ has one child labeled $\varepsilon$

### Example
For $G: S \to aSb \mid \varepsilon$, parse tree of $aabb$:

```mermaid
graph TD
    S1["S"] --> a1["a"]
    S1 --> S2["S"]
    S1 --> b1["b"]
    S2 --> a2["a"]
    S2 --> S3["S"]
    S2 --> b2["b"]
    S3 --> eps["ε"]
```

### Correspondence
| Concept | Meaning |
|---|---|
| Parse tree | Derivation structure (order of expansion ignored) |
| Leftmost derivation | Unique for an **unambiguous** grammar |
| Parse tree ↔ derivation | Many derivations may map to same tree |

### Relationship Diagram
```mermaid
flowchart LR
    G[Grammar G] --> D[Derivations]
    D --> LMD[Leftmost]
    D --> RMD[Rightmost]
    LMD --> PT[Parse Tree]
    RMD --> PT
    PT --> Y[Yield = string w]
    PT --> AMB{Multiple trees?}
    AMB -->|Yes| A[Ambiguous]
    AMB -->|No| U[Unambiguous]
```

### Example (arithmetic grammar)
For $E \to E+E \mid E*E \mid (E) \mid id$, the string $id + id * id$ has **two** parse trees:

```mermaid
graph TD
    subgraph Tree1["Tree 1: (id+id)*id"]
    E1["E"] --- E2["E"] & plus1["+"] & E3["E"]
    E2 --- id1["id"]
    E3 --- E4["E"] & star1["*"] & E5["E"]
    E4 --- id2["id"]
    E5 --- id3["id"]
    end
```

```mermaid
graph TD
    subgraph Tree2["Tree 2: id+(id*id)"]
    F1["E"] --- F2["E"] & plus2["+"] & F3["E"]
    F2 --- id4["id"]
    F3 --- F4["E"] & star2["*"] & F5["E"]
    F4 --- id5["id"]
    F5 --- id6["id"]
    end
```

---

## 4. Ambiguity in Grammar and Languages

### Ambiguous Grammar
A grammar $G$ is **ambiguous** if some string $w \in L(G)$ has **two or more distinct parse trees** (equivalently, two distinct leftmost derivations).

### Ambiguous Language
A **context-free language** $L$ is ambiguous if **every** grammar generating $L$ is ambiguous. Otherwise it is **inherently ambiguous**.

### Key Facts
- Ambiguity is a property of the **grammar** (usually fixable)
- Inherent ambiguity is a property of the **language** (unfixable)
- Example inherently ambiguous: $L = \{a^n b^n c^m d^m \mid n,m \ge 1\} \cup \{a^n b^m c^m d^n \mid n,m \ge 1\}$
- **Undecidable** whether a given CFG is ambiguous

### Comparison
| Aspect | Ambiguous Grammar | Inherently Ambiguous Language |
|---|---|---|
| Fixed by rewriting? | ✅ Usually | ❌ Impossible |
| Decidable? | No (checking ambiguity is undecidable) | No |
| Example | $E \to E+E \mid E*E \mid id$ | $\{a^n b^n c^m d^m\} \cup \{a^n b^m c^m d^n\}$ |

### Classic Ambiguous Grammar & Fix
**Ambiguous:**
$$E \to E + E \mid E * E \mid (E) \mid id$$

**Unambiguous (precedence-encoded):**
$$E \to E + T \mid T, \quad T \to T * F \mid F, \quad F \to (E) \mid id$$

This enforces $*$ binds tighter than $+$, and both are left-associative.

### Decision Flow
```mermaid
flowchart TD
    A[String w in L G] --> B{How many parse trees?}
    B -->|Exactly 1| C[Grammar unambiguous for w]
    B -->|2 or more| D[Grammar ambiguous for w]
    D --> E{Can we rewrite G?}
    E -->|Yes| F[Use equivalent unambiguous grammar]
    E -->|No, all grammars ambiguous| G[Language is inherently ambiguous]
```

---

## 5. Construction of Reduced Grammars

### Motivation
A **reduced grammar** has **no useless symbols** — symbols that never contribute to deriving strings of terminals. This simplifies analysis, parsing, and proofs.

### Useless Symbols
A symbol $X$ is **useless** in $G$ if it never appears in any successful derivation $S \Rightarrow^* w$ with $w \in \Sigma^*$. Two conditions define usefulness:

1. **Generating**: $X \Rightarrow^* w$ for some $w \in \Sigma^*$ (X can produce terminals)
2. **Reachable**: $S \Rightarrow^* \alpha X \beta$ for some $\alpha, \beta$

A symbol is **useful** iff it is **both generating and reachable**.

### Reduction Algorithm (Two Phases)

**Phase 1 — Remove non-generating symbols:**
1. Initialize $G_1 = \emptyset$
2. Repeat: add $A$ to $G_1$ if $A \to \alpha$ and all symbols in $\alpha$ are in $G_1 \cup \Sigma$
3. Keep only productions using symbols in $G_1 \cup \Sigma$

**Phase 2 — Remove unreachable symbols:**
1. Start with $\{S\}$
2. Add any symbol appearing in RHS of a production of a marked non-terminal
3. Keep only marked symbols and their productions

> ⚠️ **Order matters**: Phase 1 must precede Phase 2 (removing non-generating first avoids leaving unreachable non-terminals).

### Flowchart
```mermaid
flowchart TD
    A[Original Grammar G] --> B[Phase 1: Find generating symbols]
    B --> C[Keep only generating nonterminals & their productions]
    C --> D[Phase 2: Find reachable symbols from S]
    D --> E[Keep only reachable nonterminals & productions]
    E --> F[Reduced Grammar G']
    F --> G{Any useless symbols left?}
    G -->|No| H[Done: G' is reduced]
    G -->|Yes| B
```

### Example
$$G: S \to AB \mid a, \quad A \to aA, \quad B \to bB, \quad C \to c$$

**Phase 1 (generating):**
- $S \to a$ ⇒ $S$ generating
- $A \to aA$ — never terminates ⇒ $A$ NOT generating
- $B$ NOT generating (only $B \to bB$)
- $C \to c$ ⇒ $C$ generating
- Remove $A, B$ and $S \to AB$: leaves $S \to a,\ C \to c$

**Phase 2 (reachable):**
- From $S$: only $a$ (terminal). $C$ unreachable.
- Remove $C$: **Reduced grammar:** $S \to a$

### Preserved Properties
| Property | Preserved by reduction? |
|---|---|
| Language $L(G)$ | ✅ Exactly the same |
| Emptiness of $L(G)$ | ✅ |
| Finiteness of $L(G)$ | ✅ |
| Ambiguity | ⚠️ May change (usually not introduced, but can be affected) |

### Grammar Simplification Pipeline
```mermaid
flowchart LR
    A[Any CFG] --> B[Remove ε-productions]
    B --> C[Remove unit productions A→B]
    C --> D[Remove useless symbols]
    D --> E[Reduced / Simplified CFG]
```

---

## 6. Master Webchart

```mermaid
mindmap
  root((CFG & CFL))
    CFG Definition
      4-tuple V Σ P S
      Single nonterminal LHS
      Example a^n b^n
    CFL
      Generated by CFG
      Closed under union concat star
      Not closed under intersection complement
      Membership O n^3 CYK
    Parse Trees
      Root = S
      Internal = nonterminals
      Leaves = terminals
      Yield = derived string
      Leftmost/Rightmost derivations
    Ambiguity
      Grammar ambiguous: 2+ trees
      Language ambiguous: all grammars ambiguous
      Inherently ambiguous languages
      Undecidable to test
      Fix via precedence levels
    Reduced Grammars
      Useless = nongenerating or unreachable
      Phase 1 remove nongenerating
      Phase 2 remove unreachable
      Preserves language
```
