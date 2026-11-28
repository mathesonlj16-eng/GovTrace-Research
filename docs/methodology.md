# Methodology

This page describes how the amendment replays reported in the [README](../README.md) and [research notes](research.md) were produced, and what they can and cannot show.

## Question

When a policy instrument is amended, does the impact engine identify the same per-system control changes that a careful reader of the two versions would expect?

## Procedure

1. **Encode two policy versions.** Historical versions of Canada's [Directive on Automated Decision-Making](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592) were encoded as versioned, section-linked controls, including their applicability conditions.
2. **Build a fictional portfolio.** A set of fictional AI systems was registered, with declared use cases and recorded evidence (14 systems for the 2023 to 2025 replay, 15 for 2021 to 2023).
3. **Write the expected changes by hand.** For each fictional system, the developer recorded which controls should be added, removed, reworded or change applicability between the two versions.
4. **Run the comparison.** The engine compared the two encoded versions across the portfolio and produced its own per-system list of control-level changes.
5. **Score the match.** Each engine result was compared with the hand-written expectation. A change counts as matched only when the engine and the expectation agree for that system and control.

| Replay | Fictional systems | Expected per-system changes | Matched |
| --- | ---: | ---: | ---: |
| 2023 to 2025 | 14 | 386 | 386 |
| 2021 to 2023 | 15 | 218 | 218 |

## What the result shows

A full match shows that the engine applies the encoded rules consistently with the developer's own reading of the policy, across these fictional systems.

## What it does not show

- **It is not independent validation.** The same developer wrote the encodings, the portfolio and the expected changes. There is no independent answer key, so an error in reading the policy would appear in both the encoding and the expectation and would not be caught.
- **It is not a measure of general accuracy.** The counts are control-level changes for specific fictional systems, not a sample of real systems or amendments.
- **It is not legal interpretation.** Encoding policy text requires judgment, and the encodings have not been reviewed by a qualified legal or policy reviewer.
- **It does not cover live operation.** The replays do not test monitoring of external policy sources, real organizational data or production scale.

## Evidence-version regression

An earlier replay showed that evidence collected under an older control definition could still produce a satisfied finding after the definition changed. After the engine was corrected, re-running the tested replay afterwards produced zero incorrectly carried-forward satisfied findings. This is a regression check on one replay, not a guarantee for every future amendment or evidence type.
