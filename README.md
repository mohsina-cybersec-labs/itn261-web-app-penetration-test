# Web Application Penetration Test: DVWA

An authorized, lab-based web application penetration test against the Damn Vulnerable Web Application (DVWA). The assessment follows a standard four-phase methodology and documents two confirmed high-impact vulnerabilities with evidence, severity ratings, and remediation guidance.

Completed for ITN 261 (Network Attacks, Computer Crime and Hacking). This repository is a cleaned and corrected version of the original coursework, revised after a review of the raw scan and exploitation output. See [Limitations and Corrections](#limitations-and-corrections).

---

## Summary

| | |
|---|---|
| **Target** | DVWA on Apache httpd 2.4.66 (Debian), MySQL backend |
| **Attacker platform** | Kali Linux (Parallels VM, Apple Silicon host) |
| **Methodology** | Reconnaissance, Enumeration, Vulnerability Analysis, Exploitation |
| **Tools** | `ip`, `netdiscover`, Nmap 7.95, Firefox, DVWA |
| **Findings** | 2 confirmed (1 Critical, 1 High), 1 informational |

---

## Findings

| # | Finding | Severity | CVSS 3.1 | Classification |
|---|---|---|---|---|
| 1 | OS Command Injection | **Critical** | 9.8 | CWE-78 |
| 2 | SQL Injection | **High** | 8.8 | CWE-89 |
| 3 | Exposed `/server-status/` page | Informational | N/A | CWE-200 |

### 1. OS Command Injection (CWE-78)

The DVWA ping utility passes user input directly into an OS command without sanitization. Appending a shell command separator to the IP field runs arbitrary commands as the web server account.

- **Payload:** `172.0.0.1; whoami`
- **Result:** The ping to the unroutable address `172.0.0.1` failed with 100% packet loss, but the appended `whoami` still executed and returned `www-data`. The command running despite the failed ping is direct proof of injection.
- **Impact:** Command execution as the web service account, a common first step toward full host compromise.
- **Remediation:** Avoid shell calls for network operations, use safe parameterized APIs, validate the input field against an IP allowlist, and run the service with least privilege.

### 2. SQL Injection (CWE-89)

The user ID field is placed into a SQL query without parameterization. An always-true condition alters the query logic and returns every row.

- **Payload:** `1' OR '1'='1`
- **Result:** The application returned all five accounts from the users table instead of a single record.
- **Impact:** Exposure of database contents including credentials and personal data; a leading cause of breaches.
- **Remediation:** Use parameterized queries and prepared statements, validate input, and apply least privilege to the database account.
- **Note on severity:** Rated High (8.8) rather than 9.8 because DVWA requires an authenticated session to reach the page (Privileges Required: Low).

### 3. Exposed Server Status Page (Informational)

The Nmap vulnerability scan flagged an accessible `/server-status/` path (Apache mod_status), which can disclose operational detail useful for reconnaissance. Identified but not pursued; the environment was decommissioned before follow-up. Restrict or disable mod_status in production.

---

## Key Insight

The automated Nmap vulnerability scan reported no XSS and no CSRF and did **not** flag either injection flaw, yet both were fully exploitable by hand. Automated scanning is a starting point, not a substitute for manual testing.

---

## Repository Structure

```
.
├── README.md
├── report/
│   └── ITN261-Penetration-Test-Report.pdf   Full report with findings and remediation
├── presentation/
│   └── ITN261-Presentation.pptx             Slide deck with speaker notes
└── evidence/
    ├── 01-target-enumeration-nmap-sv.png    nmap -sV, port 80 Apache
    ├── 02-host-discovery-netdiscover.png    netdiscover, NAT gateway
    ├── 03-os-fingerprint-nmap-a.png         nmap -A, Linux fingerprint
    ├── 04-vulnerability-scan-nmap-vuln.png  nmap --script vuln
    ├── 05-loopback-port-scan.png            nmap 127.0.0.1, ports 80 and 3306
    ├── 06-sql-injection-exploitation.png    full user table dumped
    └── 07-command-injection-exploitation.png  www-data returned
```

---

## Limitations and Corrections

**Limitations**

- **Single host.** The attacker platform and target ran on the same machine, so no network boundary was crossed. The `netdiscover` result (only the NAT gateway) confirms this.
- **Training target.** DVWA is intentionally vulnerable; the work demonstrates testing and reporting process rather than novel discovery.
- **Not exhaustive.** Exploitation was manual against two known modules.
- **Environment decommissioned.** Screenshots are the complete evidence set; the `/server-status/` lead could not be pursued.

**Corrections from the original submission**

| Original statement | Correction |
|---|---|
| Netdiscover identified `10.211.55.2` as the DVWA system | `10.211.55.2` is the Parallels NAT gateway; DVWA ran on `10.211.55.4`, the same host as the attacker |
| The target service scan revealed ports 80 and 3306 | `nmap -sV` on the target showed only port 80; 3306 came from a separate scan of `127.0.0.1` |
| A reverse shell was established (whoami, id, uname) | No reverse shell. Command injection returned output directly in the HTTP response, which is command execution, not an interactive session |

---

## Disclaimer

All testing was performed against a target owned and controlled by the author, in an isolated environment with no exposure to the public internet. The techniques shown are for educational and authorized security testing only.
