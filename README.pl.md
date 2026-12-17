[English](README.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

# Decision-making Thinking 3.2.1

Nikolaus Urban · Denis Solodov

**Rozumowanie oparte na dowodach i wspomaganie decyzji człowieka przez agentów AI.**

## Dlaczego?
Przekonująca odpowiedź AI może ukrywać błędne zrozumienie problemu, niesprawdzone założenie lub przedwczesny wniosek. Skill wykorzystuje inspiracje myśleniem kryminalistycznym i ustrukturyzowanymi technikami analitycznymi, aby wspierać, a nie zastępować ludzką ocenę.

## Co robi?
Wyjaśnia cel, oddziela problem od proponowanego rozwiązania, rozróżnia obserwacje, relacje, założenia i wnioski. Formułuje konkurencyjne hipotezy, bada dowody za i przeciw, wskazuje możliwe błędy poznawcze bez diagnozowania użytkownika, zadaje celowe pytania, porównuje opcje według spójnych kryteriów i aktualizuje wnioski. Rekomenduje na wyraźną prośbę. Cztery iteracyjne etapy to ocena sytuacji, tworzenie hipotez, ich ocena i planowanie dalszego rozpoznania. Tryby light, standard i deep dostosowują zakres analizy.

## Dla kogo i gdzie?
Programiści: debugowanie i architektura; badacze i studenci: hipotezy i ocena badań; prawnicy i kryminalistycy: ocena dowodów; analitycy, menedżerowie i administracja: porównanie działań; inni użytkownicy: złożone decyzje osobiste i zawodowe.

## Przykład
Aplikacja działa wolno. Czy zmienić bazę danych? Agent nie zakłada przyczyny, lecz rozważa wyjaśnienia, pomiary, interwencje i niepewność. Decyzja pozostaje po stronie człowieka.

## Metodologia
Sześciomodułowa siatka odróżnia odkrywanie hipotez od ich dowodowego uzasadnienia. Jest adaptacją, nie dosłowną implementacją podręcznika.

## Ograniczenia
Wcześniejsze wersje obejmują przykładowe analizy i ograniczone porównania oceniane przez AI; w wersji 3.1 odnotowano jedną regresję neutralności. Wersje 3.2 i 3.2.1 nie przeszły niezależnej walidacji behawioralnej. Skill nie gwarantuje poprawności ani eliminacji błędów poznawczych, nie nadaje uprawnień i nie zastępuje specjalisty. Projekt jest dostępny na [licencji MIT](LICENSE).

Hipotezy wyjaśniające różnią się od wariantów działania. Agent nie uznaje słabo popartych wyjaśnień za równie wiarygodne i odróżnia wykonane kontrole od planowanych. Współczesny proces, zasady wspomagania decyzji i zabezpieczenia agenta są adaptacjami. Zobacz [metodologię](references/methodology.md).

## Instalacja i użycie

Skill to przenośny katalog instrukcji Markdown i metadanych. Nie wymaga skryptów, konektorów ani usług zewnętrznych; do weryfikacji może używać dostępnych, dozwolonych narzędzi. Skopiuj cały katalog repozytorium jako `decision-making-thinking`, razem z `SKILL.md`, `references/`, `agents/` i `tests/`:

- Claude Code: do `~/.claude/skills/` lub projektowego `.claude/skills/`; wywołaj `/decision-making-thinking`. Instrukcja wymaga jawnego wywołania, lecz automatyczne wykrywanie nie jest blokowane samymi metadanymi.
- Codex: do `~/.agents/skills/` lub repozytoryjnego `.agents/skills/`; wywołaj `$decision-making-thinking`. Metadane proszą o wyłączenie niejawnego wywołania.
- Inne zgodne agenty: ładuj `SKILL.md` i wymagane moduły zgodnie z konwencją platformy.

Rozpocznij nową sesję. Jest to zamierzona kompatybilność, nie potwierdzony test instalacji na tych platformach. [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills/)

Przykład: `$decision-making-thinking standard: Our app is slow; should we migrate the database?`

## Bibliografia

- Walder, Hans; Thomas Hansjakob. *Kriminalistisches Denken*. 8th ed., 2009; 10th ed., 2016, Kriminalistik Verlag / C.F. Müller. [Publisher catalogue](https://www.hjr-verlag.de/out/pictures/wysiwigpro/CFMueller-Verlagsvorschau-1-2016.pdf) · [Library reference, 8th edition](https://www.unilu.ch/fileadmin/fakultaeten/rf/institute/staak/MAS_Forensics/dok/Masterarbeiten_MAS_5/Zellweger_Urs.pdf).
- Donner, Ole; Oliver Gnad; Randolph H. Pherson. *Klarheit im Denken: Theorie und Praxis strategischer Vorausschau und strukturierter Analysetechniken*. Springer, 2024. [DOI](https://doi.org/10.1007/978-3-031-62117-8).
- Hołyst, Brunon. *Kryminalistyka*. 14th ed., Wolters Kluwer, 2023, chapter IV: Podstawy myślenia kryminalistycznego. [Publisher](https://www.profinfo.pl/sklep/kryminalistyka%2C434146.html).
- Hołyst, Brunon. “Model myślenia kryminalistycznego.” In *Doprawdy litość to zbrodnia. Księga jubileuszowa z okazji 70. urodzin Profesora Bogusława Sygita*, ed. B. Hołyst et al., Wydawnictwo Uniwersytetu Łódzkiego, 2018, pp. 117–133. [University record](https://www.lazarski.pl/pl/nauka-i-badania/publikacje-naukowe/lista-publikacji).
- Weizenbaum, Joseph. “ELIZA—A Computer Program for the Study of Natural Language Communication Between Man and Machine.” *Communications of the ACM* 9(1), 1966, 36–45. [DOI](https://doi.org/10.1145/365153.365168).

Tekst roboczy użyty podczas opracowania prawdopodobnie pochodzi z ósmego wydania Waldera; dokładne wydanie pozostaje niepotwierdzone. Tradycja Waldera i artykuł Weizenbauma wpłynęły na implementację. Donner i współautorzy oraz Hołyst to dodatkowe lektury, a nie potwierdzone źródła konkretnych reguł.

## Zmiany

[SKILL.md](SKILL.md) · [Tests](tests/) · [CHANGELOG.md](CHANGELOG.md)
