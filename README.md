# GovTrace

**AI governance research prototype for policy-change impact analysis and evidence-backed reassessment.**

GovTrace explores a practical question: when a policy changes, how can an organization identify which AI systems, obligations and prior assessments need attention without losing the history of earlier decisions?

Built independently by Lucas Matheson. This repository is a public research showcase: documentation, methodology and screenshots. The prototype's source code is kept in a separate private repository.

## The problem

Organizations must keep AI systems aligned with evolving requirements. A policy amendment can change applicability, evidence expectations or oversight obligations. A static compliance register may not make it clear which existing assessments need to be revisited.

GovTrace connects versioned policy controls, system records, evidence, risk observations and human review so changes can be translated into traceable reassessment work.

[View the demo walkthrough](docs/demo.md) · [Read the methodology](docs/methodology.md) · [Explore the architecture](docs/architecture.md)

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
| 2023–2025 Directive on Automated Decision-Making amendment replay | 386 of 386 developer-defined expected per-system changes matched, across 14 fictional systems |
| 2021–2023 amendment replay | 218 of 218 developer-defined expected per-system changes matched, across 15 fictional systems |
| Evidence-version regression after correction | 0 incorrectly carried-forward satisfied findings in the tested replay |

**Read these with care.** The expected changes were written by the same developer who wrote the policy encodings. Neither replay used an independently authored answer key. In the 2021–2023 replay, the developer committed the key before implementing the 2021 encoding and kept it frozen during testing. This reduces post-hoc fitting but cannot rule out shared interpretation errors. These are not independent validation, legal compliance certification, or evidence of production performance. See the [methodology](docs/methodology.md) and [research notes](docs/research.md).

## What I built

- A full-stack TypeScript application: React front end, Express/Node.js API and PostgreSQL storage, run locally with Docker Compose.
- A deterministic engine that evaluates versioned, section-linked policy controls against recorded evidence and compares policy versions per system.
- Role-separated workflows (for example editor and reviewer accounts), with reviewer decisions stored separately from engine findings.
- An English/French interface with machine-drafted translations; some engine messages, policy text and documentation remain English, and the French translations have not been independently reviewed.
- Automated tests, including Playwright browser workflows, and a replay harness for historical policy amendments.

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

[Architecture overview](docs/architecture.md) · [Methodology](docs/methodology.md) · [Research notes](docs/research.md) · [Demonstration walkthrough](docs/demo.md)

## Project status

Independent research prototype under active development. Screenshots and test portfolios use fictional data. Policy encodings require qualified review. Continuous automated monitoring of external policy sources and enterprise-scale deployment are not established by these results.

## Reproducing the results

The results above cannot be reproduced from this repository alone. The implementation is not open source or publicly deployed, and no application code or raw replay artifacts are distributed here. The [methodology](docs/methodology.md) describes how the replays were run, so the approach can be assessed even though the run itself cannot be repeated from these files.

## Author

Lucas Matheson — Computer Science and Data Analytics

[GitHub profile](https://github.com/mathesonlj16-eng)
