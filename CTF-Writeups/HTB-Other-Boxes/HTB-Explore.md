# HackTheBox — Explore

**Platform:** Hack The Box
**Difficulty:** Easy
**OS:** Android
**Target IP:** 10.10.10.247 *(HTB-assigned, changes per instance)*
**Skills:** Android service fingerprinting, ES File Explorer arbitrary file read (CVE-2019-6447), SSH port forwarding, Android Debug Bridge (ADB) exploitation

> This box is **retired** on HTB, so this writeup is safe to publish per HTB's content policy. Flag values and credentials have been redacted below — only the method is shown.

## Summary

Explore is an easy-rated machine running a full **Android** operating system rather than a traditional Linux distribution, which makes its open ports unusually recognizable once identified: SSH, a Minecraft-related API, and the ES File Explorer app's built-in local HTTP service. That ES File Explorer service is vulnerable to a known arbitrary file read bug, which exposes a photo containing login credentials. Those credentials unlock SSH access. Root is reached by tunneling the device's normally filtered **ADB** (Android Debug Bridge) port through the SSH session and simply escalating with `su`.

## Enumeration

### Nmap

```
2222/tcp  open     ssh      (protocol 2.0)
5555/tcp  filtered freeciv
42135/tcp open     http     ES File Explorer Name Response httpd
42457/tcp open     unknown
59777/tcp open     http     Bukkit JSONAPI httpd for Minecraft game server 3.6.0 or older
```

Several of these ports are well-known defaults on Android devices rather than a traditional server stack:

- **2222** — an SSH server (the Android app "SimpleSSH" is a common source of this, commonly used by pentesting-focused apps).
- **5555** — the standard **Android Debug Bridge (ADB)** port, shown as `filtered` since ADB is typically bound to loopback only.
- **42135 / 59777** — associated with the **ES File Explorer** Android app, which runs a local HTTP service for LAN-based file transfer and remote device control.

### Exploiting ES File Explorer (CVE-2019-6447)

ES File Explorer's bundled HTTP service (port 59777) is vulnerable to **CVE-2019-6447**, which allows an unauthenticated remote attacker to issue simple JSON commands to enumerate and **read arbitrary files** from the device's storage, as well as retrieve device information and installed app lists.

Using a Metasploit auxiliary scanner against the vulnerable service confirmed device details and also enumerated image files on the device's camera storage:

```
msf6 auxiliary(scanner/http/es_file_explorer_open_port) > run
[+] 10.10.10.247:59777 - Name: VMware Virtual Platform
```

```
concept.jpg   (135.33 KB) - /storage/emulated/0/DCIM/concept.jpg
anc.png       (6.24 KB)   - /storage/emulated/0/DCIM/anc.png
creds.jpg     (1.14 MB)   - /storage/emulated/0/DCIM/creds.jpg
224_anc.png   (124.88 KB) - /storage/emulated/0/DCIM/224_anc.png
```

The filename `creds.jpg` was an obvious lead. Pulling the file via the same vulnerable service (using the module's file-download command) and viewing the image revealed login credentials:

```
kristi : [REDACTED]
```

## Initial Access

A public proof-of-concept exploit script leveraging this ES File Explorer vulnerability was used to connect to the device via SSH using the recovered credentials:

```bash
ssh kristi@10.10.10.247 -p 2222
# password: [REDACTED]
```

This provided an interactive shell on the Android device as the app-sandboxed user (`u0_a76`-style UID). `user.txt` was retrieved from `/mnt/sdcard/user.txt`.

## Privilege Escalation

Port 5555 (ADB) was filtered, meaning it was only reachable from the device itself — a typical Android security default. Since SSH access was already established, that restriction was bypassed with local port forwarding, tunneling the device's own loopback-bound ADB port out to the attacker machine:

```bash
ssh -p 2222 -L 5555:localhost:5555 kristi@10.10.10.247
```

With the tunnel active, ADB on the attacker machine was pointed at the forwarded port:

```bash
adb start-server
adb connect localhost:5555
adb devices
adb -s localhost:5555 shell
```

This provided a full ADB shell on the device. From there, privilege escalation was immediate — ADB shells on many Android configurations (particularly emulators/test devices, as is common in this kind of CTF setup) can simply elevate to the root user:

```bash
su
```

This returned a root shell. `root.txt` was retrieved from `/data/root.txt`, confirming full compromise.

## Key Takeaways & Remediation

| Vulnerability | Root Cause | Fix |
|---|---|---|
| CVE-2019-6447 (ES File Explorer arbitrary file read) | The app's local HTTP service accepted unauthenticated JSON commands to list and read arbitrary files from device storage | Update ES File Explorer to a patched version (4.1.9.9.3+), or disable/uninstall the app's local HTTP service feature entirely if not actively needed |
| Sensitive credentials stored as a plaintext image | Login credentials were stored as a screenshot/photo on externally-readable device storage | Never store credentials as images or plaintext files on a device accessible by other apps or over the network; use a password manager |
| ADB exposed and rootable | The Android Debug Bridge was reachable (once tunneled) and the device allowed unrestricted `su` escalation | Disable ADB over network/TCP on production or exposed devices; if ADB must be enabled, restrict it to USB-only access and disable root access (`adb root`) on non-development builds |

## Tools Used

- `nmap` — port/service scanning
- Metasploit (`auxiliary/scanner/http/es_file_explorer_open_port`) — CVE-2019-6447 exploitation and file retrieval
- `ssh` — remote access and local port forwarding (ADB tunneling)
- `adb` (Android Debug Bridge) — device shell access and privilege escalation
