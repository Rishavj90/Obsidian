# Rule-Based Systems

## 1. What is a Rule-Based System?

- A **rule-based system (RBS)** uses a set of **IF–THEN rules** to derive conclusions from facts.
- Core components: **Knowledge Base (KB)**, **Working Memory (WM)**, and **Inference Engine (IE)**.
- Used in expert systems, decision support, business rules engines (e.g., Drools), and diagnostics.

```mermaid
flowchart LR
    KB[(Knowledge Base<br/>IF-THEN Rules)]
    WM[(Working Memory<br/>Facts)]
    IE{{Inference Engine}}
    U[User / Environment]
    U -->|facts| WM
    KB --> IE
    WM --> IE
    IE -->|new facts / queries| WM
    IE -->|answers| U
```

- **Rule form:** $\text{IF } P_1 \land P_2 \land \dots \land P_n \text{ THEN } C$
- Where $P_i$ are conditions (patterns) and $C$ is an action (assert fact, modify, retract).

---

## 2. Forward Chaining (Data-Driven)

- Start from **known facts**, apply rules to **derive new facts** until goal or no rule fires.
- **Bottom-up** reasoning: $\text{Facts} \Rightarrow \text{Conclusions}$.
- Suited for **monitoring, planning, configuration** (many facts → few conclusions).

```mermaid
flowchart TD
    A[Start: Facts in WM] --> B{Any rule<br/>conditions satisfied?}
    B -- No --> Z[Stop: No new facts]
    B -- Yes --> C[Conflict Set]
    C --> D[Resolve conflict → pick rule]
    D --> E[Fire rule → add/modify/retract facts]
    E --> B
```

**Example (Forward):**
- Facts: `has_feathers`, `lays_eggs`
- Rule: IF `has_feathers` ∧ `lays_eggs` THEN `is_bird`
- Result: asserts `is_bird`

---

## 3. Backward Chaining (Goal-Driven)

- Start from a **goal/query**, work backwards to find supporting facts.
- **Top-down** reasoning: $\text{Goal} \Rightarrow \text{Subgoals} \Rightarrow \text{Facts}$.
- Suited for **diagnosis, theorem proving, query answering**.

```mermaid
flowchart TD
    G[Goal Q] --> S{Is Q a known fact?}
    S -- Yes --> OK[Q proven]
    S -- No --> R{Find rule with<br/>head Q}
    R -- None --> FAIL[Q fails]
    R -- Found --> P[Make body conditions subgoals]
    P --> G
```

**Example (Backward):**
- Goal: `is_bird`?
- Rule: IF `has_feathers` ∧ `lays_eggs` THEN `is_bird`
- Subgoals: prove `has_feathers`, `lays_eggs` → both are facts → goal proven.

---

## 4. Forward vs Backward Chaining

| Aspect         | Forward Chaining             | Backward Chaining               |
| -------------- | ---------------------------- | ------------------------------- |
| Direction      | Data → Goal                  | Goal → Data                     |
| Starting point | Known facts                  | Query / goal                    |
| Also called    | Data-driven                  | Goal-driven                     |
| Best when      | Many facts, few conclusions  | Few facts, specific goal        |
| Typical use    | Monitoring, planning, config | Diagnosis, query answering      |
| Efficiency     | Can derive irrelevant facts  | Focused, avoids unrelated rules |
| Risk           | Combinatorial explosion      | Deep recursion / goal trees     |
| Example system | CLIPS, Drools (forward)      | Prolog, MYCIN                   |

---

## 5. The Recognize–Act Cycle

- The **inference engine loop** that repeatedly matches rules against facts and fires one.
- Three phases: **Match → Resolve (Conflict Resolution) → Act**.

```mermaid
flowchart LR
    M[1. MATCH<br/>Find all rules whose<br/>conditions hold] --> CS[Conflict Set]
    CS --> R[2. RESOLVE<br/>Choose ONE rule<br/>via strategy]
    R --> A[3. ACT<br/>Execute action:<br/>assert/modify/retract]
    A --> WM[(Working Memory)]
    WM --> M
```

- **Match:** pattern-matcher (e.g., Rete algorithm) produces the **conflict set** $\{r_1, r_2, \dots, r_k\}$.
- **Resolve:** pick a single rule using **conflict resolution**.
- **Act:** execute the rule's RHS; update WM.
- Loop continues until conflict set is empty (or goal reached).

**Cycle example:**
- Match: `r1` (bird), `r2` (fly) both fire → conflict set $\{r_1, r_2\}$
- Resolve: choose `r1` (higher priority)
- Act: assert `is_bird`; re-match

---

## 6. Conflict Resolution Strategies

- When multiple rules match, pick one. Strategies:

| Strategy | Idea | Notes |
|---|---|---|
| **Priority / Salience** | Highest numeric priority fires first | Explicit control |
| **Specificity** | More conditions = higher priority | Prefer specific rules |
| **Recency** | Rules matching newest facts first | Good for real-time |
| **Rule Order** | First rule in KB wins | Simple but arbitrary |
| **Refractoriness** | Don't fire same rule on same facts twice | Prevents loops |
| **Novelty** | Prefer rules using unused facts | Avoids redundancy |

- **Formal view:** choose $r^* = \arg\max_{r \in \text{ConflictSet}} \text{score}(r)$
- Often combined: score $= w_1 \cdot \text{salience} + w_2 \cdot \text{specificity} + \dots$

```mermaid
flowchart TD
    CS[Conflict Set] --> P{Salience differs?}
    P -- Yes --> W[Fire highest salience]
    P -- No --> SP{Specificity differs?}
    SP -- Yes --> W2[Fire most specific]
    SP -- No --> RC[Fire most recent / rule order]
```

---

## 7. Putting It Together (Example)

- Rules:
  - $R_1$: IF `fever` ∧ `cough` THEN `flu` (salience 10)
  - $R_2$: IF `flu` THEN `rest` (salience 5)
  - $R_3$: IF `cough` THEN `drink_water` (salience 8)
- Facts: `fever`, `cough`

**Forward run:**
1. Match → $\{R_1, R_3\}$; Resolve (salience) → $R_1$; Act → `flu`
2. Match → $\{R_2, R_3\}$; Resolve → $R_3$ (8 > 5); Act → `drink_water`
3. Match → $\{R_2\}$; Act → `rest`
4. Conflict set empty → stop.

---

## 8. Master Webchart

```mermaid
mindmap
  root((Rule-Based<br/>Systems))
    Components
      Knowledge Base
      Working Memory
      Inference Engine
    Forward Chaining
      Data-driven
      Facts to conclusions
      Monitoring/Planning
    Backward Chaining
      Goal-driven
      Query to facts
      Diagnosis/Proving
    Recognize-Act Cycle
      Match
      Resolve
      Act
    Conflict Resolution
      Salience
      Specificity
      Recency
      Refractoriness
      Rule Order
    Comparison
      Direction
      Use cases
      Efficiency
```

- **Key takeaway:** RBS = rules + facts + engine; **forward = data→goal**, **backward = goal→data**, tied together by the **recognize–act cycle** and **conflict resolution**.