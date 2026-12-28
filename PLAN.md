
# ARBITER — Project Plan

**Project:** Evidence-Grounded AI-Assisted SOC Investigation  
**Author:** Harshit Pandya  
**Duration:** 14 Days

## 1. Objective

Build a controlled security investigation lab with two realistic scenarios.

Investigate both scenarios manually using Splunk and security tools.

Then use a local AI assistant to investigate the exact same evidence.

Compare investigation accuracy, evidence quality and time taken.

The goal is to demonstrate how AI can make SOC investigations more efficient while keeping the human analyst in control.

## 2. Lab Architecture

### Attacker
- Kali Linux
- Nmap
- Atomic Red Team (for controlled Windows tests)

### Target
- Windows 11
- Sysmon
- Windows Security Logs
- PowerShell Logging

### SIEM
- Splunk Enterprise
- Splunk Universal Forwarder
- SPL

### Network Investigation
- tcpdump
- Wireshark
- Suricata
- Zeek (optional)

### Detection
- Sigma
- Suricata Rules

### AI Investigation
- Python
- Ollama
- Qwen3 4B
- Pydantic

## 3. Scenario 1 — Network Reconnaissance

### Simulation
Use Kali Linux and Nmap to perform a controlled network scan against the Windows lab machine.

### Investigation Tools
- tcpdump
- Wireshark
- Suricata
- Zeek (optional)
- Splunk

### Investigation Objectives
- Identify source and destination IP addresses.
- Identify scanned ports.
- Analyse TCP connection attempts.
- Identify suspicious scanning patterns.
- Review network detection alerts.
- Reconstruct the activity timeline.
- Determine whether the activity was authorised.

MITRE ATT&CK:
- T1046 — Network Service Discovery

## 4. Scenario 2 — PowerShell Execution and Persistence

### Simulation
Use controlled Atomic Red Team tests to simulate:
- PowerShell execution.
- Scheduled task creation.

Use harmless test commands and a disposable Windows VM.

### Investigation Tools
- Sysmon
- Windows Event Viewer
- PowerShell Logging
- Splunk
- SPL
- Sigma

### Investigation Objectives
- Identify the user executing PowerShell.
- Investigate parent and child processes.
- Examine PowerShell script-block events.
- Identify scheduled-task creation.
- Correlate events using timestamps.
- Determine whether activity is malicious or legitimate.

MITRE ATT&CK:
- T1059.001 — PowerShell
- T1053.005 — Scheduled Task

## 5. Manual SOC Investigation

For both scenarios:
1. Investigate the available alerts and logs.
2. Search and correlate evidence in Splunk.
3. Build a chronological timeline.
4. Map confirmed activity to MITRE ATT&CK.
5. Determine the incident verdict.
6. Recommend appropriate response actions.
7. Write an incident report.

## 6. AI SOC Investigation

Build a local Python-based AI investigation assistant.

Workflow:
1. Export evidence from Splunk.
2. Convert evidence into structured JSON.
3. Provide the evidence to the local LLM.
4. Generate a structured investigation report.
5. Validate evidence references using Python.
6. Review and correct the AI report manually.

The AI must not independently execute response actions.

## 7. Evidence Validator

The Python validator must check:
- Evidence ID exists.
- Case ID matches.
- Host information matches.
- Cited fields exist.
- Quoted field values match original evidence.

Create tests for valid evidence, fabricated IDs and altered values.

## 8. Performance Comparison

Compare manual and AI-assisted investigation using:
- Verdict accuracy.
- Evidence accuracy.
- Investigation time.
- Unsupported claims.
- Human corrections required.

Both tracks must use exactly the same evidence.

## 9. Safety Rules

- Use isolated virtual machines.
- Use Host-Only or Internal networking.
- Never scan public IP addresses.
- Never use real credentials or personal data.
- Keep Microsoft Defender enabled.
- Review Atomic Red Team tests before execution.
- Keep ground truth separate from AI evidence.

## 10. Final Deliverables

- Two controlled security scenarios.
- Network PCAP evidence.
- Windows event evidence.
- Splunk investigation queries.
- Detection rules.
- Two manual investigation reports.
- Two raw AI investigation reports.
- Two human-verified AI reports.
- Python evidence validator and tests.
- Final comparison.
- GitHub README and demonstration.

## 11. Project Limitation

This is a small, self-designed lab experiment with two controlled scenarios.

Results will only represent these two investigations and will not be presented as general proof of AI or human SOC performance.
