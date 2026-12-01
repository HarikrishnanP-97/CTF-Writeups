# Hack The Box — Valentine

**Platform:** Hack The Box
**Status:** Retired — safe to publish per HTB policy (retired 28 Jul 2018)
**Difficulty:** Easy (officially rated)
**OS:** Linux (Ubuntu, running a deliberately outdated kernel and OpenSSL version)
**Target IP:** 10.10.10.79
**Skills:** CVE-2014-0160 (Heartbleed), hex-encoded RSA private key recovery, passphrase-protected SSH key authentication, root-owned `tmux` socket hijacking, CVE-2016-5195 (Dirty COW) as an alternate root path
**Redaction note:** Plaintext credentials and flag contents are replaced with `[REDACTED]` below. The method and every command stay fully visible and reproducible.

## Summary
Valentine is a Linux box purpose-built around two headline OpenSSL/kernel-era vulnerabilities: Heartbleed and Dirty COW. The web server's TLS stack leaks a password straight out of server memory via the Heartbleed bug, and a hidden `/dev` directory exposes a hex-encoded, passphrase-protected SSH private key — combining the two yields authenticated access as the user `hype`. From there, root is reachable two different ways: the intended path hijacks a `tmux` session root left attached to a world-discoverable socket, while an unintended-but-valid alternate path exploits the host's unpatched kernel directly via Dirty COW.

## Enumeration

### Nmap
| Port | Service | Notes |
|---|---|---|
| 22/tcp | SSH | OpenSSH 5.9p1 on Ubuntu — an old enough version/distro pairing to be a deliberate signal that this host predates several well-known 2014-2016 vulnerabilities |
| 80/tcp | HTTP | Serves a static page |
| 443/tcp | HTTPS | The actual vulnerable service — same web content as port 80, but over TLS |

The age of the underlying Ubuntu/OpenSSL build is the single biggest clue on this box — a modern distro wouldn't be vulnerable to what's coming next, so confirming the version mismatch early (rather than assuming "it's just HTTP/HTTPS, nothing to see") is what should redirect enumeration toward the TLS stack specifically rather than the web application content.

### Spotting Heartbleed
The page served on port 80/443 displays an image of a bleeding heart — a direct visual reference to the Heartbleed branding used when the vulnerability was publicly disclosed in 2014. This is a built-in hint rather than a coincidence: CVE-2014-0160 is a bounds-checking failure in OpenSSL's TLS/DTLS heartbeat extension, where a client can send a heartbeat request claiming a payload length far larger than the data actually supplied, and the vulnerable server echoes back memory **up to that claimed length** regardless of what was really sent — leaking adjacent heap memory that can contain anything the process had recently handled: private keys, session data, or, as here, plaintext secrets.

Confirming the vulnerability and then exploiting it are two different steps:
```
nmap --script ssl-heartbleed -p 443 10.10.10.79
```
confirms exposure, and a dedicated PoC script (e.g. `searchsploit`'s copy, EDB-ID 32764, or any of the several public Heartbleed Python scripts) actually performs repeated heartbeat requests and dumps the leaked memory:
```
python 32764.py 10.10.10.79 | grep -v "00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00"
```
Filtering out runs of null bytes cuts down the mostly-empty leaked memory to the chunks actually worth reading manually. Among the noise, a base64 string surfaces:
```
echo aGVhcnRibGVlZGJlbGlldmV0aGVoeXBlCg== | base64 -d
```
which decodes to a plaintext password:
```
creds: [REDACTED] (decoded Heartbleed-leaked password)
```
This is Heartbleed doing exactly what it's capable of and nothing more — the bug itself doesn't "steal credentials," it leaks arbitrary recently-used memory, and in this case the server-side application happened to have base64-encoded a password sitting in memory at leak time. On a real target, repeated leaks are typically needed before anything useful turns up, since the vulnerability has no control over *what* memory it exposes.

### Finding the key — directory brute-forcing
With a password in hand but no username or login surface yet, directory brute-forcing against the web root turned up a `/dev/` path containing two files: `hype_key` and `notes.txt`. The filename `hype_key` does double duty here — it both strongly implies the associated username (`hype`) and, by the `_key` suffix, implies SSH key material rather than arbitrary data. `notes.txt` adds a hint that "sensitive contents" have been run through some kind of decoder, which matters for the next step.

### Recovering the RSA private key
Viewing `hype_key` directly shows a long run of hex-pair bytes rather than a PEM-formatted key — someone (in-universe, the box's fictional "hype" user) hex-encoded the key before leaving it on the server, likely as a low-effort attempt at obscurity rather than real protection. Converting hex back to raw text (CyberChef's "From Hex" recipe, or equivalently `xxd -r -p`) recovers a standard PEM-formatted RSA private key — but with a stray space inserted after every character, a cosmetic artifact of however the hex was originally generated/pasted, which breaks key parsing until it's stripped:
```
sed 's/ //g' key > sshkey
```
The result is a valid, but passphrase-protected, OpenSSH private key — explaining why the Heartbleed-leaked password from earlier was still necessary even after recovering the key file itself: the key alone isn't sufficient to authenticate.

## Initial Access

### Shell as hype
With both the private key and its unlocking passphrase in hand, SSH authentication is straightforward:
```
chmod 600 sshkey
ssh -i sshkey hype@10.10.10.79
# passphrase: [REDACTED]
```
This lands an interactive shell as `hype` and the user flag.
```
Flag (user.txt): [REDACTED]
```

## Privilege Escalation

### Intended path — hijacking a root `tmux` session
Reviewing `hype`'s own `~/.bash_history` surfaced a command that doesn't belong to a normal user session:
```
tmux -S /.devs/dev_sess
```
`tmux -S <path>` tells `tmux` to use a specific Unix socket file rather than its default, session-managed socket path under `/tmp`. Critically, a `tmux` socket's permissions are set by whoever created it — not by `tmux` itself enforcing any particular security model — so if root created this socket world-connectable (or simply left it group/owner-permissive and discoverable), **anyone who can reach the socket file and run the same command can attach to that existing session**, inheriting whatever shell and privileges were already running inside it. This is conceptually identical to leaving an unlocked, already-authenticated terminal physically sitting open — the authentication already happened; connecting to the socket doesn't re-authenticate anything.

Confirming the session was still live before attempting to attach is good practice (there's no point trying to hijack a session that already exited):
```
ps -ef | grep -i tmux
```
With the process still present, reusing the exact command from the history file reattaches to root's own live session:
```
tmux -S /.devs/dev_sess
```
```
whoami
# root
Flag (root.txt): [REDACTED]
```

### Alternate path — CVE-2016-5195 (Dirty COW)
Independent of the `tmux` socket exposure, this host's kernel version is also vulnerable to Dirty COW (CVE-2016-5195), a race condition in the Linux kernel's copy-on-write (COW) memory handling. The bug allows an unprivileged local process to win a race between a write to a private read-only memory mapping and the kernel's copy-on-write page replacement, resulting in the ability to write to memory that should have been immutable — including, with the right mapping target, **read-only files the calling user doesn't otherwise have write access to**, such as `/etc/passwd`.

```
uname -a
# confirms an affected kernel version (2.6.22–3.9 range originally reported, though many
# later-patched-but-still-vulnerable distro kernels were also affected prior to backported fixes)
```

The classic exploitation path for this specific CVE on `/etc/passwd` doesn't need any kernel-level shellcoding — it targets the password database file directly:
```
searchsploit -m exploits/linux/local/40839.c
gcc -pthread 40839.c -o dirty -lcrypt
./dirty
```
This particular PoC (by "FireFart") uses the race condition to overwrite `/etc/passwd` in place, appending (or replacing the root line with) a new UID-0 account — prompting interactively for a password to hash into that new entry, and backing up the original file first so the change is reversible. Once it completes:
```
su firefart
# password: whatever was entered at the prompt
```
```
id
# uid=0(firefart) gid=0(root) groups=0(root),...
```
confirms a second, fully independent root — `firefart`, a UID-0 account with primary group `root`, created entirely through a kernel-level memory corruption bug rather than any application-level misconfiguration. This path exists on the box regardless of whether the `tmux` socket issue is ever found, which is worth noting precisely because it demonstrates that "the intended path" and "a viable path" aren't always the same thing — a real engagement would flag both root causes independently rather than stopping at the first one found.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| CVE-2014-0160 (Heartbleed) | Missing bounds check on the attacker-supplied length field in OpenSSL's TLS heartbeat extension, allowing out-of-bounds heap reads | Upgrade to OpenSSL 1.0.1g or later (where the bug was patched); rotate any secrets/keys that may have been exposed on any host ever running a vulnerable version |
| Secrets exposed via leaked process memory | Application-level password handled in a way that left it sitting in heap memory reachable by the heartbeat leak | Avoid base64-encoding/decoding sensitive values in the request-handling path of a TLS-terminating process; keep secrets out of long-lived memory where possible |
| Weak key-protection practice | SSH private key hex-encoded and left in a web-accessible directory — obscurity, not real access control | Never store private key material inside web-server document roots, encoded or otherwise; restrict key file permissions and storage location entirely outside the web root |
| World-/group-discoverable root `tmux` socket | A root-owned `tmux` session was started with a custom, permissively-accessible socket path, and the command was logged in a regular user's shell history | Never run privileged interactive sessions on sockets reachable by lower-privileged users; clear or restrict shell history for commands that expose session-attachment paths; treat `.bash_history` as sensitive, readable-by-self-only by default |
| CVE-2016-5195 (Dirty COW) | Unpatched kernel vulnerable to a copy-on-write race condition allowing writes to nominally read-only memory mappings | Apply the kernel patch (backported fixes landed in late 2016 across all major distributions); maintain a regular kernel patch cadence rather than relying on application-layer hardening alone |

## Tools Used
- `nmap` (including the `ssl-heartbleed` NSE script)
- A Heartbleed PoC script (`searchsploit`/EDB-ID 32764, or equivalent public tooling)
- `gobuster`/`dirb` (directory brute-forcing)
- CyberChef / `xxd -r -p` (hex-to-text conversion)
- `sed` (cleanup of spurious whitespace in the recovered key)
- `ssh`
- `tmux`
- `gcc`, the Dirty COW PoC (EDB-ID 40839)
