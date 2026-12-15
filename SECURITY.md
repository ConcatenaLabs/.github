# Security Policy

This is the default security policy for repositories under Concatena Labs. A
repository with its own `SECURITY.md` overrides this file where they differ.

## Reporting a vulnerability

Report vulnerabilities privately through any of these channels:

- **GitHub private vulnerability reporting** on the affected repository
  (Security tab, "Report a vulnerability"), or on
  <https://github.com/ConcatenaLabs/Sequentia/security/advisories/new> naming
  the repository. Reports are visible only to maintainers until published.
- **Emissio**, the Sequentia community rewards platform, at
  <https://sequentiatestnet.com/emissio/security>: its private security-report
  form is visible only to you and the review team, and accepted reports are
  credited in Sequence tokens (SEQ) by severity tier.
- **Email** at `security@sequentiatestnet.com`.

To encrypt a report before sending it by email or pasting it into Emissio, use
the team PGP key published at
<https://sequentiatestnet.com/emissio/static/security-pgp.asc>
(fingerprint `175E 5689 7EFA 18DF 9D6A E5BD 8A92 51CD 2A22 27AF`).

Do not open a public issue or pull request for a vulnerability, and do not post
it in a public chat.

In your report, include:

- a description of the vulnerability and how it can be exploited
- its potential impact (consensus split, theft of funds, denial of service,
  privacy leak)
- steps or a test that reproduce it
- a proposed patch, if you have one

and a way for us to reach you with follow-up questions. Do not include private
keys or personal data in logs, stack traces or exploit scripts.

## Upstream forks

Where a repository is a fork of an upstream project, note whether the flaw also
affects upstream; we coordinate disclosure under upstream's own security policy.
