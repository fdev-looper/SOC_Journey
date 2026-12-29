
# 01 — SOC Fundamentals and Alert Triage

**Author:** Anuj | [@fdev-looper](https://github.com/fdev-looper)  
**Platform:** TryHackMe — SOC Level 1  
**Status:** Completed  
**Environment:** Simulated SOC labs

## Overview

This is the first entry in my SOC learning journey. I focused on understanding how a Security Operations Center works, how attacks target employees and systems, and how an L1 SOC analyst investigates security alerts.

My objective was to go beyond theoretical knowledge and develop practical security investigation and decision-making skills.

## Completed Rooms

| Room / Activity | Status |
| --- | --- |
| [Junior Security Analyst Intro](https://tryhackme.com/room/jrsecanalystintrouxo) | Completed |
| [SOC Role in Blue Team](https://tryhackme.com/room/socroleinblueteam) | Completed |
| [Humans as Attack Vectors](https://tryhackme.com/room/humansattackvectors) | Completed |
| [Systems as Attack Vectors](https://tryhackme.com/room/systemsattackvectors) | Completed |
| Topic Transition Recap | Completed |
| [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) | Completed |

---

## 1. Junior Security Analyst Intro

### Practical Activities

- Navigated a simulated SOC dashboard.
- Reviewed incoming security alerts.
- Identified a malicious IP address.
- Escalated suspicious activity to a senior analyst.
- Blocked the malicious IP address using the simulated firewall interface.

### Key Learnings

- Responsibilities of an L1 SOC analyst.
- Importance of continuous security monitoring.
- Initial investigation of suspicious activity.
- Identifying indicators of compromise (IOCs).
- Understanding when an incident requires escalation.
- Basic threat containment through firewall blocking.

Blocking a malicious IP can help contain a threat, but further investigation may be required to determine whether a system has already been compromised.

---

## 2. SOC Role in Blue Team

### Practical Activities

- Participated in a simulated organisational security challenge.
- Evaluated seven different security incidents.
- Matched incidents with the appropriate security teams and personnel.
- Studied SOC career progression and escalation responsibilities.

### Key Learnings

| Security Role | Responsibility |
| --- | --- |
| SOC L1 Analyst | Monitoring, initial investigation and escalation |
| SOC L2 Analyst | Advanced investigation and response |
| SOC L3 Analyst | Complex investigations and advanced threat detection |
| SOC Engineer | Security infrastructure and detection engineering |
| Incident Response Team | Incident containment and recovery |
| CISO | Organisational security strategy and risk management |

I also learned about Managed Security Service Providers (MSSPs) and how different defensive security teams collaborate.

---

## 3. Humans as Attack Vectors

### Practical Activities

Completed the Employees at Risk and Security Policy challenges.

| Scenario | Investigation Focus |
| --- | --- |
| Suspicious software installer | Software authenticity and endpoint security |
| Suspicious invoice email | Phishing indicators and malicious attachments |
| Unverified password-reset request | Impersonation and identity verification |
| Unusual account login | Credential theft and suspicious authentication activity |

I also evaluated preventive security measures, including employee awareness training, endpoint protection, anti-phishing solutions and identity verification policies.

### Key Learnings

- Social engineering
- Phishing and spear phishing
- Impersonation attacks
- Credential theft
- Suspicious authentication activity
- Security awareness training
- Identity and access management
- Endpoint protection

An unusual login location alone does not prove that an account has been compromised. Additional evidence and user context are necessary before reaching a conclusion.

---

## 4. Systems as Attack Vectors

### Practical Activities

Completed the Systems at Risk and Remediation Plan challenges.

| Scenario | Security Considerations |
| --- | --- |
| Vulnerable mail server | Vulnerability identification and patch management |
| Compromised corporate website | Authentication security and unauthorised modifications |
| Vulnerable network firewall | Threat intelligence and vulnerability assessment |
| Suspicious software update | Potential supply-chain compromise and endpoint investigation |

I also evaluated security policies designed to reduce the organisation's attack surface.

### Key Learnings

- Software vulnerabilities
- Security misconfigurations
- Common Vulnerabilities and Exposures (CVE)
- Supply-chain attacks
- Patch management
- Vulnerability scanning
- Endpoint protection
- Secure configuration management

### Vulnerabilities vs Misconfigurations

| Vulnerability | Misconfiguration |
| --- | --- |
| A weakness in software, hardware or a system | An insecure system setting or deployment |
| May require a security patch | May require configuration changes |
| Example: vulnerable software component | Example: default administrator password |

Patching alone cannot address every security issue. Security teams must identify and address the underlying cause of the exposure.

---

## 5. Topic Transition Recap

Completed the knowledge recap covering:

- SOC and Blue Team responsibilities.
- Human-targeted attacks.
- System-targeted attacks.
- Security detection and mitigation.
- Defensive security decision-making.

---

## 6. SOC L1 Alert Triage

This room was particularly relevant to my objective of becoming an L1 SOC analyst because it introduced me to practical alert investigation and classification.

### Practical Activities

Using the simulated TryHackMe SIEM dashboard, I:

1. Reviewed the security alert queue.
2. Examined alert descriptions and associated indicators.
3. Reviewed an unusual VPN login alert.
4. Prioritised unresolved alerts based on severity and age.
5. Assigned alerts to myself.
6. Changed alert status to In Progress.
7. Evaluated available evidence.
8. Distinguished malicious activity from benign activity.
9. Completed three alert triage exercises.
10. Updated alert classifications and resolution statuses.

### Understanding Alert Properties

| Property | Purpose |
| --- | --- |
| Alert Name | Identifies the detected activity |
| Timestamp | Establishes when the activity occurred |
| Severity | Indicates the initial urgency |
| Status | Tracks investigation progress |
| Assignee | Identifies the responsible analyst |
| Source IP | Identifies a network source |
| Affected User | Identifies the account involved |
| Hostname | Identifies the affected system |
| Verdict | Records the investigation classification |

### Event vs Log vs Alert

| Term | Description |
| --- | --- |
| Event | An activity occurring within a system |
| Log | A recorded representation of an event |
| Alert | A notification generated when a detection identifies activity requiring attention |

### Alert Investigation Workflow

```mermaid
flowchart TD
    A[Security Alert Generated] --> B[Review Alert Queue]
    B --> C[Prioritise Alert]
    C --> D[Assign and Investigate]
    D --> E[Review Available Evidence]
    E --> F{Malicious Activity?}
    F -->|Yes| G[Classify and Escalate]
    F -->|No| H[Document Benign Activity]
    F -->|Uncertain| I[Gather Additional Evidence]
    I --> E
    G --> J[Follow SOC Response Playbook]
    H --> K[Resolve Alert]
```

### Alert Prioritisation

| Severity | Priority |
| --- | --- |
| Critical | Highest |
| High | High |
| Medium | Moderate |
| Low | Lower |

Alert severity provides an initial priority. Asset criticality, business impact and available evidence must also be considered during investigations.

### True Positive vs False Positive

**True Positive:** A detection correctly identifies the activity it was designed to detect.

**False Positive:** A detection incorrectly identifies activity as suspicious or malicious.

Some SOC teams also use a benign true-positive classification for correctly detected but authorised activity.

### Key Learnings

- SIEM fundamentals.
- Security alert lifecycle.
- Alert ownership and prioritisation.
- Evidence-based investigation.
- Alert classification.
- Incident escalation.
- Differences between alert severity and actual threat.
- Importance of contextual information during investigations.

A security alert is an indication that something requires investigation, not automatic proof that a security incident has occurred.

---

## Tools and Technologies

| Tool / Technology | Purpose |
| --- | --- |
| TryHackMe SOC Dashboard | Simulated alert monitoring and investigation |
| Simulated SIEM | Alert review and classification |
| Simulated Firewall | Malicious IP blocking |
| EDR Concepts | Endpoint monitoring and threat detection |

---

## Skills Developed

- Security operations fundamentals
- SOC alert monitoring
- Alert triage and prioritisation
- Initial threat investigation
- IOC identification
- Phishing indicator recognition
- Vulnerability assessment fundamentals
- Incident escalation
- Security decision-making
- Defensive security analysis

## Personal Reflection

The most interesting part of these labs was investigating suspicious activity and understanding the reasoning behind security decisions.

I learned that a SOC analyst should not simply react to alerts. An analyst must understand what triggered the detection, examine available evidence, evaluate potential impact and determine the appropriate response.

These exercises strengthened my interest in security investigations, threat detection and evidence-based analysis.

My next objective is to develop deeper practical experience with security logs, SIEM queries and incident reporting.

## Upcoming Learning Objectives

- [ ] Alert reporting and escalation
- [ ] Windows Event Log analysis
- [ ] Phishing email investigation
- [ ] SIEM-based investigations
- [ ] MITRE ATT&CK mapping
- [ ] Incident report writing
- [ ] Microsoft Sentinel and KQL

---

*All practical activities were performed in authorised, simulated TryHackMe training environments.*

[Back to SOC Journey](../README.md)
