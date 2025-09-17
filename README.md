# Task 5: Vulnerability Scanning with OpenVAS

## Objective
Run a full system vulnerability scan using OpenVAS (Greenbone) and generate a report of discovered CVEs.

## Tools Used
- Kali Linux
- OpenVAS / Greenbone Vulnerability Manager
- Ports: 9390 (Scanner), 9392 (Web Interface)

## Steps Performed
1. Installed and configured OpenVAS on Kali Linux.
2. Started Greenbone services and verified ports 9390/9392 were open.
3. Accessed the web interface (`https://127.0.0.1:9392`) and created a new target.
4. Launched a **Full & Fast** vulnerability scan.
5. Waited for results and exported scan report in **PDF** format.
6. Analyzed results and summarized risk findings.

## Deliverables
- `Scan_Report.pdf` → OpenVAS scan result with CVEs. (to be added by user)
- `Risk_Assessment_Summary.pdf` → Key findings and severity analysis.
- `Interview_Questions.md` → Prepared answers for evaluation.

## Key Concepts
- Vulnerability Assessment
- CVE (Common Vulnerabilities and Exposures)
- Network Scanning
- Risk Analysis
