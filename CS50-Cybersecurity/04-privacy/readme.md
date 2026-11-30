# 🍪 Module 04: Preserving Privacy

This module documents my core notes, exposure evaluations, and privacy-preserving principles derived from Lecture 4 of Harvard University's CS50 Cybersecurity curriculum. The engineering focus shifts from stopping attackers to limiting the information shared **without the user's knowledge**: who can observe what we do online, and how that visibility can be reduced. No technology provides 100% protection.

---

## 🕘 Browsing History & Server Logs
*   **Browser History:** A useful feature that can also harm privacy. Clearing it may log the user out of all services.
*   **Server-Side Persistence:** Servers keep their own logs, so clearing local history does not erase the record of a visit.
*   **Log Contents:** A server log can include the **IP address**, **local time**, **request**, **status**, **referrer**, and **user agent**.

---

## 📨 HTTP Headers & the Referer
*   **HTTP Headers:** Key-value pairs exchanged between a computer and a server.
*   **Referer Header:** When a link is clicked, the browser tells the destination site where the user came from.
    *   **Leakage Example:** `Referer: https://www.google.com/search?q=cats` exposes the search term.
    *   **Origin-Only Form:** `Referer: https://www.google.com/` reveals the source site but not the query.
*   **Site-Controlled Referrer Policies (Meta Tags):**
    *   `<meta name="referrer" content="origin">` shares only the origin.
    *   `<meta name="referrer" content="none">` shares no referrer at all.

---

## 🖐️ Fingerprinting
*   **Mechanic:** Identifying a user from many small clues, even after the user limits what the browser shares.
*   **Common Signals:**
    *   **User-Agent** header (browser, OS version, device)
    *   **IP address**
    *   Screen resolution
    *   Installed extensions
    *   Installed fonts
*   **Risk Profile:** A single clue is not enough, but over time the signals accumulate and make the user increasingly identifiable.

---

## 🍪 Cookies & Cross-Site Tracking

### 🔖 Session Cookies
*   **Mechanism:** A cookie works like a virtual **hand stamp** that identifies the user. A session cookie is placed by the server to recognize a user, for example `Set-Cookie: session=1234abcd`.
*   **Properties:** Every user receives a different value, and the cookie expires after a period set by the server.

### 🎯 Tracking Cookies
*   **Mechanism:** Built to **track users across sites**, usually by third parties.
*   **Example:** A Google Analytics cookie such as `_ga=...; max-age=63072000` persists for **2 years**.

### 🧩 Third-Party Cookies
*   **Mechanism:** Third parties (other companies or servers) observe how users move between websites.
*   **Ad Example:**
    1.  The user visits harvard.edu, which embeds an ad from example.com. The browser requests `/ad.gif` (with `Referer: harvard.edu`).
    2.  example.com replies with `Set-Cookie: id=1234abcd` (valid for 1 year).
    3.  The user later visits yale.edu, which uses the same ad. The browser sends `Cookie: id=1234abcd` (with `Referer: yale.edu`).
    4.  example.com now knows the user visited **both** sites.
*   **Impact:** This is used to track users and monetize their information.

### 🦸 Supercookies
*   **Mechanism:** The **internet provider** can inject its own identifiers into HTTP headers without notifying the user.
*   **Remediation:** The user may be able to **opt out** with the provider.

---

## 🔗 Tracking Parameters
*   **Mechanic:** Cookies are hidden inside the browser, while **tracking parameters** are visible in the URL.
*   **Example:** `https://example.com/ad_engagement?click_id=YmVhODI1MmZmNGU4&campaign_id=23`
    *   `click_id` tracks the **individual user**.
    *   `campaign_id` only identifies which campaign the user came from.
*   **Mitigation:** Browsers are gradually beginning to **strip** these tracking values, leaving a cleaned link that keeps only `campaign_id=23`.

---

## 🕶️ Private Browsing
*   **Mechanism:** Past cookies are not used inside a private window.
*   **Limitation:** New cookies can still be created during the session, and servers can still track activity **within that single session**.
*   **Takeaway:** Private browsing helps but does not make the user invisible.

---

## 🧭 DNS (Domain Name System)
*   **Mechanism:** Translates names such as `harvard.edu` into IP addresses.
*   **Risk Profile:** DNS traffic is **unencrypted** by default, which discloses the intended destination to observers. The ISP and DNS provider know where the user is going.
*   **Remediation:** Encrypt DNS requests with:
    *   **DoH (DNS over HTTPS)**
    *   **DoT (DNS over TLS)**

---

## 🚇 VPN (Recap)
*   **Mechanism:** Builds an **encrypted connection** between the user's computer (A) and a trusted server (B). Server B forwards the request to the internet, so traffic appears to originate from B's IP address instead of the user's.
*   **Limitation:** A VPN does **not** protect a user whose computer is infected with malware.

---

## 🧅 Tor
*   **Mechanism:** Routes traffic through many **encrypted nodes** (servers) and, by design, retains very little about user activity.
*   **Benefit:** Gives a high likelihood that very little can be learned about the user.
*   **Trade-off Risk:** A user who is the only person on a work or school network using Tor can still be singled out by other methods.
*   **Takeaway:** No technology gives absolute protection.

---

## 🔐 Permissions
*   **Mechanism:** Operating systems and apps request permissions for location, camera, microphone, and more.
*   **Location Services:** Location is shared by default. Apple Maps and Google Maps know a user's location at all times if allowed.
*   **Defense:** Be deliberate about which permissions are granted.

---

## 📊 Privacy Terminology Matrix

| Term | Meaning |
| :--- | :--- |
| **Server Log** | Server's record of who visited and what they requested |
| **Referer** | Header telling a site where the user came from |
| **Fingerprinting** | Identifying a user from many small clues |
| **User-Agent** | Header showing browser, OS, and device |
| **Session Cookie** | Identifies a user during a session |
| **Tracking Cookie** | Follows a user across sites, can last years |
| **Third-Party Cookie** | Cookie from another company, links visits across sites |
| **Supercookie** | Cookie added by the ISP |
| **Tracking Parameter** | Tracking value inside a URL |
| **Private Browsing** | Removes old cookies, but the user is still trackable |
| **DNS** | Turns site names into IP addresses |
| **DoH / DoT** | Encrypted DNS |
| **VPN** | Encrypted tunnel to one trusted server |
| **Tor** | Traffic bounced through many encrypted nodes |

---

## 🧠 Key Takeaways
*   Users disclose information to third parties without realizing it.
*   Weaknesses appear across computers, servers, software, and privacy practices.
*   Awareness reduces these risks.
*   Privacy management extends to protecting the privacy of others the user supports.

---

## 🎯 Verification & Assignment Status
*   **Status:** Quiz and assignment successfully submitted and verified via the online academic management portal.
*   **Academic Integrity Note:** Complete score evaluations are tracked locally via the student dashboard; structural form prompts and question sheets are omitted to comply with course distribution guidelines.
