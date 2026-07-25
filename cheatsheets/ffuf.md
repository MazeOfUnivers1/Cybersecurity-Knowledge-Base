# FFUF Cheatsheet

## Overview

Quick reference for the `ffuf` web content-discovery command used in this
lab engagement.

## Common Syntax

```bash
ffuf -w <wordlist>:<keyword> -u <url-containing-keyword>
```

## Useful Commands

```bash
# Directory discovery against the web root
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt:fuzz -u http://192.168.237.142/fuzz
```

## Important Options

| Option | Description |
|---|---|
| `-w <path>:<keyword>` | Wordlist file, bound to a keyword for substitution in the URL |
| `-u <url>` | Target URL; the bound keyword marks the fuzz position |
| `-t <n>` | Number of concurrent threads (default seen in this run: 40) |
| `-mc <codes>` | Match specific HTTP status codes |
| `-fc <codes>` | Filter out specific HTTP status codes |

## Examples

```bash
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt:fuzz -u http://192.168.237.142/fuzz
```

**Observed result (relevant matches):**

```text
academy                 [Status: 301, Size: 320, Words: 20, Lines: 10, Duration: 0ms]
phpmyadmin              [Status: 301, Size: 323, Words: 20, Lines: 10, Duration: 0ms]
server-status           [Status: 403, Size: 280, Words: 20, Lines: 10, Duration: 0ms]
```

## Common Mistakes

- Not filtering out the wordlist's own license header lines from the
  results view when scanning through large output (visible as repeated
  200-status entries in the raw log).
- Using a wordlist that's too small to surface less common application
  directory names.

## References

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)

## Key Takeaways

- The `:keyword` binding syntax lets you fuzz any part of a URL, not just
  a trailing path segment.
- Default FFUF status-code matching (`200-299,301,302,307,401,403,405,500`)
  is usually sufficient to surface both accessible and access-controlled
  paths in one pass.
