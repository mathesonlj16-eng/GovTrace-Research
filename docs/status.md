# Capability and evidence status

Snapshot: December 2, 2026. Documentation synthesis of private branch metadata, study reports and qualification records; not a fresh runtime test, security audit or deployment verification. Earlier results retain their original scope.

## Integrated private application

| Area | Implemented scope | Boundary |
| --- | --- | --- |
| Policy lifecycle | Versioned controls, governed source registration and approval, bounded source monitoring, assisted interpretation and reviewer publication; advanced bilingual interpretation and portfolio impact review | Rule-assisted interpretation is not legal advice; source change does not automatically publish policy |
| Appendix C and framework extensibility | Experimental table advisory, conditional applicability, framework add/assess/revise/retire workflow | Appendix C default-off; draft encodings unpublished; NIST example only five items |
| Evidence and assessments | Immutable evidence revisions and explicit bindings, compatibility review, currency, reassessment batching, separate reviewer effective findings and historical decisions | Fingerprints are not proof of evidence truth; previews advisory |
| Organizational governance | Versioned departmental obligations, reviewer findings, system dependencies, ownership transfer, retention, holds and controlled disposition | Single-organization scope; no general legal or records certification |
| Identity and access | Account lifecycle, role-separated workflows, scoped credentials, OIDC sign-in and idle limits, restricted database principals | Independent identity-provider/security review outstanding |
| Residency and retention | Administrator-defined declared locations and enforcement, restricted-role installs, controlled disposition and historical receipts | Physical location relies on operator/provider evidence; not physical erasure |
| Interoperability | Attributed external claims, OSCAL metadata subset, outbound record/change feed, one-way CISO Assistant v4.3.5 import | External claims do not become native approvals; not full OSCAL or enterprise interoperability |
| Decision traces | Multi-step decisions, tool calls, action/incident history and review-linked provenance | Signed workload authentication and gateway enforcement are newer drafts |
| Model and risk lifecycle | Native drift, calibration, coverage, fairness-gap and other measures; governed threshold changes, retirement and exception revocation; MLflow research gate and durable alias safeguard | Declared groups/denominators and point estimates have limits; alias is not production serving enforcement |
| Telemetry and semantic review | Durable windows and acknowledgments, deterministic and pinned semantic measures, reviewer corrections, selected claim disclosure and retention-bound access | Not general factuality/safety; scripted role separation is not independent human review |
| Telemetry storage | Governed abandonment and escalation, encrypted receipt archive, index compaction/recovery, optional active-spool encryption | No guarantee of physical erasure; host volumes, backups, keys, plaintext copies and identity indexes require separate controls |
| Recovery | Permanent database client error handling, native interruption regressions, durable research-alias revocation journal | Interrupted COMMIT outcome can remain unknown; no general automatic disaster recovery or continuous-uptime claim |

The December 1 consolidated application incorporated the earlier semantic-governance, completeness, ownership, source, OIDC, interoperability, organization and risk-governance stacks. An earlier runtime-identical qualification candidate recorded 375 unit, 175 integration and 28 browser passes (three integration skips), and both final-head hosted workflows passed. Later follow-ups integrated the CISO connector, organizational record controls, recovery fixes and MLflow safeguards. A restricted-role hosted demonstration and a separate developer-operated Canadian-host test used fictional data; neither is independently accepted production operation.

## December 2 consolidated development candidate — unmerged

| Capability | Scope and status |
| --- | --- |
| PDF policy sources | Bounded text extraction, immutable source versions, page-cited changes, uncertainty and reviewer routing; no OCR or automatic legal interpretation |
| Signed workload traces | System/credential-bound Ed25519 signatures, enrollment/revocation, exact replay and historical verification |
| Governed inference gateway | Scoped workload authentication, approved destinations, pre-admission policy/risk checks and post-inference revocation handling; tested against local Ollama; direct provider access remains outside enforcement |
| Due dates and alerts | Overdue remediation and departmental obligation escalation; residency persistence correction |
| Usability | Six-system fictional demo loader, French server error translation, automated accessibility checks; no qualified translation or assistive-technology review |

This candidate consolidates six feature PRs; the audit-integrity checkpoint draft is explicitly excluded. Recorded local results: 397 unit, 209 PostgreSQL/HTTP and 35 Chromium passes, with two integration skips and an environment-dependent digits failure resolved by a focused rerun. Build, typecheck, fresh/repeat/seeded upgrade through migration 054, focused restricted-role PDF/gateway and signed-trace checks passed. Exact-head hosted jobs were blocked before startup by payment/spending limits. These results are not authorization to merge or deploy.

## Separate open development

- **Audit integrity:** independently operated observer, signed ordered checkpoints, append-only anchor, offline verification and bilingual admin status. Earlier focused software-changing revision passed 11 Node and one Chromium check; final-head/full qualification is not established. Not included in the consolidated draft.
- **Disaster recovery:** encrypted PostgreSQL base backups and WAL archival with pgBackRest, local or S3-compatible storage, timestamp/transaction-boundary recovery, manifest reconciliation and recovery authorization hold. Qualification in progress; no measured RPO/RTO or successful recovery claim yet.
- **Demonstration:** an optional 28-system synthetic portfolio loader is another pending draft, distinct from the six-system demo loader in the consolidated candidate. No hosted demo data changes are claimed by these drafts.

## Evidence boundaries and next steps

The original 48-hour experiment completed its observation period but exposed a database recovery crash and observation gaps associated with host standby. The later targeted recovery test is distinct evidence, not a clean repeat of the full duration. Independent policy review, matched human-workflow evaluation, blinded bilingual acceptance, production security and operational acceptance remain outstanding. Passing CI does not establish them. No independent benchmark or universal superiority claim is made.

[Research results](research.md) · [Methodology](methodology.md) · [Architecture](architecture.md)
