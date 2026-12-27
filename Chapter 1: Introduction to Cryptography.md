ok please go ahead, but i am not trying open ssl commands as i am hoping they will be agian covered in the subsequent chapters
Absolutely. We'll proceed with that approach.

You don't need to execute OpenSSL commands during Chapter 1. We'll focus on understanding the concepts. We'll revisit the commands properly in Chapter 3 – Certificate Management with OpenSSL, where you'll practise them step by step.

Let's continue.

# Chapter 1 – Introduction to Practical Cryptography
## Lesson 1.10 – Public Key Infrastructure (PKI) Fundamentals
### 1. What is PKI?
Imagine you are accessing your company's internal application:

<https://payroll.company.com>

Your browser needs to establish two things:

Is it really communicating with payroll.company.com?

Can it establish a secure, encrypted connection with that server?

Encryption alone cannot answer the first question. A malicious server could also use encryption.

This is where Public Key Infrastructure (PKI) comes in.

PKI is a system of technologies, rules, processes, and trusted entities that allows organisations and systems to establish and verify digital identities using digital certificates and public-key cryptography.

In simpler terms:

PKI provides a framework for issuing, managing, and trusting digital certificates.

### 2. What are the main components of PKI?
There are several components, but let's focus on the ones relevant to building a CA in Vault.

Main PKI components

Certificate Authority (CA)

Issues and digitally signs certificates

Digital Certificates

Bind an identity to a public key

Trusting Systems

Browsers, servers, applications and devices verify certificates

Other important components include:

Registration Authority (RA): Performs or coordinates identity checks before a certificate is issued. Sometimes this responsibility is handled directly by the CA.

Certificate Repository: Stores and distributes certificates and related information.

Revocation Mechanisms: Allow systems to determine whether a certificate has been revoked before its expiry.

We'll explore certificates and revocation in more detail later.

### 3. What is a Certificate Authority (CA)?
A Certificate Authority is a trusted entity responsible for issuing and digitally signing certificates.

Think of a CA as an organisation's digital identity issuer.

For example, suppose your organisation has 500 servers:

web01.company.com

web02.company.com

database01.company.com

api01.company.com

Each server needs a certificate to establish its identity during TLS communication.

Instead of manually creating and distributing certificates without a common trust mechanism, your organisation establishes a CA.

The CA can issue certificates to all these servers.

Important distinction:

A CA is the trusted issuing authority or service. Its cryptographic identity is represented by its CA certificate and corresponding private key.

The private key is used to sign certificates. The CA certificate contains its public key and identity information, allowing other systems to verify those signatures.

This distinction will become particularly important when we configure Vault.

### 4. Root CA vs Intermediate CA
This is one of the most important concepts in PKI.

A typical organisation does not use its most trusted CA directly for everyday certificate issuance.

Instead, it creates a hierarchy.

Root CA
Company Root CA

The trust anchor – highest level of the hierarchy

Signs the Intermediate CA certificate
Intermediate CA
Company Issuing CA

Issues certificates to servers and applications

Issues and signs certificates
Web Server

web01.company.com

API Server

api01.company.com

Root CA

Sits at the top of the certificate hierarchy.

Its certificate is typically self-signed.

Its public certificate is distributed to systems that should trust it.

Its private key is extremely sensitive.

It is commonly kept offline or under highly restricted access.

Intermediate CA

Its certificate is signed by the Root CA (or another CA above it).

It is used for everyday certificate issuance.

It can issue certificates to servers, applications, and other systems.

It protects the Root CA from frequent exposure.

Why keep the Root CA offline?

Imagine that your Root CA private key is compromised.

An attacker could potentially create fraudulent certificates that chain back to your Root CA. This could undermine the trust of your entire PKI hierarchy.

By keeping the Root CA offline and using an Intermediate CA for routine operations, you reduce the exposure of your most important private key.

### 5. What is a Chain of Trust?
Let's say your browser connects to:

<https://web01.company.com>

The server presents its digital certificate.

That certificate was issued by your Intermediate CA.

Your Intermediate CA certificate was signed by your Root CA.

Your browser or operating system already trusts the Root CA certificate.

The browser can therefore verify the chain:

Server certificate

web01.company.com

Signature verified using Intermediate CA public key
Intermediate CA certificate

Company Issuing CA

Signature verified using Root CA public key
Root CA certificate

Company Root CA

Trusted
This is called the Chain of Trust.

The browser doesn't need to independently know or trust every server certificate. It needs to trust the root certificate and successfully validate the chain leading back to it.

Certificate validation also checks other things, such as:

Is the certificate within its validity period?

Does the certificate match the hostname?

Is it permitted for the intended use?

Is it revoked, according to the applicable revocation checking process?

A valid chain alone does not guarantee that every certificate check has passed.

### 6. How does this relate to HashiCorp Vault?
Now let's connect this to your end goal.

Suppose you want to build an internal CA for your organisation using HashiCorp Vault.

A possible architecture would be:

Offline Root CA

Trusted root certificate and protected private key

HashiCorp Vault – PKI Secrets Engine

Intermediate CA and certificate issuance

Kubernetes

TLS certificates

Applications

TLS certificates

This is a common design pattern, not a mandatory architecture. Vault can also operate a Root CA, depending on your security and operational requirements.

In our later chapters, we'll learn how to:

Enable the PKI secrets engine in Vault.

Generate a Root CA or configure an existing one.

Generate an Intermediate CA.

Sign the Intermediate CA certificate.

Configure certificate roles.

Issue certificates to servers and applications.

Renew and revoke certificates.

For now, remember the hierarchy and trust relationship. We will implement it practically later.

## Lesson 1.10 – Knowledge Check
Please answer these questions. I'll evaluate your answers before we move to Lesson 1.11.

#### Q1. What is the primary purpose of PKI?

- **A.** To encrypt all network traffic directly.

- **B.** To issue, manage, and establish trust in digital certificates.

- **C.** To store passwords.

- **D.** To replace TLS.

#### Q2. What is the primary responsibility of a Certificate Authority?

- **A.** Encrypting application data.

- **B.** Issuing and digitally signing certificates.

- **C.** Managing DNS records.

- **D.** Generating IP addresses.

#### Q3. Why do organisations commonly keep their Root CA private key offline?

- **A.** To make certificate issuance faster.

- **B.** To reduce the risk of compromising the highest level of trust.

- **C.** Because Root CAs cannot sign certificates.

- **D.** Because browsers cannot communicate with Root CAs.

#### Q4. Your server certificate is signed by an Intermediate CA, which is signed by a trusted Root CA. What is this relationship called?

- **A.** Certificate Encoding.

- **B.** Certificate Revocation.

- **C.** Chain of Trust.

- **D.** Symmetric Encryption.

#### Q5. In our proposed Vault architecture, what would Vault's Intermediate CA primarily do?

- **A.** Issue certificates to servers and applications.

- **B.** Replace all server private keys.

- **C.** Encrypt all network traffic.

- **D.** Act as a DNS server.

Take your time. We won't move to Lesson 1.11 until you've answered and understood these five questions.

1-B, 2-B, 3-B, 4-C, 5-A
5/5 – All correct!
Excellent! All five answers are correct.

Question

Your answer

Result

Q1 – Purpose of PKI

B

Q2 – CA responsibility

B

Q3 – Protecting Root CA

B

Q4 – Chain of Trust

C

Q5 – Vault Intermediate CA

A

## Three important concepts to retain
PKI provides the framework for issuing and trusting digital certificates.

Root CA and Intermediate CA form a hierarchy that protects the most sensitive CA private key.

Chain of Trust allows a system to verify a server certificate through intermediate certificates up to a trusted Root CA.

## Chapter 1 progress

Lessons completed

10 / 12

2 lessons remaining

Completed 1.10 – PKI Fundamentals

Next 1.11 – Digital Certificates: Anatomy and Components

Pending 1.12 – Cryptographic Algorithms and Key Sizes

Next, we'll examine an actual digital certificate and understand what information it contains, including Subject, Issuer, SAN, Validity, Public Key, Key Usage and Extended Key Usage.

No commands to execute yet; we'll do the practical certificate inspection in Chapter 3.

ok , please go ahead
# Chapter 1 – Introduction to Practical Cryptography
## Lesson 1.11 – Digital Certificates: Anatomy and Components
In the previous lesson, we learned that a Certificate Authority issues digital certificates and that systems use a Chain of Trust to verify them.

Now let's understand something important:

What exactly is inside a digital certificate?

Imagine your Nginx server is hosting an application:

<https://app.company.com>

When a browser connects to this server, Nginx presents a digital certificate.

That certificate contains information that helps the browser establish:

Which identity the certificate represents.

Which CA issued it.

Which public key belongs to that identity.

How long the certificate is valid.

What the certificate is permitted to be used for.

Let's examine its components.

### 1. What does a digital certificate look like?
A digital certificate generally follows the X.509 standard.

X.509 defines the structure and fields used in certificates.

You don't need to memorise the complete X.509 specification. We will focus on the fields you will encounter when managing certificates in OpenSSL and Vault.

Simplified X.509 certificate

Certificate
Version

X.509 v3

Serial Number

123456789

Signature Algorithm

SHA256 with RSA

ISSUER

`CN=Company Intermediate CA`

SUBJECT

`CN=app.company.com`

VALIDITY

Not Before: 01 Jan 2026

Not After: 01 Jan 2027

SUBJECT PUBLIC KEY INFO

Algorithm: RSA

Key Size: 2048 bits

EXTENSIONS

Subject Alternative Name

Key Usage

Extended Key Usage

Basic Constraints

CA DIGITAL SIGNATURE

Signature created by the issuing CA using its private key.

This is an illustrative certificate, not a real certificate.
Let's understand each component.

### 2. Subject – Who does this certificate belong to?
The Subject identifies the entity represented by the certificate.

For example:

`CN=app.company.com`

Here:

CN stands for Common Name.

app.company.com is the common name in this example.

Historically, the Common Name was commonly used to identify a server's hostname.

However, modern TLS hostname verification relies on the Subject Alternative Name (SAN) extension.

This distinction is important.

### 3. Subject Alternative Name (SAN)
SAN specifies the identities for which the certificate is valid.

For example, suppose your application is accessible through:

app.company.com

www.company.com

api.company.com

A certificate could contain all three names in its SAN extension.

Example SAN extension

`DNS Name 1`

app.company.com

`DNS Name 2`

www.company.com

`DNS Name 3`

api.company.com

When a browser accesses api.company.com, it checks whether that hostname matches an identity in the certificate's SAN.

If the hostname is not covered, the browser will generally report a certificate name mismatch.

Practical takeaway: When issuing server certificates through Vault, we will need to understand how to specify DNS names and IP addresses in certificate requests and roles.

### 4. Issuer – Who issued this certificate?
The Issuer identifies the CA that signed the certificate.

For example:

`CN=Company Intermediate CA`

This tells us that the certificate was issued by the Company Intermediate CA.

Remember our previous lesson:

Subject = identity represented by the certificate.

Issuer = CA that issued the certificate.

For a typical server certificate, these are different.

For a self-signed Root CA certificate, the Subject and Issuer are generally the same.

### 5. Validity – When is the certificate valid?
Every certificate has two important dates:

Not Before: The date from which the certificate is valid.

Not After: The date until which the certificate is valid.

Example:

| Field | Value |
|---|---|
| Not Before | 1 January 2026 |
| Not After | 1 January 2027 |

If a certificate has expired, clients will generally reject it during normal certificate validation.

Why does this matter for Vault?

Because when we issue certificates using Vault, we will define their validity periods.

For example:

- Web server certificate: 90 days.
- Internal application certificate: 30 days.
- Intermediate CA certificate: Several years.

These are illustrative lifetimes, not universal recommendations.

### 6. Public Key Information
A certificate contains the public key of the entity identified by the certificate.

For example:

| Property | Value |
|---|---|
| Algorithm | RSA |
| Key size | `2048 bits` |
| Public key | Included in certificate |
| Private key | Not included |

This is extremely important.

Suppose your Nginx server has a private key and a corresponding public key.

The public key is included in the certificate, while the private key must remain protected by the server.

The certificate does not contain the server's private key.

**Remember:** A certificate is not a container for both public and private keys. It contains the public key and identity information, along with the issuer's signature.

### 7. Key Usage and Extended Key Usage

They are related, but they serve different purposes.

Key Usage (KU)

Specifies permitted cryptographic operations.

Examples:

Digital Signature

Key Encipherment

Key Agreement

Certificate Sign

CRL Sign

Extended Key Usage (EKU)

Specifies the intended purpose of the certificate.

Common examples:

| EKU | Purpose |
|---|---|
| TLS Web Server Authentication | Server authentication |
| TLS Web Client Authentication | Client authentication |
| Code Signing | Signing software |
| Email Protection | Email security |

Let's consider an example.

Your Nginx server needs a certificate for HTTPS.

Its certificate would commonly include:

- **Key Usage:** Digital Signature (depending on the key type and configuration).
- **Extended Key Usage:** TLS Web Server Authentication.

A client certificate used for mutual TLS might include TLS Web Client Authentication.

This matters because a certificate issued for one purpose should not automatically be treated as suitable for another.

### 8. Basic Constraints – Is this certificate a CA?

The Basic Constraints extension indicates whether a certificate belongs to a CA.

It commonly contains:

CA:TRUE – This certificate can represent a CA.

CA:FALSE – This certificate is not a CA certificate.

For example:

| Certificate | Basic Constraints |
|---|---|
| Root CA | CA:TRUE |
| Intermediate CA | CA:TRUE |
| Nginx server | CA:FALSE |
| Application server | CA:FALSE |

It can also include a path length constraint.

For example, `pathlen:0` on an Intermediate CA restricts the number of subordinate CA levels beneath it: it cannot issue certificates to another subordinate CA.

This is useful when designing your CA hierarchy.

### 9. Digital Signature – How do we know the certificate was issued by the CA?

The issuing CA creates this signature using its private key.

When a client receives the certificate, it can verify the signature using the CA's public key.

This helps establish that:

The certificate was signed by the corresponding CA private key.

The signed certificate contents have not been modified.

The signature alone does not establish that the CA is trusted. The client must also build a valid chain to a trusted CA and perform the other required certificate checks.

### 10. Putting everything together
Let's revisit our Nginx server.

<https://app.company.com>

What the browser checks

Subject / SAN

Does the certificate identify app.company.com?

Validity

Is the certificate currently within its validity period?

Issuer / Chain

Can the browser verify the issuing CA and build a chain to a trusted Root CA?

Public Key and Signature

Does the certificate's signature verify, and can the server prove possession of the corresponding private key during TLS?

Key Usage / EKU

Is the certificate appropriate for server authentication?

These checks work together to establish whether the certificate is acceptable for the intended TLS connection.

### 11. Why these fields matter when using Vault
When we eventually configure Vault PKI, we'll encounter these concepts directly:

| Certificate concept | What we'll configure or encounter in Vault |
|---|---|
| Subject | Common name and certificate identity |
| SAN | DNS names and IP addresses |
| Issuer | Root or Intermediate CA |
| Validity | Certificate TTL and maximum TTL |
| Public Key | Key algorithm and key parameters |
| Key Usage / EKU | Allowed certificate usages |
| Basic Constraints | CA vs non-CA certificate |
| Digital Signature | CA signing operation |

This is why understanding certificate anatomy is important before building your CA.

## Knowledge Check – Lesson 1.11

#### Q1. Which certificate field is most important for modern TLS hostname verification?

- **A.** Issuer

- **B.** Subject Alternative Name

- **C.** Serial Number

- **D.** Signature Algorithm

#### Q2. What does the Issuer field identify?

- **A.** The server hosting the application.

- **B.** The public key owner.

- **C.** The CA that issued the certificate.

- **D.** The certificate's expiry date.

#### Q3. Does a server certificate contain the server's private key?

- **A.** Yes.

- **B.** No, it contains the public key.

#### Q4. What does CA:TRUE indicate in Basic Constraints?

- **A.** The certificate belongs to a CA.

- **B.** The certificate belongs to a web server.

- **C.** The certificate has expired.

- **D.** The certificate supports AES encryption.

#### Q5. What is the difference between Key Usage and Extended Key Usage?

- **A.** They are exactly the same.

- **B.** Key Usage specifies cryptographic operations; EKU specifies intended purposes.

- **C.** Key Usage specifies expiry; EKU specifies the issuer.

- **D.** Key Usage identifies the server; EKU identifies the CA.

#### Q6. Your certificate contains app.company.com in its SAN, but you access the server using api.company.com, which is not listed. What is the likely result?

- **A.** The browser automatically accepts it.

- **B.** The browser reports a hostname mismatch.

- **C.** The CA automatically renews the certificate.

- **D.** The certificate becomes a Root CA.

Take your time. No OpenSSL commands are required for this lesson.

Continued from your past chat
yes please go ahead
# Chapter 1 – Introduction to Practical Cryptography
## Lesson 1.12 – Cryptographic Algorithms and Key Sizes
Welcome to the final lesson of Chapter 1!

So far, we've learned about encryption, hashing, digital signatures, PKI, Certificate Authorities and digital certificates.

Now we need to understand the algorithms used by these systems.

This lesson is particularly important because when we configure our HashiCorp Vault CA, we'll need to make decisions about:

- Which algorithm to use for the Root CA.

- Which algorithm to use for the Intermediate CA.

- Which algorithm to use for server certificates.

- Which key sizes to choose.

- Which signature algorithms are appropriate.

Let's begin.

### 1. First, understand the four major categories
Cryptographic algorithms serve different purposes. They are not interchangeable.

#### 1. Symmetric encryption

AES ChaCha20

Encrypts and decrypts data using a shared secret key.

#### 2. Asymmetric cryptography

RSA ECC

Uses public and private keys for operations such as signing and key agreement.

#### 3. Hashing

SHA-256 SHA-384

Produces a fixed-length digest used for integrity checking and digital signatures.

#### 4. Digital signatures

RSA-PSS ECDSA Ed25519

Proves possession of a private key and protects signed data against undetected modification.

An important clarification: RSA and ECC are families of asymmetric cryptography, while ECDSA and Ed25519 are signature algorithms, and ECDH is a key-agreement algorithm.

### 2. RSA – Rivest–Shamir–Adleman
What Is an RSA Key: Explanation, Generation, and Use Cases - Key Generator
RSA

One of the oldest and most widely deployed public-key cryptographic algorithms.

RSA uses two mathematically related keys:

Public key

Private key

RSA supports encryption and digital signatures, although modern TLS uses RSA primarily for signatures rather than key transport.

Common RSA key sizes:

| Key size | General assessment |
|---|---|
| `1024 bits` | Insecure for modern use |
| `2048 bits` | Common modern minimum |
| `3072 bits` | Stronger security margin |
| `4096 bits` | Higher computational cost |

For our Vault CA project, RSA 2048 or 3072 would be reasonable candidates, depending on compatibility and security requirements.

**Important:** A 4096-bit RSA key is not automatically the best choice. Larger keys increase computational cost and can affect performance.

### 3. ECC – Elliptic Curve Cryptography
What is Public-Key Cryptography? - PKC | Horizen Academy
ECC

A family of public-key cryptographic techniques that can provide comparable security to RSA using much smaller keys.

Consider this comparison:

| RSA | ECC |
|---|---|
| RSA 2048 | ECC 224-bit class |
| RSA 3072 | ECC 256-bit class |
| RSA 7680 | ECC 384-bit class |
| RSA 15360 | ECC 521-bit class |

These are approximate security-strength comparisons, not exact equivalences.

**Why is ECC popular?**

- Smaller keys.
- Smaller signatures in many implementations.
- Efficient cryptographic operations.
- Widely supported in modern TLS environments.

Two important ECC algorithms are:

**ECDSA – Elliptic Curve Digital Signature Algorithm**

Used for digital signatures.

For example:

- The CA signs a certificate using its private key.
- The client verifies the signature using the CA's public key.

**ECDH – Elliptic Curve Diffie-Hellman**

Used for key agreement.

Two parties establish a shared secret over an insecure network without directly transmitting that secret.

In TLS 1.3, ephemeral ECDH (commonly ECDHE) is widely used to establish session keys.

**Remember:**

- ECDSA = signing.
- ECDH = establishing a shared secret.

They are not interchangeable.

### 4. AES – Advanced Encryption Standard
Encryption and Decryption in .NET CORE API – MindStick
AES

A symmetric encryption algorithm used to protect data.

AES uses the same secret key for encryption and decryption.

Three common key sizes:

| AES variant | Key size |
|---|---|
| AES-128 | `128 bits` |
| AES-192 | `192 bits` |
| AES-256 | `256 bits` |

All three are considered secure for appropriately implemented modern cryptographic applications.

**Where is AES used?**

- Disk encryption.
- Database encryption.
- File encryption.
- TLS application-data encryption.
- Protecting stored secrets.

In TLS 1.3, common cipher suites include:

- `TLS_AES_128_GCM_SHA256`
- `TLS_AES_256_GCM_SHA384`

You don't need to memorise these names yet.

Just understand that AES protects the actual communication data after the TLS handshake establishes the required session keys.

### 5. SHA-256 and SHA-384 – Hashing algorithms
Unlocking Digital Trust: The Magic Behind JWT Signatures | by Vraj Suratwala | Medium
SHA-2

A family of cryptographic hash functions.

Important variants:

| Algorithm | Output size |
|---|---|
| SHA-256 | `256 bits` |
| SHA-384 | `384 bits` |
| SHA-512 | `512 bits` |
Remember our earlier lesson:

SHA-256 generates a fixed-length digest regardless of input size.

For example:

- **Input:** `Hello`
- **Output:** A 256-bit hash
- **Displayed in hexadecimal:** 64 characters

**Where are hashing algorithms used?**

- Digital signatures.
- Certificate fingerprints.
- Integrity verification.
- TLS cipher suites.
- Cryptographic protocols.

**Important distinction:** SHA-256 is not encryption. It cannot be decrypted.

### 6. Digital signature algorithms

| Algorithm | Purpose | Common use |
|---|---|---|
| RSA | Encryption and signatures | RSA-based CA signatures |
| ECDSA | Digital signatures | CA and server certificates |
| Ed25519 | Digital signatures | Modern signing applications |
| RSA-PSS | RSA digital signatures | Modern RSA signature schemes |
| ECDH | Key agreement | TLS session establishment |

For our CA project, the most important signing algorithms will be RSA and ECDSA.

**Note about Ed25519:** It is a modern signature algorithm, but its support in X.509 certificate ecosystems and PKI tooling can differ from RSA and ECDSA. We will consider compatibility before choosing it.

### 7. What should we choose for our Vault CA?
Now let's apply this knowledge.

Suppose you're building an internal CA for:

Kubernetes clusters.

Nginx servers.

Internal APIs.

Application-to-application TLS.

Mutual TLS authentication.

Here is a reasonable starting point for evaluating your options:

| Component | Candidate | Reason |
|---|---|---|
| Root CA | RSA 4096 | Strong compatibility and long-term trust anchor |
| Intermediate CA | RSA 3072 or ECDSA P-256 | Security and operational flexibility |
| Server certificates | RSA 2048/3072 or ECDSA P-256 | Broad TLS compatibility |
| TLS data encryption | AES-128-GCM or AES-256-GCM | Efficient authenticated encryption |
| Hashing | SHA-256 or SHA-384 | Widely supported |

These are candidate choices, not a final design. We should confirm compatibility with your Vault version, OpenSSL version, Kubernetes components, clients and applications before selecting the algorithms.

My recommendation for the initial learning lab: Start with RSA 2048 for the Root CA, Intermediate CA and server certificates. This keeps the first implementation relatively straightforward and compatible with common tooling. We can later build an ECC-based CA to understand the differences.

I'm deliberately not introducing too many algorithm combinations at this stage.

### 8. One important concept: Algorithm vs Key Size

Consider:

RSA 2048

RSA = algorithm.

2048 = key size in bits.

Similarly:

AES-256

AES = algorithm.

256 = key size in bits.

And:

SHA-256

SHA = hash family.

256 = digest output size in bits.

Notice that SHA-256 does not have a 256-bit encryption key. It produces a 256-bit hash.

This distinction is important when reading certificate details and cryptographic configuration.

## Lesson 1.12 – Knowledge Check
This is the final assessment for Chapter 1.

Please answer these eight questions. Take your time.

#### Q1. Which algorithm is commonly used for symmetric encryption?

- **A.** RSA

- **B.** AES

- **C.** ECDSA

- **D.** SHA-256

#### Q2. Which algorithm is used for digital signatures?

- **A.** AES

- **B.** SHA-256

- **C.** ECDSA

- **D.** ECDH

#### Q3. What is the primary purpose of ECDH?

- **A.** Encrypting files.

- **B.** Generating hashes.

- **C.** Establishing a shared secret between two parties.

- **D.** Signing certificates.

#### Q4. Which statement about RSA 2048 is correct?

- **A.** RSA is the algorithm and 2048 is the key size.

- **B.** RSA is the hash function and 2048 is the digest size.

- **C.** RSA is symmetric encryption.

- **D.** RSA 2048 means AES encryption with a 2048-bit key.

#### Q5. What is the output size of SHA-256?

- **A.** 128 bits.

- **B.** 2048 bits.

- **C.** 256 bits.

- **D.** 512 bits.

#### Q6. Which algorithm is typically used to encrypt application data in a TLS connection?

- **A.** RSA.

- **B.** AES.

- **C.** ECDSA.

- **D.** SHA-256.

#### Q7. What is the primary advantage of ECC compared with RSA?

- **A.** ECC does not require public/private keys.

- **B.** ECC provides comparable security with significantly smaller keys.

- **C.** ECC is a symmetric encryption algorithm.

- **D.** ECC replaces hashing.

#### Q8. In our proposed Vault CA implementation, which algorithm would be a reasonable starting choice for learning and initial compatibility?

- **A.** RSA 2048.

- **B.** SHA-256 as the CA key.

- **C.** AES-256 as the CA signing algorithm.

- **D.** Base64.

## Chapter 1 completion
Once you pass this assessment, we'll close Chapter 1.

# Chapter 1 – Introduction to Practical Cryptography

Lessons covered

12 / 12

## Final assessment pending

After this, we'll move to Chapter 2 – TLS and SSL in Practice, where we'll understand what actually happens when a browser, Nginx server or Kubernetes application establishes a secure TLS connection.

No commands to execute for this lesson. We'll save the practical work for the OpenSSL chapters.

B
C
C
A
C
B
B
A
8/8 – Perfect score!
Excellent! All eight answers are correct. You've successfully completed the final assessment for Chapter 1.

## Assessment results
Question

Your answer

Result

Q1 – Symmetric encryption

B – AES

Q2 – Digital signatures

C – ECDSA

Q3 – Key agreement

C – ECDH

Q4 – RSA 2048

A – Algorithm + key size

Q5 – SHA-256 output

C – 256 bits

Q6 – TLS data encryption

B – AES

Q7 – ECC advantage

B – Smaller keys

Q8 – Initial Vault CA choice

A – RSA 2048

# Chapter 1 – Completed!
12 / 12 lessons
Completed
## What you've learned

Cryptography fundamentals

Symmetric and asymmetric cryptography

Hashing, encryption and encoding

Digital signatures

PKI and Certificate Authorities

Root CA, Intermediate CA and Chain of Trust

X.509 certificate structure

SAN, KU, EKU and Basic Constraints

RSA, ECC, AES, SHA-256 and ECDH

## What comes next?
Our next chapter is:

# Chapter 2 – TLS and SSL in Practice
This chapter will connect everything you've learned to real-world TLS communication.

Proposed lessons:

| Lesson | Topic |
|---|---|
| 2.1 | What are SSL and TLS? |
| 2.2 | TLS handshake – step by step |
| 2.3 | How certificates are used during TLS |
| 2.4 | How encryption keys are established |
| 2.5 | TLS 1.2 vs TLS 1.3 |
| 2.6 | One-way TLS vs Mutual TLS (mTLS) |
| 2.7 | Certificate validation and common TLS failures |
| 2.8 | TLS in Nginx, applications and Kubernetes |

Practical approach: We'll initially understand the concepts without commands. Later, in Chapter 3, we'll use OpenSSL to inspect certificates, generate keys, create CSRs, sign certificates and verify certificate chains.

One important goal of Chapter 2 is that you'll be able to explain exactly what happens when your Nginx server presents a certificate to a browser, and how both sides establish a secure connection.
