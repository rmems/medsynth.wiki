# Getting started and developer workflow

Run the commands from the repository root using the pinned Rust toolchain. Start with the schema and validator before generating a batch.

```sh
cargo test -p medsynth-schema
cargo run -p medsynth-validate -- .
cargo test -p medsynth-generate
cargo run -p medsynth-generate -- templates
```

The validator checks checked-in records and fixtures as documented in the validator README. The test suite includes schema drift and verifies generation behavior. Regenerate checked-in schemas with `cargo run -p medsynth-schema --bin schema-gen` after changing a record type.

To inspect generation without editing dataset directories, write output to a fresh draft directory. See [Candidate generation](Candidate-Generation) for the lane contracts.

Sources [toolchain](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/rust-toolchain.toml), [developer workflow](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/README.md), [CI](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/.github/workflows/ci.yml), [data validation](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/.github/workflows/data-validation.yml).

[Corresponding Devin workspace page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/medsynth/page/1.1?branch=main).
