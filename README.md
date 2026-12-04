# Lab 4: Active Footprinting - Individual

- **Name:** Jad Nabil bin Jefri
- **Student ID:** 52215226019 
- **Class:** L01-B01 

## 1. Target Setup (Victim)
- **Target Application:** Pentest-Ground (https://pentest-ground.com/)
- **Authorization & Scope:** This is an authorized, deliberately vulnerable web application designed for penetration testing practice. The assessment is strictly limited to non-destructive active footprinting (web ports P80/P443) with no brute-forcing, exploitation, or denial-of-service testing.

## 2. Own Host Setup (Attacker)
- **Operating System / Environment:** Kali Linux (VirtualBox)
- **Network Adapter Mode:** NAT
  
- **Assigned IP & Prefix:**
  
  <img width="896" height="380" alt="Screenshot 2026-12-04 233952" src="https://github.com/user-attachments/assets/24047fb3-edb9-4621-ac9f-eac9be3838c5" />

- **Default Gateway:**
  
  <img width="720" height="107" alt="Screenshot 2026-12-04 234141" src="https://github.com/user-attachments/assets/4875828d-f25f-4990-905f-4279c0ecdb15" />


---

## 3. Active Footprinting Activities

### Activity 1: Network and Service Discovery (Nmap)

- **Purpose:** To identify live hosts, open TCP ports, and running service versions.
- **Command Used:** `nmap -sV -sC pentest-ground.com`
- **Evidence:**

  <img width="760" height="821" alt="Screenshot 2026-12-04 224353" src="https://github.com/user-attachments/assets/d98bf65e-5e48-4052-8a1c-5d153f92e624" />

- **Findings:**
- **Target IP:** `178.79.134.182`
- **Open Ports (6):**

| Port | Protocol | Service | Version | 
| :--- | :--- | :--- | :--- |
| `80` | TCP | HTTP | `nginx 1.31.10` |
| `81` | TCP | SSL/HTTP | `nginx 1.31.10` |
| `443` | TCP | SSL/HTTP | `nginx 1.31.10` 
| `4445` | TCP | SSH | `OpenSSH 8.4p1 Debian 5+deb11u7` |
| `7001` | TCP | SSL/HTTP | `Oracle WebLogic admin http` |
| `9000` | TCP | SSL/HTTP | `nginx 1.31.10` |

- **Analysis:** The open ports indicate the target is hosting multiple web applications alongside an administrative interface and remote access. Identifying the exact versions of `nginx`, `OpenSSH`, and `Oracle WebLogic` helps determine if there are known CVEs (Common Vulnerabilities and Exposures) associated with these specific builds.

### Activity 2: Web Technology Fingerprinting (WhatWeb)

- **Purpose:** To identify the web technologies, frameworks, and server configurations in use on the target web application.
- **Command Used:** `whatweb -v pentest-ground.com`
  
- **Evidence:**
  
  <img width="1007" height="807" alt="Screenshot 2026-12-04 230316" src="https://github.com/user-attachments/assets/a9182a50-69be-4f2d-b938-76985ed14c0f" />

  <img width="1103" height="827" alt="Screenshot 2026-12-04 230350" src="https://github.com/user-attachments/assets/55b7109a-7f06-426b-a20f-2582e3fad168" />

  <img width="681" height="727" alt="Screenshot 2026-12-04 230410" src="https://github.com/user-attachments/assets/2d8f5f77-009f-4e8d-b5a2-be6aee400b4f" />

- **Findings:** The WhatWeb scan revealed several key technologies and configurations:
  
  - HTTP Redirect:** The initial HTTP request (Port 80) returned a `301 Moved Permanently` status, redirecting the user to the HTTPS version (`https://pentest-ground.com`).
  
  - Server Infrastructure:** The web server is running `nginx/1.31.10`. The server is located in the United Kingdom (`GB`).
  
  - Technologies Detected:** The site uses HTML5 (detected via doctype), Open-Graph-Protocol (using an `image/png`), and custom `<script>` tags.
  
  - HTTP Headers:** The HTTPS response (`200 OK`) includes headers such as `Content-Encoding: gzip`, `Transfer-Encoding: chunked`, and an `ETag`.

- **Analysis:**
  1. **Security Posture (Redirect):** The automatic `301` redirect from HTTP to HTTPS is a strong security practice, ensuring that traffic between the client and server is encrypted and reducing the risk of man-in-the-middle (MitM) attacks.
  2. **Information Disclosure:** The `Server` header explicitly reveals the exact version of Nginx (`1.31.10`). Exposing the exact version allows an attacker to search for specific CVEs (Common Vulnerabilities and Exposures) related to that build, making it best practice to obscure or suppress version banners.
  3. **Modern Web App:** The presence of HTML5 and Open Graph protocols indicates a relatively modern web application designed to be responsive and shareable across social media platforms.
  4. **Missing Security Headers:** The output does not explicitly show security-hardening headers such as `Strict-Transport-Security` (HSTS) or `Content-Security-Policy` (CSP) in the standard output, which may leave the application more exposed to cross-site scripting (XSS) or protocol downgrade attacks.

### Activity 3: DNS Enumeration (Dig)

- **Purpose:** To query DNS servers for all available records (`A`, `MX`, `TXT`, `NS`, `CAA`, `SOA`) related to the target domain to map out its infrastructure and identify potential third-party services.
- **Command Used:** `dig pentest-ground.com ANY`
  
- **Evidence:**
  <img width="1041" height="507" alt="Screenshot 2026-12-04 231051" src="https://github.com/user-attachments/assets/b0919214-37e5-4c12-bd1f-5472571e3fa7" />
    
- **Findings:** The DNS query returned several active records for `pentest-ground.com`:
  - **A Record:** Resolves to `178.79.134.182` (matching the Nmap scan).
  - **MX Record:** `10 mail.pentest-ground.com.` (Mail exchange server).
  - **NS Records:** The domain is hosted on Linode name servers (`ns1.linode.com` through `ns5.linode.com`).
  - **TXT Record:** Contains a Google site verification string (`google-site-verification=...`).
  - **CAA Record:** `0 issue "letsencrypt.org"` (Restricts SSL certificate issuance to Let's Encrypt).
  - **SOA Record:** Shows the administrator email as `admin2.admin.test` with a serial number of `2021000195`.

- **Analysis:**
  1. **Infrastructure Hosting:** The `NS` records reveal that the site is hosted by Linode, a cloud hosting provider, giving insight into where the physical or virtual server resides.
  2. **Mail Server Targeting:** The `MX` record points to a specific subdomain (`mail.pentest-ground.com`). Resolving this subdomain can identify the mail server's IP, which may be relevant when assessing email spoofing or phishing risks if `SPF`/`DKIM` records are missing.
  3. **Missing SPF/DMARC:** Notably absent from the `TXT` records is an `SPF` (Sender Policy Framework) record, which may indicate potential exposure to email spoofing.
  4. **Certificate Authority Authorization (CAA):** The `CAA` record restricts certificate issuance to Let's Encrypt, helping prevent unauthorized Certificate Authorities from issuing certificates for the domain.
  5. **Information Disclosure:** The `SOA` record exposes an administrative address (`admin2.admin.test`). The `.test` top-level domain is a strong indicator of a lab or test environment, though in a production environment similar contact details could be leveraged for targeted social engineering.

### Activity 4: Directory Enumeration (Gobuster)

- **Purpose:** To brute-force and discover hidden directories and files on the web server that are not linked from the main page.
- **Command Used:** `gobuster dir -u https://pentest-ground.com -w /usr/share/wordlists/dirb/common.txt --exclude-length 170`
  
- **Evidence:**
  <img width="912" height="367" alt="Screenshot 2026-12-04 231754" src="https://github.com/user-attachments/assets/65f557de-1c10-4f64-b6b4-622d985d2dfe" />

- **Findings:** The initial scan ran into a wildcard redirect (`301` status with a response length of `170` bytes) for non-existent paths. Excluding that response length allowed Gobuster to complete `4,613` requests and identify one valid resource:
  
- `/index.html` — Status: `200`, Size: `17408` bytes

- **Analysis:** The target appears to use a catch-all redirect behavior that can initially trip up directory brute-forcing tools until filtered out. After filtering the `170`-byte responses, no obvious administrative panels or backup directories appeared in `common.txt`. Returning only `index.html` suggests the front end may rely on client-side routing (such as a single-page application framework like React or Angular) rather than exposed static directory paths.

### Activity 5: Web Application Firewall Detection (Wafw00f)

- **Purpose:** To detect the presence of a Web Application Firewall (WAF) that might be protecting the target web server and filtering malicious traffic.

- **Command Used:** `wafw00f https://pentest-ground.com`
  
- **Evidence:**

   <img width="680" height="400" alt="Screenshot 2026-12-04 232606" src="https://github.com/user-attachments/assets/611029fa-8ea6-44ab-ad37-232d0d0eea46" />

- **Findings:** `wafw00f` sent `7` requests to the target server, and generic detection concluded that no WAF was detected (`[-] No WAF detected by the generic detection`).

- **Analysis:** Not detecting a WAF is a notable observation during reconnaissance. A Web Application Firewall typically sits in front of a web server to inspect incoming requests and mitigate common attacks such as SQL Injection (SQLi) and Cross-Site Scripting (XSS). Without a WAF layer filtering requests, traffic reaches the `nginx` application layer directly, meaning subsequent testing phases (such as parameter fuzzing or injection testing) do not encounter WAF rule blocking or evasion hurdles.

### Activity 6: HTTP Header Analysis (Curl)

- **Purpose:** To inspect the HTTP response headers returned by the web server to gather information about its configuration, software versions, and missing security headers.
- **Command Used:** `curl -I https://pentest-ground.com`
  
- **Evidence:**
  
  <img width="488" height="190" alt="Screenshot 2026-12-04 233204" src="https://github.com/user-attachments/assets/c184dfaa-b77c-40bc-a12c-dd80e41231a0" />

    
- **Findings:** The server returned an `HTTP/1.1 200 OK` response with the following notable headers:
  - `Server: nginx/1.31.10`
  - `Content-Type: text/html`
  - `Content-Length: 17408` (matches the size of `/index.html` from the Gobuster scan)
  - `Connection: keep-alive`
  - `ETag: "6a102ab8-4400"`
  - `Accept-Ranges: bytes`


- **Analysis:**
  1. **Information Disclosure:** The `Server` header reveals the exact web server software and version (`nginx/1.31.10`). Attackers can use this detail to look up known vulnerabilities or CVEs (Common Vulnerabilities and Exposures) for that version, making it good practice to hide or minimize version exposure.
  2. **Missing Security Headers:** Several protective HTTP headers are absent, which can point to hardening gaps:
     - `X-Frame-Options`: Without it, the page may be exposed to clickjacking if embedded inside an `<iframe>`.
     - `X-Content-Type-Options`: Without `nosniff`, browsers may attempt MIME-type sniffing rather than strictly honoring `Content-Type`.
     - `Strict-Transport-Security` (HSTS): Without it, browsers are not instructed via header to enforce HTTPS on subsequent visits, leaving a potential window for protocol downgrade or SSL-stripping attacks.
  3. **Caching and Validation:** Headers such as `ETag` (and conditional caching mechanisms like `Last-Modified` or byte-range support via `Accept-Ranges: bytes`) support cache validation and partial/conditional transfers, helping reduce redundant bandwidth usage when content has not changed.

---

### 4. Limitations

During the active footprinting activities, several limitations and constraints were encountered:

1. **Scope Restrictions:** The assessment was limited to non-destructive active footprinting on web ports (`80` and `443`). More intrusive techniques—such as active vulnerability exploitation, credential brute-forcing, or service disruption—were avoided to follow lab rules and maintain stability.
2. **Wildcard Redirects:** During directory enumeration with Gobuster, the target returned a catch-all `301` redirect for non-existent paths. This initially produced noise/false positives until filtered out by response length (`--exclude-length 170`).
3. **Wordlist Limitations:** Directory enumeration (Activity 4) depends on the coverage of the wordlist used (`common.txt`). Not finding hidden paths does not rule out custom, obscure, or non-standard directory or file names absent from the wordlist.
4. **WAF and Rate Limiting:** Although no Web Application Firewall (WAF) was detected to block traffic, scan aggressiveness was kept moderate/default to adhere to ethical testing boundaries and avoid degrading the target or triggering rate limits or IP blocks from the hosting provider (Linode).
