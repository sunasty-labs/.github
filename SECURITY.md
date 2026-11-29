# Security Policy

Security is central to Sunasty Labs libraries because our parsers, redactors, and inspectors run on untrusted user files and sensitive data.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues or pull requests.**

Report vulnerabilities through one of these private channels:

1. **Preferred**: Open a private advisory via **GitHub Private Vulnerability Reporting** (`Security` -> `Advisories` -> `Report a vulnerability`) on the affected repository.
2. **Email**: Send details to `contact@sunasty.com` with `[SECURITY]` in the subject line.

Please include:

- Affected package name and version
- Minimal reproduction input or proof of concept
- Observed impact and expected behavior
- Runtime environment (Node.js, Deno, Bun, or browser version)

## Response Timeline

- **Acknowledgment**: Within 48 hours of receipt
- **Initial triage & severity assessment**: Within 7 days
- **Coordinated disclosure**: We aim to patch confirmed vulnerabilities and publish an advisory before public disclosure, crediting reporters who wish to be acknowledged.

## Security Scope

We prioritize reports covering:

- Parser crashes, infinite loops, or stack exhaustion on crafted inputs (denial of service)
- Regular expression denial of service (ReDoS)
- XML External Entity (XXE) or `<!ENTITY>` expansion bypasses
- ASN.1/DER length or bounds parsing flaws
- PII or sensitive header redaction bypasses
- Any unexpected network egress, filesystem access, or prototype pollution in core libraries

Issues in the web application at `https://sunasty.com` can also be reported directly to `contact@sunasty.com`.
