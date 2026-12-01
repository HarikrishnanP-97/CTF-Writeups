# HackTheBox — Cap

**Platform:** Hack The Box
**Difficulty:** Easy
**OS:** Linux (Ubuntu)
**Target IP:** 10.10.10.245 *(HTB-assigned, changes per instance)*
**Skills:** Insecure Direct Object Reference (IDOR), network traffic analysis, Linux capabilities abuse

> This box is **retired** on HTB, so this writeup is safe to publish per HTB's content policy. Flag values have been redacted below — only the method is shown.

## Summary

Cap is an easy-rated Linux machine built around a web application that exposes network capture downloads without proper access control. Manipulating a numeric parameter in the request (an IDOR) grants access to another user's packet capture, which contains a plaintext FTP login captured in the clear. Those credentials are valid for SSH, providing a foothold. Privilege escalation to root is achieved by abusing the `cap_setuid` Linux capability assigned to the `python3` binary.

## Enumeration

### Nmap

```
21/tcp open  ftp     vsftpd 3.0.3
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    gunicorn
```

The web service running on Gunicorn (a Python WSGI server) suggested a Python-based web application (later confirmed to be Flask-style routing).

## Initial Access

### Insecure Direct Object Reference (IDOR)

Browsing the web application showed a feature for viewing packet captures (pcaps), referenced by an ID value in the URL/parameter. The capture visible by default was ID `1`. Lowering this value to `0` returned a **different** user's packet capture file — a classic IDOR, where the application fails to verify that the requesting user is authorized to access the specific object (pcap) being requested, relying only on a predictable sequential identifier.

### Credential Extraction from the PCAP

Downloading the pcap for ID `0` and opening it in Wireshark, then following the TCP stream of the FTP session inside it, revealed an FTP login performed in cleartext (FTP does not encrypt credentials by default):

```
nathan : [REDACTED]
```

### SSH Access

The recovered credentials were valid for SSH login as well:

```bash
ssh nathan@<target-ip>
```

This provided a shell as `nathan`, and `user.txt` was retrieved from their home directory.

## Privilege Escalation

### Abusing Linux Capabilities on `python3`

Enumerating for privilege escalation vectors (e.g. with `getcap -r / 2>/dev/null`) revealed that the `python3` binary had the `cap_setuid` capability set. Linux capabilities allow a binary to be granted a specific subset of root's privileges without making the binary fully setuid-root — but `cap_setuid` specifically allows the process to change its own UID, which is effectively equivalent to a direct path to root if the binary can execute arbitrary code (as `python3` can).

This is a documented technique on [GTFOBins](https://gtfobins.github.io/gtfobins/python/#capabilities) for any interpreter or binary holding `cap_setuid`.

### Exploitation

```bash
python3 -c 'import os; os.setuid(0); os.system("/bin/sh")'
```

This spawned a shell running as **root**. `root.txt` was retrieved from `/root/root.txt`, confirming full compromise.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| IDOR on pcap download feature | Application trusts a user-supplied numeric ID to select which file to serve, with no ownership/authorization check | Enforce server-side access control: verify the requesting user is authorized to access the specific resource ID, not just that the ID exists. Use non-sequential, non-guessable identifiers (e.g. UUIDs) as defense in depth |
| Cleartext FTP credentials | FTP transmits credentials unencrypted | Use FTPS or SFTP instead of plain FTP, especially where credentials are reused elsewhere |
| Credential reuse | Same password valid for both FTP and SSH | Enforce unique credentials per service |
| Excessive Linux capability on `python3` | `cap_setuid` granted to a general-purpose interpreter, which can execute arbitrary code | Never assign powerful capabilities (`cap_setuid`, `cap_setgid`, etc.) to general-purpose interpreters or multi-purpose binaries; grant capabilities only to narrowly-scoped executables that specifically require them, and audit capability assignments regularly with `getcap -r /` |

## Tools Used

- `nmap` — port/service scanning
- Web browser / Burp Suite — IDOR discovery and parameter manipulation
- Wireshark — pcap analysis and TCP stream reconstruction
- `ssh` / `ftp` — remote access with recovered credentials
- `getcap` — Linux capability enumeration
- `python3` — privilege escalation via `cap_setuid`
