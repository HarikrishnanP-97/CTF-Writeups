# Hack The Box — Jeeves

**Platform:** Hack The Box
**Difficulty:** Medium
**OS:** Windows
**Target IP:** 10.10.10.63
**Skills:** Jenkins Groovy Script Console remote code execution, KeePass database (`.kdbx`) offline password cracking, pass-the-hash authentication (Impacket `psexec.py`), NTFS Alternate Data Stream (ADS) flag concealment
**Status:** Retired — safe to publish per HTB policy
**Redaction note:** Flag contents are replaced with `[REDACTED]` below; the method used to obtain them is left fully intact and reproducible.

## Summary
Jeeves hides its real attack surface behind a non-default path on a non-standard port: a Jenkins instance reachable only once its URL base path is discovered through directory brute-forcing. Jenkins' own script console gives immediate code execution as the service account. Privilege escalation runs through a KeePass password database found on disk — cracked offline, then used both for its stored plaintext passwords and for an NTLM hash stashed inside one of its entries, which works directly for pass-the-hash authentication as Administrator. The root flag itself is hidden using an NTFS feature (Alternate Data Streams) rather than sitting in a normal file.

## Enumeration

### Nmap
| Port | Service |
|------|---------|
| 80 | Microsoft IIS |
| 135 | msrpc |
| 445 | SMB |
| 50000 | Jetty (Java web server) |

Port 80 shows a parody "Ask Jeeves" search page; searching anything returns a static `/error.html` styled as an ASP.NET error page — a dead end rather than a real application. SMB on 445 isn't accessible for enumeration, and directory brute-forcing port 80 directly turns up nothing.

Port 50000 identifies itself as **Jetty 9.4** but returns an error on its root path. Standard directory brute-forcing wordlists miss the real path here; switching wordlists (to one including application-name-style entries rather than generic web paths) turns up `/askjeeves` — a deliberately-renamed Jenkins base path rather than the default `/`, explaining why it wasn't found initially. Visiting `http://10.10.10.63:50000/askjeeves` confirms a full **Jenkins** instance.

## Initial Access

**Technique: Jenkins remote code execution via a build job or the Groovy Script Console**

Jenkins is a CI/CD automation server whose entire purpose is running arbitrary build steps and scripts on behalf of authenticated users — meaning once any level of usable access is available, code execution is effectively a built-in, intended feature rather than something that needs to be separately exploited. Two equivalent routes are demonstrated here:

**Option A — Freestyle project build step.** A new "Freestyle project" item is created, and a build step is added under **"Execute Windows batch command"**:
```
cmd /c whoami
```
Running the build and checking its console output confirms command execution as the user `kohsuke` — the account Jenkins itself runs as on this box.

**Option B — Groovy Script Console.** Under **Manage Jenkins → Script Console**, Jenkins exposes a field for running arbitrary **Groovy** code directly in the context of the Jenkins process — a deliberately powerful administrative feature with essentially no safe way to expose it to untrusted users, since Groovy can freely shell out to OS commands:
```groovy
println "cmd.exe /c whoami".execute().text
```
This confirms the same `kohsuke` identity. Swapping in a Nishang PowerShell reverse-shell payload and running it the same way:
```bash
rlwrap -cAr nc -lvnp 9001
```
```groovy
println "<Nishang PowerShell reverse shell payload>".execute().text
```
returns an interactive shell as `kohsuke`.

User flag: `[REDACTED]`

## Privilege Escalation

**Technique: Offline KeePass database cracking → stored credentials and an embedded NTLM hash → pass-the-hash as Administrator**

Enumeration shows only two accounts exist on the box: `kohsuke` and `Administrator` — narrowing the privilege-escalation target to exactly one account from the start. Browsing `kohsuke`'s home directory turns up `Documents\CEH.kdbx` — a **KeePass** password-manager database file, which stores arbitrary numbers of credentials behind one master password, encrypted at rest.

Rather than setting up a separate file-transfer channel, the file is copied directly into Jenkins' own build workspace (a directory Jenkins already serves over HTTP for job artifacts), making it trivially downloadable through the browser:
```
PS C:\Users\Administrator\.jenkins\workspace\0xdf> copy \users\kohsuke\Documents\CEH.kdbx .
```
Viewing the corresponding workspace page in the Jenkins UI exposes the file for direct download, after which it's removed from the server (`del CEH.kdbx`) to avoid leaving it needlessly exposed.

`keepass2john` converts the database's encryption header into a crackable hash format:
```bash
keepass2john CEH.kdbx
```
Since the resulting hash line is prefixed with the database's own internal username/label (a `username:hash` format), Hashcat is run with `--user` so it correctly strips that prefix before attempting to crack the hash itself rather than treating it as part of the ciphertext:
```bash
hashcat CEH.kdbx.hash /usr/share/wordlists/rockyou.txt --user
```
This recovers the master password: `moonshine1`.

With the master password known, the database's full contents are read out via `kpcli` (a command-line KeePass client) rather than needing a GUI:
```bash
kpcli --kdb CEH.kdbx
find .
show -f 0
show -f 1
```
The stored plaintext passwords are compiled into a wordlist and sprayed against the Administrator account with CrackMapExec, but none of them work directly — a useful reminder that a cracked credential store doesn't guarantee the right password is simply sitting in plaintext. Re-examining the database's entries more carefully, one labeled **"Backup stuff"** contains not a plaintext password but what is recognizably an **NTLM hash** rather than a human password.

Rather than attempting to crack this hash further (NTLM hashes are not reversible to plaintext through normal wordlist attacks in the way a salted KeePass master password is, and brute-forcing it isn't necessary), it's used directly for **pass-the-hash** authentication — since Windows' NTLM authentication protocol accepts a valid NTLM hash in place of ever needing the underlying plaintext password:
```bash
crackmapexec smb 10.10.10.63 -u administrator -H e0fb1fb85756c24235ff238cbe81fe00
```
Confirming a successful authentication, the same hash is used with Impacket's `psexec.py` to obtain a full interactive session:
```bash
psexec.py -hashes aad3b435b51404eeaad3b435b51404ee:e0fb1fb85756c24235ff238cbe81fe00 administrator@10.10.10.63 cmd.exe
```
This returns a shell as `Administrator`.

**Finding the root flag: NTFS Alternate Data Streams**

A plain-looking text file, `hm.txt`, is found but its visible content gives no flag — only a hint to "look deeper." NTFS supports **Alternate Data Streams (ADS)**: a single file can carry additional, separately-named data streams beyond its normal (default, unnamed) content, which standard directory listings and `type`/`cat`-style commands don't show by default. Listing streams explicitly:
```
dir /R
```
reveals a stream attached to `hm.txt` named `root.txt`. A standard `type` command won't read a named stream directly, but redirecting through `more` with the `filename:streamname` syntax does:
```
more < hm.txt:root.txt
```
This reveals the root flag.

Root flag: `[REDACTED]`

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Unauthenticated/unrestricted Jenkins access | Jenkins instance (reachable at a non-default but discoverable path) allowed job creation and Script Console use without proper access control | Enable Jenkins' security realm and authorization matrix; never leave the Script Console reachable by unauthenticated or low-trust users — it is equivalent to full code execution by design |
| Sensitive credential store left on disk, readable by a low-privilege account | `CEH.kdbx` was stored in a location the compromised service account could read and exfiltrate | Store credential databases with strict file permissions, separate from any account a web-facing service might run as; avoid leaving long-lived secrets on a build/CI host entirely |
| Weak KeePass master password | `moonshine1` was crackable via a standard wordlist attack | Use a long, high-entropy master password for any password-manager database, especially one stored on a networked or service-accessible host |
| NTLM hash reusable via pass-the-hash | Windows NTLM authentication accepts a captured/stored hash without requiring the underlying plaintext password | Disable NTLM authentication where possible in favor of Kerberos; enable Credential Guard/LSA protections and rotate any credential whose hash may have been exposed |
| Sensitive data hidden via Alternate Data Streams | While not itself a vulnerability, reliance on ADS to "hide" the flag mirrors a real technique attackers and malware use to conceal data/payloads from casual inspection | Be aware that `dir /r`, Sysinternals `streams.exe`, or similar tooling is needed to fully audit a Windows filesystem for hidden stream content |

## Tools Used
- Nmap
- Gobuster/dirb (directory brute-forcing, multiple wordlists)
- Jenkins (Freestyle job + Groovy Script Console)
- Nishang (PowerShell reverse shell)
- `keepass2john`
- Hashcat
- `kpcli`
- CrackMapExec
- Impacket `psexec.py`
