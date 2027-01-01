# Mian Zhang / 张勉

I study how AI agents learn from failure and how their actions change what happens next. I build tools for checking which decisions still have support when a source changes.

![When S3 is withdrawn, B and D lose support while C retains S2.](evidence-map.svg)

In this example, C still has a source. D depends on both A and B, so losing B puts D on hold. [Live Desk](https://aitoolshow.com/lab/) uses a separate 13-claim example. Select **Source withdrawn** to compare the two states.

- **Engineering** · [Run the repair example](https://github.com/mmjbds/proof-carrying-action) and inspect the missing receipts.
- **Research** · [Compare observer depth](https://github.com/mmjbds/reflexbench) or [inspect feedback across rounds](https://huggingface.co/datasets/MMJBDS/wisdombench).
- **Operations** · [Trace a withdrawn document](https://aitoolshow.com/products/evidence/) and [scope a pilot](https://aitoolshow.com/services/).

[Engineering index](INDEX.md) · [中文研究入口](https://mianzhang.org/zh/community/) · [中文演练](https://aitoolshow.com/zh/lab/)

## Start Here

- [AI Agent Reliability Lab](https://mianzhang.org/ai-agent-reliability/) - four public routes for testing observer effects, repeat failure, action evidence, and failure memory.
- [KDD 2026 research feature](https://mianzhang.org/press/kdd-2026-two-workshop-papers.html) - two non-archival workshop papers on ReflexBench and Cognitive Immunity.
- [Open research community](https://mianzhang.org/community/) - learn, run an artifact, contribute a bounded improvement, or propose a concrete reliability problem.
- [Paper and DOI index](https://mianzhang.org/papers/) - public manuscripts, versions, records, and stated claim boundaries.

## Public Projects

| Project | Public question | First action |
| --- | --- | --- |
| [ReflexBench](https://github.com/mmjbds/reflexbench) | Does agent reasoning survive when its output changes users, evidence, incentives, or institutions? | Inspect 20 released scenarios and four observer-depth levels. |
| [WisdomBench](https://github.com/mmjbds/wisdombench) | Does feedback produce durable change, or does the system repeat the same failure? | Recompute the bundled longitudinal metrics. |
| [Proof-Carrying Action](https://github.com/mmjbds/proof-carrying-action) | What evidence must accompany a consequential AI action request? | Run the no-credit repair demo and inspect the proof schema. |
| [SOVEREIGN public interfaces](https://github.com/mmjbds/sovereign-os) | How can verified failure become a scoped, reviewable, reversible rule? | Run the deterministic failure-memory lifecycle fixture. |

## Research Archive

- [Ouroboros manuscript sources](https://github.com/mmjbds/ouroboros-papers)
- [Reflexive Intelligence paper and source](https://github.com/mmjbds/reflexive-intelligence-paper)
- [Hugging Face datasets and technical mirror](https://huggingface.co/MMJBDS)
- [Zenodo portfolio](https://zenodo.org/records/20027295)

## Contribute

Questions, safe use cases, documentation repairs, public baselines, negative results, reproducible extensions, and narrow interoperability work are welcome.

- [Join a research discussion](https://github.com/mmjbds/mianzhang.org/discussions)
- [Choose a scoped issue route](https://github.com/mmjbds/mianzhang.org/issues/new/choose)
- [Read the contribution guide](https://github.com/mmjbds/mianzhang.org/blob/main/.github/CONTRIBUTING.md)

## What is public

The public repositories expose papers, protocols, schemas, validators, small fixtures, minimal references, and documented limitations. They do not expose production orchestration, exact operational thresholds or weights, private prompts or data, customer systems, deployment automation, or unreleased research. A public benchmark result is not production safety certification.

Full boundary: [OPEN_SOURCE_BOUNDARY.md](https://github.com/mmjbds/mianzhang.org/blob/main/OPEN_SOURCE_BOUNDARY.md)

## 联系张勉

请用合成输入说明复现步骤和预期结果。研究与反例请联系 hello@mianzhang.org，业务集成请联系 hello@aitoolshow.com。
