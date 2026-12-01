# TryHackMe — Cyborg

**Platform:** TryHackMe
**Difficulty:** Easy
**OS:** Linux (Ubuntu)
**Skills:** Web content enumeration, Apache MD5 (`apr1`) hash cracking, BorgBackup encrypted archive extraction, credential hunting, sudo script argument injection

> This writeup redacts/masks credential and flag values, keeping the method visible without handing over the room's answers directly.

## Summary

Cyborg is an easy-rated Linux room with an unusual initial access path built around **BorgBackup**, a deduplicating backup tool. A hash found via web enumeration cracks to a passphrase for an encrypted Borg archive, downloadable from the site itself. Extracting it reveals a note containing SSH credentials for a real user account. Root is obtained by abusing a sudo-permitted backup script that accepts a `-c` (command) argument, which the script passes to a shell without restriction.

## Enumeration

### Nmap

```
22/tcp open  ssh     OpenSSH 7.2p2 Ubuntu 4ubuntu2.10
```

(Web enumeration elsewhere on the box revealed a hidden `/admin` directory and references to **Squid proxy**, alongside an `archive.tar` file available for download.)

### Web Enumeration — Hash and Archive Discovery

Browsing hidden/admin paths on the web server revealed:

- An `/etc`-style exposed file (consistent with a leaked `/etc/squid/passwd`-style credential file) containing an Apache MD5 (`apr1`) password hash associated with a username, `music_archive`.
- A downloadable archive, `archive.tar`, containing a BorgBackup repository.

### Cracking the Hash

```bash
hashcat -m 1600 music_archive.hash /usr/share/wordlists/rockyou.txt
```

This recovered the plaintext:

```
music_archive : squidward
```

## Initial Access

### Extracting the BorgBackup Archive

The downloaded archive was extracted, and the recovered password was used as the **Borg repository passphrase** (Borg encrypts its repositories, and the recovered credential pair doubled as the passphrase needed to access the backup contents):

```bash
tar xf archive.tar
borg list final_archive
# Enter passphrase: squidward
```

Listing confirmed a single archive within the repository, named **`music_archive`** (matching the earlier-found username — a bit of a red herring/naming coincidence in the room's design). It was extracted:

```bash
borg extract final_archive::music_archive
```

### Finding SSH Credentials

The extracted contents mirrored a `/home` directory structure, including files belonging to a user `alex`. A note file within was found containing plaintext credentials:

```
alex : S3cretP@s3
```

### SSH Access

```bash
ssh alex@<target-ip>
```

This provided a shell as **`alex`**, and `user.txt` was retrieved.

## Privilege Escalation

Checking sudo permissions:

```bash
sudo -l
```

```
(ALL : ALL) NOPASSWD: /etc/mp3backups/backup.sh
```

Examining the script's permissions showed it was **read-execute only** for `alex` (not writable), so directly overwriting its contents was not an option. Reading the script's logic, however, revealed it accepted a `-c` flag allowing a custom command to be specified and executed via the script's own logic — intended, presumably, for specifying custom backup actions, but with no restriction on what that command could actually be.

### Exploitation

```bash
sudo /etc/mp3backups/backup.sh -c "/bin/bash"
```

This invoked the script with an arbitrary command — a full interactive bash shell — which the script then executed with root's privileges (since it was run via `sudo`), rather than restricting it to backup-related operations:

```
id
```

```
uid=0(root) gid=0(root) ...
```

`root.txt` was retrieved from `/root/root.txt`, confirming full compromise. *(Reading `alex`'s own `.bash_history` also showed the exact same technique had been used previously, effectively confirming this was the intended path.)*

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Exposed password hash via web enumeration | A credential-bearing file (resembling `/etc/squid/passwd`) was reachable and downloadable from the web server | Never expose authentication files through the web root; restrict access to configuration and credential files entirely |
| Weak, crackable password | The Apache MD5 hash's underlying password was present in common wordlists | Enforce strong, unique passwords; avoid legacy, fast hashing schemes for anything requiring real protection |
| Plaintext credentials in a backed-up note file | A backup archive contained a note with a real account's SSH password in plaintext | Never store credentials in plaintext files, even within personal notes intended to be backed up |
| Unsafe sudo rule accepting arbitrary commands | `backup.sh`'s `-c` flag allowed specifying and executing any command, defeating the purpose of restricting sudo to a single script | Never design privileged scripts to accept and execute arbitrary user-supplied commands; if customization is needed, use a strict allow-list of permitted actions rather than free-form command input |

## Tools Used

- `nmap` — port/service scanning
- Web browser — hidden directory and archive discovery
- Hashcat — Apache `apr1` hash cracking
- BorgBackup (`borg list`, `borg extract`) — encrypted archive extraction
- `ssh` — remote access with recovered credentials
- `sudo` — final privilege escalation via unsafe script argument handling
