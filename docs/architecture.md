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

A reviewer decision is separate from an engine finding. Previous decisions remain historical; a new policy, applicable evidence or measured breach can require new work. A source observation alone does not change an active policy version.

## Draft architecture extension (not merged)

The separately qualified draft adds pinned semantic evaluation and selected evidence disclosure, reviewer correction history, native reassessment, retention-bound reviewer access, archive rotation/compaction and optional active-spool encryption. It is not the main-branch architecture or a production security guarantee. The draft uses synthetic acceptance fixtures, and human bilingual acceptance remains pending.

The [status matrix](status.md) records implementation state and limitations. No proprietary code, internal security configuration or deployment credentials are included.
