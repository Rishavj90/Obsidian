# Concurrency Control, Deadlock & Database Recovery
---

## 1. Concurrency Control

### 1.1 What is it?
- Mechanism to manage **simultaneous transactions** so the DB stays **consistent**.
- Ensures **serializability**, **isolation**, and **no lost updates**.

```mermaid
flowchart LR
    T1[Transaction T1] --> DB[(Database)]
    T2[Transaction T2] --> DB
    T3[Transaction T3] --> DB
    DB --> CC[Concurrency Control Manager]
    CC --> R[Serializable Schedule]
```

### 1.2 Why it matters
- Prevents **lost update**, **dirty read**, **unrepeatable read**, **phantom read**.
- Balances **throughput** vs **consistency**.

```mermaid
flowchart TD
    A[Concurrency Problems] --> B[Lost Update]
    A --> C[Dirty Read]
    A --> D[Unrepeatable Read]
    A --> E[Phantom Read]
    B --> F[Solved by Concurrency Control]
    C --> F
    D --> F
    E --> F
```

---

## 2. Locks

### 2.1 Concept
- A **lock** is a variable associated with a data item.
- Describes the **status** of the item w.r.t. operations allowed.
- Prevents conflicting access by multiple transactions.

```mermaid
flowchart LR
    T[Transaction] -->|Requests Lock| LM[Lock Manager]
    LM -->|Granted| D[Data Item]
    LM -->|Denied| W[Wait / Abort]
```

### 2.2 Lock Operations
- **LOCK(X)** – acquire lock on item X.
- **UNLOCK(X)** – release lock on item X.
- **Compatibility** determines whether a lock request is granted.

---

## 3. Types of Locks

### 3.1 Binary Locks
- Two states: **Locked (1)** / **Unlocked (0)**.
- Simple but **too restrictive** – no shared access.
- Only **one transaction** can access an item at a time.

```mermaid
stateDiagram-v2
    [*] --> Unlocked
    Unlocked --> Locked: LOCK(X)
    Locked --> Unlocked: UNLOCK(X)
```

### 3.2 Two Phase Locking (2PL)
- A transaction has **two phases**: **Growing** and **Shrinking**.
- **Growing phase** – acquire locks, no release.
- **Shrinking phase** – release locks, no acquisition.
- Guarantees **conflict serializability**.

```mermaid
flowchart LR
    S[Start] --> G[Growing Phase<br/>Acquire Locks]
    G --> LP[Lock Point<br/>All locks held]
    LP --> SH[Shrinking Phase<br/>Release Locks]
    SH --> E[End]
```

**Difference table – Binary vs 2PL:**

| Feature | Binary Locks | Two Phase Locking (2PL) |
|---------|--------------|--------------------------|
| States | Locked / Unlocked | Shared / Exclusive + phases |
| Shared access | ❌ No | ✅ Yes (S-lock) |
| Serializability guarantee | ❌ No | ✅ Yes |
| Deadlock possibility | ✅ Possible | ✅ Possible |
| Complexity | Low | Moderate |
| Phases | None | Growing + Shrinking |

### 3.3 Variations of Two Phase Locking

```mermaid
flowchart TD
    TPL[Two Phase Locking] --> S[Strict 2PL]
    TPL --> R[Rigorous 2PL]
    TPL --> C[Conservative 2PL]
    TPL --> P[Basic 2PL]
```

| Variation | Rule | Advantage | Disadvantage |
|-----------|------|-----------|--------------|
| **Basic 2PL** | Growing then shrinking | Serializable | Cascading rollback possible |
| **Strict 2PL** | Hold **exclusive** locks till commit/abort | No cascading rollback | Less concurrency |
| **Rigorous 2PL** | Hold **all** locks till commit/abort | Stronger, simpler recovery | Least concurrency |
| **Conservative 2PL** | Acquire **all** locks before starting | Deadlock-free | Low concurrency, starvation risk |

```mermaid
sequenceDiagram
    participant T as Transaction
    participant LM as Lock Manager
    T->>LM: LOCK-A (grow)
    T->>LM: LOCK-B (grow)
    Note over T: Lock Point reached
    T->>LM: UNLOCK-A (shrink)
    T->>LM: UNLOCK-B (shrink)
    Note over T: Commit/Abort
```

---

## 4. Deadlock

### 4.1 Definition
- A cycle of transactions each **waiting** for a lock held by another.
- None can proceed → **system stalls**.

```mermaid
flowchart LR
    T1[T1 holds A<br/>wants B] -->|waits for| T2[T2 holds B<br/>wants A]
    T2 -->|waits for| T1
```

### 4.2 Coffman Conditions (all four must hold)
- **Mutual Exclusion**
- **Hold and Wait**
- **No Preemption**
- **Circular Wait**

```mermaid
flowchart TD
    A[Mutual Exclusion] --> D[Deadlock]
    B[Hold and Wait] --> D
    C[No Preemption] --> D
    E[Circular Wait] --> D
```

### 4.3 Deadlock Handling Strategies
```mermaid
flowchart TD
    DH[Deadlock Handling] --> P[Prevention]
    DH --> AV[Avoidance]
    DH --> DET[Detection & Recovery]
    DH --> IG[Ignore / Timeout]
```

---

## 5. Deadlock Prevention Techniques

### 5.1 Break one of the Coffman conditions

| Condition | Prevention Technique |
|-----------|----------------------|
| Mutual Exclusion | Allow shared access (S-locks) where possible |
| Hold and Wait | **Request all locks upfront** (Conservative 2PL) |
| No Preemption | **Preempt** locks (force release + rollback) |
| Circular Wait | **Order locks** (linear ordering of resources) |

```mermaid
flowchart LR
    A[Break Coffman Condition] --> B[Mutual Exclusion]
    A --> C[Hold and Wait]
    A --> D[No Preemption]
    A --> E[Circular Wait]
    B --> B1[Shared locks]
    C --> C1[Acquire all at once]
    D --> D1[Force release]
    E --> E1[Timestamp ordering]
```

### 5.2 Timestamp-Based Schemes
- **Wait-Die** – older waits, younger dies (aborts).
- **Wound-Wait** – older wounds (preempts), younger waits.

```mermaid
flowchart TD
    TS[Timestamp Schemes] --> WD[Wait-Die]
    TS --> WW[Wound-Wait]
    WD --> WD1[Older waits for younger?<br/>No → wait<br/>Younger requests older → die]
    WW --> WW1[Older requests younger → wound<br/>Younger requests older → wait]
```

| Scheme | Older requests lock held by younger | Younger requests lock held by older |
|--------|-------------------------------------|--------------------------------------|
| **Wait-Die** | Older **waits** | Younger **dies (aborts)** |
| **Wound-Wait** | Older **wounds** younger (preempts) | Younger **waits** |

### 5.3 Timeout-Based
- Transaction waits beyond threshold → **abort**.
- Simple, but may abort non-deadlocked transactions.

---

## 6. Deadlock Detection & Recovery

### 6.1 Detection
- Build a **Wait-For Graph (WFG)**.
- **Cycle in WFG ⇒ deadlock**.

```mermaid
flowchart LR
    A[Transaction T1] -->|wait-for| B[Transaction T2]
    B -->|wait-for| C[Transaction T3]
    C -->|wait-for| A
    style A fill:#f99
    style B fill:#f99
    style C fill:#f99
```

```mermaid
flowchart TD
    S[Start Detection] --> B[Build Wait-For Graph]
    B --> C{Cycle Detected?}
    C -- No --> OK[No Deadlock]
    C -- Yes --> DL[Deadlock Found]
    DL --> R[Select Victim]
    R --> RB[Rollback Victim]
    RB --> REL[Release Locks]
    REL --> B
```

### 6.2 Recovery Techniques

| Technique | Description | Pros | Cons |
|-----------|-------------|------|------|
| **Total Rollback** | Abort all transactions in cycle | Simple | Wastes work |
| **Partial Rollback** | Abort only **victim** transaction | Efficient | Choosing victim is tricky |
| **Victim Selection** | Pick least costly transaction | Minimizes waste | Cost estimation needed |

**Victim selection criteria:**
- Least **work done** so far.
- Fewest **locks held**.
- Lowest **rollback cost**.
- Avoid **starvation** (don't always pick same txn).

```mermaid
flowchart TD
    D[Deadlock Detected] --> V[Choose Victim]
    V --> RB[Rollback Victim]
    RB --> RL[Release Locks]
    RL --> RQ[Resume Others]
    RQ --> DONE[System Continues]
```

---

## 7. Database Recovery Concepts

### 7.1 Why Recovery?
- Recover from **failures**: transaction, system crash, media failure.
- Restore DB to a **consistent state**.

```mermaid
flowchart TD
    F[Failures] --> T[Transaction Failure]
    F --> S[System Crash]
    F --> M[Media Failure]
    T --> R[Recovery Manager]
    S --> R
    M --> R
    R --> C[Consistent Database]
```

### 7.2 Key Concepts

| Term | Meaning |
|------|---------|
| **Log** | Record of all DB modifications |
| **Commit** | Transaction successfully completed |
| **Rollback** | Undo partial changes |
| **Checkpoint** | Sync point saving consistent state |
| **Redo** | Re-apply committed changes after crash |
| **Undo** | Reverse uncommitted changes |

### 7.3 Write-Ahead Logging (WAL)
- **Log record written before** data page is updated.
- Ensures **atomicity** and **durability**.

```mermaid
sequenceDiagram
    participant T as Transaction
    participant LOG as Log Buffer
    participant DB as Database
    T->>LOG: Write log record
    LOG-->>T: Log flushed
    T->>DB: Update data page
    T->>LOG: Write COMMIT log
    LOG-->>T: Commit durable
```

### 7.4 Recovery Techniques

```mermaid
flowchart LR
    R[Recovery Techniques] --> D[Deferred Update]
    R --> I[Immediate Update]
    R --> S[Shadow Paging]
    D --> D1[Redo only]
    D --> D2[No undo needed]
    I --> I1[Undo + Redo]
    I --> I2[Uses WAL]
    S --> S1[Maintain shadow copy]
    S --> S2[Switch pointer on commit]
```

| Technique            | Undo? | Redo? | Notes                             |
| -------------------- | ----- | ----- | --------------------------------- |
| **Deferred Update**  | ❌     | ✅     | Updates applied only after commit |
| **Immediate Update** | ✅     | ✅     | Uses WAL + checkpoints            |
| **Shadow Paging**    | ❌     | ❌     | Pointer swap; simple but overhead |

### 7.5 Checkpoint Recovery

```mermaid
flowchart TD
    A[Start] --> B[Checkpoint: flush logs & data]
    B --> C[Transaction continues]
    C --> D[Crash occurs]
    D --> E[Scan log from checkpoint]
    E --> F[Undo uncommitted]
    F --> G[Redo committed]
    G --> H[Consistent State]
```

**ARIES-style recovery phases:**
```mermaid
flowchart LR
    A[Analysis] --> B[Redo]
    B --> C[Undo]
```

---

## 8. Master Webchart — All Topics

```mermaid
flowchart LR
    ROOT[Concurrency Control, Deadlock &amp; Recovery]

    %% --- Concurrency Control ---
    ROOT --> CC[Concurrency Control]
    CC --> CC1[Ensures Serializability]
    CC --> CC2[Prevents Lost Update / Dirty Read / Phantom Read]
    CC --> CC3[Throughput vs Consistency]

    %% --- Locks ---
    ROOT --> LK[Locks]
    LK --> LK1[Lock Manager]
    LK --> LK2[LOCK / UNLOCK]
    LK --> LK3[Compatibility Matrix]

    %% --- Types of Locks ---
    LK --> BL[Binary Locks]
    BL --> BL1[Locked / Unlocked]
    BL --> BL2[No shared access]

    LK --> TPL[Two Phase Locking]
    TPL --> TPL1[Growing Phase]
    TPL --> TPL2[Shrinking Phase]
    TPL --> TPL3[Lock Point]

    TPL --> VAR[Variations]
    VAR --> V1[Basic 2PL]
    VAR --> V2[Strict 2PL]
    VAR --> V3[Rigorous 2PL]
    VAR --> V4[Conservative 2PL]

    %% --- Deadlock ---
    ROOT --> DL[Deadlock]
    DL --> DC[Coffman Conditions]
    DC --> DC1[Mutual Exclusion]
    DC --> DC2[Hold &amp; Wait]
    DC --> DC3[No Preemption]
    DC --> DC4[Circular Wait]

    DL --> DP[Prevention]
    DP --> DP1[Break Coffman conditions]
    DP --> DP2[Wait-Die]
    DP --> DP3[Wound-Wait]
    DP --> DP4[Timeout]

    DL --> DD[Detection &amp; Recovery]
    DD --> DD1[Wait-For Graph]
    DD --> DD2[Cycle Detection]
    DD --> DD3[Victim Selection]
    DD --> DD4[Rollback]

    %% --- Recovery ---
    ROOT --> RC[Database Recovery]
    RC --> RC1[Failure Types]
    RC --> RC2[WAL]
    RC --> RC3[Checkpoints]
    RC --> RC4[Recovery Techniques]
    RC4 --> RT1[Deferred Update]
    RC4 --> RT2[Immediate Update]
    RC4 --> RT3[Shadow Paging]
    RC4 --> RT4[ARIES: Analysis-Redo-Undo]

    %% Cross-links
    TPL3 -.->|can cause| DL
    DP -.->|avoids| DL
    DD -.->|resolves| DL
    LK3 -.->|controls| CC2
```

---

## Quick Recap Table

| Topic | Key Takeaway |
|-------|--------------|
| **Concurrency Control** | Keeps concurrent transactions consistent & serializable |
| **Binary Locks** | Simple locked/unlocked; no sharing |
| **2PL** | Growing + Shrinking phases → serializability |
| **Strict / Rigorous 2PL** | Hold locks until commit → easier recovery |
| **Deadlock** | Cycle of waiting transactions (all 4 Coffman conditions) |
| **Prevention** | Break Coffman conditions; Wait-Die / Wound-Wait / Timeout |
| **Detection** | Wait-For Graph cycle detection |
| **Recovery from Deadlock** | Choose victim → rollback → release locks |
| **DB Recovery** | WAL + Checkpoints + Undo/Redo (ARIES) |

> **Golden Rules**
> - *Lock enough, unlock late* → prefer **Strict 2PL**.
> - *Order resource requests* → avoid circular wait.
> - *Log before write* → guarantee durability (WAL).

---

