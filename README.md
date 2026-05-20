# Day 27: EDR and XDR Monitoring

## Overview

This project explains how Security Operations Center (SOC) analysts use EDR (Endpoint Detection and Response) and XDR (Extended Detection and Response) platforms to detect, investigate, and respond to cyber threats in enterprise environments.

Modern SOC teams rely on EDR and XDR solutions to improve visibility, accelerate threat detection, and strengthen incident response capabilities across endpoints, networks, cloud environments, and email systems.

---

# Objective

The objective of this session is to understand how SOC teams use EDR and XDR technologies to monitor endpoint activity, detect suspicious behavior, investigate security incidents, and improve threat response efficiency.

By the end of this session, learners will be able to:

- Understand the concept of EDR and XDR
- Differentiate EDR and XDR platforms
- Learn common threats detected by EDR/XDR
- Understand detection and monitoring techniques
- Analyze malware investigation scenarios
- Understand SOC workflows using EDR/XDR
- Learn SOC analyst responsibilities
- Recommend response and mitigation strategies

---

# What is EDR?

EDR stands for **Endpoint Detection and Response**.

EDR is a security solution designed to monitor, detect, investigate, and respond to suspicious activities occurring on endpoints such as:

- Laptops
- Desktops
- Servers
- Workstations
- Virtual machines

EDR platforms continuously collect endpoint telemetry and analyze system behavior to detect malicious activity.

---

# Key Functions of EDR

EDR solutions help organizations:

- Monitor endpoint activity
- Detect malware execution
- Identify suspicious processes
- Investigate attacks
- Perform incident response
- Isolate compromised devices
- Collect forensic evidence

---

# What is XDR?

XDR stands for **Extended Detection and Response**.

XDR extends detection capabilities beyond endpoints by integrating telemetry from multiple security layers into a centralized platform.

---

# XDR Data Sources

XDR platforms collect and correlate data from:

- Endpoints
- Email systems
- Cloud environments
- Firewalls
- SIEM platforms
- Identity systems
- Network devices
- Threat intelligence feeds

---

# Purpose of XDR

XDR helps organizations:

- Improve threat visibility
- Correlate multi-source events
- Detect sophisticated attacks
- Reduce alert fatigue
- Accelerate incident response
- Improve SOC efficiency

---

# EDR vs XDR

| Feature | EDR | XDR |
|---|---|---|
| Focus Area | Endpoint Security | Cross-platform Security |
| Data Sources | Endpoint telemetry | Endpoint, network, email, cloud |
| Detection Scope | Endpoint focused | Enterprise-wide visibility |
| Correlation | Limited | Advanced correlation |
| Investigation | Endpoint investigation | Multi-source investigation |
| Threat Visibility | Device-level | Organization-wide |
| Response Capability | Endpoint response | Centralized response |

---

# Common Threats Detected by EDR/XDR

EDR and XDR platforms help detect various cyber threats.

---

## 1. Malware Execution

Malicious software execution is one of the most common threats detected.

### Indicators

- Suspicious executable files
- Unusual process activity
- Malicious scripts
- File encryption behavior

### Risks

- System compromise
- Data theft
- Ransomware deployment

---

## 2. Ransomware Behavior

EDR/XDR platforms monitor for ransomware indicators.

### Detection Indicators

- Mass file encryption
- Rapid file modifications
- Shadow copy deletion
- Backup service termination

### Example

```text
vssadmin delete shadows
```

---

## 3. Credential Theft

Attackers attempt to steal credentials using malicious tools and techniques.

### Indicators

- Credential dumping tools
- Suspicious LSASS access
- Password dumping activity
- Unauthorized authentication attempts

### Risks

- Account compromise
- Privilege escalation
- Lateral movement

---

## 4. Suspicious PowerShell Activity

PowerShell is commonly abused by attackers.

### Detection Indicators

- Encoded PowerShell commands
- Obfuscated scripts
- File downloads via PowerShell
- Remote command execution

### Example

```text
powershell.exe -EncodedCommand <Base64_String>
```

---

## 5. Lateral Movement

Attackers move across systems after initial compromise.

### Indicators

- Remote execution activity
- SMB connections
- Administrative tool abuse
- Unusual authentication behavior

### Risks

- Enterprise-wide compromise
- Domain controller access
- Data exfiltration

---

# Example Investigation

## Alert

```text
Encoded PowerShell execution detected
```

---

## Findings

- Suspicious process activity
- External malicious connection
- PowerShell downloading files
- Unusual outbound traffic

---

## Step-by-Step Investigation

### Step 1: Review Endpoint Alert

SOC analysts review:

- Process execution history
- Parent-child process relationships
- User activity
- Command-line arguments

---

### Step 2: Analyze PowerShell Activity

Analysts investigate:

- Encoded commands
- Downloaded payloads
- Obfuscated scripts
- Execution source

### Finding

Malicious PowerShell commands were executed on the endpoint.

---

### Step 3: Investigate Network Connections

SOC teams review:

- External IP connections
- DNS requests
- Command-and-control communication
- Threat intelligence matches

### Finding

The endpoint communicated with a known malicious IP address.

---

### Step 4: Determine Risk

The activity suggests:

- Possible malware infection
- Remote payload execution
- Command-and-control communication

---

## Analysis Result

```text
Possible Malware Infection Detected
```

## Risk Level

```text
HIGH
```

---

# Detection Techniques

EDR and XDR platforms use multiple detection methods.

---

## 1. Behavioral Analysis

Behavioral analysis identifies suspicious behavior patterns instead of relying only on known signatures.

### Examples

- Unusual process behavior
- Abnormal file activity
- Suspicious user actions
- Privilege escalation attempts

### Benefits

- Detects unknown threats
- Identifies zero-day attacks
- Detects fileless malware

---

## 2. IOC Matching

EDR/XDR platforms compare activity against known Indicators of Compromise (IOCs).

### Common IOCs

- Malicious IPs
- File hashes
- Suspicious domains
- Malware signatures

### Purpose

Identify known malicious activity quickly.

---

## 3. Process Monitoring

Processes running on endpoints are continuously monitored.

### Detection Focus

- Suspicious child processes
- Unauthorized executions
- Script-based attacks
- Privilege escalation attempts

---

## 4. File Activity Analysis

Security tools monitor file-related activity.

### Indicators

- File encryption
- Rapid modifications
- Suspicious downloads
- Unauthorized file access

---

# SOC Workflow Using EDR/XDR

```text
Endpoint Activity
        ↓
EDR/XDR Detection
        ↓
Alert Triggered
        ↓
SOC Investigation
```

---

# Workflow Explanation

## 1. Endpoint Activity

An endpoint performs suspicious actions.

### Examples

- Encoded PowerShell execution
- Malware execution
- Suspicious file modification
- Credential dumping

---

## 2. EDR/XDR Detection

The EDR/XDR platform detects abnormal behavior using:

- Behavioral analytics
- IOC matching
- Threat intelligence
- Correlation rules

---

## 3. Alert Triggered

A security alert is generated and sent to the SOC.

### Alert Examples

- Malware detected
- Suspicious PowerShell execution
- Credential theft attempt
- Ransomware activity

---

## 4. SOC Investigation

SOC analysts investigate:

- Endpoint logs
- User activity
- Network connections
- Process behavior
- Threat intelligence context

---

# SOC Team Responsibilities

## L1 Analyst – Monitoring & Triage

### Responsibilities

- Monitor EDR/XDR alerts
- Validate suspicious activity
- Perform initial triage
- Escalate incidents

### Examples

- Monitoring malware alerts
- Reviewing endpoint detections
- Checking alert severity

---

## L2 Analyst – Investigation & Response

### Responsibilities

- Investigate suspicious behavior
- Analyze endpoint activity
- Perform containment actions
- Confirm compromise

### Examples

- Malware analysis
- Log investigation
- Threat validation
- Endpoint isolation

---

## L3 Analyst – Detection Engineering & Threat Hunting

### Responsibilities

- Improve detection logic
- Tune EDR/XDR rules
- Develop threat hunting queries
- Integrate threat intelligence

### Examples

- Detection engineering
- Behavioral rule tuning
- Advanced threat hunting
- Malware research

---

# Malware Detection Scenario Analysis

## Scenario

```text
Encoded PowerShell execution followed by external malicious communication detected on an endpoint.
```

---

## Why is this Suspicious?

This may indicate:

- Malware infection
- Fileless attack
- Remote command execution
- Payload download activity
- Attacker persistence

---

## Recommended Investigation

SOC analysts should:

- Identify affected endpoint
- Review PowerShell logs
- Analyze running processes
- Check network communication
- Investigate downloaded files
- Review user activity

---

# Response & Mitigation Strategies

## Immediate Response Actions

- Isolate affected endpoints
- Block malicious IP addresses
- Terminate malicious processes
- Disable compromised accounts

---

## Investigation

SOC teams should:

- Analyze endpoint logs
- Review PowerShell activity
- Investigate network traffic
- Correlate SIEM alerts
- Check for lateral movement

---

## Containment

Containment activities include:

- Quarantine infected devices
- Restrict malicious communication
- Prevent lateral movement
- Remove malicious files

---

## Recovery

Recovery steps include:

- Restore clean backups
- Rebuild compromised systems
- Apply security patches
- Reset credentials
- Validate system integrity

---

## Prevention

Organizations should:

- Deploy EDR/XDR solutions
- Enable behavioral monitoring
- Restrict PowerShell abuse
- Apply security patches regularly
- Conduct phishing awareness training
- Integrate SIEM with EDR/XDR
- Enable Multi-Factor Authentication (MFA)

---

# Assignment

## 1. Explain EDR and XDR

### EDR

Endpoint Detection and Response (EDR) is a security solution that monitors endpoint activities to detect, investigate, and respond to suspicious behavior and cyber threats.

### XDR

Extended Detection and Response (XDR) is an advanced security platform that combines endpoint, network, cloud, email, and identity telemetry for centralized threat detection and response.

---

## 2. Differentiate EDR vs XDR

| EDR | XDR |
|---|---|
| Endpoint focused | Cross-platform focused |
| Monitors endpoint activity | Monitors multiple security layers |
| Limited correlation | Advanced event correlation |
| Device-level visibility | Organization-wide visibility |

---

## 3. Analyze Malware Detection Scenario

### Scenario

```text
Encoded PowerShell execution detected along with suspicious outbound communication.
```

### Analysis

This activity may indicate:

- Malware execution
- Fileless attack
- Payload download
- Command-and-control communication

SOC analysts should investigate endpoint behavior, isolate affected systems, and perform forensic analysis.

---

# Summary

EDR and XDR platforms are essential components of modern SOC operations that help organizations detect, investigate, and respond to cyber threats more effectively.

By using behavioral analysis, threat intelligence, IOC matching, and centralized monitoring, SOC teams can identify suspicious activity quickly and reduce the impact of cyber attacks.

Modern EDR and XDR solutions improve visibility across enterprise environments and strengthen overall incident response capabilities.

---

# Key Takeaway

EDR and XDR enable SOC teams to detect advanced cyber threats through continuous monitoring, behavioral analysis, and centralized threat correlation, improving security visibility and incident response effectiveness across enterprise environments.

# Author
Adithya Raj K R
