# 05 — Credentials: Hash Identification & Cracking

## Overview

The FTP-disclosed `note.txt` (see [04 — FTP](../04-FTP/README.md))
contained a password hash, `cd73502828457d15655bbd7a63fb0bc8`, associated
with login identifier `10201321`. This phase covers identifying the hash
format and recovering the plaintext password.

## Objectives

- Identify the hashing algorithm used.
- Recover the plaintext password via offline cracking.
- Confirm the cracked value with a second, independent method.

## Important Terminology

| Term | Definition |
|---|---|
| Hash identification | Determining which algorithm produced a given hash, usually based on length and format |
| MD5 | A 128-bit (32 hex character) cryptographic hash function, now considered broken and unsuitable for password storage |
| Dictionary attack | Attempting to crack a hash by hashing every word in a wordlist and comparing it to the target hash |
| RockYou | A widely used password wordlist derived from a 2009 data breach |

## Concepts Explained

The disclosed value, `cd73502828457d15655bbd7a63fb0bc8`, is a
32-character hexadecimal string — the standard output length of an MD5
digest. Since MD5 is unsalted here and fast to compute, it is well suited
to a wordlist-based (dictionary) cracking attack with `hashcat`.

## Commands and Syntax

```bash
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt --show
```

## Command Breakdown

| Argument | Description |
|---|---|
| `-m 0` | Hash mode `0` — raw MD5 |
| `hash_pass` | Local file containing the target hash |
| `/usr/share/wordlists/rockyou.txt` | Wordlist used for the dictionary attack |
| `--show` | Display previously cracked hash:plaintext pairs from the potfile |

## Examples

**Step 1 — Hash format identification.** Before cracking, the hash
format was confirmed with an online hash identifier, which returned a
single possible match:

```text
cd73502828457d15655bbd7a63fb0bc8 - Possible algorithms: MD5
```

**Step 2 — Cracking with hashcat and rockyou.txt.**

```bash
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt
```

**Result:**

```text
hashcat (v7.1.2) starting

OpenCL API (OpenCL 3.0 PoCL 6.0+debian  Linux, None+Asserts, RELOC, SPIR-V, LLVM 18.1.8, SLEEF, DISTRO, POCL_DEBUG) - Platform #1 [The pocl project]

* Device #01: cpu-haswell-Intel(R) Core(TM) i7-14650HX, 3213/6427 MB (1024 MB allocatable), 12MCU

Minimum password length supported by kernel: 0
Maximum password length supported by kernel: 256

INFO: All hashes found as potfile and/or empty entries! Use --show to display them.
      For more information, see https://hashcat.net/faq/potfile

Started: Fri Jul 24 23:40:31 2026
Stopped: Fri Jul 24 23:40:31 2026
```

The hash had already been cracked in a prior run and was present in the
hashcat potfile, so the result was retrieved directly:

```bash
hashcat -m 0 hash_pass /usr/share/wordlists/rockyou.txt --show
```

**Result:**

```text
cd73502828457d15655bbd7a63fb0bc8:student
```

**Step 3 — Independent confirmation.** The same hash was submitted to a
free online MD5 lookup service as a cross-check, which returned the same
plaintext:

| Hash | Type | Result |
|---|---|---|
| `cd73502828457d15655bbd7a63fb0bc8` | md5 | `student` |

## Screenshots

![Online hash identifier confirming the MD5 format](../../images/hash-identification.png)

![Hashcat cracking the hash against rockyou.txt](../../images/hashcat-crack-result.png)

![Independent confirmation via an online hash cracker](../../images/online-hash-cracker-confirmation.png)

## Observations

- The password hash cracked to the plaintext **`student`** — a weak,
  dictionary-guessable password trivially present in the RockYou
  wordlist.
- Two independent methods (local `hashcat` and an online lookup) returned
  the identical plaintext, confirming the result with high confidence.
- Recovered credential pair for the web application:
  - **Login (Reg No):** `10201321`
  - **Password:** `student`

## Common Mistakes

- Re-running a cracking attack from scratch instead of checking the
  `hashcat` potfile (`--show`) first, when a hash may already have been
  cracked in a prior session.
- Relying on a single cracking source without independent verification,
  especially when a recovered credential will be used for further access.

## Notes

The `hashcat` device backend used here is CPU-based
(`cpu-haswell-Intel`) via PoCL/OpenCL rather than a GPU backend, which is
sufficient for a short dictionary attack against a single MD5 hash.

## Additional Context

> [!IMPORTANT]
> Supplementary background, not derived from the lab notes.

MD5 is not considered safe for password storage in modern applications.
It is fast to compute, which makes brute-force and dictionary attacks
cheap, and it has no built-in salting. Modern applications should use a
slow, salted algorithm such as bcrypt, scrypt, or Argon2.

## References

- [Hashcat Documentation](https://hashcat.net/wiki/)
- [RockYou Wordlist Background](https://en.wikipedia.org/wiki/RockYou)

## Key Takeaways

- Correctly identifying the hash format (MD5, 32 hex characters,
  unsalted) was a prerequisite for selecting the right `hashcat` mode.
- A weak, common password (`student`) was recovered almost instantly
  against the RockYou wordlist, reinforcing why password strength policy
  matters even for internal or test accounts.
- Check the `hashcat` potfile with `--show` before re-running a cracking
  session.
