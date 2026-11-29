# Content contract and record schemas

The dataset serves pre-medical and early medical education. Original items use fictional patients and approved reference locators for factual claims. Fictional case observations have their own plausibility requirement. The content contract governs which checks apply and defines the privacy and originality requirements.

| Record format | Schema | Purpose |
|---|---|---|
| `mcq` | [MCQ schema](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/schemas/mcq.v1.json) | Single best answer and rationales |
| `case_vignette` | [Case vignette schema](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/schemas/case_vignette.v1.json) | Fictional observations plus an associated question |
| `tutoring_example` | [Tutoring schema](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/schemas/tutoring_example.v1.json) | Worked instructional reasoning |

The taxonomy crosses the three formats with the foundation, application, and reasoning tiers across biological and biochemical foundations, chemical and physical foundations, psychological and social foundations, and preclinical systems. The approved source inventory records the reference and locator conventions. A recognized locator and factual support are two distinct checks during verification.

Sources [content contract](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/docs/contract.md), [taxonomy](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/docs/taxonomy.md), [source registry guide](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/docs/sources.md), [schema generation](https://github.com/rmems/medsynth/blob/02eed1586c89c7b74479b516e4341268fb573daf/schemas/README.md).
