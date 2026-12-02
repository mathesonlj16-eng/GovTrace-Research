# Architecture overview

GovTrace is a full-stack TypeScript research prototype: React, Express/Node.js and PostgreSQL, with opt-in Python/SQLite telemetry and an MLflow research-model integration. Docker Compose supports local evaluation; Playwright exercises browser workflows.

| Component | Role |
| --- | --- |
| System/model registry | Registered systems, declared use cases and version-bound research model identities |
| Policy registry and source monitoring | Versioned controls, applicability declarations, official-source observations and reviewer review signals |
| Assessment/impact engine | Deterministic evaluation and per-system policy-change comparison |
| Evidence lifecycle | Immutable artifact revisions, explicit bindings, withdrawal, impact previews, compatibility review and historical provenance |
| Assessment currency and queue | Scoped review tasks, batched confirmation and stale assessment advisories |
| Reviewer authorization | Independent role separation, decisions, reassessment and defined authorization holds |
| Native risk evaluator | Configured drift, calibration, coverage, missingness, risk thresholds and structured output checks |
| Telemetry collector | Opt-in version-bound fixed windows, exact retries and dual acknowledgment before disposal |
| Monitoring and retention | Health status, opt-in notifications, controlled local retention, historical records and authorized disposition |
| Organizational governance | Departmental obligation versions, review decisions, ownership and system dependencies |
| Identity, residency and records | Scoped credentials, OIDC, restricted database roles, declared-location enforcement, retention and controlled disposition |
| Interoperability | Attributed external claims, CISO Assistant connector, record/change feed and OSCAL metadata subset |
| Decision tracing | Multi-step agent decisions, tool/action and incident history |
| Semantic evaluation and archival | Pinned semantic measures, bounded reviewer disclosure, immutable corrections, encrypted receipt archives and optional spool encryption |

A reviewer decision is separate from an engine finding. Previous decisions remain historical; a new policy, applicable evidence or measured breach can require new work. A source observation alone does not change an active policy version.

## Development extensions (not merged)

The December 2 candidate adds page-cited PDF source processing, signed workload traces and a governed inference gateway that checks authorization before provider calls and before returning results. Separate drafts add an independently operated signed audit checkpoint/anchor and encrypted PostgreSQL backup/WAL point-in-time recovery. These are separate qualification scopes; the inference gateway does not control direct provider access and the recovery draft has no established RPO/RTO yet.

The [status matrix](status.md) records implementation state and limitations. No proprietary code, internal security configuration or deployment credentials are included.
