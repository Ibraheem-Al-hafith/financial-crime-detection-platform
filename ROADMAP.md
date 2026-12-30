# 14-Day Roadmap

This is a planning baseline, not a promise that every technology will be implemented. Adjust it when requirements, data, or feasibility provide evidence.

| Day | Focus | Expected outcome |
|---|---|---|
| 1 | Financial-crime foundations and project definition | Understand fraud vs AML, define use case, scope, initial requirements, assumptions, and architecture sketch. |
| 2 | Engineering foundation | Git, `uv`, project layout, configuration, formatting/linting, pytest setup, CI, and basic documentation. |
| 3 | Event and transaction data model | Define schemas, timestamps, identifiers, validation, and idempotency requirements. |
| 4 | Dataset investigation | Audit AMLSim / IBM AML-Data or alternatives; choose data based on labels, provenance, license, and feasibility. |
| 5 | AML behavior and baseline rules | Study relevant typologies; implement and evaluate a small set of defensible rules/features. |
| 6 | Supervised learning baseline | Train and evaluate a suitable model if the data labels support it; use leakage-aware splitting. |
| 7 | Anomaly detection | Explore an unsupervised baseline only if it answers a defined question. |
| 8 | Detection comparison and policy | Compare approaches; define how signals become reviewable outputs. |
| 9 | Streaming or event-processing layer | Add Kafka/Redpanda only if streaming is justified; demonstrate retries, duplicates, and lag behavior. |
| 10 | Persistence and alert workflow | Store outputs and provide a minimal way to inspect alerts/cases. |
| 11 | Model lifecycle | Add experiment/model tracking and monitoring appropriate to the implementation. |
| 12 | API and observability | Expose necessary interfaces and metrics; document operational behavior. |
| 13 | Reliability and validation | Test important failure paths, recovery, performance, and security hygiene. |
| 14 | Final evaluation and delivery | Finalize docs, reproducible demo, limitations, and release. |

## Scope gates

- Do not add a component solely because it appears in this table.
- If a prior day takes longer, reduce optional scope rather than rushing core correctness.
- Prefer a working batch pipeline over an incomplete streaming architecture.
- A second use case is optional and should only be attempted if the first is stable.
- Graph features, anomaly detection, Kafka, model monitoring, and dashboards must each have a clear purpose and acceptance criterion.

## Dataset candidates

Investigate AMLSim and IBM AML-Data as candidates, not automatic choices. Verify current setup instructions, data schema, label meaning, license, and compatibility before adoption. Do not treat PaySim or another fraud dataset as AML ground truth.
