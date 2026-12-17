# Publication review additions

- Adopt the MIT License as approved by the authors.

- Complete multilingual installation, provenance and limitations; correct Hołyst chapter range to 117–133 using a university record.
- Add citation metadata, contribution guidance and ignore rules. No runtime instructions or safeguards changed.

# v3.2.1 — publication preparation (2026-12-17)

- Add public authorship, bibliography, intended audiences and use cases. Restore methodological attribution in documentation.
- Clarify that quantitative evidence weighing requires justified inputs; otherwise use qualitative analysis.
- Preserve historical test reports; no new behavioural validation claimed.

# Version 3.2 — showing how the request was understood (2026-12-16)

Baseline: v3.1 package (19 files).

- SKILL.md: new section "Show how you understood the request". output.md: matching slot in the standard format. Reason: the skill reported uncertainty about the case but had no rule for reporting that the agent may have misread the user. Basis and limits: methodology.md.
- Identifiers: direct source and contributor identifiers removed from the v3.1 clean-up log, README, this changelog (v2.2 entry) and methodology.md.
- Indirect clues: section numbers, part titles, original-language terms, edition and jurisdiction details and characteristic examples removed throughout; methodology.md rewritten. The v3.1 clean-up log quoted the old wording line by line, so it is replaced by tests/test-report-v3.1.md. Its statement that no identifiers remained was wrong.
- Not changed: the method. Two examples in analysis-method.md are no longer attributed to the source book; corrections no longer cite the passage they correct.
- tests/understanding-cases.md: cases 49–53 for the new rule. Not yet run; no behavioural effect is claimed.

# Version 3.1 — clean-up and source neutralisation (2026-12-16)

Baseline: `decision-making-thinking_3.0.zip` (v3.0: v2.4 plus routing table, cable/AND scope, "unplaceable" data, renamed files analysis-grid.md and analysis-method.md, partial source neutralisation). v3.0 had no changelog entry; v2.5 and v2.6 entries are in those packages.

- Consistency (13 changes): v2.5 fixes restored. decisions.md and output.md carry the recommendation rule of the routing table; tests/cases.md case 05 and criterion N and tests/grid-cases.md case 26 now accept a requested or conditional recommendation (old expectations kept in dated notes); group-membership rule has the same scope in analysis-grid.md and analysis-method.md; duplicate bias rows merged; repeated "use the user's language" removed; method-cases title corrected.
- Source neutralisation (20 changes plus a rewritten methodology.md): sentences broken by the v3.0 word substitution rewritten; no author, title, edition, translator, contributor, supplied file name, ISBN or link of the source remains in the package. Removed text is kept verbatim in the maintainer's `attribution-private.md`, outside the package. Book section numbers removed from runtime files except beside corrections of the book's errors; 92 removed from analysis-method.md, 6 from grid headings.
- Fluff (35 changes): v2.6 edits restored under the new file names (triggers and stopping points, unreachable instructions made concrete, one term "reference population"); one SKILL.md sentence repeating the routing table removed.
- Version labels: SKILL.md, README, analysis-grid.md, analysis-method.md = v3.1. tests/test-report-v2.5.md restored from the v2.5 package as a historical record (neutralised).
- Runtime files 254 words shorter in total; SKILL.md 10 words shorter.
- Blind A/B test v3.0 vs v3.1 and the not-applied items: see tests/test-report-v3.1.md.

# Version 2.4 — reasoning and decision support corrections (2026-12-05)

- Permit reasoned recommendations and delegated choices when requested; expose assumptions and trade-offs.
- Clarify conditional independence under each hypothesis, joint evidence and the direction of dependence effects.
- Qualify proof and alternative-exclusion language by the applicable evidential standard.
- Require a justified basis for diagnostic weight and avoid unsupported claims about demeanour frequencies.
- Historical tests and reports are retained as records of earlier versions; no fresh independent evaluation is claimed.

# Version 2.3 — proof and errors (2026-12-05)

Baseline: `decision-making-thinking-skill version 1.3.zip` (internally v2.2, 16 files). New sources: further project materials.

- analysis-method.md: new section 10 (weighing the result: two frequency questions, likelihood ratio, odds form, base rates, reference population, cable model, exculpatory indicia, alternative findings) and section 11 (error catalogue).
- SKILL.md: evidence-weighing paragraph in phase 3; volatile-data, disclosure-before-checking, prioritised completeness and proper-means rules in phase 4; error catalogue, devil's-advocate and open-error rules in closure; decision-log rule for delegated judgement; source boundary updated to the whole book.
- analysis-grid.md: corrections and departures (likelihood-ratio definition, base rates, polygraph explanation, prosecutor's fallacy, "irrefutable" calculations, flight/lies/confession detail, omitted exculpatory indicium, fixed match thresholds, "check all ten" tension, outdated facts).
- evidence.md, biases.md, coding-agents.md: likelihood-ratio and population checks; prosecutor's/defence fallacies, reference class, lies, motivated reasoning, salience, premature closure, contextual bias; agent adaptation.
- methodology.md: provenance of the new materials, terminology v4 (indicium, minutia, dragnet search), attribution of corrections to project notes.
- tests: cases 39–48 in method-cases.md; test-report-v2.3.md with structural validation and a matched skill-vs-baseline run.

# Version 2.2 — full method of the source book (2026-12-03)

Baseline: `decision-making-thinking-skill version 1.2.zip` (internally v2.1, 13 files). New sources: further project materials.

- Add `references/analysis-method.md`: operational checklist (trigger threshold, data collection, data sifting, inference, probability and experiment, too few data, hypotheses and versions, testing, methodical doubt).
- SKILL.md: trigger threshold and no trawling; record negative findings with reasons; data sifting before theorizing; separation of hypothesis generation and critique; four hypothesis structures; WHAT→WHY→WHO and deviation analysis; two-fold hypothesis check (fit and uniqueness), three test outcomes; pseudodiagnostic cues; probability independence, match-frequency and chance-baseline checks; experiment limits; test prioritisation by probability and cost; narrowing the solution space; methodical doubt and the alternative-version question.
- analysis-grid.md: map A–F to new sections; add departures for the source's contested and self-contradictory passages (silence and demeanour, group status, deception cues, interview tactics, covert measures, profiling, motive catalogues, "abduction", numerical errors, dated law).
- evidence.md: data sifting log; diagnosticity and probability checks. biases.md: pseudodiagnosticity, primacy/recency, hindsight remedy, theorising before data, premature critique, affirming the consequent; methodical doubt. coding-agents.md: coincidence, contamination and cheap-rival-test adaptation.
- methodology.md: provenance of the new materials, attribution and terminology updates.
- Add `tests/method-cases.md` (cases 27–38). Earlier suites preserved.
- No live agent evaluation performed; no third-party text redistributed beyond paraphrase and section references.

# Version 2.1 — analysis grid integration (2026-12-01)

Baseline: uploaded `decision-making-thinking-skill version 1.1.zip` (internally v2.0, 11 files). Preserve portable single-skill layout and existing references/tests. 

- Add A–F operational checklist nested within the existing four-phase cycle; no forced display of six headings on every task.
- Add proposition programme with dependencies and sufficiency, independent evidence, auxiliary facts, and distinction between rejection and insufficient proof.
- Strengthen model-based observation, anomaly audit, temporal context and actor knowledge at the relevant time.
- Adapt information elicitation to neutral questioning, source retrieval and authorized tests. Do not copy defence-preemption, coercive tactics, historical psychological stereotypes or fixed credibility rules.
- Add final counter-case, weakest inference and independent-review check, with explicit reopening conditions and proportional stopping.
- Keep no ranking of discretionary options, distinction between fact and choice, flexible hypothesis count and coding-agent permission boundaries.
- Add targeted regression cases and illustrative walkthroughs; preserve earlier evaluation suite. No independent execution or measured improvement claimed.
- Preserve source attribution and edition limitations; no raw third-party documents redistributed.
