# GovTrace

**Continuous AI governance — from policy, evidence and model-risk changes to targeted reassessment and traceable human decisions.**

GovTrace is an independently developed full-stack AI governance research prototype. It helps organizations identify which registered AI systems and prior assessments need to be revisited when governing requirements, supporting evidence or measured risks change.

[Visual walkthrough](docs/gallery.md) · [Architecture](docs/architecture.md) · [Research results](docs/research.md) · [Methodology](docs/methodology.md) · [Implementation status](docs/status.md)

## The problem

An AI system can be approved today and require a new review tomorrow. A policy amendment may introduce a new obligation; a shared evidence document may change; a model may deteriorate after evaluation. Static compliance registers and isolated model dashboards do not, by themselves, connect these events to the decisions that depend on them.

GovTrace brings these dependencies into one review workflow: **identify the change, determine its affected scope, route reassessment work, and preserve the original decision history.** It supports human oversight rather than making autonomous legal determinations.

## Working software

<a href="docs/gallery.md#governance-overview"><img src="screenshots/current/governance-overview.png" alt="GovTrace governance overview with risk, review work and federal policy sources" width="760"></a>

*Actual application capture, December 1, 2026. Fictional test portfolio; scheduled external source monitoring is disabled in this example.*

| Workflow | What GovTrace does |
| --- | --- |
| Policy change intelligence | Compares versioned policy controls and applicability; monitors selected official Canadian federal sources when enabled and routes potential changes for review. |
| Revision-aware evidence | Records immutable evidence fingerprints and explicit control bindings; previews affected systems, tracks compatibility and flags stale assessments. |
| Targeted reassessment | Groups affected obligations into review work, records reviewer decisions separately from engine findings and retains historical assessments. |
| Model-risk oversight | Evaluates version-bound model outputs against configured drift, calibration, coverage and other risk measures; supports MLflow-based evaluation and research authorization holds. |
| Operational telemetry | Collects fixed windows with durable acknowledgments, exact retries, monitoring health, opt-in alerts and controlled retention. Includes bounded deterministic checks of structured generated outputs. |

### See the workflow in action

| Evidence revision impact | Targeted reassessment |
| :--- | :--- |
| [<img src="screenshots/current/evidence-impact-preview.png" alt="Preview of affected system and control before confirming an evidence revision" width="350">](docs/gallery.md#evidence-revision-impact) | [<img src="screenshots/current/reassessment-queue.png" alt="Reviewer queue with two reassessment tasks" width="350">](docs/gallery.md#batched-policy-reassessment) |

[Source text comparison](docs/gallery.md#policy-source-comparison) · [Risk breach and reviewer rejection](docs/gallery.md#risk-history-and-reviewer-rejection) · [French and mobile views](docs/gallery.md#shared-evidence-workspace)

The [full screenshot gallery](docs/gallery.md) documents the actual integrated application with fictional records, including historical and current captures.

## Engineering highlights

Built as an independent, end-to-end software project using **TypeScript, React, Express/Node.js, PostgreSQL, Python, SQLite, MLflow, Docker Compose and Playwright**.

- **Transactional integrity:** PostgreSQL-backed versioned records, scoped reassessment, atomic workflow transitions and rollback tests.
- **Authorization and governance:** role-separated editing and review, restricted database principals, independent disposition approval, retention and legal holds.
- **Traceability:** historical assessment inputs, policy and evidence revision provenance, audit history and explicit reviewer decisions.
- **Reliable collection:** version-bound inference windows, durable receipts, duplicate detection, retry/restart recovery and controlled telemetry disposal.
- **Validation and usability:** unit, native PostgreSQL/HTTP, Python and Chromium suites; migration and permission checks; English/French and responsive interfaces.

```mermaid
flowchart TD
    P[Policy versions and source observations] --> A[Assessment and impact engine]
    S[Registered systems and model versions] --> A
    E[Evidence revisions and bindings] --> A
    T[Model output telemetry] --> M[Native risk evaluation]
    M --> A
    A --> Q[Targeted reassessment queue]
    Q --> H[Human review and authorization]
    A --> R[Historical assessments and audit records]
    H --> R
```

[Explore the architecture](docs/architecture.md)

## Research and validation

The research investigates whether changes can be routed to the right reviews while preserving historical evidence, and whether model-risk deterioration can be measured and connected to governance decisions.

| Experiment | Recorded developer-run result |
| --- | --- |
| Historical Canadian Directive on Automated Decision-Making amendments | 386/386 and 218/218 expected per-system changes matched across fictional portfolios of 14 and 15 systems, respectively. |
| Matched formula-table comparison | Both arms matched 100/100 impact flags and reasons; 2,122 true positives, zero false positives or false negatives. |
| Shared policy and evidence reassessment | Exact 11-review fixture; portfolio exercises at 10, 100 and 1,000 systems. |
| Actual-model risk monitoring | Normal inputs: 866/900 correct; blank inputs: 92/900. Breach and subsequent recovery recorded. |
| Native calibration and drift | Independent Python reference and native calculations matched to nine decimal places in tested digits cohorts. |
| Local generated-output evaluation | Simple protocol: 100/100 strict correctness; harder protocol: 68/100. Native replay recorded breach and recovery. |

**Software qualification:** One earlier instrumented-collection candidate reported 359 unit, 148 native PostgreSQL/HTTP, 22 Chromium and 20 Python tests passed (549 total), with Appendix C opt-in acceptance separately passed. The subsequent consolidated telemetry candidate passed its recorded hosted workflow. These are separate pinned candidate results, not a fresh count for the latest application.

**Comparative findings:** The formula comparator tied GovTrace on the scored outcomes and was faster in the bounded computation-only test. Native CISO Assistant lifecycle experiments also identified substantial existing capabilities and specific workflow differences. The research does not establish universal superiority or human time savings.

[Detailed results and negative findings](docs/research.md) · [Experimental methodology](docs/methodology.md) · [Qualification scope](docs/status.md)

## Development status

As of December 1, 2026, the private application main branch includes the integrated policy and evidence workflows, native risk monitoring, operational telemetry and deterministic generated-output checks. Appendix C monitoring is experimental and default-off; draft federal policy encodings are unpublished.

A separate unmerged candidate extends this work with semantic evidence review, reviewer corrections, governed telemetry archival and optional active-spool encryption. Passing hosted checks does not remove the release hold or establish independent acceptance.

## Scope and limitations

GovTrace is a research prototype, not a certified or deployed production compliance service. The experiments use fictional portfolios, developer-authored policy encodings and bounded model evaluations. Independent qualified policy review, blinded bilingual human acceptance, a matched human-workflow study, sustained-operation evidence and production qualification remain outstanding. The English/French interface has not been independently translation-validated.

This public repository is a showcase of the software, architecture and research findings. Application source and raw validation artifacts remain private; the experiments cannot be independently reproduced from this repository alone.

## Author

Lucas Matheson — Computer Science and Data Analytics

[GitHub profile](https://github.com/mathesonlj16-eng)
