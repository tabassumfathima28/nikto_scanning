# 🔍 Nikto Web Server Vulnerability Scan

A hands-on vulnerability assessment project simulating a real-world web server security audit — from environment setup to scan execution, findings analysis, and mitigation planning.

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Tool](https://img.shields.io/badge/tool-Nikto%20v2.6.0-blue)
![Platform](https://img.shields.io/badge/platform-Kali%20Linux%20%7C%20Windows%2011-orange)

---

## 1. 📋 Project Overview

This project demonstrates a practical web server vulnerability assessment workflow using **Nikto**, an open-source web server scanner. A local **Apache** instance was deployed via **XAMPP** on a Windows 11 host and scanned from a **Kali Linux** virtual machine over a **VirtualBox Host-Only network**. The engagement covers environment setup, scan execution, output analysis, severity classification, and remediation guidance — mirroring the structure of a professional vulnerability assessment report.

---

## 2. 🎯 Objectives

- Install and configure Nikto on Kali Linux.
- Stand up a local Apache web server target using XAMPP on Windows.
- Establish network connectivity between attacker and target via a Host-Only Adapter.
- Perform baseline, output-logged, and SSL/TLS vulnerability scans against the target.
- Analyze scan output and classify findings by severity.
- Document mitigation steps for each identified issue.
- Compare Nikto's methodology against other reconnaissance tools (Nmap).

---

## 3. 🛠️ Technologies Used

| Component | Details |
|---|---|
| Attacker OS | Kali Linux (VM) |
| Target OS | Windows 11 (Host) |
| Web Server | Apache (via XAMPP) |
| Scanner | Nikto v2.6.0 |
| Networking | VirtualBox Host-Only Adapter |
| Target IP | `192.168.56.1` |
| Target Port | `80` (HTTP) |
| Output Format | Plain text (`.txt`) |

---

## 4. 🏗️ Project Architecture

```mermaid
graph LR
    A["Kali Linux VM<br/>Attacker Machine<br/>Nikto v2.6.0"] -- "VirtualBox Host-Only Adapter" --> B["Windows 11 Host<br/>Target Machine<br/>192.168.56.1"]
    B --> C["XAMPP Apache Web Server<br/>Listening on Port 80 (HTTP)"]
```

The Kali VM and Windows host communicate over an isolated Host-Only network, which keeps the assessment self-contained and prevents scan traffic from reaching external networks — a standard practice for safe, legal internal lab testing.

---

## 5. ⚙️ Installation of Nikto

Nikto ships in the Kali Linux repositories and can be installed or updated as follows:

```bash
sudo apt update
sudo apt install nikto -y
```

Verify the installation and check the version:

```bash
nikto -Version
```

**Sample expected output:**
```
+ Nikto v2.6.0
---------------------------------------------------------------------------
+ Plugins:
   @@ALLPLUGINS - dictionary, apacheusers, siebel, cgi, ...
+ Databases:
   + db_tests             : 7288 entries
   + db_variables         : 18 entries
```

---

## 6. 🌐 Setting up Apache using XAMPP

1. Download and install **XAMPP** on the Windows 11 host.
2. Launch the **XAMPP Control Panel** and start the **Apache** module.
3. Confirm the server is serving locally by browsing to `http://localhost`.
4. Identify the Host-Only Adapter IP address on the Windows host:
   ```powershell
   ipconfig
   ```
5. Ensure **Windows Defender Firewall** allows inbound traffic on port `80` for Apache/XAMPP.
6. From the Kali VM, verify connectivity to the target:
   ```bash
   ping 192.168.56.1
   curl -I http://192.168.56.1
   ```

Once connectivity is confirmed, the target is ready for scanning.

---

## 7. 🖥️ Scan Commands Used

**1. Confirm Nikto version and plugin database**
```bash
nikto -Version
```

**2. Baseline scan against the target**
```bash
nikto -h http://192.168.56.1
```

**3. Scan with output logged to file**
```bash
nikto -h http://192.168.56.1 -o nikto_scan_results.txt
```

**4. Attempted SSL/TLS scan**
```bash
nikto -h https://192.168.56.1 -ssl
```

> **Note:** The HTTPS/SSL scan (command 4) could not be completed because the local Apache instance was not configured with an SSL/TLS listener on port 443. Nikto returned a connection failure, confirming that no HTTPS service was reachable at the target address.

---

## 8. 📊 Scan Results

The baseline and output-logged scans (commands 2 and 3) completed successfully and returned findings related to missing security headers, server misconfigurations, information disclosure, and outdated software versions. Full raw output was preserved in `nikto_scan_results.txt` for reference and reporting.

The SSL scan (command 4) did not return vulnerability data since no HTTPS service was active on the target — this itself is noted as an observation rather than a finding, since HSTS/TLS-related checks are inherently HTTP-only-limited in this environment.

---

## 9. 🔬 Detailed Vulnerability Analysis

### 9.1 Missing Strict-Transport-Security Header
- **Description:** The server response did not include the `Strict-Transport-Security` (HSTS) header.
- **Risk:** Without HSTS, browsers may connect over unencrypted HTTP even when HTTPS is available, exposing sessions to downgrade and man-in-the-middle attacks.
- **Severity:** Medium
- **Mitigation:** Enable HTTPS on the server and configure the HSTS header, e.g. `Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"`.

### 9.2 Missing X-Content-Type-Options Header
- **Description:** The `X-Content-Type-Options: nosniff` header was absent from responses.
- **Risk:** Browsers may MIME-sniff content types, enabling certain content-spoofing or drive-by-download attacks.
- **Severity:** Medium
- **Mitigation:** Add `Header set X-Content-Type-Options "nosniff"` to the Apache configuration.

### 9.3 Missing Permissions-Policy Header
- **Description:** No `Permissions-Policy` header was returned to restrict browser feature access (camera, microphone, geolocation, etc.).
- **Risk:** Third-party or injected scripts could access sensitive browser APIs/features without restriction.
- **Severity:** Low
- **Mitigation:** Define an explicit policy, e.g. `Header set Permissions-Policy "geolocation=(), camera=(), microphone=()"`.

### 9.4 Missing Content-Security-Policy Header
- **Description:** No `Content-Security-Policy` (CSP) header was present.
- **Risk:** Increases exposure to Cross-Site Scripting (XSS) and data injection attacks, since browsers have no restriction on allowed content sources.
- **Severity:** Medium
- **Mitigation:** Implement a restrictive CSP, e.g. `Header set Content-Security-Policy "default-src 'self'"`, and refine per application requirements.

### 9.5 Missing Referrer-Policy Header
- **Description:** The `Referrer-Policy` header was not set.
- **Risk:** Full URLs (potentially containing sensitive query parameters) may leak to third-party sites via the `Referer` header.
- **Severity:** Low
- **Mitigation:** Add `Header set Referrer-Policy "strict-origin-when-cross-origin"`.

### 9.6 HTTP TRACE Method Enabled
- **Description:** The HTTP `TRACE` method was enabled on the server.
- **Risk:** TRACE can be leveraged in Cross-Site Tracing (XST) attacks to bypass the `HttpOnly` flag and steal cookies/session tokens via client-side scripts.
- **Severity:** Medium
- **Mitigation:** Disable the TRACE method in Apache: `TraceEnable off`.

### 9.7 Directory Indexing Enabled (`/img`, `/icons`)
- **Description:** Directory listing was enabled for the `/img` and `/icons` directories, exposing file contents without an index page.
- **Risk:** Reveals server file structure and potentially sensitive files to unauthenticated users, aiding reconnaissance for further attacks.
- **Severity:** Medium
- **Mitigation:** Disable directory indexing by setting `Options -Indexes` in the relevant Apache `<Directory>` blocks.

### 9.8 Apache Default README File Exposed
- **Description:** The default Apache/XAMPP `README` file was accessible from the web root.
- **Risk:** Confirms default/unhardened installation and can assist attackers in fingerprinting server version and configuration.
- **Severity:** Low
- **Mitigation:** Remove or restrict access to default installation files (README, default pages, sample scripts) before going live.

### 9.9 Outdated Apache, PHP, and OpenSSL Versions
- **Description:** Nikto identified outdated version banners for Apache, PHP, and OpenSSL.
- **Risk:** Outdated software versions are more likely to contain known, publicly documented CVEs that can be exploited using existing tools and exploit code.
- **Severity:** High
- **Mitigation:** Update Apache, PHP, and OpenSSL to their latest stable, supported versions and establish a regular patch management cycle.

---

## 10. 📈 Severity Classification Table

| # | Finding | Severity |
|---|---|---|
| 1 | Missing Strict-Transport-Security header | Medium |
| 2 | Missing X-Content-Type-Options header | Medium |
| 3 | Missing Permissions-Policy header | Low |
| 4 | Missing Content-Security-Policy header | Medium |
| 5 | Missing Referrer-Policy header | Low |
| 6 | HTTP TRACE method enabled | Medium |
| 7 | Directory indexing enabled (`/img`, `/icons`) | Medium |
| 8 | Apache default README file exposed | Low |
| 9 | Outdated Apache, PHP, and OpenSSL versions | **High** |

---

## 11. 🩹 Mitigation Recommendations

| Priority | Action Item |
|---|---|
| Immediate | Update Apache, PHP, and OpenSSL to current stable, supported versions. |
| Immediate | Disable the HTTP `TRACE` method (`TraceEnable off`). |
| High | Disable directory indexing (`Options -Indexes`) on all public-facing directories. |
| High | Implement security headers: `Content-Security-Policy`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`. |
| Medium | Configure HTTPS/TLS and enable `Strict-Transport-Security`. |
| Medium | Remove default installation artifacts (README files, sample pages, default icons directory exposure). |
| Ongoing | Establish a recurring patch management and vulnerability scanning schedule. |

---

## 12. 🔊 Why Nikto is Called a "Noisy Scanner"

Nikto is widely referred to as a **noisy scanner** because:

- It sends a **large volume of HTTP requests** in a short time span, with no built-in throttling by default.
- Requests use recognizable, unobfuscated signatures that are easily flagged by **IDS/IPS and WAF** solutions.
- It performs **no evasion or stealth techniques** — no request randomization, timing delays, or traffic disguising.
- Its User-Agent and request patterns are well-documented, making Nikto activity trivial to detect in server and security logs.

As a result, Nikto is best suited for **authorized internal assessments** and lab environments (as in this project) rather than covert reconnaissance.

---

## 13. ⚖️ Nikto vs Nmap

| Aspect | Nikto | Nmap |
|---|---|---|
| Primary Purpose | Web server vulnerability scanning | Network discovery & port scanning |
| Layer of Focus | Application/HTTP layer | Network/Transport layer |
| Typical Output | Misconfigurations, outdated software, dangerous files/headers | Open ports, services, OS fingerprinting |
| Stealth | Low (noisy, easily detected) | Can be tuned for stealth (timing, fragmentation) |
| Scripting/Extensibility | Plugin-based checks | NSE (Nmap Scripting Engine) for broad extensibility |
| Depth on Web Apps | Higher (web-specific checks) | Lower (limited without scripts) |
| Common Use Case | Auditing a known web server | Mapping a network/host before deeper testing |
| Typical Workflow Order | Used after target/service discovery | Used first, to discover live hosts and services |

In practice, the two tools are complementary: **Nmap** identifies live hosts and open services, while **Nikto** is then used to perform a focused audit of any discovered web servers.

---

## 14. ⚠️ Limitations of Nikto

- Relies on a **signature-based** database, so it cannot detect novel or zero-day vulnerabilities.
- Produces a **notable rate of false positives**, requiring manual verification of findings.
- Does **not exploit** vulnerabilities — it only reports potential issues.
- Lacks stealth/evasion features, making it unsuitable for covert or red-team engagements.
- Does not perform deep **authenticated** application-logic testing (e.g., business logic flaws, complex auth bypass).
- Assessment scope is limited to the **web server layer**; it does not replace full application penetration testing or tools like Burp Suite/OWASP ZAP for in-depth web app testing.
- No built-in CVSS scoring — severity must be manually assessed and prioritized, as done in this project.

---

## 15. 🖼️ Screenshots

> Screenshots to be added during report finalization.

**XAMPP Apache Running**
`[Insert screenshot of XAMPP Control Panel with Apache module running]`

**Nikto Version**
`[Insert screenshot of `nikto -Version` output]`

**Nikto Scan Output**
`[Insert screenshot of Nikto scan results against http://192.168.56.1]`

---

## 16. 🎓 Learning Outcomes

- Gained hands-on experience configuring a cross-platform lab environment (Kali Linux + Windows/XAMPP) for security testing.
- Learned to install, configure, and operate Nikto for web server vulnerability scanning.
- Developed skills in interpreting scanner output and translating raw findings into a severity-classified report.
- Understood the practical difference between network-layer tools (Nmap) and application-layer tools (Nikto).
- Learned why certain security headers matter and how their absence introduces real-world risk.
- Understood the operational trade-offs of noisy vs. stealthy scanning tools in a security assessment context.

---

## 17. ✅ Conclusion

This project simulated a realistic, contained vulnerability assessment against a locally hosted Apache web server, using Nikto as the primary scanning tool. The assessment surfaced nine distinct findings spanning missing security headers, server misconfigurations, information disclosure, and outdated software components — with outdated Apache/PHP/OpenSSL versions representing the highest-priority risk. The exercise reinforced the importance of security header hardening, timely patch management, and understanding scanner limitations, all of which are foundational skills for web application and infrastructure security assessments.

---

*This project was conducted in an isolated lab environment for educational purposes as part of a cybersecurity internship.*
