# Fuse Payment Event Replay Lab

MIT-licensed Spark testnet (chain 123) merchant integration test harness. It normalizes synthetic ERC-20 transfer observations, handles duplicates and removed logs, detects conflicting records, separates pending/confirmed amounts, uses exact integer arithmetic, and rejects cross-chain or malformed records. It never signs, transfers, holds assets, authorizes fulfillment or claims to prove settlement.

## Run
Node.js 22+: `node test.mjs` (18 deterministic checks passed before publication).

The fixture interface is intentionally NOT asserted to be the native FuseBox Notifications API schema. A supported adapter, independent canonical receipt verification, finality policy and durable idempotency store are future work. No live webhook subscription, production merchant, commercial adoption or paid transaction is claimed. The previously activated Fuse Console free plan is available for future integration; the Spark faucet is currently underfunded.

## Proposed next steps
1. Implement a documented FuseBox Notifications adapter and reconcile events against Spark RPC receipts with bounded validation.
2. Add durable storage and replay recovery, a local merchant test dashboard and redacted evidence export.
3. Publish reproducible integration examples and collect voluntary developer feedback. No payment processing or regulatory claims.

Official references: https://github.com/fuseio/docs and https://www.fuse.io/fusebox.
