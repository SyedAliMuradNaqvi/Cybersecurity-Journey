# 🔐 Module 00: Securing Accounts

This module documents my core notes, threat evaluations, and security principles derived from Lecture 0 of Harvard University's CS50 Cybersecurity curriculum. The engineering focus is centered on navigating the critical trade-offs between system security risk and user usability.

---

## 👤 Identity & Access Control Foundations
To establish an active presence within any modern application or corporate system, an identity footprint must first be initialized using a unique username and private password baseline.
*   **Authentication:** The digital verification process of proving exactly who you are to a system.
*   **Authorization:** The rule-based enforcement framework that dictates what specific data or directories you have permission to access *after* your identity is authenticated.

---

## ⚔️ Password Exploitation & Vulnerability Matrix

### 1. Dictionary Attacks
*   **Mechanic:** Adversaries utilize automated software utilities to parse systematic lists of plain-language dictionary terms, common words, or known language patterns.
*   **Risk Profile:** Highly effective against simple, uncomplex human-chosen passwords, bypassing protection layers within minutes.

### 2. Brute-Force Attacks
*   **Mechanic:** Programmatic cracking tools systematically calculate and try every single possible combination of alphanumeric characters and symbols over an open authentication field.
*   **Risk Profile:** Vulnerability depends entirely on key length and rate-limiting controls. If the keyspace is shallow, computation takes seconds; if a password utilizes extensive length and character variance, a complete keyspace exhaustion could require years.

### 📜 National Institute of Standards and Technology (NIST) Controls
The **National Institute of Standards and Technology (NIST)** establishes global architectural compliance standards for digital entities. Core guidelines include mandating secrets to be at least 8 characters in length, providing native printing ASCII/Unicode compatibility to encourage passphrases up to 64 characters long, cross-referencing selections against known data-breach corpuses, and enforcing aggressive back-end rate-limiting parameters to stop automated scripts.

---

## 🤷‍♂️ Multi-Factor Authentication (MFA) & Step-Up Security
Deploying multi-factor validation layers significantly shrinks an attacker's blast radius by demanding distinct categories of authenticating identity proofs:

1.  **Knowledge Factor:** Information explicitly retained in the user's mind (e.g., standard passwords, complex passphrases, pin patterns).
2.  **Possession Factor:** Physical assets exclusively held in the user's possession (e.g., hardware security keys, local keycards, enterprise key fobs).
3.  **Inherence Factor:** Intrinsic biological markers unique to the specific user, commonly validated via biometric hardware sensors (e.g., fingerprint readers, facial scanners).

### 🕐 One-Time Passwords (OTP)
An automated security verification string that dynamically shifts, expires, and regenerates every few seconds. This mechanism ensures that an authentication vector intercepted by a third party becomes instantly useless for subsequent login attempts.

---

## 🚨 Systemic Threats & Attack Vectors

*   **SIM Swapping:** A cellular network identity theft exploit. An adversary gathers personal telemetry data on a target, fingerprints their phone carrier account, and socially engineers provider staff into mapping the target's unique SIM registration ID to a phone device controlled by the attacker. This redirects all SMS-based 2FA one-time passcodes straight to the attacker's hardware.
*   **Keylogging:** Malicious tracking software (malware) introduced onto a host OS that records every manual keystroke or interface tap. These captures are transmitted to a remote command-and-control server, compromising passwords and active OTP tokens in real-time.
*   **Credential Stuffing:** Automated payload attacks where threat actors download large public dumps of leaked usernames and passwords from a historical compromise of a distinct platform. These combinations are systematically fed into other consumer platforms under the assumption that users frequently reuse identical credentials across multiple accounts.
*   **Social Engineering:** Human-centric manipulation that relies on situational authority, context-building, or psychological pressure rather than technical exploits. (Example: Complying with an authoritative figure's prompt to write down a cleartext credential simply because the perceived environment implies safety or necessity).
*   **Phishing:** Deceptive communication (predominantly via spoofed emails) designed to mimic legitimate administrative sources like payment gateways (e.g., PayPal). Users are coerced into clicking external hyperlinks that route to pixel-perfect clone interfaces maintained by the adversary, leaking credentials the moment they attempt a login.
*   **Machine-in-the-Middle (MitM):** Network infrastructure vulnerabilities where untrusted or improperly secured devices (such as local university routers, network endpoints, or intermediate switches) capture, read, or alter corporate transit packets flowing between a client system and an external server.

---

## 🛡️ Remediation Strategies & Defensive Architecture

### 🔐 Single Sign-On (SSO)
*   **Mechanism:** Centralizes authentication management by allowing clients to securely authenticate via established, hardened third-party providers (e.g., Google or Facebook identity infrastructure).
*   **Benefit:** Reduces user friction and credential fatigue by removing the need to generate independent multi-site records. Applications inherit upstream security baselines without ever accessing or processing the raw master password string.

### 🗄️ Password Managers
*   **Mechanism:** Locally or cloud-encrypted vault storage applications configured to automatically generate, track, and populate distinct, high-entropy passwords for all service zones.
*   **Trade-off Risk:** Consolidates all authentication profiles into a single endpoint. While it mitigates credential stuffing, the user must safeguard the vault with a primary master password; losing or forgetting this single master key permanently cuts off access to all nested profiles.

### 🔑 Passkeys
*   **Mechanism:** An advanced replacement for password storage that uses device-level hardware verification. The operating platform generates random public/private asymmetric cryptographic token keys specifically bound to the application target. 
*   **Benefit:** Eradicates static text inputs entirely, authenticating the target instantly across trusted networks without exposing sensitive human-memorized parameters.

---

## 🎯 Verification & Assignment Status
*   **Status:** Successfully submitted/graded via the online academic management portal.
*   **Academic Integrity Note:** Complete score evaluations are tracked locally via the student dashboard; structural form prompts and question sheets are omitted to comply with course distribution guidelines.
