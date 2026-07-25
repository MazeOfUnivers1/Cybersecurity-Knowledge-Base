# FTP Cheatsheet

## Overview

Quick reference for interactive FTP client usage, focused on testing and
using anonymous access as seen in this lab engagement.

## Common Syntax

```bash
ftp <target-ip>
```

## Useful Commands

| Interactive Command | Description |
|---|---|
| `Anonymous` (as username) | Attempt anonymous authentication |
| `ls` | List files in the current remote directory |
| `get <file>` | Download a file to the local working directory |
| `cd <dir>` | Change remote directory |
| `bye` / `quit` | Close the connection |

## Important Options

| nmap NSE script | Description |
|---|---|
| `ftp-anon` | Detects and confirms whether anonymous FTP login is permitted |

## Examples

```bash
ftp 192.168.237.142
# Name: Anonymous
# Password: <blank/anything>
ftp> ls
ftp> get note.txt
```

**Observed result:**

```text
Connected to 192.168.237.142.
220 (vsFTPd 3.0.3)
Name (192.168.237.142:kali): Anonymous
331 Please specify the password.
Password:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> ls
229 Entering Extended Passive Mode (|||40675|)
150 Here comes the directory listing.
-rw-r--r--    1 1000     1000          776 May 30  2021 note.txt
226 Directory send OK.
```

## Common Mistakes

- Skipping a manual FTP connection after `nmap` already flags anonymous
  access — manual review of every file is still necessary since automated
  scripts only confirm access, not content sensitivity.
- Forgetting to switch to binary transfer mode when downloading non-text
  files (the client here defaulted to binary mode automatically).

## References

- [vsFTPd Documentation](https://security.appspot.com/vsftpd.html)

## Key Takeaways

- Anonymous FTP access, even to a single small file, can disclose
  high-value operational information — always review file contents
  manually.
