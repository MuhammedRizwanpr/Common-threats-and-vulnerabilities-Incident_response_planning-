# Common Internet Threats & Vulnerabilities — Beginner Friendly

> A simple, practical markdown guide explaining common internet threats, how they appear, how they work, how to prevent them, and short real-life scenarios with response steps.

---

## Table of contents
1. Overview
2. Common Threats (what they are & how they come)
3. Common Vulnerabilities (how they appear)
4. How attacks work (simple technical overview)
5. Prevention: Controls & Best Practices
6. Real-life Incident Scenarios (with simple response steps)
7. Quick checklists
8. Further learning

---

## 1. Overview
This guide explains the most common threats you will meet while learning cybersecurity. It uses simple language and practical steps so you can understand how attacks start, how they operate, and what businesses or individuals can do to reduce risk.

Key idea: **Threats** are the *bad things* (malware, phishing, DDoS). **Vulnerabilities** are the *weaknesses* attackers exploit (default passwords, unpatched systems). Fixing vulnerabilities makes threats less likely to succeed.

---

## 2. Common Threats — what they are & how they come

### Malware (including viruses, trojans, worms)
- **How it comes:** Email attachments, malicious downloads, compromised websites, infected USB drives.
- **How it works (simple):** Malware runs on a machine to steal data, create backdoors, or disrupt operations.
- **Why it matters:** Gives attackers control, steals secrets, or damages systems.

### Ransomware
- **How it comes:** Phishing emails, exploited remote services, or via already-compromised machines.
- **How it works:** Encrypts files and demands payment for a decryption key.
- **Why it matters:** Causes downtime, data loss, financial cost.

### Phishing & Social Engineering
- **How it comes:** Fake emails, messages, or calls pretending to be trusted sources.
- **How it works:** Trick people into giving credentials, clicking malware links, or transferring money.
- **Why it matters:** Most breaches start with stolen credentials or human error.

### Distributed Denial of Service (DDoS)
- **How it comes:** Botnets or attackers flood a website or network with traffic.
- **How it works:** Overwhelms capacity (bandwidth or connections) so legitimate users can’t access the service.

### Man-in-the-Middle (MITM)
- **How it comes:** Unsecured Wi‑Fi, ARP spoofing, or compromised routers.
- **How it works:** Attacker intercepts or alters traffic between two parties.

### Brute Force / Credential Stuffing
- **How it comes:** Attackers try many passwords or use leaked credentials from other breaches.
- **How it works:** Automated tools try passwords until they get in.

### Insider Threats
- **How it comes:** Disgruntled employees, accidental leaks by staff, or careless use of credentials.
- **How it works:** Authorized users misuse or leak access intentionally or accidentally.

---

## 3. Common Vulnerabilities — how they appear

- **Unpatched software / outdated OS:** Known bugs get public exploits.
- **Default or weak passwords:** Devices left with vendor defaults or simple passwords.
- **Open unnecessary ports & services:** Publicly exposed services that need not be online.
- **Poor network segmentation:** Attackers move laterally if internal networks are flat.
- **Weak MFA or none at all:** Only passwords allow easy credential misuse.
- **No backups or tested recovery plans:** Ransomware becomes catastrophic.
- **Insecure Wi‑Fi & poor physical security:** Allows easy access to the network.
- **Lack of logging & monitoring:** Attacks go unnoticed for long periods.

---

## 4. How attacks work (simple technical overview)

**Step 1: Reconnaissance** — Attacker gathers information (open ports, DNS, emails).

**Step 2: Initial Access** — Phishing, vulnerable service, or stolen credentials.

**Step 3: Exploitation & Execution** — Run malware, exploit a flaw, or reuse credentials.

**Step 4: Privilege Escalation** — Gain higher access to more systems.

**Step 5: Lateral Movement** — Move within the network to reach valuable assets.

**Step 6: Action on Objective** — Exfiltrate data, encrypt files (ransomware), or disrupt service (DDoS).

**Step 7: Cover Tracks / Persistence** — Remove logs, create backdoors to return later.

---

## 5. Prevention: Controls & Best Practices (practical & prioritized)

### Technical controls
- **Patch management:** Keep OS, apps, firmware up-to-date.
- **Strong authentication:** Use complex passwords + MFA everywhere possible.
- **Network segmentation:** Separate guest, user, and server networks.
- **Firewalls & Access Control Lists:** Close unused ports and restrict access.
- **EDR/Antivirus and regular scans:** Detect and quarantine threats early.
- **IDS/IPS & logging:** Monitor traffic and set alerts for anomalies.
- **Backup strategy:** Regular, offline backups and test restores.
- **Use CDN/WAF for public sites:** Protect against DDoS and app attacks.

### Administrative & operational controls
- **Security awareness training:** Teach staff to spot phishing and social engineering.
- **Least privilege:** Give users only the access they need.
- **Incident response plan:** Ready-made playbooks for common incidents.
- **Vendor & patch policy:** Define SLAs for updates and security checks.
- **Acceptable use policy:** Rules for personal devices and removable media.

### Physical & other controls
- **Secure endpoints:** Lock screens, encrypt devices, restrict USB usage.
- **Secure Wi‑Fi:** Use WPA3 (or WPA2 with strong passphrase), hide management interfaces.

---

## 6. Real-life Incident Scenarios (beginner-friendly — with simple response steps)

### Scenario A — Phishing → Stolen Email Credentials
**What happened:** Employee clicked link, entered credentials on fake website. Attacker used account to read emails and send more phishing.

**Immediate response:**
1. Detect & confirm: Check logs for unusual login location/time.
2. Contain: Lock/disable the compromised account instantly.
3. Eradicate: Force password reset for the user and any other accounts with the same password. Enable MFA.
4. Recover: Scan the user device for malware; restore any altered emails from backups if needed.
5. Lessons: Run phishing awareness training; consider email filters and DMARC/SPF/DKIM.

---

### Scenario B — Ransomware (Workstation encrypts files)
**What happened:** User opened an email attachment and files on their PC and a shared drive became encrypted.

**Immediate response:**
1. Detect: User reports encrypted files or ransom note found.
2. Contain: Isolate the infected machine from the network immediately.
3. Eradicate: Do not pay ransom. Identify and remove the malware using EDR/AV.
4. Recover: Restore files from known-good backups. Verify backups are clean before restoring.
5. Lessons: Ensure regular backups, restrict write access to shared drives, update email filtering.

---

### Scenario C — DDoS (Public website down)
**What happened:** Website becomes unresponsive due to high traffic from many IPs.

**Immediate response:**
1. Detect: Monitoring alerts show high inbound traffic.
2. Contain: Enable CDN/WAF protection or scale resources if available; apply rate-limiting rules.
3. Eradicate/Mitigate: Engage ISP or DDoS mitigation service; apply filtering upstream.
4. Recover: Gradually remove emergency blocks once traffic subsides. Monitor for follow-up attacks.
5. Lessons: Consider permanent CDN/WAF, contract scrubbing service, define SLA with ISP.

---

### Scenario D — Exposed Database (Publicly accessible DB)
**What happened:** A company database was left open on the internet (no auth) and leaked customer records.

**Immediate response:**
1. Detect: Monitoring or third-party notification indicates data exposed.
2. Contain: Immediately restrict network access to the database (apply firewall rules or IP allowlist).
3. Eradicate: Remove public access, apply authentication and encryption.
4. Recover: Assess data leaked and follow disclosure/legal requirements; notify affected users if required.
5. Lessons: Harden cloud instances, automate configuration scans, run regular public exposure checks.

---

## 7. Quick checklists (useful for assignments or a small company)

### Basic daily/weekly security checklist
- [ ] Check system & antivirus alerts
- [ ] Verify backups completed successfully
- [ ] Run software updates for critical patches
- [ ] Review firewall/IDS alerts for anomalies
- [ ] Remind staff about phishing awareness

### Incident response quick checklist (for any suspicious event)
- [ ] Identify & classify incident
- [ ] Isolate affected systems
- [ ] Collect logs and evidence
- [ ] Notify incident team and ISP (if needed)
- [ ] Remove threat and restore systems from clean backups
- [ ] Post-incident review and update controls

---

## 8. Further learning
- Practice on safe lab environments (VMs) — never attack real systems.
- Learn basic Linux networking commands: `netstat`, `ss`, `tcpdump`.
- Try simple exercises: analyzing a phishing email, configuring a firewall rule, restoring a backup.

---

> This file is meant as a compact reference. Use it to prepare reports, study, or as a quick classroom handout.


