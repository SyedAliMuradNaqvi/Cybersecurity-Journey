# 🚀 Capstone: CS50 Cybersecurity Final Project

This capstone documents my final project for Harvard University's CS50 Introduction to Cybersecurity curriculum: a narrated slideshow report analyzing the **June 2026 credential stuffing attack on Chick-fil-A One accounts**. The focus is explaining the failure end to end, from the technical mechanics to the defensive controls that could have reduced its impact, and tying it back to course material on accounts, data, systems, and privacy.

---

## 🧾 Project Details
*   **Presenter:** Syed Ali Murad Abbas (Lahore, Pakistan)
*   **edX Username:** `leon_ali`
*   **GitHub Username:** `SyedAliMuradNaqvi`
*   **Recording Date:** December 1, 2026
*   **Incident Date:** June 2026 (attack window June 17 to 19, 2026)
*   **CVE:** None. This was an account takeover using stolen credentials, not a software vulnerability.
*   **Format:** English voiceover with a slideshow, recorded as a single video report.
*   **Slides:** [CS50_Final_Project_Slides.pptx](./CS50_Final_Project_Slides.pptx), a nine-slide PowerPoint deck covering the incident timeline, impact, attack mechanics, defensive gaps, recurrence, recommendations, and sources.

---

## 🕒 Incident Timeline
*   **June 17-19, 2026:** Unauthorized parties launched an automated attack against the Chick-fil-A website and mobile app, using email addresses and passwords obtained from a third-party source.
*   **July 13, 2026:** Chick-fil-A determined the attackers may have accessed information in Chick-fil-A One accounts.
*   **July 20, 2026:** Customer notification letter issued.
*   **July 22, 2026:** The breach was reported publicly.

---

## 📦 Impact & Response

### 🔓 Information Involved
*   **Always possible:** Name, email address, Chick-fil-A One membership number, mobile pay number, QR code, last four digits of a payment card, and account credit balance.
*   **If saved to the account:** Month and day of birthday, phone number, and address.
*   **Scale:** 13,322 people according to the filing shared by the Maine Attorney General's office, with separate filings listing 2,182 Texans and 39 Massachusetts residents.

### 🛠️ Company Response
*   Forced log-outs of affected accounts and removed stored payment methods.
*   Restored affected account balances and added rewards.
*   Reset customer passwords and urged customers to choose strong, unique ones.
*   Committed to continued improvements in security, monitoring, and fraud controls.

---

## ⚔️ Attack Analysis: Credential Stuffing
*   **Step 1, Leak:** Usernames and passwords leak from another place, such as a breached website or malware on a device.
*   **Step 2, Automate:** Attackers load the credential pairs into automated tools.
*   **Step 3, Try:** The tools test each pair against a different service, here the Chick-fil-A website and mobile app.
*   **Step 4, Reuse:** Because many people reuse passwords, some pairs succeed.
*   **Step 5, Takeover:** The attacker logs in as the real customer and reaches data and stored value.
*   **Key Point:** Per the company's letter, the attackers used credentials from a third-party source. The letter does not describe a break into Chick-fil-A's own servers.

---

## 🔗 Course Connections
*   **Module 00 (Accounts):** Credential stuffing, multi-factor authentication, passkeys, and NIST guidance on breached-password screening and rate limiting.
*   **Module 01 (Data):** Hashing and salting protect stored passwords if a database leaks, but cannot help when attackers already hold correct passwords.
*   **Module 02 (Systems):** HTTPS protects data in transit, but the attackers were logging in themselves, so encryption in transit did not stop them.
*   **Module 04 (Privacy):** Personal data was exposed once accounts were taken over.

---

## 🔁 Recurrence
*   Chick-fil-A disclosed a similar credential stuffing campaign in March 2023, covering attacks between December 2022 and February 2023. The company told the Maine Attorney General that more than 71,000 people were affected.
*   **Lesson:** Fixing a problem once is not enough while leaked passwords keep working.

---

## 🛡️ Recommendations

### 👤 For Users
*   Use a different password for every site, managed with a password manager.
*   Turn on multi-factor authentication.
*   Use passkeys when offered.
*   Change passwords everywhere they were used after receiving a breach notice.

### 🏢 For Companies
*   Add rate limiting and bot detection on login pages and apps.
*   Check passwords against known breached lists.
*   Offer or require multi-factor authentication and passkeys, at least for risky logins.
*   Alert customers on logins from new devices.
*   Require a second check before spending stored value or using saved payment details.
*   **Trade-off Risk:** Each control adds user friction, which is the security and usability balance emphasized throughout the course.

---

## 📚 Sources
*   Chick-fil-A customer notification letter, July 20, 2026 (filed with the Massachusetts Attorney General).
*   BleepingComputer, July 22, 2026, "Chick-fil-A discloses data breach after credential stuffing attacks."
*   BleepingComputer, July 24, 2026, "Chick-fil-A data breach affects more than 13,000 customers."
*   Chain Store Age, July 23, 2026, "Chick-fil-A data breach may have exposed customer loyalty info."
*   FOX 32 Chicago, July 22, 2026, "Chick-fil-A customers' information exposed in data breach."
*   SecurityWeek, March 3, 2023, "Over 71k Impacted by Credential Stuffing Attacks on Chick-fil-A Accounts."

---

## 🎯 Verification & Assignment Status
*   **Slides:** [CS50_Final_Project_Slides.pptx](./CS50_Final_Project_Slides.pptx)
*   **Academic Integrity Note:** Complete score evaluations are tracked locally via the student dashboard; structural form prompts and question sheets are omitted to comply with course distribution guidelines.
