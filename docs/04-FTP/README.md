# 04 — FTP: Anonymous Access & Information Disclosure

## Overview

Service enumeration flagged anonymous FTP login as allowed on port 21,
with a single file, `note.txt`, present. This phase covers manually
confirming that finding and retrieving the file, which contained a
significant information disclosure.

## Objectives

- Confirm anonymous FTP authentication.
- List and retrieve available files.
- Analyze the contents of any disclosed files for actionable information.

## Important Terminology

| Term | Definition |
|---|---|
| Anonymous FTP | An FTP server configuration that allows login with the username `anonymous` and any (often blank or email-style) password |
| Passive mode | An FTP data-connection mode where the client initiates both the control and data connections |

## Concepts Explained

Anonymous FTP is a legacy feature intended for public file distribution.
When left enabled on a server that also stores internal or operational
notes, it becomes a direct information-disclosure vector, as seen here.

## Commands and Syntax

```bash
ftp 192.168.237.142
```

| Interactive Command | Description |
|---|---|
| `Anonymous` | Username used to authenticate anonymously |
| `ls` | List files in the current remote directory |
| `get <file>` | Download a file from the server |

## Command Breakdown

The FTP client is used interactively: connect, authenticate as
`Anonymous` with no meaningful password required, list the directory, and
retrieve the file found.

## Examples

**Step 1 — Anonymous login and directory listing.**

```bash
ftp 192.168.237.142
```

**Result:**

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

**Step 2 — Reading the disclosed note.**

```bash
cat note.txt
```

**Result:**

```text
Hello Heath !
Grimmie has setup the test website for the new academy.
I told him not to use the same password everywhere, he will change it ASAP.

I couldn't create a user via the admin panel, so instead I inserted directly into the database with the following command:

INSERT INTO `students` (`StudentRegno`, `studentPhoto`, `password`, `studentName`, `pincode`, `session`, `department`, `semester`, `cgpa`, `creationdate`, `updationDate`) VALUES
('10201321', '', 'cd73502828457d15655bbd7a63fb0bc8', 'Rum Ham', '777777', '', '', '', '7.60', '2021-05-29 14:36:56', '');

The StudentRegno number is what you use for login.

Le me know what you think of this open-source project, it's from 2020 so it should be secure... right ?
We can always adapt it to our needs.

-jdelta
```

## Screenshots

![Anonymous FTP login and directory listing](../../images/ftp-anonymous-login.png)

![Contents of the disclosed note.txt](../../images/ftp-note-txt.png)

## Observations

This single file disclosed several pieces of actionable information:

| Data Point | Value |
|---|---|
| Login identifier field | `StudentRegno` |
| Recovered login username / reg no | `10201321` |
| Recovered password hash | `cd73502828457d15655bbd7a63fb0bc8` |
| Associated student name | `Rum Ham` |
| Table name | `students` |

- The note explicitly flags password reuse as a known, unresolved risk
  ("I told him not to use the same password everywhere, he will change it
  ASAP"). This becomes directly relevant during lateral movement in
  [07 — Privilege Escalation](../07-Privilege-Escalation/README.md).
- The password value stored in the database is a hash, not plaintext, and
  must be identified and cracked before it can be used to authenticate —
  covered next in [05 — Credentials](../05-Credentials/README.md).
- The note confirms the web application is described as an "open-source
  project from 2020", corroborating the template-based application
  observed in [03 — Web](../03-Web/README.md).

## Common Mistakes

- Ignoring low-signal-looking findings like a single `note.txt` file on
  an anonymous FTP share. In this case, it was the single highest-value
  finding of the entire assessment.
- Treating the disclosed value as a plaintext password rather than
  recognizing the hex string as a hash requiring identification and
  cracking.

## Notes

The file's timestamp (`May 30 2021`) and its reference to the site being
from 2020 both support the assessment that this is a fixed, static lab
snapshot rather than an actively maintained system.

## Additional Context

> [!WARNING]
> Supplementary background, not derived from the lab notes.

Internal developer or operator notes — TODOs, credentials, raw SQL — are
a recurring real-world finding on exposed file shares (FTP, SMB, open
S3 buckets). Treat any writable or anonymously readable file share as a
high-priority target for manual review, not just automated scanning.

## References

- [vsFTPd Anonymous Access Configuration](https://security.appspot.com/vsftpd.html)

## Key Takeaways

- Anonymous FTP access directly exposed operational notes containing a
  raw SQL statement, a login identifier, and a password hash.
- A short, informal note can carry high-value context — password reuse
  warnings, table and field names — beyond the credential itself.
