# e426-cbt-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The content boundary falls: partial agents match an all-content agent at lower search cost.

| | |
|---|---|
| OMEGA seal | OMEGA-000000591 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T16:25:04Z |
| Merkle root | `5d109a4d88af9fd2c47cc4429eee783956cab24ef8fa9fb472da3a06a4775886` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **CONTENT_BOUNDARY_PARITY_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e426-cbt-2026-11-27/`.

## Contents

- `CBT_ACCEPTANCE_REGISTRY.json`
- `CBT_DEVIATIONS.json`
- `CBT_EXTERNAL_REVIEW_STATUS.json`
- `CBT_FINAL_REPORT.md`
- `CBT_LIMITATIONS.md`
- `CBT_MANIFEST.json`
- `CBT_MEMORY.jsonl`
- `CBT_MEMORY_PUBKEYS.json`
- `CBT_NEXT_PLAN.md`
- `CBT_OMEGA_SEAL.json`
- `CBT_PREREGISTRATION.json`
- `CBT_PREREGISTRATION_FREEZE.json`
- `CBT_PUBKEY.pem`
- `CBT_PUBLIC_SUMMARY.md`
- `CBT_RUN_REPORT.json`
- `CBT_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_cbt_offline.py`
