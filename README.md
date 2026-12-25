# Reconciler

Finds invoices that don't match the contract, proposes a fix for each one, and changes nothing until a person approves it.

![The review queue, showing five billing errors waiting for a decision](docs/review-queue.png)

The idea comes from Meter, a private billing integration I built as a freelancer. It turns telecom usage reports into ConnectWise charges. This is a smaller public version on made-up data: 202 accounts, 606 invoices, and five errors planted for it to find.

## What it catches

| Error | Example |
| --- | --- |
| Unbilled seats | The customer used more seats than the invoice charged for |
| Missing true-up | The contract requires a true-up and the invoice has none |
| Stale rate | The invoice uses an old price |
| Duplicate line | The same contracted line was billed twice |
| Quantity drift | The invoice quantity doesn't match the agreement |

Detection is plain code, in [`src/findings/detectors.ts`](src/findings/detectors.ts). AI is optional, and only drafts the proposed fix. A fix has to match the type of error found and pass a schema check before it reaches the review queue.

## Run it

You need Node 22.12+ and pnpm.

```bash
pnpm install
pnpm reset
pnpm dev
```

Open `http://localhost:3000`. No API key is needed. Without one, the proposed fixes come from fixed templates. To use a model, set `RECONCILER_PROVIDER_API_KEY`.

## How a fix gets applied

1. A detector records a finding with the invoice, agreement and usage rows behind it.
2. A proposal is created for that finding.
3. A reviewer approves, edits or rejects it. The screen has an Approve button. Editing and rejecting go through `POST /api/reviews`.
4. On approval, the invoice changes. The proposal, the decision and the reviewer's name go into the audit log.

An edited proposal still needs a separate approval. An approved or rejected one can't be decided again. The queue logic is in [`src/review/queue.ts`](src/review/queue.ts).

## Tests

```bash
pnpm verify   # type check, 26 tests, build
```

CI runs the type check and the proposal check on every pull request. The proposal check confirms that all five planted errors are found and get the right type of fix. It uses the fixed templates, so it tests the pipeline and not how good a model's answers are.

## Limits

- There is no login. Reviewer names are taken as given, so don't put this on a public server with real data.
- The audit log is append-only in the application code. The database does not enforce it.
- It reads its own dataset. It doesn't connect to ConnectWise or any other billing system.

## About the code

Built with AI coding agents, with my direction and review. `vendor/catalog/` is copied from my own private templates, and `receipts/` records what was copied.

MIT license.
