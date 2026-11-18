# Database Security & User Management in SQL

---

## 1. Database Security

### 1.1 What is Database Security?
Protection of the database from **unauthorized access**, **misuse**, **malicious attacks**, and **data breaches** while ensuring **confidentiality, integrity, and availability (CIA)**.

```mermaid
flowchart LR
    A[Database Security] --> B[Confidentiality]
    A --> C[Integrity]
    A --> D[Availability]
    B --> B1[Only authorized users see data]
    C --> C1[Data is accurate & unaltered]
    D --> D1[Data accessible when needed]
```

---

### 1.2 Types of Security

```mermaid
mindmap
  root((Database Security Types))
    Physical Security
      Locked server rooms
      CCTV & biometrics
      Fire/flood protection
    Logical Security
      Authentication
      Authorization
      Encryption
      Auditing
    Network Security
      Firewalls
      VPNs
      TLS/SSL
    Application Security
      Input validation
      Parameterized queries
      Least privilege apps
    Human/Administrative
      Policies
      Training
      Background checks
```

**Quick summary:**
- **Physical** – protect hardware & facilities.
- **Logical** – control who can log in and what they can do.
- **Network** – secure data in transit.
- **Application** – secure the code that talks to the DB.
- **Administrative** – policies, training, audits.

---

### 1.3 Control Measures

```mermaid
flowchart LR
    CM[Security Control Measures] --> P[Preventive]
    CM --> D[Detective]
    CM --> C[Corrective]
    P --> P1[Authentication]
    P --> P2[Authorization / Access Control]
    P --> P3[Encryption]
    P --> P4[Firewalls]
    D --> D1[Audit Logs]
    D --> D2[Intrusion Detection]
    D --> D3[Monitoring]
    C --> C1[Backups & Restore]
    C --> C2[Incident Response]
    C --> C3[Patching]
```

| Category | Purpose | Examples |
|----------|---------|----------|
| Preventive | Stop attacks before they happen | Auth, encryption, firewall |
| Detective | Discover attacks in progress | Audit logs, IDS |
| Corrective | Recover after an attack | Backups, patching |

---

### 1.4 DB Security and the DBA

The **DBA (Database Administrator)** is the primary custodian of database security.

```mermaid
flowchart LR
    DBA[DBA] --> R1[User Management]
    DBA --> R2[Privilege Management]
    DBA --> R3[Backup & Recovery]
    DBA --> R4[Auditing & Monitoring]
    DBA --> R5[Patch & Hardening]
    DBA --> R6[Encryption Policies]
    R1 --> S[Secure Database]
    R2 --> S
    R3 --> S
    R4 --> S
    R5 --> S
    R6 --> S
```

**DBA Responsibilities:**
- Create/modify/delete users & roles.
- Grant/revoke privileges.
- Configure authentication.
- Monitor audit logs.
- Perform backups & disaster recovery.
- Apply security patches & hardening.
- Ensure compliance (GDPR, HIPAA, etc.).

---

### 1.5 Access Protection

Access protection ensures only **legitimate users** reach the database and only the **data they need**.

```mermaid
flowchart TD
    U[User Request] --> A{Authentication}
    A -- Fail --> X[Deny Access]
    A -- Pass --> B{Authorization}
    B -- No Privilege --> X
    B -- Privilege OK --> C[Access Granted]
    C --> D[Audit Log Entry]
```

**Layers of Access Protection:**
- **Authentication** – *Who are you?* (passwords, MFA, Kerberos).
- **Authorization** – *What can you do?* (privileges/roles).
- **Auditing** – *What did you do?* (logs).
- **Encryption** – *Protect data at rest & in transit.*

---

### 1.6 Discretionary Access Control (DAC) — GRANT & REVOKE

**DAC** = the **owner** of an object decides who gets access. Implemented via `GRANT` and `REVOKE`.

```mermaid
flowchart LR
    O[Object Owner] -->|GRANT| U1[User A]
    O -->|GRANT WITH GRANT OPTION| U2[User B]
    U2 -->|Can further GRANT| U3[User C]
    O -->|REVOKE| U1
```

**Key concepts:**
- **Privilege** – right to perform an action (SELECT, INSERT, UPDATE, DELETE, etc.).
- **Grant** – give privilege to a user/role.
- **Revoke** – take privilege away.
- **WITH GRANT OPTION** – allows grantee to pass the privilege on.
- **CASCADE** – revoking cascades to dependent grantees.

```mermaid
sequenceDiagram
    participant Owner
    participant DB
    participant Alice
    participant Bob
    Owner->>DB: GRANT SELECT ON Employees TO Alice
    DB-->>Alice: Can SELECT
    Owner->>DB: GRANT SELECT ON Employees TO Bob WITH GRANT OPTION
    DB-->>Bob: Can SELECT + can grant
    Bob->>DB: GRANT SELECT ON Employees TO Alice
    Owner->>DB: REVOKE SELECT ON Employees FROM Bob CASCADE
    DB-->>Alice: Privilege removed (cascade)
```

---

## 2. User Creation and Management in SQL

### 2.1 Creating a User

```mermaid
flowchart LR
    A[DBA] -->|CREATE USER| B[New User Account]
    B --> C[Set Password]
    C --> D[User can authenticate]
```

```sql
-- Standard SQL / common syntax
CREATE USER alice IDENTIFIED BY 'StrongP@ss123';
```

**Notes:**
- Syntax varies slightly by DBMS (MySQL, PostgreSQL, Oracle, SQL Server).
- Use strong passwords + enforce password policies.
- Prefer least privilege from the start.

---

### 2.2 Assigning & Removing User Privileges

```mermaid
flowchart TD
    U[User] --> G[GRANT Privileges]
    U --> R[REVOKE Privileges]
    G --> G1[Object-level: SELECT, INSERT, UPDATE, DELETE]
    G --> G2[System-level: CREATE TABLE, CREATE USER]
    R --> R1[Remove specific privilege]
    R --> R2[CASCADE removal to dependents]
```

**Grant examples:**
```sql
GRANT SELECT, INSERT ON Employees TO alice;
GRANT ALL PRIVILEGES ON Employees TO alice;
GRANT SELECT ON Employees TO alice WITH GRANT OPTION;
```

**Revoke examples:**
```sql
REVOKE INSERT ON Employees FROM alice;
REVOKE ALL PRIVILEGES ON Employees FROM alice;
REVOKE SELECT ON Employees FROM alice CASCADE;
```

```mermaid
flowchart LR
    P[Privileges] --> O[Object Privileges]
    P --> S[System Privileges]
    O --> O1[SELECT, INSERT]
    O --> O2[UPDATE, DELETE]
    O --> O3[EXECUTE]
    S --> S1[CREATE USER]
    S --> S2[CREATE TABLE]
    S --> S3[BACKUP DATABASE]
```

---

### 2.3 Creating & Assigning Roles

**Role** = a named group of privileges. Assign the role instead of individual privileges.

```mermaid
flowchart TD
    DBA[DBA] --> C[CREATE ROLE]
    C --> G[GRANT privileges TO role]
    G --> U[GRANT role TO user]
    U --> Login[User logs in]
    Login --> Use[User inherits role privileges]
    DBA --> RV[REVOKE role FROM user]
```

**Workflow diagram:**
```mermaid
flowchart LR
    A[CREATE ROLE clerk] --> B[GRANT SELECT ON Orders TO clerk]
    B --> C[GRANT INSERT ON Orders TO clerk]
    C --> D[GRANT clerk TO alice]
    D --> E[alice can SELECT & INSERT on Orders]
```

**SQL Example:**
```sql
-- Create role
CREATE ROLE clerk;

-- Assign privileges to role
GRANT SELECT, INSERT ON Orders TO clerk;

-- Assign role to user
GRANT clerk TO alice;

-- (Optional) Make role default on login
-- ALTER USER alice DEFAULT ROLE clerk;   -- Oracle syntax

-- Remove role from user
REVOKE clerk FROM alice;

-- Drop role
DROP ROLE clerk;
```

**Benefits of roles:**
- Easier administration.
- Consistent privilege sets.
- Scalable (add/remove users without re-granting).
- Supports least privilege.

---

## 3. Master Webchart — All Topics

```mermaid
flowchart LR
    ROOT[Database Security &amp; User Management]

    %% --- Database Security ---
    ROOT --> SEC[Database Security]
    SEC --> TYPES[Types of Security]
    SEC --> CTRL[Control Measures]
    SEC --> DBA[DB Security &amp; DBA]
    SEC --> ACC[Access Protection]
    SEC --> DAC[DAC: GRANT / REVOKE]

    TYPES --> T1[Physical]
    TYPES --> T2[Logical]
    TYPES --> T3[Network]
    TYPES --> T4[Application]
    TYPES --> T5[Administrative]

    CTRL --> C1[Preventive]
    CTRL --> C2[Detective]
    CTRL --> C3[Corrective]

    DBA --> D1[User Mgmt]
    DBA --> D2[Privilege Mgmt]
    DBA --> D3[Backup/Recovery]
    DBA --> D4[Auditing]
    DBA --> D5[Patching]
    DBA --> D6[Encryption]

    ACC --> A1[Authentication]
    ACC --> A2[Authorization]
    ACC --> A3[Auditing]
    ACC --> A4[Encryption]

    DAC --> DAC1[GRANT]
    DAC --> DAC2[REVOKE]
    DAC --> DAC3[WITH GRANT OPTION]
    DAC --> DAC4[CASCADE]

    %% --- User Management ---
    ROOT --> UM[User Creation &amp; Management in SQL]
    UM --> U1[Create User]
    UM --> U2[Assign/Remove Privileges]
    UM --> U3[Create &amp; Assign Roles]

    U1 --> U11[CREATE USER]
    U1 --> U12[Set Password]
    U1 --> U13[Password Policy]

    U2 --> U21[GRANT object privileges]
    U2 --> U22[GRANT system privileges]
    U2 --> U23[REVOKE privileges]
    U2 --> U24[REVOKE CASCADE]

    U3 --> U31[CREATE ROLE]
    U3 --> U32[GRANT privs to role]
    U3 --> U33[GRANT role to user]
    U3 --> U34[REVOKE role]
    U3 --> U35[DROP ROLE]

    %% Cross-links
    DAC1 -.-> U21
    DAC2 -.-> U23
    D2 -.-> U2
    D1 -.-> U1
    D1 -.-> U3
    A1 -.-> U1
    A2 -.-> U2
    A2 -.-> U3
```

---

## 4. Quick Recap

| Topic | Key Idea |
|-------|----------|
| Types of Security | Physical, Logical, Network, Application, Administrative |
| Control Measures | Preventive, Detective, Corrective |
| DBA Role | Custodian of users, privileges, backups, audits |
| Access Protection | Authenticate → Authorize → Audit |
| DAC | Owner grants/revokes via `GRANT` / `REVOKE` |
| Create User | `CREATE USER ... IDENTIFIED BY ...` |
| Privileges | `GRANT` / `REVOKE` at object & system level |
| Roles | Named privilege bundles → easier management |

> **Golden Rule:** *Least Privilege* — grant only what is needed, revoke what is not.