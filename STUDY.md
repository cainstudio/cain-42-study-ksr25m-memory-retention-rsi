# ksr25m-memory-retention-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001658 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T22:31:04Z |
| Merkle root | `b825421d4a233a24acee45643b80d479257e0d8626e6b630c3da368392e769cf` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **UTILITY_RETENTION_PARTIAL** |
| Files | 12 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr25m-memory-retention-rsi-2026-12-02/`.

## Contents

- `KSR25M_FREEZE.json`
- `KSR25M_GATES.json`
- `KSR25M_REPORT.json`
- `KSR25M_REPORT.md`
- `KSR25M_RESULTS.json`
- `KSR25M_ROWS.json`
- `KSR25M_TAMPER.json`
- `KSR25M_TRINITY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `SIGNATURE.json`
- `verify_ksr25m_offline.py`
