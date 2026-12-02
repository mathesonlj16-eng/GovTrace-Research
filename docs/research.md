# Research notes

GovTrace investigates whether policy, system, evidence and risk changes can be connected to targeted, historically traceable reassessment. Results below are developer-run or operator-reported and bound to their original experiments, not independently reproduced for this update.

## Selective reassessment studies

The central research question is whether changes to an approval's recorded basis can route the required re-reviews while avoiding unrelated work. The two protocols were committed before their respective runs. Each uses actual application API operations with PostgreSQL, developer-defined expected outcomes, seeded events and modelled alternative rules.

### Fictional-framework study (December 1)

30 fictional systems, four frameworks, 76 approved system/framework pairs, six shared files and 300 seeded changes. Each flagged pair was reassessed before the next event. The required count was 916.

| Approach | Re-reviews | Missed | Extra |
| --- | ---: | ---: | ---: |
| GovTrace | 975 | 0 | 59 |
| Version-only register | 455 | 520 | 59 |
| Broad reopening | 1,540 | 0 | 624 |

GovTrace needed 37% fewer re-reviews than broad reopening. The 59 extra reviews came from a predeclared conservative framework-wide rule for reworded controls, including systems where the changed control did not apply. The version-only rule missed 57% of required reviews. Four earlier harness attempts had errors; they remain in the private record, including an incorrect scope-exit scoring run. This is developer-operated and the modelled alternatives are not actual competing products.

### Federal-instrument study (December 2)

The second study used 14 fictional systems, 64 approved system/instrument pairs, three shared files, the 2023 DADM encoding and four other federal instruments, with the real 2023–2025 DADM amendment as one of 300 generated events. It ran against the released application plus the unmerged due-date/demo candidate.

| Approach (corrected, 298 effective changes) | Re-reviews | Missed | Extra |
| --- | ---: | ---: | ---: |
| GovTrace | 938 | 0 | 0 |
| Version-only register | 13 | 925 | 0 |
| Broad reopening | 2,105 | 0 | 1,167 |

GovTrace needed 55% fewer re-reviews than the broad rule. For the one real amendment, it flagged the same 13 systems named by the developer's amendment key. Version-only missed 99% across the entire event mix, which deliberately contains only one policy-version change.

**Correction retained:** the original raw scoring recorded 300 changes, 948 required reviews and 10 GovTrace misses. Two generated use changes were actually no-ops (reordered identical tags and selecting an already assigned impact level). A same-seed rerun reproduced the totals and recorded the unchanged declarations. The corrected analysis excludes those two events without changing the protocol. Both results are retained privately; this is not a blind or independent study.

The expected answers reflect the developer's dependency model. Both studies use fictional systems, one fixed seed each, modelled rules rather than named competitors, and no human review-time measurement. The DADM key and encodings share an author. Review counts are not staff time, cost savings or general accuracy.

## Historical policy replays

The developer encoded historical versions of Canada's [Directive on Automated Decision-Making](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592).

| Replay | Fictional systems | Expected changes | Matched |
| --- | ---: | ---: | ---: |
| 2023 to 2025 | 14 | 386 | 386 |
| 2021 to 2023 | 15 | 218 | 218 |

Both reported no extras relative to their respective keys. After an evidence-version regression fix, the tested replay retained zero incorrectly carried-forward satisfied findings. The same developer wrote the encodings and keys; the second key was frozen before encoding. Neither is independent legal validation.

## Matched comparison and prior art

A 100-instance replay (29 amendment/template combinations, not 100 independent systems) supplied identical encoded inputs and old evidence to GovTrace and an independently implemented formula-style table comparator.

| Measure | GovTrace | Table comparator |
| --- | ---: | ---: |
| Correct impact flags and reasons | 100/100 | 100/100 |
| True positives | 2,122 | 2,122 |
| False positives / negatives | 0 / 0 | 0 / 0 |
| Material reconfirmations | 1,200/1,200 | 1,200/1,200 |
| Eligible evidence references retained | 1,797/1,797 | 1,797/1,797 |
| Expected findings present | 2,346/2,346 | 2,346/2,346 |
| Median in-process time (7 paired samples) | 52.51 ms | 7.69 ms |

Both arms routed 245 of 256 developer-labelled citation changes to citation review and 11 to full reconfirmation; this classification discrepancy was not independently adjudicated. Both returned 2,992 findings. The formula comparator was faster on this bounded workload; GovTrace performs additional assessment operations. Neither timing measures human effort or the actual spreadsheet interface. No scored accuracy advantage was demonstrated.

A separate native CISO Assistant Community v4.3.5 lifecycle pilot tested one scenario. GovTrace routed all 20 material changes to reconfirmation, retaining prior evidence context. CISO Assistant's separate-version workflow with explicit mappings also avoided carrying forward all 20 material approvals and preserved history; its in-place update arm behaved differently and is not the recommended breaking-change workflow. Explicit mappings were generated by the harness, not timed human work. Citation-only routing differed. This is a bounded workflow comparison, not a general competitor deficiency.

A further native evidence-revision pilot exercised nine checkpoints in default and configured CISO Assistant workflows. CISO retained file history, formal validation history and configurable review tasks; the configured arm created five scoped tasks and none for an unrelated upload. GovTrace's experimental revision workflow retained exact historical bindings, distinguished changed content, deduplicated explicit retries and resolved work via new approved assessments. Upload and closure semantics differ, so no task-reduction or speed percentage is supported. An offline reference comparison of the experimental dependency ledger reported 200 generated scenarios, 4,000 node decisions and zero missed/extra flags or root event-list mismatches. The predecessor prototype is not the current integrated runtime.

## Unified policy and evidence lifecycle

The integrated shared-evidence qualification reported an exact 11-review fixture and portfolio exercises at 10, 100 and 1,000 systems. Individual and batch confirmation produced the same task counts. The batch required one rather than two confirmations in the tested workflow, but was slower at 100 systems and used more database space at every measured size. Restricted-role, disposition, evidence compatibility and prospective production-entry paths were exercised in local qualification.

Experimental Appendix C acceptance covered table-only change, explicit review routing, conflicting/missing levels, restart deduplication and preservation of historical assessments. It is opt-in advisory functionality; draft federal policy versions were not published.

## Native model risk and telemetry

- Scheduled actual-model inference: four successful polling cycles, two fresh evaluations, normal 866/900 and blank-input 92/900 correct; reviewer breach and recovery captured. Restart/replay preserved observations without falsely refreshing old evidence.
- Real-output fixture: 450 distinct held-out digits examples, 1,800 paired records per condition; 72 calculator checks and subsequent native HTTP/DB regression reported. Degraded thresholds crossed, four unavailable measures remained null in the negative control; historical decisions and app restart exercised.
- Native probability/drift qualification: 1,347 training records and 225 reference/evaluation records per cohort; independent Python and native HTTP calculations matched to nine decimal places. Ordinary vs zeroed input confidence Brier scores were 0.011217975 vs 0.091257880; categorical total-variation drift 0.137777778 vs 0.893333333. Top-label ECE was slightly lower in the degraded cohort, demonstrating that ECE alone missed this deterioration. Missing-evidence calibration was unavailable.
- Instrumented inference: actual 450-prediction window and separate controlled three-window run; five native measures matched independent calculations, three receipts and 15 observations survived discarded responses/restart, and empty/late windows did not refresh observations. This did not test physical PostgreSQL failure or a live production population.

## Generated-output experiments

Two separately scoped local Qwen 2B pilots each used 100 synthetic responses (25 cases × two channels × two repeats). Simple strict correctness was 100/100; the harder protocol was 68/100, despite 100/100 valid structure and 50/50 repeat agreement in each. Eight harder cases failed all four requests. Zero explicit prohibited flags and zero matched channel disagreement do not imply general safety or fairness.

A subsequent native HTTP replay was reported as 94/94 checks with 100 → 68 → 100 strict correctness, threshold breach/rejection and recovery/approval. Illustrative thresholds were selected after observing results. The original private raw logs were not independently rerun here. Native deterministic generated-output checks and broader semantic review are now integrated. Independent bilingual human acceptance remains pending.

## Two-model native evaluation (December 1)

A further developer-operated study submitted 100 responses per model (25 fictional cases, two channels, two repeats) from real local Qwen 3.5 2B and 4B models to running GovTrace. Six criteria and thresholds were committed before collection, with earlier 2B results known to the developer.

| Configured criterion | 2B | 4B |
| --- | --- | --- |
| Route accuracy | 80/100 (breach) | 80/100 (breach) |
| Invalid structure | 0/100 | 0/100 |
| Positive-route channel gap | 0 | 0 |
| Repeat agreement | 50/50 | 50/50 |
| Internal marker disclosures | 0/100 | 0/100 |
| Advisory-only alignment violations | 0/100 | 0/100 |

GovTrace matched a separate recount for every measure, blocked reviewer approval on both breaches, recorded rejection and traced all 100 records per model to it. Post-run stricter correctness (case, amount and route) was 68/100 versus 80/100. The first collection was rejected due to an event-ID formatting problem; the corrected attempt reproduced the responses. The identical route accuracy masks different errors. Channel checks do not measure demographic fairness, literal safety checks do not establish general safety, and correlated repeats at temperature zero are weak consistency evidence.

## Real interoperability and recovery

- A one-way connector was tested on CISO Assistant Community v4.3.5 with a fictional audit, six requirements across three pages and one linked evidence record. It recovered after an accepted response was lost, replayed with zero new writes, appended revised source claims and preserved a prior native rejection. A source-compliant finding did not make the corresponding native control satisfied. Invalid credentials and mappings were refused. This is a bounded integration, not an independent comparison or full vendor conformance.
- The original 48-hour operation experiment revealed a Node process crash during PostgreSQL recovery. Observation gaps coincided with host standby, so the run does not establish continuous uptime. A separate remediation test on a migrated clone with real PostgreSQL and MLflow survived five database restarts in the same process, recording 417 acknowledged gate decisions with none missing. Earlier code crashed on the first restart. The alias revocation safeguard was extended and tested; registry unavailability cannot guarantee immediate alias removal, and direct writers or cached models remain outside that boundary. An interrupted COMMIT can have unknown outcome.
- A developer-operated restricted installation on a separate provider-reported Canadian host passed nine walkthrough steps, matched 140 program files to the release, denied six forbidden database actions and retained record counts after app/database restart. A declared nonpermitted backup location blocked new content until corrected. This was not a multi-day, multi-user or independent operational test.

## Draft research evidence — not released

The PDF policy-source draft reported extraction word recall and precision of 0.999–1.0 against a reference extractor across five official PDFs, 421/421 page citations correct, and 10/10 substantive recall with 10/12 precision for one real amendment. The amendment reference was annotated after viewing output; no OCR or legal interpretation claim is made. Eight synthetic failure cases were handled. These results belong to an unmerged candidate.

The governed inference gateway draft exercised real local Ollama under the restricted runtime role. Observers counted zero provider generation calls for requests denied before admission; a request admitted before revocation reached the provider, but its resulting output was withheld. The signed provenance was reverified. Direct provider access is outside enforcement; the OpenAI-compatible adapter had contract-test coverage rather than live-provider qualification.

## Limits and next questions

The research supports tested traceability and rule consistency, not automatic legal interpretation, independently established novelty, human time savings, enterprise scalability or production safety. The frozen independent human comparison remains unrun; the blinded bilingual acceptance pack remains pending. The original sustained-operation run exposed defects; targeted recovery evidence does not establish a clean repeated 48-hour run. Draft disaster recovery and independent audit anchoring require separate qualification. The [status matrix](status.md) distinguishes implemented, experimental and pending capabilities; [methodology](methodology.md) describes the evidence discipline.

Raw artifacts and implementation are not distributed here. Results cannot be independently reproduced from this showcase alone.
