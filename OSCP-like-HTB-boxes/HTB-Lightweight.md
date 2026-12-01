# Hack The Box — Lightweight

**Platform:** Hack The Box
**Difficulty:** Medium
**OS:** Linux (CentOS, LDAP-backed authentication)
**Target IP:** 10.10.10.119
**Skills:** LDAP anonymous bind enumeration, SHA-512crypt hash identification, Linux file capabilities abuse (`tcpdump` for traffic capture, `openssl` for arbitrary file read/write), network traffic interception to recover an LDAP bind password, password-protected 7z archive cracking, `/etc/sudoers` tampering via an over-capable binary
**Status:** Retired — safe to publish per HTB policy
**Redaction note:** Flag contents are replaced with `[REDACTED]` below; the method used to obtain them is left fully intact and reproducible.

## Summary
Lightweight is built around a deliberately unusual authentication scheme — SSH logins keyed to the connecting client's own IP address — combined with a chain of Linux **file capabilities** misconfigurations rather than any single memorable exploit. An anonymous LDAP bind leaks crackable-looking (but not actually crackable) password hashes for two accounts; the real way in is capturing a live LDAP authentication exchange with a capability-enabled `tcpdump` and reading the password straight off the wire. From there, a password-protected backup archive yields credentials for the second account, and a capability-enabled `openssl` binary — effectively equivalent to full filesystem read/write regardless of normal Unix permissions — is used first to read the root flag directly, and then to rewrite `/etc/sudoers` outright for a full root shell.

## Enumeration

### Nmap
| Port | Service |
|------|---------|
| 22 | SSH |
| 80 | Apache httpd 2.4.6 |
| 389 | LDAP |

### Web enumeration
The homepage is a demo page for a slider library ("slendr") but links to three functional pages that double as the box's own documentation: `info.php` warns that repeated failed login attempts trigger a **5-minute IP ban**, `user.php` reveals the box's defining mechanic — **SSH authentication where both the username and password are the connecting client's own IP address** — and `status.php` lists currently banned IPs. Within about a minute of the first HTTP request to the site, an account matching the visitor's IP becomes usable over SSH, consistent with a cron-driven provisioning job running on a short interval.

### LDAP enumeration
```bash
ldapsearch -x -h 10.10.10.119 -s base namingcontexts
ldapsearch -h 10.10.10.119 -p 389 -x -b dc=lightweight,dc=htb
```
An anonymous bind is permitted and returns, among other directory data, password hash attributes for two accounts, **`ldapuser1`** and **`ldapuser2`**. Each value is itself base64-encoded; decoding yields strings prefixed `{crypt}$6$...` — the `$6$` marker identifying **SHA-512crypt** (a modern, intentionally slow/salted hashing scheme used by Linux's own `/etc/shadow`, here surfaced through LDAP instead). Despite the format being identifiable, cracking either hash directly with Hashcat against a standard wordlist fails — these are not meant to be the way in.

## Initial Access

**Technique: Live LDAP traffic capture via a capability-enabled `tcpdump`, recovering a cleartext bind password**

Logging in over SSH using the IP-as-credential scheme:
```bash
ssh 10.10.14.17@10.10.10.119
```
lands a minimal shell with little immediately useful (`/etc/passwd` confirms the `ldapuser1`/`ldapuser2` accounts exist locally, matching the LDAP enumeration). Running `LinEnum.sh` (or `getcap -r / 2>/dev/null` directly) surfaces a Linux **file capability** assignment on `/usr/sbin/tcpdump`:
```
/usr/sbin/tcpdump = cap_net_admin,cap_net_raw+ep
```
Linux capabilities exist to let a binary perform a narrow, specific set of privileged kernel operations **without** needing full root/SUID — in principle, a safer, more granular alternative to SUID-root. `cap_net_admin`/`cap_net_raw` specifically grant raw socket access and network interface control — exactly the privileges `tcpdump` needs to capture traffic, and exactly what's needed to packet-sniff **as an unprivileged user**, since normally only root can open raw sockets for packet capture. With the website's `status.php` page known (from earlier enumeration) to perform an LDAP authentication check in the background every time it's loaded, capturing traffic on the loopback interface while that request fires intercepts the resulting **LDAP bind operation** — and LDAP's `simple` bind mechanism, unless wrapped in LDAPS/StartTLS, transmits the password in **plaintext**:
```bash
tcpdump -i lo port 389 -w capture.cap -v
```
```bash
scp 10.10.14.17@10.10.10.119:/home/10.10.14.17/capture.cap capture.cap
```
Opening the capture in Wireshark and inspecting the LDAP bind request reveals a cleartext password for `ldapuser2`:
```
creds : ldapuser2 : [REDACTED]
```
```bash
su ldapuser2
```

User flag: `[REDACTED]`

**Technique: Cracking a password-protected 7-Zip backup archive to recover a second user's credential**

`ldapuser2`'s home directory contains `backup.7z`, password-protected. `7z2john` converts the archive's encryption header into a crackable hash format:
```bash
7z2john backup.7z > backup.hash
hashcat -m 11600 -a 0 -o backup.cracked backup.hash /usr/share/wordlists/rockyou.txt --force
```
With the archive's password recovered and the contents extracted, the backup turns out to be a copy of the site's own web directory — and buried in it, `status.php`'s source reveals a **hardcoded credential for `ldapuser1`** (the same account whose LDAP hash resisted cracking earlier, now obtained a completely different way):
```
creds : ldapuser1 : [REDACTED]
```
```bash
su ldapuser1
```

## Privilege Escalation

**Technique: Capability-enabled `openssl` binary used for arbitrary file read, then direct `/etc/sudoers` rewrite**

`ldapuser1`'s home directory contains private copies of both `tcpdump` and `openssl` binaries. Checking their capabilities shows `openssl` here carries the far more dangerous assignment:
```
openssl = ep
```
The bare `=ep` form (Effective + Permitted, with no specific capability named) means this binary has been granted **every available Linux capability at once** — functionally equivalent to running as root for any operation the binary itself is capable of performing. `openssl`'s `enc`/`base64` subcommands are ordinary file I/O operations as far as the OS is concerned, so with full capabilities attached, this openssl binary can read or write **any file on the filesystem**, completely bypassing normal Unix file permission checks, since capability checks happen at the kernel level independent of DAC (discretionary access control) permissions.

Reading the root flag directly, by having `openssl` base64-encode it (a trivial, reversible transform used purely as a read primitive) and decoding the result locally:
```bash
./openssl base64 -in /root/root.txt | base64 -d
```

Rather than stopping at flag retrieval, the same arbitrary-file-access primitive is used to secure a durable root foothold by rewriting `/etc/sudoers` outright. The file is first pulled out the same way:
```bash
./openssl base64 -in /etc/sudoers | base64 -d > /dev/shm/t
```
A new rule is appended granting the current user unrestricted `sudo`:
```bash
echo "ldapuser1    ALL=(ALL)       ALL" >> /dev/shm/t
```
And the modified file is written back over the original using the same `openssl`-as-arbitrary-write-primitive technique (base64-encoding the edited content and having the capable `openssl` binary decode it directly into the protected system path, since root-owned `/etc/sudoers` isn't otherwise writable by this user):
```bash
cat /dev/shm/t | base64 | ./openssl enc -d -base64 -out /etc/sudoers
```
With the new `sudoers` entry in place:
```bash
sudo su
```
This returns a full root shell.

Root flag: `[REDACTED]`

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Anonymous LDAP bind permitted | Directory server allowed unauthenticated queries, disclosing account hashes and structure | Disable anonymous binds; require authentication for any directory query beyond the strict minimum needed for intended application use |
| LDAP simple bind transmitted in cleartext | LDAP authentication traffic wasn't protected by LDAPS/StartTLS, making it readable to anyone able to capture the traffic | Enforce LDAPS or StartTLS for all LDAP bind operations; never transmit bind credentials over an unencrypted channel |
| Excessive Linux capabilities on `tcpdump` | `cap_net_admin,cap_net_raw+ep` allowed an unprivileged user to capture all local network traffic, including plaintext credentials | Avoid granting raw packet-capture capabilities to accounts/binaries accessible to non-administrative users; restrict to dedicated monitoring accounts where genuinely needed |
| Excessive Linux capabilities on `openssl` (`=ep`, full capability set) | Granting every capability to a general-purpose binary made it equivalent to a root-level arbitrary file read/write primitive | Never assign the full capability set to a general-purpose utility; grant only the minimum specific capabilities actually required, and treat any `ep`-capable binary as fully privileged for defensive purposes |
| Hardcoded credentials in web application source | `status.php` contained a plaintext LDAP bind password directly in source code | Store service credentials in a secrets manager or restricted configuration file outside the web-served/version-controlled source tree |

## Tools Used
- Nmap
- ldapsearch
- Hashcat (hash format identification; hash and archive cracking attempts)
- LinEnum.sh / `getcap`
- tcpdump
- Wireshark
- `7z2john`
- OpenSSL (as both a legitimate and an abused arbitrary file I/O primitive)
