# SOC Workbooks and Lookups

- **Platform:** TryHackMe
- **Learning Path:** SOC Level 1
- **Date:** 31 December 2026
- **Status:** Completed

## Room Overview

In this room, I learned how SOC analysts use corporate resources, inventories and investigation workbooks to perform structured alert triage and reach evidence-based verdicts.

## 1. Assets and Identities

### Identity Inventory

An identity inventory contains information about corporate users and service accounts.

Information available includes:

- Username
- Department
- Job role
- Account privileges
- Contact information
- Employee location

This information helps analysts determine whether a user's activity is expected or suspicious.

### Asset Inventory

An asset inventory contains information about computing resources within an organisation.

Information available includes:

- Hostname
- IP address
- Operating system
- Asset owner
- Server purpose
- Asset criticality

Understanding the purpose of an affected asset helps determine the severity and legitimacy of an alert.

## 2. Network Diagrams

Network diagrams provide a visual representation of an organisation's network infrastructure.

They help SOC analysts identify:

- Internal and external networks
- Subnets
- Firewalls
- VPN services
- Critical servers
- Network segmentation
- Communication between systems

I learned that understanding the network context is important before determining whether network activity is malicious.

## 3. SOC Workbooks

A SOC workbook is a structured investigation guide that helps analysts follow a consistent procedure while handling security alerts.

### Main Stages

1. **Enrichment:** Gather information about affected users, assets and indicators using corporate lookups and threat intelligence.
2. **Investigation:** Analyse collected information and correlate it with SIEM logs to determine a verdict.
3. **Escalation:** Escalate malicious activity or document and close benign alerts.

Workbooks reduce investigation time and help analysts avoid missing important steps.

## 4. Practical Workbook 1 - Suspicious Email Investigation

I also prepared my own handwritten workbook for investigating suspicious emails.

### Investigation Procedure

1. Assign the alert to myself.
2. Analyse SPF, DKIM and DMARC authentication results.
3. Check the reputation of the sender's email address and domain.
4. Investigate the email content and attachments.
5. Perform file hash analysis and check attachment reputation.
6. Determine whether the email is malicious or benign.

### Evidence Collection

- Sender email address
- Recipient email address
- Source and destination IP addresses, where available
- Email subject
- Attachment name and file type
- File hash
- Suspicious URLs
- Email headers
- Investigation timestamp

### Final Action

- If malicious, collect evidence, prepare an investigation report and escalate to L2.
- If benign, document why the email is not malicious and close the alert.
- If inconclusive, request further investigation.

## 5. Practical Workbook 2 - Suspicious PowerShell Execution

PowerShell is a legitimate Windows administration tool, but it can also be abused by attackers to execute malicious commands and download payloads.

### Investigation Procedure

1. Assign the alert to myself.
2. Identify the affected endpoint and user account.
3. Examine the PowerShell command that was executed.
4. Investigate any suspicious URLs or downloaded files.
5. Perform threat intelligence and file reputation checks.
6. Investigate parent and child processes.
7. Correlate the available endpoint and SIEM logs.
8. Determine whether the execution was legitimate or malicious.

### Evidence Collection

- Affected hostname
- User account
- PowerShell command
- Parent and child processes
- Downloaded file details
- File hashes
- Associated URLs and IP addresses
- Execution timestamp

### Final Action

- If malicious, document all findings and escalate the alert to L2.
- If legitimate administrative activity, document the justification and close the alert.

### What I Learned

PowerShell execution alone does not indicate malicious activity. The command, process hierarchy, user context and associated network activity must be investigated before reaching a verdict.

## 6. Practical Workbook 3 - Network Scanning Investigation

Network scanning can indicate reconnaissance activity, but it can also be performed by authorised vulnerability scanners and network administrators.

### Investigation Procedure

1. Assign the alert to myself.
2. Identify the source and destination IP addresses.
3. Use the asset inventory to identify the affected systems.
4. Refer to the network diagram to understand the network segments.
5. Identify the destination ports contacted during the scanning activity.
6. Determine which services are associated with those ports.
7. Check whether the source is an authorised corporate vulnerability scanner.
8. Correlate network activity with available SIEM logs.
9. Determine whether the activity is expected or suspicious.

### Evidence Collection

- Source IP address
- Destination IP addresses
- Destination ports
- Associated services
- Affected assets
- Network segments
- Scanning time range
- Relevant firewall and network logs

### Final Action

- If unauthorised or suspicious, collect supporting evidence and escalate to L2.
- If authorised, document the findings and close the alert.
- Recommend detection rule tuning if legitimate scanning repeatedly generates unnecessary alerts.

### What I Learned

Network alerts cannot be investigated properly using IP addresses alone. Asset inventories, network diagrams and knowledge of authorised corporate activities are important for determining the correct verdict.

## 7. General SOC Investigation Workflow

```mermaid
flowchart TD
    A[Receive Alert] --> B[Assign Alert]
    B --> C[Enrichment]
    C --> D[Investigate Activity]
    D --> E[Correlate SIEM Logs]
    E --> F{Determine Verdict}
    F -->|Malicious| G[Collect Supporting Evidence]
    G --> H[Prepare Investigation Report]
    H --> I[Escalate to SOC L2]
    F -->|Benign| J[Document Justification]
    J --> K[Close Alert]
    F -->|Inconclusive| L[Further Investigation]
```

## 8. Key Learning Outcomes

- Understanding corporate asset and identity inventories.
- Reading corporate network diagrams.
- Performing alert enrichment.
- Creating structured SOC investigation workbooks.
- Investigating suspicious emails.
- Investigating suspicious PowerShell execution.
- Investigating network scanning activity.
- Differentiating true positives and false positives.
- Understanding alert escalation and closure procedures.
- Documenting investigation findings.

## Skills Developed

- SOC Alert Triage
- Threat Intelligence
- Email Investigation
- Endpoint Investigation
- Network Traffic Investigation
- Process Analysis
- Asset and Identity Enrichment
- Evidence Collection
- SIEM Log Correlation
- Security Documentation

## Conclusion

After completing this room, I understood how corporate resources and investigation workbooks help SOC L1 analysts investigate security alerts more efficiently.

Completing three different workbooks helped me understand how investigation procedures change depending on the type of alert.

I also learned that collecting sufficient evidence and understanding the corporate environment are important before declaring any activity malicious.

## Room Reference

[TryHackMe - SOC Workbooks and Lookups](https://tryhackme.com/room/socworkbookslookups)
