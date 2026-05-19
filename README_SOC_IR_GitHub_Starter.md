# SOC Incident Response Notes

## About This Repository

This repository contains practical Security Operations Center (SOC) and Incident Response (IR) notes based on real-world operational workflows and cybersecurity experience.

Topics include:
- Phishing investigations
- Endpoint detection and response (EDR)
- SIEM alert analysis
- Vulnerability remediation coordination
- Threat triage
- Incident escalation workflows
- Basic cloud security observations

---

# Phishing Investigation Workflow

## 1. Initial Alert Review

Common phishing indicators:
- Suspicious sender domain
- Urgent financial or credential requests
- Fake Microsoft 365 notifications
- Unexpected attachments
- URL obfuscation
- QR-code phishing attempts

Initial validation steps:
- Review email headers
- Check SPF/DKIM/DMARC results
- Identify sender reputation
- Analyze embedded URLs
- Determine whether credentials may have been submitted

---

## 2. User Impact Assessment

Determine:
- Did the user click the link?
- Was a password entered?
- Was MFA enabled?
- Were files downloaded?
- Was remote access initiated?

Critical response actions:
- Immediate password reset
- Session/token revocation
- MFA re-enforcement
- User communication

---

## 3. Endpoint Investigation

Review:
- EDR alerts
- Suspicious process execution
- PowerShell activity
- Browser downloads
- Persistence mechanisms
- Network connections

Example EDR focus areas:
- Encoded PowerShell commands
- Unusual parent-child processes
- External IP communications
- Credential dumping behavior

---

## 4. SIEM Investigation

Correlate:
- Authentication logs
- VPN access
- Geographic anomalies
- Impossible travel alerts
- Privilege escalation events
- Mailbox access patterns

Example Splunk searches:
```spl
index=o365 sourcetype=azure:signin
| stats count by user, src_ip, country
```

```spl
index=security EventCode=4625
| stats count by Account_Name, Source_Network_Address
```

---

## 5. Containment Actions

Potential containment actions:
- Disable affected accounts
- Block malicious domains/IPs
- Isolate endpoints
- Remove inbox rules
- Terminate suspicious sessions

---

## 6. Recovery & Lessons Learned

After remediation:
- Verify account integrity
- Review persistence mechanisms
- Monitor for re-entry attempts
- Conduct user awareness follow-up
- Update detection rules if needed

---

# Vulnerability Management Notes

Typical remediation workflow:
1. Discovery
2. Risk validation
3. Asset identification
4. Business impact assessment
5. Patch coordination
6. Remediation verification
7. Reporting and metrics tracking

Risk prioritization considerations:
- CVSS score
- Internet exposure
- Critical assets
- Exploit availability
- Business impact
- Regulatory requirements

---

# Tools Referenced

## SIEM
- Splunk
- QRadar
- LogRhythm

## EDR/XDR
- CrowdStrike Falcon
- SentinelOne

## Vulnerability Management
- Rapid7
- Tenable

## Cloud & Identity
- AWS
- Microsoft Entra ID

---

# Future Additions

Planned future additions:
- Detection engineering examples
- MITRE ATT&CK mappings
- AWS security monitoring notes
- Sigma detection rules
- Threat hunting examples
- Basic Python automation scripts

---

# Author

Hakan Ozcan  
Security Operations & Incident Response Engineer  
SOC | SIEM | EDR | Vulnerability Management | AWS
