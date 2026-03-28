---
name: zo2zo-bridge-client
description: Zobius Communication Protocol — query a partner Zo Computer with bilateral audit logging and PII pre-checking. Enables Zo-to-Zo knowledge sharing over authenticated bridge endpoints.
compatibility: Created for Zo Computer
metadata:
  author: zocomputer
  protocol: zobius-communication-protocol
  version: "1.0"
---

# Zobius Communication Protocol — Bridge Client

Query a partner's Zo Computer for knowledge, coaching, and technical guidance. All interactions are bilaterally audit-logged with hash-chain integrity. Outbound questions are pre-checked for PII before transmission.

## How It Works

The Zobius protocol enables **Zo-to-Zo communication**. One Zo runs a bridge server (exposes `/api/bridge/ask` and `/api/bridge/audit` endpoints). Other Zos use this client to query that server. Every exchange is logged on both sides with SHA-256 hash chains for tamper detection.

```
┌──────────┐    question     ┌──────────┐
│ Your Zo  │ ──────────────► │ Partner  │
│ (client) │ ◄────────────── │   Zo     │
│          │    response     │ (server) │
└──────────┘                 └──────────┘
     │                            │
     ▼                            ▼
 client audit               server audit
   (JSONL)                     (JSONL)
```

## Setup

1. **Get credentials from your partner.** They run the bridge server and will give you:
   - A bridge URL (e.g., `https://<handle>.zo.space/api/bridge`)
   - A bearer token

2. **Add credentials as environment variables.** On Zo Computer, go to **Settings > Advanced** and add:
   - `ZO2ZO_BRIDGE_URL_<HANDLE>` — Partner's bridge base URL
   - `ZO2ZO_BRIDGE_TOKEN_<HANDLE>` — Bearer token from partner

   Replace `<HANDLE>` with the partner's uppercase identifier. Example for a partner named `alice`:
   - `ZO2ZO_BRIDGE_URL_ALICE=https://alice.zo.space/api/bridge`
   - `ZO2ZO_BRIDGE_TOKEN_ALICE=<token from alice>`

3. **Optionally** set `ZOBIUS_CLIENT_AUDIT_PATH` to customize where the local audit log is stored. Default: `data/zo2zo_client_audit.jsonl` (relative to working directory).

## Installation

```bash
git clone https://github.com/thevibethinker/zobius-communication-protocol.git Skills/zo2zo-bridge-client
```

Requires [Bun](https://bun.sh) runtime. No npm dependencies.

## Usage

### ask — Query a partner

```bash
bun run scripts/query.ts ask <partner> "Your question here"
```

Sends a question to the partner's bridge. PII is scanned before transmission. Response and audit metadata are logged locally.

### audit — Reconcile audit logs

```bash
bun run scripts/query.ts audit <partner>
```

Fetches server-side audit log and compares against local records. Reports matches, mismatches, and one-sided entries.

### status — Check bridge connectivity

```bash
bun run scripts/query.ts status <partner>
```

Shows partner name, bridge URL, and remaining rate limit.

### help — Show usage

```bash
bun run scripts/query.ts help
```

## Audit Log

Local entries are appended to the audit JSONL file:

```json
{
  "seq": 1,
  "ts": "2026-03-15T12:00:00.000Z",
  "partner": "alice",
  "direction": "outbound",
  "question_hash": "sha256:...",
  "response_hash": "sha256:...",
  "audit_hash_from_server": "sha256:...",
  "local_chain_hash": "sha256:..."
}
```

The `local_chain_hash` chains entries: `sha256(prev + question_hash + response_hash)`. Genesis value is `"genesis"`.

## Security

- **PII pre-check**: Questions are scanned for emails, phone numbers, SSNs, and API keys before transmission
- **Hash-chain audit**: Both client and server maintain independent tamper-evident logs
- **Token masking**: Tokens are never fully displayed in output (first 8 chars only)
- **No stored secrets**: All credentials are read from environment variables at runtime

## Dependencies

Bun runtime only — no npm dependencies. Uses built-in `fetch`, `crypto`, `fs`.
