# Interview Questions and Answers

## 1. What is vulnerability scanning?
Vulnerability scanning is the process of identifying security weaknesses in systems, networks, or applications by using automated tools.

## 2. What is a CVE?
CVE stands for Common Vulnerabilities and Exposures. It provides standardized identifiers for known security flaws.

## 3. How does OpenVAS work?
OpenVAS scans systems for open ports, running services, and known vulnerabilities. It then maps these findings to CVEs and generates a risk report.

## 4. What’s the difference between OpenVAS and Nessus?
- OpenVAS: Free and open-source vulnerability scanner maintained by Greenbone.
- Nessus: Commercial tool by Tenable with more frequent updates and enterprise support.

## 5. What are false positives in scanning?
False positives are vulnerabilities reported by the scanner that do not actually exist in the system.

## 6. What is an authenticated scan?
An authenticated scan uses valid system credentials (like SSH or SMB) to perform a deeper scan and detect vulnerabilities inside the system.

## 7. What types of vulnerabilities can be detected?
- Outdated software
- Misconfigurations
- Weak encryption
- Missing patches
- Exposed services

## 8. What is risk severity (low, medium, high)?
It is the classification of vulnerabilities based on their potential impact and likelihood of exploitation:
- Low: Minimal risk
- Medium: Moderate risk
- High: Severe risk requiring immediate attention

## 9. How often should scans be performed?
Scans should be performed regularly (monthly or quarterly) and after any major system changes or deployments.

## 10. How do you mitigate a high-risk finding?
- Apply security patches immediately
- Restrict access to vulnerable services
- Implement compensating security controls
- Re-scan to confirm mitigation
