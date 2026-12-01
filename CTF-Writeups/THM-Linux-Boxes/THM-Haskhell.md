# TryHackMe — Haskhell

**Platform:** TryHackMe
**Difficulty:** Medium
**OS:** Linux (Ubuntu)
**Skills:** Directory/endpoint fuzzing, Haskell code execution via file upload, SSH key retrieval, sudo Flask CLI abuse (`FLASK_APP` environment hijacking)

> This writeup redacts flag values, keeping the method visible without handing over the room's answer directly.

## Summary

Haskhell is a medium-rated Linux room built around a web application that compiles and runs **Haskell** source code submitted via an upload feature — an unusual and deliberately niche initial access vector compared to the far more common PHP/Python shell upload rooms. A standard PHP reverse shell naturally fails here, and the solution requires a Haskell-specific reverse shell instead. Lateral movement is a simple SSH key grab, and the final privilege escalation abuses a sudo rule permitting the Flask CLI — which can be pointed, via an environment variable, at an arbitrary Python file to execute as root.

## Enumeration

### Nmap

```
22/tcp   open  ssh     OpenSSH 7.6p1 Ubuntu 4ubuntu0.3
5001/tcp open  http    Gunicorn 19.7.1
```

The web application on port 5001 (served via Gunicorn, a Python WSGI server — likely backing a Flask app, which becomes relevant again later) presented a simple landing page with nothing immediately exploitable visible.

### Endpoint Fuzzing

```bash
ffuf -u http://10.10.150.169:5001/FUZZ -w /usr/share/wordlists/dirb/common.txt
```

This revealed a hidden endpoint:

```
/submit
```

which hosted a **file upload** page.

## Initial Access

### Identifying the Code Execution Context

An initial attempt to upload a standard PHP reverse shell failed outright — the application gave no indication of executing PHP at all. Investigating the application's theme and behavior further revealed it was specifically designed to **compile and run Haskell source files** (`.hs`), not a generic web shell endpoint. This matches the room's name and theme directly: uploaded code is run through Haskell's toolchain rather than any conventional web scripting language.

### Haskell Reverse Shell

A working Haskell reverse shell script (`rev.hs`) was sourced from a public reference, adapted with the attacker's IP and listening port, and uploaded through `/submit`. A listener was started on the attacker machine:

```bash
nc -nlvp <port>
```

Triggering execution of the uploaded `rev.hs` (via whatever mechanism the application used to run submitted files post-upload) returned a reverse shell.

## Lateral Movement

Browsing `/home` revealed three local user accounts. Checking the `prof` account's directory, an SSH private key was found readable:

```bash
cat /home/prof/.ssh/id_rsa
```

### SSH Access

```bash
ssh -i id_rsa prof@10.10.150.169
```

This provided a proper interactive shell as **`prof`**, and `user.txt` was retrieved from the home directory.

## Privilege Escalation

Checking sudo permissions:

```bash
sudo -l
```

revealed permission to run `/usr/bin/flask` (the Flask command-line interface) as root. Flask's CLI determines which application to load via the **`FLASK_APP`** environment variable — and critically, that variable can be pointed at **any** Python file, not just a legitimate Flask application. When `flask run` (or any Flask CLI subcommand) loads that file, the Python interpreter executes its top-level code unconditionally, regardless of whether it's a "real" Flask app.

### Exploitation

A minimal malicious Python script was written, using the standard `pty` module trick to spawn an interactive shell:

```python
#!/usr/bin/env python3
import pty
pty.spawn("/bin/bash")
```

The `FLASK_APP` environment variable was pointed at this script, and the sudo-permitted Flask CLI was invoked:

```bash
export FLASK_APP=shell.py
sudo /usr/bin/flask run
```

Since the Flask CLI imports and executes the specified file's code as part of loading the "application" — before it even attempts (and fails) to find a real Flask app inside it — the `pty.spawn` call ran immediately, with **root** privileges (inherited from the sudo-invoked `flask` process).

`root.txt` was retrieved from `/root`, confirming full compromise.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| Unrestricted Haskell code execution via upload | The application compiled and ran arbitrary user-submitted Haskell source with no sandboxing | Never execute arbitrary, untrusted user-submitted code on the server; if code execution is a core product feature, run it in a tightly sandboxed, resource- and syscall-restricted environment (e.g. a disposable container with no network/filesystem access) |
| SSH private key readable by a lower-privileged process | `prof`'s SSH key was accessible to the account that first gained a foothold | Apply strict file permissions on private keys; avoid storing keys in locations reachable by a web application's running user |
| Unsafe sudo rule on the Flask CLI | `flask run` (and other Flask CLI commands) execute arbitrary Python code from whatever file `FLASK_APP` points to, which the invoking user fully controls | Never grant sudo access to language/framework CLI tools (Flask, Django's `manage.py`, etc.) that can be redirected to execute arbitrary code via environment variables or arguments; scope sudo rules to fully-qualified, specific, non-redirectable commands only |

## Tools Used

- `nmap` — port/service scanning
- `ffuf` — directory/endpoint fuzzing
- Haskell reverse shell (`rev.hs`) — initial code execution
- `netcat` — reverse shell listener
- `ssh` — key-based remote access
- Flask CLI (`FLASK_APP` abuse) — privilege escalation to root
