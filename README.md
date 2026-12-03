# Penetration Testing Report (Incident Response & Cyber Threat Intel)

A vulnerability assessment and penetration testing report conducted between **March 29 and April 8, 2025** (Report dated **April 8, 2025**) covering network reconnaissance, automated vulnerability scanning with Nessus, and targeted exploitation/verification against a lab target environment.

> **Disclaimer:** This assessment was performed in a controlled/lab environment (`192.168.58.0/24`) during the testing window noted above. Findings reflect a point-in-time snapshot and are intended for educational, defensive, and remediation reference purposes only.

---

## Scope & Methodology

- **In Scope:** Victim machine (`192.168.58.128`), web applications, Kali Linux attacker machine (`192.168.58.254`), and local network (`192.168.58.0/24`).
- **Out of Scope:** `sqlmap`, MySQL-specific vulnerabilities, SMB/Samba and FTP, and GRUB loader.
- **Tools Used:** `netdiscover`, `nmap` (`-sV`, `--script ssl-cert`), **Nessus** (v10.8.3, Basic Network Scan / CVSS v3.0), `arpspoof`, `iptables`, `sslstrip`, **Bettercap** (v2.33.0), `openssl`, `sslsplit`, and **Metasploit Framework** (`msfconsole`).

---

## Scan & Finding Highlights

Nessus reported **80 total vulnerabilities** (excluding 64 informational items), with duplicates noted across findings:

| Severity | Nessus Count | Key Highlighted Findings |
| :--- | :---: | :--- |
| **Critical** | 3 | `20007` – SSL Version 2 and 3 Protocol Detection; `58987` – PHP Unsupported Version Detection |
| **High** | 35 | `58988` – PHP CGI Query String Code Execution; `35291` – SSL Certificate Signed Using Weak Hashing Algorithm (`md5WithRSAEncryption`); legacy PHP & SSH findings |
| **Medium** | 31 | `42880` – SSL/TLS Renegotiation Handshakes MiTM Plaintext Data Injection; `35750` – PHP `< 5.2.9` Multiple Vulnerabilities; `57582` – SSL Self-Signed Certificate |
| **Low** | 11 | `10114` – ICMP Timestamp Request Disclosure; legacy PHP & SSH/SSL cipher findings |

**Overall Risk Rating:** **Moderate to High**

---

## Key Testing & Verification Notes

- **Reconnaissance & Service Enumeration:** Identified target host `192.168.58.128` running services including SSH (`22/tcp`), HTTP (`80/tcp`, Apache 2.0.40), `rpcbind` (`111/tcp`), HTTPS (`443/tcp`, Apache 2.0.40), MySQL (`3306/tcp`), and `status` (`32768/tcp`).
- **SSL/TLS & MitM Testing:** Verified weak/self-signed certificate attributes (`md5WithRSAEncryption`, `localhost.localdomain`) and tested ARP spoofing, traffic redirection, SSL stripping, and Bettercap/SSLsplit interception workflows.
- **Exploit Verification:** Tested Metasploit modules (including `auxiliary/scanner/ssl/openssl_heartbleed`, `exploit/unix/webapp/projectsend_upload_exec`, and `exploit/unix/ftp/vsftpd_234_backdoor`), documenting where target configurations or service states prevented exploitation.

---

## Core Recommendations

1. **Patch & Upgrade Software:** Update outdated PHP, web server, and system packages to supported versions.
2. **Enforce Strong TLS:** Disable SSLv2/SSLv3 and weak ciphers/hashing algorithms; enforce modern TLS and full HTTPS adoption.
3. **Deploy Defense-in-Depth:** Implement a Web Application Firewall (WAF), schedule regular vulnerability scans/audits, and maintain secure, regular backups.

---

## Repository Contents

- `Pentesting Report.pdf` — Full penetration testing report including executive summary, scope, Nessus findings, step-by-step command/console outputs, and remediation recommendations.
