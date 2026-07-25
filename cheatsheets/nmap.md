# Nmap Cheatsheet

## Overview

Quick reference for the `nmap` commands actually used in this lab
engagement, covering host discovery and full service/OS enumeration.

## Common Syntax

```bash
nmap [scan type] [options] <target>
```

## Useful Commands

```bash
# Ping sweep across a subnet (host discovery only, no port scan)
sudo nmap -sn -PE 192.168.237.0/24

# Full TCP port scan with version, OS detection, and scripts
sudo nmap -sV -O -Pn -A -p- -T5 192.168.237.142
```

## Important Options

| Option | Description |
|---|---|
| `-sn` | Ping scan only, no port scan |
| `-PE` | Use ICMP Echo Request for discovery |
| `-sV` | Service/version detection |
| `-O` | OS detection |
| `-Pn` | Skip host discovery, treat host as up |
| `-A` | Aggressive scan (`-sV`, `-O`, scripts, traceroute) |
| `-p-` | Scan all 65535 ports |
| `-p <ports>` | Scan specific ports/ranges |
| `-T<0-5>` | Timing template (0 slowest/stealthiest — 5 fastest) |

## Examples

```bash
sudo nmap -sn -PE 192.168.237.0/24
sudo nmap -sV -O -Pn -A -p- -T5 192.168.237.142
```

## Common Mistakes

- Running a full `-p- -A` scan across an entire subnet instead of scoping
  to confirmed live hosts first — always host-discover, then target.
- Forgetting `sudo` for scan types that require raw socket access.
- Treating `-O` OS-detection results as authoritative without
  cross-referencing service banners.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [Nmap NSE: ftp-anon](https://nmap.org/nsedoc/scripts/ftp-anon.html)

## Key Takeaways

- `-sn` for fast host discovery, then `-sV -O -A -p- -T5` for full
  service enumeration of confirmed targets.
- Always read NSE script output carefully — critical findings like
  anonymous FTP access are easy to miss in a long scan report.
