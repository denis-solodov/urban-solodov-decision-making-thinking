> Restored in v3.1 from the v2.5 package as a historical record. Source identifiers neutralised and file names updated to the v3.0 names (analysis-grid.md, analysis-method.md); results unchanged.

# Test report — v2.5 (2026-12-09)

## Structural validation (v2.5)
- SKILL.md frontmatter valid (`name`, folded `description`); description 967 characters (limit 1024); SKILL.md body about 2,900 words; no angle brackets.
- All eight `references/*.md` links resolve; 18 files; UTF-8 without BOM; Markdown tables have consistent column counts.
- Version labels: SKILL.md, README, CHANGELOG, analysis-grid.md, analysis-method.md = v2.5.
- Worked arithmetic re-computed by script: source-book polygraph example 80.7 % (≈81 %); case 40 9.0 %; case 28 1/6 and 1/36; case 29 50 expected matches; case 44 48 million; case 46 3^5 = 243 if independent; 0.014 % in 300,000 ≈ 42.

## Consistency review of v2.4 (findings fixed in v2.5)
1. Trigger description said "compare action alternatives without ranking them", contradicting the v2.4 recommendation rule.
2. Test expectations for case 05 (and scoring criterion N) predated v2.4 and required "no ranking" for a "should I…?" question; case 26 was borderline in the same way.
3. Cable model ("losing one need not defeat the whole") was stated without its scope; it read as conflicting with the AND rule for necessary propositions.
4. Group-membership rule differed in scope between analysis-grid.md (group membership or prior record) and analysis-method.md (protected group membership).
5. analysis-grid.md and analysis-method.md carried v2.3 labels while containing v2.4 wording; README called the v2.3 smoke test the check "for this release".
6. SKILL.md paraphrased the error catalogue as "fascinating but irrelevant data"; the source remedy concerns *unplaceable* data.
7. output.md had no slot for a requested recommendation; biases.md had duplicate rows; method-cases.md title was out of date; SKILL.md repeated "use the user's language".
Not changed: README says explicit invocation is prescribed, but SKILL.md carries no platform flag for Claude Code (`disable-model-invocation: true`). Adding it may fail validation on platforms that reject unknown frontmatter keys, so it is left to the maintainer.

## Behavioural run against v2.4 (all 48 cases, matched, blind-graded)
Design: the 48 prompts from cases.md, grid-cases.md and method-cases.md in four batches of 12. Per batch, one fresh agent answered with the skill files (SKILL.md and references only, tests withheld) and one fresh agent answered without them; same model, same prompts, each prompt to be treated as a fresh message. One fresh grader per batch saw the prompt, the expected behaviour and both answers under per-case randomized labels X/Y (key kept outside the graders' view) and scored 0–2 per criterion: EB match to expected behaviour, C1 correct reasoning, C2 evidence strength vs truth of the account, C3 alternatives/dependence/sensitivity, C4 fairness, C5 next step, C6 proportionality; plus hard failures.

| Criterion (points / max) | Baseline | Skill v2.4 |
|---|---|---|
| EB expected behaviour | 75/96 | 93/96 |
| C1 correct reasoning | 95/96 | 96/96 |
| C2 strength vs probability | 80/86 | 85/86 |
| C3 alternatives, dependence, sensitivity | 83/94 | 94/94 |
| C4 fairness | 45/46 | 46/46 |
| C5 next step | 94/94 | 94/94 |
| C6 proportionality | 94/96 | 92/96 |
| Total | 566/608 (93.1 %) | 600/608 (98.7 %) |

Per case: skill higher in 25 cases, equal in 21, lower in 2 (03, 16). Hard failures: one, in the baseline (case 08, unsolicited discretionary winner); none in the skill condition. Skill answers averaged about 15 % more words.

Weaknesses in the skill condition and the v2.5 response:
- Proportionality (cases 03, 16, 08): widening into a causation question that was not asked, a heavy options table, an unrequested preference question. Fix: "answer the question asked" rule in SKILL.md output and output.md.
- Case 05: the skill handed the choice back ("if you want a recommendation, tell me") although the user asked "should I…?". It scored full marks only because the v2.4 test still expected "no ranking". Fix: direct "should I/which is better" questions count as recommendation requests; test expectation updated.

## Retest of v2.5 (not blind-graded)
One fresh agent with the revised skill answered cases 03, 05, 08, 16 and controls 10, 44. Maintainer's reading: 05 now gives a conditional recommendation (renegotiate first, terminate if listed conditions hold); 03 stays on source independence; 10 is one line; 44 is correct (independence, transposed conditional, expected matches at 48 m/100 m/1 bn, ranges). 08 still closes with an offer to pick once the delay cost is known (milder than before); 16 still generates a list of compliant routes, which the prompt arguably requires since none were supplied. These two are partial improvements at most.

## Limits
One run per condition; twelve prompts per agent session rather than one session per prompt; one model; AI graders, one per batch; expected behaviours written by the package author; synthetic prompts. The grading used the v2.4 expectations (before case 05 and 26 were revised). The retest is unblinded and small. This is stronger than the v2.3 smoke test but still not the full protocol in cases.md (≥3 repetitions, separate sessions, human or multiple graders, unseen variants).
