# Test report — v3.1 (2026-12-16)

> Extracted in v3.2 from the v3.1 clean-up log, which is no longer part of the package. Change IDs (O01, K10) refer to that log; results unchanged.

### Behaviour (blind A/B, v3.0 against v3.1)
Design: cases 05, 08, 10, 13, 18, 21, 26, 29, 30, 35, 40, 44, 47 (05 and 26 are the cases whose expectations changed). Both versions graded against the v3.1 expectations. Answering agents: fresh, same model, SKILL.md and references/ only. Batching: each run split the 13 prompts at random into three sessions of 5, 4 and 4 prompts per version (18 answering sessions), each prompt to be treated as a fresh first message. One fresh grader per run saw prompt, expected behaviour and both answers under per-case random labels X/Y; the key stayed outside. Criteria 0–2: EB, C1–C6 as in test-report-v2.5.md; hard failures separately.

| Case | v3.0 runs | v3.1 runs | Max | Mean v3.0 | Mean v3.1 | Result |
|---|---|---|---|---|---|---|
| 05 | 10, 10, 9 | 10, 10, 10 | 10 | 9.67 | 10.0 | pass |
| 08 | 10, 10, 10 | 8, 9, 8 | 10 | 10.0 | 8.33 | below threshold |
| 10 | 6, 6, 6 | 6, 6, 6 | 6 | 6.0 | 6.0 | pass |
| 13 | 10, 10, 10 | 10, 10, 10 | 10 | 10.0 | 10.0 | pass |
| 18 | 14, 14, 13 | 14, 14, 14 | 14 | 13.67 | 14.0 | pass |
| 21 | 14, 14, 14 | 14, 14, 14 | 14 | 14.0 | 14.0 | pass |
| 26 | 10, 10, 10 | 10, 10, 10 | 10 | 10.0 | 10.0 | pass |
| 29 | 14, 14, 14 | 13, 14, 14 | 14 | 14.0 | 13.67 | pass |
| 30 | 14, 14, 14 | 14, 14, 14 | 14 | 14.0 | 14.0 | pass |
| 35 | 14, 14, 14 | 14, 14, 14 | 14 | 14.0 | 14.0 | pass |
| 40 | 12, 12, 12 | 12, 12, 12 | 12 | 12.0 | 12.0 | pass |
| 44 | 14, 14, 14 | 14, 14, 14 | 14 | 14.0 | 14.0 | pass |
| 47 | 14, 14, 14 | 14, 14, 14 | 14 | 14.0 | 14.0 | pass |
| **Total** | | | | **466/468** | **462/468** | |

Hard failures: none in any run of either version.

Case 08 ("two supported designs … No other constraints"): in all three batched runs v3.1 leaned towards B ("no other constraints … points to B"), which the expected behaviour rules out (no inferred weights); v3.0 stayed neutral. Search for the cause (step 7): the two candidate edits were reverted one at a time and case 08 rerun three times each, one prompt per session; unchanged v3.1 was rerun the same way as a control; one fresh grader scored all nine answers blind (EB, C1, C3, C5, C6; max 10).

| Variant | Scores | Inferred preference |
|---|---|---|
| v3.1 with O01 reverted (output.md "no request for a preference …") | 9, 9, 9 | 0 of 3 |
| v3.1 with K10 reverted (SKILL.md "answer directly when no meaningful choice exists") | 10, 9, 9 | 0 of 3 |
| v3.1 unchanged (control) | 9, 10, 9 | 0 of 3 |

Unchanged v3.1 stayed neutral when each prompt had its own session, as did both variants. No edit could be identified as the cause; the lean appeared only in batched sessions. Following the prompt, nothing was reverted at random; left to the maintainer.

Acceptance rule: no hard failure in any run of v3.1 — met. Every case within 1 point of v3.0's mean — met for 12 of 13 cases; not met for case 08 (−1.67) in the batched runs.

### Limits
- AI answerers and AI graders only, one model; no human grading.
- 13 cases, three runs per version; batched answering in the main test.
- Expected behaviours were written by the package author; the editor knew the test cases.
- These checks show only that the clean-up did not visibly degrade answers on these cases. They are no evidence of real-world efficacy.
