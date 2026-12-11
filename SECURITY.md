# Security Policy

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Use GitHub's private vulnerability reporting instead: open the **Security** tab of
this repository and click **Report a vulnerability**. The report stays private
until a fix is published.

Please include:

- affected version (`NearWork 1.4.x` — see the app's About dialog),
- operating system and installation channel,
- steps to reproduce,
- the impact you believe it has (data exposure, local privilege escalation,
  remote code execution, …).

## What to expect

- We acknowledge reports as soon as we see them.
- We keep you updated while we investigate and prepare a fix.
- Critical findings are communicated to affected users, and fixed versions are
  announced in [CHANGELOG.md](./CHANGELOG.md).

## Scope

**In scope:** the NearWork desktop app, the `@lingxi-agent/core` CLI, the
`lingxi-file://` protocol handler, and the account, metering and relay endpoints
under `nearwork.regaing.com`.

**Out of scope:** vulnerabilities in third-party model providers, MCP servers
you install yourself, and issues that require physical access to an unlocked
machine.

## Supported versions

Only the latest release receives security fixes. Download it at
[nearwork.regaing.com](https://nearwork.regaing.com).
