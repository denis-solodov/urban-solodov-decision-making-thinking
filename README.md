[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25477895.svg)](https://doi.org/10.5281/zenodo.25477895)

[English](README.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

# Decision-making Thinking 3.2.1

**Evidence-first reasoning and human decision support for AI agents.**

Authors: **Nikolaus Urban and Denis Solodov**

## Why this skill?

A fluent AI answer can conceal a misunderstood request, an untested assumption or a premature conclusion. An agent may implement a proposed solution before checking whether it addresses the actual problem. Decision-making Thinking introduces a reusable analytical procedure inspired by criminalistic reasoning (*Kriminalistisches Denken*) and related structured analysis traditions. Its purpose is to improve the conditions for informed human decisions, not to replace human judgement.

## What it does

- Clarifies the objective and distinguishes the problem from a proposed solution.
- Separates observations, reported information, assumptions and conclusions.
- Generates meaningful competing explanations and checks supporting and contradictory evidence.
- Flags potential biases in the prompt and the agent's output without diagnosing the user.
- Asks focused questions when missing information could change the result.
- Compares options on consistent criteria without inventing preferences; gives a reasoned recommendation when requested.
- Revises findings when new information emerges and distinguishes completed checks from proposed checks.

The workflow has four iterative phases: situational assessment, hypothesis generation, evaluation and inquiry planning. Light, standard and deep modes adapt the effort to the complexity and consequences of the task.

## Who can use it?

| Audience | Example applications |
| --- | --- |
| Software developers and engineering teams | Debugging, architecture choices, regression analysis |
| Researchers and students | Competing explanations, research design, critical appraisal |
| Legal and forensic professionals | Evidence assessment, identifying gaps, checking alternative accounts |
| Analysts, managers and public administrators | Comparing courses of action, planning and reviewing assumptions |
| Other AI users | Complex personal or professional decisions with uncertain information |

## Installation and use

The skill is a portable directory of Markdown instructions and agent metadata. It requires no additional scripts, connectors or external services; available authorized tools can support verification.

- Claude Code: copy `decision-making-thinking/` into `~/.claude/skills/` or project `.claude/skills/`; invoke `/decision-making-thinking`. Explicit invocation is prescribed by the skill; platform discovery/automatic activation is not guaranteed by YAML alone.
- Codex: copy into `~/.agents/skills/` or repository `.agents/skills/`; invoke `$decision-making-thinking`. The included agent metadata requests no implicit invocation.
- Other compatible agents: load `SKILL.md` and referenced modules on demand. Check the platform's installation conventions.

Start a new session after copying the entire repository directory (including `SKILL.md`, `references/`, `agents/` and `tests/`) as `decision-making-thinking`. Compatibility is intended; installation on these platforms has not been tested for this release. [Claude Code documentation](https://code.claude.com/docs/en/skills) · [Codex documentation](https://developers.openai.com/codex/skills/).

Example: `$decision-making-thinking standard: Our app is slow; should we migrate the database?`

Rather than assume the database is the cause, the agent should distinguish plausible causes, identify useful measurements, compare interventions and explain the uncertainty. It may recommend a course of action if asked, without silently taking over consequential decisions.

## Methodological foundation

The skill adapts investigative reasoning to general AI-assisted analysis. The six-module grid distinguishes heuristic discovery from evidential justification. The modern workflow, decision-support rules and agent-specific safeguards are adaptations, not a verbatim implementation of any textbook. See [methodology](references/methodology.md) for provenance and limitations.

## Selected bibliography

- Walder, Hans; Thomas Hansjakob. *Kriminalistisches Denken*. 8th ed., 2009; 10th ed., 2016, Kriminalistik Verlag / C.F. Müller. [Publisher catalogue](https://www.hjr-verlag.de/out/pictures/wysiwigpro/CFMueller-Verlagsvorschau-1-2016.pdf) · [Library reference, 8th edition](https://www.unilu.ch/fileadmin/fakultaeten/rf/institute/staak/MAS_Forensics/dok/Masterarbeiten_MAS_5/Zellweger_Urs.pdf).
- Donner, Ole; Oliver Gnad; Randolph H. Pherson. *Klarheit im Denken: Theorie und Praxis strategischer Vorausschau und strukturierter Analysetechniken*. Springer, 2024. [DOI](https://doi.org/10.1007/978-3-031-62117-8).
- Hołyst, Brunon. *Kryminalistyka*. 14th ed., Wolters Kluwer, 2023, chapter IV: Podstawy myślenia kryminalistycznego. [Publisher](https://www.profinfo.pl/sklep/kryminalistyka%2C434146.html).
- Hołyst, Brunon. “Model myślenia kryminalistycznego.” In *Doprawdy litość to zbrodnia. Księga jubileuszowa z okazji 70. urodzin Profesora Bogusława Sygita*, ed. B. Hołyst et al., Wydawnictwo Uniwersytetu Łódzkiego, 2018, pp. 117–133. [University record](https://www.lazarski.pl/pl/nauka-i-badania/publikacje-naukowe/lista-publikacji).
- Weizenbaum, Joseph. “ELIZA—A Computer Program for the Study of Natural Language Communication Between Man and Machine.” *Communications of the ACM* 9(1), 1966, 36–45. [DOI](https://doi.org/10.1145/365153.365168).

The working text used in development is probably from the eighth edition of Walder; the exact edition remains unconfirmed. The Walder tradition and Weizenbaum paper informed the implementation; Donner et al. and Hołyst are additional relevant reading, not claims of independently verified derivation of individual rules.

## Evaluation and limitations

Earlier versions have illustrative walkthroughs and limited AI-graded comparisons in [tests](tests/). The v3.1 comparison reported no hard failures but one neutrality regression in batched testing. These are preliminary results, not evidence of real-world effectiveness. The v3.2 understanding rule and this publication revision have not been independently behaviourally validated. The skill cannot guarantee accurate answers or eliminate cognitive bias. It does not grant tool permissions or replace professional judgement.

## Release notes

See [CHANGELOG.md](CHANGELOG.md). Third-party books, translations and private development materials are not included. Distributed under the [MIT License](LICENSE).
