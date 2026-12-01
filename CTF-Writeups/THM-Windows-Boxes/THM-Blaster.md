# TryHackMe — Blaster

**Platform:** TryHackMe
**Difficulty:** Easy
**OS:** Windows Server
**Skills:** Web content/OSINT enumeration (blog comments), RDP access, Windows Certificate Dialog privilege escalation (CVE-2019-1388)

> This writeup redacts flag values, keeping the method visible without handing over the room's answers directly.

## Summary

Blaster is an easy-rated Windows room that demonstrates how simple OSINT against a web application can lead directly to full compromise. A blog hosted on the target leaks both a username and a password through its public content — the author's name and a password accidentally posted in a comment. Those credentials grant RDP access, and a leftover vulnerability-research artifact on the desktop points straight at **CVE-2019-1388**, a privilege escalation flaw in the Windows Certificate Dialog, which is exploited to spawn a SYSTEM-level command shell.

## Enumeration

Scanning the target revealed a standard web server (port 80) and RDP (port 3389). Browsing the web application revealed a blog, with every post authored by a user named **`wade`** — immediately suggesting this as a candidate Windows username.

### Credential Discovery via Blog Comments

Browsing through the blog's posts, one entry ("Ready Player One" — a thematic nod matching the "Wade Watts"/*Ready Player One* reference) contained a comment, posted by `wade` himself, that read as a password rather than ordinary commentary:

```
parzival
```

## Initial Access

### RDP Access

The combination was tested directly against the exposed RDP service:

```bash
xfreerdp /u:wade /p:parzival /v:<target-ip>
```

This succeeded, providing a full interactive desktop session as **`wade`**. `user.txt` was found and read directly from the desktop.

## Privilege Escalation

### Discovering the Vulnerability

An executable file was also present on the desktop — left behind, seemingly, from a prior user's own vulnerability research on the machine. Investigating it identified it as being associated with **CVE-2019-1388**, a privilege escalation vulnerability in the Windows Certificate Dialog box.

CVE-2019-1388 arises because the certificate warning dialog shown when running an unrecognized/untrusted signed executable includes a **"Show information about the publisher's certificate"** link. Clicking it opens that certificate information in a full, unrestricted browser window — and crucially, this browser window runs with the **same elevated privileges** as the dialog itself (since the dialog can appear during a UAC elevation prompt). From there, standard browser file-dialog tricks (e.g. "Save As") can be used to open a fully privileged command shell.

### Exploitation

1. The executable on the desktop was run, triggering the certificate warning dialog (since it was unsigned/untrusted).
2. **"Show more information"** was selected within the dialog.
3. **"Show information about the publisher's certificate"** was clicked, opening a browser window.
4. Within that elevated browser window, `Ctrl+S` ("Save As") was pressed, opening a file explorer dialog — which, since it inherited the browser's elevated context, was itself running with elevated privileges.
5. In the file explorer's address/filename bar, typing `cmd` and pressing Enter launched a command prompt **inheriting those same elevated privileges**.

Confirming the resulting shell's identity:

```cmd
whoami
```

returned **`nt authority\system`** — full SYSTEM privileges, obtained without needing any additional exploit code, purely by abusing the trust chain of the certificate dialog's "linked" browser window.

`root.txt` (or the equivalent privileged flag) was retrieved from the Administrator's desktop, confirming full compromise.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Credentials leaked via public blog comments | A user posted a plaintext password in a publicly visible blog comment | Never post credentials in any public or semi-public content; moderate and sanitize user-generated content, especially comments, for accidental credential disclosure |
| Username enumeration via content authorship | Blog post authorship directly revealed a valid Windows username | Use generic or non-identifying author display names where the underlying system account name shouldn't be guessable |
| CVE-2019-1388 (Windows Certificate Dialog EoP) | An outdated, unpatched Windows installation vulnerable to a known privilege escalation flaw in the certificate warning dialog's linked browser window | Apply the Microsoft security update addressing CVE-2019-1388 (KB4519976 and related patches); keep all Windows systems current with security updates |
| Leftover vulnerability-research artifacts | A file related to the very vulnerability used for privilege escalation was left on the desktop, essentially pointing an attacker to the exploit path | Clean up and remove any security-testing artifacts, proof-of-concept files, or research materials from production or shared systems |

## Tools Used

- `nmap` — port/service scanning
- Web browser — blog content enumeration and credential discovery
- `xfreerdp` — RDP access
- CVE-2019-1388 (manual exploitation via the Windows Certificate Dialog's linked browser window) — privilege escalation to SYSTEM
