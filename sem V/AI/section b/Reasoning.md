# Reasoning

## 1. What is Reasoning?

- **Reasoning** = deriving new conclusions from known information (facts, beliefs, rules).
- Central to AI: inference, planning, diagnosis, decision-making.
- Two broad goals: **certain** conclusions (logic) vs **plausible** conclusions (uncertainty).

```mermaid
flowchart LR
    K[Knowledge /<br/>Observations] --> R{{Reasoning}}
    R --> C[Conclusions /<br/>Beliefs]
    R --> D[Decisions /<br/>Actions]
```

---

## 2. Types of Reasoning

| Type | Direction | Idea | Certainty | Example |
|---|---|---|---|---|
| **Deductive** | General → Specific | If premises true, conclusion **must** be true | Certain | All men are mortal; Socrates is a man ⇒ Socrates is mortal |
| **Inductive** | Specific → General | Generalize from observations | Probable | Sun rose every day ⇒ sun rises tomorrow |
| **Abductive** | Observation → Best explanation | Infer most likely cause | Plausible | Wet grass ⇒ it probably rained |
| **Analogical** | Similar case → new case | Transfer knowledge from analogs | Plausible | This patient resembles previous case ⇒ same diagnosis |
| **Probabilistic** | Evidence → Belief degrees | Quantify uncertainty | Probabilistic | $P(\text{disease} \mid \text{symptom})$ |

---

## 3. Deductive Reasoning (Formal View)

- Classical logic: **modus ponens** and **modus tollens**.

$$\text{Modus Ponens: } \frac{P,\; P \rightarrow Q}{\therefore Q} \qquad \text{Modus Tollens: } \frac{\neg Q,\; P \rightarrow Q}{\therefore \neg P}$$

- **Sound** if rules are valid: true premises ⇒ true conclusion.
- Cannot handle uncertainty: a single false premise breaks reasoning.

---

## 4. Inductive & Abductive Reasoning

```mermaid
flowchart TD
    subgraph Inductive
    O1[Observations: many cases] --> G[General rule / pattern]
    end
    subgraph Abductive
    E[Observation: effect] --> H[Best hypothesis / cause]
    end
```

- **Inductive:** $\text{Observed } n \text{ cases} \Rightarrow \text{general law}$ — ampliative, not guaranteed.
- **Abductive:** $\text{Effect } E \Rightarrow \text{cause } H \text{ maximizing } P(H \mid E)$.
- Both are **non-monotonic**: new evidence can retract conclusions.

---

## 5. Reasoning Under Uncertainty

- Real world is noisy, incomplete, ambiguous ⇒ need beliefs with **degrees**.
- Sources of uncertainty: **partial observability, noisy sensors, randomness, ignorance**.

| Approach | Represents uncertainty via | Strength | Weakness |
|---|---|---|---|
| **Probability** | Distributions $P(X)$ | Principled, well-founded | Needs many numbers |
| **Fuzzy logic** | Membership $\mu(x) \in [0,1]$ | Gradual concepts | No frequency semantics |
| **Certainty factors** | CF $\in [-1,1]$ (MYCIN) | Simple, cheap | Ad hoc, inconsistent |
| **Dempster–Shafer** | Belief masses over sets | Handles ignorance | Computationally heavy |
| **Default logic** | Rules with exceptions | Non-monotonic | Semantics complex |

- Core probability axioms (Kolmogorov):

$$0 \le P(A) \le 1, \quad P(\Omega)=1, \quad P\!\left(\bigcup_i A_i\right)=\sum_i P(A_i)\ \text{(disjoint)}$$

---

## 6. Conditional Probability & Independence

- **Conditional probability:**

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}, \quad P(B) > 0$$

- **Product rule:** $P(A \cap B) = P(A \mid B)\,P(B) = P(B \mid A)\,P(A)$
- **Independence:** $P(A \cap B) = P(A)P(B) \iff P(A \mid B) = P(A)$
- **Conditional independence:** $P(A \cap B \mid C) = P(A \mid C)\,P(B \mid C)$ — key for Bayesian networks.

---

## 7. Bayes' Rule

- The **cornerstone** of probabilistic reasoning — reverses conditionals.

$$P(H \mid E) = \frac{P(E \mid H)\,P(H)}{P(E)}$$

- **Terminology:**
  - $P(H)$ = **prior** (belief before evidence)
  - $P(E \mid H)$ = **likelihood**
  - $P(E)$ = **evidence** / marginal
  - $P(H \mid E)$ = **posterior** (belief after evidence)

- **Expanded form** (with $k$ hypotheses):

$$P(H_i \mid E) = \frac{P(E \mid H_i)\,P(H_i)}{\sum_{j} P(E \mid H_j)\,P(H_j)}$$

- **Odds form** (handy for updating):

$$\underbrace{\frac{P(H \mid E)}{P(\neg H \mid E)}}_{\text{posterior odds}} = \underbrace{\frac{P(E \mid H)}{P(E \mid \neg H)}}_{\text{likelihood ratio}} \times \underbrace{\frac{P(H)}{P(\neg H)}}_{\text{prior odds}}$$

```mermaid
flowchart LR
    Prior[Prior P H] --> Update{{Bayes Update}}
    Likelihood[Likelihood P E given H] --> Update
    Evidence[Evidence P E] --> Update
    Update --> Posterior[Posterior P H given E]
    Posterior -->|new evidence| Update
```

---

## 8. Worked Example (Medical Diagnosis)

- Disease prevalence: $P(D) = 0.01$
- Test sensitivity: $P(+ \mid D) = 0.99$
- False positive rate: $P(+ \mid \neg D) = 0.05$
- **Question:** $P(D \mid +)$?

$$P(+) = P(+ \mid D)P(D) + P(+ \mid \neg D)P(\neg D) = 0.99 \cdot 0.01 + 0.05 \cdot 0.99 = 0.0099 + 0.0495 = 0.0594$$

$$P(D \mid +) = \frac{0.99 \cdot 0.01}{0.0594} \approx 0.167$$

- Despite a 99% sensitive test, a positive result gives only ~**16.7%** chance of disease — because the **prior is low**.

```mermaid
flowchart TD
    A[Positive test] --> B{Base rate low?}
    B -- Yes --> C[Many false positives dominate]
    B -- No --> D[Posterior high]
    C --> E[P D given + ≈ 16.7%]
```

---

## 9. Naive Bayes (Application)

- Assume features conditionally independent given class:

$$P(C \mid x_1,\dots,x_n) \propto P(C)\prod_{i=1}^{n} P(x_i \mid C)$$

- Classify: $\hat{C} = \arg\max_{C} P(C)\prod_i P(x_i \mid C)$
- Simple, fast; used in spam filtering, text classification.

---

## 10. When to Use What?

| Situation | Reasoning type |
|---|---|
| Axioms known, rules valid | Deductive |
| Patterns from data | Inductive |
| Explain an observation | Abductive |
| Noisy, incomplete evidence | Probabilistic / Bayes |
| Vague, gradual concepts | Fuzzy logic |

---

## 11. Master Webchart

```mermaid
mindmap
  root((Reasoning))
    Types
      Deductive
        General to specific
        Certain
      Inductive
        Specific to general
        Probable
      Abductive
        Best explanation
      Analogical
        Similar cases
      Probabilistic
        Degrees of belief
    Uncertainty
      Sources
        Noise
        Incompleteness
        Randomness
      Approaches
        Probability
        Fuzzy logic
        Certainty factors
        Dempster-Shafer
        Default logic
    Bayes Rule
      Prior
      Likelihood
      Evidence
      Posterior
      Odds form
      Naive Bayes
    Applications
      Diagnosis
      Spam filtering
      Decision support
```

- **Key takeaway:** reasoning spans **certain (deductive)** to **plausible (inductive, abductive)** to **quantified (probabilistic)**; **Bayes' rule** is the central tool for updating beliefs under uncertainty — prior × likelihood, normalized by evidence.