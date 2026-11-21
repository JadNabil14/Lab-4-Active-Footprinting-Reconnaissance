# Lab-4-Active-Footprinting-Reconnaissance

* **Name:** Jad Nabil Bin Jefri
* **Class:** L01-B01 / IKB21403
* **Date:** 14/11/2026
* **Submission Due Date:** 20/11/2026

---

## 1. Target Setup (Victim)
* **Target Application:** VulnBank https://vulnbank.org/`
* **Authorization & Scope:** Authorized deliberately vulnerable web application designated for active reconnaissance practice. Assessment is strictly limited to non-destructive passive/active footprinting (web ports P80/P443) with no brute-forcing, exploitation, or denial-of-service testing.

---

## 2. Own Host Setup (Attacker)
* **Operating System / Environment:** Oracle VirtualBox
* **Network Adapter Mode:** NAT
* **Assigned IP & Prefix:** <img width="970" height="403" alt="image" src="https://github.com/user-attachments/assets/25671269-3c56-4a8b-b678-de340584710d" />

* **Default Gateway:**
* <img width="695" height="126" alt="image" src="https://github.com/user-attachments/assets/6b6471a7-db91-4189-a22f-c35d1f9f4882" />


## 3. Network & Service Discovery (Nmap Active Scan)
To verify local interface addressing and routing prior to scanning:
nmap -sV -p 80,443 vulnbank.org

<img width="1048" height="215" alt="image" src="https://github.com/user-attachments/assets/9160363b-4a05-4b13-b9e1-59ce66872f2a" />

## 4. Analysis
What the Evidence Proves:

- Host vulnbank.org resolves to target IP 104.21.5.243 and responds to active probing, indicating that the host is live.
- TCP ports 80, 443, 8080, and 8443 are in an open state, actively accepting network connections.
- The service state returned as tcpwrapped indicates that a TCP wrapper, proxy, or edge security layer (such as Cloudflare, given the IP range) is intercepting or wrapping connections before they reach a concrete application daemon banner.
