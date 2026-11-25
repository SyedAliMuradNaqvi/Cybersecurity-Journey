# 💻 Module 03: Securing Software

This module documents my core notes, threat evaluations, and secure development principles derived from Lecture 3 of Harvard University's CS50 Cybersecurity curriculum. The engineering focus covers securing both software that is **used** and software that is **written**, anchored on one governing rule: **never trust user input**. Nearly every attack in this module succeeds because a program trusted what a user supplied.

---

## 🎣 Phishing Recap & Link Deception
*   **Phishing:** Tricking a victim into surrendering information, commonly through fake websites built to harvest usernames and passwords.
*   **Anchor Tag Mechanic:** In HTML, a link is written as `<a href="https://harvard.edu">Harvard</a>`. The user sees the visible text, but the `href` attribute controls the real destination.
*   **Deception Vector:** An attacker can decouple the two: `<a href="https://yale.edu">https://harvard.edu</a>` displays one address while routing to another, such as a spoofed site.
*   **Defense:** Hover over a link to inspect its true destination before clicking.

---

## 💉 Code Injection

### 📜 Cross-Site Scripting (XSS)
*   **Mechanic:** A website is tricked into executing malicious code that originated from user input.
*   **Example:** A search for "cat" echoes the word back on the results page. If the site copies input verbatim, an attacker could submit `<script>alert('attack')</script>` and the browser would execute it. Google blocks this, but it illustrates the attacker's approach.
*   **Risk Profile:** Reflecting user input onto a page without validation is a major vulnerability.

### 🔁 Reflected Attacks
*   **Mechanic:** The attack payload is embedded in a **link**. When the victim clicks it, their own browser submits the payload to the site, which "reflects" it back for execution.
*   **Example:** A link labeled "cats" that actually targets `google.com/search?q=<script>...</script>` (in URL-encoded form).

### 💾 Stored Attacks
*   **Mechanic:** The site **stores** the malicious code, so every visitor who loads it is attacked.
*   **Example:** An email service that accepts script content in a message without validation. Anyone who opens the email becomes a victim.

### 🧼 Character Escaping (Remediation)
*   **Mechanism:** Software escapes risky characters so they render as plain text instead of executing as code. `<script>alert('attack')</script>` becomes `&lt;script&gt;alert('attack')&lt;/script&gt;`, which the browser displays as inert text.
*   **Common Escapes:**
    *   `&lt;` for `<`
    *   `&gt;` for `>`
    *   `&amp;` for `&`
    *   `&quot;` for `"`
    *   `&apos;` for `'`

### 📋 HTTP Headers: Content-Security-Policy
*   **Mechanism:** Headers are extra instructions a server sends to the browser.
*   **Script Control:** `Content-Security-Policy: script-src https://example.com/` permits JavaScript only from separate `.js` files at that source. Inline `<script>` tags will **not** run.
*   **Style Control:** `Content-Security-Policy: style-src https://example.com/` applies the same restriction to CSS, allowing only external `.css` files.

---

## 🗃️ SQL Injection
*   **Mechanic:** SQL is the language used to retrieve data from a database. When user input is placed directly into a query, an attacker can alter the query's logic.
*   **Baseline Query:**

```sql
SELECT * FROM users WHERE username = '{username}'
```

*   **Destructive Payload:** Submitting `malan'; DELETE FROM users; --` transforms the query into the following, where `--` turns the remainder of the line into a comment and every user record is deleted:

```sql
SELECT * FROM users WHERE username = 'malan'; DELETE FROM users; --'
```

*   **Authentication Bypass:** Given a login query such as:

```sql
SELECT * FROM users WHERE username = '{username}' AND password = '{password}'
```

    entering `' OR '1'='1` as the password makes the condition **always true**, returning **all users**, including the admin.
*   **Rule:** Never trust user input. Always escape it.

### 🛡️ Prepared Statements (Remediation)
*   **Mechanism:** A ready-made, safe query structure where user input is bound to a `?` placeholder:

```sql
SELECT * FROM users WHERE username = ?
```

*   **Benefit:** The input is escaped automatically (for example, `'` becomes `''`), so the attack degrades into harmless text:

```sql
SELECT * FROM users WHERE username = 'malan''; DELETE FROM users; --'
```

---

## ⌨️ Command Injection
*   **Mechanic:** A command line interface controls a computer through text commands. Command injection occurs when an attacker gets their own command executed on the system.
*   **Risk Profile:** Dangerous whenever user input is passed straight to the command line.
*   **High-Risk Functions:** `system` and `eval`. Never pass them unchecked user input.
*   **Defense:** Consult the documentation to learn how to properly escape input.

---

## 🧰 Developer Tools & Client-Side Validation
*   **Mechanic:** Browser developer tools allow viewing and editing a page's HTML because that HTML resides on the **user's** computer.
*   **Examples:** A `disabled` checkbox can be enabled by deleting the word `disabled`. A `required` field can be made optional by deleting `required`.
*   **Risk Profile:** Client-side validation can never be trusted alone, since users can alter it.
*   **Defense (Server-Side Validation):** The server must always verify that input is valid and safe.

---

## 🎭 Cross-Site Request Forgery (CSRF)
Websites rely mainly on two HTTP methods: **GET** (retrieve information) and **POST** (send information).

### 🔗 GET-Based CSRF
*   **Mechanic:** A one-click purchase link such as `amazon.com/dp/B07XLQ2FSK` can be hidden in an image tag: `<img src="https://www.amazon.com/dp/B07XLQ2FSK">`. The browser attempts to load the "image", which fires the GET request and may complete an unwanted purchase.

### 📝 POST-Based CSRF
*   **Mechanic:** A form with a hidden field and a Buy Now button appears safe, but an attacker can clone the same form on **their own website** and add a script that submits it automatically:

```html
<script>document.forms[0].submit();</script>
```

*   **Risk Profile:** The victim merely visits the attacker's page and the purchase executes.

### 🔑 CSRF Tokens (Remediation)
*   **Mechanism:** The server generates a secret value for each user, and every request must include the correct token. The attacker's site cannot know it. Tokens are often delivered in headers.

---

## 💥 Arbitrary Code Execution (ACE)
*   **Mechanic:** Running code that was never meant to be part of the program.
*   **Buffer Overflow:** The program expects short input but receives an oversized one. The excess data spills into adjacent memory and corrupts the program.
*   **Stack Overflow:** A similar overflow that can be leveraged to insert and execute malicious code.
*   **Impact:** These attacks can be used to crack software (bypassing registration or payment) or to reverse engineer it and study how it works.

---

## 🔓 Open Source vs. Closed Source
*   **Open Source:** Code is public. Anyone can read and audit it, so many eyes can find bugs, though it remains vulnerable.
*   **Closed Source:** Code is hidden, which may make attacks harder, but fewer people can inspect it for flaws.
*   **Trade-off:** Neither model is categorically safer; the choice is a balance between transparency and obscurity.

---

## 📦 Software Supply & Provenance

### 🏪 App Stores
*   **Mechanism:** Operated by companies such as Google and Apple, which vet submitted apps for malicious behavior.
*   **Signing Chain:** Developers sign their apps and the store adds its own **digital signature**. The operating system installs only signed software.
*   **Benefit:** Installing exclusively from the app store is far safer than installing from arbitrary sources.

### 🗂️ Package Managers
*   **Mechanism:** Use signing in a similar way so that downloads from third parties can be trusted.
*   **Note:** There is no guarantee of total safety, but the bar for attackers is raised.

---

## 💰 Bug Bounty Programs
*   **Mechanism:** Programs that pay researchers to find and report vulnerabilities.
*   **Benefit:** Gives would-be attackers an incentive to be paid for disclosure rather than to exploit.

---

## 📈 Vulnerability Tracking Frameworks
*   **CVE (Common Vulnerabilities and Exposures):** A database of known vulnerabilities, each assigned a number. It reveals what attackers are doing worldwide.
*   **CVSS (Common Vulnerability Scoring System):** Rates how **severe** a vulnerability is.
*   **EPSS (Exploit Prediction Scoring System):** Estimates how **likely** a vulnerability is to be exploited, helping developers decide what to fix first.
*   **KEV (Known Exploited Vulnerabilities):** A list of vulnerabilities already used in real attacks.

---

## 📊 Software Security Terminology Matrix

| Term | Meaning |
| :--- | :--- |
| **Phishing** | Tricking users into giving information |
| **XSS** | Website runs an attacker's script from user input |
| **Reflected Attack** | Attack code in a link, bounced back to the user |
| **Stored Attack** | Malicious code saved on the site, hits everyone |
| **Character Escape** | Turns risky characters into plain text |
| **CSP** | Header limiting where scripts and styles load from |
| **SQL Injection** | Attacker's input changes the database query |
| **Prepared Statement** | Safe way to place user input in a query |
| **Command Injection** | Attacker runs commands on the system |
| **Client-Side Validation** | Browser checks, easy to bypass |
| **Server-Side Validation** | Server checks, must always be performed |
| **CSRF** | Tricking a browser into sending actions to another site |
| **CSRF Token** | Secret value proving a request is genuine |
| **ACE** | Running code that was not meant to run |
| **Buffer / Stack Overflow** | Excess input spills into memory |
| **Open Source** | Public code, many people can audit it |
| **Closed Source** | Hidden code, fewer people can audit it |
| **Bug Bounty** | Payment for reporting vulnerabilities |
| **CVE / CVSS / EPSS / KEV** | Vulnerability list / severity / likelihood / actively exploited |

---

## 🧠 Key Takeaways
*   Attackers combine phishing, code injection, reflected and stored attacks, and SQL injection.
*   Escaping, security headers, prepared statements, and server-side validation neutralize them.
*   App stores, package managers, and digital signatures help block malicious software.
*   Security professionals track vulnerabilities through CVE, CVSS, EPSS, and KEV.

---

## 🎯 Verification & Assignment Status
*   **Status:** In progress. Update this section once the quiz and assignment are submitted via the online academic management portal.
*   **Academic Integrity Note:** Complete score evaluations are tracked locally via the student dashboard; structural form prompts and question sheets are omitted to comply with course distribution guidelines.
