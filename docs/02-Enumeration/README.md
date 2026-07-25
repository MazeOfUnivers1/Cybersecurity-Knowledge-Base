# 02 — Enumeration: Port & Service Scanning

## Overview

With the target host (`192.168.237.142`) identified during recon, a full
TCP port scan with service, version, and OS detection was run to build a
complete picture of the attack surface.

## Objectives

- Enumerate all open TCP ports on the target.
- Identify running service versions.
- Attempt OS fingerprinting.
- Determine the most promising initial entry point.

## Important Terminology

| Term | Definition |
|---|---|
| Service/version detection | Probing an open port to identify the software and version listening on it |
| OS fingerprinting | Inferring the target operating system from TCP/IP stack behavior |
| vsFTPd | A common open-source FTP server for Unix-like systems |

## Concepts Explained

Combining `-sV` (version detection), `-O` (OS detection), and `-A`
(aggressive scan — also enables script scanning and traceroute) with `-p-`
(all 65535 ports) and `-T5` (fastest timing template) gives comprehensive
coverage of the target in a single scan, at the cost of being noisier and
less stealthy — an acceptable tradeoff in an isolated lab.

## Commands and Syntax

```bash
sudo nmap -sV -O -Pn -A -p- -T5 192.168.237.142
```

## Command Breakdown

| Flag | Description |
|---|---|
| `-sV` | Probe open ports to determine service/version info |
| `-O` | Enable OS detection |
| `-Pn` | Treat host as online, skip host discovery (already confirmed live) |
| `-A` | Aggressive scan: enables `-sV`, `-O`, script scanning, and traceroute |
| `-p-` | Scan all 65535 TCP ports |
| `-T5` | Insane timing template (fastest) |
| `192.168.237.142` | Target IP |

## Examples

**Command:**

```bash
sudo nmap -sV -O -Pn -A -p- -T5 192.168.237.142
```

**Result (abridged to key findings):**

```text
Nmap scan report for 192.168.237.142
Host is up (0.00056s latency).
Not shown: 65532 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.3
| ftp-syst:
|   STAT:
| FTP server status:
|      Connected to ::ffff:192.168.237.130
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      At session startup, client count was 1
|      vsFTPd 3.0.3 - secure, fast, stable
|_End of status
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_-rw-r--r--    1 1000     1000          776 May 30  2021 note.txt
22/tcp open  ssh     OpenSSH 7.9p1 Debian 10+deb10u2 (protocol 2.0)
| ssh-hostkey:
|   2048 c7:44:58:86:90:fd:e4:de:5b:0d:bf:07:8d:05:5d:d7 (RSA)
|   256 78:ec:47:0f:0f:53:aa:a6:05:48:84:80:94:76:a6:23 (ECDSA)
|_  256 99:9c:39:11:dd:35:53:a0:29:11:20:c7:f8:bf:71:a4 (ED25519)
80/tcp open  http    Apache httpd 2.4.38 ((Debian))
|_http-server-header: Apache/2.4.38 (Debian)
|_http-title: Apache2 Debian Default Page: It works
MAC Address: 00:0C:29:77:D9:70 (VMware)
Device type: general purpose|router
Running: Linux 4.X|5.X, MikroTik RouterOS 7.X
OS CPE: cpe:/o:linux:linux_kernel:4 cpe:/o:linux:linux_kernel:5 cpe:/o:mikrotik:routeros:7 cpe:/o:linux:linux_kernel:5.6.3
OS details: Linux 4.15 - 5.19, OpenWrt 21.02 (Linux 5.4), MikroTik RouterOS 7.2 - 7.5 (Linux 5.6.3)
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.56 ms 192.168.237.142

Nmap done: 1 IP address (1 host up) scanned in 13.92 seconds
```

## Screenshots

![Full nmap service, version, and OS detection scan](../../images/nmap-full-scan.png)

## Observations

- **Port 21 (FTP)** — vsFTPd 3.0.3. The `ftp-anon` script confirms
  **anonymous login is allowed** (FTP code 230), with one world-readable
  file, `note.txt`, visible in the listing. This is the most immediately
  actionable finding and is followed up in [04 — FTP](../04-FTP/README.md).
- **Port 22 (SSH)** — OpenSSH 7.9p1 on Debian 10. Host key fingerprints
  were captured for reference; no credentials were available at this
  stage.
- **Port 80 (HTTP)** — Apache httpd 2.4.38 on Debian, currently serving
  the stock "Apache2 Debian Default Page", indicating a website has been
  deployed on the host but is not exposed at the web root. This is
  followed up in [03 — Web](../03-Web/README.md).
- OS detection returned a mixed, uncertain result (generic Linux
  signatures alongside an unrelated MikroTik RouterOS guess), which is
  common when fingerprinting virtualized hosts. The actual OS was later
  confirmed as Debian GNU/Linux via the SSH banner and shell access (see
  [07 — Privilege Escalation](../07-Privilege-Escalation/README.md)).

## Common Mistakes

- Trusting the OS detection guess as authoritative instead of
  cross-checking service banners — both Apache and OpenSSH explicitly
  identify the host as Debian.
- Overlooking `ftp-anon` script output buried in a large scan. Anonymous
  FTP access was the actual entry point for this engagement.

## Notes

`-p-` combined with `-A` and `-T5` against all 65535 ports completed in
under 14 seconds in this lab environment; scan duration will vary
significantly on real-world networks with firewalls or rate limiting.

## Additional Context

> [!NOTE]
> Supplementary background, not derived from the lab notes.

vsFTPd 3.0.3 itself is a stable, widely deployed release with no known
default backdoor (unlike the unrelated, older vsftpd 2.3.4 backdoor
incident). The finding here is a **configuration** issue — anonymous
access being enabled — not a software vulnerability in vsFTPd itself.

## References

- [Nmap NSE: ftp-anon](https://nmap.org/nsedoc/scripts/ftp-anon.html)
- [vsFTPd Documentation](https://security.appspot.com/vsftpd.html)

## Key Takeaways

- A full `-p-` service/version scan surfaced three open services: FTP,
  SSH, and HTTP.
- The `ftp-anon` script surfaces anonymous FTP access directly inside the
  port scan output, avoiding a separate manual check.
- OS fingerprinting can be unreliable — corroborate it with service
  banners whenever possible.
