# 🖥️ Module 02: Securing Systems

This module documents my core notes, threat evaluations, and defensive architecture principles derived from Lecture 2 of Harvard University's CS50 Cybersecurity curriculum. The engineering focus extends last module's cryptography to protect systems connected over networks, operating on the principle that security is never perfect and the goal is to make an attack costly enough that the adversary gives up.

---

## 📡 Wireless Network Security
*   **Wi-Fi States:** Networks are either unsecured or secured. The padlock indicator signals an encrypted connection.
*   **WPA (Wi-Fi Protected Access):** The encryption technology securing wireless links. The latest version should always be deployed.
*   **Scope Limitation:** Encryption only covers the path between the client device and the **access point** (the router or wall unit). Beyond that point, data travels across the standard internet.
*   **Takeaway:** Wi-Fi encryption alone is insufficient to protect traffic end to end.

---

## 🌐 HTTP vs. HTTPS & Traffic Interception

### 🔓 HTTP & the Machine-in-the-Middle
*   **HTTP:** The language browsers and servers use to communicate. It is **unencrypted** plaintext.
*   **Threat Model Cast:** **Alice** is the user, **Bob** is the web server, and **Eve** is the eavesdropper positioned as a **Machine-in-the-Middle (MITM)**.
*   **Mechanic:** Eve can read traffic and also modify it, for example by injecting ads or malicious HTML into downloaded pages. Coffee shops, hotels, and ISPs have been known to inject ads this way.
*   **Risk Profile:** A machine in the middle is usually undetectable. Encryption is the remediation.

### 📦 Packet Sniffing
*   **Packet Model:** A packet is an envelope: the message sits inside and the address sits outside.
*   **Mechanic:** Packet sniffing inspects the contents of packets. Unencrypted packets are readable by anyone in range.
*   **Leakage Examples:** Search queries, plus credit card numbers, names, and addresses submitted during checkout over HTTP.
*   **Attacker Position:** The adversary does not need to be on the same Wi-Fi network. A nearby antenna can capture wireless packets, especially on unencrypted networks, and IP addresses are visible in transit without prior knowledge of the target.

---

## 🍪 Cookies & Session Hijacking
*   **Cookie:** A token comparable to a hand stamp at an amusement park. After login, the server issues `Set-Cookie: session=1234abcd`, and the browser returns `Cookie: session=1234abcd` with every request so the server recognizes the user.
*   **Session:** The server's ability to remember who a user is, similar to a persistent shopping cart.
*   **Session Hijacking:** Over HTTP, an attacker can observe and copy the cookie, then impersonate the user. The site treats the attacker as the logged-in victim.
*   **Remediation:** HTTPS, which encrypts cookies in transit.
*   **Super Cookies:** Identifiers injected by ISPs or mobile carriers (AT&T and Verizon have done this). They cannot be blocked in the browser and require opting out with the provider. HTTPS helps because carriers cannot inject into encrypted traffic.

---

## 🔏 HTTPS, TLS & Certificate Trust
*   **TLS:** The modern successor to SSL and the protocol underlying HTTPS. Browsers should use TLS.
*   **Foundation:** Public-key cryptography from the previous module lets two parties communicate securely without sharing a secret in advance.
*   **Digital Certificate (X.509):** A public key signed by a third party. It contains the website name, validity period, and the public key.
*   **Certificate Authorities (CAs):** Companies that sign certificates. Browser vendors (Apple, Google, Microsoft, Mozilla) maintain trusted CA lists, so trust flows by transitivity: users trust the browser vendor, which trusts the CA.
*   **Certificate Validation Flow:**
    1.  The browser downloads the certificate.
    2.  It computes a **hash** of the certificate.
    3.  It decrypts the signature using the CA's public key.
    4. If both hashes match, the certificate was genuinely signed by that CA.

---

## 🎭 SSL Stripping & Lookalike Domains
*   **Core Problem:** The mathematics is sound, but **humans are the weak point**.
*   **Attack Window:** Typing only `example.com` may cause the browser to attempt HTTP first. That initial request gives an attacker an opening.
*   **Mechanic:** Eve answers with a redirect (status code **307**) to a fake HTTPS site such as `exampl1e.com` (a numeral 1 in place of an L). The padlock appears, but the site belongs to Eve. This is a **phishing** attack.
*   **User Defense:** Manually type `https://` every time. Tedious but the safest option.
*   **Site Owner Defense: HSTS (HTTP Strict Transport Security):**
    *   The server sends a header instructing browsers to always use HTTPS for a defined period (`max-age`, in seconds, commonly one year).
    *   `includeSubDomains` extends coverage to hosts such as `www.example.com`.
    *   After the first visit, the browser enforces HTTPS automatically.
    *   `preload` embeds the domain in browsers such as Chrome, protecting even the very first visit.
*   **Why Lookalikes Persist:** Many registrars and hundreds of top-level domains exist, and not all vet registrations well. An attacker may reach tens or hundreds of victims before takedown.

---

## 🚇 VPN (Virtual Private Network)
*   **Mechanism:** Encrypts **all** traffic between the device and the VPN server, unlike HTTPS, which protects only web traffic.
*   **Enterprise Use:** Allows employees to securely reach internal email, files, and services.
*   **Side Effect:** Websites see the VPN server's IP address rather than the user's, which is why VPNs can make a user appear to be in another country.
*   **Trade-off Risk:** A VPN secures data but does not fully protect privacy. The VPN provider knows where traffic originates and can be legally compelled to share it.
*   **Contrast:** **Tor** bounces traffic across many servers to conceal identity, and is covered in the final lecture.

---

## 💻 SSH (Secure Shell)
*   **Mechanism:** Opens an encrypted connection to a **remote computer** and executes commands on it. Everything typed is encrypted.
*   **Lecture Example:** Running `date` locally, then `ssh stanford.edu` and running `date` again, returns the remote server's time.
*   **Usage:** Standard tooling for system administrators and programmers.
*   **Note:** The `$` in a terminal is the shell prompt, not a currency symbol.

---

## 🚪 Ports & Port Scanning

### 🔢 Ports
*   **Mechanism:** The outside of a packet carries an IP address and a **port number**, which tells the receiving system which **service** should handle the packet.
*   **Common Ports:** **80** for HTTP, **443** for HTTPS, **22** for SSH.
*   **Note:** A computer may listen on no ports or on several.

### 🔍 Port Scanning
*   **Mechanic:** Attempts every port (roughly 0 to 65,000) to find open services, like knocking on every door.
*   **Security Through Obscurity:** Moving a service to a random port does not work because scanning is trivial.
*   **Defense:** Any open service must be protected with encryption and authentication.

---

## 🕵️ Penetration Testing
*   **Mechanism:** A pen tester is paid to **attempt to break into** a system to discover weaknesses. Techniques include port scanning, password brute-forcing, and social engineering.
*   **Ethical Hacking:** Findings are reported only to the system owner so weaknesses can be fixed first.
*   **Team Roles:** The **red team** attacks and the **blue team** defends.

---

## 🧱 Firewalls & Proxies

### 🔥 Firewalls
*   **Mechanism:** Software positioned between a device and the outside network that decides which traffic may enter or leave. The name comes from physical fire walls in buildings.
*   **Filtering Methods:**
    *   **IP Address:** For example, blocking social media IPs on a home network.
    *   **Port Number:** For example, blocking everything except port 22 for SSH.
    *   **Deep Packet Inspection:** Opens packets and reads the content, enabling blocking by domain name, email monitoring, and malware checks.
*   **Limitation:** Firewalls are not perfect. A phone on mobile data can bypass a home firewall.

### 🪞 Proxies
*   **Mechanism:** A server or software that sits in the middle **on purpose**, functioning like a machine-in-the-middle attack by design. It can allow, drop, or log traffic.
*   **Managed Devices:** On company or school laptops, installed software may monitor all activity. Administrators can install their **own CA certificate**, letting the proxy impersonate sites such as gmail.com while the browser still trusts it. Untrusted or unmanaged control of a device means its traffic cannot be trusted.
*   **URL Rewriting:** Organizations rewrite email links to a form such as `https://company.com?url=gmail.com`, enabling click logging and blocking of known phishing sites. The trade-off is that they see every link clicked.
*   **VPN Caveat:** If the organization installed software on the computer, a VPN does not help because everything is already observable.

---

## 🦠 Malware & Denial of Service

*   **Malware:** Software written to cause harm. Software can do anything, so the only difference between malware and a legitimate word processor is intent. Modern systems, especially iOS, **sandbox** apps and require explicit permission for the camera, microphone, and network.
*   **Virus:** Attaches to a host file and requires human action (opening a file, clicking an attachment) to infect a system.
*   **Worm:** Spreads from computer to computer **autonomously**. It can port scan, locate open and unprotected ports, and jump to the next machine.
*   **Botnet:** A network of infected machines that quietly await commands. Attackers prefer not to destroy infected hosts because they are more valuable running unnoticed.
*   **DoS (Denial of Service):** Floods a server with fake requests so legitimate users cannot reach it. A single machine usually cannot overwhelm a large server.
*   **DDoS (Distributed DoS):** A botnet attacks in coordination. It is hard to block because traffic arrives from thousands of IPs, and many users share one public IP, so blocking it would also cut off innocent users.

---

## 🛡️ Defensive Architecture
*   **Antivirus Software:** Removes known viruses and worms, but only recognizes *known* threats.
*   **Automatic Updates:** Patch known security holes so systems are not exposed to old mistakes. Updates roll out gradually to small groups of users in case they cause problems.
*   **Zero-Day Attack:** A brand-new attack unknown to defenders. Antivirus and updates cannot stop it in time.
*   **Layered Defense:** Antivirus, updates, strong passwords, firewalls, HTTPS, and more. An attacker must defeat every layer.

---

## 📊 Systems Security Terminology Matrix

| Term | Meaning |
| :--- | :--- |
| **WPA** | Wi-Fi encryption |
| **HTTP** | Unencrypted web protocol |
| **HTTPS / TLS** | Encrypted web traffic |
| **MITM** | Attacker positioned in the middle |
| **Packet Sniffing** | Reading packets in transit |
| **Session Hijacking** | Stealing a cookie to act as the user |
| **CA** | Company that signs certificates |
| **SSL Stripping** | Tricking users away from real HTTPS |
| **HSTS** | Server instructs browsers to always use HTTPS |
| **VPN** | Encrypts all traffic to one server |
| **SSH** | Encrypted remote command line |
| **Port Scanning** | Checking every port for open services |
| **Pen Testing** | Legal, paid hacking to find holes |
| **Firewall** | Blocks traffic by IP, port, or content |
| **Proxy** | Server in the middle, on purpose |
| **Virus / Worm** | Needs a human / spreads on its own |
| **Botnet / DDoS** | Many infected machines attacking together |
| **Zero-Day** | Attack nobody has seen before |

---

## 🎯 Verification & Assignment Status
*   **Status:** In progress. Update this section once the quiz and assignment are submitted via the online academic management portal.
*   **Academic Integrity Note:** Complete score evaluations are tracked locally via the student dashboard; structural form prompts and question sheets are omitted to comply with course distribution guidelines.
