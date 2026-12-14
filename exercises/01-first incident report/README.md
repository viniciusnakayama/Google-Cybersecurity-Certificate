# Cybersecurity Incident Report: Network Traffic Analysis

## Scenario & Problem Description
Customers reported being unable to access the company's website (`www.yummyrecipesforme.com`), receiving a **"destination port unreachable"** error after waiting for the page to load. 

To investigate the availability issue, network packet capturing was performed using `tcpdump` while attempting to load the webpage. The resulting traffic logs revealed outgoing DNS queries over **UDP** targeting the DNS server (`203.0.113.2`, port `53`), followed immediately by **ICMP** error responses stating: `udp port 53 unreachable`.

## Activity Objective
The goal of this lab exercise was to:
1. Analyze raw network traffic logs (`tcpdump`) involving **DNS**, **UDP**, and **ICMP** protocols.
2. Identify the technical root cause preventing name resolution and website access.
3. Document findings clearly in a structured **Incident Report**, translating packet-level evidence into actionable troubleshooting steps and root cause hypotheses (such as a Denial of Service attack or firewall misconfiguration).

---

## Key Technical Findings
* **Affected Service:** DNS (Domain Name System — UDP Port 53), responsible for resolving `www.yummyrecipesforme.com` into its corresponding IP address.
* **Log Evidence:** Outgoing DNS `A?` queries were met with `ICMP Destination Unreachable (Port Unreachable)` packets returned from `203.0.113.2`.
* **Root Cause Hypotheses:** 
  * The DNS server process crashed or became unresponsive due to a **Denial of Service (DoS)** attack.
  * A **firewall misconfiguration** (perimeter or host-based) began actively rejecting inbound traffic on UDP port 53.

---

## Post-Exercise Review & Lessons Learned

Comparing my initial incident report against the reference exemplar highlighted solid foundational reasoning alongside key areas to refine for future SOC documentation:

### What Went Well (Strengths)
* **Core Diagnosis:** Accurately identified the protocol flow (UDP -> DNS on port 53 -> ICMP error response) and its direct impact on domain-to-IP resolution.
* **Conciseness & Clarity:** Delivered a direct, objective report following the provided template structure without unnecessary filler.
* **Threat Awareness:** Correctly hypothesized a Denial of Service (DoS) attack as a plausible external cause for the DNS service outage.

### Areas for Improvement (Action Plan for Next Reports)
* **Protocol & Packet Precision:** Avoid confusing *ICMP Echo Reply* (Type 0, ping response) with *ICMP Destination Unreachable* (Type 3, Code 3). Additionally, receiving an ICMP error from the destination IP proves the packets **did reach** the target host/perimeter, which actively rejected them—unlike a silent packet drop.
* **Exact Timestamps & Log Artifacts:** Include exact timestamps from the logs (e.g., `13:24:32`) rather than approximate timeframes, and explicitly cite tool names (`tcpdump`), IP addresses, query IDs, and DNS flags (`A?`).
* **Operational Completeness (SOC Workflow):** Always document the **current incident status** (e.g., escalated to Security Engineering) and clear **next steps** for remediation (checking DNS service health and auditing firewall rules).
* **Dual-Cause Mindset:** Consider internal operational errors (such as accidental firewall port blocking) alongside external cyberattacks when listing root cause hypotheses.
