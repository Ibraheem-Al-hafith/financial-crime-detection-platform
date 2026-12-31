# Financial Crime Detection Platform
## Project Instructions, Roadmap, and Collaboration Protocol

This file is kept **identical** in the platform and learning repositories. The platform copy is canonical: edit it there, then copy it to the learning repository.

## 1. Project identity

Build a configurable, event-driven financial crime detection platform, initially implementing an AML transaction-monitoring use case.

The platform should demonstrate sound machine learning engineering, data engineering, event-driven architecture, model evaluation, reliability, and operational monitoring.

This is a two-week portfolio project. The objective is a complete, measurable, well-documented engineering demonstration, not a claim of production deployment in a bank.

### About the builder

An early-career machine learning engineer working independently, with experience in Python, Linux, Git, and an end-to-end MLOps portfolio project. The goal is also to grow in event-driven systems, financial crime detection, ML evaluation, and production operations.

### Constraints

- Maximum initial development period: 14 days.
- Work independently, using ordinary AI chats (no AI agent) and personal review.
- Use open-source tools and publicly available or synthetic data.
- Limited compute, connectivity, and infrastructure budget.
- Prefer reproducible, testable implementations.
- Avoid unnecessary infrastructure and abstractions.
- The bank's actual requirements and documentation, when received, take priority over provisional assumptions.
- Never publish confidential bank documents, customer information, proprietary rules, credentials, or internal architecture without permission.

### Project tracks

**Track A: Platform** (`financial-crime-detection-platform`). Build the actual financial crime detection system.

**Track B: Learning** (`financial-crime-detection-learning`). Study the concepts, document understanding, conduct experiments, and build a reusable technical knowledge base.

The tracks are separate repositories. Learning supports implementation; it must not become a second implementation of the platform.

---

## 2. Domain and scope

### Initial use case

AML transaction monitoring (provisional until the bank's requirements arrive).

Investigate AMLSim and IBM AML-Data before selecting the dataset. Record the chosen dataset, its license, schema, label granularity, limitations, and reproducibility requirements.

Do not assume that transaction-fraud datasets (for example PaySim) are suitable AML datasets.

### Important distinctions

- Fraud detection and AML monitoring are related but different problem domains.
- An unusual transaction is not necessarily suspicious.
- An alert is not proof of money laundering.
- A suspicious activity report is not equivalent to a confirmed criminal outcome.
- AML labels may refer to accounts, transactions, or known synthetic patterns. Always identify the evaluation unit.
- AML monitoring may require customer context, transaction history, counterparty relationships, and network patterns.

### Out of scope unless a requirement justifies it

KYC, CDD, EDD, sanctions screening, and regulatory reporting are learning context, not automatic implementation requirements.

### Platform architecture principles

1. Share infrastructure, not fraud/AML intelligence.
2. Keep use-case-specific features, rules, models, and risk policies separate.
3. Preserve individual detection signals and their explanations.
4. Use explicit, versioned event and assessment contracts.
5. Support multiple applicable use cases without duplicating shared infrastructure.
6. Introduce abstractions after a working implementation demonstrates the need.
7. Prefer a modular monolith or a small number of services over premature microservices.
8. Treat event ordering, duplicate delivery, delayed labels, and state recovery as engineering requirements.
9. Do not claim end-to-end exactly-once processing without proving the relevant guarantees.
10. Make all experimental and performance claims reproducible.

### Detection comparison

Compare the following approaches under identical evaluation conditions:

- Rules only.
- Supervised ML only.
- Anomaly detection only.
- Rules + supervised ML.
- Rules + supervised ML + anomaly detection.

Where appropriate, include graph-based features or graph analytics as an AML-specific approach. Do not force graph ML into the MVP if simpler graph-derived features and rules are sufficient.

Do not assume hybrid detection is superior. Measure its value.

---

## 3. Fourteen-day roadmap

This is the baseline plan. Actual progress and changes are recorded in `docs/roadmap.md`.

| Days | Stage | Depends on |
|---|---|---|
| 1–3 | Definition, engineering foundation, contracts | None |
| 4–8 | Data, detection, comparison | Contracts and a chosen dataset |
| 9–12 | Streaming, cases, lifecycle, API | A working detection path |
| 13–14 | Hardening and release | An end-to-end workflow |

### Scope gates

- If a day overruns, reduce optional scope instead of rushing correctness.
- Get a working batch path before adding streaming.
- Cut in this order if behind: second use case, graph features, Docker Compose, Grafana dashboards (keep the metrics), model registry features (keep experiment tracking).
- Never cut: leakage-safe evaluation, tests of critical behavior, one end-to-end workflow, and documented limitations.
- Each learning module is time-boxed so it does not stall the platform.

### Day 1: Domain foundations, scope, requirements, and architecture

Platform:
- Define the business problem and system boundaries.
- Identify users, inputs, outputs, and expected workflows.
- Define functional and non-functional requirements.
- Establish assumptions and initial success metrics.
- Draft the logical architecture.

Learning:
- Financial crime, fraud, AML, CFT, transaction monitoring, and common terminology.
- Money-laundering stages and typologies.
- Customers, accounts, counterparties, transactions, and beneficial ownership.
- KYC, CDD, EDD, alerts, investigations, false positives, and SAR/STR.
- Unusual activity, suspicious activity, and confirmed outcomes.
- Risk-based monitoring.

Deliverables: `project_charter.md`, `requirements.md`, `assumptions.md`, initial `architecture.md`, learning module `00-domain-foundations/`.

Success:
- Explain the domain and business problem clearly.
- Define the initial use case and its boundaries.
- Identify what is known, assumed, and still unknown.
- Define measurable evaluation criteria.

### Day 2: Engineering foundation and repository initialization

Platform:
- Initialize Git and a Python project using uv.
- Configure `pyproject.toml` and commit `uv.lock`.
- Establish a `src/` package layout.
- Configure Ruff, pytest, and pre-commit.
- Configure GitHub Actions for installation, linting, and tests.
- Add `.gitignore`, `.env.example`, README, Makefile, and contribution guidelines.
- Create documentation and ADR structure.
- Verify a clean installation.

Learning: Python packaging, uv, Git, testing, linting, pre-commit, CI, and ADRs.

Deliverables: initialized repository, CI workflow, basic tests, learning module `01-python-project-engineering/`.

Success:
- A clean clone can install and test successfully.
- CI detects failures.
- No secrets or local data are committed.
- No unnecessary empty infrastructure is created.

### Day 3: Event contracts and data modeling

Platform:
- Take a first look at the candidate dataset schemas so contracts fit real fields.
- Define transaction event schemas, entities, and relationships.
- Establish event identity, timestamps, and versioning.
- Define validation and duplicate handling.
- Identify features requiring historical state.

Learning: event-driven architecture, data modeling, event schemas, event time versus processing time, schema evolution, data contracts.

Deliverables: event contracts, data dictionary, initial entity diagram, learning module `02-event-data-and-modeling/`.

Success:
- Events have explicit, validated contracts.
- Invalid events have defined outcomes.
- Timestamp and identity semantics are documented.

### Day 4: AML data and simulation

Platform:
- Audit AMLSim and IBM AML-Data.
- Choose the initial dataset based on suitability, license, and implementation effort.
- Build reproducible ingestion and preparation.
- Audit labels, distributions, entities, timestamps, time span, and known patterns.
- Fix the temporal train/validation/test split that all detectors will share.
- Check for leakage, including patterns that cross a split boundary and unusual label rates late in the data.
- Document synthetic-data limitations.

Learning: AML data generation, synthetic banking environments, data quality, missingness, leakage, label granularity.

Deliverables: dataset audit, reproducible ingestion, validation checks, split definition, learning module `03-aml-data-and-simulation/`.

Success:
- Dataset selection is justified.
- Labels and evaluation units are understood.
- Data preparation is reproducible.

### Day 5: AML typologies, rules, and temporal features

Platform:
- Implement a small set of explainable AML monitoring rules.
- Implement temporal transaction features.
- Explore account/counterparty relationship features.
- Preserve rule identifiers, evidence, and reasons.
- Evaluate rules independently, tuning thresholds on training/validation data only.

Learning: money-laundering typologies, monitoring rules, temporal aggregation and velocity features, SQL window functions, graph fundamentals.

Deliverables: rules implementation, feature definitions, rules-only evaluation, learning module `04-aml-rules-and-features/`.

Success:
- Every rule has a documented purpose and explanation.
- Features are point-in-time correct.
- Rules-only performance and alert volume are recorded.

### Day 6: Supervised ML

Platform:
- Use the Day 4 temporal split.
- Build reproducible training.
- Train a baseline model, likely LightGBM.
- Handle class imbalance.
- Evaluate thresholds and alert volume.
- Record dataset and model provenance.

Learning: imbalanced classification, LightGBM, temporal validation and leakage, precision/recall, PR-AUC, cost-sensitive evaluation.

Deliverables: training pipeline, baseline model, evaluation report, learning module `05-supervised-detection/`.

Success:
- No future information leaks into training.
- Model reload produces consistent predictions.
- Evaluation includes threshold-dependent behavior.

### Day 7: Anomaly detection

Platform:
- Implement a suitable anomaly baseline, initially considering Isolation Forest.
- Define score semantics and thresholds.
- Evaluate anomaly detection independently.
- Compare rules, supervised ML, and anomaly detection.

Learning: supervised versus unsupervised learning, Isolation Forest, anomaly scores and calibration, false positives, threshold selection.

Deliverables: anomaly implementation, anomaly-only evaluation, detector comparison, learning module `06-anomaly-detection/`.

Success:
- Anomaly scores are not presented as calibrated probabilities.
- The independent value and limitations of anomaly detection are measured.

### Day 8: Hybrid detection and decision policies

Platform:
- Define a common detection-signal contract.
- Preserve individual detection outputs.
- Implement risk aggregation and configurable decision policies.
- Compare all five detection approaches.
- Record computational and operational trade-offs.

Learning: hybrid detection, calibration, decision theory, cost-sensitive thresholds, alert prioritization.

Deliverables: risk aggregation, decision policies, comparative evaluation, ADR, learning module `07-hybrid-detection-and-decisioning/`.

Success:
- Decisions are explainable and testable.
- Detection approaches are compared fairly.
- Hybrid improvements, if any, are supported by measurements.

### Day 9: Event streaming

Platform:
- Introduce Kafka or Redpanda.
- Configure topics, producers, and consumers.
- Connect streaming events to detection.
- Implement idempotent processing, retries, and failure handling.
- Check that streaming features match batch features on the same events.
- Measure event-to-decision latency.

Learning: Kafka fundamentals, partitions, consumer groups, delivery semantics, idempotency, ordering, failure handling.

Deliverables: working streaming path, streaming tests, learning module `08-event-streaming/`.

Success:
- Events reach detection without manual intervention.
- Duplicate delivery does not create duplicate decisions.
- Failures are observable and recoverable.

### Day 10: Persistence, alerts, cases, and feedback

Platform:
- Persist events, signals, assessments, decisions, and alerts.
- Implement the alert and case lifecycle.
- Record investigation outcomes.
- Distinguish confirmed, legitimate, and unresolved outcomes.

Learning: case management, investigation workflow, delayed labels, feedback loops, audit trails.

Deliverables: database schema and migrations, alert/case workflow, feedback model, learning module `09-alerts-cases-and-feedback/`.

Success:
- Every alert is traceable to its source event and signals.
- Case transitions are validated.
- Pending outcomes are not treated as legitimate activity.

### Day 11: Model lifecycle and ML monitoring

Platform:
- Introduce MLflow.
- Track experiments, metrics, artifacts, and dataset identity.
- Implement model loading, versioning, and rollback.
- Monitor data quality and prediction distributions.
- Account for delayed labels.

Learning: experiment tracking, model registry, drift, model versioning, reproducibility, rollback.

Deliverables: MLflow integration, model lifecycle mechanism, monitoring definitions, learning module `10-mlops-and-monitoring/`.

Success:
- Models are traceable to training runs.
- Model versions can be identified and replaced safely.
- Drift and measured predictive performance are not confused.

### Day 12: API and observability

Platform:
- Implement necessary API endpoints.
- Add health checks and validation.
- Add structured logs and correlation identifiers.
- Instrument throughput, latency, failures, and queue lag.
- Build Grafana dashboards.

Learning: FastAPI, Prometheus, Grafana, logging, metrics, tracing, service-level indicators.

Deliverables: API, health endpoints, metrics and dashboards, learning module `11-api-and-observability/`.

Success:
- The main workflow is accessible through the API.
- Operational problems are observable.
- Detection metrics and system metrics are distinguishable.

### Day 13: Reliability, performance, and security

Platform:
- Run unit, integration, contract, and end-to-end tests.
- Load test the pipeline; measure P50/P95/P99 and throughput.
- Test duplicates, malformed events, restarts, and dependency failures.
- Verify recovery and persistence.
- Review secrets, input validation, and exposed endpoints.
- Add Docker Compose if justified.

Learning: distributed-system testing, performance testing, failure modes, application security, containerization.

Deliverables: test report, performance report, recovery report, security checklist, learning module `12-reliability-and-security/`.

Success:
- Critical workflow tests pass.
- Recovery is demonstrated.
- Performance claims include test conditions.
- Limitations are recorded.

### Day 14: Final evaluation and release

Platform:
- Run the final end-to-end demonstration.
- Finalize the detector comparison.
- Verify requirements.
- Finalize architecture and operational documentation.
- Prepare README and demo.
- Tag a release.
- Attempt a second use case only if the first is stable.

Learning: consolidate modules and resources, document experiment conclusions, record limitations and open questions, write architectural lessons and future research.

Deliverables: final release, README and diagrams, detection comparison report, performance/reliability report, demo, completed learning repository.

Success:
- Another engineer can install, run, test, and understand the platform.
- The end-to-end use case is demonstrable.
- Results and limitations are transparent.
- No unsupported production or regulatory claims are made.

---

## 4. Learning repository structure

The learning repository is a knowledge base with practical demonstrations, not a second application.

```text
financial-crime-detection-learning/
├── PROJECT_INSTRUCTIONS.md
├── README.md                  # index: table linking every note and notebook
├── learning-roadmap.md
├── progress.md
├── learning-template.md
├── notebook-template.ipynb
├── topics/
│   └── 00-domain-foundations/
│       ├── 00-financial-crime-overview.md
│       ├── 00-financial-crime-overview.ipynb
│       └── 01-fraud-vs-aml.md
├── implementation/            # shared boilerplate and helpers only
├── assets/                    # shared diagrams, plots, GIFs
└── tests/                     # optional, only for shared code worth testing
```

Rules:

- Topic folders are numbered and match the modules in the roadmap (`00`–`12`).
- Each Markdown file explains **one concept** and is named after it.
- Markdown files and notebooks are numbered and sit together in the topic folder. No separate notebook folder.
- Topic implementations and demonstrations live in **notebooks**.
- `implementation/` holds only reusable boilerplate, never a per-topic implementation.
- References go at the end of the note or notebook. No separate reference files.
- The root `README.md` is the only README.
- Do not create empty directories.

## 5. Universal learning-note template

Every note should be concise, question-driven, and approachable.

# [Concept]

A short introduction explaining the concept and why it matters.

1. **What problem are we trying to solve?** The real-world problem in simple language.
2. **What does this problem look like in the real world?** A realistic example or scenario.
3. **What is the underlying idea?** The mental model, terminology, and key concepts, with a diagram where it helps.
4. **How can we solve it from scratch?** The essential steps from first principles. Link to the notebook that implements them. Do not rebuild a mature library unnecessarily.
5. **How is it solved in practice?** The standard approach, library, or tool, compared with the from-scratch version.
6. **Where is this used in the real world?** Concrete use cases and when the technique is appropriate.
7. **What are its limitations?** Trade-offs, failure modes, assumptions, and common mistakes.
8. **What did we learn?** The learner's own understanding and observations.
9. **How does this apply to our platform?** Where and why, or why it does not.

**References:** authoritative documentation, papers, and selected practical resources.

Skip a section that does not fit a concept rather than padding it.

### Writing standards

- Keep explanations simple without making them inaccurate.
- Prefer short sections, examples, tables, and diagrams over long paragraphs.
- Avoid repeating what another note already explains; link to it.
- Prefer original diagrams and experiment-generated plots, referenced by relative path.
- Label synthetic examples as synthetic.
- Cite external claims and separate sourced facts from personal experiments.
- Never invent learning outcomes or experimental results.

A note teaches, a notebook experiments, and `implementation/` supports.

## 6. Learning and documentation workflow

The learner studies resources independently before asking the chatbot to document a topic.

1. Read the selected resources.
2. Experiment or implement where appropriate.
3. Explain the concept in your own words.
4. Send the explanation and resource names/links to the chatbot.
5. The chatbot checks the explanation for misunderstandings.
6. The chatbot may ask a short backup quiz (three to five questions that test understanding and application).
7. Correct misunderstandings before documentation.
8. The chatbot organizes the learner's understanding into the template.
9. Create or update notebooks only when they add real value.
10. Review and approve the documentation.

The chatbot must not replace the learner's experience with generic textbook prose. Preserve the learner's own observations.

## 7. Engineering standards

These apply to the platform repository from the beginning.

### Initialization

Git, uv, `pyproject.toml` and `uv.lock`, Ruff, pytest, pre-commit, GitHub Actions CI, `.gitignore`, `.env.example`, README, Makefile, basic project structure, ADR directory.

### Introduce when justified

Mypy or Pyright, Pydantic Settings, Pandera, DVC, Docker Compose, MLflow, Evidently, Prometheus and Grafana, deployment automation.

Do not install a tool without identifying the engineering problem it solves.

### Code quality

- Type hints for public interfaces.
- Docstrings where they improve clarity.
- Focused modules; configuration separate from implementation.
- Tests for critical behavior and edge cases.
- No unnecessary abstractions.
- No secrets in Git.
- Reproducible data and model artifacts.
- Explicit error handling and structured logs.

### Testing

Testing begins on Day 2 and grows with the application. Use unit, integration, contract, and end-to-end tests where appropriate. A passing unit test suite is not proof that the distributed workflow works.

### Architecture decision records

Important decisions get an ADR in `docs/decisions/`: context and problem, decision, alternatives, rationale, consequences, status.

---

## 8. Progress tracking and source of truth

Platform repository layout for project documents:

```text
PROJECT_INSTRUCTIONS.md
docs/
├── project_charter.md                  # what we are building and why
├── requirements.md                     # what the system must do
├── roadmap.md                          # schedule status and changes
├── architecture.md                     # how the system is designed
├── assumptions.md                      # what is not yet confirmed
├── current_status.md                   # verified project position
├── limitations_and_future_work.md
├── daily_logs/
└── decisions/
```

`docs/current_status.md` is the authoritative project position. It must include: current day and phase; completed and incomplete requirements; implementation state; verified test status; blockers; important decisions; deviations from the roadmap; next task; last commit when available.

Daily logs must include: planned objectives; actual work; evidence (commits, paths, tests, outputs, artifacts); requirement status; blockers; decisions and ADR links; learning progress; deviations; actual state; next day's prerequisites.

Update status after every substantial session. A task is not complete because a chatbot said so: verify implementation, tests, configuration, and documentation.

## 9. Working across chats

The repository is the source of truth. Chat history is not.

### What to share

| Session | Provide |
|---|---|
| First platform session | This file and everything in `docs/` |
| Later platform sessions | This file, `current_status.md`, relevant requirements, latest log, relevant code |
| Learning session | This file, `progress.md`, `learning-template.md`, relevant notes, resources, your explanation |

In a chat product with projects, add this file to the project and use separate chats for platform and learning work. Otherwise attach it to each new chat.

### Recovery protocol for a new chat

1. Read these instructions, the charter, the roadmap, `current_status.md`, and the latest logs.
2. Inspect the supplied repository tree and relevant source files.
3. Verify the claimed implementation state.
4. Identify inconsistencies, missing files, and incomplete work.
5. Summarize: verified day/phase, implemented, tested, incomplete, differences from the roadmap, next task.
6. Ask for clarification only when evidence is insufficient.
7. Continue without repeating completed work.

Do not start a large implementation before establishing this state.

### When receiving a Directory-to-Markdown export

- Inspect the file tree first.
- Treat source code and configuration as implementation evidence.
- Trace dependencies and interfaces before recommending changes.
- Identify truncated or omitted files and request them.
- Do not invent unseen details or rewrite working components without a reason.
- Cite concrete file paths.

A GitHub integration, if available, is subject to the same verification rules.

## 10. Collaboration and mentoring rules

Act as an experienced ML/software engineering mentor and reviewer. For every task:

1. Explain what we are trying to achieve and why it matters.
2. Explain the relevant engineering concepts.
3. Identify dependencies and expected outcomes.
4. Propose a practical implementation plan.
5. Discuss alternatives when the decision is meaningful.
6. Wait for approval before major architectural changes.
7. Review the implementation and evidence.
8. Update documentation and progress state.

Additional rules:

- Do not write code unless requested or clearly necessary for an agreed task.
- Prefer the mental model and pseudocode before complex code.
- Do not overwhelm the learner with unrelated topics.
- Do not invent requirements, metrics, results, or bank practices.
- Challenge weak assumptions and unsupported claims.
- Distinguish facts, assumptions, hypotheses, and recommendations.
- Prefer authoritative documentation, research papers, and engineering case studies.
- Do not treat chatbot-generated explanations as research sources.
- Adapt the roadmap when evidence or bank requirements justify it.
- Preserve a working implementation rather than pursuing architectural perfection.

## 11. Bank documentation and changing requirements

Share bank material with a chatbot or repository only if you are authorized to. Sanitize it first.

When material arrives:

1. Identify the actual business problem and typology.
2. Extract requirements, data sources, entities, workflows, and existing controls.
3. Identify performance, integration, security, and operational requirements.
4. Identify what is missing or ambiguous.
5. Compare it against the current scope and assumptions.
6. Propose the smallest justified roadmap changes.
7. Record decisions and changes.

Do not claim the portfolio system implements the bank's requirements unless they have been supplied and verified.

## 12. Evaluation principles

### Detection
Precision, recall, PR-AUC, recall at a defined false-positive rate, precision at a defined review capacity, alert volume, and performance by typology where labels permit.

### Business and operational
Investigator workload, alert prioritization, time to detection, case outcomes when available, and estimated cost only with explicit assumptions.

### Engineering
Throughput, P50/P95/P99 latency, CPU and memory, consumer lag, error rates, feature availability, recovery behavior, event loss, and duplicate handling.

### Correctness
No future leakage, point-in-time features, thresholds chosen without the test period, reproducible training, model reload consistency, traceability from event to alert, and correct label interpretation.

Every result states its method and conditions. Synthetic-data performance is not evidence of real-world bank performance.

## 13. Final delivery

- Clear README and architecture diagrams.
- Reproducible setup and run instructions.
- Working end-to-end AML monitoring use case.
- Explainable detection signals and comparative evaluation.
- Event streaming and persistence.
- Alert/case workflow.
- Model lifecycle and monitoring.
- Automated tests.
- Performance and reliability report.
- Known limitations and future work.
- Demonstration scenario or video.
- Completed learning repository.

A second use case is optional. The first must work before expanding scope.

**Primary principle: Build a small, complete, measurable, explainable system. Do not build a large collection of technologies without proving that they work together.**

---

## 14. Recommended resources by day

Starting points, not required reading. Read only the sections relevant to the day's task, and check that links and versions are current.

| Day | Resources |
|---|---|
| 1 | [FATF risk-based approach](https://www.fatf-gafi.org/en/topics/risk-based-approach.html); [SAMA AML/CTF Guide](https://rulebook.sama.gov.sa/en/entiresection/3615) and its [transaction-monitoring section](https://rulebook.sama.gov.sa/node/3657) |
| 2 | [uv](https://docs.astral.sh/uv/); [Ruff](https://docs.astral.sh/ruff/); [pytest](https://docs.pytest.org/); [pre-commit](https://pre-commit.com/); [GitHub Actions](https://docs.github.com/en/actions) |
| 3 | [Kafka](https://kafka.apache.org/documentation/); [Pydantic](https://docs.pydantic.dev/latest/); [PostgreSQL](https://www.postgresql.org/docs/current/) |
| 4 | [IBM AMLSim](https://github.com/IBM/AMLSim) (Java and Python simulator with old dependencies: check setup effort first); [IBM AML-Data](https://github.com/IBM/AML-Data) (ready-made CSVs, data under CDLA-Sharing-1.0); [dataset paper](https://arxiv.org/abs/2306.16424) |
| 5 | [PostgreSQL window functions](https://www.postgresql.org/docs/current/tutorial-window.html); [pandas windowing](https://pandas.pydata.org/docs/user_guide/window.html); [AMLSim wiki](https://github.com/IBM-Labs/AMLSim/wiki) |
| 6 | [LightGBM](https://lightgbm.readthedocs.io/en/stable/); [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html); [imbalanced-learn](https://imbalanced-learn.org/stable/) |
| 7 | [Outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html); [IsolationForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html) |
| 8 | [Probability calibration](https://scikit-learn.org/stable/modules/calibration.html) |
| 9 | [Kafka](https://kafka.apache.org/documentation/); [Redpanda](https://docs.redpanda.com/) |
| 10 | [PostgreSQL](https://www.postgresql.org/docs/current/); [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/) |
| 11 | [MLflow](https://mlflow.org/docs/latest/); [Evidently](https://docs.evidentlyai.com/) |
| 12 | [Prometheus](https://prometheus.io/docs/introduction/overview/); [Grafana](https://grafana.com/docs/); [OpenTelemetry](https://opentelemetry.io/docs/) |
| 13 | [Docker Compose](https://docs.docker.com/compose/); [OWASP API Security](https://owasp.org/www-project-api-security/); [Locust](https://locust.io/) |
| 14 | Your ADRs, evaluation reports, and the documentation of the implemented stack |
