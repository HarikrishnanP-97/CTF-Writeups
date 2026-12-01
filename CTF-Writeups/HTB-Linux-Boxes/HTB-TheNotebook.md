# HackTheBox — TheNotebook

**Platform:** Hack The Box
**Difficulty:** Medium
**OS:** Linux (Ubuntu)
**Target IP:** 10.10.10.230 *(HTB-assigned, changes per instance)*
**Skills:** JWT `kid` header injection / SSRF, forging signed RS256 tokens, arbitrary file upload, backup file disclosure, SSH key authentication, Docker container breakout (CVE-2019-5736)

> This box is **retired** on HTB, so this writeup is safe to publish per HTB's content policy. Flag values have been redacted below — only the method is shown.

## Summary

TheNotebook is a medium-rated Linux machine built around a note-taking web application. The app authenticates users with RS256-signed JWTs whose header includes a `kid` (Key ID) field pointing to the location of the public key used for signature verification — and that location is attacker-controllable. By hosting a self-generated keypair and pointing `kid` at it, a forged, validly-signed admin token can be crafted, unlocking an admin panel with file upload functionality and RCE. From there, a backup archive exposes an SSH private key and a foothold as `noah`. Root is achieved by escaping a Docker container (reachable via a permitted sudo command) using a known `runc` vulnerability, CVE-2019-5736.

## Enumeration

### Nmap

```
22/tcp open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    nginx 1.14.0 (Ubuntu)
```

The web application on port 80 was a note-taking tool. Registering an account and logging in allowed creating personal notes. Intercepting requests in Burp Suite showed the application issuing a **JWT** as the session/authorization token.

## Initial Access

### JWT `kid` Header Injection (SSRF to Forged Admin Token)

Decoding the JWT on [jwt.io](https://jwt.io) revealed:

- The token used the **RS256** algorithm (asymmetric signing — a private key signs, a public key verifies).
- The header contained a `kid` (Key ID) claim specifying **where the server should fetch the public key** used to verify the token's signature.
- The payload contained an `admin_cap` claim, currently `false`/`0` for a normal user.

This is a well-known JWT implementation flaw: if the server blindly fetches whatever location the `kid` field points to (effectively an attacker-controlled SSRF-style callback) and uses it to verify the signature, an attacker can:

1. Generate their **own** RSA keypair.
2. Host the **public** key at a URL they control.
3. Set `kid` in the forged token's header to that URL.
4. Sign the forged token with their **own private** key.

Since the server fetches and trusts whatever public key sits at the attacker-supplied `kid` URL, a token "signed" entirely by the attacker will verify successfully.

### Forging the Admin Token

```bash
# Generate an RSA keypair
openssl genrsa -out privkey.pem 2048
openssl rsa -in privkey.pem -pubout -out pubkey.pem

# Serve the public key for the server to fetch
python3 -m http.server 80
```

A new JWT was crafted with:

- **Header:** `kid` set to `http://<attacker-ip>/pubkey.pem`
- **Payload:** `admin_cap` changed from `0`/`false` to `1`/`true`

The token was signed locally using the generated private key (via jwt.io's "Edit Payload" signature generator, or a script equivalent), producing a validly-signed, attacker-controlled JWT.

Replacing the session cookie with this forged token and refreshing the page caused the application to fetch the public key from the attacker's Python server (confirming the SSRF-style `kid` fetch) and accept the forged signature — granting access to the **admin panel**.

### Admin Panel → RCE via File Upload

The admin panel exposed functionality to view other users' notes and an **upload** feature. A PHP web shell was uploaded, and triggering it (via the panel's "view" function) executed it server-side. With a listener running:

```bash
nc -nlvp <port>
```

Clicking "view" on the uploaded file returned a reverse shell on the box.

### Backup File Disclosure → SSH Access

While browsing notes accessible through the admin panel earlier, one mentioned regular backups being performed. Searching the filesystem for backup locations led to `/var/backups`, which contained an archive:

```
home.tar.gz
```

This was transferred to the attacker machine (via a local Python web server) and extracted, revealing an **SSH private key**. Combined with the username `noah`, seen previously in the application's notes:

```bash
ssh -i id_rsa noah@10.10.10.230
```

This provided a shell as **`noah`**, and `user.txt` was retrieved.

## Privilege Escalation

Running `sudo -l` as `noah` revealed permission to run a specific Docker command as root:

```
(ALL) NOPASSWD: /usr/bin/docker exec -it webapp-dev01 bash
```

Checking the installed Docker version showed **18.06.0-ce**, which bundles a version of `runc` (< 1.0-rc6) vulnerable to **CVE-2019-5736** — a container breakout vulnerability that allows a process inside the container to overwrite the host's `runc` binary, and consequently execute code on the host as root, the next time `runc` is invoked (e.g. via another `docker exec`).

### Exploitation

```bash
sudo /usr/bin/docker exec -it webapp-dev01 bash
```

This provided a root shell — but **inside the container**, not on the host. To escape:

1. A public PoC for CVE-2019-5736 ([`Frichetten/CVE-2019-5736-PoC`](https://github.com/Frichetten/CVE-2019-5736-PoC)) was cloned, and its `main.go` payload variable was edited to include a bash reverse shell command.
2. The Go source was compiled on the attacker machine:
   ```bash
   go build main.go
   ```
3. The compiled binary was transferred to the target via a Python web server and `wget`, and marked executable.
4. With an `nc` listener running, the exploit binary was executed **inside** the Docker container (via the `webapp-dev01` exec session) while a second SSH session to `noah` on the host stood ready.
5. The exploit works by racing to overwrite the host's `runc` binary while it is being executed to spawn a new process inside the container — triggering the overwritten binary to run the attacker's payload **on the host** the next time `docker exec` (or similar) invokes `runc`.

Triggering the exploit resulted in a reverse shell running as **root on the host** (not the container). `root.txt` was retrieved, confirming full compromise.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| JWT `kid` header SSRF/forgery | Server trusted an attacker-controllable `kid` field to fetch the public key used for signature verification | Never resolve verification keys from attacker-influenced locations; use a fixed, server-side key store/allow-list and reject tokens whose `kid` doesn't match a known, pre-registered key |
| Unrestricted admin file upload | Admin panel's upload feature accepted arbitrary file types (including executable PHP) | Validate file types/content server-side, store uploads outside the web root, and disable script execution in upload directories |
| Backup archive exposed on the web-accessible host | An SSH private key was present in a world/service-readable backup under `/var/backups` | Store backups outside of paths reachable by a compromised web-facing account; never include private keys in backup archives without additional encryption |
| CVE-2019-5736 (runc/Docker breakout) | Outdated Docker/`runc` version vulnerable to a host binary overwrite via container escape | Patch Docker to 18.09.2 or later (fixed `runc`); avoid granting sudo/docker-exec access to containers for lower-privileged users, since container access is frequently equivalent to host root given a suitable escape |

## Tools Used

- `nmap` — port/service scanning
- Burp Suite — JWT interception and cookie replacement
- jwt.io — JWT decoding and forged token signing
- `openssl` — RSA keypair generation
- Python's built-in HTTP server — hosting the forged public key and transferring files
- `netcat` — reverse shell listeners
- `ssh` — key-based remote access
- [`CVE-2019-5736-PoC`](https://github.com/Frichetten/CVE-2019-5736-PoC) (Go) — Docker/runc container breakout
