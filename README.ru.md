[English](README.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Deutsch](README.de.md) | [Italiano](README.it.md)

# Decision-making Thinking 3.2.1

Nikolaus Urban · Denis Solodov

**Рассуждение на основе доказательств и поддержка принятия решений человеком с помощью ИИ-агентов.**

## Зачем?
Убедительный ответ ИИ может скрывать неверное понимание задачи, непроверенное предположение или преждевременный вывод. Навык опирается на криминалистическое мышление и структурированные аналитические методы, чтобы поддерживать, а не заменять суждение человека.

## Что делает навык?
Уточняет цель, отделяет проблему от предложенного решения, различает наблюдения, сообщения, предположения и выводы. Формулирует конкурирующие гипотезы, проверяет подтверждающие и опровергающие данные, отмечает возможные когнитивные искажения без диагностики пользователя, задаёт целевые вопросы, сопоставляет варианты по единым критериям и пересматривает выводы. Даёт рекомендации по явному запросу. Четыре итеративных этапа: оценка ситуации, выдвижение гипотез, их оценка и планирование дальнейшего поиска. Режимы light, standard и deep регулируют глубину анализа.

## Для кого?
Разработчики: отладка и архитектура; исследователи и студенты: гипотезы и оценка исследований; юристы и криминалисты: оценка доказательств; аналитики, руководители и государственные служащие: сравнение вариантов действий; другие пользователи: сложные личные и профессиональные решения.

## Пример
Приложение работает медленно. Нужно ли менять базу данных? Агент рассматривает возможные причины, измерения, варианты вмешательства и неопределённость. Решение остаётся за человеком.

## Методология
Шесть модулей разграничивают обнаружение гипотез и их доказательственное обоснование. Это адаптация, а не буквальное воспроизведение учебника.

## Ограничения
Ранние версии включают иллюстративные разборы и ограниченные сравнения с оценкой ИИ; в версии 3.1 отмечена одна регрессия нейтральности. Версии 3.2 и 3.2.1 не прошли независимую поведенческую проверку. Навык не гарантирует правильность, не устраняет все когнитивные искажения, не предоставляет разрешений и не заменяет специалиста. Проект распространяется по [лицензии MIT](LICENSE).

Объяснительные гипотезы отличаются от вариантов действий. Агент не приравнивает слабые объяснения к обоснованным и различает выполненные и предлагаемые проверки. Современный рабочий процесс, правила поддержки решений и ограничения агента являются адаптациями. См. [методологию](references/methodology.md).

## Установка и использование

Навык — переносимый каталог инструкций Markdown и метаданных. Дополнительные скрипты, коннекторы и внешние сервисы не требуются; для проверки можно использовать доступные разрешённые инструменты. Скопируйте весь каталог репозитория под именем `decision-making-thinking`, включая `SKILL.md`, `references/`, `agents/` и `tests/`:

- Claude Code: в `~/.claude/skills/` или `.claude/skills/` проекта; вызовите `/decision-making-thinking`. Инструкция требует явного вызова, но сами метаданные не гарантируют отключения автоматического обнаружения.
- Codex: в `~/.agents/skills/` или `.agents/skills/` репозитория; вызовите `$decision-making-thinking`. Метаданные запрашивают отключение неявного вызова.
- Другие совместимые агенты: загружайте `SKILL.md` и необходимые модули по правилам платформы.

Начните новую сессию. Совместимость предполагается; установка на этих платформах не проверена. [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills/)

Пример: `$decision-making-thinking standard: Our app is slow; should we migrate the database?`

## Библиография

- Walder, Hans; Thomas Hansjakob. *Kriminalistisches Denken*. 8th ed., 2009; 10th ed., 2016, Kriminalistik Verlag / C.F. Müller. [Publisher catalogue](https://www.hjr-verlag.de/out/pictures/wysiwigpro/CFMueller-Verlagsvorschau-1-2016.pdf) · [Library reference, 8th edition](https://www.unilu.ch/fileadmin/fakultaeten/rf/institute/staak/MAS_Forensics/dok/Masterarbeiten_MAS_5/Zellweger_Urs.pdf).
- Donner, Ole; Oliver Gnad; Randolph H. Pherson. *Klarheit im Denken: Theorie und Praxis strategischer Vorausschau und strukturierter Analysetechniken*. Springer, 2024. [DOI](https://doi.org/10.1007/978-3-031-62117-8).
- Hołyst, Brunon. *Kryminalistyka*. 14th ed., Wolters Kluwer, 2023, chapter IV: Podstawy myślenia kryminalistycznego. [Publisher](https://www.profinfo.pl/sklep/kryminalistyka%2C434146.html).
- Hołyst, Brunon. “Model myślenia kryminalistycznego.” In *Doprawdy litość to zbrodnia. Księga jubileuszowa z okazji 70. urodzin Profesora Bogusława Sygita*, ed. B. Hołyst et al., Wydawnictwo Uniwersytetu Łódzkiego, 2018, pp. 117–133. [University record](https://www.lazarski.pl/pl/nauka-i-badania/publikacje-naukowe/lista-publikacji).
- Weizenbaum, Joseph. “ELIZA—A Computer Program for the Study of Natural Language Communication Between Man and Machine.” *Communications of the ACM* 9(1), 1966, 36–45. [DOI](https://doi.org/10.1145/365153.365168).

Рабочий текст Вальдера, использованный при разработке, вероятно, относится к восьмому изданию; точное издание не подтверждено. Традиция Вальдера и статья Вейценбаума повлияли на реализацию. Доннер с соавторами и Холыс​т — дополнительная литература, а не подтверждённые источники отдельных правил.

## Изменения

[SKILL.md](SKILL.md) · [Tests](tests/) · [CHANGELOG.md](CHANGELOG.md)
