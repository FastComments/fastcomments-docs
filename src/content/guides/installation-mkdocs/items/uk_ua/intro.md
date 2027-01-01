Цей посібник додає віджет живих коментарів FastComments до сайту документації, створеного за допомогою MkDocs.

MkDocs не містить системи коментарів. Віджет додається за допомогою налаштування `theme.custom_dir`, яке перевизначає окремі шаблони теми з папки у вашому проєкті. Встановлена тема не редагується.

Інструкції залежать від теми, встановленої в `mkdocs.yml`:

- Для Material for MkDocs (`name: material`), почніть із [Крок 1: Налаштування папки перевизначень](#mkdocs-material-step-1).
- Для тем, що входять до складу MkDocs (`name: mkdocs` та `name: readthedocs`), дивіться [Додавання коментарів до тем mkdocs і readthedocs](#mkdocs-built-in-themes).

Розробники Material for MkDocs оголосили, що тема досягне кінця життєвого циклу 5 травня 2027 року ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Кроки в цьому посібнику стосуються версії 9.

Цей посібник потребує облікового запису FastComments. [Ви можете створити обліковий запис тут.](https://fastcomments.com/auth/tenant-signup?packageId=flex)