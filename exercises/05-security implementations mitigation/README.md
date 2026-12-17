# Security Risk Assessment Report: Hardening & Access Control

## 📋 Scenario & Problem Description
A security risk assessment identified four critical vulnerabilities in the organization's infrastructure:
1. Employees sharing personal account credentials across the network.
2. The database administrator account still operating with a **default password**.
3. Lack of active **firewall rules** to filter inbound and outbound network traffic.
4. No **Multi-Factor Authentication (MFA)** enforced on user or administrative accounts.

## 🎯 Activity Objective
The goal of this lab exercise was to:
1. Select up to three foundational **hardening tools and security controls** to mitigate the identified vulnerabilities.
2. Explain how each control reduces organizational risk and supports a defense-in-depth security posture.
3. Translate technical recommendations into actionable guidance with clear operational maintenance expectations for leadership.

---

## 🔍 Key Recommendations & Controls
* **Credential Security & Access Policy:** Prohibit password sharing/disclosure across the network and protect credentials in transit (encryption) and at rest (hashing with salt).
* **Authentication Hardening (Password Policy + MFA):** Replace default database/admin credentials with strong, unique passwords governed by formal password policies, paired with **MFA** across all employee and administrative accounts.
* **Firewall Configuration & Segmentation:** Implement and maintain strict firewall rules—including **port filtering**, disabling unused ports, and **east-west traffic segmentation**—to contain lateral movement and reduce IDS false positives.
* **Maintenance Cadence:**
  * *Credential policies & MFA compliance:* Monthly review.
  * *Firewall rules & monitoring:* Daily to weekly maintenance.

---

## 📈 Post-Exercise Review & Lessons Learned

This fourth deliverable demonstrated the strongest technical and architectural maturity across the entire series, while highlighting a few quick structural and phrasing refinements to keep writing sharp for leadership:

### ✅ What Went Well (Strengths)
* **Direct Problem-to-Control Alignment:** Opened immediately by tying each recommendation directly to the organization's four active vulnerabilities rather than listing generic best practices.
* **Advanced Defense-in-Depth Concepts:** Went beyond the reference exemplar by introducing **east-west traffic segmentation**, disabling unused ports, and noting the downstream benefit of reducing **IDS false positives**.
* **Operational Realism:** Included realistic **maintenance cadences** (monthly compliance checks vs. daily/weekly firewall rule reviews), giving management concrete expectations for ongoing effort.

### 🛠️ Areas for Improvement (Action Plan for Next Reports)
* **Structural Scannability:** Avoid packing multiple controls, risk explanations, and maintenance schedules into a single dense paragraph. Breaking Part 2 into three short bullets (one per control) makes the report instantly scannable for executives.
* **Terminology Precision ("Non-Disclosure" vs. "Disclosure"):** Be careful not to invert meaning in English—*"enforcement of disclosure"* implies requiring people to reveal passwords. Use ***"prohibiting credential sharing"*** or ***"enforcing non-disclosure."***
* **Hashing vs. Encryption for Passwords:** Distinguish between encrypting credentials **in transit** (e.g., TLS/HTTPS) and **hashing** (with salt) stored passwords inside databases.
* **Quick Proofreading Pass:** Do a brief final read to catch minor fatigue typos (e.g., *"being put to urgently"*, stray parentheses, or inconsistent capitalization).
