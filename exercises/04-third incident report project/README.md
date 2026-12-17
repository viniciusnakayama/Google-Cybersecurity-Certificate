# Security Incident Report: Website Defacement, Malware Redirect & Brute Force

## 📋 Scenario & Problem Description
Multiple customers reported to the Helpdesk that visiting `www.yummyrecipesforme.com` triggered a prompt to download an executable disguised as a browser update, subsequently redirecting them to an unrelated malicious domain (`www.greatrecipesforme.com`). Simultaneously, the website owner reported being locked out of the administrative panel.

To investigate safely, the website was accessed inside an isolated **sandbox environment** while capturing network traffic with `tcpdump`.

## 🎯 Activity Objective
The goal of this lab exercise was to:
1. Safely reproduce and capture suspicious web traffic in a sandboxed environment using `tcpdump`.
2. Identify the application-layer protocol (**HTTP**), DNS resolution anomalies, and malicious destination indicators involved in the redirect chain.
3. Document the incident concisely for leadership/superiors and recommend actionable controls to mitigate **brute force attacks** on administrative accounts.

---

## 🔍 Key Technical Findings
* **Primary Protocol:** HTTP/1.1 (`HTTP: GET`) used to deliver the compromised webpage content and malicious payload[cite: 9].
* **Traffic & Log Evidence:**
  * Initial TCP connection and `HTTP GET` request to `yummyrecipesforme.com` logged at `14:18:36.786517`–`14:18:36.786589`[cite: 9].
  * Subsequent DNS query (`your.machine.52444 > dns.google.domain`) resolved the secondary domain `greatrecipesforme.com` to IP `192.0.2.172`[cite: 9].
* **Root Cause:** An attacker likely compromised the administrator account via a **brute force attack** (exploiting weak/default credentials), locked out the owner, and injected malicious JavaScript into the site to push fake update prompts and redirect visitors[cite: 9, 11].
* **Recommended Remediations:** Enforce strong password policies, prohibit default credentials, monitor failed login attempts, and implement **Two-Factor Authentication (2FA)**[cite: 10].

---

## 📈 Post-Exercise Review & Lessons Learned

Compared to the first two incident reports, this deliverable showed the strongest balance between forensic precision and concise executive reporting, alongside a few subtle technical phrasing details to refine:

### ✅ What Went Well (Strengths)
* **Executive-Ready Tone:** Avoided unnecessary textbook explanations of basic protocols, keeping the report direct and focused on the attack chain and business impact for superiors[cite: 9].
* **Forensic Artifact Precision:** Captured exact microsecond timestamps, HTTP method/version (`HTTP: GET` 1.1), DNS resolution endpoints, and the malicious destination IP (`192.0.2.172`)—exceeding the level of log detail in the reference exemplar[cite: 9, 11].
* **Safe Operational Hygiene:** Documented the use of a **sandbox environment** prior to interacting with a suspected malicious URL[cite: 9].
* **Complete Remediation Coverage:** Addressed brute force mitigation holistically (2FA, password policies, default credential removal, and login monitoring) in a single concise section[cite: 10].

### 🛠️ Areas for Improvement (Action Plan for Next Reports)
* **Ephemeral vs. Destination Port Clarity:** In `your.machine.52444 > dns.google.domain`, `.52444` is the client's **ephemeral source port**, while the DNS query still targets **port 53** (`domain`)[cite: 9]. Keep source and destination roles distinct when describing packet headers.
* **DNS Resolution vs. Routing Terminology:** Clarify that DNS **resolves** a domain name to an IP address (`192.0.2.172`), after which the browser/OS **redirects or connects** to that IP—rather than saying the DNS server "routes traffic"[cite: 9].
* **Attack Sequence Verification:** Ensure the exact order of events matches the logs (initial `HTTP GET` loads the compromised page -> injected JS triggers the fake update download -> post-execution traffic redirects to `greatrecipesforme.com`)[cite: 9, 11].
* **Final Proofreading Pass:** Do a quick bottom-up review after resting eyes from log analysis to catch minor draft artifacts and typos (e.g., duplicate words or *"HTTP requisition"* instead of *"HTTP request"*)[cite: 9].
