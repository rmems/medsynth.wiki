# Candidate generation

The procedural and teacher lanes produce draft candidates with `verification_status: "unverified"`. The procedural lane is driven by seeded templates. The teacher lane binds drafting to a trusted model pin and external fulfillment evidence, then parses and validates the response before staging it.

```sh
cargo run -p medsynth-generate -- matrix
cargo run -p medsynth-generate -- run --config drafts/sample-batch/config.json --out drafts/local-sample
```

The manifest carries batch provenance. The sample batch demonstrates the staged workflow. The DeepSeek pilot ships an input configuration and requires real recorded fulfillment and session provenance before it can produce teacher records.

Sources [generation crate](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/crates/medsynth-generate/README.md), [sample batch](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/drafts/sample-batch/README.md), [teacher pilot](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/drafts/deepseek-pilot/README.md), [teacher registry](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/docs/teachers.md).
