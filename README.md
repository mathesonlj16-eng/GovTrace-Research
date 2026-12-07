# GovTrace

**AI governance software that tells you which approvals need another look when a policy, its evidence or a model's risk changes, and keeps a record of who decided what and why.**

GovTrace is a full-stack research prototype I built independently. It links registered AI systems to versioned, section-cited policy obligations, the evidence that answered each obligation, measured model risk, and separate human review decisions. When something on which an approval depends changes, GovTrace sends only the affected systems back for review and keeps the earlier decision history intact.

In December 2026 I submitted GovTrace to the Government of Canada's Innovative Solutions Canada challenge, *AI Decision-Making Process Visibility, Traceability and Compliance Governance*. Submitting a proposal does not mean it has been reviewed, selected or endorsed.

[Visual walkthrough](docs/gallery.md) · [Architecture](docs/architecture.md) · [Research results](docs/research.md) · [Methodology](docs/methodology.md) · [Implementation status](docs/status.md)

<a href="docs/gallery.md#2-reassessment-work-queue"><img src="screenshots/work-queue.png" alt="GovTrace work queue showing reassessment tasks for fictional AI systems after policy changes, two of them overdue" width="760"></a>

*Application capture, December 6, 2026. All systems, people and evidence are fictional.*

## The problem

An AI system can be approved today and need another review tomorrow. A policy amendment can add an obligation, a shared evidence document can change, or a model can deteriorate after it was evaluated. Static compliance registers and separate model dashboards don't connect those events to the decisions that depend on them, so teams either miss the change or reopen everything.

GovTrace puts those dependencies in one review workflow: **identify the change, work out which systems and obligations it affects, route review work to the owners, and keep the original decision on record.** It supports human oversight. It does not make legal determinations.

## How it works

| Step | What GovTrace does |
| --- | --- |
| Encode the rules | Stores policies such as the Directive on Automated Decision-Making as versioned controls, each citing its section of the official text. |
| Record the evidence | Binds each piece of evidence to the exact control wording it answered, so reworded obligations are flagged for re-confirmation instead of silently passing. |
| Detect what changed | Compares policy versions, official source text and evidence revisions, and lists the affected systems before anything is confirmed. |
| Route the work | Creates reassessment tasks with owners and due dates; overdue work and unowned risk breaches block new approvals. |
| Separate the decision | The engine's finding and the reviewer's approval are stored separately; reviewers can't approve their own work, and audit history is append-only. |
| Watch model risk | Computes accuracy, missing data, subgroup gaps, drift and other measures from submitted evaluation records against owner-set thresholds. |

| Policy amendment impact | Show how a finding was reached |
| :--- | :--- |
| [<img src="screenshots/policy-impact.png" alt="Policy change impact view: Directive on Automated Decision-Making encoding v1 to v2 flags 2 of 6 fictional systems for reassessment" width="350">](docs/gallery.md#1-policy-change-impact) | [<img src="screenshots/dadm-amendment-trail.png" alt="Finding trail for one control: source section, control wording, why it applies and the older wording the evidence answered" width="350">](docs/gallery.md#6-how-a-finding-was-reached) |

[Reviewer decision](docs/gallery.md#3-evidence-backed-assessment-and-reviewer-decision) · [Risk measures](docs/gallery.md#4-risk-measures-and-thresholds) · [French interface](docs/gallery.md#5-french-work-queue) · [Full gallery](docs/gallery.md)

## Main research result

Can an approval be marked for re-review when its recorded basis changes, without reopening unrelated approvals? I ran two protocol-first studies comparing GovTrace with a modelled rule that reopens every approval tied to a changed policy.

| Study | Re-reviews actually required | GovTrace (missed / extra) | Reopen-everything rule | Fewer re-reviews |
| --- | ---: | ---: | ---: | ---: |
| 30 fictional systems, 300 seeded changes | 916 | 975 (0 / 59) | 1,540 | 37% |
| 14 fictional systems, federal policy encodings and one real amendment | 938 | 938 (0 / 0) | 2,105 | 55% |

GovTrace missed no required re-review in either study. The expected outcomes were written by me before scoring, and the comparison rules are modelled, not named commercial products, so this measures targeting accuracy, not reviewer time saved. The second row is a corrected analysis; the correction and the other experiments (historical policy amendment replays, real-model risk monitoring, interoperability and recovery tests, including negative findings) are in [the research notes](docs/research.md).

## Engineering

Built with **TypeScript, React, Express/Node.js, PostgreSQL, Python, MLflow, Docker Compose and Playwright**.

- **Data integrity:** versioned records, immutable assessment snapshots, append-only audit history and review rules enforced by database triggers.
- **Access control:** separate administrator, editor and reviewer roles; self-review blocked; restricted database accounts; hashed sessions, CSRF and same-origin checks, login rate limiting.
- **Traceability:** every finding can be rebuilt from its source section, control wording, applicability and the evidence that answered it; signed evidence packages can be verified offline.
- **Bilingual:** the whole interface is available in English and French, and a test fails the build if any text lacks French.
- **Testing:** on the December 6 release candidate, 579 unit tests, 279 PostgreSQL integration tests (9 skipped, covered by separate runs) and 48 browser tests passed in local runs, and a second, separate run repeated those results.

```mermaid
flowchart TD
    P[Policy versions and official source text] --> A[Assessment and impact engine]
    S[Registered systems and model versions] --> A
    E[Evidence revisions and bindings] --> A
    T[Model evaluation records] --> M[Risk measures]
    M --> A
    A --> Q[Targeted reassessment queue]
    Q --> H[Human review and approval]
    A --> R[Historical assessments and audit records]
    H --> R
```

## Scope and limitations

GovTrace is a research prototype, not a certified or production compliance service. It has only been run with fictional data. The policy encodings are my own and have not been independently reviewed, and no study has measured real reviewers' time. A final release audit on December 6, 2026 rated it conditionally ready for demonstration on an isolated fictional-data setup, and not ready for production use. Neither the policy checks nor the model measures establish legal compliance or AI safety. See [implementation status](docs/status.md) for details.

This public repository shows the software, architecture and research findings. The application source and raw validation artifacts are private, so the experiments can't be reproduced from this repository alone.

## Author

Lucas Matheson, Computer Science and Data Analytics

[GitHub profile](https://github.com/mathesonlj16-eng)
