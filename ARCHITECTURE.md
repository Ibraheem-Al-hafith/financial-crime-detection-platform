# Architecture

> Initial design notes. This document must describe the architecture that is actually implemented; update it as decisions are made.

## Design direction

Start with a modular, testable application. Prefer a modular monolith until a real requirement justifies separate services.

Potential logical stages:

1. Transaction/event ingestion
2. Schema validation and normalization
3. Feature generation
4. Detection signals (rules and/or models)
5. Decision/risk policy
6. Alert persistence and inspection
7. Monitoring and operational telemetry

These are logical responsibilities, not a mandate to create seven services.

## Separation of concerns

Shared platform responsibilities may include event contracts, ingestion, validation, persistence, traceability, APIs, and observability.

Use-case-specific responsibilities include typology definitions, features, rules, models, thresholds, and alert policies. Do not hide all signals behind one opaque score if separate signals can be preserved and inspected.

## Data and event considerations

Record decisions about:
- Event identifiers and idempotency keys.
- Event time versus processing time.
- Duplicate and out-of-order events.
- Late-arriving data and corrections.
- Schema evolution and validation.
- Point-in-time feature availability.
- Reprocessing and recovery.

Do not claim exactly-once processing without demonstrating the complete behavior.

## Deployment

Choose local execution, containers, databases, and message brokers according to demonstrated requirements and available resources. Document external dependencies and resource costs.

## Architecture decisions

Record significant choices in `docs/decisions/` using short ADRs. Each decision should include context, options, decision, consequences, and evidence. Avoid documenting every minor implementation detail as an ADR.
