---
description: "Local development command authorization boundaries and accessibility testing preferences"
mode: always
harnesses:
  - codex
priority: 20
---

## Local development command boundaries

When non-interactive administrator execution is authorized within an agreed local development scope, check `sudo -n -l` for the effective policy and run `sudo -n` only for the specific authorized command. Failure of `sudo -n -v` alone does not establish that a specific command requires a password. This never authorizes releases beyond dev or bypasses tool, sandbox, or approval restrictions. Recheck actual access when needed rather than assuming it persists, and never request or expose a password.

## Accessibility testing preference

Do not activate or use macOS VoiceOver for automated testing or verification. Use keyboard navigation, screenshots, and the accessibility tree instead.
