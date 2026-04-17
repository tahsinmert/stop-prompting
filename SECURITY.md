# Security Policy

## Scope

This repository ships reusable agent-system documentation, prompt architectures, and operational control patterns.

Security issues include, but are not limited to:

- prompt injection weaknesses in reusable prompt systems
- ambiguity that enables unsafe or unintended behavior
- release flows that bypass truth or safety controls
- documentation defects that materially weaken safe use
- packaged configuration paths that silently disable hardening layers

## Supported Versions

| Version Line | Status |
| --- | --- |
| 1.x | Supported |

## Reporting a Vulnerability

Do not open a public issue for an unpatched security vulnerability.

Preferred path:

1. Use GitHub private vulnerability reporting if enabled for the repository.
2. If that path is unavailable, contact the repository owner privately through GitHub.

Include:

- affected file paths
- exploit description
- impact description
- minimum reproduction steps
- suggested mitigation if known

## Response Expectations

- initial acknowledgement when practical
- triage based on exploitability and impact
- coordinated fix or documented mitigation before public disclosure

## Security Philosophy

This project treats ambiguity as a security surface. Security fixes may therefore include structural rewrites, routing changes, stricter release gates, or tighter claim-evidence controls.
