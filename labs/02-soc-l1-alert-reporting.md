
# Day 2 — SOC L1 Alert Reporting

**Author:** Anuj | [@fdev-looper](https://github.com/fdev-looper)  
**Platform:** TryHackMe — SOC Level 1  
**Room:** [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting)  
**Completion date:** 30 December 2026  
**Status:** Completed

## Overview

Today I practised writing SOC alert reports, escalating suspicious activity to L2 analysts and communicating with the relevant teams. I investigated a suspected phishing email and suspicious Active Directory discovery activity.

## Topics Covered

- Alert funnel and the responsibilities of L1 and L2 analysts.
- Writing clear alert comments using the Five Ws.
- Reviewing alert evidence and justifying a verdict.
- Escalating alerts that require further investigation or remediation.
- Communicating with IT, senior analysts and affected users.
- Handling urgent alerts, missing logs and incorrect alert classifications.

## 1. Alert Reporting: The Five Ws

| Question | Information to document |
| --- | --- |
| Who | User or account involved |
| What | Observed suspicious activity |
| When | Event date and time |
| Where | Affected host, account, IP or service |
| Why | Reason for the verdict or escalation |

A useful report should allow the next analyst to understand the evidence and continue the investigation without repeating the initial triage.

## 2. Practical Investigation — Suspected Phishing Email

### Alert Details

| Field | Value |
| --- | --- |
| Recipient | Eddie Huffman |
| Role | IT Manager |
| Recipient email | `e.huffman@tryhackme.thm` |
| Displayed sender address | `support@tryhackme.thm` |
| Date and time | 27 March 2025, 19:25 |
| Suspicious content | 600% price increase |
| Attachment | RAR archive presented as a report |
| Email authentication | DKIM failed; another failed check was recorded as SCIM (label to be verified) |

### My Analyst Report

Eddie Huffman, IT Manager, received an email from the displayed sender address `support@tryhackme.thm` on 27 March 2025 at 19:25 at his email address, `e.huffman@tryhackme.thm`.

I am escalating this alert because the email contains an alarming message about a 600% price increase, which may be a social engineering tactic. It also contains a suspicious RAR attachment presented as a report. The sender's DKIM authentication check failed, and my notes record another failed security check.

### Reason for Escalation

- Suspicious wording designed to create urgency or concern.
- Unexpected compressed attachment.
- Failed email authentication checks.

**Assessment:** Suspected phishing; further investigation required.

## 3. Practical Investigation — Suspected Active Directory Discovery

### Alert Details

| Field | Value |
| --- | --- |
| Date and time (as recorded) | 27 March 2026, 19:56 |
| Hostname | `DMZ-MSEXCHANGE-2013` |
| Operating system | Windows Server 2012 R2 |
| User | `NT AUTHORITY\SYSTEM` |
| Source process | `C:\Windows\System32\cmd.exe` |
| Parent process | `C:\Users\Public\revshell.exe` |
| Grandparent process | `C:\Windows\System32\inetsrv\w3wp.exe` |

### Observed Commands

- `dir`
- `hostname`
- `whoami /priv`
- `net group "Domain Admins" /domain`
- `nltest /dclist:tryhackme.thm`

### Observed Process Hierarchy

```text
w3wp.exe
  └── revshell.exe
        └── cmd.exe
```

### My Analyst Report

On 27 March 2026 at 19:56, suspicious command execution was detected under the `NT AUTHORITY\SYSTEM` account on `DMZ-MSEXCHANGE-2013`, running Windows Server 2012 R2.

Multiple system and domain discovery commands were executed. The command prompt was launched by the parent process `C:\Users\Public\revshell.exe`, which was located in the Public folder.

I also found the grandparent process, `C:\Windows\System32\inetsrv\w3wp.exe`, suspicious in the context of this process chain.

The activity requires escalation and communication with the IT team to verify whether it was associated with authorised administrative activity or legitimate scripts.

### Reason for Escalation

- Multiple system and domain enumeration commands.
- Commands executed with SYSTEM privileges.
- Suspicious parent executable located in a public directory.
- Unusual relationship between the IIS worker process and the command prompt.

**Assessment:** Suspected unauthorised discovery activity; possible host compromise. Further investigation required.

## 4. Alert Escalation

I learned when an L1 analyst should hand over a case to L2, especially when:

- The available evidence suggests a serious security incident.
- Deeper forensic investigation is needed.
- Response actions, such as account resets or host isolation, may be necessary.

The alert comment, supporting evidence and preliminary verdict should be available to the analyst receiving the case.

## 5. SOC Communication

I learned the importance of:

- Following the escalation chain when urgent support is unavailable.
- Using a trusted alternative communication channel if an account may be compromised.
- Notifying senior analysts about excessive alert volume or previously missed threats.
- Reporting unavailable or incorrectly parsed logs instead of ignoring an incomplete investigation.

## Key Learnings

- Evidence-based alert reporting.
- Phishing indicator recognition.
- Email authentication checks.
- Active Directory discovery recognition.
- Parent and grandparent process analysis.
- Alert escalation and communication.

## Reflection

This room helped me understand how to document suspicious activity clearly and explain the reasoning behind escalation. I also learned to consider process relationships and verify whether suspicious commands are part of legitimate IT activity.

---

*All investigations were performed in an authorised, simulated TryHackMe training environment.*

[Back to SOC Journey](../README.md)
