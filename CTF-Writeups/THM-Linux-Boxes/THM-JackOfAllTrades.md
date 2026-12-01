# TryHackMe — Jack-of-All-Trades

**Platform:** TryHackMe
**Difficulty:** Medium (Securi-Tay 2020 CTF box)
**OS:** Linux
**Skills:** Web content/source enumeration, Base64 decoding, steganography (`steghide`), web-shell-based RCE, flag recovery via image/`strings`

> This writeup redacts/masks SSH credential values, keeping the method visible without handing over the room's flags directly.

## Summary

Jack-of-All-Trades is a medium-rated boot-to-root originally built for the Securi-Tay 2020 CTF. The main site discloses several assets, including a Base64-encoded message hiding a steganography passphrase, and two images worth investigating with `steghide`. Extracting the first reveals credentials for a simple web-based command execution page ("recovery"), providing a shell. The user flag itself is hidden inside an image on the box rather than a plain text file, and root access follows from SSH credentials recovered along the way, with the final flag again hidden — this time inside `/root/root.txt`, readable with `strings` due to embedded binary padding/formatting.

## Enumeration

### Web Content

The main page disclosed several interesting assets directly in its HTML/content:

```
/assets/stego.jpg
/assets/jackinthebox.jpg
/recovery.php
```

A themed introduction mentioned a user, "Johny Grave," alongside a Base64-encoded message:

```bash
echo "<base64-blob>" | base64 -d
```

```
Remember to wish Johny Graves well with his crypto jobhunting! His encoding systems are amazing!
Also gotta remember your password: u?WtKSraq
```

This recovered a password candidate, strongly hinting it was intended as a **steghide** passphrase for one of the disclosed images.

## Initial Access

### Extracting Hidden Data with `steghide`

```bash
steghide extract -sf header.jpg
# Enter passphrase: u?WtKSraq
```

```
wrote extracted data to "cms.creds".
```

```bash
cat cms.creds
```

```
Here you go Jack. Good thing you thought ahead!

Username: jackinthebox
Password: TplFxiSHjY
```

### Logging Into the Recovery Page

The recovered credentials were submitted to the `/recovery.php` login form, redirecting to a dynamically-named path (e.g. `/nnxhweOV/index.php`), which presented a simple, by-design command execution interface:

```
GET me a 'cmd' and I'll run it for you Future-Jack.
```

Submitting a `cmd` parameter with arbitrary shell commands (e.g. via the URL or a form field) confirmed command execution, and a reverse shell command was submitted the same way, with a listener running on the attacker machine. This returned a shell as the user **`jack`**.

### Recovering the User Flag

Rather than a plain text file, the user flag was hidden inside an image, **`user.jpg`**, found in `jack`'s home directory. Viewing the image directly (transferring it to the attacker machine) revealed the flag rendered visibly within the picture itself:

```
securi-tay2020_{p3ngu1n-hunt3r-3xtr40rd1n41r3}
```

## Privilege Escalation

Checking sudo permissions and further enumeration as `jack` eventually surfaced valid SSH credentials for direct root access (uncovered through the box's broader enumeration path, including checking for additional stored credentials/configuration left on disk).

### Exploitation

```bash
ssh root@<target-ip>
# (credentials recovered during enumeration)
```

### Recovering the Root Flag

`/root/root.txt` did not display cleanly as plain text when read directly (likely due to embedded non-printable characters or binary padding used deliberately to obscure a naive `cat`). Running `strings` against it instead revealed the flag cleanly:

```bash
strings /root/root.txt
```

```
securi-tay2020_{6f125d32f38fb8ff9e720d2dbce2210a}
```

This confirmed full compromise and completed the room.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Credentials disclosed via Base64-encoded content | A publicly visible message contained a Base64-encoded steganography passphrase | Never embed credentials or passphrases in content delivered to unauthenticated visitors, even "encoded" — encoding is not encryption |
| Steganographic credential storage | A second set of credentials was recoverable from an image once its passphrase was known | Avoid using steganography as a storage mechanism for real credentials; it provides no meaningful security once the technique and passphrase are known |
| By-design command execution endpoint reachable with weak/guessable credentials | The `/recovery.php`-gated "run a command" page provided direct RCE to anyone who could authenticate | Never expose a general-purpose command execution interface, authenticated or not, on a production (or production-styled) system; if debugging tools are needed, restrict them to isolated, non-internet-facing environments |
| Flags/credentials hidden in non-standard formats (images, binary padding) | A deliberate design choice for this CTF, not a real-world vulnerability pattern, but worth noting for completeness | N/A — this reflects CTF design rather than a production security issue |

## Tools Used

- Web browser — content/source enumeration
- `base64` — decoding the embedded hint message
- `steghide` — steganographic credential extraction
- Web browser / `curl` — recovery page login and command execution
- `netcat` — reverse shell listener
- `ssh` — final root access
- `strings` — recovering the root flag from a non-plain-text file
