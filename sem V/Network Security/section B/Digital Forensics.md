# Digital Forensics & Network Forensics
---

## 1. Digital Forensics: History & Challenges

**Definition (NIST):** The application of science to the identification, collection, examination, and analysis of data while preserving integrity and maintaining strict chain of custody .

### Brief History

```mermaid
flowchart TD
    A[1980s: First PC crimes] --> B[1990s: FBI CART, EnCase]
    B --> C[2000s: NIST CFTT, Live forensics]
    C --> D[2010s: Mobile & Cloud forensics]
    D --> E[2020s: IoT, AI-assisted forensics]
```

### Core Challenges

| Challenge Category | Description |
|--------------------|-------------|
| **Technical** | Encryption, anti-forensics, volatile memory, huge data volumes |
| **Legal** | Jurisdiction, admissibility, privacy laws, chain of custody |
| **Operational** | Tool validation, skilled examiner shortage, time pressure |
| **Cloud/IoT** | Data distributed across providers; limited device access  |

```mermaid
flowchart LR
    A[Forensic Challenges] --> B[Technical]
    A --> C[Legal]
    A --> D[Operational]
    B --> B1[Encryption / Obfuscation]
    B --> B2[Anti-forensics tools]
    B --> B3[Data volume & heterogeneity]
    C --> C1[Cross-border jurisdiction]
    C --> C2[Chain of custody gaps]
    C --> C3[Privacy vs investigation]
    D --> D1[Cost of tools]
    D --> D2[Training gap]
    D --> D3[Tool reliability challenge]
```

---

## 2. Types of Digital Forensics

Digital forensics is subdivided into at least **five recognized branches**, each targeting a distinct class of digital artifact .

```mermaid
mindmap
  root((Digital Forensics Types))
    Computer Forensics
      Disks, Registry, Logs
    Mobile Forensics
      Calls, SMS, App data, Location
    Network Forensics
      PCAP, NetFlow, Intrusion paths
    Memory Forensics
      RAM, Processes, Encryption keys
    Cloud Forensics
      SaaS logs, IaaS images
```

### Comparison of Forensics Branches

| Branch | Target Artifacts | Key Challenge | Typical Tools |
|--------|------------------|---------------|---------------|
| **Computer** | Disk images, deleted files, registry | Data volume, encryption | EnCase, FTK, Autopsy  |
| **Mobile** | Call logs, messages, app data, GPS | Locked devices, proprietary formats | Cellebrite, Magnet AXIOM |
| **Network** | PCAP, logs, NetFlow, headers | Encrypted traffic, volatility | Wireshark, tcpdump, Zeek |
| **Memory** | RAM dumps, running processes | Volatility of data | Volatility, Rekall |
| **Cloud** | Provider logs, API records | Multi-tenancy, jurisdiction | Provider-native tools, Cado  |

---

## 3. Forensic Psychology & Criminal Profiling

**Forensic Psychology in Cybercrime:** Applying psychological principles to understand offender behavior, motivation, and personality to assist investigations.

**Criminal Profiling:** Creating a psychological profile of an *unknown* offender based on crime scene behavior and digital traces .

### Profiling Approaches

```mermaid
flowchart TD
    A[Cyber Offender Profiling] --> B[Deductive Profiling]
    A --> C[Inductive Profiling]
    B --> B1[Analyze specific crime scene]
    B --> B2[Infer offender characteristics]
    C --> C1[Compare with known offender database]
    C --> C2[Statistical patterns]
```

### Hacker Characteristics (from literature)

| Trait | Description |
|-------|-------------|
| **Technical skill** | At least minimal technical competence  |
| **Disrespect for norms** | Feels beyond legal reach  |
| **Risk-taking** | Need for thrill, subordinating others  |
| **Motivation** | Entertainment, profit, or political ideology  |
| **Intelligence** | Often above average, problem-solvers  |

### Profiling Workflow

```mermaid
flowchart TD
    A[Crime Scene Analysis] --> B[Digital Trace Extraction]
    B --> C[Behavioral Pattern Identification]
    C --> D[Motive & Skill Assessment]
    D --> E[Offender Profile Draft]
    E --> F[Investigation Leads / Honeypot]
```

---

## 4. Current Tools: Computer Forensics & Data Recovery

```mermaid
mindmap
  root((Forensic Tools))
    Commercial Suites
      EnCase / OpenText
      FTK
      X-Ways Forensics
    Open Source
      Autopsy / Sleuth Kit
      PALADIN
      OSForensics
    Specialized
      Registry Recon
      WinHex
      Email viewers
```

### Tool Categories & Examples

| Category | Tools | Use Case |
|----------|-------|----------|
| **Full Suites** | OpenText EnCase, X-Ways Forensics | End-to-end investigation  |
| **Open Source** | Autopsy + Sleuth Kit | Disk imaging, file recovery  |
| **Data Recovery** | WinHex, OSForensics | Deleted file recovery, hex editing  |
| **Live Triage** | PALADIN, RECON ITR | Bootable forensic acquisition  |
| **Email Forensics** | Aid4Mail, Sherlock Forensics | PST/OST analysis, header tracing  |

### Standard Forensic Process (NIST SP 800-86)

```mermaid
flowchart LR
    A[Collection] --> B[Examination]
    B --> C[Analysis]
    C --> D[Reporting]
    A -.-> A1[Bit-for-bit image + Hash]
    B -.-> B1[Work on copy only]
    C -.-> C1[Reconstruct timeline]
    D -.-> D1[Reproducible findings]
```

---

## 5. Network Forensics: IP Tracing & Email Headers

### Tracing IP Addresses

```mermaid
flowchart TD
    A[IP Address Found] --> B{Public or Private?}
    B -->|Private| C[Internal DHCP / NAT Logs]
    B -->|Public| D[WHOIS Lookup]
    D --> E[ISP Subscriber Records]
    E --> F[Legal Request / Subpoena]
    C --> G[Local Network Logs]
    G --> F
```

**Key limitations:** VPN, Tor, and proxy servers prevent accurate attribution .

### Email Header Investigation

Email headers contain **routing data, timestamps, and sender IPs** critical for traceback .

```mermaid
flowchart TD
    A[Email Received] --> B[Extract Full Headers]
    B --> C[Analyze Received: fields]
    C --> D[Identify Originating IP]
    D --> E[Check SPF / DKIM / DMARC]
    E --> F{IP matches sender?}
    F -->|No| G[Spoofing / Phishing likely]
    F -->|Yes| H[Verify sender legitimacy]
```

**Critical Header Fields:**

| Header | Purpose |
|--------|---------|
| `Received:` | Chain of mail servers (bottom = origin) |
| `Return-Path:` | Bounce address (often spoofed) |
| `Message-ID:` | Unique identifier, domain reveals origin |
| `X-Originating-IP:` | Sender IP (if present) |
| `Authentication-Results:` | SPF/DKIM/DMARC verdicts |

---

## 6. Malware

**Definition:** Malicious software designed to disrupt, damage, or gain unauthorized access.

```mermaid
mindmap
  root((Malware Types))
    Virus
      Attaches to files
    Worm
      Self-replicates via network
    Trojan
      Disguised as legitimate
    Ransomware
      Encrypts for extortion
    Rootkit
      Hides deep in OS
    Spyware / Keylogger
      Steals data
    Botnet Agent
      Remote control
```

### Malware Analysis Approaches

| Approach | Method | Strength | Limitation |
|----------|--------|----------|-----------|
| **Static** | Code inspection, disassembly (IDA Pro) | Safe, no execution | Defeated by obfuscation/packing  |
| **Dynamic** | Sandbox execution, API monitoring | Reveals behavior | Evasion via anti-VM techniques  |

```mermaid
flowchart TD
    A[Malware Sample] --> B{Static Analysis}
    B --> C[Strings, Headers, Imports]
    A --> D{Dynamic Analysis}
    D --> E[Sandbox / VM]
    E --> F[Process Monitor, Wireshark, Regshot]
    C --> G[Indicators of Compromise]
    F --> G
    G --> H[Detection Rules / Report]
```

---

## 7. Detection of DoS / DDoS Attacks

**DoS:** Single source floods target. **DDoS:** Distributed sources (botnet) flood target.

### Detection Indicators

```mermaid
flowchart LR
    A[DDoS Detection] --> B[Volume-based]
    A --> C[Protocol-based]
    A --> D[Application-based]
    B --> B1[Traffic spike > baseline]
    C --> C1[SYN flood, fragmented packets]
    D --> D1[HTTP flood, slowloris]
```

### Detection Techniques

| Technique | Description | Tools |
|-----------|-------------|-------|
| **Threshold-based** | Alert when traffic exceeds baseline | SNMP, NetFlow |
| **Signature-based** | Match known attack patterns | IDS (Snort) |
| **Anomaly-based** | Detect deviation from normal | SDN controllers  |
| **Behavioral** | Analyze connection patterns | Zeek, Argus |

```mermaid
flowchart TD
    A[Traffic Capture] --> B[Baseline Comparison]
    B --> C{Anomaly?}
    C -->|Yes| D[Classify Attack Type]
    C -->|No| E[Continue Monitoring]
    D --> F[DDoS] --> G[Rate-limit / Blackhole / Scrubbing]
    D --> H[Port Scan] --> I[Block Source]
```

---

## 8. Botnets

**Definition:** Network of compromised devices (“bots”) controlled remotely by a **botmaster** via **C&C (Command & Control)** infrastructure.

```mermaid
flowchart TD
    A[Botmaster] --> B[C&C Server]
    B --> C[Bot 1]
    B --> D[Bot 2]
    B --> E[Bot N]
    C --> F[DDoS / Spam / Click Fraud]
    D --> F
    E --> F
```

### Botnet Lifecycle

```mermaid
flowchart LR
    A[Infection] --> B[Registration with C&C]
    B --> C[Command Reception]
    C --> D[Attack Execution]
    D --> E[Propagation to new hosts]
```

### Detection Approaches

| Method | Description |
|--------|-------------|
| **C&C traffic analysis** | Unusual periodic connections, IRC/HTTP patterns |
| **DNS monitoring** | DGA (Domain Generation Algorithm) domains |
| **Behavioral anomaly** | Hosts scanning or sending high volumes |
| **Sinkholing** | Redirect C&C traffic to controlled server |

---

## 9. Identity Theft

**Definition:** Unauthorized use of another person’s personal data (name, ID numbers, credentials) for fraud or gain.

```mermaid
flowchart TD
    A[Identity Theft] --> B[Phishing / Smishing]
    A --> C[Data Breach]
    A --> D[Credential Stuffing]
    A --> E[Social Engineering]
    B --> F[Stolen Credentials]
    C --> F
    D --> F
    E --> F
    F --> G[Financial Fraud / Account Takeover]
```

### Forensic Investigation Focus

- **Credential trace:** Where were stolen credentials used? (IP logs, device fingerprints)
- **Financial trail:** Bank records, crypto transactions
- **Data source:** Identify breach vector (phishing email headers, malware on victim device)

---

## 10. SPAM

**Definition:** Unsolicited bulk email, often used for phishing, malware distribution, or advertising.

### Spam Forensics Workflow

```mermaid
flowchart TD
    A[Spam Email Received] --> B[Header Analysis]
    B --> C[URL / Attachment Extraction]
    C --> D[Reputation Check]
    D --> E[VirusTotal / URLScan]
    E --> F{Malicious?}
    F -->|Yes| G[Block + Report]
    F -->|No| H[Classify as Bulk]
    G --> I[Trace Sender IP]
    H --> I
```

### Detection Methods

| Method | Description |
|--------|-------------|
| **Content filtering** | Keyword, NLP, BERT-based classification (98.3% accuracy reported)  |
| **Header analysis** | SPF/DKIM/DMARC failures  |
| **Blacklists / DNSBL** | Known spam source IPs |
| **Honeypots** | Spam trap addresses |

---

## 11. Master Webchart — All Topics

```mermaid
flowchart LR
    ROOT((Digital & Network Forensics))

    ROOT --> A[Forensics Fundamentals]
    ROOT --> B[Types]
    ROOT --> C[Psychology & Profiling]
    ROOT --> D[Tools]
    ROOT --> E[Network Tracing]
    ROOT --> F[Malware]
    ROOT --> G[DDoS Detection]
    ROOT --> H[Botnets]
    ROOT --> I[Identity Theft]
    ROOT --> J[SPAM]

    A --> A1[History: 1980s→AI era]
    A --> A2[Challenges: Tech/Legal/Cloud]

    B --> B1[Computer]
    B --> B2[Mobile]
    B --> B3[Network]
    B --> B4[Memory]
    B --> B5[Cloud]

    C --> C1[Deductive Profiling]
    C --> C2[Inductive Profiling]
    C --> C3[Hacker Traits]

    D --> D1[EnCase / FTK]
    D --> D2[Autopsy / TSK]
    D --> D3[Data Recovery]

    E --> E1[IP Trace + WHOIS]
    E --> E2[Email Headers]
    E --> E3[SPF/DKIM/DMARC]

    F --> F1[Types: Virus→Ransomware]
    F --> F2[Static vs Dynamic Analysis]

    G --> G1[Volume / Protocol / App]
    G --> G2[Threshold & Anomaly]

    H --> H1[C&C Infrastructure]
    H --> H2[Lifecycle & Detection]

    I --> I1[Phishing / Breach / Stuffing]
    I --> I2[Credential & Financial Trail]

    J --> J1[Header Analysis]
    J --> J2[Content Filtering]

    style ROOT fill:#1f6feb,color:#fff
    style A fill:#dbeafe
    style B fill:#dcfce7
    style C fill:#fef9c3
    style D fill:#fce7f3
    style E fill:#e0e7ff
    style F fill:#ffedd5
    style G fill:#f3e8ff
    style H fill:#d1fae5
    style I fill:#fee2e2
    style J fill:#fef3c7
```

---

## Quick Revision Table

| Topic | One-line Key Takeaway |
|-------|----------------------|
| **Digital Forensics** | Science of preserving & analyzing digital evidence for legal use  |
| **Challenges** | Encryption, cloud jurisdiction, tool validation, chain of custody |
| **Types** | Computer, Mobile, Network, Memory, Cloud  |
| **Profiling** | Deductive (crime-specific) vs Inductive (database-driven)  |
| **Tools** | EnCase/FTK (commercial) vs Autopsy/TSK (open source)  |
| **IP Tracing** | WHOIS → ISP → Subpoena; defeated by VPN/Tor  |
| **Email Headers** | `Received:` chain reveals routing; SPF/DKIM/DMARC verify authenticity |
| **Malware** | Static (code) + Dynamic (sandbox) analysis  |
| **DDoS** | Volume spike > baseline; anomaly detection |
| **Botnets** | C&C architecture; detect via traffic patterns & DNS |
| **Identity Theft** | Credential + financial trail investigation |
| **SPAM** | Header + URL + content analysis; ML improves accuracy  |

> **Exam Tip:** For network forensics questions, always structure answers as: **Artifact → Collection Method → Analysis Technique → Legal Challenge**.