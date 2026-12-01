# Methodology

## Policy amendment replay

The original question was whether the impact engine identifies the same per-system control changes expected from two versions of an encoded policy.

1. Encode historical versions of Canada's [Directive on Automated Decision-Making](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592), including applicability.
2. Build fictional portfolios of 14 and 15 systems with recorded evidence.
3. Define expected control changes by hand. The 2021–2023 answer key was committed before the 2021 encoding and remained frozen; the 2023–2025 key was developed alongside the encoding and revised.
4. Replay through the local application API/PostgreSQL and score changes per system/control against the key.

| Replay | Expected | Matched |
| --- | ---: | ---: |
| 2023–2025 | 386 | 386 |
| 2021–2023 | 218 | 218 |

The tested evidence-version regression was rerun after correction. The same developer authored the encodings and expectations, so a shared misreading can pass both.

## Extended research designs

- **Matched encoded-input comparison:** identical inputs/evidence, common developer keys for scoring, independently implemented formula comparator, paired computation timings. Repeated templates are not independent systems. Preserve ties and unfavorable results.
- **Native comparator lifecycle:** pinned upstream version, separate native update and recommended versioned/mapped paths, before/after snapshots and evidence provenance. A generated crosswalk is not measured human effort. Separate evidence-lifecycle checkpoints test default and configured workflow paths.
- **Dependency and shared-evidence experiments:** generated reference scenarios and local native transaction/restart fixtures; separate predecessor research from integrated product qualification. Compare targeted task counts, confirmation operations and resource costs without inferring human time.
- **Native risk:** actual held-out model predictions, independent numerical reference, controlled degraded and missing-data cohorts, recorded receipts, threshold decisions and recovery. Distinguish unknown from zero and collection health from risk state.
- **Generated output:** separate simple and harder synthetic protocols, strict structured predicates, repeated responses, matched channels, provenance and native replay. Distinguish post-result illustrative thresholds from predeclared evaluation. Valid structure and repeated agreement are not correctness.
- **Software qualification:** pin candidate versions, separate unit/native/browser/Python gates, migrations, role restrictions, isolated services, optional flags, skipped checks and hosted workflow status. Do not add counts across candidates or treat CI as independent human acceptance.

## Evidence discipline

A report archive preserves historical results without rerunning them. Merged code, unmerged drafts, default-off functionality, unpublished policies, and pending human/operational evidence are separate states. The December 1 documentation update summarizes private records; it is not a fresh experimental execution.

Independent qualified policy review, blinded bilingual human acceptance, a matched human-workflow study, sustained operation and production deployment/security qualification remain unverified or pending. No general legal accuracy, competitive superiority, safety or labour-saving claim follows from these experiments.

See [research notes](research.md) and [capability status](status.md). Raw data and implementation are private, limiting external reproducibility.
