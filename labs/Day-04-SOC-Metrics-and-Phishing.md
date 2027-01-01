# Day 04 — SOC Metrics, Objectives & Phishing Investigation

**Date:** 01 January 2027  
**Platform:** TryHackMe  
**Learning Path:** SOC Level 1  
**Status:** Completed

---

## 1. Rooms Completed

- [SOC Metrics and Objectives](https://tryhackme.com/room/socmetricsobjectives)
- [Introduction to Phishing — SOC Simulator](https://tryhackme.com/soc-sim/scenarios?scenario=introduction-to-phishing)

## 2. Learning Objectives

Today's focus was understanding how a Security Operations Center measures its effectiveness and applying my investigation skills in a simulated SOC environment.

- Understanding SOC performance metrics and objectives.
- Measuring incident detection and response efficiency.
- Investigating suspicious inbound emails.
- Analysing firewall-generated alerts.
- Differentiating true positives from false positives.
- Improving incident documentation and alert triage.

---

## 3. SOC Metrics and Objectives

### Key Metrics Learned

| Metric | Description |
|---|---|
| MTTD | Mean Time to Detect — average time required to detect a threat. |
| MTTR | Mean Time to Respond or Resolve — average time required to respond to or resolve an incident, depending on the definition used. |
| MTTA | Mean Time to Acknowledge — average time taken to acknowledge an alert. |
| Dwell Time | Duration for which a threat remains undetected within an environment. |
| True Positive | Malicious activity correctly identified as a threat. |
| False Positive | Benign activity incorrectly flagged as malicious. |
| True Negative | Benign activity correctly identified as benign. |
| False Negative | Malicious activity that remains undetected or is incorrectly classified as benign. |
| SLA | Service Level Agreement defining expected response and resolution standards. |

### Importance of SOC Metrics

SOC metrics help security teams:

- Measure operational efficiency.
- Identify gaps in detection capabilities.
- Reduce incident response time.
- Improve alert quality.
- Minimise alert fatigue.
- Evaluate analyst performance.
- Improve overall security posture.

A successful SOC should focus on both investigation accuracy and response efficiency rather than simply closing alerts quickly.

---

## 4. Practical SOC Simulation — Introduction to Phishing

The objective of this simulation was to investigate incoming security alerts, identify malicious activity, distinguish legitimate activity from threats, and prevent a simulated security breach.

### Achievement

> Victory! Security breach prevented!
>
> Successfully identified all true positive alerts and passed the scenario.

### Performance Summary

| Performance Metric | Result |
|---|---:|
| True Positive Identification Rate | **100%** |
| False Positive Identification Rate | **100%** |
| Overall Classification Accuracy | **100%** |
| Total Alerts Investigated | 5 |
| True Positives Correctly Identified | 3/3 |
| False Positives Correctly Identified | 2/2 |
| Incorrect Classifications | 0 |
| Missed Malicious Alerts | 0 |
| Mean Time to Resolve | 2 minutes |
| Mean Dwell Time | 5 (unit not provided) |
| Total Score | 105 Points |
| Scenario Result | PASSED |

**Successfully achieved 100% classification accuracy with zero missed malicious alerts.**

The false positive identification rate shown above refers to the simulator's measurement of correctly identified benign alerts, not the conventional statistical false positive rate.

---

## 5. Alert Investigation Summary

| Alert ID | Alert Rule | Severity | Classification | Resolution Time | Result |
|---|---|---|---|---:|---|
| 8815 | Inbound Email Containing Suspicious External Link | Medium | True Positive | 2.82 min | Correct |
| 8817 | Inbound Email Containing Suspicious External Link | Medium | True Positive | 2.43 min | Correct |
| 8816 | Access to Blacklisted External URL Blocked by Firewall | High | True Positive | 2.42 min | Correct |
| 8814 | Inbound Email Containing Suspicious External Link | Medium | False Positive | 1.90 min | Correct |
| 8818 | Inbound Email Containing Suspicious External Link | Medium | False Positive | 1.20 min | Correct |

### Alert Classification Results

- Malicious alerts correctly identified: 3
- Benign alerts correctly identified: 2
- Incorrect classifications: 0
- Total alerts closed: 5

This exercise reinforced the importance of investigating the available evidence before classifying an alert rather than relying solely on the alert rule or severity.

---

## 6. AI Performance Feedback

Although I achieved 100% classification accuracy, the simulator's AI assessment identified several weaknesses in my incident reports.

### Areas Requiring Improvement

| Identified Mistake | Corrective Action |
|---|---|
| Missing information about affected individuals | Clearly mention the affected user, sender and recipient where applicable. |
| Insufficient system and location details | Include relevant hostnames, IP addresses and affected assets when available. |
| Incomplete incident context | Provide a structured explanation of the incident and supporting evidence. |
| Spelling and grammatical errors | Proofread reports before submitting them. |
| Unnecessary use of capital letters | Maintain professional sentence formatting. |
| Inconsistent report structure | Follow a standard incident reporting template. |
| Longer phishing alert resolution times | Develop a repeatable phishing investigation workflow. |

### Key Takeaway

Correctly identifying a threat is only one part of a SOC analyst's responsibilities.

An investigation must also be documented clearly enough for another analyst to understand the incident, reproduce the investigation, and take appropriate action without unnecessary clarification.

My classification accuracy was strong in this scenario, but my documentation quality requires further improvement.

---

## 7. Incident Reporting Framework — 5W1H

To improve my incident documentation, I will follow the 5W1H methodology.

| Component | Information Required |
|---|---|
| Who | Affected user, sender, recipient or account. |
| What | Description of the detected security event. |
| When | Incident timestamp and detection time. |
| Where | Affected endpoint, IP address, application or system. |
| Why | Evidence supporting the alert classification. |
| How | Attack vector, observed activity and investigation findings. |

This framework will help ensure that important incident details are not overlooked during investigations.

### Standard Incident Report Template

    Alert ID:
    Alert Name:
    Severity:
    Detection Timestamp:
    Affected User:
    Affected System:
    Source IP:
    Destination IP:

    Incident Summary:

    Investigation Findings:

    Indicators of Compromise:

    Classification:
    True Positive / False Positive

    Classification Justification:

    Potential Impact:

    Recommended Actions:

    Escalation Status:

    Final Conclusion:

Information that is unavailable or unverified should be clearly marked rather than assumed.

---

## 8. Phishing Investigation Checklist

For future phishing investigations, I will follow a structured workflow.

- [ ] Review the alert description and severity.
- [ ] Identify the sender and recipient.
- [ ] Examine the sender's email address and domain.
- [ ] Review the email subject and message content.
- [ ] Identify suspicious links and attachments.
- [ ] Examine SPF, DKIM and DMARC results where available.
- [ ] Check URL and domain reputation using approved tools.
- [ ] Identify signs of impersonation or social engineering.
- [ ] Determine whether the recipient interacted with the malicious content.
- [ ] Review related firewall, proxy or endpoint alerts.
- [ ] Collect relevant indicators of compromise.
- [ ] Determine the potential impact.
- [ ] Classify the alert based on supporting evidence.
- [ ] Document investigation findings professionally.
- [ ] Escalate confirmed threats when required.

Suspicious URLs and attachments should only be examined using approved security tools and isolated environments.

---

## 9. Skills Developed

### Technical Skills

- Security alert triage.
- Phishing email investigation.
- Firewall alert analysis.
- True positive and false positive classification.
- SOC performance metric interpretation.
- Evidence-based decision-making.
- Incident prioritisation.
- Incident documentation.

### Professional Skills

- Analytical thinking.
- Attention to detail.
- Investigation time management.
- Technical communication.
- Identifying personal performance gaps.
- Continuous improvement.

---

## 10. Personal Reflection

Today was an important milestone in my SOC analyst learning journey because I applied theoretical knowledge in a simulated security operations environment.

I successfully investigated five security alerts, correctly identified all three malicious alerts and both benign alerts, and achieved 100% overall classification accuracy with a score of 105 points.

However, the AI-generated feedback helped me identify a weakness in my investigation process: incident documentation.

While I was able to reach the correct conclusions, my reports lacked sufficient context, consistent formatting, and professional language.

Going forward, I will focus on improving the quality of my reports while maintaining investigation accuracy and reducing phishing alert resolution times.

My objective is not simply to identify malicious activity but to communicate investigation findings in a manner that meets professional SOC standards.

---

## 11. Improvement Goals

- Maintain accurate alert classification.
- Reduce phishing investigation time without compromising accuracy.
- Improve technical report writing.
- Include complete incident context.
- Follow the 5W1H reporting methodology.
- Develop a consistent alert investigation workflow.
- Improve escalation and remediation recommendations.
- Practice more complex SOC simulation scenarios.

---

## Final Outcome

| Objective | Status |
|---|---|
| Understand SOC metrics and objectives | Completed |
| Complete introductory SOC simulation | Completed |
| Identify all malicious alerts | Achieved |
| Correctly classify all benign alerts | Achieved |
| Prevent simulated security breach | Achieved |
| Achieve 100% classification accuracy | Achieved |
| Improve professional incident documentation | In Progress |

**Day 04 Status: Successfully Completed**

**Final Score: 105 Points**

**Detection and Classification Accuracy: 100%**

**Missed Threats: 0**

---

*Documenting my hands-on cybersecurity learning journey towards becoming a SOC Analyst.*
