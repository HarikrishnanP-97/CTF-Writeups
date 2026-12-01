# Hack The Box — Brainfuck

**Platform:** Hack The Box
**Difficulty:** Insane
**OS:** Linux
**Target IP:** 10.10.10.17
**Skills:** TLS-certificate subdomain enumeration, WordPress plugin authentication-bypass/privilege-escalation chain (WP Support Plus Responsive Ticket System, EDB-41006), credential pivoting through email/forum, one-time-pad (Vernam cipher) decryption, SSH private-key passphrase cracking, RSA decryption from leaked `p`/`q`/`e`
**Status:** Retired — safe to publish per HTB policy
**Redaction note:** Flag contents are replaced with `[REDACTED]` below; the method used to obtain them is left fully intact and reproducible. Intermediate application/forum credentials recovered along the way are also redacted in the body, since they function as reusable secrets for the box the same way flags do.

## Summary
Brainfuck is a long, credential-pivoting chain rather than a single memorable exploit. A vulnerable WordPress ticketing plugin allows authenticating as any user without a password, which leads to an SMTP credential, which unlocks a mailbox, which contains a second credential for a private forum, which contains a one-time-pad-encrypted SSH private key, which is itself passphrase-protected and crackable offline. Privilege escalation is a pure applied-cryptography challenge: a SageMath script on the box encrypts `root.txt` with RSA and leaves `p`, `q`, and `e` sitting in a debug file, making full key recovery and decryption trivial once that's understood.

## Enumeration

### Nmap
| Port | Service |
|------|---------|
| 22 | SSH |
| 25 | SMTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |

The mail-protocol ports (25/110/143) are a strong early signal that this box has a working mail system that will matter later — most HTB boxes don't bother standing up POP3/IMAP unless a mailbox is part of the intended path.

### TLS certificate / virtual host enumeration
The HTTPS certificate's Subject Alternative Name field leaks additional hostnames that aren't otherwise discoverable — `brainfuck.htb`, `www.brainfuck.htb`, and `sup3rs3cret.brainfuck.htb` — plus the email address `orestis@brainfuck.htb`, which recurs throughout the box and effectively names the account to target. Adding all three to `/etc/hosts` and visiting each shows: a default nginx page on the bare domain, a WordPress install on `www`, and (not yet reachable without credentials) the "super secret" subdomain.

### WordPress enumeration
```bash
wpscan --url https://brainfuck.htb --disable-tls-checks --api-token $WPSCAN_API
```
The scan identifies the outdated plugin **WP Support Plus Responsive Ticket System 7.1.3**, along with a post on the site itself mentioning that "SMTP integration is ready" — a hint that email functionality is wired up and will be relevant.

## Initial Access

**Technique 1: WP Support Plus Responsive Ticket System < 8.0.0 — authentication bypass to arbitrary-user login (EDB-41006)**

The plugin's AJAX handler for its "login as guest via Facebook" feature calls WordPress's `wp_set_auth_cookie()` using a username taken directly from the request, with no verification that the caller actually owns that account or has gone through any real authentication step. `wp_set_auth_cookie()` is the same function WordPress core uses after a successful login to set the session cookies that mark a browser as authenticated — calling it directly, with an attacker-chosen username, means the plugin hands out a fully valid authenticated session for *any* account on request:

```html
<form method="post" action="http://brainfuck.htb/wp-admin/admin-ajax.php">
  Username: <input type="text" name="username" value="administrator">
  <input type="hidden" name="email" value="sth">
  <input type="hidden" name="action" value="loginGuestFacebook">
  <input type="submit" value="Login">
</form>
```
Hosting this locally and submitting it with `username=admin` sets the admin auth cookie in the browser, and refreshing the WordPress site confirms an authenticated admin session — with no password, 2FA, or any other credential involved.

The usual next step from an authenticated WordPress admin session — editing a theme file or uploading a malicious plugin to get code execution — doesn't work here, because the web server user has no write access to the plugin/theme files. This is a deliberate dead end pointing toward the intended path instead: browsing the admin panel's installed plugins turns up **Easy WP SMTP**, whose settings page stores an outgoing-mail password. The field is masked in the UI, but since it's rendered client-side, simply inspecting the page source reveals it in plaintext: `orestis : [REDACTED]`.

**Technique 2: Credential pivot through mailbox → private forum → one-time-pad-encrypted SSH key**

With a working SMTP password for `orestis`, an IMAP mail client (Evolution) is configured against `brainfuck.htb:143` to read the mailbox directly rather than trying to re-use the password somewhere more obvious — this matters because the mail protocols exposed in the initial Nmap scan only make sense as an attack surface once credentials exist to use them. Two emails are present; the second contains a second, distinct credential pair for the previously-unreachable `sup3rs3cret.brainfuck.htb` forum: `orestis : [REDACTED]`.

Logging into the forum surfaces three threads that read as an in-character conversation between `orestis` and `admin`/`root`, one of which is explicitly described as encrypted and references SSH access being permitted for `orestis`. The encrypted content is a **one-time pad (Vernam cipher)** — a cipher that, used correctly with a truly random, single-use key, is information-theoretically unbreakable, but here is solvable because the "key" is effectively a puzzle planted by the box designer rather than genuine OTP key material; decoding it (via an online Vigenère/OTP decoder) reveals a link to `orestis`'s private SSH key (`id_rsa`).

The recovered key is itself passphrase-protected, so the passphrase is attacked offline rather than guessed interactively:
```bash
ssh2john.py id_rsa > brainfuck-orestis.hash
john brainfuck-orestis.hash --wordlist=/usr/share/wordlists/rockyou.txt
```
`john` recovers the passphrase (`[REDACTED]`), and the key is used to SSH in as `orestis`.

User flag: `[REDACTED]`

## Privilege Escalation

**Technique: RSA key recovery and decryption from a SageMath script that leaks its own private parameters**

`orestis`'s home directory contains three files that don't belong to a normal user environment: `encrypt.sage`, `debug.txt`, and `output.txt`. `encrypt.sage` is a script written for **SageMath** (a Python-based computer-algebra system commonly used for exactly this kind of cryptographic prototyping) that generates a 1024-bit RSA keypair, uses it to encrypt the contents of `/root/root.txt`, writes the ciphertext to `output.txt` — and, critically, **writes the private primes `p` and `q` and the public exponent `e` straight into `debug.txt`**, evidently left over from debugging the script rather than anything intended to be exposed.

Having `p`, `q`, and `e` is enough to reconstruct the entire RSA private key and decrypt the ciphertext directly, without needing to factor a large composite modulus the way an attacker normally would against RSA — the hard part of breaking RSA (factoring `n` into its prime components) has already been done *for* the attacker by the leak itself:

```python
N = p * q
phi = (p - 1) * (q - 1)
d = inverse(e, phi)          # modular inverse of e mod phi(N)
m = pow(c, d, N)             # c = ciphertext read from output.txt, as an integer
flag = long_to_bytes(m).decode()
print(flag)
```

Running this (adapted from a published writeup for a similarly-structured crypto CTF challenge, since the underlying math is identical regardless of the specific challenge it was written for) against the values in `debug.txt` and `output.txt` recovers the root flag directly as the decrypted plaintext.

Root flag: `[REDACTED]`

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| WP Support Plus Responsive Ticket System auth bypass | Plugin's AJAX "guest login" handler called `wp_set_auth_cookie()` with an unvalidated, attacker-supplied username | Update to plugin version ≥ 8.0.0; never call session-granting functions with client-controlled identity values without independent verification |
| Cleartext secret exposed client-side | SMTP password was masked visually but present in the page's HTML/DOM, not actually protected | Never render secrets to the client even "hidden" — mask or omit them server-side, or require re-authentication to view them |
| Credential reuse across services (web → mail → forum → SSH) | Each compromised credential unlocked another service rather than access being compartmentalized | Use distinct, non-derivable credentials per service; apply least-privilege so a web-app compromise doesn't cascade into mail and SSH access |
| Debug artifacts leaking cryptographic secrets | `encrypt.sage` wrote RSA's private primes and exponent to a plaintext debug file alongside the ciphertext it produced | Never log or persist private key material, even for debugging; strip debug output before any script handles real secrets |

## Tools Used
- Nmap
- OpenSSL / browser TLS certificate inspection
- WPScan
- Searchsploit / EDB-41006
- Evolution (IMAP mail client)
- Online one-time-pad / Vigenère decoder
- `ssh2john` + John the Ripper
- SageMath (reading `encrypt.sage`)
- Python (RSA decryption script)
