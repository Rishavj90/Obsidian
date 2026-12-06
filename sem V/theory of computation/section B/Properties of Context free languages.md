# Properties of Context-Free Languages: Normal Forms

## 1. Why Normal Forms?

- **Standardization**: Every CFG can be rewritten into an equivalent grammar with a fixed, simple production structure.
- **Algorithmic convenience**: Normal forms simplify proofs (e.g., pumping lemma) and enable parsing algorithms (CYK requires CNF).
- **Key trade-off**: Normal forms simplify the *grammar*, not necessarily the *language*—the generated language is preserved exactly.

| Normal Form | Production Shape | Primary Use |
|---|---|---|
| **Chomsky Normal Form (CNF)** | $A \to BC$ or $A \to a$ (plus $S \to \varepsilon$) | CYK parsing, pumping lemma proofs |
| **Greibach Normal Form (GNF)** | $A \to a\alpha$ where $a \in \Sigma$, $\alpha \in V^*$ | Real-time PDA construction, no left recursion |

```mermaid
flowchart LR
    A[Any CFG G] --> B[CNF]
    A --> C[GNF]
    B --> D["A → BC | a"]
    C --> E["A → aα"]
    B -.->|CYK Algorithm| F[O n³ membership]
    C -.->|Real-time PDA| G[Non-deterministic parser]
```

---

## 2. Chomsky Normal Form (CNF)

### Definition
A CFG is in **Chomsky Normal Form** if every production is one of:
- $A \to BC$ (two non-terminals, neither is the start symbol)
- $A \to a$ (single terminal)
- $S \to \varepsilon$ (only if $\varepsilon \in L(G)$, and $S$ is the start symbol)

### Key Facts
- **Every CFG** has an equivalent CNF grammar 
- **Derivation length**: For $w \in L(G)$ with $|w| = n > 0$, any derivation has exactly $2n - 1$ steps 
- **Grammar size**: CNF conversion may square the grammar size 

### Conversion Algorithm (Order Matters)

```mermaid
flowchart TD
    S1[Step 1: New start symbol S₀ → S] --> S2[Step 2: Eliminate ε-productions]
    S2 --> S3[Step 3: Eliminate unit productions A → B]
    S3 --> S4[Step 4: Replace terminals in mixed RHS]
    S4 --> S5[Step 5: Break long RHS into binary]
    S5 --> DONE[CNF Grammar]
```

### Step-by-Step Example
Original grammar: $S \to aXbY$, $X \to aX \mid \varepsilon$, $Y \to bY \mid \varepsilon$ 

**Step 1** — Eliminate $\varepsilon$-productions:
$$S \to aXbY \mid abY \mid aXb \mid ab, \quad X \to aX \mid a, \quad Y \to bY \mid b$$

**Step 2** — Replace terminals in mixed RHS with new non-terminals:
$$S \to AXBY \mid ABY \mid AXB \mid AB, \quad X \to AX \mid a, \quad Y \to BY \mid b, \quad A \to a, \quad B \to b$$

**Step 3** — Break long RHS into binary productions:
$$S \to AU \mid AV \mid AW \mid AB$$
$$U \to XV, \quad V \to BY, \quad W \to XB$$
$$X \to AX \mid a, \quad Y \to BY \mid b, \quad A \to a, \quad B \to b$$

### CNF Elimination Rules Summary

| Problem | Fix |
|---|---|
| Start symbol on RHS | Add new start $S_0 \to S$ |
| $\varepsilon$-production $A \to \varepsilon$ | Find nullable symbols; add variants omitting them |
| Unit production $A \to B$ | Substitute all productions of $B$ into $A$ |
| Terminal mixed with non-terminals | Introduce $N_a \to a$ for each terminal |
| RHS length $> 2$ | Chain binary non-terminals: $A \to X_1 Y_1$, $Y_1 \to X_2 Y_2$, … |

---

## 3. Greibach Normal Form (GNF)

### Definition
A CFG is in **Greibach Normal Form** if every production is one of:
- $A \to a\alpha$ where $a \in \Sigma$ and $\alpha \in V^*$
- $S \to \varepsilon$ (only if $\varepsilon \in L(G)$)

That is, every production (except possibly $S \to \varepsilon$) starts with **exactly one terminal**, optionally followed by non-terminals .

### Key Facts
- **Every CFG** has an equivalent GNF grammar 
- **No left recursion**: GNF guarantees no non-terminal is left-recursive, crucial for top-down parsing 
- **Real-time PDA**: GNF directly yields a PDA that reads one input symbol per step 
- **Conversion complexity**: Size increase can be exponential in general; polynomial ($O(|G|^3)$) if starting from CNF 

### Why GNF Matters

| Property | CNF | GNF |
|---|---|---|
| RHS starts with terminal? | No | **Yes** |
| Left recursion possible? | Yes | **No** |
| Derivation depth for string length $n$ | $2n-1$ | $n$ |
| Top-down parsing | Difficult | Natural |

### Conversion Sketch (Eliminate Left Recursion + Substitute)

The core idea: eliminate left recursion using the standard transformation, then repeatedly substitute so every production begins with a terminal.

**Left recursion elimination**: If $A \to A\alpha \mid \beta$, replace with:
$$A \to \beta \mid \beta A', \quad A' \to \alpha \mid \alpha A'$$

**Example** (simplified) :
Original: $S \to XbY$, $X \to aX \mid a$, $Y \to bY \mid a$

**Step 1** — Replace non-leading terminal:
$$S \to XBY, \quad B \to b$$

**Step 2** — Substitute $X$ productions into $S$:
Since $X \to aX \mid a$, substituting gives:
$$S \to aXBY \mid aBY$$

**Step 3** — All productions now start with terminals:
$$S \to aXBY \mid aBY, \quad X \to aX \mid a, \quad Y \to bY \mid a, \quad B \to b$$

### Conversion Flowchart

```mermaid
flowchart TD
    A[Original CFG] --> B[Eliminate ε and unit productions]
    B --> C[Convert to triangular form]
    C --> D[Eliminate left recursion]
    D --> E[Substitute so each RHS starts with terminal]
    E --> F{All productions A → aα?}
    F -->|Yes| G[GNF Grammar]
    F -->|No| E
```

---

## 4. CNF vs GNF: Comparison

| Aspect | CNF | GNF |
|---|---|---|
| **Production form** | $A \to BC$ or $A \to a$ | $A \to a\alpha$ |
| **RHS starts with** | Non-terminal (mostly) | **Terminal** |
| **$\varepsilon$-productions** | Only $S \to \varepsilon$ | Only $S \to \varepsilon$ |
| **Left recursion** | Possible | **Impossible** |
| **Derivation depth** | $2n - 1$ for length $n$ | $n$ for length $n$ |
| **Primary application** | CYK algorithm, pumping lemma | Real-time PDA, top-down parsing |
| **Conversion difficulty** | Straightforward, mechanical | Requires left-recursion elimination |
| **Size blowup** | $O((G)^2)$ | $O((G)^3)$ from CNF; exponential in the worst case |

### Relationship Diagram

```mermaid
flowchart TD
    G[Any CFG] --> CNF[Chomsky Normal Form]
    G --> GNF[Greibach Normal Form]
    CNF -->|CYK| MEM[Membership: O n³]
    CNF -->|Bounded derivation| PUMP[Pumping Lemma proofs]
    GNF -->|No left recursion| TOP[Top-down deterministic parsing]
    GNF -->|1 terminal per step| RTPDA[Real-time PDA]
    CNF -.->|Can convert to| GNF
    GNF -.->|Can convert to| CNF
```

---

## 5. Master Webchart: Normal Forms in Context

```mermaid
mindmap
  root((CFL Normal Forms))
    Why Normal Forms
      Standardized structure
      Enables algorithms
      Preserves language exactly
    Chomsky Normal Form
      A → BC or A → a
      S → ε only if needed
      Conversion steps in order
        New start symbol
        Remove ε-productions
        Remove unit productions
        Isolate terminals
        Binarize long RHS
      Applications
        CYK O n³ parsing
        Pumping lemma proofs
        Derivation length 2n-1
    Greibach Normal Form
      A → aα
      Always starts with terminal
      No left recursion
      Conversion
        Eliminate left recursion
        Triangular form
        Substitute heads
      Applications
        Real-time PDA
        Top-down parsing
        Depth n derivations
    Comparison
      CNF: binary branching
      GNF: terminal-first
      Both preserve CFL
      Both allow S → ε
```
