# GovTrace

**AI governance research prototype for policy-change impact analysis and evidence-backed reassessment.**

GovTrace explores a practical question: when a policy changes, how can an organization identify which AI systems, obligations and prior assessments need attention without losing the history of earlier decisions?

Built independently by Lucas Matheson. This repository is a public research showcase, not the application source repository.

## The problem

Organizations must keep AI systems aligned with evolving requirements. A policy amendment can change applicability, evidence expectations or oversight obligations. A static compliance register may not make it clear which existing assessments need to be revisited.

GovTrace connects versioned policy controls, system records, evidence, risk observations and human review so changes can be translated into traceable reassessment work.

## Working prototype

![GovTrace work queue with fictional reassessment tasks](screenshots/work-queue.png)

*Actual prototype screenshot using fictional systems and demonstration accounts.*

- **Policy-change impact:** compare encoded policy versions and identify affected registered systems.
- **Evidence-backed assessments:** retain evidence references and assessment snapshots; flag outdated evidence for review.
- **Human oversight:** assign reassessment tasks and record reviewer decisions separately from engine findings.
- **Risk monitoring:** record measures, thresholds and observations for data, model and output risks.
- **Traceability:** retain prior assessments, policy versions and decision history.

## Selected research results

| Developer-run experiment | Recorded result |
| --- | --- |
| 2023–2025 Directive on Automated Decision-Making amendment replay | 386/386 expected per-system changes matched across 14 fictional systems |
| 2021–2023 amendment replay | 218/218 expected per-system changes matched across 15 fictional systems |
| Evidence-version regression after correction | 0 incorrectly carried-forward satisfied findings in the tested replay |

These are bounded results against developer-authored expected outputs, not independent validation, legal compliance certification, or evidence of production performance. See [research notes](docs/research.md) for scope and limitations.

## Architecture

TypeScript · React · Express/Node.js · PostgreSQL · Docker Compose · Playwright

```mermaid
flowchart TD
    P[Versioned policy controls] --> A[Impact and assessment engine]
    S[Registered AI systems] --> A
    E[Evidence and risk observations] --> A
    A --> Q[Reassessment work queue]
    Q --> H[Human review]
    H --> R[Historical decisions and audit records]
    A --> R
```

The assessment logic is deterministic. The prototype supports review; it does not autonomously decide legal compliance.

[Architecture overview](docs/architecture.md) · [Research notes](docs/research.md) · [Demonstration walkthrough](docs/demo.md)

## Project status

Independent research prototype under active development. Screenshots and test portfolios use fictional data. Policy encodings require qualified review. Continuous automated monitoring of external policy sources and enterprise-scale deployment are not established by these results.

The implementation is not open source or publicly deployed. This repository contains selected documentation and screenshots only; no application code or raw validation artifacts are distributed.

## Author

Lucas Matheson — Computer Science and Data Analytics

[GitHub profile](https://github.com/mathesonlj16-eng)
