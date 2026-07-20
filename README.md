# Verifiable Agent Receipts (VAR)

**An open specification for proving what AI agents did with money.**

AI agents can now initiate payments — over x402, AP2, ACP, stablecoin rails, and plain fiat APIs. What they cannot yet do is produce evidence that a business, an auditor, or a regulator will accept. Transaction *counts* are exploding; trusted economic *value* is disputed. The gap between "an agent did something with money" and "a controller can close the books on it" is what this spec addresses.

VAR defines:

1. **A receipt object** — a signed, portable record binding an agent's identity, its authorizing mandate, its intent, the payment it made, and the settlement proof, into one verifiable artifact.
2. **Reconciliation semantics** — deterministic match rules between agent-side receipts and settlement-side truth (chain, PSP, bank), plus a taxonomy of exceptions.
3. **An attestation bundle format** — what an auditor actually receives, aligned with how audit evidence standards are evolving for AI-generated transactions.

VAR is **protocol-neutral**. It does not compete with x402, AP2, or ACP — it records what happened across all of them. It is not a payment rail, not a wallet, not agent identity (identity is a pluggable reference), and not accounting software.

## Status

**v0.1 — public draft.** This spec is deliberately published early to be *credibly wrong in public*. If you build agent payments, tear it apart: open an issue, comment on the schema, tell us what your reconciliation actually breaks on.

- 📄 [Read the spec](./SPEC.md)
- 🧩 [JSON Schema](./schema/receipt.schema.json)
- 📦 [Example receipts](./examples/)

## How VAR relates to action-receipt protocols

Several projects independently arrived at "cryptographically signed receipts for AI agents" — [Agent Receipts / Obsigna](https://github.com/agent-receipts) (signed action receipts with SDKs and an MCP proxy), Microsoft's [agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) (offline-verifiable, hash-chained tool-call receipts with SLSA provenance export), Mastercard's Verifiable Intent, and others. We take this convergence as evidence the problem is real.

VAR is deliberately narrower and deeper: it is a **payment-settlement receipt**, not a general action receipt. The difference is what the receipt is bound to and what you can do with it afterwards:

| | Action-receipt protocols | VAR |
|---|---|---|
| Proves | *what an agent did* (tool calls, inputs, outputs) | *that the money matches the books* |
| Bound to | tool invocation | authorizing mandate + stated intent + protocol payment + **independently checkable settlement proof** (chain / PSP / bank) |
| Downstream | audit log inspection | deterministic **reconciliation** with a normative exception taxonomy, and an **attestation bundle** an auditor can consume |

These layers compose rather than compete: an agent can emit an action receipt for every tool call *and* a VAR receipt for the subset of actions that moved money. If you maintain one of the projects above and want to align field semantics so receipts cross-reference cleanly, please open an issue — interoperability is a design goal, not a concession.

## Open questions we are actively trying to answer

These are the hypotheses this project stands or falls on. If you have evidence for or against any of them, we want to hear it in [Discussions](../../discussions).

- **H1 — Problem:** Teams deploying payment-capable agents cannot reconcile agent actions against settlement, and this is painful *today* — not someday.
- **H2 — User:** The person who feels it first is the engineer integrating payments into agents, not the CFO. CFO pain arrives at scale.
- **H3 — Standard:** Builders will adopt a neutral receipt format over rolling their own logging, *if* integration takes under an hour.
- **H4 — Money:** Payment companies will pay for reconciliation and exception-handling before anyone pays for "audit readiness."
- **H5 — Timing:** Real (non-wash) agent payment volume grows through 2026–27. If volume stalls, so does the need for this.

## Design principles

- **Neutral or nothing.** A receipt format owned by one protocol vendor will not be adopted by the others. Neutrality is the point.
- **Reference identity, never implement it.** Agent identity (DIDs, ERC-8004, platform IDs, KYA providers) is referenced through a pluggable interface.
- **Evidence-grade by construction.** Signatures, hash-linked chain of custody, and append-only semantics are not add-ons; they are the reason the object exists.
- **Boring where possible.** JSON, JSON Schema, Ed25519/JWS, established transparency-log patterns. Nothing novel unless the problem demands it.

## Non-goals

- Moving, holding, or custodying funds
- Agent identity issuance or KYA
- General-purpose accounting / ledgering (we emit what ledgers store)
- Blockchain maximalism — fiat agent payments are first-class

## Contributing

Issues and PRs welcome. Substantive design disagreements are the most valuable contribution at this stage — see [Discussions](../../discussions). Spec changes go through lightweight RFC issues before merge.

## License

[Apache-2.0](./LICENSE). The spec and schemas are free to implement, forever.

---

*Maintained by [Digitec Innovation](https://digitecinnovation.ca), Vancouver, BC, Canada.*
