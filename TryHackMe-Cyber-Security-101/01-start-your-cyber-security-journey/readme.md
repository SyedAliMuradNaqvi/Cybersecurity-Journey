# 🚀 Module 01: Start Your Cyber Security Journey — TryHackMe (Cyber Security 101)

The opening module of TryHackMe's **Cyber Security 101** path. It introduces the offensive and defensive mindsets and gives first hands-on practice against deliberately vulnerable lab targets, using directory enumeration and URL manipulation to expose an unprotected admin page.

---

## 🗺️ Room Architecture & Navigation

| Room Code | Room | Focus & Core Technical Tenants | Status |
| :--- | :--- | :--- | :--- |
| **Room 01** | [Offensive Security Intro](#️-room-01-offensive-security-intro) | Offensive vs. defensive roles, web directory enumeration (`dirb`), HTTP status codes (`200`, `301`), URL manipulation, missing admin authentication, Broken Access Control | ✅ Completed |

*More rooms will be added to this table as the module progresses.*

---

## ⚔️ Room 01: Offensive Security Intro

| Item | Detail |
| :--- | :--- |
| **🧪 Environment** | TryHackMe OS terminal + in-lab Firefox browser |
| **🛠️ Tools Used** | `dirb`, Firefox |
| **🎯 Target** | `http://fakebank.thm` (intentionally vulnerable lab application) |
| **📅 Completed** | 1 December 2026 |

### 🧠 Task 1: Offensive vs. Defensive Security

Offensive security is about thinking like an attacker to find weaknesses before real hackers do. Defensive security is about keeping attackers out and responding when something goes wrong. I classified two employees at the same bank:

| Person | Activity | Role |
| :--- | :--- | :--- |
| **Sarah** | Tries logging in to the bank website with common passwords on a test account to see whether it accepts weak ones | 🔴 **Offensive** — probing for weaknesses |
| **Mike** | Adds a firewall rule that blocks suspicious login attempts | 🔵 **Defensive** — preventing and blocking attacks |

[![Offensive vs defensive scenario](../images/m01-r01-offensive-vs-defensive.png)](../images/m01-r01-offensive-vs-defensive.png)
*📷 [View full image](../images/m01-r01-offensive-vs-defensive.png)*

### 🏦 Task 2: Exploring the Fake Bank Application

I opened `http://fakebank.thm/` in the lab browser and reviewed the customer view: the logged-in user's account number (`8881`), a current account with a negative balance, and a credit card with approval pending. This established the starting state before any testing.

[![Fakebank customer view](../images/m01-r01-fakebank-home.png)](../images/m01-r01-fakebank-home.png)
*📷 [View full image](../images/m01-r01-fakebank-home.png)*

### 🔎 Task 3: Discovering Hidden Pages with `dirb`

Normal users only see the pages linked from the site, but a web server can host pages that are never linked anywhere. I ran a directory enumeration scan against the target:

```bash
dirb http://fakebank.thm
```

The scan found **2 pages**:

| Discovered Path | Response | Meaning |
| :--- | :--- | :--- |
| `/bank-transfer` | `CODE:200` | Page exists and is directly accessible |
| `/images` | `CODE:301` | Redirect — an images directory |

[![dirb scan results](../images/m01-r01-dirb-scan.png)](../images/m01-r01-dirb-scan.png)
*📷 [View full image](../images/m01-r01-dirb-scan.png)*

### 🚪 Task 4: Accessing the Hidden Admin Page

I browsed directly to the discovered path by editing the URL to `http://fakebank.thm/bank-transfer`. The page loaded as an **Admin Portal** with no login prompt at all. From there I deposited **$2,000** into account `8881`, which changed the account's balance.

[![Admin portal reached by URL manipulation](../images/m01-r01-admin-portal.png)](../images/m01-r01-admin-portal.png)
*📷 [View full image](../images/m01-r01-admin-portal.png)*

> The page was never linked from the public site, but hiding a page is not the same as protecting it. Anyone who guesses or discovers the URL gets full admin functionality.

### 🛡️ Key Takeaway & Defensive Perspective

**Always require login for admin accounts.**

| Attacker Technique | Why It Worked | Defensive Fix |
| :--- | :--- | :--- |
| **Directory enumeration (`dirb`)** | Unlinked pages were still reachable | Treat every URL as public; never rely on obscurity |
| **URL manipulation** | Admin page had no authentication check | Enforce authentication and authorisation on every admin route |
| **Unauthorised transaction** | No role verification before the deposit action | Verify the user's role server-side before sensitive actions; log and alert on admin activity |

This maps to **Broken Access Control**, one of the most common categories in the OWASP Top 10.

---

## 🧰 Module Technical Toolkit

*   **Lab Platform:** TryHackMe OS terminal, in-lab Firefox browser.
*   **Tools:** `dirb`.
*   **Concepts:** Offensive and defensive security mindsets, web content discovery, forced browsing, access control validation, authentication enforcement on administrative interfaces.

---

*All testing was performed on a deliberately vulnerable application inside TryHackMe's authorised lab environment.*
