# Security Policy

## Supported versions

This project is in early development. No production release is currently designated as supported.

## Reporting a vulnerability

Do not disclose vulnerabilities in public Issues. Use GitHub's private vulnerability reporting feature if enabled, or contact the maintainers through the security contact published in the repository profile.

Include affected version/commit, impact, reproduction steps, and any suggested mitigation. Do not include real customer data or secrets.

## Security design requirements

- The web process must not run as root.
- Privileged operations must be delegated to a separate least-privilege component.
- No shell command may be assembled from untrusted input.
- Use fixed executable paths, operation allowlists, strict argument validation, timeouts, and safe output handling.
- Enforce authorization on every sensitive operation.
- Protect sessions, secrets, logs, backups, and API tokens.
