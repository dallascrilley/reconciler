# Reconciler

[![Verification](https://img.shields.io/github/actions/workflow/status/dallascrilley/reconciler/verify.yml?branch=main&label=verification)](https://github.com/dallascrilley/reconciler/actions/workflows/verify.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Reconciler finds billing discrepancies, proposes typed fixes, and does not change an invoice until a person approves the fix.

Detection is deterministic. Every proposal and every human decision is recorded in an append-only audit trail, and the change applied to an invoice is the one the reviewer approved or edited.

It is a synthetic rebuild modeled on a private billing audit I built for a production system called Meter. It contains no production customer data, credentials, or billing records.

## What it guarantees

- **No invoice change without a decision.** `POST /api/reviews` records an approve, edit, or reject. `GET /api/billing-actions` lists each applied invoice change with its proposal, finding, actor, and timestamp. An unreviewed proposal changes nothing.
- **The audit trail is append-only.** `GET /api/audit` returns the proposal and human-decision events in order.
- **Findings are reproducible.** The dataset is generated from seed `20260713` with checked-in ground truth (`data/ground-truth.json`), so a detection can be reproduced on any machine.

## Run locally

Requires Node 22+ and pnpm.

```bash
pnpm install
pnpm reset
pnpm dev
```

Open `http://localhost:3000`. Without an API key, proposals come from a deterministic canned provider and no external service is called. Set `RECONCILER_PROVIDER_API_KEY`, and optionally `RECONCILER_PROVIDER_URL`, to use a live proposal provider.

Runtime state is loaded from LibSQL on startup and saved after each proposal and review. Without `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`, it uses the local file `data/reconciler.db`.

## Tests

```bash
pnpm verify   # typecheck, 26 tests across 10 files, build
```

The suite covers the detectors, proposal evaluation, review queue, state, storage, server, provider selection, dashboard, and dataset generator.

CI (`.github/workflows/verify.yml`) runs the typecheck and the proposal evaluation gate on every push and pull request. The gate (`pnpm test:eval`) scores generated proposals case by case against the seeded ground truth, so a regression in proposals fails the build. CI does not call a live proposal provider; it uses the canned one.

## API

| Endpoint | Returns |
| --- | --- |
| `GET /api/dashboard` | Recovered-revenue counters, breakdown by class, review burndown, and the evaluation gate result |
| `GET /api/summary` | Dataset seed, counts of accounts, invoices, and findings, findings by kind, pending proposals, and applied actions |
| `GET /api/findings` | Deterministic findings with linked evidence |
| `GET /api/proposals` | Pending, edited, approved, and rejected proposals |
| `POST /api/proposals` | Generates a proposal for a `findingId`, or returns the queued one if it exists |
| `GET /api/reviews` | Recorded human decisions with proposal, decision, edited payload, reviewer, and timestamp |
| `POST /api/reviews` | Approves, edits, or rejects a proposal |
| `GET /api/invoices` | Current invoice totals after approved changes |
| `GET /api/billing-actions` | Invoice changes applied after approval, with proposal, finding, actor, and timestamp |
| `GET /api/audit` | Append-only proposal and decision events |

## Seed data

`pnpm seed` regenerates `data/seeded-dataset.json` and `data/ground-truth.json` from seed `20260713`. `pnpm reset:db` resets a LibSQL database with the same data.

## What is hand-written and what is not

- `src/` is hand-written.
- `vendor/catalog/` holds components copied from a private template catalog of mine.
- `receipts/` and `.catalog/` record which catalog assets were copied and the command that copied them. `receipts/generated-vs-handwritten.json` lists the generated files. The command ledger is a replay, because the original command output was not captured at the first commit.

## License

MIT. See [LICENSE](LICENSE).
