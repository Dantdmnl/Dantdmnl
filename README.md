# Practical IT Operations Tools

ICT System Engineer · PowerShell · Windows/Linux · Networks · Practical automation

I use GitHub for practical IT operations tools: administration scripts, network helpers, cleanup flows, and small command-line utilities that make recurring work easier to run, explain, and repeat.

## What You Will Find Here

- PowerShell utilities for system administration and support workflows.
- Network configuration, file share, and proxy management tooling.
- Python tools for Linux services, searching, auditing, and media workflows.
- Documentation-heavy projects with privacy, support, and handoff notes.

## Repository Guide

| Area | Repository | What it is | Latest |
| ------ | ------------ | ------------ | ------ |
| Proxy management | [ProxyPermit](https://github.com/Dantdmnl/ProxyPermit) | Web console for Tinyproxy on Linux: access rules, destination filtering, audit trail, optional 2FA, and Keepalived failover. [Docs](https://dantdmnl.github.io/ProxyPermit/) | ![ProxyPermit release](https://img.shields.io/github/v/release/Dantdmnl/ProxyPermit?label=&style=flat-square) |
| Network shares | [Share_Manager](https://github.com/Dantdmnl/Share_Manager) | Map and manage network shares from a window or the CLI, with DPAPI-protected passwords and reconnect at logon. [Docs](https://dantdmnl.github.io/Share_Manager/) | ![Share_Manager release](https://img.shields.io/github/v/release/Dantdmnl/Share_Manager?label=&style=flat-square) |
| Network config | [Network_Configuration_Script](https://github.com/Dantdmnl/Network_Configuration_Script) | Static IP/DHCP switching, IP profiles, live monitoring, diagnostics, and subnet tools. | ![Network_Configuration_Script release](https://img.shields.io/github/v/release/Dantdmnl/Network_Configuration_Script?label=&style=flat-square) |
| Endpoint support | [leenlaptop-schoonmaak-script](https://github.com/Dantdmnl/leenlaptop-schoonmaak-script) | Repeatable cleanup and preparation flow for loaner laptops (Dutch). | ![leenlaptop-schoonmaak-script release](https://img.shields.io/github/v/release/Dantdmnl/leenlaptop-schoonmaak-script?label=&style=flat-square) |
| File integrity | [Checksum-Verify](https://github.com/Dantdmnl/Checksum-Verify) | Menu-driven checksum tool with SHA-2, CRC32, BLAKE3, and batch manifest verification. | ![Checksum-Verify release](https://img.shields.io/github/v/release/Dantdmnl/Checksum-Verify?label=&style=flat-square) |
| ISO workflow | [sisou-runner](https://github.com/Dantdmnl/sisou-runner) | PowerShell wrapper for SuperISOUpdater that keeps ISOs on a Ventoy drive up to date. | ![sisou-runner release](https://img.shields.io/github/v/release/Dantdmnl/sisou-runner?label=&style=flat-square) |
| Data tooling | [jsonl_search](https://github.com/Dantdmnl/jsonl_search) | Fast search for large JSONL files without loading everything into memory. | ![jsonl_search release](https://img.shields.io/github/v/release/Dantdmnl/jsonl_search?label=&style=flat-square) |
| Web exposure checks | [site-audit](https://github.com/Dantdmnl/site-audit) | Experimental Python CLI for authorized HTTP exposure checks and URL discovery. | ![site-audit release](https://img.shields.io/github/v/release/Dantdmnl/site-audit?include_prereleases&label=&style=flat-square) |
| Media tooling | [yt-dlp-studio](https://github.com/Dantdmnl/yt-dlp-studio) | Desktop app for Windows and Linux: yt-dlp downloads, optional Spotify artist releases, SponsorBlock, and NAS mirroring. [Docs](https://dantdmnl.github.io/yt-dlp-studio/) | ![yt-dlp-studio release](https://img.shields.io/github/v/release/Dantdmnl/yt-dlp-studio?include_prereleases&label=&style=flat-square) |

## How I Build

- **Checked in CI:** every tool runs automated checks in GitHub Actions (PSScriptAnalyzer, Ruff, or Pylint), plus a test suite where the project has one.
- **Safe by default:** check-only and dry-run modes where a tool changes systems, clear prompts before anything destructive, and readable failure messages.
- **Verifiable releases:** versioned releases with changelogs; downloads can be checked against published hashes, and self-updating tools verify what they install.
- **Privacy on paper:** tools that touch personal data document what they store and how to stay within the GDPR (AVG).
- **Public by design:** private and internal infrastructure details stay out of public repositories.

## Tools I Reach For

![PowerShell](https://skillicons.dev/icons?i=powershell "PowerShell") ![Windows](https://skillicons.dev/icons?i=windows "Windows") ![Linux](https://skillicons.dev/icons?i=linux "Linux") ![Python](https://skillicons.dev/icons?i=python "Python") ![Flask](https://skillicons.dev/icons?i=flask "Flask") ![Git](https://skillicons.dev/icons?i=git "Git") ![GitHub Actions](https://skillicons.dev/icons?i=githubactions "GitHub Actions")

PowerShell for admin tooling, Windows/Linux for systems work, and Python when a CLI utility or web service fits better.

More about me and my work: [rubenlabs.dev](https://rubenlabs.dev)
