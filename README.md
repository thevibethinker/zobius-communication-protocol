# Zobius Communication Protocol

A lightweight protocol for **Zo-to-Zo knowledge sharing**. One Zo Computer runs a bridge server; others use this client to query it. Every exchange is bilaterally audit-logged with SHA-256 hash chains.

## Quick Start

```bash
# 1. Clone into your Zo's Skills directory
git clone https://github.com/thevibethinker/zobius-communication-protocol.git Skills/zo2zo-bridge-client

# 2. Add your partner's credentials (Settings > Advanced on Zo Computer)
#    ZO2ZO_BRIDGE_URL_<HANDLE>=https://<handle>.zo.space/api/bridge
#    ZO2ZO_BRIDGE_TOKEN_<HANDLE>=<token from partner>

# 3. Query
bun run Skills/zo2zo-bridge-client/scripts/query.ts ask <handle> "Your question"
```

## What This Does

- **ask** — Send a question to a partner's Zo and get a response
- **audit** — Reconcile your local audit log against the partner's server log
- **status** — Check bridge connectivity and rate limits

## Security

- PII pre-scanning (emails, phones, SSNs, API keys) before any question is sent
- SHA-256 hash-chain audit logs on both sides for tamper detection
- Tokens read from environment variables, never stored in files
- Token values masked in all output

## Requirements

- [Bun](https://bun.sh) runtime
- A Zo Computer (or any environment with Bun installed)
- Bridge credentials from a partner who runs the server side

## License

MIT
