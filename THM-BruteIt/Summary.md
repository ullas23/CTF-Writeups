# TryHackMe: Brute It — Writeup
Exposed SSH Key + Web Login Brute-Force → Encrypted Key Cracking → sudo `cat` Privilege Escalation → Root

## Read the full report with complete command outputs and screenshots here: [(./THM-BruteIt-Writeup.pdf)](https://github.com/ullas23/CTF-Writeups/blob/main/THM-BruteIt/THM-BruteIt-Writeup.pdf)

---

| Attribute | Details |
|---|---|
| **Room name** | Brute It |
| **Difficulty** | Easy |
| **OS** | Linux (Ubuntu 18.04.4) |
| **Primary services** | Apache httpd 2.4.29 (HTTP), OpenSSH 7.6p1 |
| **Author / Creator** | ReddyyZ |
| **Date completed** | Nov 28, 2026 |

This beginner room chains three classic skills — web brute-forcing, hash/key cracking, and sudo privilege escalation — into a full compromise that starts entirely from an exposed web server. It is a realistic reminder that a single misplaced private key and one over-permissive `sudo` rule are enough to hand an attacker root.

- **Recon** — Nmap exposes only SSH (22) and HTTP (80); `feroxbuster` uncovers an admin login panel at `/admin/`, and the login page source leaks the username `admin` in an HTML comment.
- **Initial foothold** — `hydra` brute-forces the admin login (`admin` / `xavier`); the authenticated panel hands over a web flag and an encrypted RSA private key (`id_rsa`).
- **User** — `ssh2john` + John the Ripper crack the key's passphrase (`rockinroll`); SSH in as **john** and read `user.txt`.
- **Root** — `sudo -l` shows john may run `/bin/cat` as root with `NOPASSWD`. Read `root.txt` directly, then dump `/etc/shadow` and crack the root password (`football`) with John for a full root shell.

## Flags

| Flag | Location | Value |
|---|---|---|
| **Web flag** | Admin panel (`/admin/panel/`) | `THM{brut3_f0rce_**_****}` |
| **User flag** | `/home/john/user.txt` | `THM{a_password_is_not_*_*******}` |
| **Root flag** | `/root/root.txt` | `THM{pr1v1l3g3_**********}` |

## High-level attack path
```text
Internet
   │
   ▼
Nmap discovers OpenSSH 7.6p1 on :22 and Apache 2.4.29 on :80
   │
   ▼
feroxbuster finds /admin/ login panel; page source leaks username "admin" (CWE-615)
   │
   ▼
Hydra brute-forces the POST login form → admin / xavier
   │
   ▼
Admin panel exposes a web flag and an unauthenticated RSA private key (id_rsa)
   │
   ▼
Key is AES-128-CBC encrypted → ssh2john + John (rockyou) crack passphrase "rockinroll"
   │
   ▼
SSH as "john" with the key → user.txt
   │
   ▼
sudo -l: (root) NOPASSWD: /bin/cat  (CWE-250 / GTFOBins)
   │
   ├─▶ sudo /bin/cat /root/root.txt  → root flag
   │
   ▼
sudo cat /etc/shadow → unshadow + John (rockyou) crack root password "football" → su - → root shell
```

## Key Takeaways & Remediation
- **Never expose private keys over the web** — an unauthenticated `id_rsa` in the web root is a direct SSH foothold. Keep keys off web-served directories and out of version control.
- **Enforce strong credentials and rate-limiting** — the admin password fell to a `rockyou` dictionary attack in seconds. Use strong passwords, lockouts/rate-limiting, and MFA on admin panels.
- **Protect SSH key passphrases** — an encrypted key is only as strong as its passphrase; weak passphrases are cracked offline instantly.
- **Scope `sudo` narrowly** — `NOPASSWD` on a file-reading binary like `cat` is effectively full root (it can read `/etc/shadow` and every secret on the box). Grant least privilege and check GTFOBins before whitelisting any binary.
