# CTF Writeups

Step-by-step writeups of the TryHackMe rooms I've rooted, written while studying for the eJPT. Each one covers recon, the foothold, privilege escalation, and what I learned, including the rooms where I got stuck.

---

## Rooms

| Room | Difficulty | Attack path | Writeup |
|---|---|---|---|
| RootMe | Easy | Upload filter bypass (`.phtml`), then a SUID Python binary | [rootme.md](rooms/rootme.md) |
| Bolt | Easy | Leaked CMS credentials, then an authenticated Bolt 3.7.1 RCE | [bolt.md](rooms/bolt.md) |
| Startup | Easy | Writable FTP to a web shell, a password from a pcap, then a root cron job | [startup.md](rooms/startup.md) |
| Blog | Medium | WordPress brute force through XML-RPC, an RCE, then a SUID binary reversed in Ghidra | [blog.md](rooms/blog.md) |

## How I approach a box

These are the steps that keep coming up across these rooms:

1. **Scan every port.** `nmap -sV -sC -Pn -p- --min-rate=1000`, then read the service versions and script output.
2. **Enumerate the web app.** Directory brute force (ffuf), CMS scanners (wpscan), and the CMS version from the admin panel.
3. **Get a foothold.** Upload paths, leaked or reused credentials, known CVEs for the exact version.
4. **Stabilize the shell.** `python -c 'import pty; pty.spawn("/bin/bash")'`
5. **Escalate.** SUID binaries checked against GTFOBins, writable scripts called by cron, credentials in config files and captures, and reversing any binary that doesn't belong.

## About these writeups

- Flags and the rooms' passwords are redacted. The point is the method, not the answers.
- Every room here is a public TryHackMe lab. Every IP address and credential in these files belongs to a throwaway lab machine.
- If you spot a mistake or know a cleaner path, open an issue.

## Contact

[LinkedIn](https://www.linkedin.com/in/whoamijace)
