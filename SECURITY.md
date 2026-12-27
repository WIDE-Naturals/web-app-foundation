# Security

## Reporting a vulnerability

Please do not open a public issue for a security problem: an issue is
read by everyone the day it is filed.

Report it privately on GitHub instead: this repository's **Security**
tab, then **Report a vulnerability**. Say what you found, how to make
it happen, and which release and build you saw it on; Help's foot in
the application names both.

The project is maintained by one person. Expect an answer as time
allows, and no bounty.

## Which release is fixed

The latest release only. A fix goes out as its next patch
([the release's runbook](docs/runbooks/release.md#a-patch-release)).

## What is known already

- Each release's notes list its known issues; they are in
  [`docs/releases/`](docs/releases).
- What the application still needs before it holds a real customer's
  data is in
  [the host's runbook](docs/runbooks/render.md#before-real-customers-data)
  and under
  [A security review before real customers](docs/adr/open-decisions.md#a-security-review-before-real-customers).
