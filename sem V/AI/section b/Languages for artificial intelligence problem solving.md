# Languages for AI Problem Solving: PROLOG and LISP

## 1. Why Specialized AI Languages?

- AI problems need **symbolic reasoning**, **knowledge representation**, and **non-numeric computation**.
- **PROLOG** = logic-based, declarative (what is true, not how to compute).
- **LISP** = list-based, functional (symbolic expressions and recursion).
- Both treat **data and programs uniformly** (homoiconicity in LISP; facts/rules in PROLOG).

```mermaid
flowchart LR
    AI[AI Problem Solving] --> P[PROLOG<br/>Logic / Declarative]
    AI --> L[LISP<br/>Functional / Symbolic]
    P --> KR[Knowledge Representation<br/>Facts + Rules]
    L --> SP[Symbolic Processing<br/>Lists + Recursion]
```

---

## 2. PROLOG: Syntax and Data Structures

### 2.1 Core Syntax

- **Constants:**
  - Numbers: `12`, `3.5`
  - Atoms: lowercase strings (`john`, `gold`) or quoted (`"hello"`)
- **Variables:** begin with **uppercase** or `_` (`X`, `Who`, `_Temp`).
- **Anonymous variable:** `_` (each occurrence independent).
- **Clause terminator:** every fact/rule/query ends with `.` 

| Element | PROLOG Syntax | Meaning |
|---|---|---|
| **Fact** | `likes(mary, tea).` | Mary likes tea. |
| **Rule** | `grandfather(X,Y) :- father(X,Z), father(Z,Y).` | X is grandfather of Y if X is father of Z and Z is father of Y. |
| **Query** | `?- likes(mary, X).` | What does Mary like? |

- `:-` reads as **"if"**; comma `,` reads as **"and"** .
- **Arity** = number of arguments a predicate takes (`likes/2`).

### 2.2 Data Structures: Terms and Lists

- **Term:** atom, number, variable, or compound term `functor(arg1, arg2, ...)`.
- **List:** `[a, b, c]` — syntactic sugar for nested terms `.(a, .(b, .(c, [])))`.
- **Head/Tail:** `[Head | Tail]` splits a list into first element and rest.

```mermaid
flowchart LR
    L["[a, b, c]"] --> H[a]
    L --> T["[b, c]"]
    T --> H2[b]
    T --> T2["[c]"]
```

**Example — list membership:**
```prolog
member(X, [X | _]).
member(X, [_ | T]) :- member(X, T).
```

---

## 3. Representing Objects and Relationships in PROLOG

- **Objects** = atoms or terms; **relationships** = predicates.
- Knowledge base = collection of **facts** + **rules** over these relationships.

**Example — family relationships:**
```prolog
% Facts: objects = people, relationship = parent
parent(mario, maurizio).
parent(mario, carla).
parent(maurizio, andrea).

% Rule: ancestor is transitive closure of parent
ancestor(Kid, Anc) :- parent(Anc, Kid).
ancestor(Kid, Anc) :- parent(P, Kid), ancestor(P, Anc).
```

```mermaid
flowchart TD
    Q["?- ancestor(andrea, A)."] --> R1["Rule 1: parent(A, andrea)?"]
    R1 -->|A=maurizio| OK[Solution: maurizio]
    R1 -->|backtrack| R2["Rule 2: parent(P, andrea), ancestor(P, A)"]
    R2 --> P1["P=maurizio"]
    P1 --> Q2["ancestor(maurizio, A)"]
    Q2 -->|A=mario| OK2[Solution: mario]
```

- **Unification** matches query against facts/rules; **backtracking** explores alternatives .

---

## 4. PROLOG Built-in Predicates

- **Built-ins** are predefined predicates available without definition .

| Category | Predicate | Purpose |
|---|---|---|
| **List** | `member(X, L)` | Check/retrieve element |
| | `length(L, N)` | List length |
| | `reverse(L, R)` | Reverse a list |
| **I/O** | `write(Term)` | Output term |
| | `nl` | Newline |
| | `read(Var)` | Read a term |
| **Arithmetic** | `is` | Evaluate expression |
| | `>` `<` `>=` `=:=` | Comparisons |
| **Database** | `assert(Fact)` | Add clause at runtime |
| | `retract(Fact)` | Remove clause |
| **Control** | `!` (cut) | Commit to choices, prevent backtracking |
| | `fail` | Force failure (for loops) |
| | `repeat` | Always succeeds (loop facility) |

- `member/2`, `length/2`, `reverse/2` are essential for list manipulation .
- **Cut (`!`)** is PROLOG's way to say "no alternatives beyond this point" — crucial for efficiency and if-then-else emulation .

---

## 5. Introduction to LISP

- **LISP** (LISt Processor), invented by John McCarthy (1958) — the **first functional programming language** for symbolic AI .
- **Everything is an s-expression:** either an **atom** or a **list**.
- **Code = data:** programs are lists evaluated by the interpreter.

```mermaid
flowchart LR
    S[s-expression] --> A[Atom]
    S --> L[List]
    A --> N[Number: 42]
    A --> SY[Symbol: foo]
    L --> NEST["(a (b c) d)"]
```

- **Read-Eval-Print Loop (REPL):** enter expression → Lisp evaluates → prints result .
- **Dialects:** Common Lisp, Scheme (most used).

---

## 6. Basic LISP Programming

### 6.1 Core Functions

| Function | Syntax | Effect |
|---|---|---|
| **Quote** | `'x` or `(quote x)` | Return x unevaluated |
| **CAR** | `(car '(a b c))` → `a` | First element |
| **CDR** | `(cdr '(a b c))` → `(b c)` | Rest of list |
| **CONS** | `(cons 'a '(b c))` → `(a b c)` | Prepend element |
| **Arithmetic** | `(+ 3 4)` → `7` | Prefix notation |
| **Comparison** | `(> 5 3)` → `T` | Predicate |

- **CAR/CDR/CONS** are the primitive list operations .

### 6.2 Defining Functions

```lisp
(defun square (x)
  (* x x))
```
- **`defun`** = define function; body is a single expression (implicit return).

### 6.3 Conditionals

```lisp
(defun absolute (x)
  (if (< x 0) (- x) x))

(defun maximum2 (a b)
  (cond ((> a b) a)
        (t b)))
```
- **`if`**: two-branch; **`cond`**: multi-branch, `t` = "otherwise" .

---

## 7. Intermediate LISP Programming

### 7.1 Recursion over Lists

```lisp
(defun my-length (lst)
  (if (null lst)
      0
      (+ 1 (my-length (cdr lst)))))

(defun my-member (item lst)
  (cond ((null lst) nil)
        ((equal item (car lst)) t)
        (t (my-member item (cdr lst)))))
```

```mermaid
flowchart TD
    A["(my-length '(a b c))"] --> B{null?}
    B -->|no| C["1 + my-length('(b c))"]
    C --> D["1 + 1 + my-length('(c))"]
    D --> E["1 + 1 + 1 + 0 = 3"]
```

### 7.2 Higher-Order Functions

```lisp
(defun apply-twice (f x)
  (funcall f (funcall f x)))
;; (apply-twice #'square 3) → 81
```
- Functions are first-class; passed and returned like data.

### 7.3 Association Lists (Key-Value)

```lisp
(defvar *db* '((alice . 25) (bob . 30)))
(cdr (assoc 'alice *db*))  ; → 25
```
- **`assoc`** finds pairs; common for simple knowledge bases.

---

## 8. PROLOG vs LISP

| Aspect | PROLOG | LISP |
|---|---|---|
| **Paradigm** | Logic / Declarative | Functional / Symbolic |
| **Core idea** | Facts + rules → query | Functions + lists → evaluate |
| **Control** | Backtracking search | Recursion + conditionals |
| **Data = Code?** | No (terms vs clauses) | Yes (s-expressions) |
| **Strength** | Relational reasoning, inference | Symbolic manipulation, metaprogramming |
| **Weakness** | Performance, non-logical ops | Less natural for relational inference |
| **Typical AI use** | Expert systems, NLP grammars | Symbolic AI, quick prototyping |

---

## 9. Master Webchart

```mermaid
mindmap
  root((AI Languages<br/>PROLOG & LISP))
    PROLOG
      Syntax
        Facts
        Rules
        Queries
        Variables
      Data Structures
        Terms
        Lists
        Head/Tail
      Relationships
        Predicates
        Unification
        Backtracking
      Built-in Predicates
        member length reverse
        write read nl
        assert retract
        cut fail repeat
    LISP
      Introduction
        McCarthy 1958
        S-expressions
        REPL
      Basic
        car cdr cons
        defun
        if cond
      Intermediate
        Recursion
        Higher-order functions
        Association lists
    Comparison
      Declarative vs Functional
      Inference vs Manipulation
```

- **Key takeaway:** PROLOG expresses **what is true** (declarative logic, inference via unification + backtracking); LISP expresses **how to compute** (functional recursion over symbolic lists). Both remain foundational for symbolic AI problem solving.