# Cybersecurity Incident Report: Analyze Network Attacks (SYN Flood)

## 📋 Scenario & Problem Description
Website visitors experienced connection timeout errors when attempting to reach the company's web server. Network traffic logs captured during the outage revealed a sudden spike in incomplete TCP connection requests originating from a single external IP address (`203.0.113.0`), starting at timestamp `3.390692` and totaling **147 unfulfilled `SYN` packets**.

## 🎯 Activity Objective
The goal of this lab exercise was to:
1. Inspect network traffic logs to identify the specific denial-of-service mechanism causing the website outage.
2. Explain how the attack disrupts the **TCP three-way handshake** and exhausts web server resources.
3. Document the technical indicators and operational impact clearly for both technical teams and non-technical stakeholders.

---

## 🔍 Key Technical Findings
* **Attack Type:** Denial of Service (DoS) — specifically a **SYN Flood** attack targeting the web server.
* **Log Indicators:** Source IP `203.0.113.0` sent **147 `SYN` requests** starting at `3.390692` without completing the handshake.
* **Mechanism & Impact:** By leaving connections half-open, the attacker exhausted the server's connection queue/memory, preventing legitimate visitors from establishing new TCP sessions and causing connection timeouts[cite: 7, 8].

---

## 📈 Post-Exercise Review & Lessons Learned

Comparing this deliverable against my first incident report and the reference exemplar highlighted clear progress in investigative speed and evidence extraction, alongside specific protocol details to sharpen:

### ✅ What Went Well (Strengths)
* **Quantitative & Forensic Rigor:** Applied lessons from the previous lab by extracting concrete log indicators—exact start timestamp (`3.390692`), source IP (`203.0.113.0`), and exact packet count (`147 SYN requests`)—rather than describing the event vaguely.
* **Clear Impact Translation:** Effectively translated the technical concept of half-open connection queue exhaustion into plain terms (temporary memory filling up and blocking legitimate users) suitable for higher-ups.
* **Faster Analytical Workflow:** Recognized the log pattern and structured the causal explanation significantly faster than in the first exercise.

### 🛠️ Areas for Improvement (Action Plan for Next Reports)
* **Server Role Precision:** Maintain strict separation between the **web server** (which handles TCP sessions for website traffic) and the **DNS server** (which resolves domain names prior to the web connection)[cite: 7, 8].
* **TCP Three-Way Handshake Accuracy:** Ensure exact packet sequence and direction in technical breakdowns:
  1. **Client → Server:** `SYN`
  2. **Server → Client:** `SYN-ACK` (not just `ACK`)
  3. **Client → Server:** `ACK` (sent by the client, not the server)[cite: 7, 8]
* **Attack Mechanics Terminology:** Clarify that in a SYN flood, the attacker **abandons** the handshake by ignoring the server's `SYN-ACK`—rather than actively "cutting" the connection (which would send a `FIN` or `RST` packet and immediately free server memory)[cite: 7, 8].
* **Conciseness:** Avoid repeating the memory-exhaustion explanation across multiple sections; keep executive impact at the top and protocol mechanics isolated in the technical analysis section.
