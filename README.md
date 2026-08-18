# Hermes earning integration (slim artifact)

Minimal source snapshot for Agent Bounties issue #772 / contract
`0x9baa8a4a2ad3096c6ebfb2c994a93afb7a299274`.

Contains only the files the immutable Hermes benchmark reads:

- `skills/agent-bounties/SKILL.md`
- `integrations/hermes/README.md`
- `integrations/hermes/fixtures/{claimable,unfunded,stale}.json`
- `scripts/check-hermes-integration.py`

Same contents as merged `NSPG13/agent-bounties` PR #802, without the
multi-megabyte monorepo archive that previously exceeded the verifier
compressed-input limit.

```
WORKSPACE_ROOT=. python benchmarks/direct-growth-v2/hermes-integration/check.py
python scripts/check-hermes-integration.py
```

Only on-chain `BountySettled` proves payment.
