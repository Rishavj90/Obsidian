# Image Forensics & Cyber Crimes in India 

> **Scope:** Image Forgery History → Attack Types → Detection Classification → Forgery Localization → India Cyber Crime Case Study

---

## 1. History of Digital Image Forgery

**Key Idea:** Image manipulation predates digital photography; technology has only accelerated scale and sophistication .

### Timeline of Forgery Evolution

```mermaid
flowchart TD
    A[1825: First photograph<br/>Niépce] --> B[1860s: Darkroom manipulation<br/>Lincoln composite photo]
    B --> C[20th century: Political retouching<br/>Stalin, Mao, Hitler]
    C --> D[1990s: Digital editing<br/>Photoshop era]
    D --> E[2000s: Internet misinformation]
    E --> F[2020s: AI-generated<br/>Deepfakes & diffusion models]
```

### Analog vs. Digital Forgery

| Aspect | Analog (Darkroom) | Digital (Software/AI) |
|--------|-------------------|----------------------|
| **Tools** | Chemicals, negatives, airbrush | Photoshop, GANs, diffusion models |
| **Skill required** | High (trained experts) | Low to moderate |
| **Detection** | Negative examination, grain analysis | Algorithmic forensics |
| **Scale** | Limited copies | Instant global distribution |
| **Trace visibility** | Physical artifacts | Pixel-level, compression, noise patterns |

---

## 2. Types of Digital Image Forgery Attacks

```mermaid
mindmap
  root((Image Forgery Types))
    Copy-Move
      Duplicate region within same image
    Splicing
      Paste region from another image
    Inpainting / Removal
      Erase objects, fill background
    Retouching / Enhancement
      Selective contrast, color changes
    Recapturing
      Photograph of a photo/screen
    AI-Synthesized
      GAN / Diffusion generated
    Deepfakes
      Face/expression manipulation
```

### Attack Type Comparison

| Forgery Type | Mechanism | Primary Detection Signal | Difficulty |
|--------------|-----------|--------------------------|------------|
| **Copy-Move** | Copy region → paste in same image  | Duplicate keypoints, identical noise | Medium |
| **Splicing** | Cut from image A → paste into image B  | Edge inconsistencies, compression mismatch | Medium–High |
| **Inpainting** | Remove object → fill background | Missing CFA traces, texture synthesis artifacts | High |
| **Retouching** | Local contrast/color adjustment | CFA correlation break  | Low–Medium |
| **Recapturing** | Photograph a photograph | Moiré patterns, halftone distortion | Medium |
| **AI-Generated** | Diffusion/GAN synthesis | Frequency artifacts, semantic incoherence | Very High |

---

## 3. Classification of Forgery Detection Techniques

```mermaid
flowchart TD
    A[Image Forgery Detection] --> B[Active]
    A --> C[Passive / Blind]
    B --> B1[Digital Watermark]
    B --> B2[Digital Signature]
    C --> C1[Classical / Handcrafted]
    C --> C2[Deep Learning]
    C1 --> C1a[Copy-Move: SIFT, SURF, block-matching]
    C1 --> C1b[Splicing: CFA, DCT, JPEG artifacts]
    C2 --> C2a[CNN-based]
    C2 --> C2b[Transformer / Mamba-based]
    C2 --> C2c[Transfer Learning + Pretrained Models]
```

### Active vs. Passive Detection

| Basis | Active | Passive (Blind) |
|-------|--------|-----------------|
| **Requirement** | Watermark or signature embedded at capture | No prior information needed |
| **Applicability** | Limited to equipped cameras | Any image |
| **Strength** | High reliability if intact | Universal, practical |
| **Limitation** | Watermark removable; not widespread | Computationally heavy; lower certainty |

### Classical vs. Deep Learning Detection

| Aspect | Classical | Deep Learning |
|--------|-----------|---------------|
| **Features** | Handcrafted (DCT, CFA, SIFT) | Learned automatically |
| **Accuracy** | Moderate | High (e.g., 97.9% on CASIA)  |
| **Robustness** | Fails on post-processing | More resilient with training |
| **Data need** | Low | Large labeled datasets |
| **Interpretability** | High | Lower (black-box) |

```mermaid
flowchart TD
    A[Input Image] --> B{Detection Approach}
    B --> C[Classical Pipeline]
    B --> D[Deep Learning Pipeline]
    C --> C1[Feature Extract<br/>CFA/DCT/Keypoints]
    C1 --> C2[Classifier<br/>SVM/Threshold]
    D --> D1[CNN / Transformer]
    D1 --> D2[End-to-End<br/>Classification + Mask]
    C2 --> E[Authentic / Forged]
    D2 --> E
```

---

## 4. Localization of Image Forgery

**Definition:** Beyond binary classification, **localization** identifies *which pixels/regions* were manipulated.

### Localization Workflow

```mermaid
flowchart TD
    A[Input Image] --> B[Feature Extraction]
    B --> C[Anomaly Detection]
    C --> D[Generate Tampering Mask]
    D --> E[Refine Boundaries]
    E --> F[Output: Pixel-level Localization]
    F --> G[Forensic Report]
```

### Localization Techniques

| Technique | Principle | Example Method |
|-----------|-----------|----------------|
| **Block-based** | Divide into blocks; detect inconsistent blocks | DCT coefficient analysis |
| **Keypoint-based** | Match duplicated keypoints | SIFT + clustering |
| **Noise residual** | Tampered regions have different noise | Noise inconsistency maps |
| **Deep segmentation** | CNN outputs pixel mask | CABF-Net dual-branch  |
| **Multi-scale** | Fuse coarse + fine features | MVSS-Net, ObjectFormer |

### Localization vs. Detection

| Aspect          | Detection         | Localization                   |
| --------------- | ----------------- | ------------------------------ |
| **Output**      | Label (real/fake) | Pixel mask / bounding box      |
| **Granularity** | Image-level       | Region-level                   |
| **Difficulty**  | Lower             | Higher (faint boundaries)      |
| **Use Case**    | Triage            | Legal evidence, forensic proof |

---

## 5. Case Study: Cyber Crimes in India

### Scale of the Problem

```mermaid
flowchart TD
    A[2020: 50,035 cases] --> B[2024: 101,928 cases]
    B --> C[Doubled in 4 years]
    C --> D[Financial fraud losses<br/>₹55,659 crore 2020–2025]
    D --> E[80%+ losses in 2024–25 alone]
```

**Key Data Points:**
- Cyber crime cases rose from **50,035 (2020)** to **101,928 (2024)** 
- **80%+** of all cyber fraud losses since 2020 occurred in just 2024–2025 
- Digital arrest scams extorted **₹3,000+ crore** till Nov 2025 
- ED identified proceeds of crime worth **₹35,925 crore** in 257 cyber cases 

### Case 1: Naresh Gujral Impersonation Fraud (₹7.8 Crore)

```mermaid
flowchart TD
    A[Fraudsters impersonate Naresh Gujral] --> B[Manipulate employee's phone contacts]
    B --> C[Replace number, keep profile photo]
    C --> D[Direct 4 RTGS transfers]
    D --> E[₹7.8 crore siphoned]
    E --> F[Police freeze ₹4 crore]
```

- **Method:** Social engineering + contact list manipulation 
- **Lesson:** Trust exploitation, not technical hacking, remains primary vector

### Case 2: Rajkot Mule Account Fraud (₹2,500+ Crore)

```mermaid
flowchart TD
    A[Insider bank officials] --> B[Create fraudulent accounts]
    B --> C[Launder stolen funds]
    C --> D[Thousands of low-value transactions]
    D --> E[Evade detection thresholds]
    E --> F[Operation Mule Hunt: 20 arrested]
```

- **Insider collusion:** 3 private bank officials arrested 
- **Method:** Mule accounts + transaction structuring

### Case 3: Digital Arrest Scams

```mermaid
flowchart TD
    A[Fraudster impersonates police/CBI] --> B[Video call with fake uniform/background]
    B --> C[Threatens prosecution]
    C --> D[Coerces transfer to safe account]
    D --> E[Victim loses savings]
```

- **Judicial response:** Delhi HC denied bail; Supreme Court called fraudsters “parasites” 
- **Scale:** ₹3,000+ crore till Nov 2025 

### Cyber Crime Case Types in India

| Crime Type | Method | Forensics Relevance |
|------------|--------|---------------------|
| **Digital Arrest** | Impersonation, coercion | Call records, video metadata |
| **Mule Account Fraud** | Structuring, laundering | Transaction graph analysis |
| **Phishing / Fake Websites** | Credential theft | URL/header analysis, image cloning |
| **Deepfake / Synthetic Media** | AI-generated content | Image forgery detection, localization |
| **Identity Theft** | Credential misuse | Log correlation |

---

## 6. Master Webchart — All Topics

```mermaid
flowchart LR
    ROOT((Image Forensics & India Cyber Crime))

    ROOT --> A[Forgery History]
    ROOT --> B[Attack Types]
    ROOT --> C[Detection Classification]
    ROOT --> D[Localization]
    ROOT --> E[India Case Study]

    A --> A1[Analog: Darkroom]
    A --> A2[Digital: Photoshop]
    A --> A3[AI: Deepfakes/Diffusion]

    B --> B1[Copy-Move]
    B --> B2[Splicing]
    B --> B3[Inpainting]
    B --> B4[Retouching]
    B --> B5[Recapturing]
    B --> B6[AI-Synthesized]

    C --> C1[Active: Watermark/Signature]
    C --> C2[Passive: Blind Detection]
    C2 --> C2a[Classical: CFA/DCT/SIFT]
    C2 --> C2b[Deep Learning: CNN/Transformer]

    D --> D1[Pixel-level Mask]
    D --> D2[Block / Keypoint / Noise]
    D --> D3[Dual-branch Networks]

    E --> E1[Case Volume: 50k→101k]
    E --> E2[Gujral Fraud: Social Engineering]
    E --> E3[Rajkot Mule: Insider Collusion]
    E --> E4[Digital Arrest: ₹3000Cr+]
    E --> E5[Legal Response: Courts, ED]

    style ROOT fill:#1f6feb,color:#fff
    style A fill:#dbeafe
    style B fill:#dcfce7
    style C fill:#fef9c3
    style D fill:#fce7f3
    style E fill:#fee2e2
```

---

## Quick Revision Table

| Topic | One-line Key Takeaway |
|-------|----------------------|
| **Forgery History** | Darkroom → Photoshop → AI; each era lowers skill barrier  |
| **Copy-Move** | Duplicate region *within* same image  |
| **Splicing** | Paste region *from another* image  |
| **Active Detection** | Requires watermark/signature; limited practicality |
| **Passive Detection** | No prior info; classical (handcrafted) vs. deep learning |
| **Localization** | Pixel-level mask; harder than binary classification  |
| **India Scale** | Cases doubled 2020–2024; ₹55k+ crore fraud losses  |
| **Primary Vector** | Social engineering + insider collusion, not zero-days  |

> **Exam Tip:** For image forensics questions, structure as: **Attack Type → Detection Signal → Localization Method → Evidentiary Value**. For India case studies, link **crime method → forensic artifact → legal outcome**.