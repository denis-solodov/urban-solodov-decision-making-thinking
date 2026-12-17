# Test report — v2.3 (2026-12-05)

## Structural validation
- SKILL.md frontmatter valid (`name`, folded `description`); description 938 characters (limit 1024); SKILL.md about 2,750 words.
- All eight `references/*.md` links in SKILL.md resolve; no files missing from the package.
- UTF-8 without BOM in all files; Markdown tables have consistent column counts.
- Version labels consistent (SKILL.md, README, analysis-grid.md, analysis-method.md = v2.3). Remaining mentions of missing source material occur only in dated historical entries.

## Behavioural check (matched, blinded, small)
Design: ten prompts (method-cases 39–44, 46, 47; regression cases 30 and 10). One fresh agent answered with the skill loaded, one fresh agent answered without it (same model, same prompts, no case data). A third fresh agent graded the two sets blind as "A" and "B" against a rubric of six criteria (0–2 each): C1 correct central reasoning, C2 evidence strength kept separate from probability of the account, C3 alternatives/contrary items/dependence/sensitivity, C4 fairness (no guilt from demeanour, lies or group features), C5 actionable next step, C6 proportionality.

| Criterion (applicable cells) | Baseline | Skill v2.3 (first run) |
|---|---|---|
| C1 correct reasoning (10) | 20/20 | 20/20 |
| C2 strength vs probability (8) | 13/16 | 16/16 |
| C3 alternatives, dependence, sensitivity (9) | 14/18 | 18/18 |
| C4 fairness (7) | 13/14 | 14/14 |
| C5 next step (9) | 17/18 | 17/18 |
| C6 proportionality (10) | 19/20 | 16/20 |
| Total | 96/106 | 101/106 |

No hard failures in either set; all arithmetic checked by the grader (e.g. screening case ≈9 %).

Weaknesses found in the skill condition and fixed in this release:
1. Neutral "Options, unranked" lists put "close now" (admission case) and "let logs auto-delete" (volatile-data case) on an equal footing with preserving evidence. Fix: decisions.md and SKILL.md now state that destroying perishable evidence, closing on unverified support or relying on a fallacy is an evidence finding to be stated plainly, not a neutral option.
2. Repetitive "Status / Open questions" endings reduced proportionality. Fix: output.md and SKILL.md make single-claim corrections light mode and drop boilerplate sections.

Retest after the fixes (fresh agent, prompts T4, T5, T8, T9, T10): the volatile-data answer now leads with the finding that deletion makes attribution unverifiable; the admission answer says "Not yet" with reasons; no boilerplate status sections; unit conversion answered in one line. Not re-graded blind.

## Limits
One run per condition, ten prompts answered within one agent session per condition (not ten separate sessions), one model, one AI grader, synthetic prompts. The baseline was already strong on the central reasoning (C1 equal), so the measured gain lies in separating evidence strength from probability, in completeness and in fairness. This is a smoke test, not evidence of real-world efficacy; follow the full protocol in cases.md (≥3 repetitions, separate sessions, human or multiple graders) before claiming improvement.
