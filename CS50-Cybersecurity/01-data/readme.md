# 💾 Module 01: Securing Data

This module documents my core notes, threat evaluations, and cryptographic principles derived from Lecture 1 of Harvard University's CS50 Cybersecurity curriculum. The engineering focus is centered on protecting data at rest and in transit, operating under the assumption that a breach will eventually occur and that the goal is to minimize the resulting damage.

---

## 🔑 Credential Storage & Hashing Foundations
Servers must retain something to validate a password later. Storing passwords as plaintext means a single database compromise exposes every user credential, which immediately enables credential stuffing across unrelated platforms.

*   **Hashing:** A one-way function that converts an input (such as a password) into a fixed-length, random-looking output string. The server stores only the hash and discards the original password.
*   **Registration Flow:** Hash the submitted password, store the hash, discard the plaintext.
*   **Login Flow:** Hash the typed password with the same function and compare the result against the stored hash.
*   **One-Way Property:** Hashes can be compared but never reversed into the original password.
*   **Collisions:** Infinite possible inputs map onto a finite set of outputs, so a hash cannot conclusively identify its source input.
*   **Security Boundary:** Hashing raises the attacker's cost (time, money, effort) but does not make a system fully secure. If the password is intercepted before it is hashed, hashing provides no protection.

---

## ⚔️ Attacks Against Hashed Credentials

### 1. Dictionary Attacks
*   **Mechanic:** Adversaries hash every entry from a wordlist and compare the results against stolen hashes.
*   **Risk Profile:** Highly effective against common, human-chosen passwords.

### 2. Brute-Force Attacks
*   **Mechanic:** Tooling hashes every possible combination in sequence (`0000`, `0001`, ... `AAAA`) and compares each result against the stolen hashes.
*   **Risk Profile:** Practical only against short or low-entropy secrets; against modern long hashes, the keyspace makes exhaustion effectively impossible unless the password itself is weak.

### 3. Rainbow Tables
*   **Mechanic:** Attackers pre-compute hashes for enormous password lists and store them, reducing the attack to a lookup operation.
*   **Risk Profile:** Trades storage for speed. Requires heavy storage for strong hash functions.

---

## 🧂 Salting
*   **Problem:** Identical passwords produce identical hashes, which reveals password reuse across users and makes common passwords (e.g., `1234`) trivially visible in a leaked database.
*   **Mechanism:** A small random value (the **salt**) is combined with the password before hashing, so the same password yields different hashes per user. The server generates a distinct salt automatically for each user.
*   **Salt Handling:** A salt is not a secret. It is stored as the leading characters of the hash string, and at login the server reads it back, hashes the typed password with it, and compares.
*   **Benefit:** Defeats pre-computed rainbow tables and hides duplicate passwords. With millions of users, salts can repeat, but the goal is lowering attack success odds rather than guaranteeing uniqueness.

### 🏗️ Modern Hashing in Practice
*   **Algorithms:** Modern hash functions (SHA-2, SHA-3) produce far longer outputs with many more bits, making brute-force infeasible against strong passwords.
*   **Hash Identification:** The segment between the leading `$` characters in a stored hash identifies which hash function was used.
*   **Red Flag:** A site that emails the actual password after a "Forgot password" request can read and stores it insecurely. Stop using it and rotate the password anywhere it was reused.
*   **NIST Guidance:** Passwords should be salted and hashed with a suitable one-way function so that every guess is expensive for the attacker.
*   **Breach Disclosure:** Ethically, organizations should disclose breaches. Legal obligations vary by country and industry, and companies rarely share technical details.
*   **Engineering Rule:** Never invent custom cryptography. Use standard, well-tested libraries that experts have scrutinized for years.

---

## 🔐 Cryptography Fundamentals
Cryptography is the practice and study of securing data both **in transit** and **at rest**.

### 📖 Codes vs. Ciphers
*   **Code:** Replaces whole words or phrases using a code book. Clumsy, and if the book is stolen, all traffic is exposed.
*   **Cipher:** An algorithm operating on individual letters or bits. Repeatable and scalable (examples: the Little Orphan Annie decoder pin, the WWII Enigma machine).

### 🧾 Core Terminology
*   **Plaintext:** The original, readable message.
*   **Ciphertext:** The scrambled output.
*   **Encrypt / Encipher:** Plaintext to ciphertext. **Decrypt / Decipher:** Ciphertext back to plaintext.
*   **Encode / Decode:** Terms that apply to codes, not ciphers.
*   **Key:** The secret value that customizes a cipher, fundamentally just a very large number (a sequence of 0s and 1s).
*   **Design Principle:** Keep the key secret, not the algorithm. Algorithms should be public and thoroughly tested.

---

## 🗝️ Secret-Key (Symmetric) Encryption
*   **Mechanism:** The sender and receiver use the same key to encrypt and decrypt.
*   **Caesar Cipher:** Shifts each letter by the key value (key 1: `A→B`, key 13: `A→N`). Decryption shifts back. A key of 26 returns the original letter.
*   **ROT13:** A Caesar shift of 13, historically used to hide movie spoilers. Not a security control.
*   **Weakness of Caesar:** Trivially broken by brute-forcing keys 1 to 25.
*   **Real-World Algorithms:** AES and Triple DES, which use large keys that are hard to guess.
*   **Key Generation:** Keys are typically computer-generated random numbers rather than words, though words can be mapped to numbers (e.g., `A = 65` in ASCII).
*   **Hashing vs. Encryption:** Hashing is one-way and discards information; encryption is two-way and reversible with the key.
*   **Trade-off Risk (Key Distribution):** How do two parties who have never communicated, such as a user and Amazon or Gmail, share a secret key safely? A secure channel is required to set up a secure channel.

---

## 🔓 Public-Key (Asymmetric) Encryption
*   **Mechanism:** Every party holds two mathematically linked keys. The **public key** is shared freely; the **private key** is never shared. Data encrypted with a public key can only be decrypted by the matching private key.
*   **Flow:** To send a secret, encrypt with the recipient's public key; the recipient decrypts with their private key.
*   **Benefit:** Solves the key distribution problem because no shared secret is needed in advance.
*   **Algorithms:** RSA (most widely known), Diffie-Hellman, MQV.
*   **RSA Concept:** Two very large primes `p` and `q` are multiplied to produce `n`. Recovering `p` and `q` from `n` is computationally infeasible. Encryption and decryption use modular arithmetic (remainders).

### 🤝 Key Exchange (Diffie-Hellman)
*   **Mechanism:** Two parties derive the same shared secret without ever transmitting it. Each keeps a private number and sends a derived public value; each combines the other's public value with their own private number to reach the identical secret.
*   **Benefit:** An eavesdropper sees only the public values and cannot compute the secret.
*   **Usage:** The resulting shared secret then keys a fast symmetric cipher such as AES.

---

## ✍️ Digital Signatures
Digital signatures prove who sent or approved a message or document and confirm it was not altered.

*   **Signing Flow:**
    1.  Hash the document to produce a short, fixed-size value.
    2.  Encrypt that hash with the signer's **private key**. The result is the signature.
    3.  Send the document together with the signature.
*   **Verification Flow:**
    1.  The recipient hashes the received document.
    2.  The recipient decrypts the signature with the signer's **public key**.
    3.  If both hashes match, only the key holder could have signed it and the document is unmodified.
*   **Key Usage:** The reverse of public-key encryption: the private key locks (signs) and the public key checks (verifies).
*   **Benefit:** Stronger than handwritten signatures, which can be copied or traced. Forgery is unrealistic unless the private key is stolen.
*   **Key-to-Identity Binding:** Public keys are tied to people through trusted registries or by publishing them on a personal website, email footer, or LinkedIn. This is a matter of trust, not an IP address.

---

## 🔑 Passkeys
*   **Mechanism:** A passwordless authentication method built on the WebAuthn web standard.
*   **Registration Flow:**
    1.  The device requests a fingerprint, face scan, or PIN.
    2.  It generates a public/private key pair unique to that site.
    3.  The site stores the public key and username; the private key never leaves the device.
*   **Login Flow:**
    1.  The site sends a random challenge.
    2.  The device signs it with the private key.
    3.  The site verifies the signature with the stored public key and grants access on a match.
*   **Benefit:** Nothing to memorize or reuse, nothing useful to steal from the server, and a distinct key pair per site.
*   **Trade-off Risk:** Requires access to the device or a secure sync across devices, and not every site supports passkeys yet.

---

## 🌐 Encryption in Transit vs. End-to-End Encryption

### 🚚 Encryption in Transit
*   **Mechanism:** Data is encrypted while traveling between endpoints (HTTPS, where the "S" stands for secure).
*   **Limitation:** It protects each hop individually. Alice to Gmail and Gmail to Bob can both be encrypted while the provider in the middle (the "Eve" position) can still read the content. Video conferencing platforms behave similarly: the connection is encrypted, but the company can still see the content.

### 🔒 End-to-End Encryption (E2EE)
*   **Mechanism:** Only the sender and receiver can read the message. Intermediaries see only ciphertext.
*   **Examples:** iMessage and WhatsApp.
*   **Adoption Note:** Many companies avoid E2EE because they benefit from access to user data (e.g., advertising). It is a feature the service must offer, so users should prefer services that provide it.

---

## 🗑️ Data Deletion & Remanence
*   **Standard Delete:** Moving a file to the Trash or Recycle Bin, even emptying it, does not erase the data. The system only forgets where the file lives and marks the space as free.
*   **Risk Profile:** The original 0s and 1s persist until overwritten, so fragments of the file may remain.
*   **Secure Deletion:** Overwriting the old bits with all 0s, all 1s, or random data.
*   **Limitation:** Unreliable on modern storage. Worn-out regions of SSDs and USB flash drives may stop accepting overwrites.

---

## 💽 Encryption at Rest & Full-Disk Encryption
*   **Encryption at Rest:** Data is encrypted while stored on a device.
*   **Full-Disk Encryption:** The whole drive appears as random 0s and 1s until the user authenticates with a password, fingerprint, or face.
*   **Benefits:**
    *   A stolen, locked laptop yields no usable data.
    *   When a device is sold or donated, the data is effectively already securely deleted, provided the password is strong.
    *   It remains effective even when the drive is failing or worn out.
*   **Deployment Note:** Enable it during initial device setup.
*   **Trade-off Risk:** Forgetting the password or losing biometric access can mean permanent data loss. This is a direct usability vs. security balance.

---

## 🚨 Ransomware
*   **Mechanic:** Adversaries turn encryption against victims by encrypting all data on a system and demanding payment (commonly in Bitcoin) for the key.
*   **Targets:** Hospitals, cities, companies, and universities.
*   **Risk Profile:** Paying does not guarantee the decryption key will be delivered.

---

## ⚛️ Quantum Computing (Future Outlook)
*   **Concept:** Classical bits are 0 or 1, while qubits can represent both states simultaneously. Two qubits represent 4 states, three represent 8, and 32 represent roughly 4 billion states at once.
*   **Risk Profile:** Current security depends on attacks taking impractically long. Quantum computing could break today's encryption and hashing if attackers obtain it first.
*   **Mitigation:** Algorithms will need to be hardened over time. This is not an immediate concern.

---

## 📊 Cryptographic Tool Comparison Matrix

| Tool | Purpose | Reversible? | Keys |
| :--- | :--- | :--- | :--- |
| **Hashing** | Store passwords, check integrity | No | None (salt added) |
| **Symmetric Encryption** | Fast secret messaging | Yes | 1 shared key |
| **Public-Key Encryption** | Send secrets without prior sharing | Yes | Public + private |
| **Digital Signatures** | Prove who signed a document | Verify only | Private to sign, public to verify |
| **Passkeys** | Passwordless login | N/A | Public + private per site |

---

## 🧠 Key Takeaways
*   Use **salted hashes** for passwords.
*   Use **standard algorithms** and never invent custom cryptography.
*   Keep **keys secret**, not algorithms.
*   Prefer **end-to-end encryption** when available.
*   Enable **full-disk encryption** on every device.

---

## 🎯 Verification & Assignment Status
*   **Status:** Quiz and assignment successfully submitted via the online academic management portal.
*   **Academic Integrity Note:** Complete score evaluations are tracked locally via the student dashboard; structural form prompts and question sheets are omitted to comply with course distribution guidelines.
