# Capability and evidence status

Snapshot: December 7, 2026. Documentation summary of the private repository, its release audit and qualification records; not a fresh runtime test, security audit or deployment verification. Earlier results keep their original scope.

## December update

- **Merged:** the December 2 consolidated candidate (PDF policy sources, signed workload traces, governed inference gateway, overdue escalation, usability), together with audit-integrity checkpoints and encrypted disaster recovery, was merged into the main branch on December 4. Merging is not qualification: disaster recovery still has no measured recovery point or recovery time on real infrastructure.
- **Interface and demonstration:** December 5 redesign of the workspace (sign-in lands on the work queue), a fictional demonstration portfolio that includes a level IV system, and screenshots retaken on December 6.
- **Final release audit (December 6):** fixes for the audit's findings, such as insufficient evidence no longer passing a risk threshold, a draft reassessment no longer withdrawing a current approval, and uncertain external outcomes staying unknown. On the audited release candidate, local runs passed 579 unit tests, 279 PostgreSQL integration tests (9 skipped, covered by separate runs), 48 browser tests and 12 restricted-role tests, with zero `npm audit` findings; a second, separate run repeated the unit, integration and browser results. Hosted CI was blocked by account billing, so these are local results only.
- **Audit decisions:** conditional go for demonstration on an isolated fictional-data setup; no-go for general release and production use. Open items include container image findings without recorded owner acceptance, deployment of the newest build to the Canadian test host, and backup and restore on real infrastructure.
- **Innovative Solutions Canada:** a proposal was submitted to the *AI Decision-Making Process Visibility, Traceability and Compliance Governance* challenge in December 2026. Submission implies no review, selection or endorsement.

## Integrated private application

| Area | Implemented scope | Boundary |
| --- | --- | --- |
| Policy lifecycle | Versioned controls, governed source registration and approval, bounded source monitoring, assisted interpretation and reviewer publication; advanced bilingual interpretation and portfolio impact review | Rule-assisted interpretation is not legal advice; source change does not automatically publish policy |
| Appendix C and framework extensibility | Experimental table advisory, conditional applicability, framework add/assess/revise/retire workflow | Appendix C advisory is on by default (can be turned off) and remains experimental; draft encodings unpublished; NIST example only five items |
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

## December 2 consolidated candidate (merged December 4)

| Capability | Scope and status |
| --- | --- |
| PDF policy sources | Bounded text extraction, immutable source versions, page-cited changes, uncertainty and reviewer routing; no OCR or automatic legal interpretation |
| Signed workload traces | System/credential-bound Ed25519 signatures, enrollment/revocation, exact replay and historical verification |
| Governed inference gateway | Scoped workload authentication, approved destinations, pre-admission policy/risk checks and post-inference revocation handling; tested against local Ollama; direct provider access remains outside enforcement |
| Due dates and alerts | Overdue remediation and departmental obligation escalation; residency persistence correction |
| Usability | Six-system fictional demo loader, French server error translation, automated accessibility checks; no qualified translation or assistive-technology review |

This candidate consolidates six feature PRs; the audit-integrity checkpoint draft is explicitly excluded. Recorded local results: 397 unit, 209 PostgreSQL/HTTP and 35 Chromium passes, with two integration skips and an environment-dependent digits failure resolved by a focused rerun. Build, typecheck, fresh/repeat/seeded upgrade through migration 054, focused restricted-role PDF/gateway and signed-trace checks passed. Exact-head hosted jobs were blocked before startup by payment/spending limits.

## Development tracked separately on December 2

- **Audit integrity:** independently operated observer, signed ordered checkpoints, append-only anchor, offline verification and bilingual admin status. Earlier focused software-changing revision passed 11 Node and one Chromium check; final-head/full qualification is not established. Not included in the consolidated draft.
- **Disaster recovery:** encrypted PostgreSQL base backups and WAL archival with pgBackRest, local or S3-compatible storage, timestamp/transaction-boundary recovery, manifest reconciliation and recovery authorization hold. Qualification in progress; no measured RPO/RTO or successful recovery claim yet.
- **Demonstration:** an optional 28-system synthetic portfolio loader is another pending draft, distinct from the six-system demo loader in the consolidated candidate. No hosted demo data changes are claimed by these drafts.

## Evidence boundaries and next steps

The original 48-hour experiment completed its observation period but exposed a database recovery crash and observation gaps associated with host standby. The later targeted recovery test is distinct evidence, not a clean repeat of the full duration. Independent policy review, matched human-workflow evaluation, blinded bilingual acceptance, production security and operational acceptance remain outstanding. Passing CI does not establish them. No independent benchmark or universal superiority claim is made.

[Research results](research.md) · [Methodology](methodology.md) · [Architecture](architecture.md)
