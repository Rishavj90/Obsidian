# SSL, TLS, Certificates & Certificate Authorities

> Notes on how secure communication on the internet works.
[flowcharts](flowcharts.md)

---

## 1. The Problem

When data travels over a network (HTTP, SMTP, etc.), it passes through many
machines (routers, ISPs, Wi-Fi hotspots). Without protection, an attacker can:

| Threat | Meaning | Defense |
|---|---|---|
| **Eavesdropping** | Reading data in transit | **Encryption** (confidentiality) |
| **Tampering** | Modifying data in transit | **Integrity checks** (MAC/AEAD) |
| **Impersonation** | Pretending to be the real server | **Authentication** (certificates) |

TLS solves all three: **confidentiality, integrity, authentication**.

---

## 2. SSL vs TLS

==🟠**SSL (Secure Sockets Layer)**== was created by Netscape in the 1990s.
==🟠**TLS (Transport Layer Security)**== is its standardized successor (IETF).

| Protocol | Year | Status |
|---|---|---|
| SSL 1.0 | 1994 | Never released (flawed) |
| SSL 2.0 | 1995 | **Deprecated** (insecure) |
| SSL 3.0 | 1996 | **Deprecated** (POODLE attack, 2014) |
| TLS 1.0 | 1999 | **Deprecated** (2021) |
| TLS 1.1 | 2006 | **Deprecated** (2021) |
| TLS 1.2 | 2008 | Secure if configured well |
| TLS 1.3 | 2018 | **Current, recommended** |

**Key point:** People still say "SSL certificate" or "SSL/TLS", but
modern systems use **TLS**. SSL itself is obsolete and should be disabled.

### TLS 1.3 improvements over 1.2
- Faster handshake (1 round trip instead of 2; 0-RTT resumption possible)
- Removed weak algorithms (RSA key exchange, CBC, RC4, SHA-1, MD5)
- **Forward secrecy** is mandatory
- More of the handshake is encrypted

### Where TLS sits
TLS runs on top of TCP (and QUIC/HTTP3 embeds TLS 1.3) and below
application protocols:

- HTTP + TLS = **HTTPS** (port 443)
- SMTP + TLS = SMTPS / STARTTLS
- FTP + TLS = FTPS
- IMAP + TLS = IMAPS (port 993)

---

## 3. Cryptography Building Blocks

### 3.1 Symmetric Encryption
Same key encrypts and decrypts.

- **Fast**, used for bulk data.
- Problem: how do two parties share the key safely?
- Examples: **AES-GCM**, **ChaCha20-Poly1305**

### 3.2 Asymmetric (Public-Key) Encryption
Key pair: **public key** (shared openly) and **private key** (kept secret).

- Data encrypted with the public key can only be decrypted by the private key.
- A signature made with the private key can be verified with the public key.
- **Slow**, so used only for key exchange and signatures.
- Examples: **RSA**, **ECDSA**, **Ed25519**

### 3.3 Key Exchange
Lets two parties derive a shared secret over an insecure channel.

- **Diffie-Hellman (DH)** / **ECDHE** (Elliptic Curve Diffie-Hellman Ephemeral)
- "Ephemeral" means new keys per session, which gives **forward secrecy**:
  stealing the server's private key later cannot decrypt past recorded traffic.

### 3.4 Hash Functions
One-way function producing a fixed-size digest.

- Examples: **SHA-256**, **SHA-384**. Avoid MD5 and SHA-1.
- Used in signatures, fingerprints, and integrity checks.

### 3.5 Digital Signatures
1. Hash the data.
2. Encrypt the hash with the **private key**, producing the signature.
3. The verifier decrypts it with the **public key** and compares it to their own hash.

Proves **who** signed it and that it was **not modified**.

### 3.6 MAC / AEAD
**Message Authentication Code** ensures integrity. Modern TLS uses
**AEAD** ciphers (e.g., AES-GCM) which encrypt and authenticate at once.

### How they combine in TLS
| Step | Tool |
|---|---|
| Authenticate server | Certificate + digital signature |
| Agree on a secret | ECDHE key exchange |
| Encrypt the actual traffic | Symmetric cipher (AES-GCM / ChaCha20) |
| Detect tampering | AEAD tag |

---

## 4. The TLS Handshake

The handshake negotiates parameters and establishes shared keys **before**
any application data is sent.

### TLS 1.3 handshake (simplified)

1. **ClientHello** (client → server)
   - Supported TLS versions
   - Supported cipher suites
   - Random number
   - Key share (client's ECDHE public value)
   - **SNI** (Server Name Indication): which hostname it wants
2. **ServerHello** (server → client)
   - Chosen cipher suite
   - Random number
   - Server's key share
   - *(From here on, everything is encrypted)*
3. **Server sends**: its **Certificate** (and chain), a **CertificateVerify**
   (signature proving it owns the private key), and **Finished**.
4. **Client verifies** the certificate,
   checks the signature, and sends **Finished**.
5. Both sides derive the same **session keys** from the ECDHE exchange.
6. **Application data** flows, encrypted with symmetric keys.

### TLS 1.2 differences
- Takes 2 round trips.
- Key exchange could be RSA (no forward secrecy) or ECDHE.
- Certificate sent in plaintext.

### What is a cipher suite?
A named combination of algorithms. In TLS 1.3:

```text
TLS_AES_256_GCM_SHA384
 │    │    │   │
 │    │    │   └── Hash used for key derivation (HKDF)
 │    │    └────── Mode (GCM = authenticated encryption)
 │    └─────────── Bulk cipher (AES, 256-bit key)
 └──────────────── Protocol
```

In TLS 1.2, suites also name key exchange and signature algorithms:

```text
TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
     │     │          │       │
     │     │          │       └── Hash
     │     │          └────────── Bulk cipher
     │     └───────────────────── Server signature algorithm
     └─────────────────────────── Key exchange
```

### Session resumption
Avoids a full handshake on reconnect using **session tickets** / **PSK**.
TLS 1.3 supports **0-RTT** early data, which is faster but replayable, so use it
only for idempotent requests.

### Mutual TLS (mTLS)
The **client also presents a certificate**. Used for service-to-service
authentication (microservices, zero-trust, APIs).

---

## 5. Digital Certificates

A **certificate** binds a **public key** to an **identity** (domain, organization),
signed by a trusted party. It answers: *"Is this public key really google.com's?"*

The standard format is ==🟢**X.509**== (version 3).

### Important fields

| Field | Description |
|---|---|
| **Version** | Usually v3 |
| **Serial Number** | Unique per CA; used for revocation |
| **Signature Algorithm** | e.g., `sha256WithRSAEncryption`, `ecdsa-with-SHA256` |
| **Issuer** | The CA that signed it |
| **Validity** | `Not Before` and `Not After` dates |
| **Subject** | Who the cert belongs to (CN, O, C ...) |
| **Subject Public Key Info** | The public key and its algorithm |
| **Extensions (v3)** | Additional constraints, listed below |
| **Signature** | The CA's signature over all the above |

### Key extensions

| Extension | Purpose |
|---|---|
| **Subject Alternative Name (SAN)** | List of valid hostnames/IPs. **This is what browsers actually check**; CN is ignored. |
| **Basic Constraints** | `CA:TRUE/FALSE`, whether it can sign other certs; `pathlen` limits chain depth |
| **Key Usage** | Allowed operations: `digitalSignature`, `keyEncipherment`, `keyCertSign` ... |
| **Extended Key Usage** | `serverAuth`, `clientAuth`, `codeSigning` ... |
| **Authority Key Identifier** | Identifies the issuer's key |
| **Subject Key Identifier** | Identifies this cert's key |
| **CRL Distribution Points** | Where to fetch revocation lists |
| **Authority Information Access (AIA)** | OCSP responder URL and issuer cert URL |
| **SCT (Certificate Transparency)** | Proof the cert was logged publicly |

### Example: decoded certificate (abridged)

```text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 04:f3:...:9a
        Signature Algorithm: ecdsa-with-SHA256
        Issuer: C=US, O=Let's Encrypt, CN=E5
        Validity
            Not Before: Oct  1 08:00:00 2026 GMT
            Not After : Dec 30 08:00:00 2026 GMT
        Subject: CN=example.com
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
        X509v3 extensions:
            X509v3 Subject Alternative Name:
                DNS:example.com, DNS:www.example.com
            X509v3 Basic Constraints: critical
                CA:FALSE
            X509v3 Key Usage: critical
                Digital Signature
            X509v3 Extended Key Usage:
                TLS Web Server Authentication, TLS Web Client Authentication
    Signature Algorithm: ecdsa-with-SHA256
```

### File formats and extensions

| Format            | Description                                              | Common extensions              |
| ----------------- | -------------------------------------------------------- | ------------------------------ |
| **PEM**           | Base64 text between `-----BEGIN ...-----` markers        | `.pem`, `.crt`, `.cer`, `.key` |
| **DER**           | Binary encoding                                          | `.der`, `.cer`                 |
| **PKCS#12 / PFX** | Binary bundle of cert + private key (password protected) | `.p12`, `.pfx`                 |
| **JKS / PKCS12**  | Java keystores                                           | `.jks`, `.p12`                 |
| **CSR**           | Certificate Signing Request                              | `.csr`                         |

PEM example:

```text
-----BEGIN CERTIFICATE-----
MIIFazCCA1OgAwIBAgIRAIIQz7DSQONZRGPgu2OCiwAwDQYJKoZIhvcNAQELBQAw
...
-----END CERTIFICATE-----
```

---

## 6. Certificate Authorities

A **Certificate Authority (CA)** is a trusted organization that **verifies identity**
and **signs certificates**, vouching that the public key belongs to the named subject.

### Why they exist
The trust problem: anyone can generate a key pair and claim to be `bank.com`.
Clients need a third party they already trust to vouch for identities.

### How trust is bootstrapped: Root Stores
Operating systems and browsers ship with a **trust store**, a list of **root CA
certificates** that are trusted by default.

- Windows, macOS, Android, iOS have their own stores.
- Firefox has its own (Mozilla Root Store); Chrome has its own Chrome Root Store.
- Linux: `/etc/ssl/certs`, `/etc/pki/tls/certs`, `ca-certificates` package.

If a cert chains up to a root in the store, the client trusts it.

### Types of CAs

| Type | Role |
|---|---|
| **Root CA** | Top of the hierarchy, self-signed, kept **offline** in secure facilities (HSMs) |
| **Intermediate CA** | Signed by the root; issues end-entity certs day-to-day. Limits risk to the root. |
| **Issuing CA** | An intermediate that directly signs leaf certificates |
| **Private/Internal CA** | Run by a company for internal systems; trust is manual (install its root on devices) |

### Well-known public CAs
Let's Encrypt (free, automated), DigiCert, Sectigo, GlobalSign, GoDaddy,
Google Trust Services, Amazon Trust Services, Entrust.

### What a CA does
1. **Validates** the applicant (see validation levels below).
2. **Issues** the certificate, signed with the CA's private key.
3. **Publishes** revocation status (CRL/OCSP).
4. **Logs** the certificate to Certificate Transparency logs.
5. Follows rules from the **CA/Browser Forum** (Baseline Requirements) and is audited.

### How a certificate is obtained

1. **Generate key pair** on your server (private key never leaves).
2. **Create a CSR** (Certificate Signing Request) containing your public key and
   requested names. The CSR is signed with your private key.
3. **Submit CSR** to the CA.
4. **Prove control** of the domain (challenge).
5. **CA signs** and returns the certificate (plus intermediates).
6. **Install** the cert + chain + private key on the server.

### Domain validation challenges (ACME / Let's Encrypt)

| Challenge | How |
|---|---|
| **HTTP-01** | Place a token at `http://domain/.well-known/acme-challenge/<token>` |
| **DNS-01** | Add a TXT record `_acme-challenge.domain`. Required for **wildcards**. |
| **TLS-ALPN-01** | Respond via a special TLS handshake on port 443 |

### What if a CA is compromised?
This is a real risk. Incidents such as **DigiNotar (2011)** led to the CA being
distrusted and removed from browsers entirely. Mitigations: Certificate
Transparency, CAA records, short lifetimes, and root store policy enforcement.

---

## 7. Chain of Trust

Servers don't present just one certificate; they present a **chain**:

1. **Leaf / End-entity certificate**: for `example.com`
2. **Intermediate certificate(s)**: signed by the root
3. **Root certificate**: self-signed, **already in the client's trust store**
   (the server normally does *not* need to send it)

### Verification algorithm (client side)

1. Take the leaf certificate from the server.
2. Find its **Issuer**, then locate the matching intermediate (via Authority Key
   Identifier / AIA).
3. **Verify the leaf's signature** using the intermediate's public key.
4. Repeat upward until reaching a **root in the local trust store**.
5. For every cert in the chain, check:
   - Current time is within **Validity** dates
   - **Not revoked** (CRL / OCSP / OCSP stapling)
   - **Basic Constraints** allow CA signing for issuers
   - **Key Usage / EKU** are appropriate (`serverAuth`)
6. Check the **hostname** matches a **SAN** entry in the leaf.
7. Optionally verify **SCTs** (Certificate Transparency).

If any step fails, the browser shows a warning.

### Cross-signing
An intermediate can be signed by *two* roots so it works on both old and new
devices. (Let's Encrypt did this with IdenTrust's root for compatibility.)

### Self-signed certificates
A cert signed by its own private key (Issuer == Subject). Encryption works,
but **no third party vouches for identity**, so clients warn unless the cert is
manually trusted. Fine for local dev/testing, not production public sites.

---

## 8. Certificate Types

### By validation level

| Type | What the CA verifies | Use case |
|---|---|---|
| **DV** (Domain Validated) | Only control of the domain | Most sites, blogs, APIs; issued in seconds |
| **OV** (Organization Validated) | Domain + legal organization existence | Business sites |
| **EV** (Extended Validation) | Rigorous legal/physical vetting | Banks; browsers no longer show special UI, so it's of declining value |

### By coverage

| Type | Covers | Example |
|---|---|---|
| **Single-domain** | One hostname | `www.example.com` |
| **Wildcard** | One level of subdomains | `*.example.com` (not `a.b.example.com`) |
| **Multi-domain (SAN/UCC)** | Multiple listed names | `example.com`, `example.org`, `api.foo.net` |

### By purpose
- **Server certificates**: HTTPS sites
- **Client certificates**: authenticating users/devices (mTLS)
- **Code signing certificates**: signing software
- **Email (S/MIME) certificates**: signing/encrypting email
- **Document signing**: PDFs etc.

---

## 9. Certificate Lifecycle

### Validity periods
Lifetimes have been shrinking to reduce risk from stale/compromised keys:

- Historically: 5+ years, then 2 years, then **398 days** (since 2020)
- Let's Encrypt: **90 days**
- Industry trend (CA/B Forum): moving toward even shorter lifetimes, with
  automation becoming essential

**Always automate renewal** (ACME clients like `certbot`, `acme.sh`, Caddy,
cert-manager on Kubernetes).

### Revocation
When a private key is compromised or a cert was mis-issued, it must be revoked.

| Method | Description | Drawbacks |
|---|---|---|
| **CRL** (Certificate Revocation List) | Signed list of revoked serial numbers, downloaded periodically | Can be large and stale |
| **OCSP** | Client asks the CA responder "is serial X still valid?" | Privacy leak, latency, soft-fail |
| **OCSP Stapling** | Server fetches a signed OCSP response and **staples** it to the handshake | Best option; needs server config |
| **OCSP Must-Staple** | Cert extension forcing stapling | Misconfig can cause outages |
| **Short-lived certs** | Expire so quickly that revocation is unnecessary | Requires full automation |

### Certificate Transparency (CT)
Public, append-only logs of all issued certificates. Browsers require certs to
include **SCTs** (Signed Certificate Timestamps). Domain owners can monitor logs
(e.g., crt.sh) to detect unauthorized issuance.

### CAA DNS records
Tell CAs which of them are permitted to issue for your domain:

```dns
example.com.  IN  CAA  0 issue "letsencrypt.org"
example.com.  IN  CAA  0 issuewild ";"
example.com.  IN  CAA  0 iodef "mailto:security@example.com"
```

### HSTS
`Strict-Transport-Security` header forces browsers to use HTTPS only:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

---

## 10. Hands-On with OpenSSL

### 10.1 Generate a private key

```bash
# RSA 2048-bit
openssl genrsa -out server.key 2048

# ECDSA P-256 (smaller, faster, recommended)
openssl ecparam -genkey -name prime256v1 -noout -out server.key

# Ed25519
openssl genpkey -algorithm ed25519 -out server.key
```

### 10.2 Create a CSR

```bash
openssl req -new -key server.key -out server.csr \
  -subj "/C=IN/ST=Punjab/L=Ludhiana/O=Example Ltd/CN=example.com" \
  -addext "subjectAltName=DNS:example.com,DNS:www.example.com"
```

### 10.3 Inspect a CSR

```bash
openssl req -in server.csr -noout -text
```

### 10.4 Generate a self-signed certificate (dev/testing)

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout dev.key -out dev.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

### 10.5 Build your own tiny CA

```bash
# 1. Create the CA key and root certificate
openssl genrsa -out myCA.key 4096
openssl req -x509 -new -nodes -key myCA.key -sha256 -days 3650 \
  -out myCA.pem -subj "/C=IN/O=My Lab/CN=My Lab Root CA"

# 2. Create a server key and CSR
openssl genrsa -out app.key 2048
openssl req -new -key app.key -out app.csr -subj "/CN=app.internal"

# 3. Extension file
cat > app.ext <<'EOF'
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage=digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:app.internal,DNS:*.app.internal
EOF

# 4. Sign the CSR with the CA
openssl x509 -req -in app.csr -CA myCA.pem -CAkey myCA.key \
  -CAcreateserial -out app.crt -days 825 -sha256 -extfile app.ext
```

Then install `myCA.pem` into the trust store of clients that should trust it.

### 10.6 Inspect certificates

```bash
# Human-readable details
openssl x509 -in server.crt -noout -text

# Just key facts
openssl x509 -in server.crt -noout -subject -issuer -dates -fingerprint -sha256

# Show SANs only
openssl x509 -in server.crt -noout -ext subjectAltName
```

### 10.7 Inspect a live server

```bash
# Show the cert chain and negotiated TLS details
openssl s_client -connect example.com:443 -servername example.com -showcerts

# Only the leaf cert's validity dates
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates

# Force a specific TLS version
openssl s_client -connect example.com:443 -tls1_3
openssl s_client -connect example.com:443 -tls1_2
```

Useful `curl` equivalent:

```bash
curl -vI https://example.com
```

### 10.8 Verify a chain

```bash
openssl verify -CAfile ca-bundle.crt -untrusted intermediate.crt server.crt
```

### 10.9 Check that a key matches a certificate

The hashes must be identical:

```bash
openssl x509 -in server.crt -noout -pubkey | openssl sha256
openssl pkey -in server.key -pubout        | openssl sha256
```

### 10.10 Convert formats

```bash
# PEM -> DER
openssl x509 -in cert.pem -outform DER -out cert.der

# DER -> PEM
openssl x509 -in cert.der -inform DER -out cert.pem

# PEM cert+key -> PKCS#12
openssl pkcs12 -export -inkey server.key -in server.crt \
  -certfile chain.pem -out bundle.p12

# PKCS#12 -> PEM
openssl pkcs12 -in bundle.p12 -nodes -out all.pem
```

### 10.11 Get a free cert with Let's Encrypt (certbot)

```bash
# Standalone HTTP-01
sudo certbot certonly --standalone -d example.com -d www.example.com

# Nginx plugin (also edits config)
sudo certbot --nginx -d example.com

# Wildcard via DNS-01 (manual)
sudo certbot certonly --manual --preferred-challenges dns -d "*.example.com"

# Test renewal
sudo certbot renew --dry-run
```

Output files in `/etc/letsencrypt/live/example.com/`:

| File | Content |
|---|---|
| `privkey.pem` | Private key (**keep secret**) |
| `cert.pem` | Leaf certificate |
| `chain.pem` | Intermediate(s) |
| `fullchain.pem` | `cert.pem` + `chain.pem` (use this in servers) |

### 10.12 Nginx TLS configuration example

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    # OCSP stapling
    ssl_stapling on;
    ssl_stapling_verify on;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name example.com;
    return 301 https://$host$request_uri;
}
```

### 10.13 Python: connect with TLS verification

```python
import socket
import ssl

hostname = "example.com"
context = ssl.create_default_context()  # uses system trust store, verifies hostname

with socket.create_connection((hostname, 443)) as sock:
    with context.wrap_socket(sock, server_hostname=hostname) as tls:
        print("TLS version:", tls.version())
        print("Cipher:", tls.cipher())
        cert = tls.getpeercert()
        print("Subject:", cert["subject"])
        print("Issuer:", cert["issuer"])
        print("Expires:", cert["notAfter"])
```

**Never** do this in production:

```python
# BAD: disables verification and allows MITM attacks
requests.get(url, verify=False)
```

---

## 11. Common Errors

| Browser/Client Error | Likely cause | Fix |
|---|---|---|
| `NET::ERR_CERT_DATE_INVALID` | Cert expired (or system clock is wrong) | Renew cert; check client time |
| `NET::ERR_CERT_AUTHORITY_INVALID` | Self-signed or unknown CA | Use a public CA or install the CA root |
| `ERR_CERT_COMMON_NAME_INVALID` / hostname mismatch | Name not in SAN | Reissue with correct SANs |
| `unable to get local issuer certificate` | **Missing intermediate** in server chain | Serve `fullchain.pem`, not just the leaf |
| `certificate has expired` | Renewal automation failed | Fix cron/ACME client |
| `certificate revoked` | CA revoked it | Reissue with a new key |
| `handshake failure` / `no shared cipher` | Protocol/cipher mismatch | Enable TLS 1.2/1.3 and modern ciphers |
| `Mixed content` | HTTPS page loading HTTP resources | Switch all resources to HTTPS |
| `key values mismatch` | Cert and private key don't pair | Use the matching key (see 10.9) |

---

## 12. Best Practices

- Use **TLS 1.3** (allow **1.2** as a fallback); disable SSLv3, TLS 1.0, TLS 1.1.
- Prefer **ECDSA** or **RSA ≥ 2048** keys; use **ECDHE** for forward secrecy.
- **Protect private keys**: restrictive permissions (`chmod 600`), never commit to
  Git, consider HSM/KMS, rotate if exposed.
- **Automate renewal** and **monitor expiry**.
- Always serve the **complete chain** (leaf + intermediates).
- Enable **HSTS** and **OCSP stapling**.
- Add **CAA records** and watch **Certificate Transparency** logs for your domains.
- Use **SANs**; don't rely on CN.
- Use **mTLS** for internal service-to-service traffic.
- Never disable certificate verification in code.
- Test your config with SSL Labs (`ssllabs.com/ssltest`) or `testssl.sh`.

---

## 13. Quick Reference

### One-paragraph summary
**TLS** (successor of the obsolete **SSL**) secures network connections. During
the handshake, the server proves its identity with an **X.509 certificate**,
which binds its **public key** to its domain name. The certificate is
**signed by a Certificate Authority** that the client already trusts through its
**root store**. The client validates the **chain of trust**, then both sides
use **ECDHE** to derive shared keys and switch to fast **symmetric
encryption** for the data.

### Glossary

| Term | Definition |
|---|---|
| **TLS/SSL** | Protocols for encrypted, authenticated communication |
| **HTTPS** | HTTP over TLS |
| **Certificate (X.509)** | Signed document binding a public key to an identity |
| **CA** | Trusted entity that issues/signs certificates |
| **Root CA** | Self-signed top-level CA, present in trust stores |
| **Intermediate CA** | CA signed by a root, issuing leaf certs |
| **Leaf cert** | The end-entity (server) certificate |
| **CSR** | Request containing public key + identity for a CA to sign |
| **SAN** | Certificate extension listing valid hostnames |
| **Trust store** | Collection of trusted root certs on a device |
| **Chain of trust** | Linked signatures from leaf to a trusted root |
| **SNI** | Client indicates the hostname during handshake |
| **ECDHE** | Ephemeral elliptic-curve key exchange (forward secrecy) |
| **AEAD** | Authenticated encryption (e.g., AES-GCM) |
| **Forward secrecy** | Past sessions stay safe even if long-term keys leak |
| **CRL / OCSP** | Methods for checking certificate revocation |
| **OCSP stapling** | Server attaches fresh revocation proof to the handshake |
| **CT** | Public logs of all issued certificates |
| **HSTS** | Header forcing HTTPS-only access |
| **mTLS** | Both client and server authenticate with certificates |
| **ACME** | Protocol for automated certificate issuance (Let's Encrypt) |
| **CAA** | DNS record restricting which CAs may issue for a domain |

### Cheat sheet commands

```bash
openssl x509 -in cert.pem -noout -text                      # view cert
openssl req -in csr.pem -noout -text                        # view CSR
openssl s_client -connect host:443 -servername host         # test server
openssl verify -CAfile ca.pem cert.pem                      # verify chain
openssl x509 -in cert.pem -noout -enddate                   # expiry date
openssl x509 -in cert.pem -noout -fingerprint -sha256       # fingerprint
```

### Further reading
- RFC 8446: TLS 1.3
- RFC 5280: X.509 certificate profile
- RFC 8555: ACME
- RFC 6962 / 9162: Certificate Transparency
- CA/Browser Forum Baseline Requirements
- Mozilla SSL Configuration Generator