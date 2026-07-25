# Academy CMS — Cybersecurity Lab Knowledge Base

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Type](https://img.shields.io/badge/type-lab%20notes-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Topics](https://img.shields.io/badge/topics-Recon%20%7C%20Web%20%7C%20FTP%20%7C%20PrivEsc-orange)

A structured, personal knowledge base documenting the full enumeration and
exploitation methodology used against a vulnerable web application target
("Academy CMS") in a self-hosted lab environment. Every command, output, and
observation in this repository is drawn directly from real terminal sessions
and browser screenshots captured during the assessment.

This repository is **not** a step-by-step walkthrough or a solution guide.
It is a reference for the *methodology* — how the target was fingerprinted,
what led to each pivot, and why each technique worked — written in the style
of a personal security notebook.

> [!IMPORTANT]
> This documentation covers a target in an isolated, private lab network
> (`192.168.237.0/24`). No public systems were involved. Do not use any
> technique here against systems you do not own or have explicit written
> permission to test.

---

## Table of Contents

- [About](#about)
- [Repository Structure](#repository-structure)
- [Learning Objectives](#learning-objectives)
- [Topics Covered](#topics-covered)
- [Navigation](#navigation)
- [Tools Used](#tools-used)
- [Repository Statistics](#repository-statistics)
- [Acknowledgements](#acknowledgements)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## About

The target of this lab, referred to throughout as **Academy CMS**, is a
Debian-based host running a PHP student-registration web application on top
of Apache, MySQL/MariaDB, vsftpd, and OpenSSH. The assessment moved through
the following high-level phases:

1. Host discovery and port/service enumeration with `nmap`.
2. Web content discovery with `ffuf`.
3. Anonymous FTP access leading to disclosure of an internal note and a raw
   SQL `INSERT` statement containing a password hash.
4. Offline hash identification and cracking with `hashcat`.
5. Authenticated access to the web application using the recovered
   credentials.
6. Remote code execution via a malicious file upload (PHP reverse shell),
   yielding a `www-data` shell.
7. Lateral movement to a second local user (`grimmie`) via password reuse.
8. Privilege escalation to `root` through a world-writable script executed
   by a root `cron` job.

## Repository Structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 01-Recon/                 Host discovery
│   ├── 02-Enumeration/           Port & service enumeration (nmap)
│   ├── 03-Web/                   Web content discovery & app review
│   ├── 04-FTP/                   Anonymous FTP access & note disclosure
│   ├── 05-Credentials/           Hash identification & cracking
│   ├── 06-Initial-Access/        Authenticated access & RCE via upload
│   └── 07-Privilege-Escalation/  Lateral movement & root via cron
├── cheatsheets/                  Standalone command references
├── images/                       Renamed, referenced screenshots
└── resources/                    Supporting reference material
```

## Learning Objectives

- Practice a full, methodical enumeration → exploitation → privilege
  escalation workflow against a realistic vulnerable web application.
- Reinforce the impact of password reuse across services (web app, SSH).
- Understand how anonymous FTP shares and exposed developer notes can leak
  sensitive information, including raw SQL used for manual data seeding.
- Practice identifying and cracking unsalted hash formats.
- Demonstrate exploitation of an unrestricted file upload feature for
  remote code execution.
- Demonstrate Linux privilege escalation via a world-writable script
  invoked by a privileged `cron` job.

## Topics Covered

| Area | Description |
|---|---|
| Network Recon | Host discovery with `nmap -sn` |
| Service Enumeration | Version/OS detection with `nmap -sV -O -A` |
| Web Enumeration | Directory/file brute forcing with `ffuf` |
| FTP | Anonymous authentication, file retrieval |
| Credential Access | Hash identification and offline cracking (`hashcat`) |
| Web Exploitation | Authenticated file upload abuse → PHP reverse shell |
| Lateral Movement | Credential/password reuse across services |
| Privilege Escalation | Writable script executed by root `cron` job |

## Navigation

| Section | Description |
|---|---|
| [01 — Recon](docs/01-Recon/README.md) | Live host discovery |
| [02 — Enumeration](docs/02-Enumeration/README.md) | Full port/service scan |
| [03 — Web](docs/03-Web/README.md) | Content discovery and app fingerprinting |
| [04 — FTP](docs/04-FTP/README.md) | Anonymous FTP access and note disclosure |
| [05 — Credentials](docs/05-Credentials/README.md) | Hash identification and cracking |
| [06 — Initial Access](docs/06-Initial-Access/README.md) | Authenticated RCE via file upload |
| [07 — Privilege Escalation](docs/07-Privilege-Escalation/README.md) | Root via cron job |
| [Cheatsheets](cheatsheets/) | Quick command references |

## Tools Used

| Tool | Purpose |
|---|---|
| [Nmap](https://nmap.org/) | Host and service discovery |
| [FFUF](https://github.com/ffuf/ffuf) | Web content/directory fuzzing |
| FTP (CLI client) | Anonymous file share access |
| [Hashcat](https://hashcat.net/hashcat/) | Offline hash cracking |
| RockYou wordlist | Password cracking wordlist |
| Custom PHP reverse shell | Remote code execution via upload |
| Netcat (`nc`) | Reverse shell listener |
| SSH | Remote administration / lateral movement |

## Repository Statistics

| Metric | Value |
|---|---|
| Documented phases | 7 |
| Cheatsheets | 8 |
| Screenshots referenced | 18 |
| Target OS | Debian GNU/Linux (kernel 4.19) |

## Acknowledgements

- Notes and screenshots captured directly from a private, self-hosted lab
  environment.
- Reference material for the `bash` TCP reverse-shell one-liner drawn from
  [GTFOBins](https://gtfobins.github.io/).

## Future Improvements

- [ ] Add a network diagram of the lab topology.
- [ ] Expand the [Linux Enumeration cheatsheet](cheatsheets/linux-enumeration.md)
      with post-exploitation checklist items.
- [ ] Add a dedicated "Lessons Learned / Remediation" page summarizing
      defensive takeaways (password reuse, file upload validation, cron
      script permissions).

## License

This repository is licensed under the [MIT License](LICENSE). All target
identifiers reflect a private lab network and carry no real-world mapping.
