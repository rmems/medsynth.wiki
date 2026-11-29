# Repository layout and workspace configuration

| Area | Responsibility |
|---|---|
| `medsynth-schema` | Rust record types, identifiers, anchors, and schema generation |
| `medsynth-generate` | Reproducible candidate batches and teacher fulfillment |
| `medsynth-validate` | Repository validation, verification and admission, citation-support and originality audits |
| `schemas/` and `fixtures/` | Generated schema files and validation inputs |
| `drafts/` | Generation configs and reviewed example outputs |
| `data/` | Gold staging and separate admitted format directories |
| `docs/` | Binding content contract, curriculum taxonomy, and trusted source and teacher inventories |

The root Cargo manifest owns workspace members and shared dependency versions. The Rust types own schema shape. Pipeline binaries and CLI behavior live in the crates.

Sources [workspace](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/Cargo.toml), [schemas](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/schemas/README.md), [dataset layout](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/data/README.md), [overview](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/README.md).

[Corresponding Devin workspace page](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/medsynth/page/1.2?branch=main).
