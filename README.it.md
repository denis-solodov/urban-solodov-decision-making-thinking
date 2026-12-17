[English](README.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

# Decision-making Thinking 3.2.1

Nikolaus Urban · Denis Solodov

**Ragionamento basato sulle evidenze e supporto alle decisioni umane mediante agenti di IA.**

## Perché?
Una risposta convincente dell’IA può nascondere un problema frainteso, un presupposto non verificato o una conclusione prematura. Lo skill si ispira al pensiero criminalistico e alle tecniche di analisi strutturata per sostenere, non sostituire, il giudizio umano.

## Che cosa fa?
Chiarisce gli obiettivi, distingue il problema dalla soluzione proposta e separa osservazioni, informazioni riferite, ipotesi e conclusioni. Formula spiegazioni concorrenti, esamina evidenze favorevoli e contrarie, segnala possibili bias senza diagnosticare l’utente, pone domande mirate, confronta opzioni secondo criteri coerenti e rivede le conclusioni. Offre raccomandazioni su richiesta esplicita. Quattro fasi iterative: valutazione della situazione, formulazione delle ipotesi, verifica e pianificazione delle ulteriori indagini. Le modalità light, standard e deep adattano la profondità dell’analisi.

## A chi si rivolge?
Sviluppatori: debugging e architettura; ricercatori e studenti: ipotesi e valutazione degli studi; giuristi ed esperti forensi: valutazione delle prove; analisti, dirigenti e amministratori pubblici: confronto delle alternative; altri utenti: decisioni personali e professionali complesse.

## Esempio
Un’applicazione è lenta. Occorre cambiare database? L’agente esamina cause possibili, misurazioni, interventi e incertezze. La decisione rimane umana.

## Metodologia
La griglia a sei moduli distingue la scoperta euristica dalla giustificazione probatoria. È un adattamento, non una riproduzione letterale di un manuale.

## Limiti
Le versioni precedenti includono analisi illustrative e confronti limitati valutati dall’IA; nella versione 3.1 è stata rilevata una regressione della neutralità. Le versioni 3.2 e 3.2.1 non sono state validate indipendentemente sul piano comportamentale. Lo skill non garantisce risultati corretti, non elimina tutti i bias, non concede autorizzazioni e non sostituisce le competenze professionali. Il progetto è distribuito con [licenza MIT](LICENSE).

Le ipotesi esplicative sono distinte dalle alternative d’azione. L’agente non equipara spiegazioni deboli a quelle ben supportate e distingue i controlli eseguiti da quelli proposti. Processo moderno, regole decisionali e salvaguardie sono adattamenti. Si veda la [metodologia](references/methodology.md).

## Installazione e uso

Lo skill è una cartella portabile di istruzioni Markdown e metadati. Non richiede script, connettori o servizi esterni; gli strumenti autorizzati disponibili possono aiutare la verifica. Copiare l’intera cartella del repository come `decision-making-thinking`, inclusi `SKILL.md`, `references/`, `agents/` e `tests/`:

- Claude Code: in `~/.claude/skills/` o nella cartella di progetto `.claude/skills/`; invocare `/decision-making-thinking`. Le istruzioni richiedono l’invocazione esplicita, ma i soli metadati non impediscono il rilevamento automatico.
- Codex: in `~/.agents/skills/` o nella cartella del repository `.agents/skills/`; invocare `$decision-making-thinking`. I metadati richiedono la disattivazione dell’invocazione implicita.
- Altri agenti compatibili: caricare `SKILL.md` e i moduli necessari secondo le convenzioni della piattaforma.

Avviare una nuova sessione. La compatibilità è prevista; l’installazione su queste piattaforme non è stata verificata. [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills/)

Esempio: `$decision-making-thinking standard: Our app is slow; should we migrate the database?`

## Bibliografia

- Walder, Hans; Thomas Hansjakob. *Kriminalistisches Denken*. 8th ed., 2009; 10th ed., 2016, Kriminalistik Verlag / C.F. Müller. [Publisher catalogue](https://www.hjr-verlag.de/out/pictures/wysiwigpro/CFMueller-Verlagsvorschau-1-2016.pdf) · [Library reference, 8th edition](https://www.unilu.ch/fileadmin/fakultaeten/rf/institute/staak/MAS_Forensics/dok/Masterarbeiten_MAS_5/Zellweger_Urs.pdf).
- Donner, Ole; Oliver Gnad; Randolph H. Pherson. *Klarheit im Denken: Theorie und Praxis strategischer Vorausschau und strukturierter Analysetechniken*. Springer, 2024. [DOI](https://doi.org/10.1007/978-3-031-62117-8).
- Hołyst, Brunon. *Kryminalistyka*. 14th ed., Wolters Kluwer, 2023, chapter IV: Podstawy myślenia kryminalistycznego. [Publisher](https://www.profinfo.pl/sklep/kryminalistyka%2C434146.html).
- Hołyst, Brunon. “Model myślenia kryminalistycznego.” In *Doprawdy litość to zbrodnia. Księga jubileuszowa z okazji 70. urodzin Profesora Bogusława Sygita*, ed. B. Hołyst et al., Wydawnictwo Uniwersytetu Łódzkiego, 2018, pp. 117–133. [University record](https://www.lazarski.pl/pl/nauka-i-badania/publikacje-naukowe/lista-publikacji).
- Weizenbaum, Joseph. “ELIZA—A Computer Program for the Study of Natural Language Communication Between Man and Machine.” *Communications of the ACM* 9(1), 1966, 36–45. [DOI](https://doi.org/10.1145/365153.365168).

Il testo di lavoro di Walder usato nello sviluppo proviene probabilmente dall’ottava edizione; l’edizione esatta non è confermata. La tradizione di Walder e l’articolo di Weizenbaum hanno influenzato l’implementazione. Donner e coautori e Hołyst sono letture aggiuntive, non fonti confermate delle singole regole.

## Modifiche

[SKILL.md](SKILL.md) · [Tests](tests/) · [CHANGELOG.md](CHANGELOG.md)
