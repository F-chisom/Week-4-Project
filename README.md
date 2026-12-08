# Week-4-Project
Web Application Penetration Testing Result on Mediroza General Hospital Patient Portal.
Authorized penetration test of a training-lab hospital patient portal (Networkwalks Cybersecurity Program), covering authentication-bypass exploitation, encrypted-document cracking, and server-side data exposure.

⚠️ Disclaimer

All activities in this repository were performed only against a lab environment that I had explicit, written permission to test (Networkwalks training infrastructure). Nothing here was run against a real hospital, a production system, or any system I did not have authorization to assess. This content is shared for educational and portfolio purposes only. Do not use any technique, payload, or finding in this repository against a system you do not own or have explicit written authorization to test — unauthorized access is illegal in most jurisdictions even when no damage occurs.

Project Overview

This engagement simulated a real-world external attack against the Mediroza General Hospital Patient Portal (medirozahospital.com), broken into three milestones:

Milestone	Focus	Outcome
1 — Initial Access	Reconnaissance, username enumeration, SQL Injection	Full authentication bypass as admin
2 — Crack the Encryption	Password-protected patient PDF reports	All 3 reports decrypted via dictionary attack
3 — Data Exposure on the Client Server	Metadata analysis, exposed backup directory	Full database backup retrieved (staff + shareholder records)
Key Findings (Summary)
SQL Injection → Authentication Bypass — the Patient Portal login form concatenated user input directly into a SQL query, allowing login as any user (including admin) with no valid credentials.
Weak PDF Encryption — all three sampled patient pathology reports used dictionary-crackable passwords (123456, password, !@#$%^&).
Exposed Database Backup — a legacy /old/ directory with directory listing enabled exposed a full MySQL backup containing staff national ID numbers, salaries, and shareholder financial records, with no authentication required.
Supporting issues — username enumeration via differential login errors, sensitive paths disclosed in robots.txt, and internal metadata (author, comments, backend software versions) leaking from exported PDFs.

Full technical detail, step-by-step reproduction, screenshots, risk ratings, and remediation guidance are in the report (see below).

Tools Used

Kali Linux · curl · Firefox · manual SQL Injection · pdf2john/hashcat-compatible hash extraction · dictionary password cracking · qpdf · exiftool · wget

Repository Contents
.
├── README.md
├── Mediroza_Pentest_Report.pdf     # Full penetration testing report (findings, risk ratings, recommendations, evidence)
└── evidence/                       # Supporting screenshots referenced in the report
Risk Rating Summary
#	Finding	Risk Level
1	SQL Injection → authentication bypass	🔴 Critical

2	Public database backup exposed (/old/)	🔴 Critical

3	Weak, dictionary-crackable PDF passwords	🟠 High

4	Username enumeration	🟡 Medium

5	Sensitive paths disclosed via robots.txt	🟢 Low

6	PDF metadata leakage	🟢 Low

Author

Jonathan Favour Chisom Cybersecurity Analyst / Threat Intelligence Analyst BSc Cybersecurity · Networkwalks Cybersecurity Program LinkedIn

License / Usage

This repository is for educational and portfolio demonstration only. See Disclaimer above.
