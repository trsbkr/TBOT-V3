
# Security Policy

## Credential Handling

Exchange/broker credentials (`apiKey`, `apiSecret`, `password`) are never stored in plaintext. Per Part 4 §12.2 of the V3 Master Architecture:

* AES-256-GCM encryption with a unique IV per credential set

* Encryption key supplied via `CREDENTIALS_ENCRYPTION_KEY` — an environment variable, never committed, never stored alongside encrypted data

* Write-only credential handling — credentials are never returned by any API response

## Bridge Authentication

Each bot instance authenticates to bridge endpoints via a per-instance API token, hashed and salted (`BRIDGE_API_TOKEN_SALT`) rather than compared as plaintext.

## Reporting a Vulnerability

If you discover a security vulnerability in this repository, please do not open a public issue. Contact the maintainers privately with a description of the issue and reproduction steps. Reports will be triaged according to the severity classification in the V3 Master Architecture, Part 9, Chapter 28.

## Audit Logging

All privileged operations (credential updates, live-mode/execution-mode changes, emergency stop, strategy configuration changes) are logged to an immutable audit trail per Part 4 §12.4.

