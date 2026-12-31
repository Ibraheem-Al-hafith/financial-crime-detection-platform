# Project Charter

## Working title

Financial Crime Detection Platform

## Purpose

Build a compact, production-oriented prototype that demonstrates how financial transaction events can be processed and assessed for potentially suspicious activity, with clear detection signals, evaluation, and operational observability.

The project should demonstrate both ML knowledge and software/ML engineering judgment. It is a portfolio and learning project, not a certified banking system.

## Initial use case

Provisional first use case: AML transaction monitoring.

The system will process synthetic or appropriately licensed transaction data/events and produce explainable alerts or risk signals for investigation.

This choice is provisional because a bank team lead may provide a more specific use case and requirements. Those materials, where authorized for use, should be reviewed before finalizing scope.

## Users and workflow

> To define on Day 1: who reviews alerts, what goes in, what comes out, and what the reviewer does next.

## Objectives

1. Understand the financial-crime problem and its terminology.
2. Define a clear, testable use case.
3. Build a reliable transaction/event processing foundation.
4. Compare rules, supervised ML, anomaly detection, and their combinations.
5. Preserve explainable signals and traceability.
6. Evaluate detection quality and operational behavior.
7. Demonstrate the system with reproducible documentation and a concise demo.

## Boundaries

The prototype does not claim to:
- Replace human investigation or regulatory judgment.
- Confirm that a person or transaction is criminal.
- Represent real bank performance based on synthetic data.
- Implement every AML/compliance workflow.
- Meet production banking security or regulatory certification requirements.

KYC, CDD, EDD, sanctions screening, and regulatory reporting are learning context unless a specific requirement justifies implementation.

## Constraints

- Approximately 14 days of focused work.
- Solo development with AI assistance and independent review.
- Limited compute, connectivity, and infrastructure budget.
- Use open or synthetic data with checked licensing.
- Keep implementation scope small enough to finish and demonstrate.

## Success criteria

The project is successful when:
- The use case, assumptions, and requirements are documented.
- Data provenance, labels, and limitations are understood.
- A reproducible pipeline processes the selected data.
- The detection approaches are evaluated on one shared temporal split.
- An event flows end to end: stream, detection, alert, case, feedback.
- Alerts/signals can be inspected and traced to their inputs and versions.
- Tests cover important shared/system behavior.
- Latency, throughput, and recovery are measured with stated conditions.
- Documentation and demo accurately describe what exists and what remains out of scope.
