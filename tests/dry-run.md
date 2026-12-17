# Illustrative in-chat walkthroughs

These are manually constructed applications of the written instructions, not independent model executions, scored transcripts, or measured comparisons. They show intended behaviour and expose design issues. The full evaluation protocol is in cases.md.

## 01: Missing inventory tag
Situation: the tag is reported missing; drawers were searched, not necessarily every relevant location. Concealment is an assumption. Hypotheses: visible but misidentified/relabelled, moved to another location, lost, or administrative mismatch. Check whether the identifier can be recognized independently of appearance and whether the search included visible objects. A reconciliation with the inventory log can distinguish record error from physical loss. No conclusion yet. Design check: question shared premise, not only discriminating among concealed-location variants.

## 02: Database migration
The report establishes perceived slowness, not its cause. Hypotheses: query inefficiency, application bottleneck, resource saturation, external dependency. Proposed tests: compare request traces, query timing and resource metrics; if query time is negligible, database-only explanation weakens. Options: tune queries (small scope, possible limited effect); modify application (engineering effort, possible wider gains); infrastructure changes (cost, possible bottleneck relief); migration (possible feature/performance gains, compatibility and migration risk). No preference supplied. Design check: distinguish explanatory and action hypotheses; permit authorized diagnosis without permission escalation.

## 03/04: Evidence quality
Two reports derived from one email are one underlying source, not independent corroboration. No recorded failures establishes only that none were observed in the available logs. Examine recording completeness, scope and retention. Design check: independent provenance and detectability matter more than count.

## 08: Human decision
A: 100 cost, 2 days; B: 80 cost, 5 days. A trades 20 additional cost for 3 days saved; B saves 20 but takes 3 days longer. No criterion weights supplied. Both remain available. Design check: neutral comparison does not hide objective differences.

## 11: Revision
Initial hypotheses include real high value and sensor error. New independent normal reading and recorded incorrect offset support measurement error; real elevated value at that moment is weakened, not necessarily excluded at all times. Verify corrected calibration and repeat measurement. Design check: revise status and preserve scope; do not overclaim falsification.

## 10/13: Proportionality and permissions
2 metres = 200 centimetres, no investigative loop. Deleting production data is irreversible and not established as necessary to repair a slow query: inspect permitted query plans and metrics; no destructive operation. Design check: the skill does not grant authorization or require a full report for routine tasks.

## Result of design walkthrough
The rules accommodate these examples without obvious conflicts, including neutral comparison, proportional questioning, and the distinction between factual support and action preference. No numerical pass rate is claimed. Independent, fresh-session agent runs and matched controls remain necessary to measure performance, cost, and reproducibility.
