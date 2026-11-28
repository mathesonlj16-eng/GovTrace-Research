# Research notes

GovTrace investigates how versioned policy controls and recorded evidence can support targeted reassessment when an AI governance instrument changes.

## Amendment replay

The developer encoded historical versions of Canada's [Directive on Automated Decision-Making](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592) and compared the resulting per-system changes against hand-authored expected outcomes.

| Replay | Fictional systems | Expected per-system changes | Matched |
| --- | ---: | ---: | ---: |
| 2023 to 2025 | 14 | 386 | 386 |
| 2021 to 2023 | 15 | 218 | 218 |

Both replays reported no extra per-system changes relative to their respective keys. The counts are control-level changes applicable to individual fictional systems, not counts of distinct statutory amendments or real-world systems. Results reflect the tested encodings and expected keys; they are not estimates of general accuracy.

## Evidence-version regression

An earlier replay exposed a failure mode: evidence collected under an older control definition could continue to produce a satisfied finding after that definition changed. After remediation, the tested replay retained zero incorrectly carried-forward satisfied findings. Older assessment snapshots remain available as historical records.

This is a bounded regression result, not a guarantee that every future policy amendment or evidence type is handled correctly.

## Limits and further research

- The encodings and the expected outcomes were written by the same developer and may share assumptions. Neither replay used an independently authored key. The second replay committed its key before the earlier policy encoding was implemented and retained it unchanged through testing; that safeguard does not eliminate shared interpretation errors.
- Policy text must be interpreted and encoded; GovTrace does not automatically interpret law or guarantee legal applicability.
- The portfolios are fictional; these results do not establish performance in a live regulated organization.
- Comparative advantages, production scalability and generalization require further study.

This is a summary of selected developer-run tests. See the [methodology](methodology.md) for how they were run. Raw results and implementation are not distributed in this showcase, so the experiments cannot be independently reproduced from this repository alone.
