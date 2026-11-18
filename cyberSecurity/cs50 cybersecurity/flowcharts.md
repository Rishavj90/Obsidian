# SSL/TLS Flowcharts

## 1. Big Picture: What Happens When You Open an HTTPS Site

```mermaid
flowchart TD
    A["You type https://example.com"] --> B["Browser connects to server on port 443"]
    B --> C["TLS handshake begins"]
    C --> D["Server sends its certificate"]
    D --> E{"Is the certificate trusted?"}
    E -- Yes --> F["Browser and server agree on a secret key"]
    F --> G["All data is encrypted with that key"]
    G --> H["Padlock shown, page loads"]
    E -- No --> I["Browser shows a security warning"]
```

---

## 2. TLS 1.3 Handshake (Who Says What)

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Server

    C->>S: ClientHello (TLS versions, ciphers, key share, SNI)
    S->>C: ServerHello (chosen cipher, key share)
    Note over C,S: Both sides now derive the same session keys (ECDHE)
    S->>C: Certificate + CertificateVerify + Finished (encrypted)
    Note over C: Verify certificate chain, hostname, signature
    C->>S: Finished
    Note over C,S: Handshake complete
    C->>S: Encrypted application data
    S->>C: Encrypted application data
```

---

## 3. Why Both Symmetric and Asymmetric Crypto?

```mermaid
flowchart LR
    subgraph Asym["Asymmetric (slow, but solves key sharing)"]
        A1["Certificate proves server identity"]
        A2["ECDHE creates a shared secret"]
    end

    subgraph Sym["Symmetric (fast, used for real data)"]
        S1["AES-GCM or ChaCha20"]
        S2["Encrypts every request and response"]
    end

    Asym -- "produces session key" --> Sym
```

---

## 4. Chain of Trust

```mermaid
flowchart TD
    R["Root CA certificate<br/>Self-signed, stored in your OS/browser trust store"]
    I["Intermediate CA certificate<br/>Signed by the Root CA"]
    L["Leaf certificate for example.com<br/>Signed by the Intermediate CA"]

    R -- "signs" --> I
    I -- "signs" --> L

    T[("Trust Store<br/>on your device")]
    T -. "already trusts" .-> R
    L -. "server sends this plus the intermediate" .-> Client["Your browser"]
```

---

## 5. How a Browser Verifies a Certificate

```mermaid
flowchart TD
    Start(["Server sends certificate chain"]) --> Q1{"Does the chain end at a root<br/>in my trust store?"}
    Q1 -- No --> Fail
    Q1 -- Yes --> Q2{"Is every signature valid?"}
    Q2 -- No --> Fail
    Q2 -- Yes --> Q3{"Is today within the<br/>validity dates?"}
    Q3 -- No --> Fail
    Q3 -- Yes --> Q4{"Does the hostname match<br/>a SAN entry?"}
    Q4 -- No --> Fail
    Q4 -- Yes --> Q5{"Is any cert in the chain revoked?<br/>CRL, OCSP or stapling"}
    Q5 -- Yes --> Fail
    Q5 -- No --> Ok(["Certificate accepted"])
    Fail(["Reject connection and show a warning"])
```

---

## 6. How You Get a Certificate from a CA

```mermaid
flowchart TD
    A["1. Generate private key<br/>(stays on your server)"] --> B["2. Create CSR<br/>(public key + domain names)"]
    B --> C["3. Send CSR to the CA"]
    C --> D{"4. CA validates you<br/>control the domain"}
    D -- "Failed" --> X["Request rejected"]
    D -- "Passed" --> E["5. CA signs and issues certificate"]
    E --> F["6. Install certificate + chain + private key on server"]
    F --> G["HTTPS is live"]
```

### Domain validation methods (ACME / Let's Encrypt)

```mermaid
flowchart LR
    V{"Prove domain control"} --> H["HTTP-01<br/>Serve a token file over HTTP"]
    V --> D["DNS-01<br/>Add a TXT record<br/>(needed for wildcards)"]
    V --> T["TLS-ALPN-01<br/>Answer a special TLS handshake"]
```

---

## 7. Certificate Authority Hierarchy

```mermaid
flowchart TD
    Root["Root CA<br/>Kept offline in an HSM"]
    Root --> Int1["Intermediate CA 1"]
    Root --> Int2["Intermediate CA 2"]
    Int1 --> Leaf1["example.com"]
    Int1 --> Leaf2["shop.example.org"]
    Int2 --> Leaf3["api.mysite.net"]
    Int2 --> Leaf4["blog.another.io"]
```

Why intermediates? If one is compromised, only it needs to be revoked. The root stays safe and offline.

---

## 8. Certificate Lifecycle

```mermaid
flowchart TD
    A["Generate key + CSR"] --> B["CA validates and issues"]
    B --> C["Install on server"]
    C --> D["In use<br/>(for example 90 days)"]
    D --> E{"Near expiry?"}
    E -- Yes --> F["Auto-renew<br/>(certbot, ACME)"]
    F --> C
    D --> G{"Private key leaked?"}
    G -- Yes --> H["Revoke certificate"]
    H --> A
```

---

## 9. Revocation: How Clients Find Out a Cert Is Bad

```mermaid
flowchart TD
    Start["Client receives certificate"] --> Q{"Which revocation method?"}
    Q --> CRL["CRL<br/>Download a big list of revoked serials"]
    Q --> OCSP["OCSP<br/>Ask the CA: is this serial still valid?"]
    Q --> Staple["OCSP Stapling<br/>Server attaches a fresh signed answer"]

    CRL --> N1["Con: list can be large or stale"]
    OCSP --> N2["Con: slower, leaks which sites you visit"]
    Staple --> N3["Best: fast and private"]
```

---

## 10. Self-Signed vs CA-Signed

```mermaid
flowchart TD
    subgraph Self["Self-signed certificate"]
        S1["You sign your own cert"] --> S2["Encryption works"]
        S2 --> S3["No one vouches for your identity"]
        S3 --> S4["Browser warning unless manually trusted"]
    end

    subgraph CA["CA-signed certificate"]
        C1["Trusted CA signs your cert"] --> C2["Encryption works"]
        C2 --> C3["CA vouches for your identity"]
        C3 --> C4["Browser trusts it automatically"]
    end
```

---

## 11. Man-in-the-Middle Attack and How Certificates Stop It

```mermaid
sequenceDiagram
    participant U as You
    participant A as Attacker
    participant S as Real Server

    U->>A: Connect to bank.com (attacker intercepts)
    A->>U: Presents a fake certificate for bank.com
    Note over U: Fake cert is not signed by a trusted CA
    U--xA: Browser rejects it and shows a warning

    Note over U,S: Without the attack, the real server presents a CA-signed cert and the connection succeeds
```

---

## 12. Troubleshooting Certificate Errors

```mermaid
flowchart TD
    Start(["Certificate error"]) --> Q1{"Message mentions expiry<br/>or date invalid?"}
    Q1 -- Yes --> A1["Renew the cert, or fix the client clock"]
    Q1 -- No --> Q2{"Message mentions hostname<br/>or name mismatch?"}
    Q2 -- Yes --> A2["Reissue with the correct SAN entries"]
    Q2 -- No --> Q3{"Message says unable to get<br/>local issuer certificate?"}
    Q3 -- Yes --> A3["Serve fullchain.pem<br/>(leaf + intermediates)"]
    Q3 -- No --> Q4{"Message says unknown authority<br/>or self-signed?"}
    Q4 -- Yes --> A4["Use a public CA, or install your private CA root"]
    Q4 -- No --> Q5{"Handshake failure or<br/>no shared cipher?"}
    Q5 -- Yes --> A5["Enable TLS 1.2 and 1.3 with modern ciphers"]
    Q5 -- No --> A6["Run: openssl s_client -connect host:443"]
```

---

## 13. SSL to TLS Evolution

```mermaid
flowchart TD
    A["SSL 2.0<br/>1995<br/>Broken"] --> B["SSL 3.0<br/>1996<br/>Broken (POODLE)"]
    B --> C["TLS 1.0<br/>1999<br/>Deprecated"]
    C --> D["TLS 1.1<br/>2006<br/>Deprecated"]
    D --> E["TLS 1.2<br/>2008<br/>OK"]
    E --> F["TLS 1.3<br/>2018<br/>Recommended"]
```

