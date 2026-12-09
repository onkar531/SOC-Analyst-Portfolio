# SOC141 – Phishing URL Detected

## 1. Incident Overview

| Field | Details |
|---|---|
| Alert ID | SOC141 |
| Alert Name | Phishing URL Detected |
| Severity | High |
| Alert Type | Proxy |
| Difficulty | Beginner |
| Incident Classification | True Positive |
| Affected User | ellie |
| Hostname | EmilyComp |
| Investigation Platform | LetsDefend |

## 2. Alert Description

A suspicious URL access was detected by the proxy monitoring system.

The investigation focused on identifying the destination domain, analyzing proxy logs, checking URL reputation and determining whether the user accessed the suspicious website.

## 3. Initial Alert Evidence

| Field | Value |
|---|---|
| Source IP | REDACTED_INTERNAL_IP |
| Destination IP | 91.189.114.8 |
| Destination Port | 80 |
| Username | REDACTED_USER |
| Source Hostname |REDACTED_HOST |
| User Agent | Chrome 79.0.3945.88 |
| Device Action | Allowed |
| Domain | mogagrocol.ru |

## 4. URL Analysis

**Suspicious Domain:** `mogagrocol.ru`

The original URL contained an employee email address as a URL parameter. This personal information has been redacted in this public report.

**Sanitized URL:**

`http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=REDACTED`

## 5. Proxy Log Investigation

The source IP was searched in LetsDefend Log Management.

The investigation identified a proxy event:

- Source IP: REDACTED_INTERNAL_IP
- Destination IP: 91.189.114.8
- Destination Port: 80
- Event Type: Proxy
- Event Time: 2021-03-22 23:53:54
- Request Status: Allowed

The proxy log confirmed that the suspicious URL was accessed from the affected endpoint.

## 6. VirusTotal Analysis

The domain was investigated using VirusTotal.

**Observed Result:**

- Domain: mogagrocol.ru
- Security Vendor Detections: 10/92
- Multiple security vendors classified the domain as Phishing or Malicious.
- Last Analysis: 14 hours ago (at the time of the captured report).

The VirusTotal findings provided supporting evidence for malicious domain classification.

## 7. Indicators of Compromise (IOCs)

| IOC Type | Indicator |
|---|---|
| Domain | mogagrocol.ru |
| Destination IP | 91.189.114.8 |
| URL | Sanitized suspicious URL |
| Source IP | Redacted internal address |

## 8. Investigation Findings

1. A high-severity phishing URL alert was generated.
2. The affected user was identified as ellie.
3. Proxy logs confirmed access to the suspicious domain.
4. The proxy action was Allowed.
5. VirusTotal reported 10/92 security vendor detections.
6. The URL contained a user email parameter.
7. The available evidence supported a malicious classification.

## 9. Incident Response

**Recommended containment action:**

Isolate the affected endpoint using the organization's approved EDR platform, subject to authorization.

Verify containment status before marking this action completed.

Additional response activities may include endpoint investigation, checking for downloaded files and reviewing related network activity.

## 10. Final Verdict

**Classification: TRUE POSITIVE**

The alert was classified as a True Positive because the proxy logs confirmed access to the suspicious URL and VirusTotal provided supporting malicious reputation evidence.

## 11. Skills Demonstrated

- SOC Alert Investigation
- Phishing URL Analysis
- Proxy Log Analysis
- SIEM / Log Management
- VirusTotal Investigation
- IOC Collection
- Incident Classification
- Endpoint Containment Concepts

## 12. Learning Outcome

This investigation improved my understanding of phishing URL detection, proxy log investigation, threat intelligence analysis and incident response workflows.

**Lab:** LetsDefend  
**Alert:** SOC141 – Phishing URL Detected
