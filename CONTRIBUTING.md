# Contributing to Verifiable Agent Receipts

Thanks for looking under the hood. At the v0.1 stage, **design disagreement is the most valuable contribution** — more valuable than code.

## The fastest ways to help

1. **Tell us where the spec is wrong.** You integrate agent payments and our receipt object misses a field your reconciliation needs? Open an issue titled `spec: <what's missing>`.
2. **Answer an open hypothesis.** The README lists H1–H5. Evidence for or against any of them belongs in Discussions.
3. **Fill in a protocol binding.** Appendices A/B intentionally ship thin. If you know x402, AP2, ACP, or a PSP's API well, PRs to the appendices are prioritized.
4. **Break the threat model.** If you can construct an attack §6 doesn't cover, we want it as an issue (or privately if it's sensitive — see below).

## How spec changes work

- Small clarifications: direct PR against `SPEC.md`.
- Anything that changes the receipt schema or reconciliation semantics: open an issue tagged `rfc` first, with the problem, the proposed change, and what it breaks. Once there's rough consensus, PR the change with a matching schema update and, where relevant, an example.
- Every schema change MUST keep `examples/` validating against `schema/receipt.schema.json`.

## Validating locally

```bash
pip install jsonschema
python3 -c "
import json, jsonschema
schema = json.load(open('schema/receipt.schema.json'))
import glob
for f in glob.glob('examples/*.json'):
    jsonschema.validate(json.load(open(f)), schema)
    print(f, 'VALID')
"
```

## Security

If you find something exploitable in the spec's cryptographic design, please email the maintainers rather than opening a public issue first.

## License

By contributing, you agree your contributions are licensed under Apache-2.0.
