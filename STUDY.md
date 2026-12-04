# e247-code-policies-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000189 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T03:05:02Z |
| Merkle root | `7ccc3b4b7e0cdffdb16a8bbc19ce0c63497075b2513e15f76171436a549db197` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e247-code-policies-2026-11-25/`.

## Contents

- `E247_ACCEPTANCE_REGISTRY.json`
- `E247_DEVIATIONS.json`
- `E247_EXTERNAL_REVIEW_KIT.md`
- `E247_EXTERNAL_REVIEW_STATUS.json`
- `E247_FINAL_REPORT.md`
- `E247_FORENSIC_INHERITANCE.md`
- `E247_LIMITATIONS.md`
- `E247_MANIFEST.json`
- `E247_NEXT_RESEARCH_PLAN.md`
- `E247_OMEGA_SEAL.json`
- `E247_PREREGISTRATION.json`
- `E247_PREREGISTRATION_FREEZE.json`
- `E247_PUBLIC_SUMMARY.md`
- `E247_RUN_REPORT.json`
- `E247_SALT_REVEALED.json`
- `E247_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e247_offline.py`
