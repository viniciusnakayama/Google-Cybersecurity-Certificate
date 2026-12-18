# Incident Report Analysis: NIST CSF Framework (ICMP Flood / DoS)

## 📋 Scenario & Problem Description
The organization experienced a **Denial of Service (DoS)** attack via an incoming flood of **ICMP packets**, which exploited an unconfigured firewall and disrupted internal network services for **2 hours** until resolved. During the outage, internal traffic could not access network resources.

## 🎯 Activity Objective
The goal of this lab exercise was to:
1. Document and structure an incident analysis using the **NIST Cybersecurity Framework (CSF)** functions: *Identify, Protect, Detect, Respond,* and *Recover*.
2. Maintain strict evidence-based reporting discipline—documenting only confirmed facts from the briefing without inventing unverified details.
3. Recommend concrete monitoring and firewall controls to strengthen future detection and resilience.

---

## 🔍 NIST CSF Summary
* **Identify:** A malicious actor sent an ICMP ping flood into the network through an unconfigured firewall, overwhelming internal resources and causing a 2-hour outage.
* **Protect:** Implemented firewall rate limiting for incoming ICMP packets, source IP address verification to check for spoofing, and an IDS/IPS to filter suspicious ICMP traffic.
* **Detect:** Established routine **SIEM dashboard** monitoring ("single pane of glass") correlating network protocol analyzer logs, firewall traffic, filtering rules, and IDS/IPS alerts.
* **Respond:** Blocked incoming ICMP packets and took non-critical network services offline to stabilize the environment.
* **Recover:** Restored critical network services once the threat was cleared.

---

## 📈 Post-Exercise Review & Lessons Learned

This fifth deliverable was the most cohesive, consistent, and immediately deliverable report in the series—balancing clear business impact, modern SOC monitoring concepts, and disciplined scope:

### ✅ What Went Well (Strengths)
* **Evidence-Based Discipline:** Refused to fabricate unconfirmed details (such as assuming a distributed DDoS attack without multi-source logs or inventing external escalations not stated in the briefing)—a critical habit in real-world SOC reporting.
* **Business Impact Quantification:** Included the **2-hour outage window** right in the *Summary*, giving leadership immediate SLA and impact context.
* **Root Cause Clarity:** Directly tied the ICMP flood to the enabling vulnerability (*unconfigured firewall*) in the *Identify* section.
* **Modern SOC Perspective:** Integrated **SIEM dashboard correlation** across network, firewall, and IDS/IPS telemetry in the *Detect* phase.
* **Consistent Voice:** Maintained a unified team perspective (*"we / security team / our organization"*) throughout the entire report.

### 🛠️ Areas for Improvement (Action Plan for Next Reports)
* **NIST CSF Function Boundaries:** Keep preventive controls (e.g., firewall rate limiting, IPS blocking) strictly in **Protect**, and place passive anomaly detection and source IP spoofing monitoring clearly under **Detect**.
* **Distinguishing Actual Actions vs. Future Policy:** When a briefing omits details like escalation or phased recovery, explicitly note the gap and list the recommended policy going forward (e.g., restoring critical services before non-critical ones after traffic subsides).
* **Minor English Polish:** Catch small phrasing tweaks during the final pass (e.g., *"a DoS attack"* instead of *"an DoS attack"*, *"taking non-critical services offline"* instead of *"stopping ... offline"*, and *"in the future"* instead of *"futurely"*).
