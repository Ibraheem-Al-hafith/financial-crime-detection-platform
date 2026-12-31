# Requirements

> Status: provisional. Confirm and revise after Day 1 analysis and when authorized external requirements become available.

## Functional requirements

| ID | Requirement | Initial acceptance evidence | Status |
|---|---|---|---|
| FR-01 | Ingest the selected transaction dataset or event stream. | Reproducible ingestion with documented schema and validation. | Proposed |
| FR-02 | Validate transaction/event records. | Invalid records are handled explicitly and observable. | Proposed |
| FR-03 | Handle duplicate events safely where applicable. | Demonstrated idempotency behavior and tests. | Proposed |
| FR-04 | Generate transaction/account features needed by the selected use case. | Feature definitions and point-in-time correctness documented. | Proposed |
| FR-05 | Produce one or more detection signals. | A documented baseline produces reproducible outputs. | Proposed |
| FR-06 | Generate reviewable alerts or risk outputs. | Output includes identifiers, time, signal, and relevant explanation. | Proposed |
| FR-07 | Support evaluation of detection quality. | Reproducible evaluation with clearly defined unit and split. | Proposed |
| FR-08 | Expose system health and relevant operational metrics. | Health and metrics endpoints. | Proposed |
| FR-09 | Process transaction events from a stream. | Events reach a decision without manual steps; duplicates create no second decision. | Proposed |
| FR-10 | Persist events, signals, decisions, and alerts. | Every alert traces to its source event and signals. | Proposed |
| FR-11 | Manage alert/case states and investigation outcomes. | Invalid transitions rejected; unresolved is never treated as legitimate. | Proposed |
| FR-12 | Version models and support rollback. | Each score traces to a model version and training run. | Proposed |

## Non-functional requirements

| ID | Requirement | Initial acceptance evidence |
|---|---|---|
| NFR-01 | Reproducibility | Pinned dependencies/configuration and repeatable run instructions. |
| NFR-02 | Data integrity | Schema validation and documented handling of malformed/duplicate records. |
| NFR-03 | Traceability | Outputs can be related to input data, feature version, model/rule version, and configuration where applicable. |
| NFR-04 | Maintainability | Clear module boundaries, configuration, documentation, and automated checks. |
| NFR-05 | Observability | Relevant logs and metrics for implemented components. |
| NFR-06 | Resource awareness | Architecture can run on available hardware or clearly states external requirements. |
| NFR-07 | Security hygiene | No committed credentials or sensitive data; configuration via environment where appropriate. |

## Evaluation requirements

- Define whether evaluation is transaction-, account-, customer-, or pattern-level.
- Use a split that reflects the data generation and time semantics; avoid leakage.
- Report class balance and relevant baselines.
- Include precision/recall and PR-AUC where appropriate.
- Consider operational metrics such as alert volume, recall at review capacity, or recall at a fixed false-positive rate.
- Report per-typology results when labels support it.
- Distinguish synthetic benchmark performance from real-world effectiveness.

## Open questions

1. What exact financial-crime use case is most relevant?
2. What is the unit of detection and review?
3. What data and labels are available and licensed for use?
4. Are there latency, throughput, or integration constraints?
5. What does an alert need to contain?
6. What latency and throughput targets should the streaming path meet?
7. What human review/feedback workflow is in scope?

Do not treat an open question as a confirmed requirement.
