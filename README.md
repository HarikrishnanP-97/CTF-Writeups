# CTF Writeups

A collection of professional, technical writeups for machines and rooms completed on **Hack The Box** and **TryHackMe**. Each writeup documents a full attack chain — enumeration, initial access, privilege escalation, and remediation — with an emphasis on explaining *why* each technique works, not just listing the commands used.

## Repository Structure

```
.
├── CTF-Writeups/
│   ├── HTB-Linux-Boxes/        Hack The Box — Linux targets
│   ├── HTB-Windows-Boxes/      Hack The Box — Windows / Active Directory targets
│   ├── HTB-Other-Boxes/        Hack The Box — targets outside the standard Linux/Windows split
│   ├── THM-Linux-Boxes/        TryHackMe — Linux rooms
│   └── THM-Windows-Boxes/      TryHackMe — Windows / Active Directory rooms
│
└── OSCP-like-HTB-boxes/        Hack The Box machines commonly used as OSCP exam-style practice,
                                 written up in greater technical depth (methodology notes,
                                 tool-quirk callouts, generalizable takeaways)
```

Writeups are named `<Platform>-<BoxOrRoomName>.md` (e.g. `HTB-Traverxec.md`, `THM-Overpass.md`).

## What Each Writeup Covers

- **Enumeration** — services found and what they imply
- **Initial Access** — the specific vulnerability or misconfiguration exploited, named precisely (CVE number / vulnerability class), with commands and the underlying mechanism explained
- **Privilege Escalation** (and lateral movement, where applicable) — same level of technical detail as initial access
- **Key Takeaways & Remediation** — root cause and fix for each issue found
- **Tools Used**

Writeups in `OSCP-like-HTB-boxes/` additionally include an **OSCP-Style Notes** section with transferable, methodology-level lessons beyond the specifics of that one box.

## Redaction Policy

In line with HTB/THM writeup etiquette, flag contents and plaintext credentials/hashes are replaced with `[REDACTED]` throughout — the exploitation method is always left fully intact and reproducible. Hack The Box writeups are only published for machines that are **retired**, consistent with HTB's publishing policy.

## Disclaimer

These writeups are for educational purposes, documenting work completed legally on intentionally vulnerable platforms designed for security training. None of the techniques described should be used against systems without explicit authorization.

## Author & Connect

**Harikrishnan P**

* GitHub (Red Teaming): [HarikrishnanP-97](https://github.com/HarikrishnanP-97)
* GitHub (Blue Teaming): [Harikrishnan-P97](https://github.com/Harikrishnan-P97)
* LinkedIn: [Harikrishnan P](https://www.linkedin.com/in/harikrishnanp097/)
* Medium: [@harikrishnan.p097](https://medium.com/@harikrishnan.p097)
* TryHackMe (Red Teaming): [HarikrishnanP97](https://tryhackme.com/p/HarikrishnanP97)
* TryHackMe (Blue Teaming): [harikrishnan.p097](https://tryhackme.com/p/harikrishnan.p097)
* Hack The Box: [Profile](https://profile.hackthebox.com/profile/01a23031-848b-7246-8936-936ed27c86b2)
