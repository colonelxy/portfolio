# [Protocol] — Security Review

**Date:** YYYY-MM-DD
**Auditor:** [Your Name]
**Scope:** [list of programs / commits / files reviewed]
**Duration:** N days
**Commit:** `abc1234`

---

## Executive Summary

[2–3 sentences: what the protocol does, what was reviewed, overall posture.]

### Findings summary

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 2 |
| Medium | 3 |
| Low | 4 |
| Informational | 2 |

### Summary of critical issues

[If any Critical/High, list them here in one line each with a link to the finding.]

---

## Scope

**In scope:**
- `programs/vault/src/**`
- `programs/config/src/**`

**Out of scope:**
- Frontend / client SDK
- Off-chain backend
- Governance

**Assumptions:**
- The upgrade authority is honest.
- [list other trust assumptions]

---

## Methodology

Reviewed code statically, ran the 10-question checklist from
[`methodology/solana-checklist.md`](../../methodology/solana-checklist.md),
and wrote a PoC for every High and Critical finding.

---

## Findings

### [H-01] Title
**Severity:** High
**Status:** Verified

See [`findings/H-01-title.md`](findings/H-01-title.md).

---

## Recommendations

[High-level recommendations beyond individual findings.]

---

## Disclaimer

This review does not guarantee the absence of bugs. It is a point-in-time
assessment of the reviewed commit against the stated scope.
