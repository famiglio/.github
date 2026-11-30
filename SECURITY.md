# Security Policy

This policy applies to every repository in the [Famiglio](https://github.com/famiglio) organization, unless a repository has its own `SECURITY.md`.

## Supported versions

We fix security issues in the latest published version of each package. Older versions do not get security updates, so upgrade to the latest release to receive fixes.

## Report a vulnerability

**Do not open a public issue, discussion or pull request for a security vulnerability.**

Report it privately in one of these ways:

1. **GitHub private vulnerability reporting (preferred).** Go to the affected repository, open the **Security** tab, and select **Report a vulnerability**.
2. **Email.** Write to <info@dcdavidev.me> with the subject `[SECURITY] <repository>: <short summary>`.

Include as much of the following as you can:

- The affected repository, package and version
- The type of issue, for example code execution, path traversal or a leaked secret
- Steps to reproduce it, or a proof of concept
- The impact: what an attacker could do with it
- Any fix or mitigation you suggest

## What happens next

- We acknowledge your report within **3 business days**.
- We confirm or reject the issue and share our assessment within **10 business days**.
- We keep you updated while we work on a fix, and agree on a disclosure date with you.
- We publish a fix and a GitHub security advisory. We credit you in the advisory unless you ask us not to.

Please give us a reasonable time to release a fix before you disclose the issue publicly.

## Scope

In scope:

- Code published from Famiglio repositories, including npm packages and the `spellbookx` CLI
- Project templates and the configuration they generate

Out of scope:

- Vulnerabilities in third-party dependencies that already have a public advisory. Report those upstream; we update dependencies regularly.
- Issues that need a compromised machine or a malicious local configuration to exploit
