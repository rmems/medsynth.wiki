# Verification, admission, and audits

```mermaid
flowchart LR
    A[Candidate generation] --> B[Unverified draft batch]
    B --> C[Verification and admission]
    C --> D[Admission log]
    C -->|Admitted| E[Dataset records by format]
    E --> F[Citation-support and originality audits]
```

1. Validate the intake rights envelope, record schema, and required provenance.
2. Re-derive the keyed answer and resolve cited anchors. The gate also checks distractor plausibility and applies its configured independent review sample.
3. Use the per-batch admission log to distinguish admitted, rejected, and held candidates. The admission command's zero exit code means it completed and wrote the log.
4. Use the citation-support and originality audits for their separate evidence. Keep gold calibration rows and planted near-miss probes out of the admitted format directories.

The admission CLI consumes a draft batch and a run configuration, reads trusted source and teacher registries, and writes format-specific output and a log. Assembly and Hub publication should be tracked as release work. At the documented revision the three admitted-format directories contain scaffolding.

Sources [admission CLI](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/crates/medsynth-validate/src/bin/medsynth-admit.rs), [validation and audit guide](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/crates/medsynth-validate/README.md), [gold and admitted data](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/data/README.md), [contamination references](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/docs/contamination-reference.md).
