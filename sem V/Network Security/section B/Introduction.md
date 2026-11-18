# Cyber Crime & Cyber Law 
---

## 1. Introduction to Cyber Crime

**Definition:** Any criminal activity that involves a computer, networked device, or the Internet as a target, tool, or medium.

```mermaid
flowchart LR
    A[Cyber Crime] --> B[Computer as TARGET]
    A --> C[Computer as TOOL]
    A --> D[Computer as INCIDENTAL]
    B --> B1[Hacking, Virus, DDoS]
    C --> C1[Fraud, Identity Theft, Spam]
    D --> D1[Data stored on device]
```

### Common Types

- **Hacking** — unauthorized access to systems
- **Phishing / Vishing** — deceptive credential theft
- **Identity Theft** — misuse of personal data
- **Cyber Stalking** — harassment via digital channels
- **Ransomware** — encrypting data for extortion
- **Financial Fraud** — credit card / net banking scams
- **Data Breach** — unauthorized data exfiltration

### Cyber Crime vs. Conventional Crime

| Aspect | Conventional Crime | Cyber Crime |
|--------|-------------------|-------------|
| **Scene** | Physical location | Virtual / borderless |
| **Evidence** | Tangible (fingerprints, weapons) | Digital (logs, packets, hashes) |
| **Jurisdiction** | Clearly defined | Complex, multi-national |
| **Speed** | Slower to commit | Instant, automated |
| **Perpetrator Identity** | Often known/locatable | Often anonymous |
| **Investigation** | Local police | Cyber cell + forensic experts |

---

## 2. Introduction to Cyber Law

**Definition:** Legal frameworks governing the use of computers, Internet, and digital communication — covering offences, liability, and rights.

```mermaid
mindmap
  root((Cyber Law))
    IT Act 2000
      E-commerce
      Digital Signatures
      Cyber Offences
    IPC/BNS
      Traditional crimes extended
    Copyright Act
      Software piracy
    Evidence Act
      Electronic evidence
    International
      Budapest Convention
```

---

## 3. Approaches for Cybercrime Investigation

```mermaid
flowchart TD
    A[Crime Reported] --> B[Initial Assessment]
    B --> C{Type of Crime?}
    C -->|Financial| D[Financial Trail Analysis]
    C -->|Data Breach| E[Network Forensics]
    C -->|Harassment| F[Social Media / Log Analysis]
    D --> G[Evidence Collection]
    E --> G
    F --> G
    G --> H[Forensic Imaging & Hashing]
    H --> I[Analysis & Reconstruction]
    I --> J[Report & Prosecution]
```

### Key Investigation Approaches

- **Reactive Investigation** — responds after incident, uses logs & forensics
- **Proactive Investigation** — honeypots, monitoring, threat intel
- **Digital Forensics** — disk, network, mobile, memory, cloud forensics
- **OSINT** — open-source intelligence (social media, registries)
- **Undercover / Sting Operations** — posing online to catch offenders
- **Financial Trail Analysis** — bank records, crypto ledgers

### Comparison of Approaches

| Approach | When Used | Strength | Limitation |
|----------|-----------|----------|-----------|
| Reactive | Post-incident | Proven, evidence-based | Slow; loss already done |
| Proactive | Ongoing threat | Prevents damage | Resource-intensive, privacy concerns |
| Digital Forensics | Always | Court-defensible | Needs skilled experts |
| OSINT | Reconnaissance | Low cost | Incomplete, unverified |

```mermaid
flowchart LR
    subgraph Reactive
    R1[Logs] --> R2[Image] --> R3[Analyze]
    end
    subgraph Proactive
    P1[Honeypot] --> P2[Monitor] --> P3[Alert]
    end
```

---

## 4. Cyber Evidence

**Definition:** Any digital data stored or transmitted in digital form that is legally admissible in court.

### Sources of Cyber Evidence

```mermaid
mindmap
  root((Cyber Evidence))
    Devices
      Hard disks
      Mobiles
      USB drives
    Network
      Logs
      PCAP files
      Router records
    Cloud
      Emails
      Backups
      SaaS logs
    Social
      Posts
      Messages
      Metadata
```

### Golden Rules of Cyber Evidence

- **Preserve** — never work on original; use write-blockers
- **Authenticity** — prove origin, integrity, chain of custody
- **Chain of Custody** — documented handover at every step
- **Hash Values** — MD5/SHA for integrity verification
- **Admissibility** — Section 65B of Indian Evidence Act (now BSA 2023)

```mermaid
flowchart TD
    A[Seize] --> B[Label & Document]
    B --> C[Hash Original]
    C --> D[Forensic Image]
    D --> E[Hash Copy]
    E --> F{Hash Match?}
    F -->|Yes| G[Analyze Copy]
    F -->|No| H[Re-image]
    G --> I[Report + Chain of Custody]
```

### Cyber Evidence vs. Physical Evidence

| Aspect | Physical Evidence | Cyber Evidence |
|--------|-------------------|----------------|
| **Nature** | Tangible | Intangible / data |
| **Fragility** | Stable | Easily altered/deleted |
| **Storage** | Physical vault | Encrypted, volatile |
| **Copy** | Not possible | Bit-stream copies possible |
| **Authentication** | Forensic tests | Hash + chain of custody |
| **Volatility** | Low | High (RAM, sessions) |

---

## 5. Cyber Ethics

**Definition:** Set of moral principles guiding responsible use of computers and the Internet.

### Core Principles

```mermaid
mindmap
  root((Cyber Ethics))
    Respect
      Privacy
      IP rights
    Integrity
      No hacking
      No forgery
    Responsibility
      Safe browsing
      Reporting abuse
    Fairness
      No cyberbullying
      No discrimination
```

### Ten Commandments of Computer Ethics (Excerpt)

- Do not use a computer to harm others
- Do not interfere with others' computer work
- Do not snoop in others' files
- Do not use a computer to steal
- Do not use a computer to bear false witness
- Do not copy proprietary software without payment
- Do not use others' resources without authorization

### Cyber Law vs. Cyber Ethics

| Basis | Cyber Law | Cyber Ethics |
|-------|-----------|--------------|
| **Nature** | Codified, enforceable | Moral, voluntary |
| **Enforcement** | Courts, police | Conscience, society |
| **Scope** | Defined offences | Broader conduct |
| **Punishment** | Legal penalty | Social/moral sanction |

---

## 6. Cyber Terror

**Definition:** Politically or ideologically motivated attacks against information systems to cause fear, disruption, or harm.

```mermaid
flowchart LR
    A[Cyber Terror] --> B[Targets]
    A --> C[Methods]
    A --> D[Goals]
    B --> B1[Critical Infrastructure]
    B --> B2[Government Systems]
    B --> B3[Financial Networks]
    C --> C1[Malware]
    C --> C2[DDoS]
    C --> C3[SCADA Attacks]
    C --> C4[Data Theft]
    D --> D1[Fear]
    D --> D2[Disruption]
    D --> D3[Political Leverage]
```

### Cyber Crime vs. Cyber Terror vs. Cyber Warfare

| Aspect | Cyber Crime | Cyber Terror | Cyber Warfare |
|--------|-------------|--------------|----------------|
| **Motive** | Profit | Ideology / politics | State interests |
| **Actor** | Individual / gang | Terror group | Nation-state |
| **Target** | Data, money | Critical infra | Military / state systems |
| **Scale** | Usually local | Wide impact | National / global |
| **Legal Response** | IT Act / IPC | + UAPA | International law |

---

## 7. Overview of IT Act, 2000

**Enacted:** 9 June 2000 | **Amended:** 2008 (major) | **Objective:** Legal recognition of e-commerce, digital signatures, and cyber offences.

```mermaid
flowchart LR
    A[IT Act 2000] --> B[Ch. I: Definitions]
    A --> C[Ch. II: Digital Signature]
    A --> D[Ch. III: E-Governance]
    A --> E[Ch. IV: E-Records & Signatures]
    A --> F[Ch. V: Certifying Authorities]
    A --> G[Ch. VI: Regulation of CAs]
    A --> H[Ch. VII: Electronic Signature]
    A --> I[Ch. VIII: Duties of Subscribers]
    A --> J[Ch. IX: Penalties & Adjudication]
    A --> K[Ch. X: Cyber Appellate Tribunal]
    A --> L[Ch. XI: Offences]
    A --> M[Ch. XII: Network Service Providers]
```

### Key Objectives

- Give **legal recognition** to electronic records & digital signatures
- Facilitate **e-governance** and e-filing
- Define **cyber offences** and **penalties**
- Establish **Cyber Appellate Tribunal** & **Certifying Authorities**
- Protect **sensitive personal data** (Section 43A, 72A)

### Important Sections at a Glance

| Section | Offence / Provision | Penalty |
|---------|---------------------|---------|
| **Sec 43** | Damage to computer / data | Civil compensation |
| **Sec 43A** | Failure to protect data | Compensation |
| **Sec 65** | Tampering with source code | Imprisonment + fine |
| **Sec 66** | Computer-related offences (hacking) | Up to 3 yrs / ₹5 lakh |
| **Sec 66C** | Identity theft | Up to 3 yrs / ₹1 lakh |
| **Sec 66D** | Cheating by impersonation | Up to 3 yrs / ₹1 lakh |
| **Sec 66E** | Privacy violation | Up to 3 yrs / ₹2 lakh |
| **Sec 66F** | Cyber terrorism | Life imprisonment |
| **Sec 67** | Obscene material | Up to 3 yrs + fine |
| **Sec 67A** | Sexually explicit content | Up to 5 yrs + fine |
| **Sec 69** | Interception powers | Procedural |
| **Sec 72** | Breach of confidentiality | Up to 2 yrs / ₹1 lakh |
| **Sec 74** | Publication of digital signature for fraud | Up to 2 yrs / ₹1 lakh |

### Structure of IT Act

```mermaid
flowchart LR
    A[IT Act 2000] --> B[13 Chapters]
    B --> C[90 Sections]
    B --> D[4 Schedules]
    A --> E[Rules & Regulations]
    A --> F[Certifying Authorities]
    A --> G[Adjudicating Officers]
```

### Adjudication Flow under IT Act

```mermaid
flowchart TD
    A[Complaint / Offence] --> B{Contravention?}
    B -->|Civil| C[Adjudicating Officer]
    B -->|Criminal| D[Court / Police]
    C --> E{Appeal?}
    D --> F[Trial]
    E -->|Yes| G[Cyber Appellate Tribunal]
    G --> H[High Court]
    F --> H
    H --> I[Supreme Court]
```

### Strengths & Limitations

| Strengths | Limitations |
|-----------|-------------|
| Legal basis for e-commerce | Outdated terminology (digital vs electronic signature) |
| Defined cyber offences | Many sections vague |
| Established adjudication bodies | Slow tribunal mechanisms |
| Recognised electronic evidence | Privacy safeguards weak |
| Cybersecurity framework | Inadequate for new tech (AI, crypto, IoT) |

### IT Act & Related Laws

```mermaid
flowchart LR
    A[Legal Framework] --> B[IT Act 2000]
    A --> C[IPC / BNS]
    A --> D[Evidence Act / BSA 2023]
    A --> E[Copyright Act]
    A --> F[POCSO / UAPA]
    A --> G[DPDP Act 2023]
    B --> H[Cyber Offences]
    C --> H
    D --> I[E-Evidence]
    G --> J[Privacy]
```

---

## 8. Master Webchart — All Topics

```mermaid
flowchart LR
    ROOT((Cyber Crime & Cyber Law))

    ROOT --> A[Introduction]
    ROOT --> B[Cyber Law Basics]
    ROOT --> C[Investigation Approaches]
    ROOT --> D[Cyber Evidence]
    ROOT --> E[Cyber Ethics]
    ROOT --> F[Cyber Terror]
    ROOT --> G[IT Act 2000]

    A --> A1[Definition]
    A --> A2[Types: Hacking, Phishing, Ransomware]
    A --> A3[Crime vs Conventional Crime]

    B --> B1[Legal Frameworks]
    B --> B2[Jurisdiction Issues]
    B --> B3[International Conventions]

    C --> C1[Reactive]
    C --> C2[Proactive]
    C --> C3[Forensics]
    C --> C4[OSINT]
    C --> C5[Financial Trail]

    D --> D1[Sources: Device/Net/Cloud/Social]
    D --> D2[Chain of Custody]
    D --> D3[Hashing & Imaging]
    D --> D4[Admissibility - Sec 65B]

    E --> E1[Respect / Privacy]
    E --> E2[Integrity / No Hacking]
    E --> E3[Responsibility]
    E --> E4[Ethics vs Law]

    F --> F1[Definition & Motive]
    F --> F2[Critical Infra Targets]
    F --> F3[Crime vs Terror vs Warfare]

    G --> G1[Objectives]
    G --> G2[Chapters I-XIII]
    G --> G3[Key Sections 43-74]
    G --> G4[Adjudication Flow]
    G --> G5[Strengths & Limits]

    style ROOT fill:#1f6feb,color:#fff
    style A fill:#dbeafe
    style B fill:#dbeafe
    style C fill:#dcfce7
    style D fill:#dcfce7
    style E fill:#fef9c3
    style F fill:#fef9c3
    style G fill:#fce7f3
```

---

## Quick Revision Table

| Topic | One-line Key Takeaway |
|-------|----------------------|
| Cyber Crime | Digital offences — target, tool, or incidental |
| Cyber Law | IT Act + IPC + Evidence Act framework |
| Investigation | Reactive, proactive, forensic, OSINT paths |
| Cyber Evidence | Preserve → Hash → Image → Analyze → Document |
| Cyber Ethics | Moral guide beyond legal minimum |
| Cyber Terror | Ideologically driven infrastructure attacks |
| IT Act 2000 | 13 chapters, 90 sections, 4 schedules |

> **Exam Tip:** Always link **offence → relevant IT Act section → evidence requirement → investigation approach** in answers.