# Assumptions and Open Questions

Keep assumptions separate from confirmed requirements. Add evidence and update status when an assumption is confirmed, rejected, or superseded.

| ID | Assumption / question | Why it matters | Status |
|---|---|---|---|
| A-01 | AML transaction monitoring is the first use case. | Determines domain, data, labels, and evaluation. | Provisional |
| A-02 | Synthetic or open data can support a meaningful prototype. | Determines dataset and claims that can be made. | To verify |
| A-03 | A batch-first implementation may be sufficient before streaming. | Prevents unnecessary infrastructure. | To assess |
| A-04 | Transaction-level labels may not be available or may not represent the true detection target. | Changes evaluation design. | To investigate |
| A-05 | Temporal or graph features may be useful for AML patterns. | Affects feature engineering and compute. | To test |
| A-06 | The bank team may have a more specific AML or fraud use case. | Could change the project scope and requirements. | Awaiting clarification |

## Questions to resolve

- What exact problem does the intended user need to solve?
- What is the detection unit?
- What data, labels, and feedback are available?
- What makes an alert useful to an investigator?
- What latency and throughput are actually required?
- What security, privacy, and integration boundaries apply?
- Which assumptions can be tested with the selected synthetic dataset?
