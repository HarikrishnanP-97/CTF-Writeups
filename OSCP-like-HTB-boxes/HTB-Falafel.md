# Hack The Box — Falafel

**Platform:** Hack The Box
**Difficulty:** Hard
**OS:** Linux
**Target IP:** 10.10.10.73
**Skills:** Username enumeration via differential login error messages, blind SQL injection (SQLMap), PHP "magic hash" type-juggling authentication bypass, PHP filename-truncation upload-filter bypass, hardcoded-credential discovery, `/dev/fb0` framebuffer credential recovery, Linux `disk`-group privilege escalation via `debugfs`
**Status:** Retired — safe to publish per HTB policy
**Redaction note:** Flag contents are replaced with `[REDACTED]` below; the method used to obtain them is left fully intact and reproducible. Intermediate application/database credentials recovered along the way are also redacted, since they function as reusable secrets for the box the same way flags do.

## Summary
Falafel is a long chain of small, individually well-known PHP and Linux misconfigurations stacked on top of each other. Differential login error messages leak valid usernames, SQL injection dumps password hashes, and one of those hashes turns out to be exploitable through PHP's infamous "magic hash" type-juggling bug rather than needing to be cracked at all — giving full admin access with zero real passwords known. Admin access unlocks an image-upload feature whose extension filter is defeated with a filename-length truncation trick, giving code execution. From there, hardcoded database credentials, a physically-logged-in user's framebuffer, and finally an unsafe `disk`-group membership combine to reach root.

## Enumeration

### Nmap
| Port | Service |
|------|---------|
| 22 | SSH |
| 80 | Apache httpd 2.4.18 |

`robots.txt` disallows `.txt` files specifically — an unusual, overly-specific entry that's effectively a hint to include `.txt` in any directory brute-force wordlist's extension list, since a developer wouldn't normally think to block a generic extension like this unless there were a specific file they were trying to keep out of search-engine indexes.

### Web enumeration
The homepage names the hostname `falafel.htb` (added to `/etc/hosts`) and shows a login form. Directory brute-forcing with the `.txt` extension turns up `cyberlaw.txt`, which reads as an in-character complaint from the site owner: a user named **chris** was apparently able to log into the owner's account without knowing the password, and then gained full control of the site through the image-upload feature despite URL filtering supposedly being in place. This single file effectively hands over the two things needed to plan the entire rest of the attack: a valid username (`chris`) and advance notice that the upload feature's filter has a bypass.

### Username enumeration via error-message differences
Submitting an invalid username/password returns a generic `"try again"` message, but submitting a *valid* username with any password returns a different, username-specific message: `"Wrong identification: admin"`. This distinction — information disclosure through inconsistent error handling — is a classic username-enumeration oracle, since the application is effectively telling an attacker whether or not a given username exists before any password has even been checked. Automating this against a wordlist:
```bash
wfuzz -c -w /opt/SecLists/Usernames/Names/names.txt -d "username=FUZZ&password=abcd" -u http://10.10.10.73/login.php --hh 7074
```
(filtering out the baseline "not found" response length) confirms two valid accounts: `admin` and `chris`.

## Initial Access

**Technique 1: Boolean-based blind SQL injection (SQLMap) → password hash dump**

The login form is vulnerable to SQL injection, detected and exploited with SQLMap directly against a captured login request:
```bash
sqlmap -r login-chris.request --level 5 --risk 3 --batch --string "Wrong identification"
```
The `--string` flag tells SQLMap to use the presence/absence of the `"Wrong identification"` text as its true/false oracle — necessary here because the injection is blind (no error messages or visible data leak directly), so SQLMap has to infer true/false conditions purely from which of the two known response variants comes back. With the injection confirmed, the full `users` table is dumped:
```bash
sqlmap -r login-chris.request --level 5 --risk 3 --batch --string "Wrong identification" --dump
```
This returns:
```
admin : 0e462096931906507119562988736854
chris : d4ee02a22fc872e36d9e3751ba72ddc8   (cracks to: juggling)
```
`chris`'s hash cracks normally via a wordlist to the password `juggling` — and that password is itself the second hint in the chain: logging in as `chris` shows a profile page that repeatedly references "juggling," which is the pointer toward **PHP type juggling** as the mechanism needed for the admin account.

**Technique 2: PHP "magic hash" type-juggling authentication bypass**

The `admin` password hash, `0e462096931906507119562988736854`, is an MD5 hash that happens to consist of `0e` followed entirely by digits. PHP's loose comparison operator (`==`) has a well-known quirk: when comparing two strings that both match the pattern `^0e[0-9]+$`, PHP interprets them as being written in scientific notation (`0 × 10^something`) and casts both to the float value `0` before comparing — meaning **any** two such "`0e...`"-shaped strings will compare as equal under `==`, regardless of their actual digit content, as long as the application's authentication logic uses `==` (or `!=`) instead of a strict `===` comparison. Hashes with this shape are informally called **magic hashes**.

Since the stored admin hash already has this shape, logging in doesn't require cracking it at all — only supplying *any* password whose MD5 hash also happens to match the `0e[0-9]+` pattern. A known magic-hash input value, `240610708` (whose MD5 digest is itself a `0e`-prefixed all-digit string), is used directly as the "password":
```
creds : admin : 240610708
```
This authenticates as `admin` with a value that was never the real password — the login check simply can't tell the difference once both sides collapse to the same loosely-compared value.

## Shell as www-data

**Technique: PHP filename-truncation upload-filter bypass**

The admin dashboard exposes `upload.php`, which takes a **URL** to an image and fetches it server-side with `wget` rather than accepting a direct file upload — and it does reject non-image extensions outright when tested normally. The admin profile page's "know your limits" quote is the hint here, pointing at a length limitation rather than a content/extension check. Uploading a filename padded out to 237 characters produces a subtly different error response than a normal rejection — indicating the filter is hitting some kind of length boundary rather than a clean validation failure.

The underlying bug: many filesystems/PHP configurations silently truncate overly long filenames at a fixed byte length. By naming the uploaded file so that its real, forbidden extension (`.php`) sits *within* the length limit but a harmless, allowed-looking suffix (`.png`) extends past the truncation point, the filter only ever inspects the full intended name (ending `.png`, which passes) while the filesystem actually stores a truncated version of the name that ends in `.php` once the extra trailing characters are cut off:
```
shellname-padded-to-237-chars....php.png   →  (stored, truncated) → shellname-padded....php
```
The uploaded file lands with a `.php` extension and is directly executable:
```bash
curl "http://10.10.10.73/uploads/0515-1930_45ed3e0a6a8c22db/AAAA...AAAA.php?cmd=id"
```
confirms command execution. Swapping the shell's contents for a PHP reverse shell and requesting it the same way:
```bash
nc -lnvp 9001
```
```bash
curl "http://10.10.10.73/uploads/.../AAAA...AAAA.php"
```
lands an interactive shell as `www-data`.

## Shell as moshe

**Technique: Hardcoded database credentials reused for OS-level login**

Enumeration shows two users with home directories on the box: `moshe` and `yossi`. `/var/www/html/connection.php` — the application's database connection file — contains hardcoded MySQL credentials:
```
creds : moshe : falafelIsReallyTasty
```
Credential reuse between the application's database account and `moshe`'s own Unix account means this password works directly for `su moshe`, landing a shell as that user.

User flag: `[REDACTED]`

## Shell as yossi

**Technique: Recovering a password from another user's live framebuffer device**

`w` shows that **yossi is physically/actively logged into the machine's console** at this moment — an unusual condition to notice during enumeration, and one that implies whatever is currently being displayed on that console's screen is retrievable. Checking which special device files the current user's groups grant access to:
```bash
find / -group video 2>/dev/null
```
surfaces `/dev/fb0` — the raw Linux **framebuffer device**, i.e. the literal pixel data currently being rendered to the console's display. Since group membership grants read access to it, the entire current screen contents can simply be copied out:
```bash
cat /dev/fb0 > framebuffer.raw
```
Transferred to an attacker machine and opened as a raw image (matching the console's known resolution/color depth) in an editor such as GIMP, the dumped framebuffer visibly shows yossi's screen at the moment of capture — which happens to contain their password in plain view. This password is used to SSH in directly as `yossi`.

## Privilege Escalation

**Technique: Abusing `disk`-group membership to bypass the filesystem entirely via `debugfs`**

`yossi`'s group memberships include **`disk`** — a group that, when granted to a non-root account, is effectively equivalent to handing out root access, because it grants raw read/write access to the underlying block devices (`/dev/sd*`, `/dev/hd*`) that the filesystem is built on top of. Normal file permissions (owner/group/mode bits, ACLs) are enforced by the filesystem driver when accessing files *through the filesystem* — but reading the raw block device directly bypasses that layer completely, since nothing is mediating access at the block level once you can open the device node itself. This is why membership in `disk` (or similarly dangerous groups like `kmem`/`mem`) should never be granted to an unprivileged account.

Identifying the root filesystem's underlying device:
```bash
cat /proc/cmdline
findfs UUID=ccba94d2-0b82....
```
**`debugfs`** — a standard ext2/3/4 filesystem debugging utility — is then pointed directly at the raw device, which lets it read any file on the filesystem by walking its on-disk structures manually, entirely independent of the kernel's normal permission-checking filesystem layer:
```bash
debugfs /dev/sda1
```
From within `debugfs`, the root flag is readable directly, and so — far more usefully for getting an actual interactive root shell rather than just one file's contents — is root's SSH private key:
```
debugfs: cat /root/.ssh/id_rsa
```
With the key saved locally and given correct permissions:
```bash
ssh -i id_rsa root@10.10.10.73
```
This lands a shell as root.

Root flag: `[REDACTED]`

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Username enumeration | Login form returned distinct error messages for "unknown user" vs. "wrong password" | Return an identical, generic error message regardless of which part of the credential check failed |
| SQL injection in login form | User input concatenated into a SQL query rather than parameterized | Use parameterized queries/prepared statements for all database access |
| PHP magic-hash authentication bypass | Password hash comparison used loose (`==`) rather than strict (`===`) comparison | Always use `===`/`hash_equals()` for cryptographic/security-sensitive string comparisons in PHP |
| Filename-truncation upload bypass | Upload validation checked the full submitted filename, but the storage layer silently truncated it to a shorter length before the extension check's result was actually enforced | Validate the extension of the filename *as it will actually be stored*, not as submitted; enforce a strict filename length limit before any extension logic runs |
| Hardcoded database credentials reused for OS login | Same password used for both the app's DB account and a real Unix user account | Never reuse application secrets as OS account passwords; store DB credentials in a secrets manager or restricted config, not a world-readable web file |
| Framebuffer device readable via `video` group | A logged-in user's on-screen content (including a password) was recoverable by any process with `video` group access | Avoid typing sensitive values into a console with other local users/groups present; restrict `/dev/fb*` permissions tightly |
| `disk` group granted to a non-root user | `disk` group membership gives raw block-device access, equivalent to full filesystem bypass of all permissions | Never add ordinary user accounts to `disk`, `kmem`, or other raw-device groups |

## Tools Used
- Nmap
- Gobuster/dirb (directory brute-forcing, with `.txt` extension)
- wfuzz (username enumeration)
- SQLMap
- Hashcat/John the Ripper (hash cracking)
- Magic-hash reference lists (PayloadsAllTheThings)
- Netcat
- GIMP (raw framebuffer image viewing)
- `debugfs`
