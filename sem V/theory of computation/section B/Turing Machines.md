# Turing Machines

## 1. Definition of Turing Machine

### Formal Definition
A Turing Machine (TM) is a 7-tuple $M = (Q, \Sigma, \Gamma, \delta, q_0, q_{accept}, q_{reject})$ where:
- $Q$ — finite set of **states**
- $\Sigma$ — **input alphabet** (does not contain blank $\sqcup$)
- $\Gamma$ — **tape alphabet**, with $\Sigma \subset \Gamma$ and $\sqcup \in \Gamma$
- $\delta$ — **transition function**:
$$\delta : Q \times \Gamma \to Q \times \Gamma \times \{L, R\}$$
- $q_0 \in Q$ — **start state**
- $q_{accept} \in Q$ — **accepting state**
- $q_{reject} \in Q$ — **rejecting state**, with $q_{accept} \neq q_{reject}$

### Transition Semantics
$$\delta(q, a) = (q', b, D)$$
> In state $q$ reading symbol $a$: **write** $b$, **move** head $D \in \{L, R\}$, **enter** state $q'$.

### Key Components

```mermaid
flowchart LR
    A["Input/Work Tape: infinite, read/write"] <--> B[Finite Control<br/>state q]
    B --> C[Read/Write Head<br/>moves L or R]
    C --> A
```

### Critical Features
- **Infinite tape** in both directions (unbounded memory)
- **Read/write head** moves one cell per step
- **Finite control** — states encode the "program"
- **Deterministic** by default (non-deterministic TMs are equivalent in power)
- May **halt** (accept/reject) or **loop forever** (no answer)

### Configuration (Instantaneous Description)
A snapshot of the TM:
$$u \, q \, a \, v$$
- $u$ — tape content left of head
- $q$ — current state
- $a$ — symbol under head
- $v$ — tape content right of head

### Comparison with Other Machines

| Machine | Memory | Head Movement | Power |
|---|---|---|---|
| Finite Automaton | None | One-way input | Regular |
| PDA | One stack (LIFO) | One-way input | Context-Free |
| **Turing Machine** | **Infinite tape (read/write)** | **Both directions** | **Recursively Enumerable** |

```mermaid
flowchart TD
    R[Regular Languages] --> CFL[Context-Free Languages]
    CFL --> CSL[Context-Sensitive Languages]
    CSL --> REL[Recursively Enumerable Languages]
    REL --> ALL[All Languages]
    style REL fill:#f9c
```

---

## 2. Turing Machine as a Language Acceptor

### The Recognition Model
- TM starts with input $w$ on tape, head at leftmost symbol
- Tape otherwise blank ($\sqcup$)
- TM processes input and either **accepts**, **rejects**, or **loops**

### Language Accepted (Recognized)
$$L(M) = \{ w \in \Sigma^* \mid M \text{ halts and accepts } w \}$$

### Three Possible Behaviors on Input $w$
| Behavior | Meaning |
|---|---|
| **Halts & accepts** | $w \in L(M)$ |
| **Halts & rejects** | $w \notin L(M)$ |
| **Loops forever** | Undefined — no answer |

### Two Classes of Languages

```mermaid
flowchart TD
    A[Language L] --> B{Some TM recognizes L?}
    B -->|Yes| C[Recursively Enumerable<br/>Turing-recognizable]
    C --> D{Some TM decides L?<br/>always halts}
    D -->|Yes| E[Recursive<br/>Decidable]
    D -->|No| F[Undecidable but<br/>recognizable]
    B -->|No| G[Not even recognizable]
```

| Class | Definition | Halting Guarantee |
|---|---|---|
| **Recursive (Decidable)** | TM halts on **every** input, correctly accepting/rejecting | Always halts |
| **Recursively Enumerable (Recognizable)** | TM accepts all $w \in L$; may loop on $w \notin L$ | Halts only on accepted strings |

> **Relationship**: $\text{Recursive} \subsetneq \text{Recursively Enumerable} \subsetneq \text{All Languages}$

### Example: TM Accepting $L = \{a^n b^n c^n \mid n \ge 1\}$
- **Algorithm**: Repeatedly cross off one $a$, one $b$, one $c$ from left to right
- If counts match exactly, accept; otherwise reject
- This language is **NOT context-free** (pumping lemma), but a TM accepts it easily.

**Flowchart:**
```mermaid
flowchart TD
    A[Start: head at left] --> B{Find uncrossed a?}
    B -->|No| Z{All crossed?}
    Z -->|Yes| ACC[Accept]
    Z -->|No| REJ[Reject]
    B -->|Yes| C[Cross off a, move right]
    C --> D{Find uncrossed b?}
    D -->|No| REJ
    D -->|Yes| E[Cross off b, move right]
    E --> F{Find uncrossed c?}
    F -->|No| REJ
    F -->|Yes| G[Cross off c, move left to start]
    G --> B
```

### Example: TM Deciding $L = \{0^{2^n} \mid n \ge 0\}$
- Cross off every other $0$; check for exactly one remaining $0$ at each pass
- Halts on all inputs $\Rightarrow$ **decidable**

### Recognizable vs Decidable — Summary
| Question | Decidable | Recognizable |
|---|---|---|
| Is $w \in L$? | TM always halts with answer | TM may loop forever |
| Closure under complement | ✅ | ❌ Not closed |
| Example | $a^n b^n c^n$ | $A_{TM}$ (halting problem) |
| Complement class | Also decidable | Co-recognizable separate |

---

## 3. Turing Machine as a Computing Device

### The Computation Model
A TM **computes a function** $f: \Sigma^* \to \Sigma^*$:
- Input $w$ written on tape
- Machine halts with $f(w)$ on tape (all other cells blank)
- If $f(w)$ undefined, TM may loop

### Church–Turing Thesis
> **Every effectively computable function is computable by a Turing Machine.**

This is a **thesis** (not a theorem) — it equates intuitive "algorithm" with TM computation.

### TM Variants — All Equivalent
| Variant | Description | Equivalent to Basic TM? |
|---|---|---|
| Multi-tape TM | Multiple tapes, independent heads | ✅ (simulate with one tape, $O(t^2)$ slowdown) |
| Non-deterministic TM | Multiple possible transitions | ✅ (simulate by BFS over configurations) |
| Two-way infinite tape | Extends both directions | ✅ |
| Multi-head TM | Multiple heads on one tape | ✅ |
| Random access TM | Addressable memory | ✅ |

```mermaid
flowchart TD
    TM[Basic TM] <--> MT[Multi-tape TM]
    TM <--> NTM[Non-deterministic TM]
    TM <--> MHT[Multi-head TM]
    TM <--> RAM[RAM Model]
    MT -->|O t² slowdown| TM
    NTM -->|Exponential slowdown| TM
```

### Example: Computing $f(w) = ww$ (string duplication)
1. Find end of input, place a marker
2. Copy symbols one by one to the right of the marker
3. Move back, copy next symbol, repeat
4. Halt with $ww$ on tape

### Example: Computing Integer Addition
Input encoding: $1^n \, 0 \, 1^m$ — output $1^{n+m}$
- Scan right past first block and $0$
- Replace each $1$ in second block with $1$ (or erase and shift)
- Halt with combined block

### TM as the Universal Model

```mermaid
flowchart LR
    A[Problem] --> B[Algorithm]
    B --> C[Turing Machine Program]
    C --> D[Universal TM U]
    D --> E[Simulates any TM M on input w]
    E --> F[Computation result]
```

### Universal Turing Machine (UTM)
- A **single TM** $U$ that simulates **any** TM $M$ on input $w$
- Input to $U$: $\langle M, w \rangle$ (encoding of $M$ and $w$)
- $U$ accepts $\langle M, w \rangle$ iff $M$ accepts $w$
- Foundation of **stored-program computers** — program is data

$$U(\langle M, w \rangle) = M(w)$$

> 💡 This is why modern computers work: one general machine runs arbitrary programs.

---

## 4. Language Acceptance vs Computing — Comparison

| Aspect | Language Acceptor | Computing Device |
|---|---|---|
| **Output** | Accept / Reject | Function value on tape |
| **Halting** | May loop on non-members | May loop if function undefined |
| **Model** | Decide $w \in L$? | Compute $f(w)$? |
| **Equivalence** | $L$ decidable $\iff$ characteristic function computable | Function computable $\iff$ TM computes it |
| **Special case** | Accepting = computing $\{0,1\}$ output | General output alphabet |
| **Key class** | Recursive / RE | Computable functions |

### The Bridge: Characteristic Function
For language $L$, define:
$$\chi_L(w) = \begin{cases} 1 & w \in L \\ 0 & w \notin L \end{cases}$$

> $L$ is **decidable** $\iff$ $\chi_L$ is **computable** by a TM that always halts.

```mermaid
flowchart TD
    A[TM M] --> B{Input w}
    B --> C{Decides?}
    C -->|Always halts| D[Decidable Language]
    C -->|May loop| E[Recognizable Language]
    D --> F[Characteristic function χ_L computable]
    F --> G[L is recursive]
    E --> H[Partial function computable]
    H --> I[L is recursively enumerable]
```

---

## 5. Limits of Turing Machines

### Decidability Landscape
| Problem | Decidable? |
|---|---|
| $A_{TM} = \{\langle M,w\rangle \mid M \text{ accepts } w\}$ | ❌ Undecidable (recognizable) |
| $HALT_{TM}$ (halting problem) | ❌ Undecidable |
| $E_{TM}$ (is $L(M) = \emptyset$?) | ❌ Undecidable |
| $EQ_{TM}$ (are two TMs equivalent?) | ❌ Undecidable |
| $A_{DFA}$ | ✅ Decidable |
| $A_{CFG}$ | ✅ Decidable |

### Key Limit Results
- **Halting Problem** (Turing, 1936): No TM can decide whether an arbitrary TM halts on arbitrary input
- **Rice's Theorem**: Every non-trivial semantic property of TMs is undecidable
- **$A_{TM}$** is recognizable but **not** decidable
- **$\overline{A_{TM}}$** is **not** recognizable

### Undecidability Flow
```mermaid
flowchart TD
    H[Halting Problem] -->|Diagonalization| U[Undecidable]
    U -->|Reduction| R[Rice's Theorem]
    U -->|Reduction| A[A_TM undecidable]
    U -->|Reduction| E[E_TM undecidable]
    A -->|Complement| NC[A_TM complement not recognizable]
```

---

## 6. Master Webchart

```mermaid
mindmap
  root((Turing Machines))
    Definition
      7-tuple Q Σ Γ δ q₀ q_acc q_rej
      Infinite read/write tape
      Head moves L or R
      Deterministic by default
      Configuration u q a v
    Language Acceptor
      Accept / Reject / Loop
      Recognizable languages
        TM halts on accepted strings
      Decidable languages
        TM always halts
      Recursive subset RE subset All
      Example aⁿbⁿcⁿ
    Computing Device
      Computes f: Σ* → Σ*
      Church-Turing Thesis
      Characteristic function bridge
      Universal TM simulates any TM
      Variants all equivalent
        Multi-tape
        Non-deterministic
        Multi-head
    Equivalences
      Multi-tape O t² slowdown
      NTM exponential slowdown
      Decidable iff χ_L computable
    Limits
      Halting problem undecidable
      A_TM recognizable not decidable
      Rice's Theorem
      Diagonalization proofs
      Reductions show undecidability
```