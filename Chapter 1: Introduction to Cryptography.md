# Chapter 1 – Introduction to Practical Cryptography

**Chapter 01** **Beginner level** **Concepts + OpenSSL**

Welcome to Chapter 1!

We will approach cryptography from an **IT infrastructure, security engineering and practical implementation perspective**, rather than starting with mathematical foundations.

The ultimate objective is to understand cryptographic technologies well enough to build and operate your own Certificate Authority (CA) using HashiCorp Vault.

We will use:
- macOS Terminal.
- OpenSSL command line.
- Real-world examples.
- Practical demonstrations.
- No programming.
- No mathematical derivations.

## 1.1 What exactly is cryptography?

Let's start with a simple scenario.

Imagine you are working in an organisation that has two servers:

- Server A: `app.company.com`
- Server B: `database.company.com`

Server A needs to communicate with Server B and exchange sensitive information.

For example:

```text
Username: admin
Password: MySecretPassword
```

Suppose this information travels across a network without any protection.

Someone monitoring the network could potentially intercept and read the information.

This is where cryptography comes into the picture.

**Cryptography is the practice of protecting information using techniques that make it difficult for unauthorised parties to read, modify or impersonate trusted entities.**

Consider the following:

  **Without cryptography**

    **Server A**
    Username: admin
    Password: MySecretPassword

    **Unprotected communication**

    **Attacker**
    Can potentially read intercepted data

    **Server B**

  **With cryptography**

    **Server A**
    Original sensitive information

    **Protected communication**
    Encrypted information

    **Server B**
    Can recover the original information using the appropriate key

The important thing to understand is that cryptography is not simply about hiding information.

It also helps establish trust and protect information against unauthorised modification.

## 1.2 What problems does cryptography solve?

There are four fundamental security objectives that we need to understand.

### A. Confidentiality

Ensures that only authorised parties can read information.

Example:

When you access your bank's website over HTTPS, encryption protects the information exchanged between your browser and the bank.

### B. Integrity

Ensures that information has not been modified without detection.

Example:

Suppose someone sends you a software installation file.

You calculate its SHA-256 hash and compare it with the hash published by the software provider.

If the values match, this provides evidence that the file matches the published version.

### C. Authentication

Establishes the identity of the party you are communicating with.

Example:

When your browser accesses `https://www.google.com`, it verifies the website's digital certificate to help establish that it is communicating with the intended website.

### D. Non-repudiation

Provides cryptographic evidence that can help establish who signed a particular document or transaction.

Example:

A company digitally signs an electronic contract.

The digital signature can be verified using the signer's public key.

  **Four objectives of cryptography**

      **Confidentiality**
      Prevent unauthorised reading.

      **Integrity**
      Detect unauthorised modification.

      **Authentication**
      Establish identity.

      **Non-repudiation**
      Provide evidence of a digital signature.

## 1.3 Where do we use cryptography in IT infrastructure?

Before learning individual cryptographic technologies, let's understand where you will encounter them in your daily infrastructure work.

| Technology | How cryptography is used |
|---|---|
| HTTPS / TLS | Protects network communication |
| SSH | Secures remote server access |
| Kubernetes | Protects API communication and authenticates components |
| HashiCorp Vault | Generates and manages cryptographic keys and certificates |
| Digital certificates | Establish identity |
| Code signing | Verifies software publisher and integrity |
| Database encryption | Protects stored information |
| VPN | Protects network traffic |

Notice something important:

**Cryptography is a foundational technology used by many security products.**

Vault is not itself a cryptographic algorithm. It provides services that use cryptographic algorithms to solve security problems.

This distinction will become particularly important when we start learning Vault's PKI secrets engine.

## 1.4 Understanding the basic cryptographic terminology

Before moving towards OpenSSL, you should become familiar with these terms.

| Term | Meaning |
|---|---|
| Plaintext | Original readable information |
| Ciphertext | Encrypted information |
| Encryption | Converting plaintext into ciphertext |
| Decryption | Recovering plaintext from ciphertext |
| Key | Information used by a cryptographic operation |
| Algorithm | The defined method used for cryptographic operations |
| Hash | A fixed-length digest generated from input data |
| Digital signature | Cryptographic evidence associated with a message or document |
| Certificate | A digitally signed document that binds an identity to a public key |

We will study each of these in detail in subsequent chapters.

## 1.5 Introduction to OpenSSL

Now let's introduce the tool we will use throughout this course.

    **OpenSSL**
    A widely used toolkit for cryptographic operations and TLS-related tasks.
    [Official OpenSSL website](https://www.openssl.org/)

OpenSSL allows us to perform operations such as:

1. Generate cryptographic keys.
2. Create and inspect certificates.
3. Generate hashes.
4. Encrypt and decrypt files.
5. Create Certificate Signing Requests (CSR).
6. Sign certificates.
7. Build and inspect certificate chains.
8. Test TLS connections.

For our learning, OpenSSL will be our practical laboratory.

### Practical 1: Check OpenSSL installation

Open Terminal on your Mac and execute:

```bash
openssl version
```

You should see output similar to:

```text
OpenSSL 3.x.x ...
```

Your exact version may differ.

**What does this command do?**

- `openssl` invokes the OpenSSL command-line utility.
- `version` asks OpenSSL to display its installed version.

Next, execute:

```bash
which openssl
```

This tells us where the OpenSSL executable is located.

And finally:

```bash
openssl help
```

This displays the available OpenSSL command categories.

Don't worry about understanding all the commands right now.

We will learn them gradually as we need them.

---

## 1.6 Checkpoint – Test your understanding

Before moving ahead, I want to make sure the foundational concepts are clear.

Please answer these questions in your own words. No need to memorise textbook definitions.

#### 1. What is the primary purpose of cryptography?
- A. Only hiding passwords
- B. Protecting information and establishing trust **(Correct answer)**
- C. Making computers faster
- D. Compressing files
  - **Explanation:** Cryptography protects information and supports security objectives such as confidentiality, integrity and authentication.

#### 2. A person intercepts an encrypted message but cannot read it. Which security objective is being protected?
- A. Integrity
- B. Confidentiality **(Correct answer)**
- C. Non-repudiation
- D. Availability
  - **Explanation:** Confidentiality prevents unauthorised parties from reading information.

#### 3. A software file is modified during transmission. Which security objective helps detect this?
- A. Confidentiality
- B. Authentication
- C. Integrity **(Correct answer)**
- D. Availability
  - **Explanation:** Integrity mechanisms help detect unauthorised changes to information.

#### 4. Your browser checks whether a website's certificate is valid. Which security objective is primarily involved?
- A. Authentication **(Correct answer)**
- B. Compression
- C. Availability
- D. File encryption
  - **Explanation:** Certificate validation helps establish the identity of the website.

#### 5. What is OpenSSL?
- A. A database
- B. A programming language
- C. A cryptographic toolkit **(Correct answer)**
- D. A certificate authority by itself
  - **Explanation:** OpenSSL is a toolkit for cryptographic operations and TLS. It can perform CA-related operations, but it is not automatically a managed CA service.

## Chapter 1 – What we have covered

- What cryptography is.
- Why cryptography is needed.
- Four fundamental security objectives.
- Real-world applications of cryptography.
- Basic cryptographic terminology.
- Introduction to OpenSSL.

**Our next lesson will be 1.7 – Symmetric vs Asymmetric Cryptography.**

This is particularly important because you will encounter both concepts repeatedly when working with Vault, TLS certificates, private keys and Certificate Authorities.

**One learning rule:** We will not rush through chapters. I will evaluate your answers and clarify any misunderstandings before introducing the next concept.

---

## Lesson 1.7 – Symmetric vs Asymmetric Cryptography

**Core concept** **Practical + OpenSSL**

This is one of the most important concepts in cryptography.

When working with HashiCorp Vault, TLS, certificates and Certificate Authorities, you will constantly encounter two types of cryptography:

1. Symmetric cryptography
2. Asymmetric cryptography

Let's understand both from an infrastructure perspective.

## 1.7.1 Symmetric cryptography

Imagine Server A wants to send a confidential file to Server B.

Both servers have a secret key.

Server A uses that key to encrypt the file, and Server B uses the same key to decrypt it.

  **Symmetric encryption**

    **Server A**
    Original message: Hello Server B

    **Encryption**
    **Secret Key**
    Uses the shared secret key

    **Encrypted message**
    Ciphertext

    **Decryption**
    **Same Secret Key**

    **Server B**
    Original message: Hello Server B

The most important point:

**The same secret key is used for both encryption and decryption.**

This is why it is called symmetric cryptography.

### Real-world symmetric algorithms

You should recognise these names:

| Algorithm | Purpose |
|---|---|
| AES | Symmetric encryption |
| ChaCha20 | Symmetric encryption |
| 3DES | Older symmetric encryption algorithm |
| DES | Obsolete encryption algorithm |

For modern systems, AES and ChaCha20 are commonly encountered.

AES supports three key sizes:

- AES-128
- AES-192
- AES-256

We will explore AES in a later lesson.

### Advantages

- Very fast.
- Efficient for encrypting large amounts of data.
- Suitable for disk, database and network encryption.

### Disadvantage

The biggest challenge is **key distribution**.

Think about this:

Server A and Server B need the same secret key.

But how will Server A securely provide that key to Server B in the first place?

If someone intercepts the key during transfer, that person could potentially decrypt the communication.

This problem leads us to asymmetric cryptography.

---

## 1.7.2 Asymmetric cryptography

Asymmetric cryptography solves an important problem: sharing a secret key securely.

Instead of one shared key, asymmetric cryptography uses a pair of mathematically related keys:

1. Public key
2. Private key

Let's understand them.

**Public key:** Can be shared with other people or systems.

**Private key:** Must remain confidential and under the control of its owner.

Consider this example.

Server B generates a public-private key pair.

It gives its public key to Server A but keeps its private key secret.

Server A uses Server B's public key to encrypt a message.

Server B uses its corresponding private key to decrypt it.

  **Asymmetric encryption**

    **Server B generates two keys**

        **Public key**
        **Shareable**

        **Private key**
        **Secret**

    **Server A receives Server B's public key**

    **Server A encrypts the message**
    **Server B's Public Key**

    **Encrypted message travels over network**

    **Server B decrypts the message**
    **Server B's Private Key**

    **Server B**
    Original message recovered

Notice the difference:

- Server A encrypts using Server B's public key.
- Server B decrypts using its private key.

The private key never needs to be transmitted to Server A.

### Real-world asymmetric algorithms

| Algorithm | Purpose |
|---|---|
| RSA | Encryption and digital signatures |
| ECC | Elliptic-curve cryptography |
| ECDSA | Digital signatures |
| Ed25519 | Digital signatures |
| ECDH | Key agreement |

One important distinction: not every asymmetric algorithm encrypts data. For example, ECDSA and Ed25519 are signature algorithms, while ECDH is used for key agreement.

---

## 1.7.3 Symmetric vs Asymmetric – Comparison

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret | Public-private pair |
| Encryption | Same secret key | Recipient's public key |
| Decryption | Same secret key | Recipient's private key |
| Speed | Generally faster | Generally slower |
| Key distribution | Shared secret must be securely established | Public key can be distributed openly |
| Typical use | Bulk data encryption | Key establishment, signatures |

## 1.7.4 How are both used together in TLS?

This is where things become interesting.

You might wonder:

If asymmetric cryptography solves the key-sharing problem, why don't we use it for everything?

Because asymmetric cryptography is generally slower and less efficient for encrypting large amounts of data.

Modern TLS uses a combination of cryptographic techniques.

For example, when your browser connects to an HTTPS website:

  **Simplified TLS communication**

    **Browser**

    **Step 1 – Authentication**
    The browser validates the server's digital certificate and its identity.
    **Certificates and digital signatures**

    **Step 2 – Key establishment**
    The browser and server establish shared secret material using a key agreement mechanism such as ECDHE.
    **Asymmetric cryptography**

    **Step 3 – Secure communication**
    Both sides derive symmetric traffic keys and use them to protect application data.
    **Symmetric cryptography**

    **Web Server**

This is the general idea behind modern TLS 1.3.

A useful distinction: TLS 1.3 uses ephemeral key agreement (typically ECDHE), rather than using RSA to directly encrypt and transport the session key.

**Remember this relationship:**

- Asymmetric cryptography helps establish trust and shared secrets.
- Symmetric cryptography protects the actual communication.

---

## 1.7.5 Practical OpenSSL demonstration

Let's see symmetric and asymmetric cryptography in action.

We will use AES-256-CBC for our first symmetric encryption demonstration.

Open your Mac Terminal.

**Step 1 – Create a sample file**

```bash
echo "Hello, this is my first cryptography lesson" > message.txt
```

**Step 2 – Encrypt the file**

```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out encrypted.bin
```

OpenSSL will ask you for a password.

Enter a password and remember it for decryption.

What does each argument mean?

| Argument | Meaning |
|---|---|
| `enc` | Performs encryption/decryption |
| `-aes-256-cbc` | Selects AES-256-CBC |
| `-salt` | Uses a random salt |
| `-pbkdf2` | Derives an encryption key from your password using PBKDF2 |
| `-in` | Input file |
| `-out` | Output file |

**Step 3 – Examine the encrypted file**

```bash
cat encrypted.bin
```

You will see unreadable output because the file contains binary encrypted data.

**Step 4 – Decrypt the file**

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in encrypted.bin -out decrypted.txt
```

Enter the same password.

Now execute:

```bash
cat decrypted.txt
```

You should see:

```text
Hello, this is my first cryptography lesson
```

**Practical objective achieved**

You have now encrypted and decrypted a file using symmetric cryptography.

*Security note:* AES-CBC does not provide authentication or integrity protection by itself. This is an educational demonstration, not a recommended production encryption format. We will learn authenticated encryption, such as AES-GCM, later.

---

## 1.7.6 Knowledge checkpoint

Before proceeding, answer these questions in your own words.

#### 1. In symmetric cryptography, how many secret keys are used?
- A. One shared secret key **(Correct answer)**
- B. Two independent secret keys
- C. No keys
- D. Three keys

#### 2. Server A wants to send an encrypted message to Server B using asymmetric encryption. Which key does Server A use?
- A. Server A's private key
- B. Server B's public key **(Correct answer)**
- C. Server B's private key
- D. Server A's public key

#### 3. Which key must Server B protect and never share?
- A. Public key
- B. Private key **(Correct answer)**
- C. Certificate
- D. Hash

#### 4. Why don't we generally use asymmetric encryption for all application data?
- A. It is generally slower and less efficient for bulk data **(Correct answer)**
- B. It cannot protect information
- C. It doesn't use keys
- D. It only works on Linux

#### 5. In modern TLS, which type of cryptography is generally used to protect application data?
- A. Symmetric **(Correct answer)**
- B. Asymmetric only
- C. Hashing only
- D. No cryptography

    **Test your understanding**

One small correction to make this checkpoint interactive: submit your five answers in the chat in this format:

`1-A, 2-B, 3-B, 4-A, 5-A`

I will evaluate them, explain any mistakes, and only then take you to the next lesson.

**Next lesson:** 1.8 – Hashing vs Encryption vs Encoding. This distinction is essential when working with certificates, fingerprints, passwords and digital signatures.

---

**5/5 – All correct!**

Excellent work! All your answers are correct.

| Question | Your answer | Result |
|---|---|---|
| 1 | A – One shared secret key | **Correct** |
| 2 | B – Server B's public key | **Correct** |
| 3 | B – Private key | **Correct** |
| 4 | A – Slower and less efficient | **Correct** |
| 5 | A – Symmetric cryptography | **Correct** |

### Three concepts to remember

1. **Symmetric:** Same secret key encrypts and decrypts.
2. **Asymmetric:** Public-private key pair; the keys have different roles.
3. **TLS:** Uses asymmetric cryptographic mechanisms for authentication and key establishment, and symmetric encryption for application data.

You have successfully completed Lesson 1.7.

---

## Next: Lesson 1.8 – Hashing vs Encryption vs Encoding

This is another fundamental distinction, particularly for Vault and PKI.

We will understand:

- Why hashing is different from encryption.
- Why Base64 is not encryption.
- What SHA-256 actually does.
- Why certificates have fingerprints.
- Practical OpenSSL demonstrations of all three.

**Shall we proceed with Lesson 1.8?**

---

## Lesson 1.8 – Hashing vs Encryption vs Encoding

**Core concept** **OpenSSL practicals**

This is one of the most important lessons in practical cryptography.

In your work with HashiCorp Vault, TLS certificates, Kubernetes and OpenSSL, you will frequently encounter these three terms:

1. Hashing
2. Encryption
3. Encoding

They are often confused with one another, but they solve very different problems.

Let's understand them using one common example.

Suppose we have the following message:

```text
Hello World
```

We will see what happens when we apply hashing, encryption and encoding to it.

## 1.8.1 Encoding – Changing the representation of data

Encoding means converting data from one representation or format into another.

It does not protect information.

Let's take our message:

```text
Hello World
```

When we encode it using Base64, we get:

```text
SGVsbG8gV29ybGQ=
```

Notice that the original message is no longer immediately readable.

However, anyone can decode it and recover the original message.

**The important point: Encoding is not encryption.**

### Why do we need encoding?

Computers and applications often need to transfer binary data through systems that expect text.

For example:
- Email attachments.
- Digital certificates.
- Kubernetes Secret manifests.
- PEM-formatted certificates and private keys.
- Data exchanged between applications.

You will frequently encounter Base64 when working with Kubernetes and Vault.

### Practical 1 – Base64 using OpenSSL

Let's try this.

**Step 1: Encode**

Execute:

```bash
echo -n "Hello World" | openssl base64
```

Expected output:

```text
SGVsbG8gV29ybGQ=
```

Let's understand the command:

| Command | Purpose |
|---|---|
| `echo` | Prints text |
| `-n` | Prevents adding a newline |
| `\|` | Sends output to the next command |
| `openssl base64` | Encodes input using Base64 |

**Step 2: Decode**

Execute:

```bash
echo -n "SGVsbG8gV29ybGQ=" | openssl base64 -d
```

Output:

```text
Hello World
```

**Practical completed**

We encoded the message and then decoded it without requiring any secret key.

---

## 1.8.2 Encryption – Protecting information

Now let's revisit encryption.

Encryption converts readable information (plaintext) into unreadable information (ciphertext).

Unlike encoding, encryption requires cryptographic keys.

For example:

```text
Plaintext:
Hello World
```

After encryption, it might look like:

```text
Ciphertext:
x8K2pL9mQ...
```

To recover the original message, you need the appropriate decryption key.

### Important characteristics

- Encryption is reversible with the appropriate key.
- It protects confidentiality.
- It requires a cryptographic algorithm and key.
- Without the appropriate key, recovering the original message should be computationally infeasible when secure algorithms are correctly used.

### Where is encryption used?

| Use case | Example |
|---|---|
| File encryption | Encrypting sensitive files |
| Disk encryption | macOS FileVault |
| Network communication | HTTPS / TLS |
| Database encryption | Protecting sensitive stored data |
| Vault | Protecting secrets and stored data |

We already performed an AES encryption and decryption exercise in Lesson 1.7.

We will build on that practical knowledge later.

---

## 1.8.3 Hashing – Creating a digital fingerprint

Now comes hashing.

Hashing is different from both encoding and encryption.

A hash function takes input data of any supported length and produces a fixed-length output called a hash or digest.

For example:

  **Hashing example**

    **Original message**
    `Hello World`

    **SHA-256 hash function**

    **Generated hash**
    A fixed-length hexadecimal digest
    64 hexadecimal characters

SHA-256 always produces a digest of:

- 256 bits.
- 32 bytes.
- 64 hexadecimal characters.

It does not matter whether your original input is 5 characters or 5 million characters.

The output length remains 256 bits.

### Can we reverse a hash?

No. A cryptographic hash function is designed to be one-way.

Unlike encryption, hashing does not provide a decryption operation.

For example:

```text
Input:  Hello World

SHA-256:

A591A6D40BF420404A011733CFB7B190
E3B277C6D9E6F6D3A4E5F4A4...
```

The example above is abbreviated for illustration. We will calculate the exact hash in the practical below.

### Where is hashing used?

1. File integrity verification.
2. Digital signatures.
3. Password verification (with dedicated password-hashing schemes).
4. Certificate fingerprints.
5. Blockchain systems.
6. Software download verification.

One important distinction: passwords should generally not be stored as plain SHA-256 hashes. Dedicated password-hashing algorithms such as Argon2id, scrypt or bcrypt are designed for that purpose.

---

## 1.8.4 Understanding the differences

Let's compare all three.

| Feature | Encoding | Encryption | Hashing |
|---|---|---|---|
| Primary purpose | Data representation | Confidentiality | Integrity verification |
| Requires secret key? | No | Yes | No |
| Reversible? | Yes | Yes, with key | Designed to be one-way |
| Original data recoverable? | Yes | Yes, with key | Not through normal reversal |
| Example | Base64 | AES | SHA-256 |

Remember this simple analogy:

      **Encoding**
      Translating a message into another format. Anyone who knows the format can translate it back.

      **Encryption**
      Locking a message in a box. You need the appropriate key to unlock it.

      **Hashing**
      Creating a fingerprint of the message. You can compare fingerprints to detect changes.

---

## 1.8.5 Practical OpenSSL – Hashing with SHA-256

Let's perform another practical exercise.

**Step 1: Generate a hash**

Execute:

```bash
echo -n "Hello World" | openssl dgst -sha256
```

You should get:

```text
SHA2-256(stdin)= a591a6d40bf420404a011733cfb7b190...
```

The full output contains 64 hexadecimal characters.

**Step 2: Change the input slightly**

Now execute:

```bash
echo -n "hello World" | openssl dgst -sha256
```

Notice that we changed only the first letter from uppercase `H` to lowercase `h`.

The resulting hash will be completely different.

This illustrates an important property of cryptographic hash functions:

**A small change in the input produces a drastically different hash output.**

This property is called the avalanche effect.

**Step 3: Hash a file**

Create a file:

```bash
echo -n "My important configuration" > config.txt
```

Calculate its hash:

```bash
openssl dgst -sha256 config.txt
```

Now change the file:

```bash
echo -n "My modified configuration" > config.txt
```

Calculate its hash again:

```bash
openssl dgst -sha256 config.txt
```

The hashes will differ.

This is how hashing can help detect file modifications.

---

## 1.8.6 Why is hashing important in PKI and Vault?

Let's connect this lesson to our ultimate objective: building your own Certificate Authority in HashiCorp Vault.

Consider a digital certificate.

A certificate contains information such as:

- Subject identity.
- Public key.
- Issuer.
- Validity period.
- Certificate extensions.

A CA digitally signs the certificate.

Conceptually, the CA's signing operation involves creating a hash of the certificate's signed contents and applying a digital signature using the CA's private key.

When someone verifies the certificate signature, they can establish whether the signature is valid under the CA's public key.

There is another practical use of hashing: certificate fingerprints.

For example:

```bash
openssl x509 -in certificate.pem -noout -fingerprint -sha256
```

This calculates the SHA-256 fingerprint of a certificate.

A fingerprint is useful for identifying and comparing certificates.

**Important:** A certificate fingerprint is not the certificate's digital signature. They are two different things.

We will study digital signatures and certificates in greater depth in upcoming lessons.

---

## 1.8.7 Knowledge checkpoint

Before moving ahead, let's test your understanding.

#### 1. Is Base64 encryption?
- A. Yes
- B. No **(Correct answer)**
  - **Explanation:** Base64 is encoding. Anyone can decode it without a secret key.

#### 2. Which operation requires a secret key to recover the original information?
- A. Hashing
- B. Encoding
- C. Encryption **(Correct answer)**
  - **Explanation:** Encryption uses a key to protect information. The appropriate decryption key is required to recover it.

#### 3. What is the output length of SHA-256?
- A. 128 bits
- B. 256 bits **(Correct answer)**
- C. 512 bits
- D. Variable length
  - **Explanation:** SHA-256 always produces a 256-bit digest.

#### 4. Can you decrypt a SHA-256 hash to obtain the original message?
- A. Yes
- B. No **(Correct answer)**
  - **Explanation:** SHA-256 is a one-way cryptographic hash function. There is no decryption operation.

#### 5. You download a certificate and want to calculate its SHA-256 fingerprint. Which operation are you performing?
- A. Encoding
- B. Encryption
- C. Hashing **(Correct answer)**
  - **Explanation:** A SHA-256 certificate fingerprint is generated using hashing.

## Chapter 1 progress

    **Completed lessons**

  Lessons 1.6, 1.7 and 1.8 are covered in this course sequence.

**What comes next?**

Lesson 1.9 – Digital Signatures.

This is particularly important for understanding:
- How a CA signs certificates.
- Why private keys must be protected.
- How browsers verify certificate signatures.
- How trust is established in a PKI environment.

As usual, we'll proceed only after checking your answers.

---

## Lesson 1.9 – Digital Signatures

**Important for PKI** **Concepts + OpenSSL**

This is one of the most important lessons in our journey towards building a Certificate Authority (CA) using HashiCorp Vault.

So far, we have learned:

- Symmetric cryptography.
- Asymmetric cryptography.
- Hashing.
- Encryption.
- Encoding.

Now we will combine some of these concepts to understand **digital signatures**.

By the end of this lesson, you should understand how a CA digitally signs a certificate and how another system verifies that signature.

## 1.9.1 What problem do digital signatures solve?

Imagine you receive an email from your company's IT department:

```text
From: security@company.com

Subject: Important Security Update

Please install the attached security patch.
```

How do you know that this email actually came from your IT department?

Someone could impersonate the sender and send you a malicious file.

This creates two important questions:

1. How can we verify who created or signed a document?
2. How can we determine whether the document was modified after it was signed?

Digital signatures help address these problems.

A digital signature is a cryptographic mechanism that provides:

- Authentication of the signer (provided the signing key is reliably associated with their identity).
- Integrity verification.
- Evidence supporting non-repudiation.

**A digital signature is not the same as an electronic signature.** Typing your name into a document, for example, is an electronic signature but not necessarily a cryptographic digital signature.

---

## 1.9.2 How does a digital signature work?

Let's use a practical example.

Suppose Server A wants to send a digitally signed document to Server B.

Server A has its own public-private key pair.

Remember:

- Public key: Can be shared.
- Private key: Must remain secret.

The process involves three major steps.

**Step 1 – Hash the original document**

Server A calculates a hash of the document using SHA-256.

**Step 2 – Sign the hash**

Server A uses its private key and a digital signature algorithm to create a digital signature.

**Step 3 – Send the document and signature**

Server A sends both the original document and its digital signature to Server B.

Let's visualize this.

  **Digital signature creation**

    **Original document**

    **SHA-256 hashing**

    Produces a message digest

    **Digital signature operation**

    **Server A's Private Key**

    **Digital signature generated**

An important technical detail: this is a simplified conceptual explanation. With RSA signatures, the signature operation uses a defined padding and encoding scheme, such as RSA-PSS. ECDSA and Ed25519 perform signatures differently.

---

## 1.9.3 How does the receiver verify the signature?

Now Server B receives:

1. Original document.
2. Digital signature.
3. Server A's public key.

Server B needs to verify the signature.

It performs the following operation:

1. Calculates a fresh hash of the received document.
2. Uses Server A's public key and the signature algorithm to verify the digital signature.
3. Checks whether the signature is valid for the received document.

  **Digital signature verification**

    **Received document + digital signature**




        **Document**

        Calculate SHA-256 digest




        **Signature**

        Verify with Server A's public key




    **Signature verification result**
    **Valid signature**
    The signature is valid for the received document under the supplied public key.

If someone modifies the document after signing it, verification should fail.

For example:

Original document:

```text
Transfer Rs. 10,000 to Account A
```

Modified document:

```text
Transfer Rs. 50,000 to Account A
```

The signature was created for the original document.

The modified document will not pass signature verification.

### One very important distinction

A digital signature does not encrypt the document.

Anyone with access to the document can read it unless encryption is separately applied.

Digital signatures provide integrity and signer authentication when the public key's identity is trusted.

---

## 1.9.4 Understanding digital signatures in PKI

Now let's connect this to our Certificate Authority project.

Imagine you create your own CA in HashiCorp Vault.

You generate:

- CA private key.
- CA public key.
- CA certificate.

You then receive a Certificate Signing Request (CSR) from a server.

For example:

```text
Server: app.company.com

Public Key: Server's public key

Request: Please issue me a certificate.
```

Your CA validates the request and its identity requirements.

It then issues a certificate by digitally signing the certificate's contents using the CA's private key.

The server receives the signed certificate.

Other systems can verify that certificate using the CA's public key, typically obtained through a trusted CA certificate.

  **How a Certificate Authority signs a certificate**

    **Application Server**
    Generates private key and public key

    **CSR submitted to CA**
    Contains the server's public key and requested identity information

    **Certificate Authority**
    Validates the request and issues a certificate
    **Signs using CA private key**

    **Signed server certificate**
    Contains the server's public key and CA's digital signature

    **Other systems**
    Verify the certificate signature using the trusted CA certificate

This is one of the fundamental operations performed by a Certificate Authority.

**Remember:** The CA signs using its private key. Other systems verify using its public key.

Also, the CA private key must be protected extremely carefully. If compromised, an attacker may be able to issue fraudulent certificates that appear to chain to your CA.

---

## 1.9.5 Practical – Create and verify a digital signature using OpenSSL

Now let's do this ourselves.

We will use RSA with SHA-256 for this demonstration.

We will create:
- A private key.
- A public key.
- A document.
- A digital signature.

### Step 1 – Create a working directory

```bash
mkdir digital-signature-lab
cd digital-signature-lab
```

### Step 2 – Generate an RSA private key

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.key
```

What does this mean?

| Argument | Purpose |
|---|---|
| `genpkey` | Generates a private key |
| `-algorithm RSA` | Selects RSA |
| `rsa_keygen_bits:2048` | Specifies a 2048-bit RSA key |
| `-out private.key` | Saves the private key |

This file is sensitive. Do not share it.

### Step 3 – Extract the public key

```bash
openssl pkey -in private.key -pubout -out public.key
```

Now you have:

```text
private.key
public.key
```

The public key can be shared. The private key must remain protected.

### Step 4 – Create a document

```bash
echo -n "This document is approved by Server A" > document.txt
```

### Step 5 – Create the digital signature

```bash
openssl dgst -sha256 -sign private.key -out signature.bin document.txt
```

Let's understand:

| Argument | Purpose |
|---|---|
| `dgst` | Performs digest-related operations |
| `-sha256` | Uses SHA-256 |
| `-sign private.key` | Signs using the private key |
| `-out signature.bin` | Saves the digital signature |
| `document.txt` | Document being signed |

### Step 6 – Verify the signature

```bash
openssl dgst -sha256 -verify public.key -signature signature.bin document.txt
```

Expected output:

```text
Verified OK
```

**Signature verified**

### Step 7 – Modify the document

Now execute:

```bash
echo -n "This document is approved by Server B" > document.txt
```

Run the verification command again:

```bash
openssl dgst -sha256 -verify public.key -signature signature.bin document.txt
```

Expected output:

```text
Verification failure
```

Why?

Because the document has changed, but the signature still belongs to the original document.

You have just demonstrated one of the fundamental security properties of digital signatures.

---

## 1.9.6 Important terminology recap

| Term | Meaning |
|---|---|
| Digital signature | Cryptographic proof associated with a document and signing key |
| Signing | Creating a signature using a private key |
| Verification | Checking a signature using the corresponding public key |
| Signer | Entity that owns and uses the private signing key |
| Signature algorithm | Algorithm used to create and verify signatures |
| CA | Trusted authority that issues and signs certificates |

---

## 1.9.7 Knowledge checkpoint

Before moving forward, answer these questions.

#### 1. Which key is used to create a digital signature?
- A. Public key
- B. Private key **(Correct answer)**
- C. Both public and private keys together
  - **Explanation:** The signer uses their private key to create a digital signature.

#### 2. Which key is used to verify the digital signature?
- A. Signer's public key **(Correct answer)**
- B. Signer's private key
- C. A random secret key
  - **Explanation:** The corresponding public key is used to verify the signature.

#### 3. Does a digital signature encrypt the original document?
- A. Yes
- B. No **(Correct answer)**
  - **Explanation:** A digital signature provides integrity and authentication evidence, not confidentiality.

#### 4. A signed document is modified after signing. What should happen?
- A. Signature remains valid
- B. Signature verification should fail **(Correct answer)**
- C. The document automatically gets encrypted
  - **Explanation:** The signature is tied to the original document. Modification should cause verification to fail.

#### 5. In a PKI environment, who signs the server certificate?
- A. The browser
- B. The application server
- C. The Certificate Authority **(Correct answer)**
  - **Explanation:** The issuing CA signs the certificate using its private signing key.

    **Lesson assessment**

## What comes next?

**Lesson 1.10 – Public Key Infrastructure (PKI) Fundamentals**

This will be a particularly important lesson for our Vault CA project.

We will learn:

1. What PKI actually is.
2. What a Certificate Authority does.
3. Root CA vs Intermediate CA.
4. What a trust chain means.
5. How browsers and servers establish trust.
6. Why organisations use Intermediate CAs instead of issuing everything directly from the Root CA.

Take your time with the OpenSSL practical. Understanding digital signatures will make the upcoming PKI lessons considerably easier.

---

Absolutely. We'll proceed with that approach.

You don't need to execute OpenSSL commands during Chapter 1. We'll focus on understanding the concepts. We'll revisit the commands properly in **Chapter 3 – Certificate Management with OpenSSL**, where you'll practise them step by step.

Let's continue.

# Chapter 1 – Introduction to Practical Cryptography

## Lesson 1.10 – Public Key Infrastructure (PKI) Fundamentals

### 1. What is PKI?

Imagine you are accessing your company's internal application:

`https://payroll.company.com`

Your browser needs to establish two things:

1. Is it really communicating with `payroll.company.com`?
2. Can it establish a secure, encrypted connection with that server?

Encryption alone cannot answer the first question. A malicious server could also use encryption.

This is where **Public Key Infrastructure (PKI)** comes in.

PKI is a system of technologies, rules, processes, and trusted entities that allows organisations and systems to establish and verify digital identities using digital certificates and public-key cryptography.

In simpler terms:

**PKI provides a framework for issuing, managing, and trusting digital certificates.**

### 2. What are the main components of PKI?

There are several components, but let's focus on the ones relevant to building a CA in Vault.

  **Main PKI components**

    **Certificate Authority (CA)**

    Issues and digitally signs certificates

    **Digital Certificates**

    Bind an identity to a public key

    **Trusting Systems**

    Browsers, servers, applications and devices verify certificates

Other important components include:

- **Registration Authority (RA):** Performs or coordinates identity checks before a certificate is issued. Sometimes this responsibility is handled directly by the CA.
- **Certificate Repository:** Stores and distributes certificates and related information.
- **Revocation Mechanisms:** Allow systems to determine whether a certificate has been revoked before its expiry.

We'll explore certificates and revocation in more detail later.

### 3. What is a Certificate Authority (CA)?

A Certificate Authority is a trusted entity responsible for issuing and digitally signing certificates.

Think of a CA as an organisation's digital identity issuer.

For example, suppose your organisation has 500 servers:

- `web01.company.com`
- `web02.company.com`
- `database01.company.com`
- `api01.company.com`

Each server needs a certificate to establish its identity during TLS communication.

Instead of manually creating and distributing certificates without a common trust mechanism, your organisation establishes a CA.

The CA can issue certificates to all these servers.

**Important distinction:**

A CA is the trusted issuing authority or service. Its cryptographic identity is represented by its CA certificate and corresponding private key.

The private key is used to sign certificates. The CA certificate contains its public key and identity information, allowing other systems to verify those signatures.

This distinction will become particularly important when we configure Vault.

### 4. Root CA vs Intermediate CA

This is one of the most important concepts in PKI.

A typical organisation does not use its most trusted CA directly for everyday certificate issuance.

Instead, it creates a hierarchy.

    **Root CA**
    **Company Root CA**

    The trust anchor – highest level of the hierarchy

    Signs the Intermediate CA certificate

    **Intermediate CA**
    **Company Issuing CA**

    Issues certificates to servers and applications

    Issues and signs certificates




        **Web Server**

        web01.company.com




        **API Server**

        api01.company.com




**Root CA**

- Sits at the top of the certificate hierarchy.
- Its certificate is typically self-signed.
- Its public certificate is distributed to systems that should trust it.
- Its private key is extremely sensitive.
- It is commonly kept offline or under highly restricted access.

**Intermediate CA**

- Its certificate is signed by the Root CA (or another CA above it).
- It is used for everyday certificate issuance.
- It can issue certificates to servers, applications, and other systems.
- It protects the Root CA from frequent exposure.

Why keep the Root CA offline?

Imagine that your Root CA private key is compromised.

An attacker could potentially create fraudulent certificates that chain back to your Root CA. This could undermine the trust of your entire PKI hierarchy.

By keeping the Root CA offline and using an Intermediate CA for routine operations, you reduce the exposure of your most important private key.

### 5. What is a Chain of Trust?

Let's say your browser connects to:

`https://web01.company.com`

The server presents its digital certificate.

That certificate was issued by your Intermediate CA.

Your Intermediate CA certificate was signed by your Root CA.

Your browser or operating system already trusts the Root CA certificate.

The browser can therefore verify the chain:

    **Server certificate**

    `web01.company.com`

    Signature verified using Intermediate CA public key

    **Intermediate CA certificate**

    `Company Issuing CA`

    Signature verified using Root CA public key

    **Root CA certificate**

    `Company Root CA`
    **Trusted**

This is called the **Chain of Trust**.

The browser doesn't need to independently know or trust every server certificate. It needs to trust the root certificate and successfully validate the chain leading back to it.

Certificate validation also checks other things, such as:

- Is the certificate within its validity period?
- Does the certificate match the hostname?
- Is it permitted for the intended use?
- Is it revoked, according to the applicable revocation checking process?

A valid chain alone does not guarantee that every certificate check has passed.

### 6. How does this relate to HashiCorp Vault?

Now let's connect this to your end goal.

Suppose you want to build an internal CA for your organisation using HashiCorp Vault.

A possible architecture would be:

    **Offline Root CA**

    Trusted root certificate and protected private key

    **HashiCorp Vault – PKI Secrets Engine**

    Intermediate CA and certificate issuance




        **Kubernetes**

        TLS certificates




        **Applications**

        TLS certificates




This is a common design pattern, not a mandatory architecture. Vault can also operate a Root CA, depending on your security and operational requirements.

In our later chapters, we'll learn how to:

1. Enable the PKI secrets engine in Vault.
2. Generate a Root CA or configure an existing one.
3. Generate an Intermediate CA.
4. Sign the Intermediate CA certificate.
5. Configure certificate roles.
6. Issue certificates to servers and applications.
7. Renew and revoke certificates.

For now, remember the hierarchy and trust relationship. We will implement it practically later.

---

## Lesson 1.10 – Knowledge Check

Please answer these questions. I'll evaluate your answers before we move to Lesson 1.11.

**Q1.** What is the primary purpose of PKI?

- **A.** To encrypt all network traffic directly.

- **B.** To issue, manage, and establish trust in digital certificates.

- **C.** To store passwords.

- **D.** To replace TLS.

**Q2.** What is the primary responsibility of a Certificate Authority?

- **A.** Encrypting application data.

- **B.** Issuing and digitally signing certificates.

- **C.** Managing DNS records.

- **D.** Generating IP addresses.

**Q3.** Why do organisations commonly keep their Root CA private key offline?

- **A.** To make certificate issuance faster.

- **B.** To reduce the risk of compromising the highest level of trust.

- **C.** Because Root CAs cannot sign certificates.

- **D.** Because browsers cannot communicate with Root CAs.

**Q4.** Your server certificate is signed by an Intermediate CA, which is signed by a trusted Root CA. What is this relationship called?

- **A.** Certificate Encoding.

- **B.** Certificate Revocation.

- **C.** Chain of Trust.

- **D.** Symmetric Encryption.

**Q5.** In our proposed Vault architecture, what would Vault's Intermediate CA primarily do?

- **A.** Issue certificates to servers and applications.

- **B.** Replace all server private keys.

- **C.** Encrypt all network traffic.

- **D.** Act as a DNS server.

Take your time. We won't move to Lesson 1.11 until you've answered and understood these five questions.

---

**5/5 – All correct!**

Excellent! All five answers are correct.

| Question | Your answer | Result |
|---|---|---|
| Q1 – Purpose of PKI | B |  |
| Q2 – CA responsibility | B |  |
| Q3 – Protecting Root CA | B |  |
| Q4 – Chain of Trust | C |  |
| Q5 – Vault Intermediate CA | A |  |

### Three important concepts to retain

1. **PKI** provides the framework for issuing and trusting digital certificates.
2. **Root CA and Intermediate CA** form a hierarchy that protects the most sensitive CA private key.
3. **Chain of Trust** allows a system to verify a server certificate through intermediate certificates up to a trusted Root CA.

  **Chapter 1 progress**

    Lessons completed
    **10 / 12**

  2 lessons remaining
  - **Completed** 1.10 – PKI Fundamentals
  - **Next** 1.11 – Digital Certificates: Anatomy and Components
  - **Pending** 1.12 – Cryptographic Algorithms and Key Sizes

Next, we'll examine an actual digital certificate and understand what information it contains, including Subject, Issuer, SAN, Validity, Public Key, Key Usage and Extended Key Usage.

No commands to execute yet; we'll do the practical certificate inspection in Chapter 3.

---

## Lesson 1.11 – Digital Certificates: Anatomy and Components

In the previous lesson, we learned that a Certificate Authority issues digital certificates and that systems use a Chain of Trust to verify them.

Now let's understand something important:

**What exactly is inside a digital certificate?**

Imagine your Nginx server is hosting an application:

`https://app.company.com`

When a browser connects to this server, Nginx presents a digital certificate.

That certificate contains information that helps the browser establish:

- Which identity the certificate represents.
- Which CA issued it.
- Which public key belongs to that identity.
- How long the certificate is valid.
- What the certificate is permitted to be used for.

Let's examine its components.

### 1. What does a digital certificate look like?

A digital certificate generally follows the X.509 standard.

X.509 defines the structure and fields used in certificates.

You don't need to memorise the complete X.509 specification. We will focus on the fields you will encounter when managing certificates in OpenSSL and Vault.

  **Simplified X.509 certificate**

      Version
      **X.509 v3**

      Serial Number
      **123456789**

      Signature Algorithm
      **SHA256 with RSA**

    ISSUER
    **CN=Company Intermediate CA**

    SUBJECT
    **CN=app.company.com**

    VALIDITY
    - Not Before: 01 Jan 2026
    - Not After: 01 Jan 2027

    SUBJECT PUBLIC KEY INFO
    - Algorithm: RSA
    - Key Size: 2048 bits

    EXTENSIONS
    - Subject Alternative Name
    - Key Usage
    - Extended Key Usage
    - Basic Constraints

    CA DIGITAL SIGNATURE
    Signature created by the issuing CA using its private key.

  This is an illustrative certificate, not a real certificate.

Let's understand each component.

### 2. Subject – Who does this certificate belong to?

The Subject identifies the entity represented by the certificate.

For example:

`CN=app.company.com`

Here:

- CN stands for Common Name.
- `app.company.com` is the common name in this example.

Historically, the Common Name was commonly used to identify a server's hostname.

However, modern TLS hostname verification relies on the **Subject Alternative Name (SAN)** extension.

This distinction is important.

### 3. Subject Alternative Name (SAN)

SAN specifies the identities for which the certificate is valid.

For example, suppose your application is accessible through:

- `app.company.com`
- `www.company.com`
- `api.company.com`

A certificate could contain all three names in its SAN extension.

  **Example SAN extension**

    DNS Name 1
    **app.company.com**

    DNS Name 2
    **www.company.com**

    DNS Name 3
    **api.company.com**

When a browser accesses `api.company.com`, it checks whether that hostname matches an identity in the certificate's SAN.

If the hostname is not covered, the browser will generally report a certificate name mismatch.

**Practical takeaway:** When issuing server certificates through Vault, we will need to understand how to specify DNS names and IP addresses in certificate requests and roles.

### 4. Issuer – Who issued this certificate?

The Issuer identifies the CA that signed the certificate.

For example:

`CN=Company Intermediate CA`

This tells us that the certificate was issued by the Company Intermediate CA.

Remember our previous lesson:

- Subject = identity represented by the certificate.
- Issuer = CA that issued the certificate.

For a typical server certificate, these are different.

For a self-signed Root CA certificate, the Subject and Issuer are generally the same.

### 5. Validity – When is the certificate valid?

Every certificate has two important dates:

- Not Before: The date from which the certificate is valid.
- Not After: The date until which the certificate is valid.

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
| Key size | 2048 bits |
| Public key | Included in certificate |
| Private key | Not included |

This is extremely important.

Suppose your Nginx server has a private key and a corresponding public key.

The public key is included in the certificate, while the private key must remain protected by the server.

The certificate does not contain the server's private key.

**Remember:** A certificate is not a container for both public and private keys. It contains the public key and identity information, along with the issuer's signature.

### 7. Key Usage and Extended Key Usage

These two extensions define what a certificate is allowed to be used for.

They are related, but they serve different purposes.

**Key Usage (KU)**

Specifies permitted cryptographic operations.

Examples:

- Digital Signature
- Key Encipherment
- Key Agreement
- Certificate Sign
- CRL Sign

**Extended Key Usage (EKU)**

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

- Key Usage: Digital Signature (depending on the key type and configuration).
- Extended Key Usage: TLS Web Server Authentication.

A client certificate used for mutual TLS might include TLS Web Client Authentication.

This matters because a certificate issued for one purpose should not automatically be treated as suitable for another.

### 8. Basic Constraints – Is this certificate a CA?

This is especially important for our Vault CA project.

The Basic Constraints extension indicates whether a certificate belongs to a CA.

It commonly contains:

- `CA:TRUE` – This certificate can represent a CA.
- `CA:FALSE` – This certificate is not a CA certificate.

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

Finally, every signed X.509 certificate contains a digital signature.

The issuing CA creates this signature using its private key.

When a client receives the certificate, it can verify the signature using the CA's public key.

This helps establish that:

- The certificate was signed by the corresponding CA private key.
- The signed certificate contents have not been modified.

The signature alone does not establish that the CA is trusted. The client must also build a valid chain to a trusted CA and perform the other required certificate checks.

---

## 10. Putting everything together

Let's revisit our Nginx server.

`https://app.company.com`

  **What the browser checks**



      **Subject / SAN**

      Does the certificate identify `app.company.com`?


      **Validity**

      Is the certificate currently within its validity period?


      **Issuer / Chain**

      Can the browser verify the issuing CA and build a chain to a trusted Root CA?


      **Public Key and Signature**

      Does the certificate's signature verify, and can the server prove possession of the corresponding private key during TLS?


      **Key Usage / EKU**

      Is the certificate appropriate for server authentication?



These checks work together to establish whether the certificate is acceptable for the intended TLS connection.

## 11. Why these fields matter when using Vault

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

---

## Knowledge Check – Lesson 1.11

Please answer these six questions. We will evaluate them before moving to the final lesson of Chapter 1.

**Q1.** Which certificate field is most important for modern TLS hostname verification?

- **A.** Issuer

- **B.** Subject Alternative Name

- **C.** Serial Number

- **D.** Signature Algorithm

**Q2.** What does the Issuer field identify?

- **A.** The server hosting the application.

- **B.** The public key owner.

- **C.** The CA that issued the certificate.

- **D.** The certificate's expiry date.

**Q3.** Does a server certificate contain the server's private key?

- **A.** Yes.

- **B.** No, it contains the public key.

**Q4.** What does `CA:TRUE` indicate in Basic Constraints?

- **A.** The certificate belongs to a CA.

- **B.** The certificate belongs to a web server.

- **C.** The certificate has expired.

- **D.** The certificate supports AES encryption.

**Q5.** What is the difference between Key Usage and Extended Key Usage?

- **A.** They are exactly the same.

- **B.** Key Usage specifies cryptographic operations; EKU specifies intended purposes.

- **C.** Key Usage specifies expiry; EKU specifies the issuer.

- **D.** Key Usage identifies the server; EKU identifies the CA.

**Q6.** Your certificate contains `app.company.com` in its SAN, but you access the server using `api.company.com`, which is not listed. What is the likely result?

- **A.** The browser automatically accepts it.

- **B.** The browser reports a hostname mismatch.

- **C.** The CA automatically renews the certificate.

- **D.** The certificate becomes a Root CA.

Take your time. No OpenSSL commands are required for this lesson.

---

If you want, I can:

- Explain certificate components in detail
- Walk through example certificate inspection
- Discuss importance of SAN vs CN

---

**6/6 – All correct!**

Excellent work! You've understood all six concepts correctly.

| Question | Your answer | Result |
|---|---|---|
| Q1 – SAN | B |  |
| Q2 – Issuer | B |  |
| Q3 – Private key in certificate | B |  |
| Q4 – Basic Constraints | A |  |
| Q5 – KU vs EKU | B |  |
| Q6 – Hostname mismatch | B |  |

One small correction to your understanding of Q3: your answer is correct because a certificate contains the **public key**, not the corresponding private key.

### Important concepts to remember

Before we move on, retain these distinctions:

| Field | What it tells us |
|---|---|
| Subject | Whose identity the certificate represents |
| Issuer | Who issued the certificate |
| SAN | Which DNS names/IP addresses the certificate covers |
| Validity | When the certificate can be used |
| KU | Permitted cryptographic operations |
| EKU | Intended certificate purpose |
| Basic Constraints | Whether it is a CA certificate |
| Digital Signature | Allows verification of the signed certificate contents |

### Chapter 1 progress

**10 of 12 lessons completed**
- **Completed** 1.10 – PKI Fundamentals
- **Completed** 1.11 – Digital Certificates
- **Next** 1.12 – Cryptographic Algorithms and Key Sizes

## Next: Lesson 1.12 – Cryptographic Algorithms and Key Sizes

We'll cover:

1. RSA – what it is and where it is used.
2. ECC – why modern systems increasingly use elliptic-curve cryptography.
3. ECDSA – digital signatures.
4. ECDH – key agreement.
5. AES – symmetric encryption.
6. SHA-256 and SHA-384 – hashing algorithms.
7. Which algorithms and key sizes are commonly used in modern TLS and CA deployments.

We'll also discuss which algorithms to choose when building your Vault CA.

No mathematics or commands to execute. Just practical understanding and decision-making.

**Ready to begin the final lesson of Chapter 1?**

---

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

**1. Symmetric encryption**

**AES** **ChaCha20**
**2. Asymmetric cryptography**

**RSA** **ECC**
**3. Hashing**

**SHA-256** **SHA-384**
**4. Digital signatures**

**RSA-PSS** **ECDSA** **Ed25519**

An important clarification: RSA and ECC are families of asymmetric cryptography, while ECDSA and Ed25519 are signature algorithms, and ECDH is a key-agreement algorithm.

### 2. RSA – Rivest–Shamir–Adleman

**RSA**

One of the oldest and most widely deployed public-key cryptographic algorithms.

RSA uses two mathematically related keys:

- Public key
- Private key

RSA supports encryption and digital signatures, although modern TLS uses RSA primarily for signatures rather than key transport.

Common RSA key sizes:

| Key size | General assessment |
|---|---|
| 1024 bits | Insecure for modern use |
| 2048 bits | Common modern minimum |
| 3072 bits | Stronger security margin |
| 4096 bits | Higher computational cost |

For our Vault CA project, RSA 2048 or 3072 would be reasonable candidates, depending on compatibility and security requirements.

**Important:** A 4096-bit RSA key is not automatically the best choice. Larger keys increase computational cost and can affect performance.

### 3. ECC – Elliptic Curve Cryptography

**ECC**

A family of public-key cryptographic techniques that can provide comparable security to RSA using much smaller keys.

Consider this comparison:

| RSA | ECC |
|---|---|
| RSA 2048 | ECC 224-bit class |
| RSA 3072 | ECC 256-bit class |
| RSA 7680 | ECC 384-bit class |
| RSA 15360 | ECC 521-bit class |

These are approximate security-strength comparisons, not exact equivalences.

Why is ECC popular?

- Smaller keys.
- Smaller signatures in many implementations.
- Efficient cryptographic operations.
- Widely supported in modern TLS environments.

Two important ECC algorithms are:

**ECDSA – Elliptic Curve Digital Signature Algorithm**

Used for digital signatures.

For example:
- CA signs a certificate using its private key.
- Client verifies the signature using the CA's public key.

**ECDH – Elliptic Curve Diffie-Hellman**

Used for key agreement.

Two parties establish a shared secret over an insecure network without directly transmitting that secret.

In TLS 1.3, ephemeral ECDH (commonly ECDHE) is widely used to establish session keys.

Remember:

- ECDSA = signing.
- ECDH = establishing a shared secret.

They are not interchangeable.

### 4. AES – Advanced Encryption Standard

**AES**

A symmetric encryption algorithm used to protect data.

AES uses the same secret key for encryption and decryption.

Three common key sizes:

| AES variant | Key size |
|---|---:|
| AES-128 | 128 bits |
| AES-192 | 192 bits |
| AES-256 | 256 bits |

All three are considered secure for appropriately implemented modern cryptographic applications.

Where is AES used?

- Disk encryption.
- Database encryption.
- File encryption.
- TLS application-data encryption.
- Protecting stored secrets.

In TLS 1.3, common cipher suites include:

- TLS_AES_128_GCM_SHA256
- TLS_AES_256_GCM_SHA384

You don't need to memorise these names yet.

Just understand that AES protects the actual communication data after the TLS handshake establishes the required session keys.

### 5. SHA-256 and SHA-384 – Hashing algorithms

**SHA-2**

A family of cryptographic hash functions.

Important variants:

| Algorithm | Output size |
|---|---:|
| SHA-256 | 256 bits |
| SHA-384 | 384 bits |
| SHA-512 | 512 bits |

Remember our earlier lesson:

SHA-256 generates a fixed-length digest regardless of input size.

For example:

- Input: `Hello`
- Output: A 256-bit hash.
- Displayed in hexadecimal: 64 characters.

Where are hashing algorithms used?

- Digital signatures.
- Certificate fingerprints.
- Integrity verification.
- TLS cipher suites.
- Cryptographic protocols.

One important distinction: SHA-256 is not encryption. It cannot be decrypted.

### 6. Digital signature algorithms

Let's bring together some of the algorithms we've discussed.

| Algorithm | Purpose | Common use |
|---|---|---|
| RSA | Encryption and signatures | RSA-based CA signatures |
| ECDSA | Digital signatures | CA and server certificates |
| Ed25519 | Digital signatures | Modern signing applications |
| RSA-PSS | RSA digital signatures | Modern RSA signature schemes |
| ECDH | Key agreement | TLS session establishment |

For our CA project, the most important signing algorithms will be RSA and ECDSA.

A note about Ed25519: it is a modern signature algorithm, but its support in X.509 certificate ecosystems and PKI tooling can differ from RSA and ECDSA. We will consider compatibility before choosing it.

### 7. What should we choose for our Vault CA?

Now let's apply this knowledge.

Suppose you're building an internal CA for:

- Kubernetes clusters.
- Nginx servers.
- Internal APIs.
- Application-to-application TLS.
- Mutual TLS authentication.

Here is a reasonable starting point for evaluating your options:

| Component | Candidate | Reason |
|---|---|---|
| Root CA | RSA 4096 | Strong compatibility and long-term trust anchor |
| Intermediate CA | RSA 3072 or ECDSA P-256 | Security and operational flexibility |
| Server certificates | RSA 2048/3072 or ECDSA P-256 | Broad TLS compatibility |
| TLS data encryption | AES-128-GCM or AES-256-GCM | Efficient authenticated encryption |
| Hashing | SHA-256 or SHA-384 | Widely supported |

These are candidate choices, not a final design. We should confirm compatibility with your Vault version, OpenSSL version, Kubernetes components, clients and applications before selecting the algorithms.

**My recommendation for the initial learning lab:** Start with RSA 2048 for the Root CA, Intermediate CA and server certificates. This keeps the first implementation relatively straightforward and compatible with common tooling. We can later build an ECC-based CA to understand the differences.

I'm deliberately not introducing too many algorithm combinations at this stage.

### 8. One important concept: Algorithm vs Key Size

These terms are often confused.

Consider:

`RSA 2048`

- RSA = algorithm.
- 2048 = key size in bits.

Similarly:

`AES-256`

- AES = algorithm.
- 256 = key size in bits.

And:

`SHA-256`

- SHA = hash family.
- 256 = digest output size in bits.

Notice that SHA-256 does not have a 256-bit encryption key. It produces a 256-bit hash.

This distinction is important when reading certificate details and cryptographic configuration.

---

## Lesson 1.12 – Knowledge Check

This is the final assessment for Chapter 1.

Please answer these eight questions. Take your time.

**Q1.** Which algorithm is commonly used for symmetric encryption?

- **A.** RSA

- **B.** AES

- **C.** ECDSA

- **D.** SHA-256

**Q2.** Which algorithm is used for digital signatures?

- **A.** AES

- **B.** SHA-256

- **C.** ECDSA

- **D.** ECDH

**Q3.** What is the primary purpose of ECDH?

- **A.** Encrypting files.

- **B.** Generating hashes.

- **C.** Establishing a shared secret between two parties.

- **D.** Signing certificates.

**Q4.** Which statement about RSA 2048 is correct?

- **A.** RSA is the algorithm and 2048 is the key size.

- **B.** RSA is the hash function and 2048 is the digest size.

- **C.** RSA is symmetric encryption.

- **D.** RSA 2048 means AES encryption with a 2048-bit key.

**Q5.** What is the output size of SHA-256?

- **A.** 128 bits.

- **B.** 2048 bits.

- **C.** 256 bits.

- **D.** 512 bits.

**Q6.** Which algorithm is typically used to encrypt application data in a TLS connection?

- **A.** RSA.

- **B.** AES.

- **C.** ECDSA.

- **D.** SHA-256.

**Q7.** What is the primary advantage of ECC compared with RSA?

- **A.** ECC does not require public/private keys.

- **B.** ECC provides comparable security with significantly smaller keys.

- **C.** ECC is a symmetric encryption algorithm.

- **D.** ECC replaces hashing.

**Q8.** In our proposed Vault CA implementation, which algorithm would be a reasonable starting choice for learning and initial compatibility?

- **A.** RSA 2048.

- **B.** SHA-256 as the CA key.

- **C.** AES-256 as the CA signing algorithm.

- **D.** Base64.

---

## Chapter 1 completion

Once you pass this assessment, we'll close Chapter 1.

**Chapter 1 – Introduction to Practical Cryptography**

**12 / 12**

After this, we'll move to **Chapter 2 – TLS and SSL in Practice**, where we'll understand what actually happens when a browser, Nginx server or Kubernetes application establishes a secure TLS connection.

No commands to execute for this lesson. We'll save the practical work for the OpenSSL chapters.

---

**8/8 – Perfect score!**

Excellent! All eight answers are correct. You've successfully completed the final assessment for Chapter 1.

## Assessment results

| Question | Your answer | Result |
|---|---|---|
| Q1 – Symmetric encryption | B – AES |  |
| Q2 – Digital signatures | C – ECDSA |  |
| Q3 – Key agreement | C – ECDH |  |
| Q4 – RSA 2048 | A – Algorithm + key size |  |
| Q5 – SHA-256 output | C – 256 bits |  |
| Q6 – TLS data encryption | B – AES |  |
| Q7 – ECC advantage | B – Smaller keys |  |
| Q8 – Initial Vault CA choice | A – RSA 2048 |  |

## Chapter 1 – Completed!

**Completed**
**What you've learned**
- Cryptography fundamentals
- Symmetric and asymmetric cryptography
- Hashing, encryption and encoding
- Digital signatures
- PKI and Certificate Authorities
- Root CA, Intermediate CA and Chain of Trust
- X.509 certificate structure
- SAN, KU, EKU and Basic Constraints
- RSA, ECC, AES, SHA-256 and ECDH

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

**Practical approach:** We'll initially understand the concepts without commands. Later, in Chapter 3, we'll use OpenSSL to inspect certificates, generate keys, create CSRs, sign certificates and verify certificate chains.

One important goal of Chapter 2 is that you'll be able to explain exactly what happens when your Nginx server presents a certificate to a browser, and how both sides establish a secure connection.

We can begin Chapter 2 whenever you're ready.

---

If you want, I can:

- Start Chapter 2 Lesson 2.1 on SSL/TLS basics
- Explain TLS handshake step by step
- Discuss practical TLS use in Nginx and Kubernetes
