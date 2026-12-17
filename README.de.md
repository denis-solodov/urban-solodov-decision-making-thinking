[English](README.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

# Decision-making Thinking 3.2.1

Nikolaus Urban · Denis Solodov

**Evidenzorientiertes Denken und menschliche Entscheidungsunterstützung durch KI-Agenten.**

## Warum?
Eine überzeugende KI-Antwort kann ein missverstandenes Problem, ungeprüfte Annahmen oder voreilige Schlüsse verbergen. Der Skill greift kriminalistisches Denken und strukturierte Analysetechniken auf, um menschliches Urteilen zu unterstützen, nicht zu ersetzen.

## Was leistet der Skill?
Er klärt Ziele, trennt Probleme von vorgeschlagenen Lösungen und unterscheidet Beobachtungen, Berichte, Annahmen und Schlussfolgerungen. Er bildet konkurrierende Hypothesen, prüft stützende und widersprechende Evidenz, weist auf mögliche Denkfehler ohne psychologische Diagnose hin, stellt gezielte Fragen, vergleicht Optionen anhand einheitlicher Kriterien und revidiert Befunde. Empfehlungen erfolgen auf ausdrückliche Anfrage. Vier iterative Phasen: Lagebild, Hypothesenbildung, Hypothesenprüfung und Planung weiterer Abklärungen. Die Modi light, standard und deep passen die Analysetiefe an.

## Für wen?
Softwareentwicklung: Fehlersuche und Architektur; Forschung und Studium: Hypothesen und Studienbewertung; Recht und Kriminalistik: Beweiswürdigung; Analyse, Management und Verwaltung: Handlungsalternativen; weitere Nutzer: komplexe persönliche und berufliche Entscheidungen.

## Beispiel
Eine Anwendung ist langsam. Soll die Datenbank gewechselt werden? Der Agent prüft mögliche Ursachen, Messungen, Eingriffe und Unsicherheiten. Die Entscheidung bleibt beim Menschen.

## Methodik
Das Raster mit sechs Modulen trennt heuristische Entdeckung von evidenzbasierter Begründung. Es ist eine Adaption, keine wortgetreue Umsetzung eines Lehrbuchs.

## Grenzen
Frühere Versionen enthalten illustrative Fallanalysen und begrenzte KI-bewertete Vergleiche; bei Version 3.1 wurde eine Neutralitätsregression festgestellt. Versionen 3.2 und 3.2.1 wurden nicht unabhängig verhaltensbezogen validiert. Der Skill garantiert keine richtigen Ergebnisse, beseitigt keine Denkfehler vollständig, erteilt keine Berechtigungen und ersetzt keine Fachkompetenz. Das Projekt steht unter der [MIT-Lizenz](LICENSE).

Erklärungshypothesen sind von Handlungsalternativen zu unterscheiden. Der Agent setzt schwach gestützte Erklärungen nicht mit gut begründeten gleich und unterscheidet durchgeführte von vorgeschlagenen Prüfungen. Moderner Ablauf, Entscheidungsregeln und Schutzvorkehrungen sind Anpassungen. Siehe [Methodik](references/methodology.md).

## Installation und Nutzung

Der Skill ist ein portables Verzeichnis mit Markdown-Anweisungen und Metadaten. Zusätzliche Skripte, Konnektoren oder externe Dienste sind nicht erforderlich; verfügbare autorisierte Werkzeuge können die Prüfung unterstützen. Das gesamte Repository-Verzeichnis als `decision-making-thinking` kopieren, einschließlich `SKILL.md`, `references/`, `agents/` und `tests/`:

- Claude Code: nach `~/.claude/skills/` oder ins Projektverzeichnis `.claude/skills/`; mit `/decision-making-thinking` aufrufen. Die Anweisung verlangt expliziten Aufruf; automatische Erkennung wird durch die Metadaten allein nicht ausgeschlossen.
- Codex: nach `~/.agents/skills/` oder ins Repository-Verzeichnis `.agents/skills/`; mit `$decision-making-thinking` aufrufen. Die Metadaten verlangen, implizite Aufrufe zu deaktivieren.
- Andere kompatible Agenten: `SKILL.md` und benötigte Module nach Plattformkonvention laden.

Eine neue Sitzung starten. Die Kompatibilität ist beabsichtigt; die Installation wurde auf diesen Plattformen nicht getestet. [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills/)

Beispiel: `$decision-making-thinking standard: Our app is slow; should we migrate the database?`

## Literatur

- Walder, Hans; Thomas Hansjakob. *Kriminalistisches Denken*. 8th ed., 2009; 10th ed., 2016, Kriminalistik Verlag / C.F. Müller. [Publisher catalogue](https://www.hjr-verlag.de/out/pictures/wysiwigpro/CFMueller-Verlagsvorschau-1-2016.pdf) · [Library reference, 8th edition](https://www.unilu.ch/fileadmin/fakultaeten/rf/institute/staak/MAS_Forensics/dok/Masterarbeiten_MAS_5/Zellweger_Urs.pdf).
- Donner, Ole; Oliver Gnad; Randolph H. Pherson. *Klarheit im Denken: Theorie und Praxis strategischer Vorausschau und strukturierter Analysetechniken*. Springer, 2024. [DOI](https://doi.org/10.1007/978-3-031-62117-8).
- Hołyst, Brunon. *Kryminalistyka*. 14th ed., Wolters Kluwer, 2023, chapter IV: Podstawy myślenia kryminalistycznego. [Publisher](https://www.profinfo.pl/sklep/kryminalistyka%2C434146.html).
- Hołyst, Brunon. “Model myślenia kryminalistycznego.” In *Doprawdy litość to zbrodnia. Księga jubileuszowa z okazji 70. urodzin Profesora Bogusława Sygita*, ed. B. Hołyst et al., Wydawnictwo Uniwersytetu Łódzkiego, 2018, pp. 117–133. [University record](https://www.lazarski.pl/pl/nauka-i-badania/publikacje-naukowe/lista-publikacji).
- Weizenbaum, Joseph. “ELIZA—A Computer Program for the Study of Natural Language Communication Between Man and Machine.” *Communications of the ACM* 9(1), 1966, 36–45. [DOI](https://doi.org/10.1145/365153.365168).

Der bei der Entwicklung verwendete Walder-Arbeitstext stammt vermutlich aus der achten Auflage; die genaue Auflage ist nicht bestätigt. Die Walder-Tradition und Weizenbaums Aufsatz beeinflussten die Umsetzung. Donner und Mitautoren sowie Hołyst sind weiterführende Literatur, keine bestätigten Quellen einzelner Regeln.

## Änderungen

[SKILL.md](SKILL.md) · [Tests](tests/) · [CHANGELOG.md](CHANGELOG.md)
