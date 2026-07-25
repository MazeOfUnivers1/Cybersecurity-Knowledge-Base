# 03 — Web: Content Discovery & Application Fingerprinting

## Overview

Port 80 was found open during service enumeration, serving only the
stock Apache2 Debian default page at the web root. This phase covers
reviewing that page and running directory and file discovery with `ffuf`
to uncover the deployed application.

## Objectives

- Manually review the web root to confirm what is being served.
- Run content discovery to enumerate hidden directories.
- Identify and access the real web application.

## Important Terminology

| Term | Definition |
|---|---|
| Virtual host / web root | The directory Apache serves content from for a given site |
| Content discovery / fuzzing | Sending many requests for common directory or file names to find unlinked content |
| FFUF | "Fuzz Faster U Fool" — a fast web fuzzer written in Go |

## Concepts Explained

Seeing the Apache2 Debian default page at `/` does not mean the server
has no application deployed — it only means nothing has been placed at
the document root, or the real application lives in a subdirectory.
Directory brute-forcing is the standard next step to discover such
subdirectories.

## Commands and Syntax

```bash
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt:fuzz -u http://192.168.237.142/fuzz
```

## Command Breakdown

| Argument | Description |
|---|---|
| `-w <path>:fuzz` | Wordlist path, bound to the keyword `fuzz` for reuse in the URL |
| `-u http://192.168.237.142/fuzz` | Target URL; `fuzz` is replaced with each wordlist entry |

## Examples

**Step 1 — Confirm the default page.** Browsing to
`http://192.168.237.142` returns the standard Apache2 Debian default page
("It works!"), confirming Apache is serving from the default document
root with no custom `index.html` or `index.php` present.

**Step 2 — Directory discovery with FFUF.**

```bash
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt:fuzz -u http://192.168.237.142/fuzz
```

**Result (relevant matches):**

```text
academy                 [Status: 301, Size: 320, Words: 20, Lines: 10, Duration: 0ms]
phpmyadmin              [Status: 301, Size: 323, Words: 20, Lines: 10, Duration: 0ms]
server-status           [Status: 403, Size: 280, Words: 20, Lines: 10, Duration: 0ms]
:: Progress: [220560/220560] :: Job [1/1] :: 13333 req/sec :: Duration: [0:00:15] :: Errors: 0 ::
```

**Step 3 — Browse the discovered application.**
`http://192.168.237.142/academy/` resolves to a **Student Login** page
titled "Online Course Registration", requesting a registration number and
password. An on-page notice states the site is built from a free
Bootstrap admin template.

## Screenshots

![Apache2 Debian default page at the web root](../../images/apache-default-page.png)

![FFUF directory discovery results](../../images/ffuf-results.png)

![Academy Student Login page](../../images/academy-login-page.png)

## Observations

- Three paths of interest were returned: `/academy` (301 redirect — the
  application root), `/phpmyadmin` (301 redirect — a database admin
  interface, not explored further in this notebook), and `/server-status`
  (403 Forbidden — Apache's `mod_status` endpoint, blocked as expected).
- The `/academy` application is a Student Login / Online Course
  Registration portal, explicitly identified on the page as built from a
  free, publicly available Bootstrap admin template.
- Login requires a registration number and password, neither of which
  was known at this stage. This gap is closed via the FTP disclosure
  covered in [04 — FTP](../04-FTP/README.md) and the hash cracking in
  [05 — Credentials](../05-Credentials/README.md).

## Common Mistakes

- Stopping at the default Apache page and assuming there is nothing to
  find — always run content discovery before ruling out a web target.
- Using too small a wordlist and missing real application directories.
  The DirBuster medium list used here balances coverage against scan
  time.

## Notes

The `ffuf` run used default status-code matching
(`200-299,301,302,307,401,403,405,500`), which is why the `301` redirects
for `academy` and `phpmyadmin` were surfaced alongside the `403` for
`server-status`.

## Additional Context

> [!TIP]
> Supplementary background, not derived from the lab notes.

Because the identified application is built on a publicly available
template, it is worth checking the template's original source (if
identifiable) for previously disclosed vulnerabilities. Free "admin
template" projects re-used across student and course projects often carry
publicly documented SQL injection or authentication bypass issues.

## References

- [FFUF GitHub Repository](https://github.com/ffuf/ffuf)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

## Key Takeaways

- A default Apache placeholder page is not evidence of an empty target —
  brute-force directory discovery revealed the real application.
- Publicly templated, open-source web applications are common in training
  labs and often carry disclosed vulnerabilities in their original source
  repositories.
