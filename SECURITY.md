# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Sidearm, please report it responsibly.

**Do NOT open a public GitHub issue for security vulnerabilities.**

Instead, use either:

1. GitHub's private vulnerability reporting on the [Security tab](https://github.com/danscMax/Sidearm/security) -> **"Report a vulnerability"**
2. Or email `hello@emperon.ru` with steps to reproduce.

You will receive a response within 7 days.

## Scope

Sidearm interacts with:
- Windows low-level input hooks (mouse and keyboard interception)
- Clipboard (read/write via OLE)
- Process enumeration (foreground window detection)
- Local config files (portable `data/` folder or `AppData`)
- SendInput API (keystroke injection)

Security issues in any of these areas are in scope.

## Supported Versions

| Version | Supported |
|---------|-----------|
| Latest release (0.13.x+) | Yes |
| Older versions | No |
