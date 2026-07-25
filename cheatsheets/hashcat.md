# Hashcat Cheatsheet

## Overview

Quick reference for the `hashcat` commands used in this lab engagement to
identify and crack an MD5 password hash.

## Common Syntax

```bash
hashcat -m <hash-mode> <hash-file> <wordlist> [options]
```

## Useful Commands

```bash
# Attempt to crack a raw MD5 hash with the rockyou wordlist
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt

# Show previously cracked results from the potfile
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt --show
```

## Important Options

| Option | Description |
|---|---|
| `-m 0` | Hash mode: raw MD5 |
| `--show` | Display cracked hash:plaintext pairs already stored in the potfile |
| `<hash-file>` | Local file containing the target hash(es) |
| `<wordlist>` | Dictionary file to attempt against the hash(es) |

## Examples

**Command:**

```bash
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt --show
```

**Observed result:**

```text
cd73502828457d15655bbd7a63fb0bc8:student
```

## Common Mistakes

- Re-running a full cracking session without first checking `--show`
  against the potfile for an already-cracked hash.
- Using the wrong `-m` mode for the hash format — always identify the
  hash type first (length, character set, presence of a salt/delimiter).

## References

- [Hashcat Documentation](https://hashcat.net/wiki/)
- [Hashcat Example Hashes (mode reference)](https://hashcat.net/wiki/doku.php?id=example_hashes)

## Key Takeaways

- Mode `0` (raw MD5) matched a 32-character hex string with no visible
  salt.
- Always cross-verify a cracked credential with a second method before
  relying on it for further access.
