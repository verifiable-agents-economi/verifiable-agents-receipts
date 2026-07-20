# Verifiable Agent Receipts (VAR) — Specification v0.1 (Draft)

**Status:** Public draft for comment. Nothing here is stable. Breaking changes will happen between v0.1 and v0.2.

**Editors:** Digitec Innovation (Vancouver, BC). Contributions via GitHub issues/PRs.

---

## 1. Motivation: the reconciliation gap

Agent payment protocols (x402, AP2, ACP) and stablecoin rails answer the question *"how does an agent pay?"* None of them fully answer the question that follows: *"how does anyone else trust what the agent did?"*

Concretely, when an AI agent spends money today, the evidence trail is fragmented across:

- the agent framework's logs (unsigned, mutable, vendor-specific),
- the payment protocol's messages (protocol-specific, often discarded after settlement),
- the settlement layer's records (a chain transaction, a PSP reference, a bank statement line — none of which say *why* the payment happened or *who authorized the agent*).

A controller closing the books, a fintech's risk team handling a dispute, or an auditor evaluating AI-generated transactions must manually stitch these together — if the pieces still exist at all. Audit standards are moving in the opposite direction of this fragmentation: evidence requirements for automated and AI-generated transactions are tightening, not loosening.

VAR closes the gap with a single portable object — the **receipt** — that binds authorization, intent, payment, and settlement into one signed, verifiable, hash-linked record, plus deterministic rules for reconciling receipts against settlement truth.

## 2. Terminology

| Term | Definition |
|---|---|
| **Agent** | An automated system (typically LLM-driven) capable of initiating a payment. |
| **Principal** | The legal or natural person on whose behalf the agent acts and who bears economic responsibility. |
| **Mandate** | The authorization under which the agent acts: scope, spending limits, validity window, issuing principal. VAR *references* mandates (e.g., AP2 mandates, platform-level policies); it does not define them. |
| **Intent** | The agent's own statement of what it believed it was purchasing and why, at decision time. |
| **Settlement** | The movement of value on an underlying rail: an on-chain transaction, a PSP capture, a bank transfer. |
| **Receipt** | The signed VAR object defined in §3. |
| **Verifier** | Any party checking a receipt's integrity and its consistency with settlement: a counterparty, a reconciliation engine, an auditor. |
| **Exception** | A reconciliation outcome other than a clean match (§4.3). |

Requirement keywords **MUST**, **SHOULD**, **MAY** are used per RFC 2119.

## 3. The receipt object

A receipt is a JSON object. The normative schema lives in [`schema/receipt.schema.json`](./schema/receipt.schema.json). Worked examples live in [`examples/`](./examples/).

### 3.1 Top-level structure

```json
{
  "var_version": "0.1",
  "receipt_id": "urn:var:receipt:01J8ZKQ2M4X7...",
  "issued_at": "2026-07-19T21:14:03Z",
  "agent": { ... },
  "principal": { ... },
  "mandate": { ... },
  "intent": { ... },
  "payment": { ... },
  "settlement": { ... },
  "custody": { ... },
  "signature": { ... }
}
```

### 3.2 `agent` — identity reference (pluggable)

VAR does not implement identity. The `agent` block is a typed reference into whatever identity system the deployment uses:

```json
{
  "id_scheme": "did | erc8004 | platform | url",
  "id": "did:web:agents.example.com:procurement-01",
  "public_key": "<base64url Ed25519 public key or JWK>",
  "runtime": { "framework": "optional", "model": "optional", "version": "optional" }
}
```

- `id_scheme` and `id` are **REQUIRED**.
- `public_key` is **REQUIRED** and MUST be the key that produces the receipt signature (§3.9). How the key is bound to the identity is out of scope for v0.1 and delegated to the identity scheme. *(Open question #1: should VAR mandate a specific key-binding proof?)*

### 3.3 `principal` and `mandate` — who authorized this, under what limits

```json
"principal": {
  "id_scheme": "lei | domain | platform",
  "id": "example.com",
  "display_name": "Example Corp"
},
"mandate": {
  "scheme": "ap2 | platform-policy | url | none",
  "ref": "<mandate identifier or URL>",
  "hash": "<sha256 of the mandate document, if resolvable>",
  "constraints_snapshot": {
    "max_amount": { "value": "50.00", "currency": "USD" },
    "scope": "api-usage",
    "valid_until": "2026-12-31T23:59:59Z"
  }
}
```

- `mandate.scheme: "none"` is legal but MUST be explicit — an agent spending without a referenced mandate is itself a fact worth recording.
- `constraints_snapshot` is the agent's copy of the limits it believed applied at decision time. Reconciliation (§4) checks payment against this snapshot; disagreement between snapshot and the resolvable mandate document is an exception.

### 3.4 `intent` — what the agent believed it was buying

```json
"intent": {
  "summary": "Purchase 10k tokens of pricing data from vendor API",
  "counterparty": { "id_scheme": "url", "id": "https://api.vendor.example" },
  "expected_amount": { "value": "0.20", "currency": "USD" },
  "task_ref": "<optional trace/span/run id in the agent's own telemetry>"
}
```

Intent is the only free-text-bearing block. It exists because settlement records say *that* money moved, never *why*. `expected_amount` vs. actual paid amount is a first-class reconciliation check.

### 3.5 `payment` — protocol binding

```json
"payment": {
  "protocol": "x402 | ap2 | acp | fiat | other",
  "protocol_ref": "<protocol-native message/txn identifier>",
  "amount": { "value": "0.20", "currency": "USD" },
  "asset": { "type": "fiat | stablecoin | other", "code": "USD | USDC | ...", "network": "base | ethereum | null" },
  "occurred_at": "2026-07-19T21:14:01Z"
}
```

Each supported protocol gets a short normative binding appendix describing exactly which protocol-native field `protocol_ref` carries. v0.1 ships bindings for **x402** (Appendix A) and **generic fiat PSP** (Appendix B); AP2 and ACP bindings are targeted for v0.2.

### 3.6 `settlement` — proof reference

```json
"settlement": {
  "source": "chain | psp | bank",
  "ref": "0xabc... | ch_3Nx... | <bank txn ref>",
  "network": "base",
  "status_at_issue": "pending | settled | failed",
  "verifier_hint": "https:// or chain RPC hint for independent verification"
}
```

A receipt MAY be issued while settlement is `pending`; reconciliation resolves final status. The settlement reference MUST be independently checkable by a verifier with access to the named source.

### 3.7 `custody` — hash-linked chain

```json
"custody": {
  "prev_receipt_hash": "<sha256 of the previous receipt by this agent, or null>",
  "sequence": 4182
}
```

Each agent's receipts form an append-only hash chain. A missing or broken link is detectable and is itself an exception (§4.3, `E-GAP`). *(Open question #2: per-agent chains vs. a shared transparency log — v0.1 chooses per-agent chains for zero-infrastructure adoption; a Sigstore/Rekor-style public log is the natural v1.0 upgrade path.)*

### 3.8 Canonicalization

Signatures are computed over the JSON Canonicalization Scheme (RFC 8785) serialization of the receipt with the `signature` member removed.

### 3.9 `signature`

```json
"signature": {
  "alg": "EdDSA",
  "sig": "<base64url signature>",
  "key_id": "<optional key identifier if the agent rotates keys>"
}
```

v0.1 mandates Ed25519 (JWS `EdDSA`). Additional algorithms are deliberately excluded until there is a demonstrated need.

## 4. Reconciliation semantics

### 4.1 Inputs

A reconciliation run takes (a) a set of receipts, (b) access to one or more settlement sources, and optionally (c) resolvable mandate documents.

### 4.2 Match rules (normative, ordered)

For each receipt:

1. **Integrity:** signature verifies against `agent.public_key`; custody chain link verifies. Fail → `E-FORGE` / `E-GAP`.
2. **Settlement existence:** `settlement.ref` resolves at `settlement.source`. Fail → `E-NOSETTLE`.
3. **Amount match:** settlement amount equals `payment.amount` within the rail's precision. Fail → `E-AMOUNT`.
4. **Counterparty match:** settlement counterparty is consistent with `intent.counterparty` per the protocol binding. Fail → `E-PARTY`.
5. **Mandate compliance:** `payment.amount` ≤ `mandate.constraints_snapshot.max_amount`; `occurred_at` within validity window; scope tag matches. Fail → `E-SCOPE`.
6. **Snapshot honesty:** if the mandate document is resolvable, `constraints_snapshot` matches it. Fail → `E-STALE`.
7. **Uniqueness:** no other receipt binds the same `settlement.ref`. Fail → `E-DUP`.

A receipt passing 1–7 is **MATCHED**. Settlement records with no corresponding receipt are **ORPHANS** (`E-ORPHAN`) — often the most interesting finding.

### 4.3 Exception taxonomy (v0.1)

| Code | Meaning | Typical cause |
|---|---|---|
| `E-FORGE` | Signature invalid | Tampering, key mismatch, bad canonicalization |
| `E-GAP` | Custody chain broken | Log loss, suppressed receipt |
| `E-NOSETTLE` | No settlement found | Failed payment recorded as success; fabricated activity |
| `E-AMOUNT` | Amount mismatch | Fees, partial capture, currency conversion, fraud |
| `E-PARTY` | Counterparty mismatch | Redirect, misconfigured endpoint, fraud |
| `E-SCOPE` | Mandate violated | Limit exceeded, expired mandate, scope drift |
| `E-STALE` | Snapshot ≠ mandate | Mandate changed mid-flight; agent cached stale limits |
| `E-DUP` | Settlement ref reused | Double-issue, replay |
| `E-ORPHAN` | Settlement without receipt | Agent spent without receipting; shadow spend |

## 5. Attestation bundle format

An attestation bundle is what a verifier hands to an auditor for a period:

```
bundle/
├── manifest.json        # period, entity, agent set, spec version, bundle hash
├── receipts/            # all receipts in period (JSONL)
├── reconciliation.json  # match results + exceptions, per §4
├── settlement-extracts/ # source extracts used, with retrieval metadata
└── chain-heads.json     # final custody-chain head hash per agent
```

Design intent: an auditor with no VAR tooling can still verify a sampled receipt by hand (one signature check, one settlement lookup); an auditor with tooling can verify the whole period mechanically. Alignment with evolving audit-evidence standards for automated transactions is the subject of a companion document targeted alongside v0.2.

## 6. Security and threat model (v0.1 sketch)

| Threat | Mitigation | Residual risk |
|---|---|---|
| Forged receipts | Ed25519 signature over canonical form | Key theft → attacker signs "true" receipts. Key custody is deployment responsibility; v0.2 to consider attestation of signing environment. |
| Receipt suppression | Hash-linked custody chain; `E-GAP` / `E-ORPHAN` detection | Wholesale chain truncation from genesis is undetectable without an external log — the transparency-log upgrade path exists for this. |
| Replay | `receipt_id` uniqueness + `E-DUP` on settlement ref | — |
| Wash / self-dealing volume | `E-PARTY` + cross-receipt counterparty-graph analysis (non-normative, tooling concern) | Detection, not prevention — VAR makes wash patterns *visible*, not impossible. |
| Lying intent | None — intent is the agent's claim | Deliberate. Intent is evidence *about* the agent, checkable against mandate and settlement, not ground truth. |

## 7. Versioning

Semver on the spec. Receipts carry `var_version`. Verifiers MUST reject receipts with a major version they do not implement.

---

## Appendix A — x402 binding (v0.1)

`payment.protocol = "x402"`. `protocol_ref` carries the x402 payment-response identifier; `settlement.source = "chain"` with the settlement transaction hash; `asset.network` names the chain. Full field mapping: TODO pending community review — this appendix intentionally ships thin to invite correction from x402 implementers.

## Appendix B — Generic fiat PSP binding (v0.1)

`payment.protocol = "fiat"`. `protocol_ref` carries the PSP's charge/payment-intent ID; `settlement.source = "psp"` with the capture reference, or `"bank"` with the statement reference for payouts. Full field mapping: TODO — same invitation as Appendix A.

---

*This is v0.1. Its job is to be credibly wrong in public. File issues.*
