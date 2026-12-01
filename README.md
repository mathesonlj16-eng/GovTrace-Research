# GovTrace

**AI governance research prototype for continuous policy and evidence change impact, traceable reassessment and model-risk oversight.**

GovTrace explores a practical question: when an AI system, its governing policy, its supporting evidence or its measured risk changes, how can an organization determine which prior decisions need attention without losing their history?

Built independently by Lucas Matheson. This public research showcase contains documentation, methodology and illustrative screenshots. The application source and raw research artifacts remain in a separate private repository.

## Working prototype

![GovTrace work queue with fictional reassessment tasks](screenshots/work-queue.png)

*Actual earlier prototype screenshot using fictional systems and demonstration accounts; it does not depict every current feature.*

- **Policy monitoring and impact:** opt-in monitoring of selected official Canadian federal AI governance sources, versioned policy controls, per-system applicability and targeted reassessment. Source observations are not automatic legal interpretations or policy publication.
- **Evidence lifecycle:** immutable evidence revisions and explicit system/control bindings, scoped impact previews, reviewer-confirmed compatibility, withdrawal, assessment currency and controlled retention/disposition.
- **Human oversight:** role-separated review, batched reassessment, historical decisions, and defined production-entry and research authorization holds.
- **Model-risk monitoring:** native evaluation of version-bound model outputs, drift, calibration, coverage, missingness and configured thresholds; scheduled MLflow collection and recovery.
- **Operational telemetry:** opt-in windowed collection, durable acknowledgments and retries, monitoring health and alerts, controlled local retention and bounded deterministic checks of structured generated responses.

[Screenshot gallery](docs/gallery.md) · [Architecture](docs/architecture.md) · [Research findings](docs/research.md) · [Methodology](docs/methodology.md) · [Demonstration](docs/demo.md) · [Current capability and evidence status](docs/status.md)

### More views from the fictional demonstration

| Assessment and review | Risk measures |
| --- | --- |
| [![Reviewer decision](screenshots/reviewer-decision.png)](docs/gallery.md#3-evidence-backed-assessment-and-reviewer-decision) | [![Risk measures](screenshots/risk-measures.png)](docs/gallery.md#4-risk-measures-and-thresholds) |

[See the full visual walkthrough, including policy impact and French localization](docs/gallery.md). These images predate the latest integrated release.

## Selected research results

| Developer-run experiment | Recorded result |
| --- | --- |
| 2023–2025 DADM amendment replay | 386/386 expected per-system changes across 14 fictional systems |
| 2021–2023 DADM amendment replay | 218/218 across 15 fictional systems |
| Matched formula-table comparison | Both arms: 100/100 impact flags and reasons; 2,122 true positives; zero false positives or false negatives |
| Shared policy/evidence reassessment | 11 expected review targets; tested portfolios of 10, 100 and 1,000 systems |
| Scheduled actual-model risk measurement | Normal 866/900 correct; blank-input 92/900; breach and recovery recorded |
| Native confidence/drift evaluation | Independent Python values matched native calculations to nine decimals on tested digits cohorts |
| Local generated-output experiments | Simple 100/100 versus harder 68/100 strict correctness; native replay recorded breach and recovery |

These are distinct, bounded developer-run experiments, not a single accuracy or performance claim. The matched formula comparator tied GovTrace on the scored outcomes and was faster in the measured computation-only workload. The original keys were developer-authored; the native competitor pilots and model experiments were not independent human trials. See [research notes](docs/research.md) for details and negative findings.

## What I built

TypeScript · React · Express/Node.js · PostgreSQL · Python · SQLite · MLflow · Docker Compose · Playwright

```mermaid
flowchart TD
    P[Policy versions and source observations] --> A[Impact and assessment engine]
    S[Registered AI systems and model versions] --> A
    E[Evidence revisions and bindings] --> A
    T[Instrumented model output windows] --> M[Native risk evaluation]
    M --> A
    A --> Q[Targeted reassessment queue]
    Q --> H[Human review and authorization]
    A --> R[Historical assessments and audit records]
    H --> R
```

The deterministic assessment engine assists review; it does not autonomously decide legal compliance. The English/French interface is not independently translation-validated.

## Project status — December 1, 2026

The consolidated telemetry and deterministic generated-output release is merged into the private application main branch. A separate draft extends it with semantic evidence review, corrections, governed telemetry archival and optional active-spool encryption. Both recorded candidate heads passed hosted checks; the draft remains unmerged, and the release hold and independent acceptance gates remain in place. Appendix C monitoring is experimental and default-off; federal policy drafts remain unpublished.

No production deployment, independent legal certification, independent bilingual acceptance, completed sustained-operation result or general commercial superiority is claimed. See the [status matrix](docs/status.md) for precise boundaries.

## Reproducing the results

The implementation, raw replay artifacts and private validation records are not distributed here. The [methodology](docs/methodology.md) explains the designs and limitations, but these results cannot be independently reproduced from this showcase alone.

## Author

Lucas Matheson — Computer Science and Data Analytics

[GitHub profile](https://github.com/mathesonlj16-eng)
