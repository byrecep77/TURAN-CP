# Contributing to Turan CP

Thank you for considering a contribution.

## Before starting

1. Search existing Issues and Pull Requests.
2. For substantial changes, open an Issue first to agree on scope.
3. Do not include credentials, customer data, private keys, or production configuration.

## Development workflow

1. Fork the repository and create a focused branch.
2. Follow PSR-12 and the existing architecture boundaries.
3. Add or update tests.
4. Run `composer test` before opening a Pull Request.
5. Describe the problem, solution, security implications, and testing performed.

## Pull Request expectations

- One logical change per PR.
- Link the related Issue.
- Include screenshots for UI changes where useful.
- Document configuration changes and migration impact.
- Never add arbitrary command execution or weaken authorization checks.

## Commit messages

Use concise imperative messages, for example: `Add web server adapter contract`.
