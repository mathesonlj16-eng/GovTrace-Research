# Architecture overview

GovTrace is a full-stack TypeScript research prototype. A React interface communicates with an Express/Node.js application backed by PostgreSQL. Docker Compose supports local evaluation, with automated tests including Playwright browser workflows.

| Component | Role |
| --- | --- |
| System registry | Represents registered systems and their declared use cases |
| Policy registry | Retains versioned, section-linked policy controls |
| Assessment engine | Evaluates encoded controls against recorded evidence and declared applicability |
| Impact analysis | Compares policy versions and identifies potentially affected systems |
| Work queue | Tracks reassessment tasks, status and due dates |
| Human review | Records reviewer decisions independently of assessment findings |
| History | Preserves assessment snapshots and recorded decisions |
| Risk monitoring | Records configured measures and threshold observations |

The prototype separates the assessment finding from the human decision. A reviewer decision does not convert an unresolved engine finding into a satisfied control.

The architecture supports local evaluation using fictional data. It is not a production security certification, enterprise deployment guide or complete compliance platform. No internal security configurations or proprietary implementation details are included.
