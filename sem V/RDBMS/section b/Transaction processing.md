# Transaction Processing, Concurrency & Serializability

---

## 1. Introduction to Transaction Processing

### 1.1 What is a Transaction?
- A **logical unit of work** — a sequence of operations performed as a single indivisible unit.
- Either **all operations execute** or **none do**.
- Begins with `BEGIN`, ends with `COMMIT` (success) or `ROLLBACK` (failure).

```mermaid
flowchart LR
    A[BEGIN] --> B[Operation 1]
    B --> C[Operation 2]
    C --> D[Operation N]
    D --> E{All OK?}
    E -- Yes --> F[COMMIT]
    E -- No --> G[ROLLBACK]
```

### 1.2 Classic Example — Fund Transfer
```mermaid
flowchart LR
    A[Account A<br/>₹1000] -->|Debit 500| B[Account A<br/>₹500]
    C[Account B<br/>₹500] -->|Credit 500| D[Account B<br/>₹1000]
    style A fill:#bbf
    style D fill:#bfb
```

- **Atomicity required:** either **both** debit & credit happen, or **neither**.
- If crash between debit & credit → **inconsistent state**.

### 1.3 Transaction States

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> PartiallyCommitted: Last statement executed
    PartiallyCommitted --> Committed: Commit log written
    PartiallyCommitted --> Failed: Failure
    Active --> Failed: Failure
    Failed --> Aborted: Rollback
    Committed --> [*]
    Aborted --> [*]
```

| State | Meaning |
|-------|---------|
| **Active** | Executing |
| **Partially Committed** | Final operation done, not yet durable |
| **Committed** | Permanently saved |
| **Failed** | Error/crash detected |
| **Aborted** | Rolled back, DB restored |

### 1.4 Operations in a Transaction
- **READ(X)** – fetch X from DB to memory.
- **WRITE(X)** – store modified X back to DB.
- **COMMIT** – make changes permanent.
- **ROLLBACK / ABORT** – undo changes.

---

## 2. Concurrency

### 2.1 What is Concurrency?
- **Multiple transactions execute simultaneously** (interleaved).
- Improves **throughput** and **resource utilization**.
- Must preserve **consistency**.

```mermaid
flowchart TD
    A[Concurrency] --> B[Interleaved Execution]
    A --> C[Parallel Execution]
    B --> D[Better Throughput]
    C --> D
    D --> E[Must Remain Consistent]
```

### 2.2 Why Concurrency?
- **Increased throughput** – more transactions per second.
- **Reduced waiting time** – shorter avg response.
- **Better resource utilization** – CPU, disk, memory.
- **Improved responsiveness** – interactive users served faster.

### 2.3 Types of Execution
```mermaid
flowchart LR
    A[Transaction Execution] --> S[Serial]
    A --> P[Concurrent]
    S --> S1[One at a time]
    P --> P1[Interleaved]
```

| Execution | Description | Throughput |
|-----------|-------------|------------|
| **Serial** | T1 completes before T2 starts | Low |
| **Concurrent** | T1 & T2 interleave | High |

---

## 3. Problems Due to Concurrency

When transactions interleave **without control**, inconsistencies arise.

```mermaid
flowchart TD
    P[Concurrency Problems] --> P1[Lost Update]
    P --> P2[Dirty Read]
    P --> P3[Unrepeatable Read]
    P --> P4[Phantom Read]
    P --> P5[Incorrect Summary]
```

### 3.1 Lost Update
- Two transactions read same value; both write — one overwrite **lost**.

```mermaid
sequenceDiagram
    participant T1
    participant DB
    participant T2
    DB->>T1: Read X = 100
    DB->>T2: Read X = 100
    T1->>DB: Write X = 150
    T2->>DB: Write X = 200
    Note over DB: T1's update LOST!
```

### 3.2 Dirty Read (Uncommitted Dependency)
- T2 reads data written by **uncommitted** T1; T1 later **rolls back** → T2 has invalid data.

```mermaid
sequenceDiagram
    participant T1
    participant DB
    participant T2
    T1->>DB: Write X = 500 (uncommitted)
    DB->>T2: Read X = 500
    T1->>DB: ROLLBACK
    Note over T2: T2 used dirty data!
```

### 3.3 Unrepeatable Read (Inconsistent Read)
- T1 reads X; T2 modifies & commits X; T1 reads X again → **different value**.

```mermaid
sequenceDiagram
    participant T1
    participant DB
    participant T2
    DB->>T1: Read X = 100
    T2->>DB: Update X = 200 + COMMIT
    DB->>T1: Read X = 200
    Note over T1: Same query, different answer!
```

### 3.4 Phantom Read
- T1 reads a **set of rows**; T2 inserts/deletes matching rows; T1 re-reads → **new/deleted rows appear**.

```mermaid
sequenceDiagram
    participant T1
    participant DB
    participant T2
    DB->>T1: SELECT * WHERE age>30 → 5 rows
    T2->>DB: INSERT age=35 + COMMIT
    DB->>T1: SELECT * WHERE age>30 → 6 rows
    Note over T1: Phantom row appeared!
```

### 3.5 Incorrect Summary
- Aggregate (SUM/AVG) computed while another txn modifies underlying data → **wrong total**.

### 3.6 Difference Table

| Problem | Cause | Example Effect |
|---------|-------|----------------|
| **Lost Update** | Two write same item | One update vanishes |
| **Dirty Read** | Read uncommitted data | Reads rolled-back value |
| **Unrepeatable Read** | Another txn modifies between reads | Different values |
| **Phantom Read** | Rows inserted/deleted between reads | Row count changes |
| **Incorrect Summary** | Aggregate during modification | Wrong totals |

---

## 4. ACID Properties

Every transaction must satisfy **ACID**.

```mermaid
flowchart LR
    A[ACID] --> AA[Atomicity]
    A --> C[Consistency]
    A --> I[Isolation]
    A --> D[Durability]
```

### 4.1 Definitions

| Property | Meaning | Ensured By |
|----------|---------|------------|
| **Atomicity** | All-or-nothing | Logs / Rollback |
| **Consistency** | DB moves from one valid state to another | Constraints + correct logic |
| **Isolation** | Concurrent txns don't interfere | Concurrency Control (Locks) |
| **Durability** | Committed data persists after crash | WAL / Checkpoints |

### 4.2 Visual Summary

```mermaid
flowchart TD
    A[Atomicity] --> A1[Debit + Credit both or neither]
    C[Consistency] --> C1[Sum A+B unchanged]
    I[Isolation] --> I1[T1 and T2 appear serial]
    D[Durability] --> D1[Commit survives crash]
```

---

## 5. Schedule

### 5.1 Definition
- A **schedule** is the **chronological order** of operations from multiple transactions.
- Represents an **interleaved execution**.

```mermaid
flowchart LR
    T1[T1: R1 W1] --> S[Schedule S]
    T2[T2: R2 W2] --> S
    S --> O[Order: R1 R2 W1 W2 ...]
```

### 5.2 Types of Schedule

```mermaid
flowchart TD
    S[Schedule] --> SR[Serial]
    S --> NS[Non-Serial]
    NS --> CSS[Conflict Serializable]
    NS --> VSR[View Serializable]
    NS --> NSR[Non-Serializable]
```

### 5.3 Conflict Operations
Two operations **conflict** if:
- They belong to **different transactions**.
- They access the **same data item**.
- **At least one is a WRITE**.

| Pair | Conflict? |
|------|-----------|
| R–R | ❌ No |
| R–W | ✅ Yes |
| W–R | ✅ Yes |
| W–W | ✅ Yes |

---

## 6. Serializability

### 6.1 Concept
- A concurrent schedule is **correct** if it is **equivalent** to some **serial schedule**.
- Guarantees **consistency**.

```mermaid
flowchart LR
    CS[Concurrent Schedule] --> EQ{Equivalent to<br/>Serial Schedule?}
    EQ -- Yes --> OK[Serializable ✅]
    EQ -- No --> BAD[Not Serializable ❌]
```

### 6.2 Why Serializability?
- Allows **concurrency** while preserving **correctness**.
- It is the **gold standard** for concurrency control.

### 6.3 Types

```mermaid
flowchart TD
    S[Serializability] --> C[Conflict Serializability]
    S --> V[View Serializability]
    C --> C1[Precedence Graph test]
    V --> V1[View equivalence test]
```

| Type | Test | Strictness |
|------|------|-----------|
| **Conflict** | Acyclic **precedence graph** | Stricter |
| **View** | Same reads-from + final writes | Looser |

> Every **conflict-serializable** schedule is **view-serializable**, but not vice versa.

### 6.4 Precedence (Serialization) Graph
- Node = transaction.
- Edge **Ti → Tj** if an operation in Ti **precedes and conflicts** with one in Tj.
- **No cycle ⇒ conflict serializable.**

```mermaid
flowchart LR
    T1 -->|conflict| T2
    T2 -->|conflict| T3
    style T1 fill:#bbf
    style T3 fill:#bfb
```

**Cyclic graph ⇒ NOT serializable:**
```mermaid
flowchart LR
    T1 --> T2
    T2 --> T3
    T3 --> T1
    style T1 fill:#f99
    style T2 fill:#f99
    style T3 fill:#f99
```

---

## 7. Serial, Non-Serial & Conflict-Serializable Schedules

### 7.1 Serial Schedule
- Transactions execute **one after another**, no interleaving.
- **Always consistent** but **low throughput**.

```mermaid
gantt
    title Serial Schedule (T1 then T2)
    dateFormat  X
    axisFormat %s
    section T1
    T1 ops :a1, 0, 5
    section T2
    T2 ops :a2, 5, 10
```

**Example:** `T1: R(X) W(X) | T2: R(Y) W(Y)`

### 7.2 Non-Serial Schedule
- Operations **interleave** across transactions.
- **May or may not** be consistent — depends on serializability.

```mermaid
gantt
    title Non-Serial Schedule (Interleaved)
    dateFormat  X
    axisFormat %s
    section T1
    R(X) :a1, 0, 2
    W(X) :a2, 4, 6
    section T2
    R(Y) :a3, 2, 4
    W(Y) :a4, 6, 8
```

### 7.3 Conflict-Serializable Schedule
- Non-serial schedule **equivalent** to some serial schedule based on **conflict operations**.
- Tested via **precedence graph**: acyclic ⇒ conflict serializable.

```mermaid
flowchart TD
    S[Given Schedule] --> B[Build Precedence Graph]
    B --> C{Cycle?}
    C -- No --> CS[Conflict Serializable ✅]
    C -- Yes --> NS[Not Conflict Serializable ❌]
```

**Example (Conflict-Serializable):**
```
S: R1(X)  R2(X)  W1(X)  W2(Y)
```
- R1(X) → W2(Y): no conflict (different items)
- R2(X) → W1(X): conflict (R-W) ⇒ T2 → T1
- Graph: T2 → T1 (acyclic) ⇒ **conflict serializable**

**Example (Not Conflict-Serializable):**
```
S: R1(X)  W2(X)  W1(X)
```
- R1 → W2 : T1 → T2
- W2 → W1 : T2 → T1
- **Cycle** ⇒ NOT conflict serializable

### 7.4 Difference Table

| Schedule Type | Interleaving | Consistency | Throughput | Test |
|---------------|--------------|-------------|------------|------|
| **Serial** | ❌ None | ✅ Always | Low | Trivial |
| **Non-Serial** | ✅ Yes | ⚠️ Maybe | High | Must check |
| **Conflict-Serializable** | ✅ Yes | ✅ Guaranteed | High | Acyclic precedence graph |

---

## 8. Master Webchart — All Topics

```mermaid
flowchart LR
    ROOT[Transaction Processing]

    %% --- Introduction ---
    ROOT --> INTRO[Introduction]
    INTRO --> I1[Logical Unit of Work]
    INTRO --> I2[States: Active → Committed/Aborted]
    INTRO --> I3[Operations: Read / Write / Commit / Rollback]

    %% --- Concurrency ---
    ROOT --> CON[Concurrency]
    CON --> CON1[Interleaved Execution]
    CON --> CON2[High Throughput]
    CON --> CON3[Resource Utilization]

    %% --- Problems ---
    CON --> PROB[Problems Due to Concurrency]
    PROB --> PR1[Lost Update]
    PROB --> PR2[Dirty Read]
    PROB --> PR3[Unrepeatable Read]
    PROB --> PR4[Phantom Read]
    PROB --> PR5[Incorrect Summary]

    %% --- ACID ---
    ROOT --> ACID[ACID Properties]
    ACID --> A1[Atomicity]
    ACID --> A2[Consistency]
    ACID --> A3[Isolation]
    ACID --> A4[Durability]

    %% --- Schedule ---
    ROOT --> SCH[Schedule]
    SCH --> SC1[Serial]
    SCH --> SC2[Non-Serial]
    SC2 --> SC3[Conflict Serializable]
    SC2 --> SC4[View Serializable]
    SC2 --> SC5[Non-Serializable]

    %% --- Serializability ---
    ROOT --> SER[Serializability]
    SER --> SE1[Conflict Serializability]
    SER --> SE2[View Serializability]
    SE1 --> SE3[Precedence Graph Test]
    SE2 --> SE4[View Equivalence Test]

    %% Cross-links
    PROB -.->|solved by| ACID
    ACID -.->|ensured via| SER
    SER -.->|applied to| SCH
    CON -.->|requires| SER
    SE3 -.->|acyclic ⇒| SC3
```

---

## Quick Recap Table

| Topic | Key Takeaway |
|-------|--------------|
| **Transaction** | All-or-nothing logical unit of work |
| **Concurrency** | Interleaving boosts throughput but risks inconsistency |
| **Concurrency Problems** | Lost update, dirty read, unrepeatable read, phantom read |
| **ACID** | Atomicity, Consistency, Isolation, Durability |
| **Schedule** | Order of operations across transactions |
| **Serializability** | Concurrent schedule ≡ some serial schedule |
| **Conflict-Serializable** | Acyclic precedence graph |
| **Serial vs Non-Serial** | Serial = safe but slow; Non-serial = fast but must verify |

> **Golden Rules**
> - *Serializable schedules = safe concurrency.*
> - *Conflict operations drive correctness testing.*
> - *ACID is non-negotiable — every transaction must obey it.*

---
