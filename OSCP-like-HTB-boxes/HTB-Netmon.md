# Hack The Box — Netmon

**Platform:** Hack The Box
**Difficulty:** Easy
**OS:** Windows
**Target IP:** 10.10.10.152
**Skills:** Anonymous FTP enumeration for application config/backup disclosure, password year-increment guessing, PRTG Network Monitor authenticated OS command injection (CVE-2018-9276) abused to create a privileged local user, pass-the-credential via Impacket `psexec.py`
**Status:** Retired — safe to publish per HTB policy
**Redaction note:** Flag contents are replaced with `[REDACTED]` below; the method used to obtain them is left fully intact and reproducible.

## Summary
Netmon is unusual in that the **user flag is retrievable before any exploitation at all** — anonymous FTP exposes the entire `C:\` drive, flag included. The real target is the PRTG Network Monitor web application running on the box: its own configuration backup files, also readable over that same anonymous FTP access, leak an outdated admin password that only needs a one-character year bump to still work. Once authenticated, PRTG's notification "execute program" feature has a well-documented authenticated command-injection vulnerability that's used to create a new local administrator account directly — since PRTG itself runs as SYSTEM, any user it creates inherits that privilege.

## Enumeration

### Nmap
A broad set of ports is open, consistent with a stock Windows host:
| Port | Service |
|------|---------|
| 21 | FTP |
| 80 | HTTP (PRTG Network Monitor) |
| 135 | msrpc |
| 139 | netbios-ssn |
| 445 | SMB |
| …and others typical of a Windows Server install | |

Nmap's FTP script confirms **anonymous login is allowed**.

### Web enumeration
Port 80 shows a PRTG Network Monitor login page. Default/common credential guesses fail outright.

## Initial Access

**Technique: Anonymous FTP access exposing the full filesystem, including PRTG's own configuration backups**

```bash
ftp 10.10.10.152
```
Anonymous FTP access here isn't scoped to a restricted directory — it exposes the entire `C:\` drive, including user profile directories. The **user flag itself is directly retrievable through this access with no further exploitation needed**, since nothing is actually gating it beyond the anonymous FTP misconfiguration itself.

User flag: `[REDACTED]`

The same unrestricted access is used to browse into PRTG's own data directory:
```
C:\ProgramData\Paessler\PRTG Network Monitor\
```
This directory contains PRTG's live configuration alongside a history of rotated backups — `.old`, `.old.bak`, log files, and similar artifacts left behind by normal application operation. Configuration backup files are a classic credential-disclosure risk precisely because they're often excluded from the access controls applied to the "live" config, despite containing the same sensitive content. Downloading and searching `PRTG Configuration.old.bak` turns up a plaintext admin credential:
```
creds : prtgadmin : PrTg@dmin2018
```

**Technique: Year-increment password guessing against the PRTG web login**

This credential fails against the live login form — unsurprising, since the file it came from is explicitly an older backup, and the PRTG application's actual live configuration files on the same FTP listing carry noticeably newer timestamps than the backup. Rather than treating this as a dead end, the password's structure itself is the clue: a year suffix (`2018`) sitting at the end of an otherwise-fixed password is a strong signal of a manual, calendar-driven password-rotation habit rather than a randomly chosen value — and checking the live config files' modification dates against the current box timeframe suggests the password was simply incremented to match the following year:
```
creds : prtgadmin : PrTg@dmin2019
```
This succeeds, granting full administrative access to the PRTG web console.

## Privilege Escalation

**Technique: PRTG Network Monitor authenticated OS command injection (CVE-2018-9276) via the Notifications "Execute Program" feature**

PRTG versions prior to 18.2.39 contain a documented **authenticated OS command injection vulnerability** in how the application's notification system invokes external scripts: when configuring a notification to "execute a program" (a legitimate feature meant to run a specified script/batch file in response to a monitoring event, such as a sensor going down), the **parameters passed to that script are not properly sanitized** before being handed to the underlying Windows command interpreter. Because PRTG's monitoring service runs with **SYSTEM** privileges by default (needed for it to monitor low-level system and network state), any command injected through this path executes with full SYSTEM rights — turning authenticated administrative access to the web console directly into SYSTEM-level OS command execution.

Exploiting it through the UI, under **Setup → Account Settings → Notifications**, a new notification is created, and under its "Execute Program" option, an existing demo script (`demo.ps1`) is selected as the base program to run, with additional parameters appended that chain in arbitrary shell commands via `;` — PowerShell/cmd.exe command separators that the vulnerable parameter-handling code fails to strip or escape:
```
test.txt;net user anon p3nT3st! /add;net localgroup administrators anon /add
```
Saving this notification and then manually triggering a **test** of it (via the bell/test icon next to the newly created notification) causes PRTG to invoke the configured program with the injected parameters — executing the appended `net user`/`net localgroup` commands as SYSTEM and creating a brand-new local **Administrator**-group account:
```
creds : anon : p3nT3st!
```

With this new administrative account, SMB access is confirmed directly:
```bash
smbmap -H 10.10.10.152 -u anon -p "p3nT3st!"
```
showing full share access, and Impacket's `psexec.py` is used to obtain an interactive shell using the new credentials:
```bash
psexec.py 'anon:p3nT3st!@10.10.10.152'
```
This returns a session running as `NT AUTHORITY\SYSTEM`.

Root flag: `[REDACTED]`

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Anonymous FTP exposing the entire filesystem | FTP service allowed anonymous access with no directory restriction, exposing user data and application configuration alike | Disable anonymous FTP entirely; if file transfer is genuinely required, restrict it to an explicit, minimal directory with authenticated access |
| Sensitive credentials left in configuration backup files | Rotated/backup copies of PRTG's config retained old but still partially valid credentials in plaintext | Treat backup files with the same sensitivity as live configuration; avoid retaining old credential material in any accessible backup, and store secrets outside of plaintext config files generally |
| Predictable, calendar-based password rotation | Password was incremented by year rather than genuinely randomized on each rotation | Use a password manager or randomly generated credentials for service accounts rather than predictable human-chosen patterns |
| PRTG Network Monitor OS command injection (CVE-2018-9276) | Notification "execute program" feature failed to sanitize parameters before passing them to the OS command interpreter | Upgrade PRTG to ≥ 18.2.39 (or current); restrict who can configure notifications to the minimum necessary trusted administrators |
| PRTG service running as SYSTEM | Full SYSTEM privilege meant any code-execution bug in the application was immediately a full-system compromise | Where supported, run monitoring services under a dedicated, least-privilege service account rather than SYSTEM |

## Tools Used
- Nmap
- FTP client
- grep / text search (credential hunting in config backups)
- PRTG web console (Notifications feature, exploited per CVE-2018-9276)
- smbmap
- Impacket `psexec.py`
