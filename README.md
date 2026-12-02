# GovTrace

**Continuous AI governance — from policy, evidence and model-risk changes to targeted reassessment and traceable human decisions.**

GovTrace is an independently developed full-stack AI governance research prototype. It connects policy, evidence, organizational obligations, system ownership and measured model risks to the approvals that rely on them, so changes can trigger targeted reassessment without erasing earlier decisions.

[Visual walkthrough](docs/gallery.md) · [Architecture](docs/architecture.md) · [Research results](docs/research.md) · [Methodology](docs/methodology.md) · [Implementation status](docs/status.md)

## The problem

An AI system can be approved today and require a new review tomorrow. A policy amendment may introduce a new obligation; a shared evidence document may change; a model may deteriorate after evaluation. Static compliance registers and isolated model dashboards do not, by themselves, connect these events to the decisions that depend on them.

GovTrace brings these dependencies into one review workflow: **identify the change, determine its affected scope, route reassessment work, and preserve the original decision history.** It supports human oversight rather than making autonomous legal determinations.

## Working software

<a href="docs/gallery.md#governance-overview"><img src="screenshots/current/governance-overview.png" alt="GovTrace governance overview with risk, review work and federal policy sources" width="760"></a>

*Actual application capture, December 1, 2026. Fictional test portfolio; scheduled external source monitoring is disabled in this example. These captures predate the latest integrated release.*

| Workflow | What GovTrace does |
| --- | --- |
| Policy change intelligence | Compares versioned policy controls and applicability; monitors selected official Canadian federal sources when enabled and routes potential changes for review. |
| Revision-aware evidence | Records immutable evidence fingerprints and explicit control bindings; previews affected systems, tracks compatibility and flags stale assessments. |
| Targeted reassessment | Groups affected obligations into review work, records reviewer decisions separately from engine findings and retains historical assessments. |
| Model-risk oversight | Evaluates version-bound model outputs against configured drift, calibration, coverage and other risk measures; supports MLflow-based evaluation and research authorization holds. |
| Operational telemetry | Collects fixed windows with durable acknowledgments, exact retries, monitoring health, opt-in alerts, controlled retention, semantic review and encrypted archival. |
| Departmental governance | Tracks organizational obligations and system dependencies, ownership transfers, controlled records disposition and residency rules. |
| Interoperability and decision traces | Imports attributed external governance claims without treating them as native approvals; records multi-step AI decisions, tool use and actions. |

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
- **Validation and usability:** unit, native PostgreSQL/HTTP, Python and Chromium suites; migration and permission checks; English/French and responsive interfaces; controlled real-model and external-service integration tests.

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

### Selective reassessment: the central research question

Can an approval be marked for re-review when its recorded basis changes, without reopening unrelated approvals? Two developer-run, protocol-first studies compare GovTrace against modelled version-only and broad reopening rules.

| Study | Required re-reviews | GovTrace re-reviews (missed / extra) | Broad reopening rule | Reduction in re-reviews |
| --- | ---: | ---: | ---: | ---: |
| 30 fictional systems, 300 seeded changes | 916 | 975 (0 / 59) | 1,540 | 37% |
| 14 fictional systems, federal policy encodings and one real amendment | 938 | 938 (0 / 0) | 2,105 | 55% |

The second row is the corrected analysis of 298 effective changes from 300 generated events. The raw scoring reported 10 misses caused by two no-op events; a same-seed rerun established that neither changed the system's declarations. It was run on the released application plus an unmerged candidate. Both studies use developer-authored expected outcomes and modelled rules, not named competing products or measured reviewer time. See the [full study summaries and correction](docs/research.md#selective-reassessment-studies).

### Other experiments

| Experiment | Recorded developer-run result |
| --- | --- |
| Historical Canadian Directive on Automated Decision-Making amendments | 386/386 and 218/218 expected per-system changes matched across fictional portfolios of 14 and 15 systems, respectively. |
| Matched formula-table comparison | Both arms matched 100/100 impact flags and reasons; 2,122 true positives, zero false positives or false negatives. |
| Shared policy and evidence reassessment | Exact 11-review fixture; portfolio exercises at 10, 100 and 1,000 systems. |
| Actual-model risk monitoring | Normal inputs: 866/900 correct; blank inputs: 92/900. Breach and subsequent recovery recorded. |
| Native calibration and drift | Independent Python reference and native calculations matched to nine decimal places in tested digits cohorts. |
| Local generated-output evaluation | Simple protocol: 100/100 strict correctness; harder protocol: 68/100. Native replay recorded breach and recovery. |
| Two real local LLMs | Native measures matched separate recounts for all six configured criteria; both models reached 80/100 route accuracy and approval was blocked on breach. |
| Real governance interoperability | CISO Assistant v4.3.5: one audit, six requirements and one evidence record imported; replay produced zero new writes; external findings stayed unverified. |
| Database interruption remediation | Separate real-server recovery test survived five database restarts with 417 acknowledged gate decisions and none missing. |

**Software qualification:** The earlier consolidated application candidate passed both recorded hosted workflows, 375 unit, 175 native PostgreSQL/HTTP and 28 browser checks on its runtime-identical local candidate, with three integration skips. A newer unmerged December 2 candidate recorded 397 unit, 209 integration and 35 Chromium passes (two integration skips; one environment failure resolved in a focused rerun). Its hosted jobs were blocked before startup. Counts belong to different pins; they are not additive or fresh tests of public documentation.

**Comparative findings:** The formula comparator tied GovTrace on the scored outcomes and was faster in the bounded computation-only test. Native CISO Assistant lifecycle experiments also identified substantial existing capabilities and specific workflow differences. The research does not establish universal superiority or human time savings.

[Detailed results and negative findings](docs/research.md) · [Experimental methodology](docs/methodology.md) · [Qualification scope](docs/status.md)

## Development status — December 2, 2026

**Integrated private application:** policy/evidence reassessment, governed source registry and assisted interpretation, organizational obligations and records, identity and access governance, external claims and CISO Assistant integration, agent decision traces, semantic evaluation, telemetry retention and encrypted archival, and database/MLflow recovery safeguards. Appendix C remains opt-in advisory; unpublished encodings are not active. A restricted-role hosted demonstration and a separate developer-operated Canadian-host installation have been exercised with fictional data.

**Unmerged development:** the December 2 consolidated candidate adds page-cited PDF policy triage, signed workload traces, a governed inference gateway, overdue obligation/remediation escalation, demo improvements and accessibility/localization checks. Independent audit-integrity checkpoints and encrypted point-in-time disaster recovery are separate drafts. The latter is still being qualified. See the [implementation status](docs/status.md) for boundaries, integration ancestry and release blockers.

## Scope and limitations

GovTrace is a research prototype, not a certified production compliance service. The research uses fictional portfolios, developer-authored encodings and bounded model evaluations. A completed 48-hour experiment exposed recovery problems and observation gaps; subsequent targeted remediation is not a clean repeat of sustained operation. Independent policy interpretation, human-workflow and bilingual acceptance, and production qualification remain outstanding. Neither source monitoring nor model checks establish legal compliance or general AI safety.

This public repository is a showcase of software, architecture and research findings. Application source and raw validation artifacts remain private; the experiments cannot be independently reproduced from this repository alone.

## Author

Lucas Matheson — Computer Science and Data Analytics

[GitHub profile](https://github.com/mathesonlj16-eng)
