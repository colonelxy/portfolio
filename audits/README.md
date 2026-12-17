# Professional Audits

Client engagements — public reports or anonymized case studies where NDA applies.

## Structure

Each engagement lives in its own folder named `YYYY-MM-protocol-slug/`:

```
audits/
└── 2027-03-protocol-name/
    ├── report.md          ← full report or anonymized case study
    ├── findings/
    │   ├── H-01-title.md
    │   ├── M-01-title.md
    │   └── L-01-title.md
    └── poc/
        └── …              ← tests, scripts, or exploit transactions
```

## Naming

- `YYYY-MM` — engagement start month
- `protocol-slug` — lowercase, hyphen-separated

## What goes in each finding

Every finding file follows the template at [`_template/findings/H-01-example.md`](_template/findings/H-01-example.md):

- Severity (Critical / High / Medium / Low / Info)
- Summary (one sentence)
- Vulnerability details (root cause, why it matters)
- Proof of concept (reproducible test or exact exploit path)
- Recommendation (with a diff if possible)
- References

## Featured audits

*(List will be populated as engagements are cleared for publication.)*

| Month | Protocol | Findings | Status |
|---|---|---|---|
| — | — | — | — |
