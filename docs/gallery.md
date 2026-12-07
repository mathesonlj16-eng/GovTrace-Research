# Visual walkthrough

## Walkthrough (December 6, 2026)

Actual application screenshots of the fictional demonstration portfolio, retaken on December 6, 2026 after the interface redesign. They are not mockups. All systems, people and evidence references are fictional, and the policy encodings are the developer's own, not official government data.

### 1. Policy change impact

A reviewer compares two versions of GovTrace's encoding of the Directive on Automated Decision-Making. Two of six fictional systems are flagged for reassessment; the other four have no identified change. Flags prompt human review and are not compliance findings.

![Policy change impact](../screenshots/policy-impact.png)

For a single system, the amendment replay summarizes what changed in its obligations and which evidence must be re-confirmed:

![Amendment impact for one system](../screenshots/dadm-amendment-impact.png)

### 2. Reassessment work queue

Affected systems are routed to their owners with the reason, policy version and due date. Overdue tasks are marked and block new approvals.

![Reassessment work queue](../screenshots/work-queue.png)

### 3. Evidence-backed assessment and reviewer decision

The engine finding, lifecycle status and reviewer decision are stored separately. Evidence references, certainty and the risk status at assessment time stay visible.

![Reviewer decision and assessment](../screenshots/reviewer-decision.png)

### 4. Risk measures and thresholds

Owner-set warning and breach thresholds, recorded observations and their provenance. With no value in the measure's time window the result is "unable to determine", never a breach.

![Risk measures](../screenshots/risk-measures.png)

### 5. French work queue

The same queue in French. This shows localization, not independently validated translation quality.

![French work queue](../screenshots/work-queue-fr.png)

### 6. How a finding was reached

Each finding can be traced to its source section, the control wording assessed, why it applies to the system and the evidence that answered it. Here the evidence answered an older wording, so the finding is "unable to determine" until the owner re-confirms it.

![Finding trail](../screenshots/dadm-amendment-trail.png)

## Earlier feature captures (December 1, 2026)


Actual application screenshots from an isolated fictional browser-test portfolio, captured 2026-12-01, before the December 5 interface redesign (source revision e1b3d7ef3157). These depict the integrated workflows exercised by the gallery runner, not the later integrated semantic-governance and organizational features or the December 2 draft release. The screenshots are not independent acceptance or production qualification.

### Governance overview

Portfolio risk status, telemetry collection health, reassessment work and the five configured federal policy sources. Scheduled monitoring is disabled in this demonstration, and no live-source retrieval is claimed.

![Governance overview](../screenshots/current/governance-overview.png)

[Mobile governance overview](../screenshots/current/governance-overview-mobile.png)

### Evidence revision impact

A proposed material revision identifies one control review across one system-policy target before confirmation. The preview is advisory; dependencies are rechecked when the revision is recorded.

![Evidence revision impact](../screenshots/current/evidence-impact-preview.png)

### Shared evidence workspace

The recorded artifact retains two fingerprinted revisions and an explicit system/control binding. The screenshot does not establish verification of evidence content.

![Shared evidence workspace](../screenshots/current/shared-evidence.png)

[French workspace](../screenshots/current/shared-evidence-fr.png) (some status text remains English) · [Mobile workspace](../screenshots/current/shared-evidence-mobile.png)

### Policy source comparison

A manually supplied fictional baseline and revised source reveal changed wording, a new clause and an unresolved citation. This is not a live government policy amendment or automatic legal interpretation.

![Source text comparison](../screenshots/current/source-comparison.png)

### Batched policy reassessment

The reviewer previews two reassessment targets from separate fictional policy comparisons and then confirms the batch.

[Open the full batch preview](../screenshots/current/policy-batch-preview.png)

![Resulting reassessment queue](../screenshots/current/reassessment-queue.png)

### Risk history and reviewer rejection

A manually recorded fictional missing-input observation breaches its threshold. The policy engine finding remains distinct from the reviewer decision; the reviewer rejects the assessment until the risk is remediated.

![Reviewer rejection and breach](../screenshots/current/risk-review.png)

[Risk observation history and provenance](../screenshots/current/manual-risk-history.png). This example contains one manual observation and no telemetry schedule; it does not demonstrate native drift, live inference, or recovery.

[Current capability status](status.md) · [Research evidence](research.md)
