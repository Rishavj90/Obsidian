# Subsets of Artificial Intelligence

## 1. AI Landscape Overview

- AI splits into **knowledge-based** (expert systems) and **learning-based** (ML, DL) plus **applied problem domains** (NLP, vision, speech).

```mermaid
flowchart TD
    AI[Artificial Intelligence] --> ES[Expert Systems]
    AI --> ML[Machine Learning]
    ML --> DL[Deep Learning / Neural Networks]
    AI --> P[AI Problems]
    P --> NLP[Natural Language Processing]
    P --> PR[Pattern Recognition]
    P --> VR[Voice Recognition]
    P --> MV[Machine Vision]
```

---

## 2. Expert Systems

- **Definition:** Computer programs that emulate **human expert decision-making** in a narrow domain using encoded knowledge.
- **Strengths:** Transparent reasoning, works with rules, explains "why".
- **Weaknesses:** Knowledge acquisition bottleneck, brittle outside domain, manual rule maintenance.

### 2.1 Architecture

```mermaid
flowchart LR
    U[User] --> UI[User Interface]
    UI --> IE{{Inference Engine}}
    KB[(Knowledge Base<br/>IF-THEN rules)]
    WM[(Working Memory<br/>Facts)]
    IE <--> KB
    IE <--> WM
    IE --> EX[Explanation Facility]
    KU[Knowledge Engineer] -->|acquire| KB
    EXP[Domain Expert] -->|knowledge| KU
    EX --> UI
```

| Component | Role |
|---|---|
| **Knowledge Base** | Domain rules & facts (IF–THEN) |
| **Working Memory** | Current case facts |
| **Inference Engine** | Forward/backward chaining |
| **User Interface** | Query & dialogue |
| **Explanation Facility** | Justifies conclusions ("why/how") |
| **Knowledge Acquisition** | Expert → rules (engineer) |

- **Example:** MYCIN (medical diagnosis), XCON (computer configuration), DENDRAL (chemistry).
- Uses **forward/backward chaining** + **conflict resolution** (from earlier topic).

---

## 3. Machine Learning

- **Definition:** Algorithms that **improve performance** on a task with **experience/data**.
- Formal: learn $f: X \to Y$ minimizing loss $L$ over data $D = \{(x_i, y_i)\}$.

$$\hat{f} = \arg\min_{f \in \mathcal{H}} \; \frac{1}{n}\sum_{i=1}^{n} L\big(y_i, f(x_i)\big) + \lambda\,\Omega(f)$$

- $\mathcal{H}$ = hypothesis space, $\Omega$ = regularization.

### 3.1 Types of Machine Learning

```mermaid
flowchart TD
    ML[Machine Learning] --> SL[Supervised]
    ML --> UL[Unsupervised]
    ML --> RL[Reinforcement]
    ML --> SSL[Semi-supervised / Self-supervised]
    SL --> CL[Classification]
    SL --> RG[Regression]
    UL --> CLU[Clustering]
    UL --> DR[Dimensionality Reduction]
    RL --> AG[Agent learns via reward]
```

| Type | Data | Goal | Examples |
|---|---|---|---|
| **Supervised** | Labeled $(x,y)$ | Predict $y$ | Spam filter, price prediction |
| **Unsupervised** | Unlabeled $x$ | Find structure | K-means, PCA |
| **Reinforcement** | Reward signal | Learn policy | Game AI, robotics |
| **Semi-supervised** | Few labels + many unlabeled | Leverage both | Web classification |

- **Supervised split:** **Classification** (discrete $y$) vs **Regression** (continuous $y$).
- **Key issues:** overfitting vs underfitting, bias–variance tradeoff.

$$\text{Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$$

---

## 4. Neural Networks & Deep Learning

- **Neural network:** layered units computing weighted sums + nonlinear activation.

$$z^{(l)} = W^{(l)} a^{(l-1)} + b^{(l)}, \qquad a^{(l)} = \sigma\!\left(z^{(l)}\right)$$

- **Activation** $\sigma$: ReLU, sigmoid, tanh.
- **Learning:** minimize loss via **gradient descent** + **backpropagation**.

$$W \leftarrow W - \eta \frac{\partial L}{\partial W}$$

```mermaid
flowchart LR
    I[Input layer] --> H1[Hidden layer 1]
    H1 --> H2[Hidden layer 2]
    H2 --> O[Output layer]
    O --> L[Loss]
    L -->|backprop| I
```

- **Deep Learning:** neural networks with **many layers**; learns features automatically.
- **Why deep?** Hierarchical feature learning (edges → shapes → objects).

| Aspect | Classical ML | Deep Learning |
|---|---|---|
| Features | Hand-crafted | Learned automatically |
| Data need | Small/medium | Large |
| Compute | CPU | GPU/TPU |
| Interpretability | Higher | Lower |
| Examples | SVM, RF | CNN, RNN, Transformer |

- **Common architectures:** CNN (vision), RNN/LSTM (sequences), Transformer (NLP).

---

## 5. AI Problems (Application Domains)

### 5.1 Natural Language Processing (NLP)

- Enable machines to **understand & generate human language**.
- Tasks: translation, sentiment analysis, NER, summarization, chatbots.
- Pipeline: tokenization → parsing → embeddings → model.

```mermaid
flowchart LR
    T[Text] --> TOK[Tokenize] --> EMB[Embeddings] --> M[Model] --> OUT[Translation / Sentiment / Answer]
```

### 5.2 Pattern Recognition

- Classify **patterns** in data (shapes, signals, images).
- Uses statistical & ML methods: templates, classifiers, clustering.
- Applications: OCR, biometrics, handwriting, fault detection.

$$\text{Recognize: } x \mapsto c \quad \text{by maximizing } P(c \mid x)$$

### 5.3 Voice Recognition (Speech)

- Convert **speech → text** (ASR); reverse is TTS.
- Steps: acoustic features → acoustic model → language model → decoded text.

$$\hat{W} = \arg\max_{W} P(O \mid W)\,P(W)$$

- $O$ = acoustic observation, $W$ = word sequence (Bayes!).
- Applications: voice assistants, dictation, call centers.

### 5.4 Machine Vision (Computer Vision)

- Extract **meaning from images/video**.
- Tasks: classification, detection, segmentation, tracking.
- Core: CNNs learn spatial features.

```mermaid
flowchart LR
    IMG[Image] --> CV[CNN feature extractor] --> HEAD[Classifier / Detector] --> R[Label / Box / Mask]
```

- Applications: self-driving, medical imaging, face recognition, quality control.

### 5.5 Domain Comparison

| Domain | Input | Output | Core tech |
|---|---|---|---|
| **NLP** | Text | Meaning / text | Transformers, embeddings |
| **Pattern Recognition** | Any signal | Class label | Statistical/ML classifiers |
| **Voice Recognition** | Audio | Text | Acoustic + language models |
| **Machine Vision** | Image/video | Labels, boxes, masks | CNNs, ViTs |

---

## 6. Putting It Together

| Subset | Nature | Key idea |
|---|---|---|
| **Expert Systems** | Rule-based | Encode expert knowledge |
| **Machine Learning** | Data-driven | Learn from examples |
| **Deep Learning** | Representation learning | Multi-layer networks |
| **NLP** | Language domain | Understand/generate text |
| **Pattern Recognition** | Classification domain | Recognize structures |
| **Voice Recognition** | Speech domain | Audio → text |
| **Machine Vision** | Vision domain | Images → meaning |

- **Rule-based** = explicit knowledge; **learning-based** = implicit knowledge from data; **applied domains** = where these techniques solve real problems.

---

## 7. Master Webchart

```mermaid
mindmap
  root((Subsets of AI))
    Expert Systems
      Knowledge Base
      Working Memory
      Inference Engine
      Explanation Facility
      Knowledge Acquisition
      Examples MYCIN XCON
    Machine Learning
      Supervised
        Classification
        Regression
      Unsupervised
        Clustering
        Dimensionality Reduction
      Reinforcement
      Semi-supervised
    Neural Networks
      Layers and neurons
      Backpropagation
      Deep Learning
      CNN RNN Transformer
    AI Problems
      NLP
        Translation
        Sentiment
      Pattern Recognition
        OCR
        Biometrics
      Voice Recognition
        ASR
        TTS
      Machine Vision
        Detection
        Segmentation
```

- **Key takeaway:** AI = **expert systems (rules)** + **ML/DL (learning)** + **applied problem domains (NLP, vision, speech, patterns)**; deep learning now powers most modern solutions in these domains.