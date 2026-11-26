# Week4-Cybersecurity-and-Ethical-Hacking
# Mediroza General Hospital: Web Application Penetration Test

A black-box penetration test and vulnerability assessment of the Mediroza General Hospital web application, completed as part of the **Networkwalks Cybersecurity Internship (Batch B084)**.

**Author:** Tapiwanashe Ripondo
**Assessment type:** Black-box web application penetration test
**Target:** medirozahospital.com
**Report version:** 1.0 (Final)

> All testing was carried out under written authorisation and within the agreed scope. No social engineering or Denial of Service testing was performed.

---

## Overview

This project documents the full attack chain, from passive reconnaissance to the extraction of sensitive internal records. It shows how several individually serious weaknesses can combine into a major data breach.

## Scope and Methodology

The assessment followed the OWASP Testing Guide in five phases:

1. Passive reconnaissance
2. Active reconnaissance
3. Vulnerability identification
4. Exploitation
5. Reporting

## Tools Used

| Tool | Purpose |
|---|---|
| nmap | Port scanning and service detection |
| wafw00f | WAF detection |
| WhatWeb | Technology fingerprinting |
| Gobuster | Directory and file brute-forcing |
| Burp Suite | HTTP traffic interception and analysis |
| curl | HTTP header and response inspection |
| pdfcrack | PDF password recovery |
| John the Ripper | Offline hash cracking |
| ExifTool | File metadata analysis |

## Summary of Findings

| # | Finding | CVSS | Severity |
|---|---|---|---|
| 1 | SQL Injection: authentication bypass on the patient portal | 9.8 | Critical |
| 2 | Exposed database backup file (staff and shareholder data) | 9.1 | Critical |
| 3 | Weak PDF encryption passwords | 7.5 | High |
| 4 | Sensitive path disclosure via robots.txt | 5.3 | Medium |
| 5 | Directory listing enabled | 5.3 | Medium |
| 6 | Username enumeration on the login form | 5.3 | Medium |
| 7 | Verbose SQL error messages exposed to users | 3.1 | Low |

## Attack Chain at a Glance

1. **Reconnaissance:** WHOIS, DNS and port scans identified the hosting setup and a LiteSpeed WAF.
2. **Path discovery:** robots.txt revealed the `/patient/`, `/staff/` and `/old/` directories.
3. **Initial access:** SQL Injection on the patient portal login bypassed authentication.
4. **Cryptographic analysis:** Weak PDF passwords were recovered with pdfcrack and the rockyou.txt wordlist.
5. **Data exposure:** A publicly accessible database backup exposed staff and shareholder records.

## Key Recommendations

- Use parameterised queries (prepared statements) for all database interactions
- Remove database backups from public web directories
- Enforce strong passwords on all encrypted files
- Disable directory listing and remove sensitive paths from robots.txt
- Return generic authentication error messages and disable verbose error output
- Deploy and tune a Web Application Firewall
- Add multi-factor authentication and run regular penetration tests


## Skills Demonstrated

Reconnaissance and enumeration, web application security testing, vulnerability analysis, CVSS risk rating, technical documentation and remediation planning.

## Disclaimer

This project was completed for educational purposes under authorised conditions. Sensitive personal and financial data has been redacted from the evidence. Do not use these techniques against systems you do not own or have written permission to test.

## Acknowledgements

Thanks to **Networkwalks** and **Waqas Karim (CCIE)** for the guidance and practical learning opportunity.

## Connect

**Tapiwanashe Ripondo**
Email: tapsripondo@gmail.com
LinkedIn: [add your profile link]

#CyberSecurity #PenetrationTesting #VAPT #WebApplicationSecurity #EthicalHacking
